---
aliases:
  - Proving Markets
  - Prover Markets
  - Proof Markets
  - Prover Incentives
  - Prover Networks
  - Decentralized Prover Networks
  - Snarketplace
tags:
  - distributed-systems
  - frontier
  - cryptography
  - zero-knowledge
  - mechanism-design
  - consensus
  - blockchain
status: complete
sources:
  - https://docs.minaprotocol.com/mina-protocol/snark-workers
  - https://docs.minaprotocol.com/mina-protocol/scan-state
  - https://docs.minaexplorer.com/guides/guide-to-snark-work
  - https://forums.minaprotocol.com/t/discussions-on-the-snarketplace-design/5394
  - https://docs.succinct.xyz/docs/protocol/spn/auction
  - https://blog.succinct.foundation/mainnet/
  - https://blog.succinct.xyz/succinct-2025-recap/
  - https://github.com/DefiLlama/dimension-adapters/pull/11369
  - https://docs.boundless.network/developers/proof-lifecycle
  - https://boundlessfdn.org/blog/guide-to-boundless
  - https://crypto.news/boundless-mainnet-launches-with-vision-of-internet-scale-for-blockchains/
  - https://arxiv.org/abs/2404.06495
  - https://docs.aztec.network/participate/basics/blocks
  - https://docs.taiko.xyz/protocol/proving-system
  - https://hackmd.io/@willcorcoran/S1A840ZMZg
  - https://hackmd.io/@willcorcoran/Sk8lhzXfbe
  - https://ethproofs.org/blog/the-ethproofs-on-prem-proving-initiative-updated-real-time-proving-grants
  - https://ethproofs.org/
  - https://eips.ethereum.org/EIPS/eip-8025
  - https://zkevm.ethereum.foundation/blog/eip-8025-optional-execution-proofs-hegota
  - https://blog.ethereum.org/en/2026/09/07/protocol-hegota-eips
  - https://etherworld.co/ethereum-protocol-update-acdc-189/
  - https://eipsinsight.com/upgrade/hegota
  - https://github.com/ethereum/ethereum-org-website/pull/19899
  - https://ethresear.ch/t/an-ethereum-prover-market-proposal/22834
  - https://rig.ethereum.org/post/prover-killers-killer
  - https://zkevm.ethereum.foundation/blog/repricings-for-block-proving-part-1
  - https://ethresear.ch/t/the-hunt-tracking-organic-prover-killer-blocks-on-ethereum/22332
  - https://arxiv.org/pdf/2509.17126
  - https://eips.ethereum.org/EIPS/eip-8292
  - https://eth2book.info/latest/part2/building_blocks/aggregator/
  - https://hackmd.io/@goatresearch/H1G2tOCwGx
  - https://ethlabs.org/writings/pq-orbit.html
created: 2026-12-18
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Cheap to Check, Costly to Make|Cheap to Check, Costly to Make]]
    - [[#What a Proof Costs|What a Proof Costs]]
    - [[#Three Ways to Pay|Three Ways to Pay]]
    - [[#Liveness When Nobody Is Paid|Liveness When Nobody Is Paid]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Mina's Snarketplace: Work Bought by the Block|Mina's Snarketplace: Work Bought by the Block]]
    - [[#Open Proof Markets: Auctions With Stake|Open Proof Markets: Auctions With Stake]]
    - [[#Rollups: Proving as a Paid Protocol Role|Rollups: Proving as a Paid Protocol Role]]
    - [[#Ethereum L1: Altruistic Provers and What Comes Next|Ethereum L1: Altruistic Provers and What Comes Next]]
    - [[#Prover Killers: When Gas Misprices Proving|Prover Killers: When Gas Misprices Proving]]
    - [[#Aggregators in Lean Consensus|Aggregators in Lean Consensus]]
    - [[#The Designs Side by Side|The Designs Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*A succinct proof is cheap for everyone to check and expensive for someone to make. Every system that relies on proofs therefore has to answer three questions: who makes them, who pays, and what happens when nobody does. The answers decide liveness and centralization, not safety.*

- **Safety is free, liveness is not.** A wrong proof fails verification, so a bad prover cannot fork a chain (EIP-8025 says a forged proof "cannot fork the chain, slash a validator, or otherwise affect consensus state", [EIP-8025](https://eips.ethereum.org/EIPS/eip-8025)). A *missing* proof is the real risk: blocks stall, transactions wait, or the system falls back to slower checking.
- **Three ways to pay.** From fees (Mina block producers buy proofs with transaction fees; Succinct requesters pay per proof), from new tokens (Mina's coinbase, Boundless's Proof of Verifiable Work emissions, Aztec's checkpoint rewards), or not at all (Ethereum's BLS aggregators today, the altruistic provers of EIP-8025, the aggregators of EIP-8292).
- **Two market shapes.** A *protocol-embedded* market makes proving part of producing a block (Mina's rule that a producer must buy as much proof work as it adds transactions). An *open* market sells proofs to anyone by auction, with stake that is slashed when a winner misses the deadline (Succinct's reverse auction, Boundless's reverse Dutch auction with a bounty for whoever finishes a failed job).
- **Cost has collapsed, deadlines have not.** Ethproofs measured Ethereum block proofs falling "from $1.69 to under a penny" during 2025 ([Ethproofs review](https://hackmd.io/@willcorcoran/S1A840ZMZg)), and its cohort table shows about $0.0007 to $0.0036 per block proof in late 2026 ([Ethproofs](https://ethproofs.org/)). The hard part is now proving *every* block within 10 seconds on hardware a home or office can run, and pricing the transactions that make blocks slow to prove ("prover killers").
- **As of December 18, 2026:** Ethereum's optional execution proofs (EIP-8025, altruistic proving) were declined for the Hegotá fork on October 15; the post-quantum aggregator proposal (EIP-8292) has "no explicit protocol rewards or penalties for aggregators" and calls that an open question; Succinct and Boundless run open prover markets; Aztec pays provers 30% of checkpoint rewards and prunes unproven blocks; Taiko's live configuration has a liveness bond of zero and whitelisted provers.

## ***The Problem***

---

*Proving is real work done on a deadline by someone who could stop at any time. A system that depends on proofs has to recruit that work, pay for it, and keep running when it doesn't arrive.*

**Proofs moved from a feature to a dependency.** In [[Recursive Proof Aggregation]] a tree of provers turns thousands of facts into one proof. Once a chain *requires* that proof, for its state (Mina), its rollup settlement (Aztec, Taiko), its execution (Ethereum's zkEVM plans) or its votes (post-quantum attestations, see [[Post-Quantum Signature Aggregation]]), the chain stops when the provers stop. The cryptography makes the proof trustworthy; it says nothing about whether anyone will bother to make it.

**Three questions every design answers.**

| Question | Why it matters | Example answers |
|---|---|---|
| Who proves? | Determines hardware needs and who can join | Anyone (Mina, Boundless); stakers (Succinct); whitelisted operators (Taiko); opt-in volunteers (EIP-8025) |
| Who pays, and from what? | Determines whether proving is sustainable and who bears prover-killer costs | Transaction fees, token issuance, the builder, or nobody |
| What happens if no proof arrives? | Determines liveness | Transactions left out (Mina), blocks pruned (Aztec), bond slashed (Taiko, Succinct, Boundless), fall back to re-execution (EIP-8025) |

**It is a distributed-systems problem, not only an economics one.** Provers are remote nodes with variable speed, correlated failures (the same zkVM bug or the same slow block hits all of them), and their own interests. Assigning work, setting deadlines, retrying on failure and paying for redundancy are the same questions as in [[Cluster Scheduling]] and [[Tail Latency and Hedging]], with the twist that every result is a cryptographic object anyone can check but only a prover can make.

## ***Foundations***

---

*Four ideas carry the note: verification is cheap so trust in the prover is unnecessary, proving cost is mostly GPU time, payment can come from only three places, and unpaid redundancy buys liveness only if failures are independent.*

### Cheap to Check, Costly to Make

A succinct proof is built so that checking it takes milliseconds while making it takes seconds to minutes of GPU time. In [[Recursive Proof Aggregation]], a leanVM two-to-one merge takes 0.31 s to prove and 9.2 ms to verify. That asymmetry shapes every incentive design:

- **No trust in the prover is needed for correctness.** Any node can verify, so the market does not need reputation to stop *wrong* proofs. EIP-8025 makes this explicit: proofs are a "supplementary" signal and a forged one cannot affect consensus ([EIP-8025](https://eips.ethereum.org/EIPS/eip-8025)).
- **What remains is a delivery problem.** The prover can be late, absent, or selectively absent (refusing one block or one user). Incentives exist to make delivery reliable, not to make proofs honest.
- **Proving is close to a commodity.** Mina's documentation says "SNARK work is largely a commodity" ([Mina docs](https://docs.minaprotocol.com/mina-protocol/snark-workers)): one valid proof of a job is as good as another, so price competition is fierce and the cheapest operator tends to win (see [[#Trade-offs & Open Problems|Trade-offs]]).

### What a Proof Costs

Ethproofs normalizes cost to the price of renting a consumer GPU. Its 5090 Price Index is the median hourly price of RTX 5090s on Vast.ai with host reliability at least 99.9%, typically $0.37 to $0.47 per hour in December 2025 ([5090 Price Index](https://hackmd.io/@willcorcoran/Sk8lhzXfbe)):

$$\text{Cost per proof} = (\text{num\_gpus} \times \text{5090 index}) \times \frac{\text{proving time (ms)}}{3{,}600{,}000}$$

*In plain English:* a proof costs the GPU-hours it consumes, priced at what renting those GPUs would cost. Ethproofs planned to move its dashboards to energy per proof in 2026, $\text{num\_gpus} \times \text{TDP} \times \text{proving time}$, because "real-world costs ... are driven by electricity, not cloud vendors" ([5090 Price Index](https://hackmd.io/@willcorcoran/Sk8lhzXfbe); [Ethproofs review](https://hackmd.io/@willcorcoran/S1A840ZMZg)).

*Worked example* (this note's arithmetic, run backwards from the Ethproofs cohort table). The table lists ZisK on two RTX 5090s at $0.0016 per block proof ([Ethproofs](https://ethproofs.org/)). At an index of $0.42 per GPU-hour, two GPUs cost $0.84 per hour, so $0.0016 buys $0.0016 / 0.84 = 0.0019$ hours, about 6.9 s of proving. Over the index's $0.37 to $0.47 range that is 6.1 to 7.8 s, consistent with the 10-second real-time target. A year of one proof per 12-second slot is about 2.6 million proofs, roughly $4,200 at that price.

The lesson: on an Ethereum-sized block the *marginal* cost of a proof is a fraction of a cent. The cost that matters for incentives is the *fixed* cost of keeping hardware online for every slot, plus the tail cost of blocks that are much slower to prove than their gas suggests.

### Three Ways to Pay

| Source | How it works | Examples | Weakness |
|---|---|---|---|
| **Fees** | The party who needs the proof pays for it | Mina producers buy SNARK work from transaction fees; Succinct and Boundless requesters pay per proof; Julian's L1 market has the builder or users fund prizes | Fees can be near zero when demand is low, so supply shrinks; the payer can be the one who triggers expensive proofs |
| **Issuance** | New tokens reward proving | Mina's coinbase (producers must buy a SNARK to claim it); Boundless Proof of Verifiable Work; Aztec's checkpoint rewards | Pays for work whether or not anyone needed it; dilutes holders |
| **Nobody (implicit or altruistic)** | The protocol relies on someone caring | Ethereum's BLS aggregators ("not directly incentivised by the protocol", [eth2book](https://eth2book.info/latest/part2/building_blocks/aggregator/)); EIP-8025 provers ("altruistic during the optional phase"); EIP-8292 aggregators | Works only while costs are tiny and someone has a reason to care |

### Liveness When Nobody Is Paid

Suppose $N$ volunteer provers each deliver a given block's proof with probability $p$, independently. The chance at least one delivers is

$$P(\text{proof arrives}) = 1 - (1 - p)^N.$$

*In plain English:* redundancy multiplies failure probabilities, so a few unreliable volunteers can look very reliable together.

*Worked example* (this note's arithmetic). With $p = 0.9$: one prover misses 10% of blocks, three miss $0.1^3 = 0.1\%$, five miss $0.001\%$. The catch is independence. A block that stalls every zkVM at once, the same client bug in every prover, or every volunteer leaving because costs rose are *correlated* failures, and then $N$ copies fail together. Ethproofs tracks exactly this: blocks where multiple cohort provers fail to prove within the target are classified as "RTP prover killers" ([Ethproofs review](https://hackmd.io/@willcorcoran/S1A840ZMZg)). This is the same lesson as replica placement in [[Durability Modeling]]: redundancy is only as good as the independence of what it duplicates.

## ***How We Got Here***

---

*Mina made proving a paid duty of block production in 2021 and found the market thin. From 2024 general-purpose zkVMs turned proving into a service, open prover markets launched in 2025, and Ethereum spent 2025 and 2026 driving cost per proof below a cent while failing to agree on who should produce L1 proofs.*

```mermaid
timeline
    title Who pays for proofs
    2021 : Mina mainnet, snarketplace
    2022 : Snarketplace halts and fee spikes debated (Jan)
    2024 : Proo-phi, an auction mechanism for ZKP markets (Apr)
    2025 : Ethproofs launches (Jan 28)
         : Prover killers measured, builder-proves proposal (May)
         : L1 prover market proposal (Jul 29)
         : Succinct Prover Network mainnet (Aug 5)
         : Boundless mainnet (Sep 15)
         : EIP-8025 optional execution proofs drafted (Sep 17)
         : Cost per proof below one cent (Dec)
    2026 : Ethproofs on-prem cohort and RTP grant rules (Mar 18)
         : EIP-8292 aggregators with no rewards (Jun 7)
         : EIP-8025 rated A-tier by EF protocol (Sep 7)
         : EIP-8025 declined for Hegota (Oct 15)
         : pq-orbit, PQ consensus without aggregation (Dec 10)
```

- **2021 to 2022, Mina.** Mina's chain is one recursive proof (see [[Recursive Proof Aggregation]]), so its designers had to recruit proving from day one. They made it a market: independent SNARK workers sell proofs, and block producers must buy them. The forum discussion of January 2022 records what happened next: fees "tiny", most work done by block producers themselves, and, after demand spikes, "no available snarks in snarketplace, and block production was halted" ([Mina forum](https://forums.minaprotocol.com/t/discussions-on-the-snarketplace-design/5394)).
- **2024, theory.** Wang, Zhou, Yaish, Zhang, Fisch and Livshits gave a formal model of ZKP markets and an auction, Prooφ, proved incentive compatible for users and provers and budget balanced, with defenses against Sybil attacks, misreported capacity and collusion ([arXiv 2404.06495](https://arxiv.org/abs/2404.06495)).
- **2025, markets and real-time proving.** Ethproofs launched on January 28 to measure Ethereum block proving ([Ethproofs review](https://hackmd.io/@willcorcoran/S1A840ZMZg)). Succinct's Prover Network went live August 5 ("More than five million proofs have been fulfilled to date", [Succinct](https://blog.succinct.foundation/mainnet/)), and Boundless on September 15 after a beta in which "over 2,500 provers joined" ([crypto.news](https://crypto.news/boundless-mainnet-launches-with-vision-of-internet-scale-for-blockchains/)). In May, measurements of slow-to-prove blocks and the "you build it, you prove it" proposal opened the debate on who proves Ethereum ([soispoke](https://ethresear.ch/t/the-hunt-tracking-organic-prover-killer-blocks-on-ethereum/22332); [Ma and Wedderburn](https://rig.ethereum.org/post/prover-killers-killer)).
- **2026, Ethereum's choices.** Ethproofs tightened real-time criteria (P99 at most 10 s, at most $100K capex, at most 10 kW) and funded on-prem provers in March ([Ethproofs](https://ethproofs.org/blog/the-ethproofs-on-prem-proving-initiative-updated-real-time-proving-grants)). EIP-8025, which would have let volunteers gossip execution proofs, was declined for Hegotá in October ([EtherWorld, ACDC #189](https://etherworld.co/ethereum-protocol-update-acdc-189/)). The post-quantum attestation design left aggregator pay unresolved ([EIP-8292](https://eips.ethereum.org/EIPS/eip-8292)).

## ***How It Works***

---

*Six designs, from the oldest live proving market to the open questions of Ethereum's post-quantum consensus, each read through the same three questions: who proves, who pays, and what happens when no proof comes.*

### Mina's Snarketplace: Work Bought by the Block

**The rule.** When a Mina block producer adds transactions, "they are responsible for offsetting the transactions by purchasing an equal number of completed SNARK work" ([Mina docs](https://docs.minaprotocol.com/mina-protocol/snark-workers)). That work proves *older* transactions waiting in the scan state, the forest of merge jobs described in [[Recursive Proof Aggregation]]. The rule keeps proving in step with throughput: without equal-rate snarking, "we accumulate work that never gets finished". If no work is available, the transactions are left out, possibly producing an empty block ([Mina scan state](https://docs.minaprotocol.com/mina-protocol/scan-state)).

**The market.** "There is no protocol involvement in pricing snarks"; prices come from a public "snarketplace" where workers post completed work with a fee ([Mina docs](https://docs.minaprotocol.com/mina-protocol/snark-workers)).

- Each node's SNARK pool keeps only the lowest fee per work bundle, and producers buy from their *local* pool, so gossip timing decides which offers a producer even sees ([Mina Explorer guide](https://docs.minaexplorer.com/guides/guide-to-snark-work)).
- Work must be bought in a fixed order, and producers pay through a "fee transfer" transaction, so buying a bundle from one worker is cheapest in block space ([Mina docs](https://docs.minaprotocol.com/mina-protocol/snark-workers)).
- Fees come from transaction fees, except that the coinbase transaction also needs a purchased SNARK, and "the coinbase reward is at least 720 MINA" ([Mina Explorer guide](https://docs.minaexplorer.com/guides/guide-to-snark-work)).

A producer buys a bundle $w$ only if it pays for itself:

$$\text{fee}(w) \;\le\; \text{tx fees enabled by } w \;+\; \mathbb{1}[w \text{ unlocks the coinbase}] \cdot 720 \text{ MINA}$$

*In plain English:* normal work is worth at most the fees of the transactions it lets in, but the one SNARK that unlocks the coinbase is worth up to 720 MINA.

*Worked example* (this note's illustration of the documented behaviour). A quiet slot has 5 MINA of transaction fees waiting. Ordinary bundles sell for 0, so the producer buys them. If the only bundle available for the coinbase slot is posted at 300 MINA, buying it still nets $720 + 5 - 300 = 425$ MINA, so the producer pays. This is why the guide says high-fee snarks occasionally get bought, and why a forum participant described producers "faced with extortion: pay excessive fees for this one snark, or don't create a block" ([Mina Explorer guide](https://docs.minaexplorer.com/guides/guide-to-snark-work); [Mina forum](https://forums.minaprotocol.com/t/discussions-on-the-snarketplace-design/5394)).

**What happened in practice.** The guide reports that "the majority of snarks are being sold for 0" because volume and fees were low and many operators already run nodes. The 2022 forum thread adds that block producers "are probably already doing the vast majority of the snark work", that fees "do not justify" running a snark pool, and that sudden demand spikes emptied the pool and halted block production; the proposed fix was a feedback mechanism that turns on more capacity under demand ([Mina forum](https://forums.minaprotocol.com/t/discussions-on-the-snarketplace-design/5394)). A protocol-embedded market guarantees *a* price, not *a* supply.

### Open Proof Markets: Auctions With Stake

Open prover networks sell proofs of arbitrary programs to anyone, usually rollups, bridges and coprocessors. Two live designs differ mainly in the auction.

**Succinct Prover Network: sealed reverse auction.** A requester posts a job with a maximum fee and a deadline. Provers must have enough PROVE staked to be eligible; eligible provers bid, and "the network uses a reverse auction to allocate the request to the lowest bidding provers" ([Succinct docs](https://docs.succinct.xyz/docs/protocol/spn/auction)). In the docs' example the winner bids 60 PROVE; with a 1% protocol fee and a 10% staker fee the treasury gets 0.6, stakers 6 and the prover's owner 53.4. If the winner misses the 10-minute deadline, "the proof request is canceled and Bob's stake is slashed", and the requester can retry. Settlement is posted to Ethereum as a single ZK proof, so funds can be withdrawn even if the off-chain auctioneer is down.

**Boundless: reverse Dutch auction with lock and bounty.** The price starts at the requester's minimum, rises linearly over a ramp-up period and then holds at the maximum until expiry, so "the first bid gives the requestor the best price" ([Boundless docs](https://docs.boundless.network/developers/proof-lifecycle)). Bidding *locks* the request: "Once a request is locked, only that prover can be paid for submitting a proof." Locking requires collateral set by the requester, slashed if the locker misses the timeout; then "their stake becomes a bounty" and "The first prover to provide a proof gets the bounty" ([Boundless guide](https://boundlessfdn.org/blog/guide-to-boundless)).

$$\text{price}(t) = p_{\min} + (p_{\max} - p_{\min}) \cdot \min\!\Big(1, \frac{t - t_0}{T_{\text{ramp}}}\Big)$$

*In plain English:* the offer starts low and rises until someone finds it worth taking; the first prover whose cost is below the current price takes it, so the requester pays roughly the cheapest prover's cost plus however much the price rose while provers hesitated.

*Worked example* (this note's numbers). A request has $p_{\min} = 1$, $p_{\max} = 5$ (price units), $T_{\text{ramp}} = 100$ s and collateral 20. Prover A's cost is 2, prover B's is 3.

1. At $t = 25$ s the price reaches $1 + 4 \times 0.25 = 2$. A bids, locks the job and posts 20 collateral.
2. A's GPU fails and the lock times out. A loses its 20 collateral, which becomes a bounty.
3. B proves the request before expiry and collects the bounty (and, on an unlocked request, whatever the auction price was at that moment).

The requester got its proof late but did not pay twice; the collateral funded the rescue. Boundless's docs note the knob: lower collateral may mean a lower price but weaker incentives for others to step in ([Boundless docs](https://docs.boundless.network/developers/proof-lifecycle)).

```mermaid
sequenceDiagram
    participant R as Requester
    participant M as Market contract
    participant A as Prover A
    participant B as Prover B
    R->>M: request (min, max, ramp, collateral, timeout)
    Note over M: price rises from min toward max
    A->>M: bid at current price, lock + collateral
    Note over A: proving fails, lock times out
    M->>M: slash A's collateral into a bounty
    B->>M: submit proof before expiry
    M->>M: verify proof
    M->>B: pay bounty (+ price if unlocked)
    M->>R: proof (journal + seal)
```

**Paying for work with new tokens.** Boundless adds *Proof of Verifiable Work*: "Every Boundless proof embeds an immutable tag that records the number of cycles proven"; each epoch a fixed amount of ZKC is minted and split by each prover's share of proven cycles ([Boundless guide](https://boundlessfdn.org/blog/guide-to-boundless)). It is mining where the hashing is replaced by proving: emissions subsidize capacity before fee demand exists.

**Demand is still small.** A DefiLlama adapter merged on November 28, 2026 measured 122,180 PROVE (about $19,441) in fees from outside requesters over October 27 to November 25, 2026; Succinct's own prover fulfilled 8.4% of those requests over the 30 days but 41.2% on November 23 ([DefiLlama PR](https://github.com/DefiLlama/dimension-adapters/pull/11369)). These are the adapter author's measurements, not Succinct's. By the end of 2025, "Over 16M PROVE tokens have been staked across 25 different provers" ([Succinct recap](https://blog.succinct.xyz/succinct-2025-recap/)).

### Rollups: Proving as a Paid Protocol Role

Validity rollups need a proof before their state is final on Ethereum, so they build proving into the protocol.

- **Aztec.** Blocks are grouped into epochs, and provers submit one aggregated proof per epoch to Ethereum. Provers receive 30% of checkpoint rewards; sequencers get the other 70% plus transaction fees. If no proof is submitted, "Unproven blocks are pruned and must be re-proposed" ([Aztec docs](https://docs.aztec.network/participate/basics/blocks)). Liveness failure becomes a reorg rather than a halt.
- **Taiko.** Provers are whitelisted; non-whitelisted provers may prove only after a 5-day `permissionlessProvingDelay`. The proving window is 4 hours; for a late proof "the proposer's liveness bond can be debited", half to the actual prover and half slashed. In the live Unzen configuration "livenessBond = 0" and whitelist mode is on, so that path is dormant. Each proof needs two sub-proofs, the second a ZK proof (for example SGX plus SP1, or RISC Zero plus SP1); TEE-only pairs are rejected ([Taiko docs](https://docs.taiko.xyz/protocol/proving-system)).

*Worked example* (this note's arithmetic on Taiko's rule). With a bond of $B = 10$ units, a proposal proven after the 4-hour window costs the proposer 10: the late prover receives 5 and 5 is burned. The proposer is the party punished, which pushes proposers to hire reliable provers. With $B = 0$, as on Unzen today, lateness costs nothing and liveness rests on the whitelist.

### Ethereum L1: Altruistic Provers and What Comes Next

**Measuring the supply.** Ethproofs records zkVM provers proving every Ethereum block. Its December 2025 review counted "7 zkVMs and 15 provers, verified ~200k blocks", costs falling 15x and latency 5x in nine months, and four teams under 10 s P99 on clusters under $100k capex and 10 kW ([Ethproofs review](https://hackmd.io/@willcorcoran/S1A840ZMZg)). In March 2026 it set the real-time proving (RTP) bar at P99 of at most 10 s sustained for a month, at least 128-bit provable security, proofs of at most 300 KiB with no trusted setup, at most $100K on-prem capex and 10 kW, with three $100,000 grants for teams that hold it; none had been claimed by March 14 ([Ethproofs](https://ethproofs.org/blog/the-ethproofs-on-prem-proving-initiative-updated-real-time-proving-grants)).

**Paying the supply, for now.** Ethproofs' on-prem cohort gave $13,000 hardware grants to five teams (ZisK, Succinct, Brevis, MatterLabs, Axiom; Axiom withdrew) to run two RTX 5090s on-prem and prove one in ten L1 blocks; cloud deployment triggers clawback ([Ethproofs](https://ethproofs.org/blog/the-ethproofs-on-prem-proving-initiative-updated-real-time-proving-grants)). Grants buy hardware and attention; they are not a per-proof payment.

**Optional proofs (EIP-8025).** The proposal adds an `execution_proof` gossip topic; nodes that opt in verify proofs but "still re-execute payloads themselves", and "If a proof is missing or late, the node attests using the fork choice determined by the execution engine". On pay it is blunt: "This EIP does not introduce incentives for proof-generating nodes" ([EIP-8025](https://eips.ethereum.org/EIPS/eip-8025)). Proving is "altruistic during the optional phase" ([EF zkEVM blog](https://zkevm.ethereum.foundation/blog/eip-8025-optional-execution-proofs-hegota)). Because re-execution remains the fallback, unpaid provers cannot hurt liveness here; they just leave the feature unused.

**Mandatory proofs need an answer.** Once validators stop re-executing, a block without a proof cannot be validated, so somebody must be on the hook:

| Proposal | Who proves | Who pays | If no proof |
|---|---|---|---|
| "You build it, you prove it" (Ma and Wedderburn, May 2025) | The builder of block $n$, proof force-included in block $n+1$ | The builder | Not covered in the summary read here ([RIG](https://rig.ethereum.org/post/prover-killers-killer)) |
| Prover market (Julian, Jul 2025) | Anyone; prizes split equally among provers per proving system for $k$ proof systems (perhaps 3) | The builder deposits prizes, or users pay through fees; "I do not propose to use protocol-level issuance" | Block does not become canonical; prize returned |
| Auction variant (Aug 2025) | One prover picked by the builder from posted bids | The builder | "the prover's `stake` is transferred to the builder" |

Sources: [Ma and Wedderburn](https://rig.ethereum.org/post/prover-killers-killer), [Julian on ethresear.ch](https://ethresear.ch/t/an-ethereum-prover-market-proposal/22834).

Julian's own post notes Ethereum may need no market if "there is at least one altruistic prover online at all times" or builders prove their own blocks; a reply warned of "a single prover that ends up building all the proofs and geting all the fees", leaving backups unpaid ([ethresear.ch](https://ethresear.ch/t/an-ethereum-prover-market-proposal/22834)).

```mermaid
sequenceDiagram
    participant Bn as Builder, slot n
    participant P as Provers (k proof systems)
    participant Bn1 as Builder, slot n+1
    participant A as Attesters
    Bn->>Bn: build block n, deposit prizes
    Bn->>P: block n published
    P->>Bn1: proofs before observation deadline
    Bn1->>A: block n+1 references all proofs seen
    Note over A: refuse to vote if a proof recipient is omitted
    A->>P: prizes split equally per proof system
```

### Prover Killers: When Gas Misprices Proving

Gas prices the cost of *executing* a transaction, not of *proving* it. A block full of operations that are cheap to execute but expensive to prove is a "prover killer": it can blow through a proving deadline on any hardware the payer budgeted for.

- **Organic examples.** soispoke found 228 real mainnet blocks whose proving time was "typically between 2x and 4x" that of gas-matched control blocks; the culprits included MULMOD, ADDMOD, BLOBHASH and the point_evaluation, ecPairing, ecAdd, ecMul and modexp precompiles, with point_evaluation the most underpriced at about 5.6x ([ethresear.ch, May 2025](https://ethresear.ch/t/the-hunt-tracking-organic-prover-killer-blocks-on-ethereum/22332)).
- **Attacks on rollups.** Chaliasos et al. built prover-killer transactions against live rollups; the MODEXP attack gave a "finalization latency increase of about 94x" and cost the prover $42.26 per block; their fix is "prover-aware gas metering" or a separate proving fee dimension ([arXiv 2509.17126](https://arxiv.org/pdf/2509.17126)).
- **On L1.** The EF zkEVM team calls proving "a new kind of resource in the network" that is unmetered, warns that under inclusion lists a builder could be forced to include "up to 680M gas" of such transactions, and says the per-transaction gas cap of EIP-7825 "is not a solution to the problem"; a Glamsterdam repricing working group is building benchmarks and worst-case blocks ([EF zkEVM, Dec 2025](https://zkevm.ethereum.foundation/blog/repricings-for-block-proving-part-1)).

For incentives this matters twice. A per-proof price set on *average* blocks underpays on killer blocks, so rational provers drop exactly the blocks that most need them. And because every prover struggles on the same block, prover killers are the correlated failure that breaks the $1-(1-p)^N$ arithmetic of [[#Liveness When Nobody Is Paid|unpaid redundancy]].

### Aggregators in Lean Consensus

**Today's baseline.** Ethereum's BLS aggregators are chosen by a selection proof (a hashed signature of the slot) to average 16 per committee, and "Aggregators are not directly incentivised by the protocol"; their only benefit is indirect, through better inclusion of their own and everyone's votes ([eth2book](https://eth2book.info/latest/part2/building_blocks/aggregator/)). That works because BLS aggregation is almost free.

**The post-quantum version is not free.** EIP-8292 (draft, June 7, 2026) makes aggregation an opt-in role for any node that can meet the timing budget; opting in "MUST NOT be gated on a protocol-defined stake threshold", and nodes with at least `SUBNET_COMMITTEES * 32 ETH` are encouraged to act as "super-aggregators" covering all subnets. Its example proving times for a 1,000-signature batch are about 11 s on 2 cores and 2.6 s on 16 cores; the block-level proof over up to 8 messages is the proposer's duty ([EIP-8292](https://eips.ethereum.org/EIPS/eip-8292)).

On pay, the EIP says "there are currently no explicit protocol rewards or penalties for aggregators", that "Because post-quantum proving is costly, relying solely on implicit incentives is riskier", and leaves explicit rewards unresolved; its mitigation for stalled or censoring aggregators is redundancy ([EIP-8292](https://eips.ethereum.org/EIPS/eip-8292)). The goatresearch survey likewise lists incentive design for aggregators as unanalyzed ([goatresearch](https://hackmd.io/@goatresearch/H1G2tOCwGx)).

*This note's reasoning:* the two Ethereum duties differ in who suffers when they are unpaid. An aggregator that skips a slot loses votes for everyone, but the cost of proving falls on the aggregator alone, so the classic public-goods problem applies. Suggesting stake-weighted "super-aggregators" quietly answers it: large stakers have the most rewards riding on participation and the most hardware to spare. See [[Recursive Proof Aggregation]] for the tree they would run and [[Post-Quantum Signature Aggregation]] for pq-orbit, which would ship post-quantum consensus without aggregation at all ([Ethlabs](https://ethlabs.org/writings/pq-orbit.html)).

### The Designs Side by Side

| System | Who proves | Selection | Who pays | Deadline | Penalty | If no proof |
|---|---|---|---|---|---|---|
| Mina | Anyone (SNARK workers, often producers) | Lowest fee in the producer's local pool | Producer, from tx fees and coinbase | Before the next block | None for workers | Transactions left out; possibly an empty block |
| Succinct | PROVE stakers | Sealed reverse auction | Requester, in PROVE | Per request (10 min in docs' example) | Stake slashed | Request cancelled; retry |
| Boundless | Anyone with collateral to lock | Reverse Dutch auction; first bid wins | Requester, plus ZKC emissions by cycles | Lock timeout, then expiry | Collateral becomes a bounty | First other prover collects the bounty |
| Aztec | Provers | Protocol (per epoch) | 30% of checkpoint rewards | End of proving window | Not stated in docs read | Unproven blocks pruned |
| Taiko (Unzen) | Whitelisted provers; others after 5 days | Whitelist | Not stated in docs read | 4-hour window | Proposer bond split (bond is 0 today) | Permissionless proving after 5 days |
| Ethereum L1 (EIP-8025) | Opt-in volunteers | None | Nobody | None on the critical path | None | Re-execution as today |
| Lean consensus (EIP-8292) | Opt-in aggregators, proposer for the block proof | None | Nobody (open question) | Slot's aggregation interval | None | Finality degrades; redundancy is the mitigation |

## ***Where It Is Now***

---

*As of December 18, 2026: cost per Ethereum block proof is a fraction of a cent, but no Ethereum design pays anyone to produce proofs, and the one proposal to let volunteers do it was declined for the next fork. Open prover markets run with real but modest demand. Rollups pay provers through protocol rewards.*

- **Ethproofs.** The site lists 12 provers evaluated and 4 eligible, 508,702 proofs submitted across 603,132 block slots, 81.9% of successes under 10 s, and cohort costs of $0.0007 (zkDTVM on one 5090) to $0.0036 (Pico on four 5090s) per proof; it is in a "security sprint" phase working toward 100-bit provable security and 600 KiB proofs, and none of the four listed teams met eligibility for the period shown (read December 18, 2026; the page gives no data date) ([Ethproofs](https://ethproofs.org/)). The on-prem cohort was to start May 1, 2026 ([Ethproofs](https://ethproofs.org/blog/the-ethproofs-on-prem-proving-initiative-updated-real-time-proving-grants)).
- **EIP-8025.** The EF protocol team rated it A-tier for Hegotá on September 7 ([EF blog](https://blog.ethereum.org/en/2026/09/07/protocol-hegota-eips)), but ACDC #189 on October 15 moved it to Declined for Inclusion because it "failed to reach sufficient Consensus Layer agreement" ([EtherWorld](https://etherworld.co/ethereum-protocol-update-acdc-189/); [EIPsInsight](https://eipsinsight.com/upgrade/hegota)). An open ethereum.org pull request from November 24 updates the zkEVM page to say optional proofs are proposed but not scheduled and that letting proofs replace re-execution is "a later step that needs a separate proposal" ([ethereum.org PR](https://github.com/ethereum/ethereum-org-website/pull/19899)). So no L1 proving incentive is scheduled.
- **EIP-8292.** Still a draft with no aggregator rewards ([EIP-8292](https://eips.ethereum.org/EIPS/eip-8292)); pq-orbit (December 10) proposes post-quantum consensus by Q1 2027 without aggregation ([Ethlabs](https://ethlabs.org/writings/pq-orbit.html)).
- **Open markets.** Succinct's network took about $19,441 in outside fees over October 27 to November 25, 2026 by one adapter's count ([DefiLlama PR](https://github.com/DefiLlama/dimension-adapters/pull/11369)). Boundless has run on mainnet since September 15, 2025 with PoVW emissions; no 2026 usage figures were found in a primary source.
- **Rollups.** Aztec pays provers 30% of checkpoint rewards and prunes unproven blocks ([Aztec docs](https://docs.aztec.network/participate/basics/blocks)); Taiko runs whitelisted provers, a zero liveness bond and mandatory ZK in every proof pair ([Taiko docs](https://docs.taiko.xyz/protocol/proving-system)).
- **Mina.** The snarketplace design described in its docs is unchanged in the sources read; no 2026 analysis of its fee levels was found.

## ***Trade-offs & Open Problems***

---

*Every design trades cost against liveness and openness against concentration. The unsolved parts are paying for capacity that is idle most of the time, pricing the worst block rather than the average one, and keeping the cheapest prover from becoming the only one.*

| Choice | Gets | Gives up |
|---|---|---|
| Protocol-embedded market (Mina) | Proving always keeps pace with throughput; price discovery | Supply can vanish under spikes; fee extortion on the coinbase SNARK |
| Open auction with stake (Succinct, Boundless) | Cheapest willing prover; slashing for missed deadlines | Stake gates entry; winner-take-most dynamics; demand still thin |
| Issuance-funded proving (PoVW, Aztec rewards, Mina coinbase) | Pays for capacity before fees exist | Pays for work nobody needed; dilution |
| Altruistic proving (EIP-8025, BLS aggregators) | No mechanism to design or game | Works only while costs are tiny and a fallback exists |
| Builder proves | One accountable party; builder can price killer transactions | Adds a hardware barrier to building; concentration |
| Several independent proof systems | A bug in one zkVM is not fatal (Taiko's pairs, Julian's $k$ systems) | Pays for $k$ proofs per block |

- **The cheapest prover wins everything.** Proofs are a commodity and the market rewards the lowest cost, so one well-capitalized operator can win nearly every auction, and the redundant provers that liveness needs earn nothing (the concern raised on Julian's proposal). Prooφ formalizes defenses against Sybils and collusion ([arXiv 2404.06495](https://arxiv.org/abs/2404.06495)), but no live system pays for *standby* capacity.
- **Pricing the tail.** Average cost per proof is under a cent; the expensive block is the one that matters. Until gas reflects proving cost, any fixed per-proof price is wrong for prover killers ([arXiv 2509.17126](https://arxiv.org/pdf/2509.17126); [EF zkEVM](https://zkevm.ethereum.foundation/blog/repricings-for-block-proving-part-1)).
- **Collateral sizing.** Too little collateral and nobody rescues a failed job; too much and only large provers can lock. Boundless leaves the knob to requesters ([Boundless docs](https://docs.boundless.network/developers/proof-lifecycle)).
- **Rewarding work, not usefulness.** *This note's question:* PoVW pays for cycles proven. The sources read do not say what stops a prover from requesting and proving its own jobs to collect emissions, beyond the cost of the fees it pays itself.
- **Hardware decentralization.** Ethproofs funds two-GPU on-prem rigs and caps capex at $100K and power at 10 kW precisely so proving does not drift to cloud datacenters ([Ethproofs](https://ethproofs.org/blog/the-ethproofs-on-prem-proving-initiative-updated-real-time-proving-grants)). Whether anyone runs such rigs without grants is unknown; EIP-8025 itself warns that the set of provers "may become more concentrated" ([EIP-8025](https://eips.ethereum.org/EIPS/eip-8025)).
- **Who pays on Ethereum.** Builder, users through fees, or issuance: Julian rejects issuance; EIP-8292 leaves aggregator pay open; no mandatory-proof design is scheduled. This is the largest open question in the topic.
- **Demand-side light clients.** Succinct proofs make the cheapest possible verifier, which is why light clients are the natural buyers of proofs; see [[Succinct Light Clients]]. EIP-8390 (draft) would make this concrete on Ethereum by removing the paid sync committee and relying on off-chain finality proofs that nobody is paid to make.

## ***Resources***

---

*Primary sources first: protocol docs and EIPs for mechanisms, Ethproofs for costs, research papers for mechanism design and attacks.*

**Protocol docs and specs**
- [Mina: SNARK workers](https://docs.minaprotocol.com/mina-protocol/snark-workers) and [scan state](https://docs.minaprotocol.com/mina-protocol/scan-state): the work-for-fee rule and the snarketplace.
- [Mina Explorer: guide to SNARK work](https://docs.minaexplorer.com/guides/guide-to-snark-work): pool rules, coinbase SNARK, zero fees in practice.
- [Succinct: auction](https://docs.succinct.xyz/docs/protocol/spn/auction): reverse auction, stake, slashing, fee split.
- [Boundless: proof lifecycle](https://docs.boundless.network/developers/proof-lifecycle) and [guide](https://boundlessfdn.org/blog/guide-to-boundless): reverse Dutch auction, lock collateral, bounty, PoVW.
- [Aztec: blocks and epochs](https://docs.aztec.network/participate/basics/blocks); [Taiko: proving system](https://docs.taiko.xyz/protocol/proving-system).
- [EIP-8025: Optional Execution Proofs](https://eips.ethereum.org/EIPS/eip-8025); [EIP-8292: Post-Quantum Attestation Aggregators](https://eips.ethereum.org/EIPS/eip-8292).

**Measurement**
- [Ethproofs](https://ethproofs.org/); [2025 review and 2026 roadmap](https://hackmd.io/@willcorcoran/S1A840ZMZg); [5090 Price Index](https://hackmd.io/@willcorcoran/Sk8lhzXfbe); [on-prem initiative and RTP grants](https://ethproofs.org/blog/the-ethproofs-on-prem-proving-initiative-updated-real-time-proving-grants).
- [DefiLlama Succinct fees adapter](https://github.com/DefiLlama/dimension-adapters/pull/11369): third-party measurement of prover-network fees.

**Research and proposals**
- [Prooφ: A ZKP Market Mechanism](https://arxiv.org/abs/2404.06495) (Wang, Zhou, Yaish, Zhang, Fisch, Livshits).
- [Unaligned Incentives: Pricing Attacks Against Blockchain Rollups](https://arxiv.org/pdf/2509.17126) (Chaliasos et al.).
- [An Ethereum Prover Market Proposal](https://ethresear.ch/t/an-ethereum-prover-market-proposal/22834) (Julian, Jul 2025); [Prover Killers Killer: You Build it, You Prove it](https://rig.ethereum.org/post/prover-killers-killer) (Ma and Wedderburn, May 2025).
- [The Hunt: organic prover killer blocks](https://ethresear.ch/t/the-hunt-tracking-organic-prover-killer-blocks-on-ethereum/22332) (soispoke); [Repricings for block proving, part 1](https://zkevm.ethereum.foundation/blog/repricings-for-block-proving-part-1) (Hagopian).
- [Discussions on the snarketplace design](https://forums.minaprotocol.com/t/discussions-on-the-snarketplace-design/5394) (Mina forum, 2022).

**Status**
- [EF Hegotá tier list](https://blog.ethereum.org/en/2026/09/07/protocol-hegota-eips); [EtherWorld, ACDC #189](https://etherworld.co/ethereum-protocol-update-acdc-189/); [EIPsInsight Hegotá](https://eipsinsight.com/upgrade/hegota); [EF zkEVM on EIP-8025](https://zkevm.ethereum.foundation/blog/eip-8025-optional-execution-proofs-hegota).
- [eth2book: aggregators](https://eth2book.info/latest/part2/building_blocks/aggregator/); [goatresearch PQ consensus survey](https://hackmd.io/@goatresearch/H1G2tOCwGx); [pq-orbit](https://ethlabs.org/writings/pq-orbit.html).

## ***Related Notes***

---

*The aggregation notes say what is being proved; the consensus notes say why proofs are needed in time; the storage-proof notes show the older pattern of paying nodes to keep proving.*

- [[Recursive Proof Aggregation]]: the proof trees whose leaves and merges someone has to run; Mina's scan state.
- [[Post-Quantum Signature Aggregation]]: the votes that lean-consensus aggregators prove; pq-orbit.
- [[Proof-of-Stake Consensus]]: proposers, builders and the rewards an L1 proving duty would sit beside.
- [[Proofs of Storage and Retrievability]] and [[Proofs of Space and Depth-Robust Graphs]]: networks that pay nodes for continuing proofs, and stop paying when proofs stop.
- [[Data Availability Sampling]]: the other new resource a rollup-heavy Ethereum must price.
- [[Tail Latency and Hedging]] and [[Durability Modeling]]: redundancy that only helps when failures are independent.
- [[Cluster Scheduling]]: assigning jobs to machines, here done by auction.
- [[Succinct Light Clients]]: the readers that most benefit from paid-for proofs.
- [[Based Preconfirmations and Proposer Lookahead]]: Taiko's other half, the whitelisted preconfers that sequence what its provers prove.
- [[Synchronous Composability Across Rollups]]: the newest demand for realtime proofs, a rollup leg proven inside the L1 slot it settles in.
- [[Rollup Escape Hatches and Forced Inclusion]]: permissionless modes that only work if someone outside the operator can run a prover.
- [[Blockspace Auctions and Builder Markets]]: the auction for the block itself, where sellers differ by private order flow and one firm leads.
- [[Bundler and Paymaster Markets]]: another open inclusion market that ended up concentrated, with on-chain margins near zero and revenue made off chain.
- [[Verifier's Dilemma and Watcher Incentives]]: what optimistic systems pay for in place of proofs, and Arbitrum's August 2026 plan to add ZK settlement.
