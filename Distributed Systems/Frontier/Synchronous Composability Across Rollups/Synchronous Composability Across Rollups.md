---
aliases:
  - Synchronous Composability
  - Sync Composability
  - Universal Synchronous Composability
  - Cross-Rollup Atomicity
  - SCOPE
  - Rebased Rollups
  - Ethereum Economic Zone
tags:
  - distributed-systems
  - frontier
  - blockchain
  - rollups
  - distributed-transactions
  - atomic-commit
  - zero-knowledge
status: complete
sources:
  - https://ethresear.ch/t/combining-preconfirmations-with-based-rollups-for-synchronous-composability/23863/1
  - https://ethresear.ch/t/scope-synchronous-composability-protocol-for-ethereum/22978
  - https://eth-fabric.github.io/website/education/composability/scope
  - https://eth-fabric.github.io/website/education/composability/achieving-synchrony
  - https://eth-fabric.github.io/website/education/composability/atomic-composability
  - https://ethresear.ch/t/synchronous-composability-between-rollups-via-realtime-proving/23998
  - https://ethresear.ch/t/synchronous-composability-between-rollups-via-realtime-proving/23998?page=2
  - https://ethresear.ch/t/synchronous-composability-vs-intents-two-paths-to-ethereum-wide-interop/23426
  - https://ethresear.ch/t/solving-ethereum-s-fragmentation-problem-with-sync-composability/23814
  - https://ethresear.ch/t/ultra-tx-programmable-blocks-one-transaction-is-all-you-need-for-a-unified-and-extendable-ethereum/21673
  - https://hackmd.io/@lP9a--A1TrKHMnVvCj6wOg/SkrYnxmfkg
  - https://espresso.discourse.group/t/circ-coordinated-inter-rollup-communication/43
  - https://docs.spire.dev/education-hub/synchronous-composability
  - https://docs-unifi.puffer.fi/developers/concepts/signal-service
  - https://taiko.xyz/gwyneth
  - https://docs.optimism.io/op-stack/interop/explainer.md
  - https://docs.optimism.io/op-stack/protocol/hardforks/lagoon.md
  - https://docs.optimism.io/notices/interop-prep.md
  - https://blog.ethereum.org/2025/11/18/eil
  - https://notes.ethereum.org/@rudolf/interop-15
  - https://hackmd.io/@willcorcoran/ry16VMmfbx
  - https://www.theblock.co/post/381138/celestia-based-astria-network-sunsets-sequencer-network-after-raising-18-million
  - https://hotfix.coindesk.com/tech/2024/11/11/espressos-mainnet-confirmation-layer-goes-live
  - https://www.theblock.co/post/395578/gnosis-and-zisk-announce-ethereum-economic-zone-rollup-framework-with-ethereum-foundation-co-funding
  - https://unchainedcrypto.com/gnosis-zisk-and-ethereum-foundation-launch-rollup-framework-to-fix-l2-fragmentation/
  - https://crypto.news/ethereum-could-make-moving-between-l1-and-l2-easier/
  - https://cointelegraph.com/news/ethereum-eez-atomic-l1-l2-transaction-mainnet
  - https://www.gnosis.io/blog/building-one-ethereum-at-gnosis-chain
  - https://www.kucoin.com/blog/ethereum-economic-zone-rollup-x-l2-fragmentation
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Async, Atomic, Synchronous|Async, Atomic, Synchronous]]
    - [[#It Is a Distributed Transaction|It Is a Distributed Transaction]]
    - [[#The Three Ingredients|The Three Ingredients]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#L2 to L2, Shared Sequencers and Mailboxes (CIRC)|L2 to L2, Shared Sequencers and Mailboxes (CIRC)]]
    - [[#Getting Hold of L1, Four Ways|Getting Hold of L1, Four Ways]]
    - [[#SCOPE, Rolling Hashes and an L1 Write-Lock|SCOPE, Rolling Hashes and an L1 Write-Lock]]
    - [[#Worked Example, A SCOPE Call That Settles and One That Reverts|Worked Example, A SCOPE Call That Settles and One That Reverts]]
    - [[#Sequenced Plus Based Blocks (Buterin) and Rebased Rollups|Sequenced Plus Based Blocks (Buterin) and Rebased Rollups]]
    - [[#Execution Tables and Realtime Proving (Baylina, the EEZ)|Execution Tables and Realtime Proving (Baylina, the EEZ)]]
    - [[#The Slot Budget|The Slot Budget]]
    - [[#Asynchronous Alternatives, OP Interop and EIL|Asynchronous Alternatives, OP Interop and EIL]]
    - [[#The Designs Side by Side|The Designs Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Rollups split Ethereum's state into dozens of separate chains, so a contract on one cannot call a contract on another and use the answer in the same transaction. Synchronous composability puts that back: one transaction touches L1 and several rollups, and either every leg commits or none does. It is a [[Distributed Transactions|distributed transaction]] across independently run state machines, and the 12-second Ethereum slot sets its deadline.*

- **The goal:** "the ability for state machine of each chain to access the other chain's state" (Jon Charbonneau, quoted by [Fabric](https://eth-fabric.github.io/website/education/composability/atomic-composability)), inside one slot, all-or-nothing.
- **Three ingredients** for composing with L1: rollups willing to **reorg with L1**, **realtime proving** of the rollup's state transition inside one slot, and **control of both chains' pre-states** while the transaction is built ([Fabric](https://eth-fabric.github.io/website/education/composability/achieving-synchrony)).
- **The designs** differ mainly in how they get hold of L1's pre-state: be the L1 proposer ([[Based Preconfirmations and Proposer Lookahead|based rollups]]), buy a top-of-block lock from it (SCOPE, Aug 2025), hand the rollup to L1 builders at slot end (Buterin, Jan 2026; rebased rollups), or carry a proven execution table that L1 contracts replay (Baylina, Feb 2026, the basis of the Ethereum Economic Zone).
- **As of December 19, 2026:** the Ethereum Economic Zone (EEZ) made what its contributors call the first atomic L1-to-L2 transaction on mainnet in early October 2026 (0.001 ETH, unaudited code) and launched the Rollup X devnet on Nov 4; Gnosis Chain plans to become an EEZ rollup in spring 2027. Optimism's interop, which is **asynchronous** message passing, goes live on OP Mainnet and Unichain with Lagoon on Jan 11, 2027 if governance approves. Astria, the best-known shared sequencer, shut down on Dec 1, 2025.

## ***The Problem***

---

*Each rollup is its own state machine with its own sequencer, so cross-rollup actions today are asynchronous messages that take seconds to days and can fail halfway. Developers and liquidity end up split across chains.*

On Ethereum L1, a single transaction can borrow from Aave, swap on Uniswap and repay, and if any step fails the whole thing reverts. That property, call it **composability**, is why liquidity concentrates on one chain. Rollups broke it. A contract on Base cannot read a price on Arbitrum or call a pool on L1 and continue with the result; it can only send a message and wait.

The cost shows up in where money sits. Gnosis's November 2026 post puts it this way: rollups handle about seven in eight Ethereum transactions but hold only about one in six DeFi dollars, with Ethereum L1 at about $46.4 billion in DeFi TVL against Base's $6.1 billion and Arbitrum One's $1.5 billion, across 94 chains listed by L2BEAT ([Gnosis](https://www.gnosis.io/blog/building-one-ethereum-at-gnosis-chain)). Alon Muroch's January 2026 post argues that cross-chain transfers got faster (days to seconds with solvers) while cross-chain UX and developer experience got worse, and that atomicity plus "arbitrary, state-dependent, and bi-directional contract calls" is what's missing ([ethresear.ch](https://ethresear.ch/t/solving-ethereum-s-fragmentation-problem-with-sync-composability/23814)).

The hard part isn't sending a message. It's getting several independent systems, each with its own ordering and its own failure modes, to agree on one interleaved execution and commit or abort together, fast enough to fit inside L1's slot. That's the classic atomic-commit problem with an unusually tight deadline and adversarial participants.

## ***Foundations***

---

*Three ideas carry the rest: the difference between asynchronous, atomic and synchronous composition; why this is a distributed transaction with an optimistic or pessimistic flavour; and the three things a design must have to compose with L1 rather than only between rollups.*

### Async, Atomic, Synchronous

| Kind | What it gives | Needs | Example |
|---|---|---|---|
| **Asynchronous** messaging | Leg 2 runs after leg 1 is seen; no all-or-nothing | A way to prove leg 1 happened | OP Stack interop, canonical bridges |
| **Atomic** (asynchronous settlement) | All legs commit or none, but chains "do not need to settle in the same L1 slot" | A settlement-time check across chains | AggLayer's default mode ([Fabric](https://eth-fabric.github.io/website/education/composability/atomic-composability)) |
| **Synchronous** | Chains "behave as one chain" within a slot; a call returns a value the caller uses | Coordinated sequencing; for L1, realtime proving | SCOPE, EEZ |
| **Universal synchronous** (USC) | "composability between the L1 and L2s within a single slot, such that the unified system behaves as one chain" | All three ingredients below | The research target |

Definitions from Fabric's composability series ([achieving synchrony](https://eth-fabric.github.io/website/education/composability/achieving-synchrony)). Two finer points:

- **Atomic inclusion vs atomic execution.** A shared sequencer can guarantee two rollup transactions are *included* together, but not that both *succeed*: rollup B can't know whether rollup A's leg reverted. Execution atomicity needs B to read A's state, or a check after the fact ([Fabric](https://eth-fabric.github.io/website/education/composability/atomic-composability)).
- **Non-interleaving.** In the November 2025 thread, thegaram33 pointed out that atomicity and synchrony alone don't stop other transactions from landing *between* a cross-rollup transaction's legs; the author answered that the three properties together give it ([ethresear.ch](https://ethresear.ch/t/synchronous-composability-vs-intents-two-paths-to-ethereum-wide-interop/23426)). It's the same gap as atomicity vs isolation in [[Consistency Models]].

### It Is a Distributed Transaction

Formally, the new state of rollup B depends on rollup A's: $\text{state}_B = \text{STF}_B(\text{STF}_A(X))$ ([Fabric](https://eth-fabric.github.io/website/education/composability/atomic-composability)). That's a transaction spanning two shards, and the designs fall into the two families databases already know (see [[Distributed Transactions]]):

| Database idea | Rollup version |
|---|---|
| **Optimistic concurrency control**: execute, then validate before commit | The coordinator *simulates* the cross-chain values and pre-fills them; a settlement-time "atomicity gadget" compares what each side actually saw and reverts everything on mismatch (SCOPE, CIRC, EEZ) |
| **Pessimistic / read-committed**: read only state you can prove | Contracts read the other rollup's state root through a precompile and storage proofs; a bad proof reverts at execution time ([Fabric](https://eth-fabric.github.io/website/education/composability/atomic-composability)) |
| **Deterministic ordering first, execute later** ([[Deterministic Transactions]], Calvin) | A shared sequencer or "super builder" fixes the global order across chains before anyone executes |
| **Two-phase commit coordinator** | The shared sequencer, publisher or composer; like a 2PC coordinator, it can stall or censor |

The difference from a database is that the "commit" record lives on L1 and the participants don't trust each other, so validation is a proof checked by a contract, not a vote.

### The Three Ingredients

Fabric lists what universal synchronous composability needs ([achieving synchrony](https://eth-fabric.github.io/website/education/composability/achieving-synchrony)):

1. **Reorg willingness.** If L1 reorgs out a block containing one leg, the rollup legs must disappear too. A rollup that composes with L1 must follow L1's fork choice tightly, not wait for finality. Buterin's post says waiting for finality would be too slow "even under theoretically ideal L1 finality mechanisms" ([ethresear.ch](https://ethresear.ch/t/combining-preconfirmations-with-based-rollups-for-synchronous-composability/23863/1)).
2. **Realtime proving.** L1 settles every slot, so the L2's state transition must be proven inside one slot (about 12 s) for L1 to accept the L2 leg. Rollup-to-rollup composition doesn't need this, since rollups can settle later ([Fabric](https://eth-fabric.github.io/website/education/composability/atomic-composability)). Trust options range from a single TEE, to a committee of TEEs from several vendors, to a ZK proof (see [[Proving Markets and Prover Incentives]] and [[Recursive Proof Aggregation]]).
3. **Dual pre-state control.** Whoever builds the transaction must know, at build time, both the L1 state and the L2 state it will run against. The L1 proposer has the final word over L1, which is why "most strategies therefore involve the proposer" ([Fabric](https://eth-fabric.github.io/website/education/composability/achieving-synchrony)).

Spire's docs split the same ground into **shared finality** (multi-domain blocks proposed together, plus fast proving) and **coordinated sequencing**, which it calls "the true goal" ([Spire](https://docs.spire.dev/education-hub/synchronous-composability)).

## ***How We Got Here***

---

*Shared sequencers came first and mostly struggled; 2025 moved the idea onto Ethereum L1 itself through based rollups, super builders and SCOPE; 2026 brought fast enough provers and the first mainnet atomic L1-to-L2 transaction.*

```mermaid
timeline
    title Synchronous composability across rollups
    2023 : Based rollups defined (Drake, Mar)
         : Astria and Espresso shared sequencers start
    2024 : Rebased rollups talk (about mid 2024)
         : Espresso confirmation layer on mainnet (Nov)
    2025 : ULTRA TX and Gwyneth (Feb)
         : SCOPE (Aug)
         : EIL proposal, sync vs intents debate (Nov)
         : Astria shuts down (Dec 1)
         : Ethproofs, realtime proving routine (Dec)
    2026 : Buterin, sequenced plus based blocks (Jan)
         : Puffer UniFi testnet claim (Jan)
         : Baylina, realtime-proving design (Feb)
         : EEZ announced (Mar 29)
         : First atomic L1-L2 tx on mainnet (Oct)
         : Rollup X devnet (Nov 4), OP Lagoon on Sepolia (Dec 10)
```

- **Mar 2023.** Justin Drake defines based rollups, sequenced by the L1 proposer; synchronous composability with L1 is one of their selling points, low latency is their missing piece (see [[Based Preconfirmations and Proposer Lookahead]]).
- **2023 to 2025, [[Shared Sequencers|shared sequencers]].** Astria launched in 2023 on Celestia; Espresso's confirmation layer went live on mainnet in November 2024, a place where rollup sequencers publish blocks that "can't be changed, even when that chain later settles to Ethereum" ([CoinDesk](https://hotfix.coindesk.com/tech/2024/11/11/espressos-mainnet-confirmation-layer-goes-live)). Espresso's CIRC paper (Bünz, Malkhi and others) adds mailboxes on top for cross-rollup messages ([Espresso forum](https://espresso.discourse.group/t/circ-coordinated-inter-rollup-communication/43)).
- **About mid-2024, rebased rollups.** ranchalp later wrote that he proposed the idea about 1.5 years before January 2026 and presented it at Protocol Berg v2 ([ethresear.ch reply, Jan 24, 2026](https://ethresear.ch/t/combining-preconfirmations-with-based-rollups-for-synchronous-composability/23863/1)); the HackMD write-up is unsigned and undated ([HackMD](https://hackmd.io/@lP9a--A1TrKHMnVvCj6wOg/SkrYnxmfkg)).
- **Feb 5, 2025, ULTRA TX.** Brecht proposes "programmable L1 blocks": one big top-of-block L1 transaction that carries L1 and L2 work, checked by "a single proof"; "If the proof is not valid, the whole transaction reverts." He notes "it is not yet possible to prove L1 blocks with zk in < 10 seconds" and suggests TEEs meanwhile ([ethresear.ch](https://ethresear.ch/t/ultra-tx-programmable-blocks-one-transaction-is-all-you-need-for-a-unified-and-extendable-ethereum/21673)). Taiko's Gwyneth was to be "a network of identical based Ethereum rollups that synchronously compose with each other and the L1" ([Taiko](https://taiko.xyz/gwyneth)).
- **Aug 25, 2025, SCOPE.** Jason Vranek (Fabric) publishes a "minimal protocol for push-based synchronous composability" built on rolling hashes ([ethresear.ch](https://ethresear.ch/t/scope-synchronous-composability-protocol-for-ethereum/22978)).
- **Oct to Nov 2025.** ssv.network's Compose (a shared *publisher* with independent sequencers) is presented at the L2 Interop working group, Oct 1 ([notes](https://notes.ethereum.org/@rudolf/interop-15)). The EF's account-abstraction team proposes the Ethereum Interop Layer, Nov 18 ([EF blog](https://blog.ethereum.org/2025/11/18/eil)). Muroch compares synchronous composability with intents, Nov 11 ([ethresear.ch](https://ethresear.ch/t/synchronous-composability-vs-intents-two-paths-to-ethereum-wide-interop/23426)).
- **Dec 1, 2025.** Astria halts its shared sequencer network at block 15,360,577, "a little over a year after launching its mainnet", with no published reason ([The Block](https://www.theblock.co/post/381138/celestia-based-astria-network-sunsets-sequencer-network-after-raising-18-million)).
- **Dec 6, 2025.** Ethproofs' review: "Real-time (1:1) proving is now routine", with line of sight to about five zkEVMs at P99 under 10 s on 10 kW ([Ethproofs](https://hackmd.io/@willcorcoran/ry16VMmfbx)).
- **Jan 16, 2026.** Buterin's sequenced-plus-based design ([ethresear.ch](https://ethresear.ch/t/combining-preconfirmations-with-based-rollups-for-synchronous-composability/23863/1)); on Jan 27 a Puffer contributor says UniFi has "sync composability active on our based rollup testnet instance" (same thread).
- **Feb 2, 2026.** Jordi Baylina posts a realtime-proving design with L1 proxy contracts and an execution table ([ethresear.ch](https://ethresear.ch/t/synchronous-composability-between-rollups-via-realtime-proving/23998)).
- **Mar 29, 2026.** Gnosis and ZisK, co-funded by the Ethereum Foundation, announce the **Ethereum Economic Zone** at EthCC in Cannes ([The Block](https://www.theblock.co/post/395578/gnosis-and-zisk-announce-ethereum-economic-zone-rollup-framework-with-ethereum-foundation-co-funding)).
- **Aug 19 to Nov 4, 2026.** GnosisDAO approves GIP-153 to turn Gnosis Chain into an EEZ rollup (Aug 19); the first atomic L1-to-L2 mainnet transaction (shared Oct 6 per Cointelegraph, Oct 5 per crypto.news); the Rollup X devnet at Devcon 8 in Mumbai (Nov 4) ([KuCoin](https://www.kucoin.com/blog/ethereum-economic-zone-rollup-x-l2-fragmentation); [crypto.news](https://crypto.news/ethereum-could-make-moving-between-l1-and-l2-easier/)).

## ***How It Works***

---

*First the rollup-to-rollup case, which only needs a coordinator. Then the four ways to get hold of L1's pre-state, the three concrete designs (SCOPE, sequenced-plus-based, execution tables), the timing budget inside a slot, and the asynchronous systems that ship instead.*

### L2 to L2, Shared Sequencers and Mailboxes (CIRC)

Between rollups, synchrony needs coordinated block building but not realtime proving, because the rollups can settle together later ([Fabric](https://eth-fabric.github.io/website/education/composability/atomic-composability)). CIRC is the cleanest written-down design ([Espresso forum](https://espresso.discourse.group/t/circ-coordinated-inter-rollup-communication/43)):

- **Mailboxes.** Each rollup has a Mailbox contract; "Messages are stored in a key-value map" keyed by source and destination chain, sender, receiver, a session identifier and a label. Applications interpret the contents.
- **Coordinator.** A [[Shared Sequencers|shared sequencer]] gathers transactions for all rollups into a "super block", simulates them, and **pre-populates each rollup's inbox** at the start of its block with the messages that rollup will receive. Each rollup then builds its own block from its slice and proves it.
- **Settlement check.** One L1 settlement contract verifies an aggregated proof that every inbox matches the corresponding outbox; all rollups settle together or not at all. "If the Coordinator provides incorrect messages this will be caught by the L1 at settlement time."
- **Censorship turns into revert.** If one leg is censored, the other fails: a bridge's mint reverts when it can't read the burn receipt it expects.

AggLayer is the pessimistic counterpart. Fabric's worked example: a bundle burns 100 USDC on rollup A and mints on rollup B; B performs a cross-chain read of A's burn before minting, both commit headers referencing each other's state roots, B's validity proof depends on A's, and AggLayer's pessimistic proof gates the shared bridge ([Fabric](https://eth-fabric.github.io/website/education/composability/atomic-composability)).

The coordinator is a single point of control. Compose (covered in [[Shared Sequencers#Compose, a Shared Publisher Over Independent Sequencers|Shared Sequencers]]) replaces the shared *sequencer* with a shared *publisher* that coordinates independent sequencers and "produces ZK proofs", with a trust model "based on Ethereum validators" ([L2 Interop call #15](https://notes.ethereum.org/@rudolf/interop-15)).

### Getting Hold of L1, Four Ways

Composing with L1 is harder because nobody but the L1 proposer (or, under [[Enshrined Proposer-Builder Separation|ePBS]], its builder) controls L1's pre-state. Fabric's four strategies ([achieving synchrony](https://eth-fabric.github.io/website/education/composability/achieving-synchrony)):

| Approach | Mechanism | Proposer coordination |
|---|---|---|
| **Fully based** | The L1 proposer *is* the L2 sequencer | Not needed: same party |
| **SCOPE** | The L2 sequencer buys a temporary L1 write-lock (a top-of-block preconfirmation) when it wants to compose | Yes, on demand |
| **Slot-end handoff** | The sequencer hands the L2 to L1 builders at the end of each slot (Buterin; rebased rollups) | Yes, every slot |
| **State locks** | L1 contract invariants guarantee a stable pre-state in advance | No |

Fabric also names Signal-Boost (ingesting L1 state synchronously) and Tobasco (a top-of-block inclusion primitive) as building blocks. Puffer UniFi's Signal Service is a working example of the read direction: signals registered on L1 are imported into the L2 by an anchor transaction "within the same Ethereum block"; signals that miss the slot fall back to header verification ([Puffer docs](https://docs-unifi.puffer.fi/developers/concepts/signal-service)).

### SCOPE, Rolling Hashes and an L1 Write-Lock

SCOPE is "primarily an accounting model" ([ethresear.ch](https://ethresear.ch/t/scope-synchronous-composability-protocol-for-ethereum/22978)). Each chain keeps four rolling hashes and a response map:

- `requestsOutHash`, `requestsInHash`, `responsesOutHash`, `responsesInHash`, and `responsesIn` (pre-filled answers).
- `scopedCall()` on the source chain appends the request to `requestsOutHash` and *reads the answer the sequencer already put into `responsesIn`*.
- `handleScopedCall()` on the destination appends to `requestsInHash`, runs the call, and appends the result to `responsesOutHash`.
- `fillResponsesIn()` is how the sequencer pre-fills simulated answers on the source chain before the call runs.

A rolling hash folds each message into the previous value:

$$
h_0 = 0,\qquad h_k = H(h_{k-1} \,\|\, m_k)
$$

and settlement accepts only if

$$
\texttt{requestsOutHash}_{A} = \texttt{requestsInHash}_{B}
\quad\wedge\quad
\texttt{responsesInHash}_{A} = \texttt{responsesOutHash}_{B}
$$

*In plain English:* the source chain recorded every request it sent and every answer it used; the destination recorded every request it received and every answer it produced. If both lists match, in order, the answers the source pre-trusted were the real ones, so the optimistic execution was correct. Any difference means the sequencer lied or the state changed, and "the entire bundle reverts, rolling back the L1 and rollup states" ([ethresear.ch](https://ethresear.ch/t/scope-synchronous-composability-protocol-for-ethereum/22978)).

For L1 calls, everything (L1 calls, blob submission, proof verification) goes into **one L1 transaction**, so L1's own atomicity rolls everything back. The sequencer gets a stable L1 view by buying a top-of-block preconfirmation from the next L1 proposer only "for the moments they're composing"; otherwise it runs as an ordinary sequenced rollup ([Fabric](https://eth-fabric.github.io/website/education/composability/scope)). L1-to-L2 calls need validity proofs inside the same slot, because "the L2 must consume L1 state, it must simulate and settle within the same L1 slot"; L2-to-L2 calls don't. L2-to-L1 calls use [[Account Abstraction and Smart Accounts#EIP-7702, Code on an Existing Key|EIP-7702 delegation]] so a bundler can wrap the user's signed payload into the L1 transaction.

### Worked Example, A SCOPE Call That Settles and One That Reverts

*My illustration of the rules above.* A user on rollup R wants to buy 1 ETH on an L1 pool and use the ETH on R in the same transaction.

1. R's sequencer buys top-of-block for the next L1 slot from the proposer, fixing L1's pre-state.
2. It simulates: the L1 pool would return 1 ETH for 3,000 USDC. It calls `fillResponsesIn(resp = "1 ETH")` on R. R's `responsesInHash` becomes $H(0 \| \text{"1 ETH"})$.
3. The user's R transaction calls `scopedCall(swap 3000 USDC)`. R's `requestsOutHash` becomes $H(0 \| \text{swap})$, and the call reads "1 ETH" from `responsesIn` and continues.
4. On L1, inside the bundled transaction, `handleScopedCall(swap)` runs: `requestsInHash_L1` $= H(0 \| \text{swap})$, the pool pays 1 ETH, `responsesOutHash_L1` $= H(0 \| \text{"1 ETH"})$.
5. The same L1 transaction verifies R's validity proof and compares: both pairs match, so it commits.

Now suppose a second transaction moved the pool between simulation and execution (the top-of-block lock failed, or the sequencer cheated) and the pool returns 0.98 ETH. Then `responsesOutHash_L1` $= H(0 \| \text{"0.98 ETH"}) \neq$ `responsesInHash_R`, so the L1 transaction reverts: no swap, no R state update, no blob accepted. R's own soft confirmation of the user's transaction is then wrong, which is exactly the preconfirmation problem SCOPE's author flags: "the post-state of a `scopedCall()` differs between simulation and execution" ([ethresear.ch](https://ethresear.ch/t/scope-synchronous-composability-protocol-for-ethereum/22978)).

### Sequenced Plus Based Blocks (Buterin) and Rebased Rollups

Buterin's January 2026 design mixes a fast sequencer with based blocks in one rollup ([ethresear.ch](https://ethresear.ch/t/combining-preconfirmations-with-based-rollups-for-synchronous-composability/23863/1)):

| Block type | Who makes it | Purpose |
|---|---|---|
| Regular sequenced | Sequencer certificate (server signature or 2/3 committee) | Low latency, frequent |
| Slot-ending sequenced | Sequencer certificate, plus a message that a based block may follow it in *this* slot if the L1 parent matches | Hand-off point |
| Based | Anyone, on top of a slot-ending block, inside the L1 block | Synchronous composability with L1 |

```mermaid
sequenceDiagram
    participant S as L2 sequencer
    participant B as L1 builder
    participant P as L1 proposer
    participant A as L1 attesters
    S->>S: regular sequenced blocks (fast, certified)
    S->>B: slot-ending block (late in the slot)
    B->>B: build based L2 block on it + L1 txs that call into L2
    B->>P: L1 block containing the based block
    P->>A: propose
    A-->>S: L1 block attested
    S->>S: resume sequenced blocks on top of the based block
    Note over S,A: if no based block landed, sequence on the slot-ending block
```

What it costs: the L2 must **revert when L1 reorgs** the based block, it needs a streaming prover ("You would need a streaming prover", Buterin's reply, Jan 18), and builders need the sequencer's certificate, so the sequencer controls access unless an L1 forced-inclusion channel restores permissionlessness. It assumes L1 builders don't offer preconfirmations themselves, which fits L1 under ePBS. Jason Vranek's replies set it beside SCOPE: SCOPE has the sequencer buy L1 blockspace; this design has the sequencer offer L2 blockspace to L1's builder market ([same thread](https://ethresear.ch/t/combining-preconfirmations-with-based-rollups-for-synchronous-composability/23863/1)).

**Rebased rollups** are the earlier version of the hand-off: the rollup is based "on demand" for periods shorter than a slot. The L1 proposer builds the first L2 block in its slot; the centralized sequencer then keeps building on that L1 block from about 2 to 4 s into the slot; about 4 s before the slot ends it decides whether the next slot is based. Its blocks are "eventually merged into the main branch when it becomes based", and if the L1 block it built on is orphaned "it may need to 'rebase'" ([HackMD](https://hackmd.io/@lP9a--A1TrKHMnVvCj6wOg/SkrYnxmfkg)). The git analogy is exact: L2 work is a branch on a not-yet-final L1 commit.

### Execution Tables and Realtime Proving (Baylina, the EEZ)

Baylina's February 2026 design needs no L1 fork: "Everything operates through smart contracts deployed on the existing Ethereum network" ([ethresear.ch](https://ethresear.ch/t/synchronous-composability-between-rollups-via-realtime-proving/23998)).

- **Based, proposer proves.** Anyone may propose a rollup block, and "The block proposer is responsible for both execution and proving." "If the proof is invalid or missing, the block simply does not exist."
- **Proxies on L1.** Each L2 contract that L1 may call gets an L1 proxy, which performs the cross-chain call and returns the result inside the same L1 transaction.
- **Execution table.** The builder simulates everything and writes a table into L1 state: entries of `CALL`, `RESULT` or `L2TX`, each with the affected rollups' state-root transitions and a `nextAction`, all covered by **one** validity proof checked on submission.
- **Replay.** When L1 execution reaches a proxy, the proxy looks up its `CALL` entry, applies the state-root change, runs any nested L1 calls, deletes used entries and returns the `RESULT`. `REVERT` unwinds nested L1 calls; `REVERT_CONTINUE` returns to L2.
- **L2 to L2.** The caller assumes a result and adds a hash of it to an accumulator; the callee removes the matching entry; one aggregated proof shows the accumulator ends at zero, the same bookkeeping idea as SCOPE's rolling hashes.
- **Safety rules.** "Ether accountability": no rollup may `CALL` with more Ether than it holds; rollups with their own native token can't send Ether across at first.

```mermaid
sequenceDiagram
    participant U as User
    participant C as Builder / composer
    participant L1 as L1 (proxy + rollup contract)
    participant R as Rollup state
    U->>C: tx that calls an L1 contract from the rollup (or the reverse)
    C->>C: simulate L1 + rollup, build execution table, prove it (realtime)
    C->>L1: one L1 tx: execution table + single validity proof
    L1->>L1: verify proof once
    L1->>L1: proxy hits CALL entry, applies rollup root change, runs L1 call
    L1-->>R: rollup state root advances with RESULT
    Note over L1,R: any mismatch or failure reverts the whole L1 tx
```

The thread's main objection (thegaram33, Feb 3) was **simulation fidelity**: the builder simulated against one L1 state, but L1 might call a different rollup on submission, so "the proof must somehow commit to the L1 execution (or L1 pre-states) as well". Baylina's answer: divergent execution either fails or leaves table entries unused, and partial updates can't be applied because the state root changes with any state change. ed (Feb 3) noted the cost of the approach: it "requires proxy contracts for each contract on another chain", where a mailbox needs one contract.

The **EEZ** is this design taken to production by ZisK (Baylina's company) and Gnosis. A component called the **composer** simulates cross-chain operations and prepares execution tables; Ethereum and the rollup each run their own part and match results, since they "do not share a single Ethereum Virtual Machine execution stack" ([KuCoin](https://www.kucoin.com/blog/ethereum-economic-zone-rollup-x-l2-fragmentation)). A chain joins by proving its state within a slot and following Ethereum's reorgs; it need not run the EVM, be public or have a token ([Gnosis](https://www.gnosis.io/blog/building-one-ethereum-at-gnosis-chain)).

### The Slot Budget

Every L1-composing design must fit sequencing, simulation, proving and inclusion into one slot. A rough budget, my framing:

$$
t_{\text{simulate}} + t_{\text{prove}} + t_{\text{deliver}} \;\le\; t_{\text{builder cutoff}} \;<\; 12\ \text{s}
$$

*In plain English:* the composed transaction has to be simulated, proven and handed to the L1 block builder before the builder stops accepting bundles, which is well before the slot ends.

*Illustrative example (my numbers, from the figures sourced below):* Baylina gave "around 12 GPUs with an average proving time of ~7 seconds" for a full Ethereum block in February 2026 ([ethresear.ch](https://ethresear.ch/t/synchronous-composability-between-rollups-via-realtime-proving/23998)); Gnosis says ZisK now proves "99.9% of Ethereum blocks in under 10 seconds" on four consumer GPUs at about $0.003 a proof ([Gnosis](https://www.gnosis.io/blog/building-one-ethereum-at-gnosis-chain)). Suppose a builder cutoff of 10 s into the window, 1 s to simulate and 0.5 s to deliver. A 7 s average proof leaves 1.5 s of slack; a P99 of just under 10 s doesn't fit. So in practice a rollup proves a *smaller* block than a full L1 block, streams the proof as it builds (Buterin's "streaming prover"), or accepts that the slowest slots can't compose. Vranek made the same point: realtime proving "may force tradeoffs such as lower gas limits" ([thread](https://ethresear.ch/t/combining-preconfirmations-with-based-rollups-for-synchronous-composability/23863/1)). Under [[Enshrined Proposer-Builder Separation|ePBS]] the payload deadline moves later in the slot, which loosens this budget.

### Asynchronous Alternatives, OP Interop and EIL

Two large efforts deliberately give up synchrony:

- **OP Stack interop (Lagoon).** A message is two transactions: an *initiating message* (any log on a chain in the destination's dependency set) and an *executing message* that claims it through the `CrossL2Inbox` predeploy, declared in an EIP-2930 access list so nodes can drop unprovable claims ([OP docs](https://docs.optimism.io/op-stack/interop/explainer.md)). Safety is shared: "a block is only safe once every initiating message it depends on has itself reached the same safety level", so "if the safe head lags on either chain, it lags on both" ([interop prep](https://docs.optimism.io/notices/interop-prep.md)). If a chain accepts *unsafe* messages and a peer sequencer equivocates, "the executing-message blocks are reorged out and replaced with deposit-only blocks". That's the reorg-coupling ingredient, without the synchronous call.
- **Ethereum Interop Layer (EIL).** Built on [[Account Abstraction and Smart Accounts|ERC-4337]] (mechanics in [[Intent-Based Interop and Solvers#EIL, Atomic Swaps Inside the Wallet|Intent-Based Interop]]): users "initiate and settle cross-L2 actions directly from their wallets, not through relayers or solvers", with liquidity providers who "never interact directly with users" ([EF blog](https://blog.ethereum.org/2025/11/18/eil)). It is about one signature for a multi-chain action, not one atomic execution.
- **[[Intent-Based Interop and Solvers|Intents]].** "asynchronous in time but atomic in outcome": a solver fronts the liquidity and is repaid later. Fine for swaps and bridging; weak for flash loans, liquidations or anything that reads state mid-execution ([Muroch](https://ethresear.ch/t/synchronous-composability-vs-intents-two-paths-to-ethereum-wide-interop/23426)).

### The Designs Side by Side

| Design | Scope | Who coordinates | Atomicity check | Realtime proving | Status (Dec 2026) |
|---|---|---|---|---|---|
| Shared sequencer + CIRC mailboxes | L2 to L2 | Shared sequencer | Inbox/outbox match in aggregated proof at settlement | No | Design; Espresso confirmation layer live since Nov 2024 |
| AggLayer | L2 to L2 | Shared sequencer for sync mode | Pessimistic proof, cross-chain reads | No | Async mode by default |
| Fully based (Gwyneth, UniFi) | L1 and L2s | L1 proposer | One proof per L1 tx | Yes (TEE first) | Testnets/devnets |
| SCOPE | L1 and L2s | Sequencer + bought top-of-block lock | Rolling-hash equality | Yes for L1 legs | Design (Fabric) |
| Sequenced + based (Buterin) / rebased | L1 and one L2 | Sequencer, then L1 builders at slot end | L1 tx contains the L2 block | Yes, streaming | Design |
| Execution table (Baylina, EEZ) | L1 and L2s | Builder / composer | Proven table replayed by L1 proxies | Yes (TEE interim possible) | One mainnet tx; Rollup X devnet |
| OP interop | OP chains | Each sequencer | None (async), shared safety | No | Sepolia Dec 10, mainnet Jan 11, 2027 planned |
| EIL / intents | Any L2s | Wallet / solvers | Outcome only | No | Proposal / production |

## ***Where It Is Now***

---

*As of December 19, 2026, synchronous composability with L1 has been shown once on mainnet in a tiny, unaudited transaction, and the first production system (Gnosis Chain on the EEZ) is planned for spring 2027 with a centralized composer. The large ecosystems ship asynchronous interop instead, and shared sequencers as a business have mostly faded.*

- **Ethereum Economic Zone.** Announced Mar 29, 2026, as a Swiss non-profit co-funded by the EF, with Aave, the block builders Titan and Beaver Build, Centrifuge and xStocks as founding alliance members ([Unchained](https://unchainedcrypto.com/gnosis-zisk-and-ethereum-foundation-launch-rollup-framework-to-fix-l2-fragmentation/)). In early October (Oct 6 per Cointelegraph, Oct 5 per crypto.news) contributor Eduardo Antuña Díez shared what he called the "first atomic cross-chain" L1-to-L2 transaction: logs show a cross-chain call carrying 0.001 ETH and a rollup state update ([Cointelegraph](https://cointelegraph.com/news/ethereum-eez-atomic-l1-l2-transaction-mainnet)). The core protocol was then an "early-stage implementation" that "has not yet been audited" ([crypto.news](https://crypto.news/ethereum-could-make-moving-between-l1-and-l2-easier/)). Rollup X, the devnet, launched Nov 4 at Devcon 8 with CoW Swap, Safe and Falcon-signature demos; Gnosis reports Falcon verification dropping from about 5.5M mainnet gas to about 495,000 via Rollup X ([Gnosis](https://www.gnosis.io/blog/building-one-ethereum-at-gnosis-chain)).
- **What the first production version gives up.** Initial interoperability is limited to atomic calls **into** Ethereum; bidirectional calls are planned for later in 2027, nested calls and EEZ-to-EEZ calls after that. The first release may prove with TEEs before ZK, and Gnosis will replace its validator set (about 200,000 validators) with a Gnosis-operated composer ([KuCoin](https://www.kucoin.com/blog/ethereum-economic-zone-rollup-x-l2-fragmentation); [Gnosis](https://www.gnosis.io/blog/building-one-ethereum-at-gnosis-chain)). Gnosis's own Nov 4 post says spring 2027; October reporting had a Dec 2026 or Jan 2027 genesis ([crypto.news](https://crypto.news/ethereum-could-make-moving-between-l1-and-l2-easier/)).
- **Optimism.** Lagoon activates Superchain interop on OP Sepolia and Unichain Sepolia on Dec 10, 2026 and on OP Mainnet and Unichain on Jan 11, 2027, "subject to governance approval"; Ink and Soneium take Lagoon without interop; the Super Fault Dispute Game "is not part of this hardfork" ([OP docs](https://docs.optimism.io/op-stack/protocol/hardforks/lagoon.md)). This is asynchronous, not synchronous, composability.
- **[[Shared Sequencers]].** Astria halted on Dec 1, 2025 after raising $18 million; The Block found no stated reason, and noted its one major enshrined integration (Flame) had been rolled back ([The Block](https://www.theblock.co/post/381138/celestia-based-astria-network-sunsets-sequencer-network-after-raising-18-million)). Espresso's confirmation layer has been on mainnet since November 2024 ([CoinDesk](https://hotfix.coindesk.com/tech/2024/11/11/espressos-mainnet-confirmation-layer-goes-live)); I didn't find a CIRC deployment.
- **Based designs.** Taiko's Gwyneth page, as read for this note, says "Mainnet is scheduled for the first half of 2025" ([Taiko](https://taiko.xyz/gwyneth)); I found no sign it launched, and Taiko's own mainnet still runs whitelisted preconfers (see [[Based Preconfirmations and Proposer Lookahead#Where It Is Now|Based Preconfirmations]]). Puffer UniFi's same-block signals are documented for its testnet ([Puffer docs](https://docs-unifi.puffer.fi/developers/concepts/signal-service)).
- **Realtime proving** is the enabler and is now routine on L1-sized blocks for the leading zkVMs (see [[Proving Markets and Prover Incentives#Where It Is Now|Proving Markets]]): Ethproofs' site-wide average latency fell from 16m 44s to 15.9 s during 2025 ([Ethproofs](https://hackmd.io/@willcorcoran/ry16VMmfbx)).
- **L1 timing.** Glamsterdam with ePBS is set for mainnet on Jan 26, 2027 (see [[Enshrined Proposer-Builder Separation]]), the L1 Buterin's design assumes. Fast Synchronous Finality, a no-fork finality rule targeting about 12 s under synchronous conditions, had proofs of concept in three clients by October 2025 ([L2 Interop call #15](https://notes.ethereum.org/@rudolf/interop-15)); faster L1 finality shortens how long a composed L2 is exposed to L1 reorgs.

## ***Trade-offs & Open Problems***

---

*Every design trades between three things Gnosis names directly, fast blocks, synchronous composability with L1 and decentralized sequencing, and you get two. Behind that sit the usual distributed-transaction worries (who coordinates, what happens when a participant reorgs) plus new MEV and censorship problems.*

| Choice | Buys | Costs |
|---|---|---|
| Fully based | Composability with L1, no extra trust | L1-speed blocks unless preconfirmations work |
| Centralized composer / sequencer | Fast blocks and composability | Censorship, liveness and ordering trust (Gnosis's choice) |
| Shared sequencer across rollups | L2-to-L2 synchrony without realtime proving | A new consensus to secure; adoption (Astria) |
| Optimistic check (rolling hashes, tables) | One proof, cheap verification | Simulation can go stale; the whole bundle reverts |
| Pessimistic reads (state-root proofs) | Failures caught at execution time | Proof per read; needs a precompile |
| Async messaging / intents | Ships today, no realtime proving | No mid-execution reads, no flash loans across chains |

- **The trilemma.** Gnosis says a chain gets "only two of three": fast blocks, synchronous composability with Ethereum, decentralized sequencing ([Gnosis](https://www.gnosis.io/blog/building-one-ethereum-at-gnosis-chain)). Buterin's design and SCOPE both keep a privileged sequencer and add an escape hatch ([[Rollup Escape Hatches and Forced Inclusion|forced inclusion]], an on-chain fallback to based mode); Buterin admits the sequencer "can't be prevented from stalling", only made to regret it ([thread](https://ethresear.ch/t/combining-preconfirmations-with-based-rollups-for-synchronous-composability/23863/1)).
- **Reorg coupling.** A rollup that composes with L1 must reorg with L1. kladkogex warned that a reorg dropping a based block forces a large recomputation; ranchalp answered that the replacement block will usually hold the same transactions ([thread](https://ethresear.ch/t/combining-preconfirmations-with-based-rollups-for-synchronous-composability/23863/1)). Users of the L2's fast confirmations carry L1 reorg risk they didn't have before.
- **Builders become provers.** If the builder must prove in realtime, only builders with proving clusters can include composed transactions. TimTinkers worried that synchronous composability could be "left out of the public mempool" and routed to a builder duopoly, and that self-building proposers would get no composability in their slots ([thread](https://ethresear.ch/t/synchronous-composability-between-rollups-via-realtime-proving/23998)). The preconfirmations SoK already counts three builders winning over 90% of MEV-Boost auctions (see [[Based Preconfirmations and Proposer Lookahead#Trade-offs & Open Problems|Based Preconfirmations]]).
- **Cross-domain MEV.** "The execution table is strictly more valuable than a single-domain mempool", and since "The builder is the execution table constructor", commit-reveal doesn't help (e3o8o, Feb 27) ([thread](https://ethresear.ch/t/synchronous-composability-between-rollups-via-realtime-proving/23998)). See [[Fair Ordering]].
- **Preconfirmations vs composition.** A soft confirmation issued before L1 settles can be invalidated when the L1 leg sees a different state. SCOPE calls early issuance unresolved for state that moves (price feeds) ([SCOPE](https://ethresear.ch/t/scope-synchronous-composability-protocol-for-ethereum/22978)); under ePBS proposer preconfs need builders bound to them (see [[Based Preconfirmations and Proposer Lookahead]]).
- **Opt-in gaps.** SCOPE can compose only in slots whose proposer sells a top-of-block lock: "If the next proposer hasn't opted in, synchronous composition is unavailable for that slot" ([Fabric](https://eth-fabric.github.io/website/education/composability/scope)). With mev-commit at about 1% of validators in 2025, most slots would have none; murat's March 2026 reply reports 37% of blocks carrying at least one preconfirmation on Jan 19, 2026 ([thread](https://ethresear.ch/t/synchronous-composability-between-rollups-via-realtime-proving/23998?page=2)).
- **What counts as the record.** DamonZwicker (Apr 2026) argued the execution table should be hashed and anchored so there's an independent reference for "what actually happened" across domains ([thread, page 2](https://ethresear.ch/t/synchronous-composability-between-rollups-via-realtime-proving/23998?page=2)); OlivierBBB asked whether intermediate roots, which carry warm access sets and machine state, are real L2 state roots. Neither is answered in the thread.
- **Wallets.** SCOPE's L2-to-L1 calls rely on EIP-7702 delegation, which antonydenyer noted few wallet UIs support, and which carries its own phishing risk ([[EIP-7702 Delegation Phishing and Wallet Defenses]]); ERC-4337 bundling is the fallback ([SCOPE thread](https://ethresear.ch/t/scope-synchronous-composability-protocol-for-ethereum/22978)).
- **Proxy vs mailbox.** Proxies give natural contract calls but one per remote contract; mailboxes need one contract but make applications speak messages.

## ***Resources***

---

*Read Fabric's composability series for the vocabulary, then the four ethresear.ch threads (SCOPE, Buterin, Baylina, Muroch) for the designs and the objections in their replies; follow the EEZ and OP Lagoon pages for deployment.*

**Definitions and surveys**
- Fabric: [Achieving synchrony](https://eth-fabric.github.io/website/education/composability/achieving-synchrony), [Atomic composability](https://eth-fabric.github.io/website/education/composability/atomic-composability), [SCOPE](https://eth-fabric.github.io/website/education/composability/scope).
- [Spire: synchronous composability](https://docs.spire.dev/education-hub/synchronous-composability).

**Designs**
- [SCOPE](https://ethresear.ch/t/scope-synchronous-composability-protocol-for-ethereum/22978), Vranek, Aug 2025.
- [Combining preconfirmations with based rollups for synchronous composability](https://ethresear.ch/t/combining-preconfirmations-with-based-rollups-for-synchronous-composability/23863/1), Buterin, Jan 2026, with replies by Vranek, ranchalp and the Puffer UniFi claim.
- [Synchronous composability between rollups via realtime proving](https://ethresear.ch/t/synchronous-composability-between-rollups-via-realtime-proving/23998), Baylina, Feb 2026 ([page 2](https://ethresear.ch/t/synchronous-composability-between-rollups-via-realtime-proving/23998?page=2)).
- [ULTRA TX](https://ethresear.ch/t/ultra-tx-programmable-blocks-one-transaction-is-all-you-need-for-a-unified-and-extendable-ethereum/21673), Brecht, Feb 2025; [Gwyneth](https://taiko.xyz/gwyneth).
- [Rebased rollups](https://hackmd.io/@lP9a--A1TrKHMnVvCj6wOg/SkrYnxmfkg) (HackMD).
- [CIRC: Coordinated Inter-Rollup Communication](https://espresso.discourse.group/t/circ-coordinated-inter-rollup-communication/43), Espresso.
- [Puffer UniFi Signal Service](https://docs-unifi.puffer.fi/developers/concepts/signal-service).

**Debate**
- [Synchronous composability vs intents](https://ethresear.ch/t/synchronous-composability-vs-intents-two-paths-to-ethereum-wide-interop/23426) and [Solving Ethereum's fragmentation problem](https://ethresear.ch/t/solving-ethereum-s-fragmentation-problem-with-sync-composability/23814), Muroch.
- [L2 Interop working group call #15](https://notes.ethereum.org/@rudolf/interop-15) (Compose, Fast Synchronous Finality).

**Deployments and status**
- EEZ: [The Block, Mar 2026](https://www.theblock.co/post/395578/gnosis-and-zisk-announce-ethereum-economic-zone-rollup-framework-with-ethereum-foundation-co-funding), [Unchained](https://unchainedcrypto.com/gnosis-zisk-and-ethereum-foundation-launch-rollup-framework-to-fix-l2-fragmentation/), [Cointelegraph, Oct 2026](https://cointelegraph.com/news/ethereum-eez-atomic-l1-l2-transaction-mainnet), [crypto.news, Oct 2026](https://crypto.news/ethereum-could-make-moving-between-l1-and-l2-easier/), [Gnosis, Nov 2026](https://www.gnosis.io/blog/building-one-ethereum-at-gnosis-chain), [KuCoin on Rollup X](https://www.kucoin.com/blog/ethereum-economic-zone-rollup-x-l2-fragmentation).
- Optimism: [interop explainer](https://docs.optimism.io/op-stack/interop/explainer.md), [Lagoon](https://docs.optimism.io/op-stack/protocol/hardforks/lagoon.md), [interop prep notice](https://docs.optimism.io/notices/interop-prep.md).
- [EIL](https://blog.ethereum.org/2025/11/18/eil) (EF blog).
- [Ethproofs 2025 review](https://hackmd.io/@willcorcoran/ry16VMmfbx).
- [Astria shutdown](https://www.theblock.co/post/381138/celestia-based-astria-network-sunsets-sequencer-network-after-raising-18-million) (The Block); [Espresso confirmation layer](https://hotfix.coindesk.com/tech/2024/11/11/espressos-mainnet-confirmation-layer-goes-live) (CoinDesk).

## ***Related Notes***

---

*The transaction theory underneath, the L1 machinery each design leans on, and the proof systems that make the slot deadline reachable.*

- [[Distributed Transactions]] — atomic commit, 2PC coordinators and optimistic validation, the general form of this problem.
- [[Deterministic Transactions]] — ordering first, executing after, as a shared sequencer does.
- [[Consistency Models]] — atomicity vs isolation, and the non-interleaving gap.
- [[Shared Logs]] — one ordered log feeding many state machines, the shape of a shared sequencer.
- [[Shared Sequencers]] — Astria, Espresso and Compose in depth, atomic inclusion vs execution, and why adoption stalled.
- [[Based Preconfirmations and Proposer Lookahead]] — based rollups, top-of-block preconfirmations and the proposer schedule SCOPE buys from.
- [[Enshrined Proposer-Builder Separation]] — the L1 builder market the slot-end hand-off sells into.
- [[Proving Markets and Prover Incentives]] — who pays for realtime proofs.
- [[Recursive Proof Aggregation]] — one aggregated proof over many rollups' transitions.
- [[Succinct Light Clients]] — how one chain verifies another's header, the asynchronous alternative.
- [[Fair Ordering]] — MEV and who decides order, now across domains.
- [[Data Availability Sampling]] — where the composed rollups post their data.
- [[Proof-of-Stake Consensus]] — slots, reorgs and finality that set the deadline.
- [[Restaking and Shared Security]] — another way rollups share one security budget.
- [[Account Abstraction and Smart Accounts]] — ERC-4337 bundling and EIP-7702 delegation that SCOPE's L2-to-L1 calls and EIL rely on.
- [[Confidential Computing]] — the TEEs used as interim realtime provers.
- [[Intent-Based Interop and Solvers]] — the asynchronous path that ships today: solvers, ERC-7683, the OIF and EIL.
- [[Fast Confirmation Rules]] — how soon an L1 block can be treated as settled, and why it doesn't remove reorg coupling.
- [[Rollup Escape Hatches and Forced Inclusion]] — how the fallback works in today's rollups, and how long each lock takes to open.
- [[Execution Tickets and Attester-Proposer Separation]] — selling control of a future L1 slot, the kind of control cross-chain blocks need.
- Planned: [[Cross-Chain Bridge Security]].
