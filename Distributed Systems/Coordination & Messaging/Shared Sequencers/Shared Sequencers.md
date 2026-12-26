---
aliases:
  - Shared Sequencer
  - Shared Sequencing
  - Decentralized Sequencing
  - Rollup Sequencing
  - Lazy Sequencing
  - Atomic Inclusion
  - Espresso
  - HotShot
  - Astria
  - Shared Publisher
  - Confirmation Layer
tags:
  - distributed-systems
  - coordination
  - blockchain
  - rollups
  - total-order-broadcast
  - atomic-commit
  - mev
status: complete
sources:
  - https://hackmd.io/@EspressoSystems/HotShot-and-Tiramisu
  - https://cdn.prod.website-files.com/644e8164d74e6103940fd73a/6989829929d119d1be5a19d7_espresso-whitepaper.pdf
  - https://docs.espressosys.com/network/network/changelog
  - https://docs.espressosys.com/network/releases
  - https://docs.espressosys.com/network
  - https://docs.espressosys.com/network/concepts/rollup/integrating-an-optimistic-rollup/nitro/using-tee-with-nitro
  - https://github.com/EspressoSystems/espresso-network
  - https://blog.arbitrum.io/how-espresso-powers-arbitrum-chains/
  - https://hotfix.coindesk.com/tech/2024/11/11/espressos-mainnet-confirmation-layer-goes-live
  - https://coinstats.app/en/news/00dedbbd70b5290c94d1ee86447f179f28eee89eab6f2051ad01609b567212ec_Espresso-Mainnet-Upgrade-Brings-Subsecond-Transaction-Finality/
  - https://www.kucoin.com/news/flash/espresso-to-upgrade-consensus-to-hash-based-cryptography-for-quantum-and-ai-resistance-mainnet-launch-expected-q1-2027
  - https://forum.celo.org/t/h1-2026-engineering-retro-h2-2026-roadmap/13528
  - https://hackmd.io/@astriaorg/HJuukb6oT
  - https://reports.zellic.io/publications/astria-shared-sequencer/sections/component-conductor-title
  - https://www.theblock.co/post/381138/celestia-based-astria-network-sunsets-sequencer-network-after-raising-18-million
  - https://ssv.network/blog/from-dvt-to-interoperability-introducing-compose
  - https://hackmd.io/@oT2J2TRvTjeCI2e2UzSLCg/rJR1V_i_xl
  - https://pkg.go.dev/github.com/compose-network/specs/compose/sbcp
  - https://github.com/compose-network/specs/pull/3
  - https://eth-fabric.github.io/website/education/composability/atomic-inclusion
  - https://eth-fabric.github.io/website/education/composability/atomic-composability
  - https://arxiv.org/html/2410.11552v3
  - https://arxiv.org/pdf/2310.02390
  - https://collective.flashbots.net/t/the-economics-of-shared-sequencing/2514
  - https://docs.arbitrum.io/sequencer
  - https://research.arbitrum.io/t/decentralized-timeboost-specification/9676
  - https://blog.arbitrum.io/product-priorities-2026/
  - https://docs.starknet.io/resources/version-notes/
  - https://www.optimism.io/blog/optimism-partners-with-flashbots
  - https://docs.base.org/upgrades/denim/200ms-blocks
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Sequencer Does|What a Sequencer Does]]
    - [[#Lazy Sequencing, Order Bytes and Execute Later|Lazy Sequencing, Order Bytes and Execute Later]]
    - [[#Atomic Inclusion vs Atomic Execution|Atomic Inclusion vs Atomic Execution]]
    - [[#Three Levels of Done|Three Levels of Done]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Common Pipeline|The Common Pipeline]]
    - [[#Astria, a Lazy Sequencer on Celestia|Astria, a Lazy Sequencer on Celestia]]
    - [[#Espresso, HotShot and EspressoDA|Espresso, HotShot and EspressoDA]]
    - [[#From Shared Sequencer to Confirmation Layer|From Shared Sequencer to Confirmation Layer]]
    - [[#Worked Example, Stopping an Equivocating Sequencer|Worked Example, Stopping an Equivocating Sequencer]]
    - [[#Compose, a Shared Publisher Over Independent Sequencers|Compose, a Shared Publisher Over Independent Sequencers]]
    - [[#Decentralizing One Rollup's Sequencer Instead|Decentralizing One Rollup's Sequencer Instead]]
    - [[#The Designs Side by Side|The Designs Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*A shared sequencer is one ordering service, run by a decentralized validator set, that many rollups use instead of each running its own single sequencer. It promised three things at once: decentralization done once for everyone, fast confirmations, and atomic cross-rollup bundles. It delivered a [[Shared Logs|shared log]] of bytes, which turned out to be worth less to rollups than their own control over ordering, so the field shrank to one survivor that now sells fast finality rather than shared ordering.*

- **The idea:** a [[Byzantine Fault Tolerance|BFT]] consensus orders transactions for many rollups in one stream; each rollup reads its own slice and executes it. This is **lazy sequencing**: Astria "simply sequences sets of bytes" and leaves execution to the rollup ([Astria](https://hackmd.io/@astriaorg/HJuukb6oT)). It is [[Deterministic Transactions|order first, execute later]] across chains.
- **What it can and can't promise:** **atomic inclusion** (a bundle lands on all rollups or none) but not **atomic execution** (both legs succeed). "Atomic inclusion guarantees only that transactions are included", and a leg can still revert ([Fabric](https://eth-fabric.github.io/website/education/composability/atomic-inclusion)).
- **The three designs:** Astria (Celestia-based, shut down at block 15,360,577 on Dec 1, 2025); Espresso (HotShot consensus plus its own data availability, mainnet since late 2024, proof of stake since Mar 4, 2026); Compose (2025 proposal: each rollup keeps its sequencer and a **shared publisher** runs [[Distributed Transactions#Two-Phase Commit|two-phase commit]] across them).
- **As of December 19, 2026:** Espresso's docs no longer use the words "shared sequencer"; it describes itself as "a common finality layer" where each chain "keeps its own execution environment and sequencer" and reports a median finality of 334 ms on 100 validators (Oct 2026). Arbitrum One still runs one logical sequencer, Arbitrum's 2026 product priorities are about *selling* ordering, and the industry's push for cross-rollup atomicity moved to L1-based designs (see [[Synchronous Composability Across Rollups]]).

## ***The Problem***

---

*Every rollup needs someone to decide transaction order, and almost every rollup gives that job to one company's server. That is fast but centralized, and it also walls each rollup off from the others. A shared sequencer tries to fix both problems with one decentralized ordering service.*

A rollup executes transactions off Ethereum and posts them to Ethereum. Before it can execute anything it needs an order, and the party that sets that order is the **sequencer**. In practice the sequencer is one operator. Arbitrum's docs describe production as "several Sequencer nodes run under a single logical Sequencer", with a coordinator electing one active leader through Redis ([Arbitrum docs](https://docs.arbitrum.io/sequencer)). That buys crash tolerance, not decentralization: one company still decides what goes in and in what order.

Two costs follow. **Trust:** the sequencer can censor, delay or reorder, and users fall back on slow [[Rollup Escape Hatches and Forced Inclusion|escape hatches]] (on Arbitrum, forcing a transaction in through Ethereum takes up to 24 hours by default). **Fragmentation:** two rollups with two sequencers have two unrelated orders, so nothing can guarantee that a trade on rollup A and its hedge on rollup B land together. [[Synchronous Composability Across Rollups]] covers the size of that fragmentation.

The 2023 pitch was that one service could fix both. Decentralize sequencing once, with a proper validator set, and let every rollup plug in. Because one service orders all of them, it can also promise that a bundle spanning several rollups is included everywhere or nowhere. And because a BFT validator set finalizes in seconds, rollups get a confirmation that is stronger than one operator's word and faster than Ethereum's roughly 15-minute finality ([Arbitrum blog](https://blog.arbitrum.io/how-espresso-powers-arbitrum-chains/)).

## ***Foundations***

---

*Four ideas carry the rest: what a sequencer actually does, why a shared sequencer orders bytes without executing them, the gap between atomic inclusion and atomic execution, and the three levels of "confirmed" a rollup transaction passes through.*

### What a Sequencer Does

| Job | What it means | On a single-operator rollup |
|---|---|---|
| **Order** | Pick which transactions go in and in what sequence | The operator decides alone |
| **Soft-confirm** | Tell the user "you're in" before Ethereum knows | Instant, backed only by reputation |
| **Publish** | Post the ordered batch to Ethereum (or another data layer) | A batch poster, usually the same operator |
| **Escape hatch** | Let users bypass a censoring sequencer through L1 | Arbitrum: a delayed inbox with forced inclusion |

Arbitrum's escape hatch shows what "slow" means in practice. A transaction sent through Ethereum's delayed inbox can be forced in by anyone after 7,200 L1 blocks (24 hours). The BoLD release added a **censorship timeout** that shrinks this window when the sequencer has recently been delaying things; the proposed parameters are a 150-block (30-minute) threshold on Arbitrum One and a 14,400-block (2-day) delay buffer ([Arbitrum docs](https://docs.arbitrum.io/sequencer)). [[Rollup Escape Hatches and Forced Inclusion#Worked Example, Draining Arbitrum's Delay Buffer|A worked example]] shows how fast the window shrinks. Those numbers are why fast, *trustworthy* confirmation is worth something.

### Lazy Sequencing, Order Bytes and Execute Later

*A shared sequencer doesn't run any rollup's virtual machine. It agrees on an ordered list of opaque payloads, each tagged with the rollup it belongs to, and each rollup's own nodes execute their slice deterministically.*

This is the [[Shared Logs|shared log]] pattern: one totally ordered log, many readers, each filtering by key. In Astria's words, the sequencer builds a cross-rollup "meta-block" that finalizes an ordering over "the data posted to multiple rollups' namespaces at once", and each rollup's node reads its namespace and executes it ([Astria](https://hackmd.io/@astriaorg/HJuukb6oT)). It is the same split as Calvin-style [[Deterministic Transactions]]: agree on the order first, then every replica executes the same order and reaches the same state.

Laziness is what makes sharing cheap. The sequencer needs no knowledge of each rollup's state or VM, so one validator set can serve an EVM rollup and a non-EVM rollup alike. It is also the root of the main limitation in the next section: a service that doesn't execute can't promise anything about execution.

### Atomic Inclusion vs Atomic Execution

*A shared sequencer can guarantee that two legs of a cross-rollup bundle are both in the log or both absent. It can't guarantee that both succeed, because whether a leg succeeds depends on state the sequencer never computes.*

Fabric defines the two steps. **Atomic inclusion:** transactions "are sequenced for multiple rollups or for none of them"; a shared sequencer "ensures that either both confirm or neither confirms" (quoting Prestwich). One way to stop anyone from splitting a bundle: each transaction's signature commits to the hash of the whole bundle, so a transaction found without its partners fails its signature check and is dropped ([Fabric](https://eth-fabric.github.io/website/education/composability/atomic-inclusion)).

$$
\text{inclusion: } \; \text{tx}_A \in L_A \iff \text{tx}_B \in L_B
\qquad
\text{execution: } \; \text{ok}(\text{tx}_A) \iff \text{ok}(\text{tx}_B)
$$

*In words:* inclusion links what is in the two rollups' logs; execution links what *happened*. The first is a property of ordering, the second of state, and a lazy sequencer only controls ordering.

*Example (Fabric's case, with my numbers):* Alice bundles "burn 100 USDC on rollup A" with "mint 100 USDC on rollup B". The shared sequencer includes both. Rollup A executes its slice: Alice had only 80 USDC, so the burn **reverts**. Rollup B executes its slice: the mint **succeeds**. Inclusion was atomic and 100 USDC were created from nothing. The fix is for B's mint to check A's post-state (a storage proof against A's state root, or a settlement-time check), which is what [[Synchronous Composability Across Rollups]] is about ([Fabric](https://eth-fabric.github.io/website/education/composability/atomic-composability)).

### Three Levels of Done

| Level | Who says so | Typical speed | What can still undo it |
|---|---|---|---|
| **Soft confirmation** | The rollup's sequencer | Milliseconds (Flashblocks: 200 ms) | The sequencer changing its mind |
| **Confirmed / finalized ordering** | The shared sequencer's or confirmation layer's BFT quorum | Seconds, sub-second in 2026 | A safety failure of that quorum (more than a third faulty) |
| **Settled** | Ethereum, after the batch is posted and finalized (and, for optimistic rollups, the [[Optimistic Oracles and Challenge Windows#Rollup Fault Proofs, the Same Pattern With Days\|challenge window]]) | ~15 minutes to days | Ethereum itself |

The middle row is the product a shared sequencer actually sells. Arbitrum's blog describes Espresso giving chains "confirmations in ~5 seconds" against Ethereum's "up to 15 minutes or more" ([Arbitrum blog, Jul 2025](https://blog.arbitrum.io/how-espresso-powers-arbitrum-chains/)). For how preconfirmations fill the first row on based rollups, see [[Based Preconfirmations and Proposer Lookahead]].

## ***How We Got Here***

---

*Shared sequencing was the 2023 answer to centralized sequencers. Two networks shipped; adoption stayed small, one network shut down, and the other quietly changed what it sells. The atomicity goal moved to Ethereum L1 itself.*

```mermaid
timeline
    title Shared sequencers, 2023 to 2026
    2023 : Astria founded on Celestia, $5.5M seed
         : Espresso testnets with OP Stack and Polygon zkEVM chains
         : Latency-competition paper (Oct)
    2024 : Espresso Gibraltar testnet with Arbitrum Nitro
         : Decentralized Timeboost spec (Sep)
         : Espresso Mainnet 0, 100 nodes (Oct to Nov)
    2025 : Espresso proof of stake on Decaf testnet (Apr)
         : Espresso confirms Arbitrum chains in ~5 s (Jul)
         : Starknet runs three sequencers (Sep)
         : Compose shared publisher announced (Oct)
         : Astria halts (Dec 1)
    2026 : Espresso proof of stake on mainnet (Mar 4)
         : Espresso consensus redesign (Sep)
         : 334 ms median finality on 100 validators (Oct)
```

- **2023, the pitch.** Astria launched in 2023 on Celestia, called itself the "first decentralized shared sequencing layer" and raised $5.5M (seed, Maven 11) then $12.5M (2024, dba and Placeholder) ([The Block](https://www.theblock.co/post/381138/celestia-based-astria-network-sunsets-sequencer-network-after-raising-18-million)). Espresso's 2023 testnets ran an OP Stack chain (built by Caldera) and a Polygon zkEVM chain ([Espresso changelog](https://docs.espressosys.com/network/network/changelog)). In October 2023 Mamageishvili and Schlegel showed that a shared sequencer with first-come ordering makes latency races *more* wasteful ([arXiv 2310.02390](https://arxiv.org/pdf/2310.02390)); see [[#Trade-offs & Open Problems|Trade-offs]].
- **2024, Arbitrum and mainnet.** Espresso's Gibraltar and Cappuccino testnets added Arbitrum Nitro support ([changelog](https://docs.espressosys.com/network/network/changelog)). In September 2024 Espresso and Offchain Labs published a **Decentralized Timeboost** spec: a sequencer committee tolerating "up to one-third Byzantine" members, with threshold-encrypted transactions decrypted only after ordering ([Arbitrum research forum](https://research.arbitrum.io/t/decentralized-timeboost-specification/9676)). Espresso's Mainnet 0 followed, with 100 permissioned nodes run by 20 to 22 operators (the changelog and the whitepaper give different counts) (the changelog says October 2024; CoinDesk reported the launch on Nov 11, 2024) ([changelog](https://docs.espressosys.com/network/network/changelog); [CoinDesk](https://hotfix.coindesk.com/tech/2024/11/11/espressos-mainnet-confirmation-layer-goes-live)).
- **2025, small adoption.** By July, the Arbitrum blog listed RARI Chain, LogX and AppChain as live on Espresso, with ApeChain and others "expected to integrate", and noted that "An Espresso integration requires chain operators to operate a Nitro fork" ([Arbitrum blog](https://blog.arbitrum.io/how-espresso-powers-arbitrum-chains/)). Astria rolled back its one major enshrined integration (its Flame EVM rollup), shut its Celestia validator, then "intentionally halted" the network at block 15,360,577 on Monday, Dec 1, 2025, without a published reason ([The Block](https://www.theblock.co/post/381138/celestia-based-astria-network-sunsets-sequencer-network-after-raising-18-million)). Meanwhile Starknet decentralized its *own* sequencing (three sequencers, Sep 1, 2025) and ssv.network proposed Compose (Oct 21, 2025).
- **2026, a different product.** Espresso's permissionless delegated proof of stake reached Ethereum mainnet on March 4, 2026 ([changelog](https://docs.espressosys.com/network/network/changelog)). A September 2026 upgrade rebuilt consensus and networking (reported, see [[#Espresso, HotShot and EspressoDA|below]]). Its docs now pitch "Real-Time Financial Infrastructure for Payments, Stablecoins, and Tokenized Assets" ([Espresso docs](https://docs.espressosys.com/network)).

## ***How It Works***

---

*All three designs share one pipeline: rollup transactions go into a BFT-ordered stream, the stream's data is made available, and each rollup derives its blocks from its slice. They differ in who orders, who publishes to Ethereum, and how a rollup is stopped from posting something different from what the stream finalized.*

### The Common Pipeline

```mermaid
sequenceDiagram
    participant U as User
    participant RA as Rollup A node
    participant SS as Shared sequencer (BFT validators)
    participant DA as Data availability
    participant RB as Rollup B node
    participant L1 as Ethereum
    U->>RA: tx (namespace A)
    RA->>SS: wrap and submit
    SS->>SS: agree on block N: [A:tx1, B:tx7, A:tx2]
    SS->>DA: publish block N
    SS-->>RA: block N finalized (soft for the rollup)
    RA->>RA: filter namespace A, execute tx1, tx2
    RB->>DA: read block N, filter namespace B, execute tx7
    RA->>L1: post batch / state for settlement
```

The roles map onto [[Logs and Streaming|log]] vocabulary: the shared sequencer is the log's sequencer and consensus, the data layer is its storage, and each rollup is a consumer that replays its partition. Nothing in this picture needs the sequencer to know what tx1 does.

### Astria, a Lazy Sequencer on Celestia

Astria followed the pipeline closely ([Astria](https://hackmd.io/@astriaorg/HJuukb6oT)):

- **Write path.** Users send transactions to the rollup's node (for EVM rollups, Astria's modified Geth). A **Composer** acts as a gas station: it pulls pending transactions from the rollup's mempool and wraps them in Astria transactions.
- **Ordering.** Astria's validators order everything into a meta-block across rollups, and "the finalized shared sequencer blocks are posted to Celestia" for data availability (see [[Data Availability Sampling]] for how Celestia checks availability).
- **Read path.** Each rollup runs a **Conductor**, "a light client of the shared sequencer and data availability networks", which filters the rollup's transactions and hands them to the rollup node through an `ExecuteBlock` call.
- **Two commitment levels.** Zellic's audit describes blocks read straight from the sequencer as **soft** once executed, and as final only when the same block is also fetched from Celestia, "the ultimate source of truth" ([Zellic](https://reports.zellic.io/publications/astria-shared-sequencer/sections/component-conductor-title)).

That split, a fast BFT answer backed later by the data layer, is the [[#Three Levels of Done|three levels]] in practice.

### Espresso, HotShot and EspressoDA

**HotShot consensus.** A variant of [[Byzantine Fault Tolerance#HotStuff: Linear and Pipelined|HotStuff]] adapted to [[Proof-of-Stake Consensus|proof of stake]] ([Espresso HackMD](https://hackmd.io/@EspressoSystems/HotShot-and-Tiramisu)):

- Each view has a designated leader who proposes a block; nodes vote only to the next leader, which keeps communication linear in the common case.
- **Commit rule:** a block commits when it and a block from the immediately following view that extends it both gather a quorum certificate.
- Views are grouped into **epochs** with a fixed, stake-weighted node set per epoch; stake is tracked on the L1.
- View synchronization uses the Naor–Keidar synchronizer rather than HotStuff's pacemaker, with linear communication and constant latency when things go well.
- Finality takes three network round trips (two with HotStuff-2); under attack it degrades toward Ethereum-like block times.

**EspressoDA (first called Tiramisu).** Three layers, so availability doesn't rest on the cheapest one ([Espresso HackMD](https://hackmd.io/@EspressoSystems/HotShot-and-Tiramisu)):

| Layer | What it does | Trust |
|---|---|---|
| **VID (Savoiardi)** | Erasure-codes each payload and gives every HotShot node one share; any ~1/4 of nodes can rebuild it; total traffic $O(L)$ for an $L$-byte payload instead of $L \times N$ | Breaking it needs a supermajority of all nodes |
| **DA committee (Mascarpone)** | An elected committee of under 200 nodes holds full copies for fast retrieval | Cheaper to bribe, so only a fast path |
| **CDN (Cocoa)** | Optional, untrusted content delivery network for speed | None, an optimization |

VID is [[Erasure Coding]] used for dispersal rather than sampling: instead of light clients sampling (as in [[Data Availability Sampling]]), each validator stores one coded share and the quorum certificate attests that enough shares are out.

**Light client and the stake table.** A contract on Ethereum and on Arbitrum One tracks HotShot, checking aggregated BLS signatures from at least two thirds of stake ([Espresso whitepaper, Oct 2025](https://cdn.prod.website-files.com/644e8164d74e6103940fd73a/6989829929d119d1be5a19d7_espresso-whitepaper.pdf)). Since March 4, 2026 the validator set is permissionless: the top 100 by delegated stake each epoch ([changelog](https://docs.espressosys.com/network/network/changelog)).

**The 2026 redesign.** A news report of the Espresso Foundation's September 14, 2026 announcement says about 100 validators rolled out a "ground-up redesign" on Sept 9: blocks finalize in three network hops instead of seven or more because the chaining step was removed, gossip was replaced by a fully connected encrypted mesh called CliqueNet, block building moved into the leader, and share commitments switched to BLAKE3 ([CoinStats](https://coinstats.app/en/news/00dedbbd70b5290c94d1ee86447f179f28eee89eab6f2051ad01609b567212ec_Espresso-Mainnet-Upgrade-Brings-Subsecond-Transaction-Finality/)). Espresso's own repository states that as of October 2026 mainnet consensus on 100 validators had a median time to finality of **334 ms** ([GitHub](https://github.com/EspressoSystems/espresso-network)).

### From Shared Sequencer to Confirmation Layer

*In production, Espresso doesn't take ordering away from rollups. Each rollup's own sequencer still orders and soft-confirms; Espresso finalizes what that sequencer published and makes the rollup unable to post anything else to Ethereum.*

The Arbitrum Nitro integration shows the mechanics ([Espresso docs](https://docs.espressosys.com/network/concepts/rollup/integrating-an-optimistic-rollup/nitro/using-tee-with-nitro)):

1. The chain's sequencer soft-confirms as before, and the transactions "are also sent to Espresso to provide a stronger confirmation secured by BFT consensus".
2. The **batch poster runs inside a TEE** (Intel SGX via Gramine) and posts a batch only after HotShot has finalized it. Before posting it checks that the batch's transactions match the chain's namespace and that the HotShot block is a valid leaf in the Merkle tree kept by Espresso's light-client contract on Ethereum.
3. The TEE signs the batch's blob hashes; the rollup's Sequencer Inbox contract checks that signature and reverts if it is wrong.
4. **Escape hatch:** the batch poster first asks the contract `IsHotshotLive`. If Espresso is down, each chain chooses either to wait or to post *without* the consistency check.

So the guarantee is "the sequencer can't **equivocate**": once Espresso confirms a block, "the chain cannot post a different version to Ethereum" ([Arbitrum blog](https://blog.arbitrum.io/how-espresso-powers-arbitrum-chains/)). That is a narrower product than shared sequencing, and Espresso now describes it that way: finality "through decentralized Proof of Stake consensus, not sequencer confirmations", with each application environment running its own sequencer ([Espresso docs](https://docs.espressosys.com/network)). See [[TEE-Attested Block Building#Espresso's Batcher, a Guard at the Exit|TEE-Attested Block Building]] for the OP Stack version, the cost of checking the attestation and what a break would allow, and [[Confidential Computing]] for the hardware.

### Worked Example, Stopping an Equivocating Sequencer

*Illustrative, my numbers.* Chain X is an Arbitrum Orbit chain on Espresso. Its sequencer is one operator.

| Time | Event |
|---|---|
| t = 0.00 s | Bob pays Carol 1,000 USDC on X. The sequencer soft-confirms in block 501. |
| t = 0.05 s | The sequencer sends block 501 (namespace X) to Espresso. |
| t ≈ 0.4 s | HotShot finalizes Espresso block 9,120 containing it. Carol's wallet, reading Espresso, now treats the payment as final ordering. |
| t = 60 s | The operator, colluding with Bob, builds a different block 501' without the payment and asks the batch poster to publish it. |
| t = 60 s | The TEE batch poster looks for 501' in Espresso's Merkle tree, doesn't find it, and refuses. A batch signed by anything other than the attested TEE key reverts at the Sequencer Inbox. |
| later | Block 501, as Espresso finalized it, reaches Ethereum and settles. |

Without Espresso, Carol's only protection between t = 0 and settlement would have been the operator's reputation. The weak points are visible too: if the TEE is broken, or if Espresso is "down" and the chain is configured to post without the check, the protection disappears.

### Compose, a Shared Publisher Over Independent Sequencers

*Compose keeps every rollup's sequencer and adds a coordinator, the shared publisher, that runs a two-phase commit over cross-rollup bundles and publishes all participating rollups' blocks to Ethereum in one transaction. It aims at atomic execution, not just inclusion.*

ssv.network announced Compose on Oct 21, 2025 as a "based interoperability layer" built as a Based Application on Ethereum's validator set: "Sequencers coordinate via a two-phase commit protocol to ensure atomicity", and "Ethereum validators publish the superblock, which contains all the multi-chain transactions" ([ssv.network](https://ssv.network/blog/from-dvt-to-interoperability-introducing-compose)). Validators opt in through SSV first, with "a fully permissionless system that relies on the entire Ethereum validator set" as the stated goal.

The draft design paper fills in the protocol ([Shared Publisher draft](https://hackmd.io/@oT2J2TRvTjeCI2e2UzSLCg/rJR1V_i_xl)):

- **Mailboxes.** A cross-rollup call is a `write` to a mailbox on the source rollup; the destination sequencer inserts the matching message as an `addMessage` transaction before running the bundle, and a `read` of a missing message reverts. Calls that depend on responses need re-simulation.
- **Voting.** Each sequencer simulates its part and votes 0 or 1. The publisher sends `Decided(1)` only if every vote is 1, and `Decided(0)` on any 0 or on timeout.
- **Who publishes.** When a new Ethereum slot's proposer is in the opted-in publisher set, that proposer becomes the publisher; otherwise the current one continues.
- **Superblock.** The publisher aggregates every participating rollup's block into one superblock and posts it to L1 as a single transaction, so all legs land in the same L1 block.

$$
\text{Decided} = \bigwedge_{i=1}^{k} v_i \quad\text{(and 0 if any } v_i \text{ is missing at the timeout)}
$$

*In words:* the bundle commits only if every participating rollup's sequencer simulated its leg successfully and said so in time; one "no" or one silent sequencer aborts it everywhere. This is classic [[Distributed Transactions#Two-Phase Commit|2PC]] with the publisher as coordinator.

```mermaid
sequenceDiagram
    participant U as User
    participant SA as Sequencer A
    participant P as Shared publisher
    participant SB as Sequencer B
    participant L1 as Ethereum
    U->>SA: cross-rollup request (burn on A, mint on B)
    SA->>P: forward request
    P->>SA: start instance 42
    P->>SB: start instance 42
    Note over SA,SB: lock local txs, simulate, exchange mailbox messages
    SA->>P: vote 1
    SB->>P: vote 1
    P->>SA: Decided(1)
    P->>SB: Decided(1)
    Note over SA,SB: include both legs, unlock
    SA->>P: block + proof for the period
    SB->>P: block + proof for the period
    P->>L1: superblock with aggregated proof
```

*Example (my numbers):* Alice's burn-on-A, mint-on-B bundle from [[#Atomic Inclusion vs Atomic Execution|above]] arrives as instance 42. Sequencer A simulates the burn against A's current state, finds only 80 USDC and votes 0. The publisher sends `Decided(0)` to both; B never includes the mint. Compared with lazy inclusion, the price is that both sequencers **lock** their local transactions while the instance runs, and a slow or crashed sequencer stalls the others until the timeout, the familiar blocking problem of 2PC (see [[Distributed Transactions#Why 2PC Blocks: a Worked Example|why 2PC blocks]]).

**Settlement and rollback.** The published Go package for the Superblock Construction Protocol groups work into **periods** of 10 Ethereum epochs. The publisher waits for proofs from all chains, requests one network proof, and publishes it to L1; if the network proof isn't ready within 9 epochs it broadcasts a rollback to the last finalized superblock and sequencers drop unfinalized blocks ([SBCP package](https://pkg.go.dev/github.com/compose-network/specs/compose/sbcp)). A later "SBCP v2" spec change removes the v1 slot coupling so that "rollups keep independent block times" and bounds rollbacks to superblock boundaries ([specs PR #3](https://github.com/compose-network/specs/pull/3)). The aggregated proof is the [[Recursive Proof Aggregation]] problem.

### Decentralizing One Rollup's Sequencer Instead

The other path to decentralization skips sharing entirely:

- **Starknet** (v0.14.0, mainnet Sep 1, 2025): "Decentralized sequencing is introduced, with three sequencers" that take turns building blocks and agree with Tendermint; block time fell from about 30 s to about 6 s, and a `PRE_CONFIRMED` block status was added ([Starknet version notes](https://docs.starknet.io/resources/version-notes/)).
- **Arbitrum.** Its docs keep a long-term plan for "decentralized fair sequencing", where a committee collectively decides order, with no timeline ([Arbitrum docs](https://docs.arbitrum.io/sequencer)). The 2024 Decentralized Timeboost spec was the concrete version. What shipped instead was a centralized auction: Timeboost from April 2025, then priority-fee rounds (see [[Fair Ordering]]). Arbitrum's June 2026 product priorities don't mention sequencer decentralization; they describe 125 ms ordering rounds that "can capture additional revenue to Arbitrum One" ([Arbitrum blog](https://blog.arbitrum.io/product-priorities-2026/)).
- **OP Stack.** Optimism's August 2025 partnership with Flashbots spreads Flashblocks ("200ms confirmation times", live at the time on Base and Unichain), rollup-boost for third-party builders, and TEE-verified block building ([Optimism](https://www.optimism.io/blog/optimism-partners-with-flashbots); see [[TEE-Attested Block Building]]). Base has since dropped Flashblocks for real 200 ms blocks, with its Denim upgrade on November 5, 2026 ([Base](https://docs.base.org/upgrades/denim/200ms-blocks)). These make one sequencer faster and more verifiable; they don't replace it.
- **Based rollups** hand ordering to Ethereum's own proposers, which makes L1 the shared sequencer for every based rollup; see [[Based Preconfirmations and Proposer Lookahead]].

### The Designs Side by Side

| Design | Who orders | Executes? | Cross-rollup guarantee | Data | Status (Dec 2026) |
|---|---|---|---|---|---|
| Astria | Astria validators | No (lazy) | Atomic inclusion | Celestia | Halted Dec 1, 2025 |
| Espresso as shared sequencer | HotShot validators | No (lazy) | Atomic inclusion; CIRC mailboxes for more (design) | EspressoDA | Not how it is used in production |
| Espresso as confirmation layer | Each chain's own sequencer | No | None by itself; stops equivocation | EspressoDA, then L1 | Mainnet, PoS since Mar 2026 |
| Compose shared publisher | Each rollup's sequencer, coordinated | Yes, simulated per instance | Atomic execution via 2PC, settled by one proof | Ethereum | Announced Oct 2025; specs and code public; no mainnet found |
| Decentralized single-rollup sequencer | The rollup's own validator set | Yes | None across rollups | Rollup's choice | Starknet (3 sequencers) |
| Based sequencing | Ethereum proposers | Builders simulate | Via L1 (see synchronous composability) | Ethereum | Taiko in production |

## ***Where It Is Now***

---

*As of December 19, 2026, no major rollup uses a shared sequencer to order its transactions. One network survives and sells fast finality; one proposal coordinates independent sequencers; the large ecosystems decentralize slowly or not at all and sell ordering instead.*

- **Astria** is gone: halted Dec 1, 2025 after $18M raised, with no retrospective published by the time The Block reported it ([The Block](https://www.theblock.co/post/381138/celestia-based-astria-network-sunsets-sequencer-network-after-raising-18-million)).
- **Espresso** is live with permissionless proof of stake (top 100 validators by delegated stake, since Mar 4, 2026) and reports 334 ms median finality as of October 2026 ([changelog](https://docs.espressosys.com/network/network/changelog); [GitHub](https://github.com/EspressoSystems/espresso-network)). Its docs name Arbitrum, Celo, ApeChain, Morph, RARI Chain and Litecoin's LitVM as partners, and target payments, stablecoins and collateral management ([Espresso docs](https://docs.espressosys.com/network)). Celo's H1 2026 engineering retro says the Espresso integration made "major headway", with Celo Sepolia planned for Q3 2026 and mainnet "shortly after" ([Celo forum](https://forum.celo.org/t/h1-2026-engineering-retro-h2-2026-roadmap/13528)); I couldn't confirm that it is live on Celo mainnet. In December 2026 Espresso was reported planning hash-based (post-quantum) signatures in consensus by Q1 2027 ([KuCoin, via ME News](https://www.kucoin.com/news/flash/espresso-to-upgrade-consensus-to-hash-based-cryptography-for-quantum-and-ai-resistance-mainnet-launch-expected-q1-2027)).
- **Compose** has public specs and Go code for its publisher and the SBCP v2 revision ([SBCP package](https://pkg.go.dev/github.com/compose-network/specs/compose/sbcp)); I found no mainnet launch.
- **Big rollups** keep their own sequencers. Arbitrum One runs one logical sequencer ([Arbitrum docs](https://docs.arbitrum.io/sequencer)), and its 2026 priorities focus on priority-fee ordering and a ~125 ms sequencer feed ([Arbitrum blog](https://blog.arbitrum.io/product-priorities-2026/)); OP Stack chains add Flashblocks.
- **Where atomicity went:** to designs anchored on Ethereum L1, such as the Ethereum Economic Zone and SCOPE, and to asynchronous interop like Optimism's; see [[Synchronous Composability Across Rollups]].

## ***Trade-offs & Open Problems***

---

*The reasons shared sequencing stalled are mostly economic and contractual, not algorithmic: rollups would hand away ordering revenue and control for a guarantee (atomic inclusion) that is weaker than it sounds, and a shared ordering point makes latency races worse.*

- **Rollups give up their best product.** The sequencer's ordering rights are where a rollup earns MEV and priority fees. Arbitrum's 2026 roadmap treats ordering as a revenue line ([Arbitrum blog](https://blog.arbitrum.io/product-priorities-2026/)). Joining a shared sequencer means sharing that revenue under rules nobody settled; the Flashbots discussion left "how to share cost or revenue" as an open question ([Flashbots Collective, Oct 2023](https://collective.flashbots.net/t/the-economics-of-shared-sequencing/2514)). *My reading:* that, more than any protocol flaw, explains why the confirmation-layer product (keep your sequencer, add finality) found more takers than shared ordering.
- **Atomic inclusion is a weak selling point.** Without execution guarantees, cross-rollup bundles can half-succeed in effect ([Fabric](https://eth-fabric.github.io/website/education/composability/atomic-inclusion)). Even atomic *execution* isn't clearly better for the arbitrageurs it was meant to attract: Silva and Livshits model arbitrage across two constant-product pools and find that "switching to atomic execution does not always improve profits"; with equal failure rates on both rollups the expected difference is negative ([arXiv 2410.11552](https://arxiv.org/html/2410.11552v3)).
- **Shared ordering intensifies latency races.** Under first-come-first-served ordering, a shared sequencer pays a bigger prize for being first, so traders spend more on speed:

$$
\frac{\text{waste}_{\text{separate}}}{\text{waste}_{\text{shared}}} = 2^{-1/(\beta-1)}
$$

*In words:* with cost of speed growing like $s^\beta$, two separate sequencers waste a fraction $2^{-1/(\beta-1)}$ of what one shared sequencer does ([Mamageishvili and Schlegel](https://arxiv.org/pdf/2310.02390)). *Example:* with $\beta = 2$, trade value $v = 4$ and units chosen so the noise density $f(0) = 1$, the shared sequencer's equilibrium investment is $(f(0)v/\beta)^{\beta/(\beta-1)} = (4/2)^2 = 4$, while two separate sequencers draw $2 \cdot (f(0)v/2\beta)^{\beta/(\beta-1)} = 2 \cdot (4/4)^2 = 2$: half the waste. If the ordering rule is a bid that the protocol captures instead, the same paper finds shared sequencing raises at least as much revenue (with no bid cap). See [[Fair Ordering]].
- **A new consensus to secure, and to depend on.** A shared sequencer is another BFT system whose liveness gates every rollup on it. Espresso's escape hatch lets a chain post unchecked batches when HotShot is down, which keeps the chain alive but drops the anti-equivocation guarantee exactly when it is needed ([Espresso docs](https://docs.espressosys.com/network/concepts/rollup/integrating-an-optimistic-rollup/nitro/using-tee-with-nitro)).
- **Hardware trust.** The Nitro integration relies on an SGX batch poster; a TEE break lets the operator post blocks Espresso never finalized. See [[Confidential Computing]].
- **Coordinator blocking.** Compose's shared publisher is a 2PC coordinator: sequencers lock local transactions while an instance runs, a slow participant delays everyone, and a missing network proof rolls back a whole period. Bounding the cost of rollback (SBCP v2) and making the publisher set permissionless are still open.
- **Who should be the shared sequencer?** Based rollups argue it should be Ethereum's own proposers, with no extra validator set; the cost is L1 latency unless preconfirmations fill the gap ([[Based Preconfirmations and Proposer Lookahead]]).

## ***Resources***

---

*Primary docs from the teams that built each design first, then the economics papers that explain why adoption stalled.*

**Espresso**
- [Designing the Espresso Network: HotShot and Tiramisu](https://hackmd.io/@EspressoSystems/HotShot-and-Tiramisu) (Espresso, HackMD).
- [Espresso Network whitepaper v1.0](https://cdn.prod.website-files.com/644e8164d74e6103940fd73a/6989829929d119d1be5a19d7_espresso-whitepaper.pdf), Oct 2025.
- [Changelog](https://docs.espressosys.com/network/network/changelog), [releases](https://docs.espressosys.com/network/releases), [overview](https://docs.espressosys.com/network), [Using TEE with Nitro](https://docs.espressosys.com/network/concepts/rollup/integrating-an-optimistic-rollup/nitro/using-tee-with-nitro).
- [espresso-network repository](https://github.com/EspressoSystems/espresso-network) (334 ms benchmark note).
- [How Espresso Powers Arbitrum Chains](https://blog.arbitrum.io/how-espresso-powers-arbitrum-chains/), Arbitrum blog, Jul 2025.
- News: [CoinDesk on Mainnet 0](https://hotfix.coindesk.com/tech/2024/11/11/espressos-mainnet-confirmation-layer-goes-live); [CoinStats on the Sept 2026 upgrade](https://coinstats.app/en/news/00dedbbd70b5290c94d1ee86447f179f28eee89eab6f2051ad01609b567212ec_Espresso-Mainnet-Upgrade-Brings-Subsecond-Transaction-Finality/); [KuCoin on the post-quantum plan](https://www.kucoin.com/news/flash/espresso-to-upgrade-consensus-to-hash-based-cryptography-for-quantum-and-ai-resistance-mainnet-launch-expected-q1-2027); [Celo H1 2026 retro](https://forum.celo.org/t/h1-2026-engineering-retro-h2-2026-roadmap/13528).

**Astria**
- [Astria: Sequencing Aztec](https://hackmd.io/@astriaorg/HJuukb6oT) (Astria, HackMD).
- [Zellic audit: the Conductor](https://reports.zellic.io/publications/astria-shared-sequencer/sections/component-conductor-title).
- [Astria shutdown](https://www.theblock.co/post/381138/celestia-based-astria-network-sunsets-sequencer-network-after-raising-18-million), The Block, Dec 2, 2025.

**Compose**
- [From DVT to interoperability: introducing Compose](https://ssv.network/blog/from-dvt-to-interoperability-introducing-compose), ssv.network, Oct 21, 2025.
- [Shared Publisher draft paper](https://hackmd.io/@oT2J2TRvTjeCI2e2UzSLCg/rJR1V_i_xl); [SBCP Go package](https://pkg.go.dev/github.com/compose-network/specs/compose/sbcp); [SBCP v2 spec PR](https://github.com/compose-network/specs/pull/3).

**Concepts and economics**
- Fabric: [Atomic inclusion](https://eth-fabric.github.io/website/education/composability/atomic-inclusion), [Atomic composability](https://eth-fabric.github.io/website/education/composability/atomic-composability).
- [Shared Sequencing and Latency Competition as a Noisy Contest](https://arxiv.org/pdf/2310.02390), Mamageishvili and Schlegel, 2023; [discussion](https://collective.flashbots.net/t/the-economics-of-shared-sequencing/2514).
- [Atomic Execution is Not Enough for Arbitrage Profit Extraction in Shared Sequencers](https://arxiv.org/html/2410.11552v3), Silva and Livshits, 2024 to 2025.

**Single-rollup sequencing**
- [Arbitrum: The Sequencer and censorship resistance](https://docs.arbitrum.io/sequencer); [Decentralized Timeboost spec](https://research.arbitrum.io/t/decentralized-timeboost-specification/9676); [Arbitrum 2026 product priorities](https://blog.arbitrum.io/product-priorities-2026/).
- [Starknet version notes](https://docs.starknet.io/resources/version-notes/) (v0.14.0).
- [Optimism partners with Flashbots](https://www.optimism.io/blog/optimism-partners-with-flashbots), Aug 2025.

## ***Related Notes***

---

*The ordering and commit theory underneath, the rollup-sequencing notes beside this one, and the systems a shared sequencer leans on.*

- [[Shared Logs]] — one ordered log for many readers, the shape of a lazy shared sequencer.
- [[Logs and Streaming]] — partitions, consumers and replay.
- [[Deterministic Transactions]] — order first, execute later.
- [[Distributed Transactions]] — two-phase commit and why it blocks, as in Compose's publisher.
- [[Byzantine Fault Tolerance]] — HotStuff, the base of HotShot.
- [[Proof-of-Stake Consensus]] — stake-weighted validator sets and Ethereum's slots and finality.
- [[Synchronous Composability Across Rollups]] — atomic execution across rollups and L1, where the atomicity goal went.
- [[Based Preconfirmations and Proposer Lookahead]] — L1 proposers as the shared sequencer.
- [[Fair Ordering]] — MEV, Timeboost and priority-fee ordering.
- [[Enshrined Proposer-Builder Separation]] — the L1 builder market that based designs sell into.
- [[Data Availability Sampling]] — Celestia's availability checks under Astria.
- [[Erasure Coding]] — the coding behind EspressoDA's VID.
- [[Recursive Proof Aggregation]] — one proof over many rollups' blocks, as Compose's settlement needs.
- [[Restaking and Shared Security]] — another way rollups and services share one validator set.
- [[TEE-Attested Block Building]] — the batch poster's enclave next to TEE block builders, and what each one's attestation proves.
- [[Confidential Computing]] — the TEE batch poster's trust base.
- [[Intent-Based Interop and Solvers]] — cross-rollup transfers without shared ordering: solvers front funds and settle later.
- [[Optimistic Oracles and Challenge Windows]] — fault-proof windows (OP Stack, BoLD) and ETHBEAT's 5-day Stage 1 minimum.
- [[Rollup Escape Hatches and Forced Inclusion]] — what users can do when the one sequencer censors, halts or closes down.
- Planned: [[Cross-Chain Bridge Security]].
