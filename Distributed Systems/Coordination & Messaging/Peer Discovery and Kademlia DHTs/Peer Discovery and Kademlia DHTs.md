---
aliases:
  - Kademlia
  - Kad-DHT
  - discv5
  - Eclipse Attacks and Peer Selection
tags:
  - distributed-systems
  - coordination
  - peer-to-peer
  - dht
  - security
  - blockchain
status: complete
sources:
  - https://pdos.csail.mit.edu/6.824/papers/kademlia.pdf
  - https://en.wikipedia.org/wiki/Distributed_hash_table
  - https://www.bittorrent.org/beps/bep_0005.html
  - https://github.com/xiguamee/specs/blob/master/kad-dht/README.md
  - https://telematics.tm.kit.edu/publications/Files/267/SKademlia_slides_2007.pdf
  - https://github.com/ethereum/devp2p/blob/6b0abc3d956a626c28dce1307ee9f546db17b6bd/discv5/discv5.md
  - https://github.com/ethereum/devp2p/blob/master/discv5/discv5-theory.md
  - https://ethereum.github.io/consensus-specs/specs/fulu/p2p-interface
  - https://notes.ethereum.org/@pop/peer-count-peerdas
  - https://www.github.com/ethereum/consensus-specs/issues/3652
  - https://notes.ethereum.org/@cskiraly/el-discovery-v5-tracker
  - https://ethresear.ch/t/crawling-the-ethereum-discv5-network-fast/20962
  - https://arxiv.org/html/2501.16236v1
  - https://eprint.iacr.org/2015/263.pdf
  - https://bitcoincore.reviews/17428
  - https://bitcoincore.org/en/releases/0.21.0
  - https://bitcoincore.org/en/releases/31.0/
  - https://arxiv.org/pdf/1908.10141
  - https://arxiv.org/pdf/2601.16560
  - https://arxiv.org/abs/2011.00874
  - https://arxiv.org/abs/2307.12212
  - https://arxiv.org/html/2505.01139v1
  - https://probelab.io/blog/optimistic-provide/
  - https://discuss.ipfs.tech/t/probelabs-notable-ipfs-performance-results-week-18-2026/20107
  - https://discuss.ipfs.tech/t/probelab-s-notable-ipfs-performance-results-week-29-2026/20276
  - https://raw.githubusercontent.com/ipfs/kubo/master/docs/changelogs/v0.42.md
  - https://docs.rs/crate/discv5/0.11.0
created: 2026-12-18
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Structured vs Unstructured Overlays|Structured vs Unstructured Overlays]]
    - [[#The XOR Metric|The XOR Metric]]
    - [[#Sybils, Eclipses and the Bootstrap Problem|Sybils, Eclipses and the Bootstrap Problem]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#k-Buckets and the Keep-the-Old Rule|k-Buckets and the Keep-the-Old Rule]]
    - [[#Iterative Lookup|Iterative Lookup]]
    - [[#Storing Values and Provider Records|Storing Values and Provider Records]]
    - [[#Secure Kademlia: Hardening the Lookup|Secure Kademlia: Hardening the Lookup]]
    - [[#discv5: A DHT of Signed Node Records|discv5: A DHT of Signed Node Records]]
    - [[#Finding Peers by Role: Subnets and Custody|Finding Peers by Role: Subnets and Custody]]
    - [[#Eclipse Attacks and Peer Selection|Eclipse Attacks and Peer Selection]]
    - [[#The Designs Side by Side|The Designs Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Open peer-to-peer networks have no registry, so every node has to find its peers by asking other peers. Kademlia, a 2002 design built on XOR distance, is how almost all of them do it today: BitTorrent, IPFS, Ethereum and most libp2p networks. The hard part is not finding peers but finding honest ones, because an attacker who controls who you meet controls what you see.*

- **The idea:** every node and every key gets a random ID in the same space; the distance between two IDs is their bitwise XOR. Each node keeps a few contacts at every distance scale, so any lookup halves the remaining distance per hop and finishes in about $\log_2 n$ hops ([Maymounkov and Mazières, 2002](https://pdos.csail.mit.edu/6.824/papers/kademlia.pdf)).
- **Who uses it:** BitTorrent's Mainline DHT (buckets of 8) ([BEP 5](https://www.bittorrent.org/beps/bep_0005.html)); the libp2p Kad-DHT behind IPFS's Amino network (buckets of 20, provider records republished every 22 hours) ([spec](https://github.com/xiguamee/specs/blob/master/kad-dht/README.md)); and Ethereum's discv5, which stores only signed node records (ENRs) and is used to find peers for [[Gossipsub and Its Successors|gossipsub]] subnets and [[Data Availability Sampling|PeerDAS]] custody ([discv5 theory](https://github.com/ethereum/devp2p/blob/master/discv5/discv5-theory.md)).
- **The threat:** IDs are free, so attackers mint Sybils and try to *eclipse* a victim, filling all its connections. Bitcoin (2015), Ethereum (2018, 2019, 2025) and IPFS (2020, 2023, 2025) have all been shown eclipsable with a few hundred to a few thousand addresses ([Heilman et al.](https://eprint.iacr.org/2015/263.pdf); [Henningsen et al.](https://arxiv.org/pdf/1908.10141); [Shi et al.](https://arxiv.org/pdf/2601.16560); [Sridhar et al.](https://arxiv.org/abs/2307.12212)).
- **The defences:** keep long-lived contacts over new ones, bucket peers by IP prefix, cap peers per subnet, persist anchor connections across restarts, look up over disjoint paths, and make outbound connections the attacker cannot choose.
- **As of December 18, 2026:** IPFS DHT lookups average about 0.3 s and publishes fell from about 14 s to under 1 s with Kubo 0.39's optimistic provide ([ProbeLab, Jul 2026](https://discuss.ipfs.tech/t/probelab-s-notable-ipfs-performance-results-week-29-2026/20276)); Ethereum's execution clients are moving from discv4 to discv5, with discv4 planned off by default by Glamsterdam ([tracker](https://notes.ethereum.org/@cskiraly/el-discovery-v5-tracker)); a 2025 attack on Geth's discv4 path still had no released fix when published ([Shi et al.](https://arxiv.org/pdf/2601.16560)).

## ***The Problem***

---

*A datacenter cluster finds its members through a registry it trusts. An open network has no such thing, so discovery has to be done by the same untrusted peers it is meant to find, and it has to keep working while a large share of them come and go every minute.*

In a datacenter, [[Service Discovery]] reads from DNS, a registry or a control plane, and [[Gossip and Membership|membership]] gossip assumes every member is run by the same operator. An open peer-to-peer network breaks every one of those assumptions:

- **No authority.** Nobody runs the member list. A new node knows a handful of hard-coded *bootnodes* and must learn the rest from whoever answers.
- **Scale and churn.** The IPFS Amino DHT sees about 23,000 to 25,000 distinct server IPs and about 400,000 client nodes per week ([ProbeLab, Jul 2026](https://discuss.ipfs.tech/t/probelab-s-notable-ipfs-performance-results-week-29-2026/20276)). In a 2019 Ethereum measurement, 90.26% of connections lasted under 60 seconds ([Henningsen et al.](https://arxiv.org/pdf/1908.10141)). No node can know everyone, and whatever it knows goes stale.
- **Free identities.** A node ID is a key pair, so one machine can be thousands of "peers". The protocol cannot count votes or trust majorities of IDs.
- **Pollution.** Several networks share one discovery DHT. A 2024 crawl of Ethereum's discv4 found that only 24.5% of peers had the correct mainnet configuration, and it took on average 947 dial attempts to reach a useful live peer ([Luo, 2025](https://arxiv.org/html/2501.16236v1)).

Discovery has three jobs: *find a random sample of live peers* (to join a mesh), *find the peers responsible for something* (a key, a file, a subnet), and *do both without letting an attacker choose the answer*. Kademlia answers the first two well. The third is still being fought over.

## ***Foundations***

---

*Three ideas carry the rest of the note: why a structured overlay beats flooding, why XOR is a good distance, and why the bootstrap step is where attacks start.*

### Structured vs Unstructured Overlays

An **overlay** is a network of logical links (who knows whom) laid over the internet. In an **unstructured** overlay such as Gnutella or Bitcoin's address gossip, any node may link to any other, and a search floods or random-walks; finding a rare item can touch most of the network. In a **structured** overlay, IDs fix who links to whom, so a search can be routed. A **distributed hash table (DHT)** is a structured overlay that maps a key to the nodes whose IDs are closest to it, the same idea as [[Partitioning#Consistent Hashing|consistent hashing]] in a datacenter but with no node knowing the whole ring.

| | Unstructured | Structured (DHT) |
|---|---|---|
| Links | Arbitrary, often random | Fixed by ID distance |
| Find a specific key | Flood or random walk; may miss | $O(\log n)$ routed hops |
| Random peer sample | Natural | A lookup for a random ID |
| Attack surface | Address table poisoning | Also ID placement next to targets |
| Examples | Bitcoin addrman, Gnutella | Chord, Pastry, Kademlia, discv5 |

### The XOR Metric

Kademlia gives every node and key a 160-bit ID (256-bit in libp2p and discv5) and defines distance as bitwise XOR read as an integer ([Maymounkov and Mazières](https://pdos.csail.mit.edu/6.824/papers/kademlia.pdf); [Kad-DHT spec](https://github.com/xiguamee/specs/blob/master/kad-dht/README.md)):

$$
d(x, y) = x \oplus y, \qquad \text{bucket}(x, y) = \lfloor \log_2 d(x, y) \rfloor
$$

*In plain English:* the distance between two IDs is decided by the first bit where they differ; sharing a longer prefix means being closer. The bucket index is the position of that first differing bit, counted from the right.

XOR is a true metric ($d(x,x)=0$, symmetric, triangle inequality) and it is *unidirectional*: for any $x$ and distance $\Delta$ there is exactly one $y$ with $d(x,y)=\Delta$, so lookups for the same key from anywhere converge onto the same nodes, which makes caching along the path work. Symmetry also means a node hears queries from the same kind of nodes it keeps in its table, so normal traffic keeps the table fresh ([paper](https://pdos.csail.mit.edu/6.824/papers/kademlia.pdf)).

**Worked example (4-bit IDs).** Node A = `0011` looks up key K = `1110`.

| Hop | Node asked | Its distance to K | What it returns |
|---|---|---|---|
| 0 | A = `0011` | `0011` ⊕ `1110` = `1101` = 13 | A's own bucket 3 (first bit differs) holds B = `1000` |
| 1 | B = `1000` | `0110` = 6 | B's bucket 2 (nodes `11xx`) holds C = `1101` |
| 2 | C = `1101` | `0011` = 3 | C's bucket 1 (nodes `111x`) holds D = `1111` |
| 3 | D = `1111` | `0001` = 1 | D knows `1110` if it exists, else D is closest |

Each hop fixes at least one more leading bit, so the distance at least halves: 13, 6, 3, 1. With $n$ nodes spread evenly, only about $\log_2 n$ buckets are non-empty, which bounds the hops ([paper](https://pdos.csail.mit.edu/6.824/papers/kademlia.pdf)).

### Sybils, Eclipses and the Bootstrap Problem

A **Sybil attack** is one party running many identities. An **eclipse attack** uses them to occupy every connection of a victim, so it sees only what the attacker forwards: double spends, a private fork, censored data, or silence ([Heilman et al.](https://eprint.iacr.org/2015/263.pdf)). In a DHT there is a second form: placing Sybil IDs *next to a key* so that lookups for it end at attackers, which censors that key for everyone ([Sridhar et al.](https://arxiv.org/abs/2307.12212)).

Both attacks lean on the same weakness: a node's view of the network is built from what peers tell it. The moments it trusts most are the riskiest: the first contact through bootnodes, and a **restart**, when it rebuilds connections from a stored table the attacker may have filled. The [[Failure Models|failure model]] is a [[Byzantine Fault Tolerance|Byzantine]] one with a twist: the attacker cannot forge signatures but can choose how many identities it has and where they sit.

## ***How We Got Here***

---

*DHTs came out of 2001's academic burst after Napster; Kademlia won in practice because it is simple and tolerates churn. The last decade has been about the attacks it invites.*

```mermaid
timeline
    title Peer discovery and DHTs
    2001 : Chord, Pastry, CAN and Tapestry structured overlays
    2002 : Kademlia (XOR metric, k-buckets)
    2000s : BitTorrent Mainline DHT (BEP 5), eMule Kad
    2007 : S/Kademlia hardens lookups
    2015 : Eclipse attacks on Bitcoin, countermeasures in Bitcoin Core 0.10.1
    2018 : Low-resource eclipse on Ethereum, Geth 1.8.0 subnet limits
    2019 : False-friends eclipse, Geth 1.9.0 fixes
    2020 : IPFS eclipse (CVE-2020-10937)
    2021 : Bitcoin Core 0.21 anchors survive restarts
    2024 : IPFS content censorship and region-based detection (NDSS)
    2025 : Active Sybil attack beats detection; Geth discv4 eclipse with 720 IPs
    2026 : Optimistic provide default in Kubo; Bitcoin Core 31 embeds asmap; EL clients turn on discv5
```

- **2001, the structured overlays.** CAN, Chord, Pastry and Tapestry "brought attention to DHTs" in 2001 ([Wikipedia](https://en.wikipedia.org/wiki/Distributed_hash_table)), showing routing in a logarithmic number of hops without a central index.
- **2002, Kademlia.** XOR made routing tables symmetric and let a node learn contacts from the queries it receives. Two design choices stood out: parallel lookups (α requests in flight) that route around slow or dead nodes, and a bucket rule that keeps old contacts, because in Gnutella traces "the longer a node has been up, the more likely it is to remain up another hour" ([paper](https://pdos.csail.mit.edu/6.824/papers/kademlia.pdf)).
- **Deployment.** BitTorrent's Mainline DHT (BEP 5) used buckets of 8 and tokens bound to the requester's IP for announcements ([BEP 5](https://www.bittorrent.org/beps/bep_0005.html)). eMule's Kad, IPFS and Ethereum followed.
- **2007, S/Kademlia.** Baumgart and Mies tied IDs to public keys behind crypto puzzles, signed messages, and spread lookups over disjoint paths ([slides](https://telematics.tm.kit.edu/publications/Files/267/SKademlia_slides_2007.pdf)).
- **2015 to 2025, eclipse papers.** Each forced concrete changes: Bitcoin's address manager (2015), Geth's discovery table (2018, 2019), IPFS's routing table (2020) and lookups (2023 onward). See [[#Eclipse Attacks and Peer Selection|Eclipse Attacks and Peer Selection]].
- **2020 onward, discovery as a service for other protocols.** Ethereum's discv5 turned the DHT into a store of signed node records used to find peers with particular roles, not to store data.

## ***How It Works***

---

*Kademlia is four RPCs, a bucket rule and a lookup loop; every deployed system tunes the same parts. The security story sits on top: who gets into your buckets, and who gets your connections.*

### k-Buckets and the Keep-the-Old Rule

For each distance range $[2^i, 2^{i+1})$ a node keeps a **k-bucket** of up to $k$ contacts (IP, port, ID), ordered by when last seen. The paper suggests $k = 20$; BEP 5 uses 8; libp2p uses 20; discv5 uses 16 ([paper](https://pdos.csail.mit.edu/6.824/papers/kademlia.pdf); [BEP 5](https://www.bittorrent.org/beps/bep_0005.html); [Kad-DHT](https://github.com/xiguamee/specs/blob/master/kad-dht/README.md); [discv5 theory](https://github.com/ethereum/devp2p/blob/master/discv5/discv5-theory.md)).

When a new node contacts us and its bucket is full, we ping the **least-recently-seen** entry. If it answers, it stays (moved to the tail) and the newcomer is dropped; only if it fails is it replaced. Two reasons: long-lived nodes are the most likely to stay up, and an attacker flooding the network with fresh identities cannot flush an established table ([paper](https://pdos.csail.mit.edu/6.824/papers/kademlia.pdf)). discv5 adds a **replacement cache** per bucket so a dead entry can be replaced at once, and forbids relaying nodes whose liveness was never checked ([discv5 theory](https://github.com/ethereum/devp2p/blob/master/discv5/discv5-theory.md)).

Buckets that see no traffic for an hour are **refreshed** by looking up a random ID in their range ([paper](https://pdos.csail.mit.edu/6.824/papers/kademlia.pdf)); libp2p also re-runs a bootstrap every 5 minutes by default, looking up random IDs and its own ID ([Kad-DHT](https://github.com/xiguamee/specs/blob/master/kad-dht/README.md)).

**How many buckets fill?** Bucket $i$ covers a fraction $2^{i}/2^{m}$ of an $m$-bit space, so with $n$ nodes it expects $n \cdot 2^{i-m}$ of them. For $n = 25{,}000$ (about Amino's server count), buckets with $i < m - 15$ expect under one node, so only the top 15 or so buckets hold anyone. Bucket $m-j$ expects $n/2^j$ nodes, which is at least 20 only for $j \le 10$, so about 10 buckets are full at $k = 20$ and the other 5 are partly filled.

### Iterative Lookup

The core operation is `FIND_NODE(target)`: return the $k$ closest contacts you know. A lookup is a loop run by the initiator ([paper](https://pdos.csail.mit.edu/6.824/papers/kademlia.pdf); [Kad-DHT](https://github.com/xiguamee/specs/blob/master/kad-dht/README.md)):

1. Seed a candidate list with the $k$ closest contacts from your own table.
2. Send `FIND_NODE` to the α closest candidates not yet asked (α = 3 in the paper, libp2p and discv5).
3. Merge each reply into the list, keeping it sorted by distance. As soon as any reply returns, send the next request, keeping α in flight.
4. Stop when the $k$ closest candidates have all been asked and have answered.

```mermaid
sequenceDiagram
    autonumber
    participant A as Initiator A
    participant P1 as Peer (dist 13)
    participant P2 as Peer (dist 9)
    participant P3 as Peer (dist 6)
    participant Q as Closer peer (dist 3)
    Note over A: α = 3 requests in flight
    par
        A->>P1: FIND_NODE(K)
        A->>P2: FIND_NODE(K)
        A->>P3: FIND_NODE(K)
    end
    P3-->>A: k closest it knows (includes Q)
    A->>Q: FIND_NODE(K)  (refill to α in flight)
    P1-->>A: contacts (none closer)
    Q-->>A: contacts at dist 1 and 2
    Note over A: stop when the k closest seen have all answered
```

Parallelism is why Kademlia tolerates churn: a dead or slow peer just costs a timeout on one of α paths. In IPFS's Amino DHT the average lookup took just over 0.3 s through May and June 2026 ([ProbeLab](https://discuss.ipfs.tech/t/probelab-s-notable-ipfs-performance-results-week-29-2026/20276)).

discv5 asks by distance instead of by target: `FINDNODE [d]` requests the nodes in bucket $d$ of the remote table, and retries with $d+1$ if few come back ([discv5 theory](https://github.com/ethereum/devp2p/blob/master/discv5/discv5-theory.md)). That lets crawlers sweep the whole network quickly: a 2024 crawler mapped about 50,000 records and about 20,000 connectable nodes in about 55 seconds ([Kiraly](https://ethresear.ch/t/crawling-the-ethereum-discv5-network-fast/20962)).

### Storing Values and Provider Records

`STORE` puts a key/value pair on the $k$ nodes closest to the key; `FIND_VALUE` is `FIND_NODE` that stops early if a node has the value. In the original paper every node republishes its pairs hourly, publishers republish every 24 hours, unrefreshed pairs expire after 24 hours, and after a successful lookup the requester caches the value at the closest node that lacked it ([paper](https://pdos.csail.mit.edu/6.824/papers/kademlia.pdf)). That hourly republish is a crude form of [[Anti-Entropy and Repair|anti-entropy]] against churn.

IPFS stores pointers, not files. A **provider record** says "peer P has content CID": `ADD_PROVIDER` sends it to the 20 closest peers to the CID, `GET_PROVIDERS` finds it. IPFS republishes provider records every 22 hours and expires them after 48 hours; only server-mode nodes (publicly reachable ones that advertise the protocol) enter routing tables, so phones and NATed laptops run as clients ([Kad-DHT](https://github.com/xiguamee/specs/blob/master/kad-dht/README.md)). Values use a quorum: a `GET_VALUE` stops after $Q$ answers, picks the best with a validator and corrects stale peers ([Kad-DHT](https://github.com/xiguamee/specs/blob/master/kad-dht/README.md)).

**Optimistic provide.** A publish used to wait for a full lookup to confirm the 20 closest peers, a median of about 20 seconds. ProbeLab's optimistic provide estimates the network size from the routing table's own refresh lookups and stores a record as soon as a peer is, with 90% confidence, among the 20 closest; it ends the walk when the current set's average distance falls below the expected distance of a 10.5th-closest peer. It became the default in Kubo 0.39.0 and cut average publish latency from about 15 s to about 0.7 s ([ProbeLab, Mar 2026](https://probelab.io/blog/optimistic-provide/)).

**Worked example (estimating "close enough").** With $n$ IDs uniform in $[0,1)$, the $j$-th closest to a key sits at expected distance $j/(n+1)$. For $n = 25{,}000$ servers, the 20th-closest is expected at about $20/25{,}001 \approx 8.0\times10^{-4}$ of the ID space. A peer found at $3\times10^{-4}$ is very likely in the top 20, so the record goes there at once instead of after more rounds. A wrong size estimate is the risk: underestimate $n$ and records land too far out.

### Secure Kademlia: Hardening the Lookup

S/Kademlia keeps the protocol and changes who can join and how lookups trust answers ([slides](https://telematics.tm.kit.edu/publications/Files/267/SKademlia_slides_2007.pdf)):

- **IDs are costly and unchosen.** NodeID = H(public key), with crypto puzzles so that minting many IDs (Sybil) or picking an ID next to a target (eclipse) costs work.
- **Signed messages.** A weak signature over timestamp, IP and port for `PING` and `FIND_NODE`; a full message signature for storage.
- **Disjoint paths.** Split the $k$ starting contacts across $d$ independent lookups that never share a node. One honest path is enough. In their simulation (10,000 nodes, $k = 16$, no churn) 99% of lookups succeeded even with 25% adversarial nodes.
- **Sibling list.** Keep more than $5s$ nearest neighbours so a node reliably knows the $s$ nodes that should replicate keys near it.

Disjoint paths are the piece that stuck: discv5 lists them as an option ([discv5 theory](https://github.com/ethereum/devp2p/blob/master/discv5/discv5-theory.md)), and a 2025 IPFS study restored 100% retrieval under its attack by combining region-wide storage with disjoint lookups ([de Moura Netto et al.](https://arxiv.org/html/2505.01139v1)). Crypto puzzles mostly did not stick, since honest phones pay the same cost as an attacker's servers.

### discv5: A DHT of Signed Node Records

Ethereum's discv5 (v5.1) is a Kademlia over UDP that stores only **node records**, not arbitrary values ([discv5 overview](https://github.com/ethereum/devp2p/blob/6b0abc3d956a626c28dce1307ee9f546db17b6bd/discv5/discv5.md)):

- **ENR (Ethereum Node Record).** A signed key/value document: IP, ports, public key, a sequence number that rises on every change, and protocol-specific fields. Consensus clients add an `eth2` fork ID, subnet bitfields (`attnets`, `syncnets`) and, since Fulu, `cgc` (custody group count) and `nfd` (next fork digest) ([Fulu p2p spec](https://ethereum.github.io/consensus-specs/specs/fulu/p2p-interface)). Because records are signed, a peer can relay a record without being able to alter it.
- **Encrypted sessions.** A first packet with random content triggers a `WHOAREYOU` challenge carrying a nonce and the record sequence number. The initiator answers with an ephemeral key and a signature over the challenge; both derive AES-GCM session keys with ECDH and HKDF. Sessions are keyed by node ID *and* IP/port to stop spoofing ([discv5 theory](https://github.com/ethereum/devp2p/blob/master/discv5/discv5-theory.md)). Passive observers cannot see which records or topics you look up.
- **Table rules.** Buckets of 16 indexed by log distance 0 to 255, least-recently-seen first, random liveness pings, replacement cache ([discv5 theory](https://github.com/ethereum/devp2p/blob/master/discv5/discv5-theory.md)). The Rust implementation used by Lighthouse adds address checks: a record whose IP does not match the packet's source is answered but not added to the table ([discv5 crate](https://docs.rs/crate/discv5/0.11.0)).
- **Topic advertisement (still a draft).** Nodes register ads `[topic, ENR]` at registrars near the topic's ID. Ads live 15 minutes in a cache of 1,000; a registrar hands out *tickets* with a waiting time that grows as the cache fills and as the advertiser's IP prefix is overrepresented:

$$
w(ad) = E \cdot \frac{1}{(1 - c/C)^{P_{occ}}} \cdot \left(\frac{c(ad.service)}{c} + score(ad.IP) + G\right)
$$

*In plain English:* the wait $w$ starts from the ad lifetime $E$ = 15 min, grows steeply as the cache occupancy $c$ approaches capacity $C$ = 1,000 (exponent $P_{occ}$ = 10), and grows with how much of the cache one topic already holds and how crowded the advertiser's IP neighbourhood is ([discv5 theory](https://github.com/ethereum/devp2p/blob/master/discv5/discv5-theory.md)). **Example:** at half occupancy ($c/C = 0.5$) the first factor is $2^{10} = 1{,}024$; at 10% it is about $2.9$. A spammer filling the cache from one /24 pushes its own waits up fastest. Part of the ticket rule (the retry window δ) is still marked TBD in the spec.

### Finding Peers by Role: Subnets and Custody

Beyond "any live peer", Ethereum nodes need peers that carry specific [[Gossipsub and Its Successors|gossipsub]] topics: attestation subnets, sync-committee subnets and, since PeerDAS, 128 data-column subnets ([Fulu p2p spec](https://ethereum.github.io/consensus-specs/specs/fulu/p2p-interface)). Without working topic ads, clients do it the blunt way: crawl discv5 with random lookups and filter ENRs by their bitfields or `cgc`.

PeerDAS makes the filter easier because custody is a deterministic function of the node ID plus the advertised count, so anyone can compute which columns a peer should hold (see [[Data Availability Sampling]]). The open question is how many peers you need to cover all columns. Covering 128 subnets is a coupon-collector problem: a simulation found that with 128 subnets and custody 16 per peer, a node needs about 25.9 peers on average, not the naive 128/16 = 8 ([pop, Ethereum notes](https://notes.ethereum.org/@pop/peer-count-peerdas)). The consensus-specs issue that tracked target peer counts and custody values was closed as stale in June 2025 without final numbers ([issue #3652](https://www.github.com/ethereum/consensus-specs/issues/3652)).

$$
E[\text{uncovered after } m \text{ peers}] = N\left(1 - \frac{C}{N}\right)^{m}
$$

*In plain English:* if each peer custodies $C$ of $N$ subnets at random, a given subnet is missed by one peer with probability $1 - C/N$, so after $m$ peers the expected number of subnets nobody covers falls geometrically. **Example:** $N = 128$, $C = 16$: after 26 peers, $128 \times 0.875^{26} \approx 4$ subnets are still uncovered; it takes about 42 peers to push that below one half. The cited simulation's 25.9 is lower than this fully random estimate; it followed the custody assignment of the spec it cited, which was not checked for this note, so treat both as rough. Either way, the count grows much faster than $N/C$, and a node custodying only the minimum 4 columns needs far more peers to see every column.

### Eclipse Attacks and Peer Selection

*Finding peers is half the job; deciding which of them get your few connections is the other half, and it is where eclipses are won or lost.*

**Bitcoin, 2015.** Bitcoin has no DHT: nodes gossip addresses into an address manager with a *tried* table (64 buckets of 64) and a *new* table (256 buckets of 64), bucketed by /16 group, and make 8 outbound connections while accepting up to 117 inbound. Heilman et al. showed about 4,600 bot IPs could eclipse a node with over 85% probability in their worst case, live tests with 400 bots succeeded about 84% of the time, and an attacker owning 32 /24 blocks could do it too. Of their ten countermeasures, deterministic random eviction, random selection and more buckets shipped in Bitcoin Core 0.10.1; test-before-evict and feeler connections came as the authors' patch ([Heilman et al.](https://eprint.iacr.org/2015/263.pdf)).

**Bitcoin since.** Two outbound **block-relay-only** connections (blocks only, no transactions or addresses, so they leak little topology) were added, and since 0.21 those two are saved to `anchors.dat` at shutdown and redialled first on restart, which defeats the restart-and-reconnect step of an eclipse; they do not help against an attacker who fills your inbound slots ([Bitcoin Core Review Club](https://bitcoincore.reviews/17428); [0.21.0 notes](https://bitcoincore.org/en/releases/0.21.0)). **asmap** buckets peers by the network operator (autonomous system) instead of /16, so one hosting company cannot fill many buckets; Bitcoin Core 31.0 (April 2026) embeds the map for the first time but leaves it off by default ([31.0 notes](https://bitcoincore.org/en/releases/31.0/)).

**Ethereum discv4, 2018 and 2019.** Marcus et al. eclipsed recently restarted Geth nodes by flooding the discovery table with Sybil IDs, which cost only key pairs. Geth 1.8.0 cut the table to 17 buckets and capped it at 2 nodes per /24 per bucket and 10 per /24 overall. Henningsen et al.'s "false friends" attack still needed only two hosts in distinct /24s: it filled 17 inbound slots and planted one node per bucket, and against restarted victims 45 of 50 attempts succeeded within 24 hours. Geth 1.9.0 raised the connection limit from 25 to 50, drew random peers from the whole table, and made repeat inbound attempts from one IP wait 30 seconds ([Henningsen et al.](https://arxiv.org/pdf/1908.10141)).

**Ethereum discv4, 2025.** Shi et al. combined five steps against Geth 1.14.3: poison the stored discovery table so attackers load at restart, poison the official DNS peer list, occupy idle inbound slots across the network, then hijack outbound and inbound connections after the target restarts. It took 304 public IPs on Sepolia and 720 for mainnet; discovery-table occupancy reached 91.5% to 97.4%, outbound hijacking succeeded 19 of 20 times on Sepolia after slot occupation, and over 80% of about 2,000 scanned nodes had at most 10 free inbound slots. The authors disclosed it; Ethereum's security team acknowledged it, with no fix released at the time of writing ([Shi et al.](https://arxiv.org/pdf/2601.16560)).

**IPFS.** Prünster et al. eclipsed arbitrary IPFS nodes "with moderate effort and limited resources" (CVE-2020-10937); mitigations shipped after disclosure ([Prünster et al.](https://arxiv.org/abs/2011.00874)). Sridhar et al. (NDSS 2024) then showed **content censorship**: Sybils placed next to a CID intercept its provider records. Their detector compares the observed distribution of peer IDs near a key against the expected one (a K-L divergence test) and, on alarm, widens storage to a region; it detected 99.6% of attacks and mitigated all detected ones ([Sridhar et al.](https://arxiv.org/abs/2307.12212)). A 2025 *active* attack keeps Sybils just under the detection threshold and answers lookups with fake provider records, exploiting Kubo's habit of stopping after ten records; it denied content in about 80% of lookups. Storing records across the whole close region (SR-DHT-Store) plus a 200-record limit or disjoint paths restored 100% retrieval ([de Moura Netto et al.](https://arxiv.org/html/2505.01139v1)). ProbeLab now publishes keyspace-density charts; in mid-2026 some depth-6 regions crossed its risk line, which on inspection looked like mild, spread-out density rather than targeted clustering ([ProbeLab, Jul 2026](https://discuss.ipfs.tech/t/probelab-s-notable-ipfs-performance-results-week-29-2026/20276)).

**The defensive toolbox**, as it stands across these systems:

| Defence | What it stops | Where |
|---|---|---|
| Keep old contacts (LRU ping-before-evict) | Flushing a table with fresh Sybils | Kademlia, all DHTs |
| Bucket by IP prefix or AS; per-subnet caps | One operator filling many slots | Bitcoin addrman, asmap; Geth (2 per /24 per bucket, 10 per table) |
| Anchors across restarts | Restart-then-reconnect eclipses | Bitcoin Core 0.21+ |
| Feeler connections, test-before-evict | Stale or attacker-filled tried tables | Bitcoin Core |
| More outbound, random selection over whole table | Biased peer picks | Geth 1.9.0, Bitcoin |
| Outbound quotas inside the mesh | An eclipse through inbound-only peers | gossipsub $D_{out}$ ([[Gossipsub and Its Successors#v1.1: Peer Scoring and Hardening|gossipsub v1.1]]) |
| Disjoint lookup paths | Adversarial routing | S/Kademlia, optional in discv5 |
| Region-wide storage, keyspace density checks | Sybils next to a key | IPFS research, ProbeLab monitoring |
| Signed records, sessions bound to IP | Forged or relayed-and-altered records | discv5 |

None of these makes an identity costly. They make attacker identities *less useful*: confined by network prefix, outlasted by old contacts, or outvoted by paths the attacker does not sit on. Once peers are connected, [[Gossipsub and Its Successors#Sybils and Eclipses|gossipsub's peer scoring]] takes over the job of telling honest from unhelpful peers by behaviour.

### The Designs Side by Side

| | Kademlia (2002) | BitTorrent Mainline | libp2p Kad-DHT (IPFS) | Ethereum discv5 |
|---|---|---|---|---|
| ID size | 160 bits | 160 bits | 256 bits (SHA-256 of key) | 256 bits |
| Bucket size $k$ | 20 (example) | 8 | 20 | 16 |
| Lookup parallelism α | 3 (example) | Implementation | 3 | Typically 3 |
| Stores | Values | Peer lists per infohash | Values, provider records | Node records only |
| Record lifetime | 24 h, hourly republish | Tokens valid ~10 min | Providers 48 h, republish 22 h | ENR with sequence number |
| Transport | UDP | UDP | libp2p streams | UDP, encrypted sessions |
| Anti-Sybil measure | Keep-old buckets | IP-bound tokens | Server/client split; region checks (research) | IP checks, signed records, IP-scored ad waits |

Sources: [paper](https://pdos.csail.mit.edu/6.824/papers/kademlia.pdf), [BEP 5](https://www.bittorrent.org/beps/bep_0005.html), [Kad-DHT](https://github.com/xiguamee/specs/blob/master/kad-dht/README.md), [discv5 theory](https://github.com/ethereum/devp2p/blob/master/discv5/discv5-theory.md).

## ***Where It Is Now***

---

*As of December 18, 2026, the protocols are stable and the work is in operations and hardening: faster publishing on IPFS, Ethereum moving every client onto discv5, and eclipse fixes that still lag the papers.*

- **IPFS Amino DHT.** About 23,000 to 25,000 distinct server IPs and about 400,000 client nodes seen per week in May and June 2026, after a spike to about 525,000 clients in late April; average lookup just above 0.3 s ([ProbeLab, Jul 2026](https://discuss.ipfs.tech/t/probelab-s-notable-ipfs-performance-results-week-29-2026/20276); [Apr 2026](https://discuss.ipfs.tech/t/probelabs-notable-ipfs-performance-results-week-18-2026/20107)). Optimistic provide, default since Kubo 0.39.0, brought publishes under a second ([ProbeLab, Mar 2026](https://probelab.io/blog/optimistic-provide/)). Kubo 0.42 added `ipfs provide once`, per-peer timeouts on provider sends so one dead peer cannot stall a reprovide cycle (go-libp2p-kad-dht 0.40.0), and clearer settings for turning reproviding off ([changelog](https://raw.githubusercontent.com/ipfs/kubo/master/docs/changelogs/v0.42.md)).
- **Ethereum execution layer.** Geth (1.14.9+), Nimbus and Erigon (3.3.3+) run discv5 by default; Besu, Nethermind and Reth support it but had it off in their releases. The tracker set January 2026 deadlines for support and default-on, with discv4 off by default by Glamsterdam ([EL discv5 tracker](https://notes.ethereum.org/@cskiraly/el-discovery-v5-tracker)). Moving off discv4 also moves away from the table that the 2018, 2019 and 2025 attacks targeted, though the 2025 attack's DNS-list and inbound-slot steps do not depend on the discovery protocol ([Shi et al.](https://arxiv.org/pdf/2601.16560)).
- **Ethereum consensus layer.** discv5 with `cgc` and `nfd` in ENRs is how PeerDAS nodes find custody peers since Fusaka (December 2025) ([Fulu p2p spec](https://ethereum.github.io/consensus-specs/specs/fulu/p2p-interface)). Topic advertisement remains a draft, so subnet discovery is still crawl-and-filter. The Rust discv5 crate used by Lighthouse released 0.11.0 in June and 0.12.0 in September 2026 ([docs.rs](https://docs.rs/crate/discv5/0.11.0)).
- **Bitcoin.** Bitcoin Core 31.0 (April 19, 2026) ships embedded asmap data, still opt-in (`-asmap`), and adds `-privatebroadcast` to send your own transactions only over Tor or I2P, one connection per transaction ([31.0 notes](https://bitcoincore.org/en/releases/31.0/)); compare Dandelion in [[Validator Network Anonymity#Dandelion and Dandelion++|Validator Network Anonymity]].
- **Research.** Active Sybil attacks against DHT detection (2025) and the Geth discv4 eclipse (2025) are the newest results on the attack side; region-wide storage and disjoint paths are the newest on the defence side ([de Moura Netto et al.](https://arxiv.org/html/2505.01139v1); [Shi et al.](https://arxiv.org/pdf/2601.16560)).

## ***Trade-offs & Open Problems***

---

*Every knob trades freshness against stability or openness against Sybil resistance, and identity cost, the one fix that would end the arms race, conflicts with letting anyone join.*

| Choice | Gain | Cost |
|---|---|---|
| Larger $k$ | More replicas, more lookup redundancy | More state, more traffic per store |
| Higher α | Lower latency under churn | More messages; easier to amplify |
| Keep old contacts | Sybil flooding cannot flush tables | Slow to learn new honest nodes; old attacker nodes stay too |
| Per-prefix caps | One operator cannot dominate | Honest nodes behind CGNAT or in one cloud region get cut |
| Anchors | Restart eclipses fail | A malicious anchor is redialled every restart |
| Optimistic stores | Sub-second publishes | Depends on a network-size estimate; wrong guesses misplace records |
| Encrypted discovery | Lookups hidden from passive observers | Harder to debug and measure |

- **Identity cost.** Crypto puzzles cost honest phones as much as attacker servers; stake-weighted identities exist only where there is stake. Most networks settle for making extra identities less useful rather than costly.
- **Anchors and crash loops.** If an anchor peer can crash the victim, the victim reconnects to it on every restart. Dropping anchors after unclean exits fixes that but helps an attacker who can force unclean shutdowns ([Review Club](https://bitcoincore.reviews/17428)).
- **Inbound slot starvation.** Anchors and outbound quotas do not stop an attacker who fills free inbound slots network-wide, the step that made the 2025 Geth attack reliable ([Shi et al.](https://arxiv.org/pdf/2601.16560)).
- **Detection is an arms race.** Density tests against Sybils near a key were beaten within a year by attackers who stay under the threshold ([de Moura Netto et al.](https://arxiv.org/html/2505.01139v1)); defences that do not depend on detection (region storage, disjoint paths) look sturdier but cost more traffic.
- **Topic discovery.** discv5's ticket design is still not finished, so role-based discovery (subnets, custody) uses random crawling, which wastes traffic and is easy to bias when attackers advertise rare roles.
- **Shared DHTs.** Many networks share one discovery DHT, so most contacts are useless to a given chain ([Luo](https://arxiv.org/html/2501.16236v1)), and a busy neighbour network crowds out yours.
- **Peer counts for sampling.** How many peers PeerDAS nodes need for full column coverage, especially as column counts grow, has no settled answer ([issue #3652](https://www.github.com/ethereum/consensus-specs/issues/3652)).
- **Privacy.** Discovery reveals which IP runs which node and roles, which is the starting point for deanonymizing validators (see [[Validator Network Anonymity]]) and for the leader-targeting attacks that [[Secret Leader Election]] tries to stop.

## ***Resources***

---

*Start with the Kademlia paper and the libp2p spec; then read the eclipse papers in order to see how each defence came about.*

**Papers and specs**
- [Distributed hash table](https://en.wikipedia.org/wiki/Distributed_hash_table): Wikipedia overview and history.
- [Kademlia: A Peer-to-Peer Information System Based on the XOR Metric](https://pdos.csail.mit.edu/6.824/papers/kademlia.pdf): Maymounkov and Mazières, IPTPS 2002.
- [BEP 5: DHT Protocol](https://www.bittorrent.org/beps/bep_0005.html): BitTorrent's Mainline DHT.
- [libp2p Kademlia DHT specification](https://github.com/xiguamee/specs/blob/master/kad-dht/README.md): parameters, provider records, client/server mode (fork of the libp2p specs repo).
- [S/Kademlia slides](https://telematics.tm.kit.edu/publications/Files/267/SKademlia_slides_2007.pdf): Baumgart and Mies, ICPADS 2007.
- [discv5 overview](https://github.com/ethereum/devp2p/blob/6b0abc3d956a626c28dce1307ee9f546db17b6bd/discv5/discv5.md) and [discv5 theory](https://github.com/ethereum/devp2p/blob/master/discv5/discv5-theory.md): Ethereum's Node Discovery v5.1.
- [Fulu p2p interface](https://ethereum.github.io/consensus-specs/specs/fulu/p2p-interface): ENR fields `cgc` and `nfd`.

**Attacks and defences**
- [Eclipse Attacks on Bitcoin's Peer-to-Peer Network](https://eprint.iacr.org/2015/263.pdf): Heilman, Kendler, Zohar, Goldberg, USENIX Security 2015.
- [Eclipsing Ethereum Peers with False Friends](https://arxiv.org/pdf/1908.10141): Henningsen, Teunis, Florian, Scheuermann, 2019; also summarises Marcus et al. 2018.
- [Eclipse Attacks on Ethereum's Peer-to-Peer Network](https://arxiv.org/pdf/2601.16560): Shi et al., 2025 measurements.
- [Total Eclipse of the Heart: Disrupting the InterPlanetary File System](https://arxiv.org/abs/2011.00874): Prünster et al., USENIX Security 2022.
- [Content Censorship in the InterPlanetary File System](https://arxiv.org/abs/2307.12212): Sridhar et al., NDSS 2024.
- [Active Sybil Attack and Efficient Defense Strategy in IPFS DHT](https://arxiv.org/html/2505.01139v1): de Moura Netto, Cholez, Ignat, 2025.
- [Bitcoin Core Review Club #17428](https://bitcoincore.reviews/17428): block-relay-only anchors.

**Measurements and operations**
- [Optimistic Provide](https://probelab.io/blog/optimistic-provide/): ProbeLab, March 2026.
- [ProbeLab weekly results, week 29 2026](https://discuss.ipfs.tech/t/probelab-s-notable-ipfs-performance-results-week-29-2026/20276) and [week 18 2026](https://discuss.ipfs.tech/t/probelabs-notable-ipfs-performance-results-week-18-2026/20107).
- [Crawling the Ethereum discv5 network, fast](https://ethresear.ch/t/crawling-the-ethereum-discv5-network-fast/20962): Kiraly, November 2024.
- [Unveiling Ethereum's P2P Network](https://arxiv.org/html/2501.16236v1): Luo, 2025, discv4 pollution.
- [EL discovery v5 tracker](https://notes.ethereum.org/@cskiraly/el-discovery-v5-tracker): client status.
- [Peer count for PeerDAS](https://notes.ethereum.org/@pop/peer-count-peerdas): coverage simulation.

## ***Related Notes***

---

*Discovery feeds the gossip meshes and sampling networks above it, and its datacenter cousins solve the same problem with a trusted registry.*

- [[Gossipsub and Its Successors]]: the mesh built from discovered peers, and its peer scoring and outbound quotas.
- [[Gossip and Membership]]: membership for trusted clusters (SWIM, Plumtree), without Sybils.
- [[Service Discovery]]: the datacenter version, with a registry.
- [[Partitioning]]: consistent hashing, the trusted-cluster cousin of a DHT.
- [[Data Availability Sampling]]: PeerDAS custody that discovery has to find.
- [[Byzantine Fault Tolerance]] and [[Failure Models]]: the adversary model.
- [[Anti-Entropy and Repair]]: republishing as repair against churn.
- [[Secret Leader Election]]: hiding who leads, which discovery can undermine.
- [[Recursive Proof Aggregation]]: aggregation trees built over discovered peers.
- [[Proof-of-Stake Consensus]]: what an eclipsed validator loses.
- [[Virtual Actors]]: Orleans's one-hop DHT inside a trusted cluster.
- [[Learned Indexes]]: LEAD, a learned order-preserving hash for a Chord-style DHT.
- [[Validator Network Anonymity]]: what discovery and gossip metadata reveal about validators, and the defences.
- Planned: [[NAT Traversal and Hole Punching]], [[Transaction Relay and Mempool Sync]].
