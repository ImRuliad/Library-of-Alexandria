---
aliases:
  - Validator Privacy
  - Validator Deanonymization
  - Network-Level Validator Anonymity
  - Dandelion
  - Dandelion++
  - Tor-push
  - Sentry Node Architecture
  - Anonymous Gossip
tags:
  - distributed-systems
  - frontier
  - networking
  - privacy
  - blockchain
  - denial-of-service
  - peer-to-peer
status: complete
sources:
  - https://www.usenix.org/conference/usenixsecurity25/presentation/heimbach
  - https://arxiv.org/abs/2409.04366v2
  - https://ethresear.ch/t/privacy-problems-in-the-p2p-network-and-what-they-tell-us/20463
  - https://ethresear.ch/t/packetology-validator-privacy/7547
  - https://arxiv.org/abs/1805.11060
  - https://collaborate.princeton.edu/en/publications/dandelion-lightweight-cryptocurrency-networking-with-formal-anony-2/
  - https://bips.dev/156/
  - https://web.getmonero.org/2020/04/18/dandelion-implemented.html
  - https://ethresear.ch/t/ethereum-consensus-layer-validator-anonymity-using-dandelion-and-rln-conclusion/12698
  - https://ethresear.ch/t/a-tor-based-validator-anonymity-approach-incl-comparison-to-dandelion/14134
  - https://ethresear.ch/t/quantifying-the-privacy-guarantees-of-validatory-privacy-mechanisms/15715
  - https://arxiv.org/abs/2306.15024
  - https://arxiv.org/abs/2605.29131
  - https://ethresear.ch/t/spread-extending-gossipsub-with-efficient-anonymous-dissemination/25343
  - https://nym.com/blog/press-release-nym-and-chainsafe-bring-enhanced-privacy-to-over-half-a-million-ethereum-validators
  - https://rfc.vac.dev/vac/raw/mix
  - https://paritytech.github.io/mixnet-spec/print.html
  - https://gitlab.parity.io/parity/mirrors/polkadot-sdk/-/commit/a808a3a0918ffbce314dbe00e03761e7a8f8ce79
  - https://polkadot-fellows.github.io/RFCs/approved/0026-sassafras-consensus.html
  - https://eips.ethereum.org/EIPS/eip-7441
  - https://eips.ethereum.org/EIPS/eip-7917
  - https://ethereum.github.io/consensus-specs/specs/phase0/validator
  - https://ethereum.github.io/consensus-specs/specs/fulu/validator
  - https://ethereum.github.io/consensus-specs/specs/fulu/p2p-interface
  - https://docs.cosmos.network/cometbft/next/docs/core/Validators
  - https://ethereum.org/staking/dvt.md
  - https://ethresear.ch/t/the-extremely-lean-chain/25369
  - https://bitcoincore.org/en/releases/31.0/
  - https://ethresear.ch/t/gossipsub-message-propagation-latency/19982
created: 2026-12-19
updated: 2026-12-25
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Who Versus Where|Who Versus Where]]
    - [[#Measuring Sender Anonymity|Measuring Sender Anonymity]]
    - [[#The Latency Budget|The Latency Budget]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#How Validators Get Located|How Validators Get Located]]
    - [[#Other Leaks|Other Leaks]]
    - [[#Dandelion and Dandelion++|Dandelion and Dandelion++]]
    - [[#Onion Routing: Tor-push|Onion Routing: Tor-push]]
    - [[#Mixnets|Mixnets]]
    - [[#Gossip-Native Obfuscation: SPREAD|Gossip-Native Obfuscation: SPREAD]]
    - [[#Operational Defences: Sentries, More Nodes, DVT|Operational Defences: Sentries, More Nodes, DVT]]
    - [[#The Mechanisms Side by Side|The Mechanisms Side by Side]]
    - [[#How It Combines With Secret Leader Election|How It Combines With Secret Leader Election]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*[[Secret Leader Election]] hides who the next proposer is. Validator network anonymity hides where it is: the IP address that an attacker would flood. On Ethereum that address is easy to find today, the classic fix (Dandelion) is too weak and too slow for validators, and the stronger fixes (Tor, mixnets) cost latency that a 12-second slot can barely spare.*

- **The leak:** four listening nodes over three days in May 2024 linked more than 15% of Ethereum validators (161,057) to the IP addresses of their nodes, using only which attestation subnets a peer sends on ([Heimbach et al., USENIX Security 2025](https://arxiv.org/abs/2409.04366v2)).
- **Why it matters:** the proposer schedule is public two epochs ahead ([EIP-7917](https://eips.ethereum.org/EIPS/eip-7917); see [[Based Preconfirmations and Proposer Lookahead]] for why), so location plus schedule tells an attacker exactly whom to knock offline for about four seconds.
- **Dandelion and Dandelion++:** pass your own message along a short random "stem" before it spreads. Good for Bitcoin and Monero transactions; for validators, each stem hop adds latency and the guarantees fade because a validator publishes every epoch ([PSE, 2022](https://ethresear.ch/t/ethereum-consensus-layer-validator-anonymity-using-dandelion-and-rln-conclusion/12698); [EIP-7441](https://eips.ethereum.org/EIPS/eip-7441)).
- **Stronger options:** Tor-push added about 0.24 s per attestation in a small 2023 test ([arXiv 2605.29131](https://arxiv.org/abs/2605.29131)); mixnets add deliberate delays and cover traffic, which suits messages sent ahead of time, like Sassafras tickets, better than votes due in four seconds.
- **As of December 19, 2026:** no Ethereum consensus client I could find ships anonymous publishing by default. Operators defend with sentry nodes, more nodes and [[#Operational Defences: Sentries, More Nodes, DVT|DVT]]; SPREAD (Jul 2026) proposes a gossipsub extension that blurs the origin at no extra latency, and Fusaka's PeerDAS added a new hint about how much stake a node holds.

## ***The Problem***

---

*Any leader-based protocol is only as available as its next leader. If an attacker can map validators to machines, a public schedule turns a cheap, short DoS into missed slots, stolen rewards and targeted censorship.*

The attack chain on Ethereum has three steps, and anonymity work tries to break the first:

1. **Locate:** link validator keys to IP addresses from ordinary peer-to-peer traffic.
2. **Schedule:** read who proposes when. Ethereum keeps the lookahead for the current and next epoch in the beacon state ([EIP-7917](https://eips.ethereum.org/EIPS/eip-7917)).
3. **Strike:** DoS or BGP-hijack the proposer for the few seconds around its slot. If the attacker proposes the next slot, it collects the skipped slot's transactions and MEV; sustained attacks on more than a third of the network could stall finality ([Heimbach et al.](https://arxiv.org/abs/2409.04366v2)).

What gives a validator away:

| Signal | What it reveals | Source |
|---|---|---|
| Attestations on subnets a peer doesn't back | The peer originated them, so it hosts that validator | [Heimbach et al.](https://arxiv.org/abs/2409.04366v2) |
| Which peer delivers a proposer's block first | Likely the proposer's node | [Packetology, 2020](https://ethresear.ch/t/packetology-validator-privacy/7547) |
| Runs of consecutive validator indices | Validators activated in one batch by one operator | [Packetology, 2020](https://ethresear.ch/t/packetology-validator-privacy/7547) |
| ENR `attnets` and, since Fulu, `cgc` | Whether a node is validating and roughly how much stake it holds (see [[#Other Leaks\|Other Leaks]]) | [Fulu specs](https://ethereum.github.io/consensus-specs/specs/fulu/validator) |
| Cloud IP ranges | Where to aim; about 90% of located validators sat on cloud providers | [Heimbach et al.](https://arxiv.org/abs/2409.04366v2) |

The same issue reaches beyond Ethereum: any open network where a known identity speaks on a known schedule ([[Byzantine Fault Tolerance]] leaders, [[Proof-of-Stake Consensus]] proposers, Polkadot's ticket submitters) needs either to hide the schedule, hide the location, or absorb the attack.

## ***Foundations***

---

*Three ideas frame everything below: hiding identity and hiding location are different problems, sender anonymity is measured against spies with a fixed share of the network, and validators have a hard latency deadline that ordinary anonymity networks never had to meet.*

### Who Versus Where

| | Hides who (identity) | Hides where (location) |
|---|---|---|
| Example | [[Secret Leader Election]], re-randomized validator keys | Dandelion, Tor, mixnets, sentry nodes |
| Stops | Schedule-based targeting, some bribery | DoS and BGP hijack of a known address |
| Doesn't stop | An attacker who knows each validator's IP and floods candidates | Bribery or censorship that targets the key, not the machine |

The two meet in the *anonymity set*. Whisk's 8,192 hidden candidates correspond, under a "20% of nodes run 80% of validators" assumption, to about 2,108 nodes on average ([EIP-7441](https://eips.ethereum.org/EIPS/eip-7441)). If each node's IP is already known, those 2,108 machines are the real target list.

### Measuring Sender Anonymity

The standard model gives the adversary a fraction $p$ of the nodes as *spies*. Each spy logs when and from whom it first heard each message, and an estimator guesses the origin. The simplest is *first-spy* (or first-timestamp): guess the peer that delivered the message to the first spy that saw it. Results are stated as **precision** (how often a guess is right) and **recall** (how many origins get guessed), or as accuracy for one message ([Dandelion++](https://arxiv.org/abs/1805.11060); [ethp2psim](https://arxiv.org/abs/2306.15024)).

Validators make this worse than the transaction case, because the same identity publishes again and again. If one message is deanonymized with probability $a$, and observations are independent:

$$
\Pr[\text{located within } n \text{ messages}] = 1 - (1-a)^n
$$

*Reading:* small per-message leaks compound. *Example (kamilsa's calculation in the [SPREAD thread](https://ethresear.ch/t/spread-extending-gossipsub-with-efficient-anonymous-dissemination/25343)):* $a = 0.2$ per epoch gives $1 - 0.8^3 \approx 49\%$ after three epochs (about 19 minutes); after ten epochs it is $1 - 0.8^{10} \approx 89\%$ (my calculation). A validator attests once per epoch, every epoch, so a scheme tuned for one-off transactions buys little.

### The Latency Budget

An Ethereum validator broadcasts its attestation when it has seen the slot's block, or about a third of the way into the slot at the latest (`ATTESTATION_DUE_BPS` = 3,333 basis points, about 4 s of 12 s) ([phase0 validator spec](https://ethereum.github.io/consensus-specs/specs/phase0/validator)). Blocks themselves already take 1 to 3 seconds to arrive for most 50 to 150 KB blocks, with about 98% inside the 4-second window ([ProbeLab, Jul 2024](https://ethresear.ch/t/gossipsub-message-propagation-latency/19982)). Rewards depend on timeliness, which is why the PSE team concluded that "anonymity solutions that add one more second of latency are likely irrelevant" ([PSE, 2022](https://ethresear.ch/t/ethereum-consensus-layer-validator-anonymity-using-dandelion-and-rln-conclusion/12698)).

## ***How We Got Here***

---

*Anonymous transaction broadcast came first and was built for Bitcoin. Ethereum's validator privacy work since 2020 has mostly been a series of experiments concluding that those tools are too weak or too slow, while the measured leak got worse.*

```mermaid
timeline
    title Validator network anonymity
    2017 : Dandelion and BIP 156 for Bitcoin
    2018 : Dandelion++ (stronger adversaries)
    2020 : Packetology links a 384-validator staker to an IP
         : Monero ships Dandelion++
    2022 : PSE drops Dandelion++ and RLN for validators
         : Tor-push proposal and raw spec
    2023 : Nym and ChainSafe libp2p mixnet module for Lighthouse
         : ethp2psim finds Dandelion gives little privacy
         : EIP-7441 says Dandelion is not enough
    2024 : Heimbach et al. locate 15% of validators
    2025 : Fulu ships PeerDAS with stake-scaled custody
    2026 : Tor-push measurement report
         : SPREAD gossipsub extension
         : Bitcoin Core 31.0 private broadcast over Tor or I2P
```

- **2017.** Bojja Venkatakrishnan, Fanti and Viswanath propose Dandelion; [BIP 156](https://bips.dev/156/) specifies it for Bitcoin with a 10% fluff probability per hop and routes rebuilt about every ten minutes. Its status is now Closed.
- **2018.** [Dandelion++](https://arxiv.org/abs/1805.11060) (Fanti et al., [Performance Evaluation Review 46(1)](https://collaborate.princeton.edu/en/publications/dandelion-lightweight-cryptocurrency-networking-with-formal-anony-2/), SIGMETRICS 2018) shows that Dandelion's assumptions (honest nodes, one transaction per node, full deployment) enable graph-learning and intersection attacks, and fixes them.
- **Apr 2020.** [Monero](https://web.getmonero.org/2020/04/18/dandelion-implemented.html) adds Dandelion++.
- **Jun 2020.** [Packetology](https://ethresear.ch/t/packetology-validator-privacy/7547) crawls the Witti testnet and ties one peer's IP to a staker with 384 validators by watching which peer first delivers blocks from consecutive indices. Commenters argue for decoupling validators from node identities, sentry nodes and SSLE.
- **May 2022.** The PSE team (blagoj, with AtHeartEngineer and barryWhiteHat) studies Dandelion++ plus RLN spam protection for consensus messages and concludes it is infeasible: about 300 ms per stem hop, 2.5 s to start the fluff phase, marginal privacy at one or two hops ([ethresear.ch](https://ethresear.ch/t/ethereum-consensus-layer-validator-anonymity-using-dandelion-and-rln-conclusion/12698)).
- **Nov to Dec 2022.** kaiserd proposes *Tor-push*: validators push their own messages into gossipsub over Tor circuits opened an epoch ahead, and publishes a raw spec (Vac RFC 46) ([ethresear.ch](https://ethresear.ch/t/a-tor-based-validator-anonymity-approach-incl-comparison-to-dandelion/14134)).
- **Mar 2023.** Nym and ChainSafe announce a libp2p module routing validator traffic through the Nym mixnet, first for Lighthouse; no latency figures ([press release](https://nym.com/blog/press-release-nym-and-chainsafe-bring-enhanced-privacy-to-over-half-a-million-ethereum-validators)).
- **May 2023.** Seres, Béres and Kelen's simulator [ethp2psim](https://arxiv.org/abs/2306.15024) finds Dandelion and Dandelion++ give "little to no anonymity across all parameters" for Ethereum, and onion routing gives meaningful privacy ([ethresear.ch](https://ethresear.ch/t/quantifying-the-privacy-guarantees-of-validatory-privacy-mechanisms/15715)).
- **Sep 2023.** [EIP-7441](https://eips.ethereum.org/EIPS/eip-7441) (Whisk) says Dandelion and Dandelion++ improve privacy "not sufficiently for Ethereum's use case" and rejects Sassafras partly because it "relies on a network anonymity layer". Polkadot's [Sassafras RFC](https://polkadot-fellows.github.io/RFCs/approved/0026-sassafras-consensus.html) sends tickets through relayers and leaves a mixnet to future work.
- **Sep 2024.** [Heimbach, Vonlanthen, Villacis, Kiffer and Wattenhofer](https://arxiv.org/abs/2409.04366v2) publish the subnet attack (USENIX Security 2025; EF bug bounty).
- **Dec 2025.** Fulu (Fusaka) ships PeerDAS with validator custody that scales with attached stake and is advertised in the ENR ([Fulu validator spec](https://ethereum.github.io/consensus-specs/specs/fulu/validator)).
- **2026.** A [techreport](https://arxiv.org/abs/2605.29131) measures Tor-push on a test network; [SPREAD](https://ethresear.ch/t/spread-extending-gossipsub-with-efficient-anonymous-dissemination/25343) (Jul) proposes origin obfuscation inside gossipsub; Buterin's ["extremely lean chain"](https://ethresear.ch/t/the-extremely-lean-chain/25369) (Jul) re-randomizes validator identities daily but says nothing about IPs.

## ***How It Works***

---

*First how validators get located, then the four families of defence: random stems (Dandelion), onion circuits (Tor), mixnets, and gossip-native obfuscation, then the operational fixes that work today, and how all of it fits with secret leader election.*

### How Validators Get Located

Ethereum splits attestation gossip into 64 subnets. Each node is a long-lived *backbone* member of 2 subnets chosen from its node ID and relays traffic only on subnets it is subscribed to. A validator's attestation goes to whichever subnet its committee maps to that epoch. So when a peer sends you an attestation on a subnet it doesn't back (and isn't temporarily subscribed to as an aggregator), it almost certainly created it ([Heimbach et al.](https://arxiv.org/abs/2409.04366v2)).

```mermaid
sequenceDiagram
    participant V as Node V (backbone subnets 5, 17; hosts validator 1234)
    participant S as Spy (subscribed to all 64 subnets, 1,000 peers)
    participant P as Other peers
    Note over V: epoch e: validator 1234 assigned to subnet 42
    V->>S: attestation(1234) on subnet 42 (via fanout)
    Note over S: V doesn't back subnet 42, so V is the origin
    P->>S: attestations on subnets they back (relayed, ambiguous)
    Note over S: epochs e+1, e+2: 1234 again arrives from V on non-backbone subnets
    S->>S: link 1234 to V's IP with high confidence
```

*Worked example (my calculation):* a validator's subnet falls inside its node's two backbone subnets with probability $2/64 \approx 3\%$, so about 97% of its attestations travel on a subnet where only the origin would send them. A spy connected to the node for three epochs (about 19 minutes) therefore sees the validator "out of place" about three times. Heuristics filter peers that disconnect, act as aggregators or subscribe to everything; peers subscribed to all 64 subnets can't be deanonymized this way.

**The measurement** ([Heimbach et al.](https://arxiv.org/abs/2409.04366v2); [summary post](https://ethresear.ch/t/privacy-problems-in-the-p2p-network-and-what-they-tell-us/20463)):

| Setup | Result |
|---|---|
| 4 modified Prysm nodes (Virginia, Frankfurt, Seoul on AWS; Zurich bare metal), up to 1,000 peers each, May 7 to 10, 2024 | 4,372 long-lived peers out of 8,941 reachable nodes |
| Peers with long connections | 52.35% deanonymized; 37.52% hosted no validators; 0.69% subscribed to all subnets |
| Validators located | About 252,000; 161,057 (over 15%) after excluding 17 suspected P2P service providers |
| Concentration | One peer hosted 19,390 validators; about 27% of hosting peers ran one validator, about 11% ran more than 100 |
| Hosting | About 90% of located validators on cloud providers; Amazon about 19% |
| Cost | About $100 per day per AWS node; a home connection would do |

### Other Leaks

- **Block first-seen.** The proposer's node is usually the first to deliver its block. Packetology used this, plus consecutive validator indices from batch activations, to tie 384 validators to one IP, and suggested shuffling which validators run on which node ([Packetology](https://ethresear.ch/t/packetology-validator-privacy/7547)).
- **PeerDAS custody (since Fulu).** A node with validators custodies $\max(8, \min(128, \lfloor B / 32\,\text{ETH} \rfloor))$ column groups, where $B$ is the attached effective balance, and advertises that count as `custody_group_count` in its metadata and as `cgc` in its ENR; it should keep advertising the higher count even if the stake later drops ([Fulu validator spec](https://ethereum.github.io/consensus-specs/specs/fulu/validator); [Fulu p2p spec](https://ethereum.github.io/consensus-specs/specs/fulu/p2p-interface)). Neither spec mentions privacy. *My reading:* a node without validators needs only 4 groups, so a crawler that reads `cgc` = 40 learns the node likely holds at least about 1,280 ETH of stake ($40 \times 32$), and `cgc` = 128 means 4,096 ETH or more, or a node that opted into custodying everything. Since nodes may advertise more than required, it is a hint, not proof. See [[Data Availability Sampling#PeerDAS, Columns and Custody|PeerDAS custody]].
- **Discovery itself.** discv5 and ENRs publish IP, ports and subnet bitfields to anyone who crawls; see [[Peer Discovery and Kademlia DHTs]].

### Dandelion and Dandelion++

Dandelion splits broadcast into two phases ([BIP 156](https://bips.dev/156/); [Dandelion++](https://arxiv.org/abs/1805.11060)):

1. **Stem (anonymity) phase.** The origin forwards its own message to one peer. Each relay passes it to one more peer, or with probability $q$ switches to the second phase. Stem length is geometric with mean $1/q$.
2. **Fluff (spreading) phase.** The message is diffused normally, as in gossip.

Dandelion++ hardens this against spies that break protocol:

- **Anonymity graph.** Each node picks up to two outbound peers as relays, forming an approximately 4-regular directed graph instead of a line.
- **Epochs.** Relays and roles are redrawn about every 10 minutes. In each epoch a node is either a *diffuser* or a *relayer* for all relayed messages, chosen pseudorandomly from its identity and the epoch.
- **One-to-one forwarding.** A relayer maps each inbound edge to a fixed outbound edge for the epoch, so repeated messages from one origin don't reveal extra paths.
- **Own messages** always leave on one fixed edge.
- **Fail-safe.** Every node on the stem sets a random embargo timer and fluffs the message itself if it doesn't see it fluffed in time, so a black-hole spy can't drop it.

```mermaid
flowchart LR
    O["Origin<br/>(own message)"] -->|stem| A["Relay A"]
    A -->|"stem<br/>(prob 1−q)"| B["Relay B"]
    B -->|"fluff<br/>(prob q)"| F(("Gossip<br/>to all"))
    A -.->|"embargo timer expires:<br/>fluff itself"| F
```

**Guarantees.** For the original Dandelion with spies controlling a fraction $p$ of nodes and an unknown graph:

$$
\text{expected precision} = O\!\left(p^2 \log \tfrac{1}{p}\right), \qquad O(p) \text{ if the graph is known}
$$

*Reading:* with no stem, the first-spy estimator tends to guess right; with a stem, a spy has to sit right after the origin, which happens with probability about $p$, and then still has to be right about who the origin is. *Example (my calculation, constants dropped):* with 10% spies, $p^2 \ln(1/p) \approx 0.01 \times 2.3 \approx 0.023$, against about 0.1 once the spies learn the graph. Dandelion++ proves a bound of the same flavour on its 4-regular graph that degrades much less when the graph is learned ([Dandelion++](https://arxiv.org/abs/1805.11060)).

**Why it falls short for validators.**

- **Latency.** At BIP 156's 10% fluff probability the expected stem is 10 hops. At the PSE team's 300 ms per hop that is about 3 s, three quarters of the 4-second attestation budget, before fluff even starts (my calculation from [PSE](https://ethresear.ch/t/ethereum-consensus-layer-validator-anonymity-using-dandelion-and-rln-conclusion/12698)). kaiserd argued those numbers came from Bitcoin Core's timers and that unsolicited relaying could cut an expected 4,000 ms to 500 ms at 5 hops, still a large slice of the budget.
- **Repetition.** Dandelion's proofs assume few messages per origin; validators publish every epoch and the message names its sender, so the $1-(1-a)^n$ effect above applies.
- **Measured privacy.** In ethp2psim with 10% adversarial nodes, Dandelion only cut the stronger *first-sent* estimator's hit rate from about 0.5 to 0.3 ([ethp2psim](https://arxiv.org/abs/2306.15024)), and its authors called the privacy "little to no" across parameters ([ethresear.ch](https://ethresear.ch/t/quantifying-the-privacy-guarantees-of-validatory-privacy-mechanisms/15715)).
- **Robustness.** A single-peer stem is fragile: active spies that drop messages reduce reach, which the fail-safe repairs only after a delay.

### Onion Routing: Tor-push

Tor-push ([kaiserd, 2022](https://ethresear.ch/t/a-tor-based-validator-anonymity-approach-incl-comparison-to-dandelion/14134)) keeps the node's normal gossipsub identity for receiving and relaying, and adds a second libp2p "tor-switch" that subscribes to nothing and only sends the validator's own messages:

- It connects through Tor (three hops, not an onion service) to $D = 8$ *diffuser* beacon nodes, which relay into normal gossipsub.
- Circuits are opened in the previous epoch and kept for one epoch, so building them adds no delay on the critical path.
- It is backward compatible: diffusers see an ordinary gossipsub peer whose IP is a Tor exit.

**Measured cost** ([techreport, arXiv 2605.29131](https://arxiv.org/abs/2605.29131); Nimbus on Goerli, October 5 to 21, 2023):

| Setup | Mean attestation latency, direct | Via Tor | Added |
|---|---|---|---|
| 1 validator, 78 attestations | 864 ms | 1,102 ms | about 238 ms |
| 10 validators on one node | 878 ms | 1,492 ms | about 614 ms |

Of 9,548 attestations over the deployment, 0.23% were missed. Sender and receiver ran on one machine, so real geographic latency is untested, and only attestations were evaluated.

**Weaknesses** (same sources): discovery still runs outside Tor and can reveal which validators use Tor-push; a malicious guard can correlate a circuit's traffic with the public duty schedule; diffusers can't check message validity before relaying, which invites spam; Tor is blocked in some networks; and a validator fleet leaning on Tor gives attackers a reason to DoS Tor. Mikerah argued 500 ms is too costly given MEV-boost competition.

### Mixnets

A mixnet routes fixed-size packets through several mix nodes, each of which strips one encryption layer (usually the *Sphinx* format), holds the packet for a random delay, and sends it on; cover traffic hides when real messages are sent. Unlike Tor, it defends against a global observer who watches timing, at the price of deliberate delay.

| Design | Hops | Delays and cover | What it carries |
|---|---|---|---|
| [Substrate mixnet spec](https://paritytech.github.io/mixnet-spec/print.html) (Loopix-based) | Routes up to 7 nodes including source and destination; 6 hops recommended | Exponential per-hop delays; Poisson drop and loop cover traffic; 2,252-byte Sphinx packets; 222-byte single-use reply blocks | Transaction submission (`SubmitExtrinsic`) |
| [libp2p Mix](https://rfc.vac.dev/vac/raw/mix) (`/mix/1.0.0`, Vac raw spec) | Random path of $L$ nodes, at most 5 recommended | 16-bit per-hop delay field (0 to 65,535 ms); cover traffic future work; 2,413-byte packets; proof-of-work spam protection (0.65 to 2.62 s per message on a low-end CPU) | Any libp2p protocol, e.g. gossipsub, via an exit node |
| [Nym and ChainSafe module](https://nym.com/blog/press-release-nym-and-chainsafe-bring-enhanced-privacy-to-over-half-a-million-ethereum-validators) (2023) | Nym mixnet | Not published | Validator traffic from Lighthouse; latency "future work" |

The Substrate mixnet landed in polkadot-sdk as a pallet (validators register mixnodes per session), a client service and an RPC that only sends transactions ([commit](https://gitlab.parity.io/parity/mirrors/polkadot-sdk/-/commit/a808a3a0918ffbce314dbe00e03761e7a8f8ce79)). That fits Sassafras's need: tickets for an epoch are submitted an epoch ahead, so seconds of mixing delay cost nothing, whereas a vote due 4 seconds into a slot can't wait ([Sassafras RFC](https://polkadot-fellows.github.io/RFCs/approved/0026-sassafras-consensus.html)).

*Worked example (my calculation):* with 3 hops and a mean exponential delay of 500 ms per hop, the expected added delay is 1.5 s, and because the sum of exponentials has a long tail, about 12% of packets take more than 2.5 s (the tail of a sum of three exponentials with rate 2 per second: $e^{-5}(1 + 5 + 12.5) \approx 0.125$). Against a 4-second deadline that already includes block arrival, that tail decides missed attestations.

### Gossip-Native Obfuscation: SPREAD

[SPREAD](https://ethresear.ch/t/spread-extending-gossipsub-with-efficient-anonymous-dissemination/25343) (Cardoso, Franco, Rodrigues, University of Lisbon, SSV Network DAO grant, Jul 2026) is an opt-in [[Gossipsub and Its Successors|gossipsub]] extension that aims to "raise the bar" rather than guarantee anonymity:

- Nodes estimate latency with Vivaldi coordinates (secured with Newton checks) and form a cluster of nearby peers.
- Inside a cluster, a Bernoulli trial sends the message either to one random peer (a random-walk step that hides the origin) or to several (faster spread), like a cobra walk.
- Occasionally it hops to "unobstructed" remote peers to cross the network quickly.
- Support is advertised in the gossipsub handshake; others fall back to normal gossipsub.

| First-timestamp accuracy | Gossipsub | Dandelion++ | SPREAD |
|---|---|---|---|
| 5% curious nodes | Over 35% | Under 10% | Low 20s % |
| 20% curious nodes | 54% | About 20% | About 45% |
| Deliveries under 100 ms | 40% | 10% | 50% |

All three were run with the same fanout of 6. Tuned configurations later reached 30% accuracy at 101 ms mean latency (gossipsub: 38%). The trade is explicit: SPREAD is faster than gossipsub and somewhat more private, Dandelion++ is more private and much slower. Under kamilsa's compounding argument, 20% per-epoch accuracy still locates a validator about half the time within four epochs. Drafts are open as libp2p/specs PR 726 and go-libp2p-pubsub PR 717.

### Operational Defences: Sentries, More Nodes, DVT

These change deployment, not protocols, and are what operators actually use.

- **Sentry nodes.** Cosmos/CometBFT's documented pattern: the validator has no public IP, sets `pex = false` and peers only with its own sentries over private links; sentries run `pex = true` and list the validator's ID in `private_peer_ids` so its address is never gossiped. Sentries can be replaced or scaled under attack; extra regions need private links such as VPC peering ([CometBFT docs](https://docs.cosmos.network/cometbft/next/docs/core/Validators)). The location the attacker finds is a sentry, which is cheap to replace. ethereum.org notes institutions with sentries and DDoS protection suffer least from targeting, home stakers most (see [[Secret Leader Election#The Problem|the problem]]).
- **More subnets or more nodes** ([Heimbach et al.](https://arxiv.org/abs/2409.04366v2)). Subscribing to all 64 subnets defeats the subnet attack but multiplies bandwidth; the authors argue Pectra's larger maximum balance (up to 64 times fewer validators per entity) makes room for it. Splitting proposals and attestations, or validators, across separate beacon nodes raises cost, mostly for solo stakers. Private peering (supported in Lighthouse and Prysm) gives k-anonymity among trusted peers.
- **Distributed validator technology (DVT).** A validator's key is split by distributed key generation into shares held by several operators; a threshold (say 3 of 4) of partial BLS signatures combine into the validator's signature, and the operators run a consensus protocol to agree on what to sign ([ethereum.org](https://ethereum.org/staking/dvt.md); implementations: Obol's Charon, SSV Network). DVT doesn't hide anything; it removes the single address. *My reasoning:* to stop a proposal in an $n$-operator cluster with threshold $t$, an attacker must take $n - t + 1$ operators offline in the same slot, which is 2 of 4 different networks for a 3-of-4 cluster instead of one home connection. See [[Threshold Cryptography for Consensus]].

### The Mechanisms Side by Side

| | Hides origin from | Added latency | Repeated-message safety | Deployed for validators |
|---|---|---|---|---|
| Plain gossipsub | Nobody (first-spy works) | None | n/a | Default |
| Dandelion++ | Local spies, weakly | Seconds at useful stem lengths | Poor | No (Monero transactions) |
| SPREAD | Local spies, partially | Negative to small | Poor | Draft spec |
| Tor-push | Diffusers and most observers | About 0.24 to 0.6 s measured | Good unless guard is malicious | Experimental |
| Mixnet | Global passive observers | Tunable, usually seconds | Good with cover traffic | Polkadot transaction path only |
| Sentries | Everyone (location is the sentry) | Small extra hop | n/a | Common in Cosmos |
| DVT | Nobody, but no single target | Operator consensus round | n/a | Obol, SSV clusters |

### How It Combines With Secret Leader Election

| | Schedule public | Schedule secret ([[Secret Leader Election\|SSLE]]) |
|---|---|---|
| **Location public** | Today's Ethereum: locate, read schedule, strike | Attacker floods every candidate's node (Whisk's public candidate list: about 2,108 nodes) |
| **Location hidden** | Attacker knows whom but not where; must guess or hit infrastructure | Both layers must fail |

- **Whisk** chose consensus-level secrecy and judged Dandelion-style network privacy "not sufficiently" good ([EIP-7441](https://eips.ethereum.org/EIPS/eip-7441)).
- **Sassafras** needs network anonymity for ticket *submission*, where latency doesn't matter, and gets whole-set anonymity in return ([Sassafras RFC](https://polkadot-fellows.github.io/RFCs/approved/0026-sassafras-consensus.html)). This is the clean division of labour: anonymity networks for messages sent early, plain gossip for messages on the critical path.
- **Attestations undo SSLE's secrecy at the network layer.** If a hidden proposer attests from the same node earlier in the epoch, the subnet attack still finds its IP. In the extremely-lean-chain thread mmjahanara suggested separate attestation and proposer identities for this reason; Buterin's post notes that a validator that doesn't attest until it proposes already satisfies SSLE's core properties ([ethresear.ch](https://ethresear.ch/t/the-extremely-lean-chain/25369)).
- **The PSE team's verdict** was that network changes are hard and add marginal benefit; their recommendation was Whisk long term and multiple beacon nodes short term ([PSE](https://ethresear.ch/t/ethereum-consensus-layer-validator-anonymity-using-dandelion-and-rln-conclusion/12698)). With Whisk now Stagnant and the schedule made public on purpose, that leaves the operational defences.

## ***Where It Is Now***

---

*As of December 19, 2026, the leak is measured and published, Ethereum's schedule is public by design, and the network-layer fixes are still proposals or opt-in experiments. Bitcoin and Monero, with no deadline per message, have shipped their own answers.*

- **Ethereum mainnet.** The proposer lookahead is in state ([EIP-7917](https://eips.ethereum.org/EIPS/eip-7917), shipped in Fusaka) and Whisk is Stagnant (see [[Secret Leader Election#Where It Is Now|Secret Leader Election]]). I found no consensus client that publishes validator messages anonymously by default; the mitigations Heimbach et al. list (more subnets, more nodes, private peering) are operator choices.
- **A new hint since Fulu.** Stake-scaled PeerDAS custody is advertised in ENRs ([Fulu specs](https://ethereum.github.io/consensus-specs/specs/fulu/validator)); I found no published analysis of it as a deanonymization signal, so the reading in [[#Other Leaks|Other Leaks]] is mine.
- **Tor-push.** The 2026 techreport ([arXiv 2605.29131](https://arxiv.org/abs/2605.29131)) concludes the overhead is tolerable for attestations and lists blocks, aggregates, multi-region tests and discovery over Tor as future work. No attack was run against the deployment.
- **SPREAD.** Draft spec and Go implementation open as of July 2026, funded by the SSV Network DAO ([ethresear.ch](https://ethresear.ch/t/spread-extending-gossipsub-with-efficient-anonymous-dissemination/25343)). I couldn't confirm either PR has merged.
- **Lean Ethereum research.** Buterin's July 2026 [extremely lean chain](https://ethresear.ch/t/the-extremely-lean-chain/25369) proposes a fresh public key per validator per day and hidden withdrawal commitments, which hides *who*; the post itself doesn't address IP-level privacy.
- **Bitcoin.** BIP 156 is Closed ([bips.dev](https://bips.dev/156/)); instead, Bitcoin Core 31.0 (Apr 19, 2026) added `-privatebroadcast` to send a node's own transactions only over Tor or I2P, one connection per transaction ([release notes](https://bitcoincore.org/en/releases/31.0/)).
- **Monero** has run Dandelion++ since 2020 ([getmonero.org](https://web.getmonero.org/2020/04/18/dandelion-implemented.html)).
- **Polkadot.** The mixnet code is in polkadot-sdk for transaction submission ([commit](https://gitlab.parity.io/parity/mirrors/polkadot-sdk/-/commit/a808a3a0918ffbce314dbe00e03761e7a8f8ce79)); I couldn't confirm it or Sassafras is live on Polkadot or Kusama.

## ***Trade-offs & Open Problems***

---

*Every network-level defence trades latency, bandwidth or decentralisation for privacy, and validators can spare very little latency. The open questions are whether any scheme survives repeated publishing, and how to hide the proposer when its own attestations give it away.*

| Choice | Gains | Costs |
|---|---|---|
| Do nothing | Fastest gossip; simple | Validators locatable in days for about $100 a day |
| Random stems (Dandelion++) | No external network; per-hop validity checks | Seconds of latency; weak against repeated messages |
| Onion routing (Tor) | Strong against local spies; deployable now | External dependency; guard correlation; blocking; spam through diffusers |
| Mixnets | Resists global observers | Deliberate delay and cover-traffic bandwidth; needs a mixnode set and spam control |
| Sentries and DVT | Works today, no protocol change | Hardware and coordination cost; favours well-resourced operators |
| Subscribe to all subnets | Kills the subnet attack | Bandwidth for every node that does it |

Open problems:

- **Anonymity under repetition.** Validators publish a signed, attributable message every epoch; per-message privacy of 80% compounds to near zero within an hour. A scheme needs either unlinkable paths per message (onion routing, mixing) or to stop the message identifying the validator at all.
- **Critical-path latency.** Mixnets are strongest exactly where they are slowest. Fitting meaningful mixing into a sub-second slice of a 12-second slot is open.
- **The attestation-proposer link.** SSLE hides the proposer, but its earlier attestations from the same node locate it. Separating attester and proposer identities or nodes is discussed, not specified ([ethresear.ch](https://ethresear.ch/t/the-extremely-lean-chain/25369)).
- **Spam and Sybils.** Anonymous senders can't be scored like gossipsub peers; RLN, proof of work and ZK membership proofs each add cost or latency ([PSE](https://ethresear.ch/t/ethereum-consensus-layer-validator-anonymity-using-dandelion-and-rln-conclusion/12698); [libp2p Mix](https://rfc.vac.dev/vac/raw/mix)).
- **Metadata the protocol itself publishes.** ENR bitfields and `cgc` hand crawlers information that protocol designers added for performance; nobody has audited them for privacy as a set.
- **Partial deployment.** Early adopters of Tor-push or SPREAD stand out, which shrinks their anonymity set ([arXiv 2605.29131](https://arxiv.org/abs/2605.29131)).
- **Privacy hides centralisation.** Anonymity that protects home stakers also hides how many validators one operator runs, which Heimbach et al.'s data exposed; OisinKyne and Buterin debate exactly this in the lean-chain thread.

## ***Resources***

---

*Start with Heimbach et al. for the attack and its numbers, the PSE and kaiserd threads for why Dandelion lost to Tor, the Dandelion++ paper for the theory, and SPREAD for the newest gossip-level attempt.*

**Papers**
- [Deanonymizing Ethereum Validators: The P2P Network Has a Privacy Issue](https://arxiv.org/abs/2409.04366v2): Heimbach, Vonlanthen, Villacis, Kiffer, Wattenhofer, [USENIX Security 2025](https://www.usenix.org/conference/usenixsecurity25/presentation/heimbach).
- [Dandelion++: Lightweight Cryptocurrency Networking with Formal Anonymity Guarantees](https://arxiv.org/abs/1805.11060): Fanti et al., SIGMETRICS 2018.
- [ethp2psim](https://arxiv.org/abs/2306.15024): Béres, Seres, Kelen, Benczúr; privacy simulator for Ethereum's P2P layer.
- [Evaluating Tor-based Location Privacy for Ethereum Validators](https://arxiv.org/abs/2605.29131): techreport, 2026.

**Specs**
- [BIP 156: Dandelion](https://bips.dev/156/).
- [libp2p Mix protocol](https://rfc.vac.dev/vac/raw/mix) (Vac raw spec) and the [Substrate mixnet spec](https://paritytech.github.io/mixnet-spec/print.html).
- [Fulu validator](https://ethereum.github.io/consensus-specs/specs/fulu/validator) and [p2p](https://ethereum.github.io/consensus-specs/specs/fulu/p2p-interface) specs (custody advertisement); [phase0 validator spec](https://ethereum.github.io/consensus-specs/specs/phase0/validator) (attestation timing).
- [EIP-7441](https://eips.ethereum.org/EIPS/eip-7441), [EIP-7917](https://eips.ethereum.org/EIPS/eip-7917), [Sassafras RFC-0026](https://polkadot-fellows.github.io/RFCs/approved/0026-sassafras-consensus.html).
- [CometBFT validators and sentry nodes](https://docs.cosmos.network/cometbft/next/docs/core/Validators); [ethereum.org on DVT](https://ethereum.org/staking/dvt.md).

**Discussion**
- [Packetology: Validator Privacy](https://ethresear.ch/t/packetology-validator-privacy/7547), jrhea, 2020.
- [Validator anonymity using Dandelion++ and RLN: conclusion](https://ethresear.ch/t/ethereum-consensus-layer-validator-anonymity-using-dandelion-and-rln-conclusion/12698), PSE, 2022.
- [A Tor-based validator anonymity approach](https://ethresear.ch/t/a-tor-based-validator-anonymity-approach-incl-comparison-to-dandelion/14134), kaiserd, 2022.
- [Quantifying the privacy guarantees of validator privacy mechanisms](https://ethresear.ch/t/quantifying-the-privacy-guarantees-of-validatory-privacy-mechanisms/15715), Seres et al., 2023.
- [Privacy problems in the P2P network and what they tell us](https://ethresear.ch/t/privacy-problems-in-the-p2p-network-and-what-they-tell-us/20463), Heimbach et al., 2024.
- [SPREAD](https://ethresear.ch/t/spread-extending-gossipsub-with-efficient-anonymous-dissemination/25343), Cardoso, Franco, Rodrigues, 2026.
- [The extremely lean chain](https://ethresear.ch/t/the-extremely-lean-chain/25369), Buterin, 2026.

## ***Related Notes***

---

*The identity-hiding half of the defence, the networks validators gossip and discover over, and the consensus they protect.*

- [[Secret Leader Election]] — hiding who the proposer is; this note hides where it is.
- [[Gossipsub and Its Successors]] — the pub/sub layer whose subnet structure leaks origins, and where SPREAD would plug in.
- [[Peer Discovery and Kademlia DHTs]] — discv5 and ENRs, and its [[Peer Discovery and Kademlia DHTs#Eclipse Attacks and Peer Selection|eclipse attacks and peer selection]] section; Bitcoin's Tor and I2P private broadcast.
- [[Data Availability Sampling]] — PeerDAS custody, whose stake-scaled `cgc` is a new leak.
- [[Proof-of-Stake Consensus]] — attestations, committees and the public proposer schedule.
- [[Gossip and Membership]] — epidemic broadcast, which Dandelion's fluff phase reuses.
- [[Fair Ordering]] — the ordering power a skipped proposer hands to the next.
- [[Rate Limiting]] and [[Failure Models]] — DoS defences and the adversary models behind them.
- [[Based Preconfirmations and Proposer Lookahead]] — why the schedule got more public, and EIP-8449's warning that a node preparing to propose can give itself away.
- [[Stateful Signature Key Management for Validators]] — running a validator across several operators when partial signatures no longer add up.
- Planned: [[Threshold Cryptography for Consensus]] (DVT's threshold signatures), [[Transaction Relay and Mempool Sync]] (Dandelion's original use), [[Mix Networks]], [[Distributed Validator Technology]].
