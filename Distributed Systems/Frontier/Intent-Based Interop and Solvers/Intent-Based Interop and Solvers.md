---
aliases:
  - Intents
  - Cross-Chain Intents
  - Intent-Based Bridges
  - Solvers
  - Fillers
  - ERC-7683
  - Open Intents Framework
  - OIF
  - Ethereum Interop Layer
  - EIL
  - Resource Locks
tags:
  - distributed-systems
  - frontier
  - blockchain
  - rollups
  - interoperability
  - distributed-transactions
  - mechanism-design
status: complete
sources:
  - https://eips.ethereum.org/EIPS/eip-7683
  - https://hackmd.io/@nicholaspai/rJGj5aMaT
  - https://ethereum-magicians.org/t/erc-7683-redux-programmable-fillers/27674
  - https://www.openzeppelin.com/news/uma-across-v2-audit
  - https://ethresear.ch/t/synchronous-composability-vs-intents-two-paths-to-ethereum-wide-interop/23426
  - https://ethresear.ch/t/eil-trust-minimized-cross-l2-interop/23437/1
  - https://blog.ethereum.org/2025/11/18/eil
  - https://blog.ethereum.org/2025/08/29/protocol-update-003
  - https://blog.ethereum.org/en/2026/02/18/protocol-priorities-update-2026
  - https://www.theblock.co/post/342194/ethereum-foundation-collaborates-on-new-framework-to-standardize-buzzy-intents-transactions
  - https://www.hyperlane.xyz/post/the-open-intents-framework-unifying-ethereums-fragmented-ecosystem
  - https://www.openzeppelin.com/news/oif-contracts-diff-audit
  - https://docs.li.fi/lifi-intents/architecture/overview.md
  - https://ethsystems.org/patterns/pattern-oif/
  - https://cryptobriefing.com/open-intents-framework-cross-chain-adoption/
  - https://developers.uniswap.org/docs/protocols/the-compact/overview
  - https://blog.uniswap.org/the-compact-v1
  - https://docs.across.to/user-docs/how-across-works/overview
  - https://across.to/blog/The-Intents-bridge-How-Across-uses-optimistic-verification-to-lower-costs
  - https://blog.uma.xyz/articles/case-study-how-uma-secures-across-protocol
  - https://docs.relay.link/references/protocol
  - https://docs.cow.fi/cow-protocol/reference/core/auctions/competition-rules
  - https://docs.cow.fi/cow-protocol/reference/core/auctions/bonding-pools
  - https://docs.cow.fi/cow-protocol/tutorials/cow-swap/swap-and-bridge
  - https://cow.fi/learn/cow-dao-unveils-seamless-cross-chain-swaps
  - https://bitquery.io/investigations/cow-swap-solver-auctions
  - https://arxiv.org/pdf/2602.17805
  - https://arxiv.org/html/2607.21955v1
  - https://arxiv.org/pdf/2609.13004
  - https://arxiv.org/html/2607.05914v1
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What an Intent Is|What an Intent Is]]
    - [[#The Four Roles|The Four Roles]]
    - [[#Asynchronous in Time, Atomic in Outcome|Asynchronous in Time, Atomic in Outcome]]
    - [[#It Is an Escrowed Exchange With a Loan|It Is an Escrowed Exchange With a Loan]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Lifecycle of a Cross-Chain Intent|The Lifecycle of a Cross-Chain Intent]]
    - [[#Locking the Input, Escrow vs Resource Locks|Locking the Input, Escrow vs Resource Locks]]
    - [[#Proving the Fill, Three Ways|Proving the Fill, Three Ways]]
    - [[#Across, Optimistic Bundles|Across, Optimistic Bundles]]
    - [[#ERC-7683, Then and Now|ERC-7683, Then and Now]]
    - [[#The Open Intents Framework|The Open Intents Framework]]
    - [[#CoW Swap, Batch Auctions and Bonded Solvers|CoW Swap, Batch Auctions and Bonded Solvers]]
    - [[#EIL, Atomic Swaps Inside the Wallet|EIL, Atomic Swaps Inside the Wallet]]
    - [[#Solver Capital and Reorg Risk, Worked|Solver Capital and Reorg Risk, Worked]]
    - [[#The Designs Side by Side|The Designs Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*An intent says what a user wants ("100 USDC on Base, at least 99.8 arriving") and leaves how to a competing solver, who pays the user out of its own pocket on the destination chain and gets repaid later from the user's locked funds. That makes cross-chain moves take seconds instead of a bridge's minutes to days, at the price of a loan the solver carries and a settlement layer everyone has to trust.*

- **The shape:** the user's funds are locked on the origin chain, a solver fronts the output on the destination chain, and a settlement system checks the fill and releases the lock to the solver. Muroch calls it "asynchronous in time" but "atomic in outcome": the intent is fully filled or not at all ([ethresear.ch, Nov 2025](https://ethresear.ch/t/synchronous-composability-vs-intents-two-paths-to-ethereum-wide-interop/23426)).
- **What differs between systems** is how the input is locked (per-order escrow vs reusable resource locks), how the fill is proven back to the origin (an optimistic claim with a challenge window, a cross-chain message, a dedicated settlement chain, or a voucher signature), and how the solver is chosen (first come, auction, batch auction).
- **The standards:** ERC-7683 (Across and Uniswap, April 2024) started as a shared order format and, since February 2026, is being redesigned around **resolver** contracts that turn any protocol's order into common steps and payments ([Magicians](https://ethereum-magicians.org/t/erc-7683-redux-programmable-fillers/27674)). The **Open Intents Framework** (EF, Hyperlane, Bootnode; February 2025) supplies open contracts and a reference solver. The EF's **Ethereum Interop Layer** (Nov 2025) proposes skipping solvers: the user's own [[Account Abstraction and Smart Accounts|ERC-4337 account]] executes on each chain, and liquidity providers only swap funds through signed vouchers.
- **The risks are financial, not cryptographic:** solvers carry capital for the length of the repayment delay, eat reorgs of the origin chain, and concentrate. In one 2025 dataset a single deBridge solver did 94% of fills ([Augusto et al.](https://arxiv.org/pdf/2602.17805)).
- **As of December 19, 2026:** ERC-7683's resolver redesign is a draft PR; OIF contracts are in production and audited; CoW Swap settled at least \$23.3 billion in Jan to mid-Sep 2026 with the top solver taking about half of solver rewards ([Bitquery](https://bitquery.io/investigations/cow-swap-solver-auctions)); EIL has an SDK (0.1.2) tested on Sepolia testnets and no mainnet deployment I could find.

## ***The Problem***

---

*Moving value between rollups through their canonical bridges is slow (an optimistic rollup's withdrawal takes about seven days) and leaves users juggling gas tokens on every chain. Intents hide that latency by putting a third party's money in the middle, which turns a messaging problem into a credit and coordination problem.*

Ethereum now has dozens of rollups, each a separate state machine. A user holding USDC on Arbitrum who wants ETH on Base has three bad options without intents: wait for the canonical bridge (optimistic rollup settlement is about seven days, per the EF's [Protocol Update 003](https://blog.ethereum.org/2025/08/29/protocol-update-003)), trust a lock-and-mint bridge with its own validator set (see [[Cross-Chain Bridge Security]]), or do each step by hand and hold gas on each chain.

[[Synchronous Composability Across Rollups|Synchronous composability]] would fix this by letting one transaction touch several chains, but it needs realtime proving and coordinated sequencing that are only now reaching devnets. Intents take a different deal: give up synchrony (no contract on one chain can use a value computed on another in the same transaction) and keep only the outcome guarantee, using someone who already has inventory on the destination chain.

That moves the hard part. The user gets speed because a solver lends money against a promise. The system must then answer three distributed-systems questions:

1. **How does the origin chain learn the fill happened?** It can't see the destination chain directly, so some oracle, message or claim has to carry the evidence back.
2. **What if the origin chain's deposit disappears after the solver paid out?** A reorg can undo the deposit the solver relied on.
3. **Who gets the order?** If one solver wins most orders, the "open market" is one company with a float.

## ***Foundations***

---

*An intent is a signed, constrained order; four parties handle it; it is atomic only in outcome; and underneath it is a very old pattern, an escrowed exchange where one side extends short-term credit.*

### What an Intent Is

An intent is a "high-level expression of what a user wants to achieve onchain" that doesn't prescribe the exact transactions ([EF Protocol Update 003](https://blog.ethereum.org/2025/08/29/protocol-update-003)). Muroch's example: "Bridge 100 USDC from Arbitrum to Base and receive at least 99.8 USDC" ([ethresear.ch](https://ethresear.ch/t/synchronous-composability-vs-intents-two-paths-to-ethereum-wide-interop/23426)).

Compared with a transaction:

| | Transaction | Intent |
|---|---|---|
| Says | Call these contracts with these arguments | Give me at least this, here, by then |
| Who picks the route | The user (or their wallet) | A solver |
| Fails how | Reverts, user paid gas | Nobody fills it; it expires and the lock is released |
| Who sees it first | The mempool, then the block builder | Solvers (by default) |
| Trust added | None beyond the chain | The settlement system and, in practice, solver liveness |

### The Four Roles

| Role | Also called | Does |
|---|---|---|
| **User** | Swapper, sponsor | Signs the order and locks the input |
| **Solver** | Filler, relayer, XLP | Fronts the output on the destination, then claims the input |
| **Settler** | Settlement contract, input/output settler, HubPool | Holds the lock, checks the fill evidence, pays the solver or refunds the user |
| **Oracle** | Messaging layer, dataworker plus optimistic oracle | Carries "the fill happened" from destination to origin |

The OIF's modules split exactly along these lines: input settlement, output settlement and an oracle layer ([LI.FI Intents docs](https://docs.li.fi/lifi-intents/architecture/overview.md); [OpenZeppelin audit](https://www.openzeppelin.com/news/oif-contracts-diff-audit)).

### Asynchronous in Time, Atomic in Outcome

The user's view is all-or-nothing: either at least 99.8 USDC arrives on Base and the 100 USDC on Arbitrum is spent, or the order expires and the 100 USDC comes back. The system's view is not atomic at all. The fill and the claim are separate transactions on separate chains, minutes or hours apart, and the solver is exposed in between. EthSystems' review of the OIF pattern says atomicity is "approximated via escrow and settlement logic" and "not guaranteed at the protocol level" ([EthSystems, Jun 2026](https://ethsystems.org/patterns/pattern-oif/)).

So the risk doesn't vanish; it moves from the user to the solver. Muroch: "Solvers temporarily front liquidity and take on the risk of price movement, bridge delays, or reorgs." What intents give up is mid-execution reads: they "cannot safely support logic that depends on immediate, verifiable state changes", so flash loans, cross-rollup liquidations and multi-step arbitrage are out ([ethresear.ch](https://ethresear.ch/t/synchronous-composability-vs-intents-two-paths-to-ethereum-wide-interop/23426)).

### It Is an Escrowed Exchange With a Loan

In [[Distributed Transactions]] terms, the user and the solver are two participants who don't trust each other and can't run a shared commit protocol, because their chains can't see each other in real time. Intent systems fall back on two patterns from outside databases:

- **Escrow with a trusted adjudicator.** The origin chain holds the user's funds, and a third party (the oracle) decides whether the condition was met. This is how letters of credit work, and it's why the oracle is the security bottleneck.
- **Optimistic validation.** Like optimistic concurrency control, the solver acts first and is checked later; the check can reject the claim, and only the solver loses.

The saga shape shows too: a forward step (fill) with a compensating step (refund on expiry). Unlike a saga, the compensation never undoes the fill: if the solver fills and the claim fails, the solver simply eats the loss. Making each leg safe to retry is the [[Idempotency and Exactly-Once Effects|idempotency]] problem: "The same intent cannot be filled twice" and "cannot be deposited or opened twice" are two of IntentFuzz's six invariants ([Augusto et al., 2026](https://arxiv.org/pdf/2609.13004)).

## ***How We Got Here***

---

*Across turned optimistic bridging into a solver market in 2022 to 2023; Across and Uniswap proposed a shared order format in 2024; the EF built shared infrastructure on it in 2025; and 2026 brought a redesign of the standard, a resource-lock model, and the first measurements of how concentrated solver markets are.*

```mermaid
timeline
    title Cross-chain intents
    2022 : Across v2 hub-and-spoke audited (May)
    2023 : Across explains optimistic intent bridge (Nov)
    2024 : ERC-7683 proposed by Across and Uniswap (Apr)
    2025 : Open Intents Framework launched (Feb)
         : CoW Swap cross-chain swaps (Jul)
         : OIF reaches production (Aug)
         : The Compact v1 (Sep)
         : EIL proposal (Nov)
         : CoW CIP-74 solver rewards (Dec 8)
    2026 : ERC-7683 Redux, resolvers (Feb 6)
         : Liquidity exhaustion attacks paper (Feb)
         : CoW adds Across as bridge (Mar)
         : Redesign PR opened (May 13)
         : CIP-74 concentration study (Jul)
         : IntentFuzz (Sep)
```

- **2022 to 2023, Across.** OpenZeppelin's May 11, 2022 audit describes Across V2 as "the `HubPool` and multiple `SpokePools`" ([OpenZeppelin](https://www.openzeppelin.com/news/uma-across-v2-audit)). By November 2023 Across described itself as an "intents bridge": relayers lend their own assets on the destination and are repaid in batches that UMA verifies optimistically, with "UMA's 120-minute challenge window" ([Across blog, Nov 14, 2023](https://across.to/blog/The-Intents-bridge-How-Across-uses-optimistic-verification-to-lower-costs)).
- **Apr 2024, ERC-7683.** Created 2024-04-11 by authors from Across, Uniswap and others ([EIP page](https://eips.ethereum.org/EIPS/eip-7683)). Nick Pai's announcement gives the reason for a standard: "If different dApps create intents that conform to the same standard, then they can all route their intents to the same solver pools" ([HackMD](https://hackmd.io/@nicholaspai/rJGj5aMaT)).
- **Feb 19, 2025, OIF.** The EF, Hyperlane and Bootnode launch the Open Intents Framework, "the first modular implementation that enables intent execution at scale", with Arbitrum, Polygon, Optimism, ZKsync and Scroll supporting ([The Block](https://www.theblock.co/post/342194/ethereum-foundation-collaborates-on-new-framework-to-standardize-buzzy-intents-transactions)).
- **Jul 31, 2025, CoW cross-chain swaps.** Swap and bridge in one signed order, with Bungee as launch partner ([CoW DAO](https://cow.fi/learn/cow-dao-unveils-seamless-cross-chain-swaps)).
- **Aug 29, 2025.** The EF says "Production-ready smart contract implementations of the Open Intents Framework are live today", with core contributors from Across, Arbitrum, Hyperlane, LI.FI, OpenZeppelin, Taiko and Wonderland ([Protocol Update 003](https://blog.ethereum.org/2025/08/29/protocol-update-003)). Coinbase Payments became a core contributor in September 2025 ([Crypto Briefing](https://cryptobriefing.com/open-intents-framework-cross-chain-adoption/)).
- **Sep 23, 2025, The Compact v1.** Uniswap Labs ships an "ownerless ERC-6909 contract for reusable resource locks"; LI.FI and Rhinestone build on it, and it is to power UniswapX cross-chain swaps ([Uniswap blog](https://blog.uniswap.org/the-compact-v1)).
- **Nov 2025, EIL.** Yoav Weiss and the EF's Account and Chain Abstraction team propose the Ethereum Interop Layer ([EF blog, Nov 18](https://blog.ethereum.org/2025/11/18/eil); [ethresear.ch](https://ethresear.ch/t/eil-trust-minimized-cross-l2-interop/23437/1)). OpenZeppelin publishes its OIF contracts diff audit on Dec 11 ([OpenZeppelin](https://www.openzeppelin.com/news/oif-contracts-diff-audit)). CoW's CIP-74 changes solver rewards on Dec 8 ([Zhang, 2026](https://arxiv.org/html/2607.21955v1)).
- **Feb 6, 2026, ERC-7683 Redux.** frangio, writing for Across, Uniswap, LI.FI and OpenZeppelin under the OIF, proposes standardizing only a resolver interface; the PR "Update ERC-7683: Redesign around resolvers" (#1741) follows on May 13 ([Magicians](https://ethereum-magicians.org/t/erc-7683-redux-programmable-fillers/27674)).
- **2026 research.** Liquidity exhaustion attacks (arXiv 2602.17805), the CIP-74 market-structure study (2607.21955) and IntentFuzz (2609.13004), all covered below.

## ***How It Works***

---

*First the common lifecycle, then the two design axes (how the input is locked, how the fill is proven), then four concrete systems, then the solver's own arithmetic.*

### The Lifecycle of a Cross-Chain Intent

```mermaid
sequenceDiagram
    participant U as User
    participant O as Origin settler (chain A)
    participant S as Solver
    participant D as Destination (chain B)
    participant V as Oracle / verification
    U->>O: sign order, lock 100 USDC (escrow or resource lock)
    O-->>S: order visible (event, API or auction)
    S->>D: fill: pay user at least 99.8 USDC from own inventory
    D-->>V: fill recorded on chain B
    V->>O: evidence that the fill happened (message, proof or unchallenged claim)
    O->>S: release 100 USDC to solver (on A, or another chain)
    Note over U,O: if no fill before the deadline, the lock returns to the user
```

The EthSystems pattern write-up lists the same six steps: sign, lock, solvers index, chosen solver executes, oracle confirms, settlement releases or refunds ([EthSystems](https://ethsystems.org/patterns/pattern-oif/)). The user is done after step 3, which is why fills take seconds: UMA reports that for Across "Most users receive their funds in under 3 seconds" ([UMA, May 2025](https://blog.uma.xyz/articles/case-study-how-uma-secures-across-protocol)), and solver-filled OIF orders "complete in 10 to 60 seconds" under good conditions ([Crypto Briefing, May 2026](https://cryptobriefing.com/open-intents-framework-cross-chain-adoption/)).

### Locking the Input, Escrow vs Resource Locks

| | Per-order escrow | Resource lock (The Compact) |
|---|---|---|
| When funds move | User deposits into a settler per order | User deposits once; many orders draw on the same lock |
| Order of events | Open, then fill | Can be fill-first: solver fills, then claims against the lock |
| Who prevents double spend | The escrow contract itself | An **allocator** co-signs so locks don't overlap beyond the deposit |
| Who decides the claim | The settler plus oracle | An **arbiter** checks conditions and processes claims |
| User's escape | Refund after expiry | **Forced withdrawal** after the lock's reset period |

The Compact defines a lock by its token, allocator, scope (one chain or multichain) and reset period; sponsors trust allocators not to censor and arbiters to process only valid claims, but "sponsors retain the ability to force-withdraw funds if allocators are compromised" ([Uniswap docs](https://developers.uniswap.org/docs/protocols/the-compact/overview); [Uniswap blog](https://blog.uniswap.org/the-compact-v1)). LI.FI's OIF-based settlers support both: `InputSettlerEscrow.sol` and `InputSettlerCompact.sol` ([LI.FI docs](https://docs.li.fi/lifi-intents/architecture/overview.md)).

The point of resource locks is the original ERC-7683's weakness: its interface "was designed for intent protocols that escrow user funds per order", while in resource-lock ("fill-first") protocols "there's no need to 'open' the order" before a filler can safely fill it ([Magicians](https://ethereum-magicians.org/t/erc-7683-redux-programmable-fillers/27674)). With a lock already in place, a solver can fill the instant it sees a signed order, with no origin transaction to wait for.

### Proving the Fill, Three Ways

| Approach | How the origin learns of the fill | Latency to repay solver | Who you trust | Example |
|---|---|---|---|---|
| **Optimistic claim** | A proposer posts a batch of fills; anyone can dispute within a window | The window (about 1 to 2 hours) | At least one honest watcher plus the dispute oracle (see [[Optimistic Oracles and Challenge Windows]]) | Across with UMA |
| **Message oracle** | A cross-chain messaging protocol relays "fill payload valid" | Seconds to minutes, per the oracle | The messaging protocol's validators or proofs | OIF with Hyperlane; LI.FI with Polymer, Wormhole, CCIP, Axelar |
| **Settlement chain** | An oracle attests deposit and fill to a dedicated chain where balances accrue | Real-time accrual, batched withdrawal | The oracle and the settlement chain's operators | Relay |
| **Voucher (atomic swap)** | No proof: one signature both claims on A and releases on B | About one block per chain | Disputes go to L1; reorgs remain | EIL |

The message-oracle path is where [[Cross-Chain Bridge Security|bridge security]] re-enters: an intent system is exactly as safe as the oracle that tells the origin a fill happened. LI.FI's docs note that internal oracle messaging "is not standardized" across these options ([LI.FI docs](https://docs.li.fi/lifi-intents/architecture/overview.md)). Relay settles on its own chain: "Solvers cheaply settle thousands of orders in real-time, accrue a balance, and then claim in a batch with one efficient proof" ([Relay docs](https://docs.relay.link/references/protocol)). A [[Succinct Light Clients|light-client proof]] is the trust-minimized version of the oracle row.

### Across, Optimistic Bundles

Across is the clearest working example of the optimistic row ([Across docs](https://docs.across.to/user-docs/how-across-works/overview); [UMA case study](https://blog.uma.xyz/articles/case-study-how-uma-secures-across-protocol)):

- **SpokePools** on each chain take deposits. "Relayers give out short-term token loans to Users in exchange for fees."
- **The HubPool**, "a single liquidity pool on Ethereum Mainnet", holds LP capital and executes repayments.
- **The dataworker** (run by Risk Labs) scans all SpokePools "Periodically (e.g., every hour)" and builds a **root bundle**: block ranges per chain plus Merkle roots for pool rebalancing, relayer refunds and slow relays. Each bundle starts at the previous one's end block plus one.
- **Optimistic acceptance.** The bundle is posted to the HubPool with a bond; "A short challenge window opens (typically one hour for Across)"; undisputed bundles are "optimistically considered valid". Only a dispute goes to UMA, which "penalizes incorrect assertions by slashing the proposer's bond" after a token-holder vote (the DVM; see [[Optimistic Oracles and Challenge Windows#The DVM Vote|the DVM vote]]). Across's 2023 post said disputes were rare, "only five raised over a quarterly period".
- **Repayment anywhere.** "Relayers have the option to request repayment on any chain", because the LP pool absorbs the imbalance; pools are later rebalanced through canonical bridges.

The challenge window is stated differently by source: 120 minutes in Across's 2023 post, "typically one hour" in UMA's 2025 case study, and the February 2026 paper measured Across refunds at a median of more than two hours, describing a "2-hour fraud-proof window" ([Augusto et al.](https://arxiv.org/pdf/2602.17805)). Repayment includes waiting for the next hourly bundle as well as the window, which likely explains why measured delays exceed either figure (my reading). Across's own forum shows the window moving from 120 to 90 to 60 minutes; how it was chosen, and what it costs relayers in float, is in [[Optimistic Oracles and Challenge Windows#Across, Hourly Root Bundles|Optimistic Oracles and Challenge Windows]].

The amortization is the point: one bundle repays many fills, so the destination-side cost per transfer stays small. The cost is that relayers carry every fill for the whole repayment delay.

### ERC-7683, Then and Now

| | Original (2024) | Redux (2026 draft) |
|---|---|---|
| What is standardized | An order struct (`CrossChainOrder`: settlement contract, swapper, nonce, origin chain, deadlines, `orderData`) and settler functions (`initiate`/`open`, `openFor`, `fill`, `resolve`) | Only a **resolver**: `IResolver.resolve(bytes payload)` returns a `ResolvedOrder` |
| Order data | Key fields in opaque `orderData`, so orders were "only superficially standardized" | Opaque payload, but the resolver turns it into common **steps**, **variables**, **payments** and **assumptions** |
| Profit estimate | `maxSpent`/`minReceived` give a lower bound | Amounts can be formulas over queries, so solvers can compute exact profit |
| Escrow | Assumed per-order escrow | Not prescribed: "does not require protocols to use a common escrow, settlement contract, or fill function" |
| Solver integration | Per-protocol code | "Programmable fillers" that support any protocol whose resolver they whitelist |

Sources: [Pai's announcement](https://hackmd.io/@nicholaspai/rJGj5aMaT); [Redux thread](https://ethereum-magicians.org/t/erc-7683-redux-programmable-fillers/27674); [current draft](https://eips.ethereum.org/EIPS/eip-7683).

In the redesign a step is a `Call` with a target, selector, arguments and attributes (`NeedsStep`, `NeedsVariable`, `SpendsERC20`, `SpendsGas`, `RevertPolicy`, `TimingBounds`); hard dependencies must be acyclic. Variables include where the solver wants to be paid, `Query` (an `eth_call` result) and `Witness` (a value obtained through an off-chain procedure). The resolver "MUST guarantee that an order may only abort as explicitly specified in revert policies", and anything it can't check becomes a named **assumption** that solvers must validate, for example against a whitelist. frangio later said assumptions "will remain without onchain enforcement" by design ([thread, May 13, 2026](https://ethereum-magicians.org/t/erc-7683-redux-programmable-fillers/27674)).

The trust shift is explicit: "Publishing the resolver onchain is useful because the resolver is the point of trust", and the standard "does not standardize or guarantee the security of the protocol that ultimately settles the order" ([EIP-7683](https://eips.ethereum.org/EIPS/eip-7683)). In database terms the resolver is a query planner the executor must trust: the solver runs a plan it didn't write.

### The Open Intents Framework

The OIF is shared code rather than a protocol with its own token: "There's no governance token, no protocol fee extraction, no vendor lock-in" ([Crypto Briefing](https://cryptobriefing.com/open-intents-framework-cross-chain-adoption/)). At launch it had three parts ([Hyperlane, Mar 3, 2025](https://www.hyperlane.xyz/post/the-open-intents-framework-unifying-ethereums-fragmented-ecosystem)):

- **Contracts** around `Base7683`, with a default limit-order swap settled through Hyperlane's ISM, extensible with custom settlement.
- **An open-source TypeScript solver** handling indexing, submission and rebalancing.
- **A UI template.**

The audited contracts (OpenZeppelin, Sep 22 to Oct 3, 2025) are `InputSettlerEscrow`, `InputSettlerCompact`, `OutputSettlerSimple`, and a base input oracle plus a Hyperlane oracle. The one Medium finding shows a real design edge: in a multi-output order the first output's filler is "treated as the order owner", enabling denial of service and Dutch-auction manipulation. The team kept the open design and documented the risk, advising users to avoid orders whose non-first outputs have variable amounts ([OpenZeppelin](https://www.openzeppelin.com/news/oif-contracts-diff-audit)).

### CoW Swap, Batch Auctions and Bonded Solvers

CoW Protocol is the main single-chain intent system, and its cross-chain swaps sit on top of it ([competition rules](https://docs.cow.fi/cow-protocol/reference/core/auctions/competition-rules)):

- **Batch auction.** Solvers submit solutions for a batch of orders. Each has a **score** that roughly approximates the surplus it creates. Winners come from a **Fair Combinatorial Auction** (CIP-67): find the best bid per directed token pair, drop batched bids that score below those references on any pair, then pick winners by descending score without overlapping pairs.
- **Uniform prices.** "all orders trading the same tokens in the same direction must receive the same price", which removes ordering games inside a batch (see [[Fair Ordering]]).
- **Enforcement in three layers:** a smart-contract limit-price check (and a solver whitelist), off-chain protocol rules (a winner must settle what it bid, within 1 block on mainnet), and governance rules (no reward inflation, no harmful buffer use) where "systematic violation of these rules may lead to penalizing or slashing".
- **Bonds.** A solver needs a bonding pool of \$500,000 in stablecoins plus 1,500,000 COW, or a reduced pool starting at \$50,000 plus 500,000 COW ([bonding pools](https://docs.cow.fi/cow-protocol/reference/core/auctions/bonding-pools)). That is the deposit backing the social slashing, the same idea as [[Restaking and Shared Security|stake backing a service]] but adjudicated by a DAO.
- **Rewards** are paid through a second-price auction.

Cross-chain is two transactions, not one: the swap pays an intermediate token to the user's account proxy, a post-hook deposits it into a bridge in the same source transaction, and "The bridge step will only start after a successful swap" ([CoW docs](https://docs.cow.fi/cow-protocol/tutorials/cow-swap/swap-and-bridge)). Bungee was the launch bridge and Across was added in March 2026 ([CoW DAO](https://cow.fi/learn/cow-dao-unveils-seamless-cross-chain-swaps)). If the swap fills but the bridge fails, funds wait in the proxy for the user to recover: outcome atomicity holds per leg, not across both.

### EIL, Atomic Swaps Inside the Wallet

EIL's critique of intents is that "Cross-L2 interop still resembles a CEX model", with solvers and relayers in the middle; it wants users to "initiate and settle cross-L2 actions directly from their wallets, not through relayers or solvers" ([EF blog](https://blog.ethereum.org/2025/11/18/eil)). The mechanics, from the ethresear.ch proposal ([EIL proposal](https://ethresear.ch/t/eil-trust-minimized-cross-l2-interop/23437/1)):

- **One signature.** The wallet builds one [[Account Abstraction and Smart Accounts|ERC-4337]] UserOp per chain and signs a Merkle root over all of them (worked example in [[Account Abstraction and Smart Accounts#One Signature for Many Chains|One Signature for Many Chains]]); each chain checks its UserOp, a Merkle branch and the root signature.
- **XLPs.** Cross-chain liquidity providers deposit funds in a `CrossChainPaymaster` on each chain and stake on L1 in `L1CrossChainStakeManager`. Unstaking takes 8 days, "longer than the max L2 finality time".
- **Vouchers.** Alice locks funds on chain A and requests a voucher for chain B, listing acceptable XLPs and a fee schedule. An XLP claims Alice's chain-A funds by signing a voucher; the same signature releases the XLP's chain-B funds to her, so the exchange is an atomic swap. Chain-A funds stay locked for about one hour as a dispute window. Alice attaches the voucher to her chain-B UserOp; the paymaster checks it, pays gas and delivers the funds.
- **Fees** run as a reverse Dutch auction: a starting fee, a maximum and an increase per second; the first XLP to deliver wins.
- **Disputes go to L1.** If an XLP's voucher can't be honoured, the destination proves insolvency and messages L1, and the source freezes the disputed funds for up to 8 days. The stake is "O(1) for each network, not O(liquidity)": it pays whoever reports disputes and provides alternative vouchers, not user losses.

The difference from intents is who executes: in EIL the user's own account makes every call, so there is no "mid-state" where the user depends on a solver. The difference from bridges is that "EIL is not a crosschain messaging protocol": no contract-to-contract calls across chains. The proposal's own framing: "Currently we can't trustlessly implement fast messaging so the next best thing is Atomic Swaps." It targets small to medium transfers; large ones should use canonical bridges.

### Solver Capital and Reorg Risk, Worked

**Capital.** A solver repaid after delay $W$ while filling at rate $\lambda$ (dollars per hour) has, on average, this much money in flight, by Little's law (see [[Queueing Theory for Systems]]):

$$
L = \lambda \, W
$$

*In plain English:* the float a solver must fund equals its fill rate times how long it waits for repayment. **Example:** a relayer filling \$2 million an hour on a route repaid by an optimistic bundle after about 2 hours carries about \$4 million. On a system with roughly 1,000-second refunds (the median the 2026 paper measured for Mayan Swift and deBridge), the same flow needs about \$0.56 million. Shorter verification is cheaper capital, which is why repayment delay shows up directly in fees and in who can afford to be a solver.

**Liquidity exhaustion.** That float is also an attack surface. Augusto et al. (data June 1 to November 1, 2025; 3.5 million intents, more than \$9.24 billion across Mayan Swift, Across and deBridge) show an attacker can submit large intents to drain solvers' destination inventory so later users go unserved until refunds arrive ([arXiv 2602.17805](https://arxiv.org/pdf/2602.17805)). With a 1,000-second window, deBridge had 210 attack instances with mean net profit \$286.14, 80.5% of them profitable; Across, with its longer window, showed no profitable configurations, and its median attack cost (\$2.8k) was higher than deBridge's (\$239). Targeting solver participation patterns cut costs by up to 90.5%. The strongest defense the authors find is thin solver margins, which also discourages solvers.

**Reorgs.** A solver that fills against a deposit in an origin block that is later reorged out has paid real money for a deposit that no longer exists. Relay's docs put the trade directly: "Solvers fill orders before origin chain finality, taking on minimal confirmation risk for recent blocks" ([Relay](https://docs.relay.link/references/protocol)). A rough expected cost per fill:

$$
\mathbb{E}[\text{loss}] \approx p_{\text{reorg}}(k) \cdot V
$$

where $p_{\text{reorg}}(k)$ is the chance a deposit $k$ blocks deep disappears and $V$ is the fill size. *In plain English:* waiting more blocks shrinks the risk but adds latency, and a solver charges for whichever it picks. **Example:** if a solver judges a 1-block-deep deposit has a 1-in-100,000 chance of vanishing (an illustrative figure, not a measurement), a \$50,000 fill carries about \$0.50 of expected loss, small against its fee; a \$10 million fill carries \$100 and starts to justify waiting. The EF put full L1 finality at 13 to 19 minutes in August 2025, which is why its [[Fast Confirmation Rules|fast confirmation rule]] (15 to 30 seconds, with provable safety under stated adversary models) matters for intents ([Protocol Update 003](https://blog.ethereum.org/2025/08/29/protocol-update-003)). EIL has the same exposure: yoavw's answer in the thread is that "An XLP takes the same risk as intent solvers do" and should apply solvers' strategies for high-value intents, such as resubmitting UserOps or waiting more blocks, while MicahZoltu warned that paying out before finality can reward reorgs ([ethresear.ch](https://ethresear.ch/t/eil-trust-minimized-cross-l2-interop/23437/1)). Rollups that reorg with L1 pass L1's risk through (see [[Synchronous Composability Across Rollups#The Three Ingredients|reorg willingness]]).

### The Designs Side by Side

| System | Input lock | Fill evidence | Solver choice | Solver repaid after | Status (Dec 2026) |
|---|---|---|---|---|---|
| Across | SpokePool deposit | Optimistic bundle, UMA on dispute | Fastest relayer | Next bundle plus 1 to 2 h window | Production |
| OIF reference | Escrow or The Compact | Message oracle (Hyperlane default) | Open, configurable | Oracle latency | Production contracts, audited |
| LI.FI Intents | Escrow or The Compact | Polymer, Wormhole, CCIP, Axelar oracles | First output filler is canonical | Oracle latency | Production |
| Relay | Plain transfer | Oracle attests to Relay Chain | Relay's solvers | Real-time accrual, batched claim | Production |
| CoW cross-chain | CoW order, then bridge deposit | CoW settlement, then bridge's own | Fair combinatorial batch auction | Bridge's repayment | Production; two legs |
| EIL | Lock on source chain | Voucher signature; L1 disputes | Reverse Dutch auction among XLPs | About 1 h dispute window | SDK on testnets |

## ***Where It Is Now***

---

*As of December 19, 2026, intents carry most fast cross-chain transfers, the standard is mid-rewrite, and the measured markets are concentrated. EIL is still a proposal with an SDK, and synchronous alternatives are only reaching devnets.*

- **ERC-7683** is a Draft; the current text is the resolver redesign (authors Giordano, Toda, Rice, Pai, Lindgren, Gretzke, Cashwell; requires ERC-7930 interoperable addresses), and the earlier `open`/`openFor`/`fill` design is kept only in a "Previous Draft" section ([EIP page](https://eips.ethereum.org/EIPS/eip-7683)). Replies since May raise privacy-pool "stateful intents" that need typed rollback rather than refunds ([thread](https://ethereum-magicians.org/t/erc-7683-redux-programmable-fillers/27674)).
- **OIF.** The EF says it "reached production" in 2025, and its 2026 UX track builds "on the foundation laid by the Open Intents Framework", led by Barnabé Monnot and Matt Garnett ([EF, Feb 18, 2026](https://blog.ethereum.org/en/2026/02/18/protocol-priorities-update-2026)). Crypto Briefing (May 2026) counts 30+ supporting teams but names only Sepolia and Optimism Sepolia deployments, so how much mainnet volume flows through OIF contracts is not public in what I read.
- **CoW Swap.** Bitquery counted at least \$23.3 billion settled across five chains from Jan 1 to Sep 14, 2026 (\$21.5 billion on Ethereum), 32 solver addresses winning on Ethereum in early September, top-5 win shares of 46.6% on Ethereum and 66 to 77% on Base, Arbitrum and BNB, and 51.6% of 2026's 36.8 million COW in solver rewards going to one solver ([Bitquery, Sep 15, 2026](https://bitquery.io/investigations/cow-swap-solver-auctions)). These are Bitquery's own on-chain counts and lower bounds.
- **Reward design moves concentration.** After CIP-74 (Dec 8, 2025) tied the solver-reward cap to protocol revenue, volume-weighted HHI rose from 0.176 to 0.241 and the top solver's share from 0.296 to 0.395, mostly from one incumbent; the effect grows with order size, while the active solver count stayed about 22 and average price improvement didn't measurably change ([Zhang, arXiv 2607.21955](https://arxiv.org/html/2607.21955v1), single-author preprint).
- **Cross-chain concentration.** In June to November 2025 data, one deBridge solver did 94% of fills, and Across's top solver 24% ([Augusto et al.](https://arxiv.org/pdf/2602.17805)).
- **Contract bugs.** IntentFuzz checks six on-chain invariants (access control, fill and deposit replay, origin and destination chain binding, deadline) and found 22 confirmed violations in real deployments across 24 protocol and chain pairs, mostly deposit replay and deposits accepted after their deadline; Across SpokePool's flagged cases were judged "a documented protocol choice" ([arXiv 2609.13004](https://arxiv.org/pdf/2609.13004)).
- **EIL.** The `@eil-protocol/sdk` 0.1.2 was exercised on Arbitrum Sepolia and OP Sepolia in a 2026 paper that hit an ERC-4337 compatibility problem (paymaster data changing after signing) ([arXiv 2607.05914](https://arxiv.org/html/2607.05914v1)). In the proposal thread yoavw said (Nov 22, 2025) that EIL will move to EIP-7701 native account abstraction. I found no mainnet launch. The thread's latest open questions (May and Nov 2026) are a rug-pull that sandwiches `proveInsolvency` and whether bundler-run XLPs concentrate fulfilment.
- **Next to intents.** Optimism's asynchronous Superchain interop is planned for OP Mainnet and Unichain on Jan 11, 2027, and the Ethereum Economic Zone has shown one atomic L1-to-L2 mainnet transaction (see [[Synchronous Composability Across Rollups#Where It Is Now|Synchronous Composability]]). Muroch expects intents to keep L2-to-L1 bridging "until real-time ZK proving is widespread enough".

## ***Trade-offs & Open Problems***

---

*Intents buy latency with credit and trust. The open questions are who verifies fills, who can afford to be a solver, how much order flow solvers see, and what happens to users when the solver market thins out.*

| Choice | Buys | Costs |
|---|---|---|
| Optimistic verification | Cheap, batched repayment | Long capital lock; needs watchers and a dispute oracle |
| Message-oracle verification | Fast repayment | The oracle is a bridge with all of a bridge's risks |
| Resource locks | Fill-first, reusable deposits | Allocator and arbiter trust; forced-withdrawal delay |
| Batch auctions | Uniform prices, competition per pair | Latency of a batch; bonds keep entry costly |
| Wallet-executed vouchers (EIL) | No solver mid-state, user keeps control | Smart-account and wallet support; transfers only, no calls |
| Fill before origin finality | Seconds for users | Reorg risk priced into fees |

- **The oracle is the bridge.** Intents don't remove bridge risk; they confine it to the repayment path, where only solvers are exposed. If the oracle fails, solvers stop filling and users fall back to refunds. EthSystems rates the pattern's security medium "while cross-chain atomicity depends on external settlement and oracle assumptions", rising to high once settlement atomicity and oracle integrity are hardened ([EthSystems](https://ethsystems.org/patterns/pattern-oif/)). See [[Cross-Chain Bridge Security]].
- **Capital concentrates.** Float grows with volume times repayment delay, bonds can be large (\$500,000 plus COW on CoW), and inventory-rich solvers win large orders. Every measurement above shows one solver dominating somewhere. This is the same dynamic as builder concentration (see [[Enshrined Proposer-Builder Separation]] and the planned [[Blockspace Auctions and Builder Markets]]).
- **Order-flow visibility.** "intents are visible to solvers by default", so user-facing deployments need encrypted or committed intents and sealed-bid auctions ([EthSystems](https://ethsystems.org/patterns/pattern-oif/)); EIL's privacy goal is not revealing intentions to solvers at all. See [[Fair Ordering]].
- **Liveness under stress.** Draining solver inventory makes a route unavailable without stealing anything; rate limits and dynamic fees help at the cost of service ([Augusto et al.](https://arxiv.org/pdf/2602.17805)).
- **Resolvers move trust, not remove it.** A solver whitelists resolvers and must check each named assumption; a buggy or malicious resolver can make an order unprofitable or unsafe to fill. Standardizing the interface makes solvers portable, not safe.
- **Settlement-layer bugs.** IntentFuzz's split matters: some invariants can be enforced on-chain, but mismatches "delegated to the off-chain settlement layer" go uncaught "if that settlement layer is itself compromised or buggy".
- **Expressiveness.** Intents are good for transfers and swaps and bad for anything that reads another chain's state mid-execution; Muroch also notes solvers "focus, mainly, on larger chains and tokens", so long-tail routes stay thin.
- **Reorg incentives.** Paying out before finality can reward an origin-chain reorg. Faster L1 confirmation (15 to 30 s targeted) shrinks the window; rollups that reorg with L1 for synchronous composability make the solver's risk L1's risk.
- **Multi-leg failure.** Systems built as a swap then a bridge (CoW) are atomic per leg; a failed second leg leaves funds parked for manual recovery.

## ***Resources***

---

*Standards and EF material first, then each system's own docs, then the 2026 measurement papers.*

**Standards and the EF**
- [ERC-7683: Cross Chain Intents](https://eips.ethereum.org/EIPS/eip-7683) (current resolver draft); [Announcing ERC7683](https://hackmd.io/@nicholaspai/rJGj5aMaT), Nick Pai, 2024; [ERC-7683 Redux: Programmable Fillers](https://ethereum-magicians.org/t/erc-7683-redux-programmable-fillers/27674), frangio, Feb 2026.
- [EIL: trust-minimized cross-L2 interop](https://ethresear.ch/t/eil-trust-minimized-cross-l2-interop/23437/1), EF Account and Chain Abstraction team (replies by yoavw), Nov 2025; [EF blog on EIL](https://blog.ethereum.org/2025/11/18/eil).
- EF: [Protocol Update 003](https://blog.ethereum.org/2025/08/29/protocol-update-003), Aug 2025; [Protocol Priorities Update for 2026](https://blog.ethereum.org/en/2026/02/18/protocol-priorities-update-2026).
- [Synchronous composability vs intents](https://ethresear.ch/t/synchronous-composability-vs-intents-two-paths-to-ethereum-wide-interop/23426), Muroch, Nov 2025.

**Open Intents Framework and resource locks**
- [Hyperlane on the OIF](https://www.hyperlane.xyz/post/the-open-intents-framework-unifying-ethereums-fragmented-ecosystem), Mar 2025; [The Block on the launch](https://www.theblock.co/post/342194/ethereum-foundation-collaborates-on-new-framework-to-standardize-buzzy-intents-transactions), Feb 2025; [Crypto Briefing](https://cryptobriefing.com/open-intents-framework-cross-chain-adoption/), May 2026.
- [OpenZeppelin OIF contracts diff audit](https://www.openzeppelin.com/news/oif-contracts-diff-audit), Dec 2025.
- [LI.FI Intents architecture](https://docs.li.fi/lifi-intents/architecture/overview.md); [EthSystems OIF pattern](https://ethsystems.org/patterns/pattern-oif/).
- [The Compact overview](https://developers.uniswap.org/docs/protocols/the-compact/overview); [The Compact v1](https://blog.uniswap.org/the-compact-v1), Uniswap Labs, Sep 2025.

**Systems**
- Across: [how Across works](https://docs.across.to/user-docs/how-across-works/overview); [optimistic verification post](https://across.to/blog/The-Intents-bridge-How-Across-uses-optimistic-verification-to-lower-costs), Nov 2023; [UMA case study](https://blog.uma.xyz/articles/case-study-how-uma-secures-across-protocol), May 2025.
- [Relay protocol](https://docs.relay.link/references/protocol).
- CoW: [competition rules](https://docs.cow.fi/cow-protocol/reference/core/auctions/competition-rules), [bonding pools](https://docs.cow.fi/cow-protocol/reference/core/auctions/bonding-pools), [cross-chain swaps](https://docs.cow.fi/cow-protocol/tutorials/cow-swap/swap-and-bridge), [launch post](https://cow.fi/learn/cow-dao-unveils-seamless-cross-chain-swaps).

**Measurements**
- [Exploiting Liquidity Exhaustion Attacks in Intent-Based Cross-Chain Bridges](https://arxiv.org/pdf/2602.17805), Augusto, Vasconcelos, Ferreira Torres, Correia, 2026.
- [IntentFuzz](https://arxiv.org/pdf/2609.13004), same authors, 2026.
- [Incentives and Market Structure in Intent-Based Exchanges](https://arxiv.org/html/2607.21955v1), Zhang, 2026.
- [CoW Swap solver auctions](https://bitquery.io/investigations/cow-swap-solver-auctions), Bitquery, Sep 2026.
- [Reproducible Validation of Voucher-Based L2 Interoperability](https://arxiv.org/html/2607.05914v1), Lee, Huang, Tsai, 2026.

## ***Related Notes***

---

*The synchronous alternative and the sequencing notes beside this one, the transaction and idempotency theory underneath, and the market-structure notes that explain why solvers concentrate.*

- [[Synchronous Composability Across Rollups]] — the other path: one transaction across chains, at the cost of realtime proving.
- [[Optimistic Oracles and Challenge Windows]] — UMA's oracle and DVM behind Across's bundles, and how challenge windows are sized.
- [[Account Abstraction and Smart Accounts]] — ERC-4337 UserOps, paymasters and EIP-7702, which EIL is built on.
- [[Bundler and Paymaster Markets]] — who runs the bundlers and paymasters that EIL's XLPs and `CrossChainPaymaster` sit beside.
- [[Shared Sequencers]] — coordinated inclusion across rollups, which intents avoid needing.
- [[Distributed Transactions]] — atomic commit, and why intents settle for escrow plus optimistic checks instead.
- [[Idempotency and Exactly-Once Effects]] — fill and deposit replay prevention.
- [[Queueing Theory for Systems]] — Little's law behind solver float.
- [[Succinct Light Clients]] — trust-minimized evidence that a fill happened.
- [[Restaking and Shared Security]] — stake backing a service, as solver bonds and XLP stakes do.
- [[Fair Ordering]] — batch auctions, uniform prices and order-flow privacy.
- [[Enshrined Proposer-Builder Separation]] — another market where order flow and capital concentrate.
- [[Based Preconfirmations and Proposer Lookahead]] — fast promises before finality, with the same reorg question.
- [[Proof-of-Stake Consensus]] — slots, reorgs and finality that set solvers' confirmation risk.
- [[Fast Confirmation Rules]] — vote-based L1 confirmation in about a slot, live on Gnosis's bridges since Oct 2026.
- [[Human-Readable Names and Homoglyph Attacks]] — ERC-7828 names (`alice.eth@base`) that wrap the ERC-7930 addresses intents use, and the ENS risks they carry.
- [[Private Order Flow and Protected Transactions]] — order-flow auctions (MEV Blocker, MEV-Share) that hide swaps and pay users back, the RPC cousin of solver auctions.
- [[Blockspace Auctions and Builder Markets]] — the block auction, which concentrates for similar reasons: private flow and a gap to the runner-up.
- Planned: [[Cross-Chain Bridge Security]].
- [[Rollup Escape Hatches and Forced Inclusion]] — the slow way out when solvers and the sequencer are both gone.
