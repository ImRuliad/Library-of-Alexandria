---
aliases:
  - Bundler Market
  - Paymaster Market
  - ERC-4337 Shared Mempool
  - Gas Sponsorship
  - Verifying Paymaster
  - Canonical Paymaster
tags:
  - distributed-systems
  - infrastructure
  - blockchain
  - ethereum
  - mempool
  - market-structure
  - censorship-resistance
  - admission-control
status: complete
sources:
  - https://www.bundlebear.com/erc4337-bundlers/all
  - https://www.bundlebear.com/erc4337-paymasters/all
  - https://www.bundlebear.com/research/polygon-mev
  - https://www.zerodev.app/blogs/erc-4337-final-not-finished
  - https://eips.ethereum.org/EIPS/eip-4337
  - https://eips.ethereum.org/EIPS/eip-7562
  - https://eips.ethereum.org/EIPS/eip-8141
  - https://docs.erc4337.io/bundlers/censorship-resistance.html
  - https://docs.erc4337.io/bundlers/userop-mempool-overview.html
  - https://erc4337.substack.com/p/erc-4337-mempool-stages-a-framework
  - https://notes.ethereum.org/@yoav/unified-erc-4337-mempool
  - https://etherspot.io/blog/erc-4337-shared-mempool-official-launch-on-ethereum-mainnet-arbitrum-and-optimism/
  - https://ethresear.ch/t/embedded-fee-markets-and-erc-4337-part-2/20384
  - https://www.fastlane.xyz/blog/on-4337-intents-and-mev
  - https://osec.io/blog/paymasters-evm
  - https://www.pimlico.io/pricing
  - https://alchemy.com/docs/reference/gas-manager-coverage-api-pricing
  - https://www.alchemy.com/blog/world-pbh-mainnet
  - https://worldcoin.github.io/world-chain/print.html
  - https://arxiv.org/html/2605.05774
  - https://etherspot.io/blog/wallet-led-privacy-paymasters-emerge-gasliteaa-eip-8141-tightens-frame-transaction-design-privacy-path-for-frame-transactions-ethgas-etherfi-3b-blockspace-deal/
  - https://ethereum.org/roadmap/hegota/
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Who Does What, and Who Pays Whom|Who Does What, and Who Pays Whom]]
    - [[#What a Bundle Costs|What a Bundle Costs]]
    - [[#Three Kinds of Paymaster|Three Kinds of Paymaster]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Bundler Race and Frontrunning|The Bundler Race and Frontrunning]]
    - [[#The Shared Mempool as a Censorship Fix|The Shared Mempool as a Censorship Fix]]
    - [[#Who Actually Bundles, Measured|Who Actually Bundles, Measured]]
    - [[#How Paymasters Make Money|How Paymasters Make Money]]
    - [[#The Shift to Operator-Paid Bundles|The Shift to Operator-Paid Bundles]]
    - [[#How Paymasters Get Drained|How Paymasters Get Drained]]
    - [[#The Signer as a Gatekeeper|The Signer as a Gatekeeper]]
    - [[#EIP-8141 and Canonical Paymasters|EIP-8141 and Canonical Paymasters]]
    - [[#The Markets Side by Side|The Markets Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*ERC-4337 was designed so that anyone could run a bundler and any app could run a paymaster, and the network would stay censorship-resistant because no single operator decides inclusion. In practice inclusion and sponsorship are concentrated in a few infrastructure companies, most operations are sponsored, and the money is made off-chain in API fees rather than on-chain in gas spreads.*

- **The roles.** A **bundler** takes UserOperations from users and wraps them in ordinary transactions to the EntryPoint contract; a **paymaster** agrees to pay the gas. The mechanics live in [[Account Abstraction and Smart Accounts]]; this note is about the market: who runs these roles, how they get paid, how they fail, and what native account abstraction changes.
- **Concentration (BundleBear all-time table, read Dec 19, 2026).** Alchemy bundled about 57.7% of 1.41 billion UserOps, Pimlico 11.6% and Coinbase 9.1%; 16.4% came from unlabelled bundlers ([BundleBear](https://www.bundlebear.com/erc4337-bundlers/all); shares are my arithmetic from its totals). On the paymaster side, Alchemy served about 61.5% of 1.07 billion paymaster-backed UserOps but only about 14.6% of the gas spend, because its volume is cheap World Chain traffic ([BundleBear](https://www.bundlebear.com/erc4337-paymasters/all)).
- **Sponsorship is the default.** Sponsored UserOps were roughly 90 to 99% of monthly volume in the year to mid-2026, and the share passing through paymaster contracts fell from about 97% toward one-third as operators started paying for whole bundles themselves ([ZeroDev, Aug 2026](https://www.zerodev.app/blogs/erc-4337-final-not-finished)).
- **The shared mempool exists but is young.** It went live on Ethereum, Arbitrum and Optimism on Nov 12, 2024 with "training wheels", and the ERC-4337 docs describe the ecosystem as moving from a permissioned Stage 1 to Stage 2 ([ERC-4337 docs](https://docs.erc4337.io/bundlers/censorship-resistance.html)).
- **Paymasters get drained when they settle after execution.** OtterSec's Dec 2025 rule: collect payment in validation, and price the 10% unused-gas penalty into the prefund ([OtterSec](https://osec.io/blog/paymasters-evm)).
- **EIP-8141 rewrites the market.** Frame transactions relay through the ordinary mempool, so the public path needs no bundler; only **canonical** paymasters (published bytecode templates) can back many pending transactions, while any other paymaster may back one ([EIP-8141](https://eips.ethereum.org/EIPS/eip-8141)). Hegotá, which carries it, is "In planning" for 2027 ([ethereum.org](https://ethereum.org/roadmap/hegota/)).

## ***The Problem***

---

*Account abstraction moved two jobs off the protocol and onto service providers: deciding which user operations get on chain, and paying for them. Whoever does those jobs holds the same power as a block producer or a payment processor, so how many of them there are, and how they are paid, decides whether the system is censorship-resistant and whether it stays up.*

On plain Ethereum a user signs a transaction, any node relays it, and any block producer can include it. Liveness depends on there being many producers, and [[Enshrined Proposer-Builder Separation|builders]] and relays already concentrate that.

ERC-4337 adds a layer in front. A UserOperation is not a transaction; it reaches the chain only if some bundler chooses to wrap it, and, for about nine in ten operations, only if some paymaster agrees to pay ([ZeroDev](https://www.zerodev.app/blogs/erc-4337-final-not-finished)). The ERC's own framing is that it should be "as decentralized as the block production of the underlying chain" ([unified mempool notes](https://notes.ethereum.org/@yoav/unified-erc-4337-mempool)). Three things get in the way:

1. **Private queues.** If each bundler keeps its own queue, a user who sends to one endpoint depends on that operator alone. Before late 2024 most bundlers used "private, isolated queues" ([ERC-4337 docs](https://docs.erc4337.io/bundlers/censorship-resistance.html)).
2. **Thin margins and races.** A bundler earns the gap between what operations pay and what the bundle costs. If its bundle is public, anyone can copy a profitable operation and include it first, leaving the original bundler with a reverted, paid-for transaction ([BundleBear research](https://www.bundlebear.com/research/polygon-mev)).
3. **Sponsorship as a gate.** A paymaster that approves operations through an off-chain signing server can refuse anyone, and if it sets its own rules badly it can be drained by the very bundlers it pays.

The engineering question is how to keep inclusion and payment open to many independent operators when each operator must simulate untrusted code, front gas money and accept the risk of not being repaid. It is [[Database Admission Control|admission control]] and [[Rate Limiting|rate limiting]] at the network level, with a market wrapped around it.

## ***Foundations***

---

*Three ideas carry the rest: the money flows between five parties, a bundle has a fixed cost that is shared across its operations, and paymasters differ mainly in where the decision to pay is made.*

### Who Does What, and Who Pays Whom

| Party | Job | Paid by | Risk it carries |
|---|---|---|---|
| **User / wallet** | Signs a UserOperation | Pays fees, or nothing if sponsored | Censorship, delay |
| **Bundler** | Simulates, batches, sends `handleOps` | EntryPoint refunds it from the account or paymaster deposit, then off-chain API fees | Reverted bundles it paid gas for |
| **Paymaster** | Agrees in validation to pay gas | The app (off-chain invoice) or the user (ERC-20 tokens) | Paying for operations it can't recover |
| **App** | Wants its users not to see gas | Pays the paymaster service | Abuse of its sponsorship budget |
| **Builder / sequencer** | Includes the bundle transaction | Priority fees | Nothing new |

The EntryPoint is the settlement layer between them: it runs every validation first, then every execution, and pays the collected fees to the bundler's beneficiary address ([ERC-4337](https://eips.ethereum.org/EIPS/eip-4337)). A paymaster keeps an ETH **deposit** in the EntryPoint, and every sponsored operation is paid from it, whether or not the paymaster later recovers the cost.

### What a Bundle Costs

Rezzoli and Monnot model the on-chain cost of a bundle $B$ of $n$ operations at base fee $r$ as a fixed part plus a per-operation part ([ethresear.ch, Sep 2024](https://ethresear.ch/t/embedded-fee-markets-and-erc-4337-part-2/20384)):

$$C(B, r) = F \cdot r + n \cdot S \cdot r, \qquad \text{cost per operation} = \left(\frac{F}{n} + S\right) r$$

In plain English: every bundle pays a fixed overhead $F$ (the transaction itself and the EntryPoint's loop setup), and each operation adds its own gas $S$. The more operations share one bundle, the less each pays for the overhead.

*Worked example (illustrative numbers, my assumptions, not measured).* Take $F$ = 40,000 gas and $S$ = 100,000 gas. Alone, an operation costs 140,000 gas. In a bundle of 10 it costs 4,000 + 100,000 = 104,000 gas, about 26% less. The catch is that the user signs `preVerificationGas` before knowing $n$: "the user doesn't know how many transactions will be included in the bundle", which the authors call a zero-sum game where the user is "at a clear disadvantage". If a user prices for $n$ = 1 and lands in a bundle of 10, the bundler keeps the 36,000-gas difference.

In practice the amortization barely happens. From early 2024 to June 2024 the share of bundlers producing multi-operation bundles "has not exceeded 6.6%" ([Rezzoli and Monnot](https://ethresear.ch/t/embedded-fee-markets-and-erc-4337-part-2/20384)). BundleBear's all-time table shows Alchemy at about 1.6 UserOps per bundle transaction and Coinbase at about 2.0, with Pimlico near 1.1 (my arithmetic from its totals). A reply in the same thread from dcoombs argues a public mempool pushes bundlers toward small bundles, and that "combined bundler/builders are optimal for users", because only a block builder sees every eligible operation.

### Three Kinds of Paymaster

| Kind | Where the decision to pay is made | Who pays in the end | Typical failure |
|---|---|---|---|
| **Verifying (signature) paymaster** | An off-chain policy server signs each approved operation; the contract checks the signature | The app, invoiced off-chain | The server refuses or goes down; one signer key controls everyone's access |
| **ERC-20 paymaster** | The contract prices gas in a token and takes the token from the user | The user, in tokens | Token transfer fails after the paymaster has already paid |
| **On-chain rule paymaster** | The contract reads on-chain state (a membership token, an allowance) | A community or protocol treasury | More validation gas; rules must fit ERC-7562 |

The verifying paymaster dominates production. Jiao and Udomlertsakul describe "a centralized off-chain server" that "signs each sponsorship request, acting as a potential censorship bottleneck" ([arXiv 2605.05774](https://arxiv.org/html/2605.05774)).

## ***How We Got Here***

---

*The market went from many small bundlers with private queues and almost all operations sponsored by the same few companies, through a frontrunning episode and a shared mempool launch, to a 2026 picture where one provider dominates and native account abstraction is about to change the roles.*

```mermaid
timeline
    title Bundler and paymaster market
    2021 : ERC-4337 created (Sep 29)
    2024 : Polygon bundle frontrunning surges (May to Aug)
         : Embedded fee markets research (Sep 5)
         : Mempool stages framework (Nov 11)
         : Shared mempool live on Ethereum, Arbitrum, Optimism (Nov 12)
    2025 : World Chain PBH on mainnet via Alchemy (Jun)
         : OtterSec paymaster drain classes (Dec 2)
    2026 : EIP-8141 created (Jan 29)
         : EIP-8141 canonical paymaster limited to secp256k1 (by Apr 22)
         : ZeroDev retrospective, 90 to 99% sponsored (Aug 12)
         : EIP-8141 scheduled for Hegota (Aug 27)
```

- **2021 to 2023, private bundlers.** ERC-4337 was created on September 29, 2021 ([ERC-4337](https://eips.ethereum.org/EIPS/eip-4337)). Bundlers launched as separate API services, each with its own queue.
- **2024, races and research.** On Polygon, bots started copying UserOps out of public bundle transactions; alleged MEV bots built 16% of successful Polygon bundles by August 2024, up from under 1% in April ([BundleBear, Sep 23, 2024](https://www.bundlebear.com/research/polygon-mev)). In September, Rezzoli and Monnot noted that the two largest bundlers that also run paymasters sponsored 97% of the UserOps using their services ([ethresear.ch](https://ethresear.ch/t/embedded-fee-markets-and-erc-4337-part-2/20384)). On November 11 the ERC-4337 team published a four-stage maturity framework, and on November 12 the shared mempool went live on Ethereum, Arbitrum and Optimism, "a collaborative effort between the Etherspot, ERC-4337, Alchemy, Candide, and Silius teams", with Polygon "soon" ([Etherspot](https://etherspot.io/blog/erc-4337-shared-mempool-official-launch-on-ethereum-mainnet-arbitrum-and-optimism/)).
- **2025, the largest chain becomes a captive market.** World Chain's Priority Blockspace for Humans launched on mainnet the week of June 26, 2025 with Alchemy's Rundler as the bundler; Alchemy said World Chain was two-thirds of ERC-4337 activity across chains and Rundler processed over 75% of mined user operations across tracked chains ([Alchemy](https://www.alchemy.com/blog/world-pbh-mainnet)). On December 2, OtterSec published two ways bundlers and users drain paymasters ([OtterSec](https://osec.io/blog/paymasters-evm)).
- **2026, native AA.** EIP-8141 (created January 29) brought paymasters into a protocol transaction type. By April its canonical paymaster was "clearly limited to secp256k1 signers only" ([Etherspot, Apr 22, 2026](https://etherspot.io/blog/wallet-led-privacy-paymasters-emerge-gasliteaa-eip-8141-tightens-frame-transaction-design-privacy-path-for-frame-transactions-ethgas-etherfi-3b-blockspace-deal/)). ZeroDev's August retrospective found production traffic "concentrated around a relatively small number of operators and deployments" ([ZeroDev](https://www.zerodev.app/blogs/erc-4337-final-not-finished)). Core developers scheduled EIP-8141 for Hegotá on August 27 (see [[Account Abstraction and Smart Accounts]]).

## ***How It Works***

---

*The bundler is a small block builder that must protect its bundles from copycats; the shared mempool is what makes bundlers interchangeable; paymasters are prepaid accounts whose owners make money on API fees and lose money on bad settlement logic; and EIP-8141 replaces most of this with mempool accounting in every node.*

### The Bundler Race and Frontrunning

A bundler simulates each operation, packs a bundle, and sends a `handleOps` transaction. If that transaction is visible before inclusion, a copycat can pull out the operations, wrap them in its own bundle with a higher priority fee, and land first. When the original bundle executes, the EntryPoint hits a used nonce or an already-deployed sender and reverts, and the original bundler has paid gas for nothing.

```mermaid
sequenceDiagram
    participant U as User
    participant B as Bundler (Alchemy, Pimlico, ...)
    participant M as Public tx mempool
    participant Bot as Copycat bot
    participant Bl as Block
    U->>B: eth_sendUserOperation(op)
    B->>M: handleOps([op]) with fee f
    Bot->>M: sees bundle, extracts op
    Bot->>M: handleOps([op]) with fee f' > f
    M->>Bl: bot's bundle first: op executes, bot is paid
    M->>Bl: B's bundle: AA25 invalid nonce, reverts, B pays gas
```

BundleBear found these failures by looking for bundles that reverted with AA25 (nonce) or AA10 (sender already constructed) and whose UserOp hash later executed in another bundler's transaction. On Polygon, over 850,000 bundle transactions were frontrun; Alchemy had over 420,000 failed bundles, Pimlico about 272,000 and Biconomy about 34,000, while the bots earned "a mere $4,200" ([BundleBear](https://www.bundlebear.com/research/polygon-mev)). Users weren't harmed, since their operations still executed. The cost fell on the bundlers, and bots profited mainly when apps set "unnecessarily high maxFeePerGas values".

The fix is to hide the bundle: "Bundlers need to use solutions that hide their transactions from these searchers", for example FastLane's auctions on Polygon that send bundles directly to validators ([BundleBear](https://www.bundlebear.com/research/polygon-mev)). FastLane's argument is that in a fully public mempool "each UserOperation will be bundled by whichever entity can extract the most value from it", so MEV-rich operations drift to whoever can extract most ([FastLane, Apr 2024](https://www.fastlane.xyz/blog/on-4337-intents-and-mev); FastLane sells an alternative, so weigh that). This is the same tension as in [[Fair Ordering]]: openness lets anyone include, and also lets anyone race.

### The Shared Mempool as a Censorship Fix

With private queues, a user who submits to one bundler depends on that one operator. With the shared mempool, "Bundlers now gossip `UserOperations` to peers", each advertises "its mempool metadata via IPFS", and peers use it to decide what to forward ([ERC-4337 docs](https://docs.erc4337.io/bundlers/userop-mempool-overview.html)). The spread is [[Gossip and Membership|gossip]], and the safety condition is that every bundler runs the same [[Account Abstraction and Smart Accounts#ERC-7562, Admission Control for an Alt Mempool|ERC-7562 rules]]: "if different bundlers don't implement exactly the same policy, anyone could flood the network" ([unified mempool notes](https://notes.ethereum.org/@yoav/unified-erc-4337-mempool)).

The rollout follows four stages ([ERC-4337 team](https://erc4337.substack.com/p/erc-4337-mempool-stages-a-framework)):

| Stage | Who may join | What happens to a misbehaving peer |
|---|---|---|
| 0, Independent | No shared mempool | Not applicable |
| 1, Permissioned | "only whitelisted bundlers" | Handled within the whitelist |
| 2, Controlled decentralization | Semi-permissioned, validation opens up | Flagged as potential spam, not disconnected for minor discrepancies |
| 3, Full decentralization | "any bundler can participate" | Marked as spammer and disconnected |

The censorship benefit is simple probability. If an operation reaches $k$ bundlers through gossip, and bundler $i$ includes it in a given block with probability $q_i$, then

$$P(\text{excluded for } t \text{ blocks}) = \prod_{i=1}^{k} (1 - q_i)^{t}$$

In plain English: an operation stays out only if every bundler that saw it passes on it, block after block. A censoring bundler contributes $q_i = 0$, which multiplies by 1 and changes nothing as long as others remain.

*Worked example (my numbers).* A dominant bundler with 70% of traffic refuses an operation. With a private queue, the user who sent only to it is excluded with probability 1. With the shared mempool and four other bundlers that each include it in a given block with probability 0.5, the chance it is still out after one block is $0.5^4$ = 0.0625, and after three blocks $0.0625^3 \approx 2.4 \times 10^{-4}$. The guarantee needs the others to exist, to be peered and to be willing; it says nothing if they all follow the same off-chain policy, for example the same paymaster's refusal.

The docs also recommend that wallets integrate several bundler endpoints and resubmit, and quote ethereum.org's advice to use the UserOperation mempool for smart EOA transactions "to avoid base-layer censorship" ([ERC-4337 docs](https://docs.erc4337.io/bundlers/censorship-resistance.html)).

### Who Actually Bundles, Measured

BundleBear's all-time table (all chains, read December 19, 2026) ([BundleBear](https://www.bundlebear.com/erc4337-bundlers/all)); shares and per-operation figures are my arithmetic:

| Bundler | UserOps bundled | Share | Bundle txns | On-chain revenue |
|---|---|---|---|---|
| Alchemy | 811.9M | 57.7% | 500.3M | +$1.27M |
| Pimlico | 163.7M | 11.6% | 150.8M | −$0.80M |
| Coinbase | 128.1M | 9.1% | 65.0M | +$0.80M |
| thirdweb | 37.7M | 2.7% | 38.8M | +$0.05M |
| Biconomy | 19.0M | 1.3% | 22.9M | +$0.13M |
| Particle | 6.2M | 0.4% | 6.2M | +$0.68M |
| Unknown | 230.9M | 16.4% | 148.0M | −$0.64M |
| **All** | **1.41B** | | | **+$1.45M** |

Three readings:

- **Concentration.** Among labelled bundlers Alchemy has 69% of operations, and the Herfindahl index (sum of squared percentage shares) over labelled bundlers is about 5,100 (my arithmetic); for scale, two equal firms give 5,000. Much of this is one captive deployment, World Chain, which Alchemy bundles.
- **The spread is not the business.** All bundlers together earned about $1.45M on chain over 1.41 billion operations, about a tenth of a cent each. Alchemy made about $0.0016 per operation and Pimlico lost money on chain. Particle's $0.11 per operation is the outlier. The companies earn their revenue off chain, from API plans and sponsorship surcharges (below).
- **Bundle size.** thirdweb and Biconomy show more bundle transactions than operations, which fits bundles that reverted (frontrun or failed) and are still counted as transactions; BundleBear doesn't say, so this is my reading.

The software is concentrated too. Alchemy said in June 2025 that Rundler, its Rust bundler, "processes over 75% of mined user operations across tracked chains" ([Alchemy](https://www.alchemy.com/blog/world-pbh-mainnet)). A bug in one implementation would therefore stop most of the market at once, the [[Differential Testing of Consensus Clients|client diversity]] problem in a new place.

### How Paymasters Make Money

A sponsorship service runs a verifying paymaster and bills the app. Published prices (no effective date on either page):

- **Pimlico:** pay-as-you-go with a "10% surcharge on sponsored gas (mainnet)", about "$0.0075 per user operation (~$0.0105 sponsored)", 10 million included credits a month ([Pimlico](https://www.pimlico.io/pricing)).
- **Alchemy:** pay-as-you-go admin fee of "8% of Gas Fees Covered"; sponsored gas is fronted up to a tier limit and billed monthly ([Alchemy](https://alchemy.com/docs/reference/gas-manager-coverage-api-pricing)).

```mermaid
sequenceDiagram
    participant W as Wallet
    participant PS as Paymaster service (off-chain)
    participant B as Bundler
    participant EP as EntryPoint
    participant PM as Paymaster contract
    W->>PS: pm_sponsorUserOperation(op, policy id)
    PS->>PS: check app policy, budget, allowlist
    PS-->>W: paymasterAndData (incl. signature, validity window)
    W->>B: eth_sendUserOperation(op signed)
    B->>EP: handleOps
    EP->>PM: validatePaymasterUserOp: verify service signature
    EP->>EP: execute op, charge PM's deposit
    PS-->>PS: invoice app: gas + surcharge
```

*Worked example (list prices, my arithmetic).* An app sponsors 100,000 operations on an L2 where gas averages $0.002 per operation, so $200 of gas. On Pimlico's pay-as-you-go list it pays the $200, a $20 surcharge, and about $0.0105 × 100,000 ≈ $1,050 in per-operation fees, before included credits. On a cheap chain the service fee is five times the gas. On Ethereum L1, where an operation can cost dollars, the surcharge dominates instead.

BundleBear's paymaster table shows the same split between volume and value (all-time, read Dec 19, 2026; shares my arithmetic) ([BundleBear](https://www.bundlebear.com/erc4337-paymasters/all)):

| Paymaster | UserOps served | Share of ops | Gas spend | Share of spend | Gas per op |
|---|---|---|---|---|---|
| Alchemy | 656.2M | 61.5% | $2.36M | 14.6% | $0.0036 |
| Coinbase | 122.5M | 11.5% | $3.21M | 19.9% | $0.026 |
| Pimlico | 88.7M | 8.3% | $3.38M | 21.0% | $0.038 |
| thirdweb | 42.4M | 4.0% | $0.48M | 2.9% | $0.011 |
| Biconomy | 19.2M | 1.8% | $1.19M | 7.4% | $0.062 |
| Unknown | 121.5M | 11.4% | $4.08M | 25.3% | $0.034 |

Total paymaster gas spend over the whole history is about $16.1M (my sum). Pimlico, Coinbase and Alchemy together paid about 55% of it.

### The Shift to Operator-Paid Bundles

ZeroDev's data shows that two years before mid-2026 "almost all sponsored volume in our snapshot passed through paymaster contracts", that the paymaster share then fell from about 97% toward one-third, and that operations with zero gas-price fields grew to "more than half of sponsored volume": "In those flows, the operator paid for the enclosing bundle transaction" ([ZeroDev](https://www.zerodev.app/blogs/erc-4337-final-not-finished)). BundleBear's week of December 7 to 13, 2026 fits: 9.44M UserOps bundled but 4.39M served by paymasters, about 46% (my arithmetic, partial week).

In a zero-fee operation the account promises nothing and no paymaster deposit is touched; the bundler eats the bundle cost and recovers it off chain. That is cheaper (no paymaster validation, about 16,000 gas for Alchemy's signature check per [arXiv 2605.05774](https://arxiv.org/html/2605.05774)), and it makes the bundler and the sponsor the same company. It also makes the operation unattractive to every other bundler, because nobody else will be repaid for it. Shared-mempool censorship resistance assumes operations pay whoever includes them; a zero-fee operation can only be included by the operator that agreed to subsidize it.

World Chain shows the extreme. Its Priority Blockspace for Humans (PBH) puts a World ID proof in each UserOp's signature, has a PBH-aware bundler move the proofs into the bundle's aggregated signature and submit through a `PBHEntryPoint`, and has the World builder check proofs and order PBH transactions first, by priority fee, in up to a default 70% of each block ([World Chain specs](https://worldcoin.github.io/world-chain/print.html)). Each World ID gets a monthly quota: "if the `pbhNonce` limit is `29`, a user is allotted `30` PBH transactions per month." The bundler is Alchemy's, and the builder is World's. Rate limiting is done by a nullifier per person per month, a cleaner admission rule than ERC-7562 reputation but one that lives in a single chain's builder.

### How Paymasters Get Drained

A paymaster commits in validation and settles later, so any path where settlement fails after the EntryPoint has already paid is a drain. OtterSec's two classes ([OtterSec, Dec 2, 2025](https://osec.io/blog/paymasters-evm)):

**1. The penalty not priced in.** The EntryPoint charges 10% of unused execution gas when at least 40,000 is unused, and with a paymaster that penalty comes from the paymaster's deposit and goes to the bundler ([ERC-4337](https://eips.ethereum.org/EIPS/eip-4337)). A token paymaster that charges the user only for gas used, not the penalty, pays the difference itself. SEND's TokenPaymaster had this flaw; it was less exposed because it runs its own bundler, so penalties "flow back to their controlled bundler".

$$\text{penalty} = 0.1 \times (\text{callGasLimit} - \text{used}) \quad \text{if } \text{callGasLimit} - \text{used} \ge 40{,}000$$

*Worked example (my numbers).* An attacker sets `callGasLimit` to 2,000,000 and uses 50,000. Unused is 1,950,000, so the penalty is 195,000 gas, almost four times the gas actually used, paid by the paymaster. If the attacker is also the bundler, that penalty is its income. At 1 gwei that is 0.000195 ETH per operation; over 10,000 operations, 1.95 ETH from the deposit with nothing executed of value.

**2. Charging after execution.** An ERC-20 paymaster that takes tokens in `postOp` lets the user approve and pay in one operation, a pattern that "used to work in EntryPoint version v0.6, but the pattern no longer works in v0.7." A malicious bundler builds an operation with a high gas price, approves the token during simulation, revokes the allowance before `handleOps`, and `postOp` fails; "the paymaster still has to pay the bundler's gas costs from their deposited funds". OtterSec's example was Pimlico's SingletonPaymasterV7, which limits exposure through API limits and constrained ERC-20 use.

The rule: "The most secure approach is to require upfront pre-funding, even though it may temporarily lock more user funds." This is the two-phase pattern from [[Distributed Transactions]] with the lesson that the coordinator must hold the resource at prepare time, not hope to collect it at commit. The defence when you can't prefund is to accept operations only from trusted bundlers, which undoes the open market.

### The Signer as a Gatekeeper

A verifying paymaster is open to any bundler but closed to any user the signing server refuses. Jiao and Udomlertsakul cite BundleBear data that "a single paymaster provider processes over 71% of all sponsored UserOperations by operation count" ([arXiv 2605.05774](https://arxiv.org/html/2605.05774); their reading date was in early to mid 2026, and it differs from the all-time 61.5% above because the window differs). They propose SuperPaymaster on Optimism, which decides eligibility from a non-transferable "Gas Card" token held by the account, so "sponsorship validity requires no off-chain signing server". Their measurements (n = 50, self-reported):

| System | Paymaster validation gas | Total billed gas |
|---|---|---|
| SuperPaymaster | about 48,625 | 286,818 |
| Alchemy Gas Manager | about 16,000 | 257,299 |
| Pimlico ERC-20 | not given | 387,129 |

On-chain eligibility costs about 32,000 more validation gas than one ECDSA check, and it still leaves the bundler, RPC and sequencer as separate points of control, as the authors note. Another line of work moves paymaster logic into [[Confidential Computing|trusted execution environments]]: GasLiteAA reports 1,000 operations under its most complex rules falling from 158.48M to 82.15M total gas, against zero-knowledge proving that "can exceed 937 seconds and 26 GB of memory" ([Etherspot summary, Apr 2026](https://etherspot.io/blog/wallet-led-privacy-paymasters-emerge-gasliteaa-eip-8141-tightens-frame-transaction-design-privacy-path-for-frame-transactions-ethgas-etherfi-3b-blockspace-deal/)). The same summary covers a draft `privacyPaymaster` wallet capability, motivated by the point that who pays your gas can identify you even when the transfer is private.

### EIP-8141 and Canonical Paymasters

EIP-8141 frame transactions travel through the ordinary transaction mempool, so a sponsored transaction needs a paymaster but no bundler. Its public mempool rules treat paymasters as shared mutable state, which is what they are ([EIP-8141](https://eips.ethereum.org/EIPS/eip-8141)):

- **Canonical paymasters.** A paymaster is canonical "if and only if both its runtime code and its helper's match the runtime templates", published bytecode built with a fixed compiler setup. It approves payment only if its `pay` frame's data is empty and `owner`, "the signer address it stores, signed the canonical signature hash", with a single secp256k1 signer. Ether that enters it "cannot leave except: a. in the form of payment for a transaction, or b. after a delay period". (The delay length was not in the part of the spec I could read.)
- **Balance reservation.** Nodes track each canonical paymaster's free balance and refuse operations that would overdraw it:

$$\text{available} = \text{balance} - \text{reserved\_pending\_cost} - \text{pending\_withdrawal}, \qquad \text{admit } tx \iff \text{available} \ge tx.\text{max\_fee}$$

  On admission the node adds `max_fee` to the reservation; it releases it on eviction, replacement, inclusion or reorg.
- **Everyone else gets one.** A non-canonical paymaster may back at most `MAX_PENDING_TXS_USING_NON_CANONICAL_PAYMASTER` = 1 pending transaction in the public mempool. Transactions outside the rules "may be accepted into a local or private mempool, but must not be propagated through the public mempool."
- **The design tension, stated.** The spec notes that a widely used paymaster "is in direct conflict with the goal of not predicating the validity of many transactions on the value of one account or storage element". The canonical template resolves it by making the only state that matters a balance whose every change the node can see.

*Worked example (my numbers).* A canonical paymaster holds 1 ETH and its owner has queued a 0.2 ETH delayed withdrawal. Each sponsored transaction declares `max_fee` 0.001 ETH. A node can hold 800 of them; the 801st is rejected until one is included or evicted. If the owner queues another 0.3 ETH withdrawal, the free balance falls to 0.5 ETH minus the reservations already held, so new admissions stop, but the 800 already admitted stay valid, because the withdrawal can't complete before the delay ends. Under ERC-4337 the same paymaster changing one storage slot could have invalidated all 800 at once; ERC-7562 had to answer that with reputation and stake after the fact.

How this changes the market is my reading, not a claim from the spec:

- **The bundler's job mostly disappears on the public path.** The spread, the bundle race and the bundler reputation system are replaced by ordinary transaction relay and block building ([[Enshrined Proposer-Builder Separation|builders]] on L1, sequencers on L2).
- **Verifying-paymaster services survive and are standardized.** The canonical template is still one owner key signing each sponsorship, which is exactly the verifying-paymaster business, now with bytecode anyone can audit and a balance every node can account for.
- **ERC-20 and rule-based paymasters are pushed to private paths.** They aren't canonical, so each can back one public pending transaction; to serve many users they need a [[Private Order Flow and Protected Transactions|private mempool]] or a direct relationship with a builder, which is where the bundler-as-builder model returns.

### The Markets Side by Side

| | ERC-4337 today | EIP-8141 public mempool | Operator-paid (zero-fee) ops |
|---|---|---|---|
| Who includes | Bundlers, then builders | Builders or sequencers directly | The subsidizing bundler only |
| Who pays gas | Account or paymaster deposit | Account or `APPROVE_PAYMENT` payer | The operator |
| Sponsor policy | Off-chain signer, any contract within ERC-7562 | Canonical template (one secp256k1 owner) or 1 pending tx | Off-chain, invisible on chain |
| Admission defence | Simulation, ERC-7562 rules, reputation and stake | Balance reservation per payer, 100,000 verify gas | The operator's own API limits |
| Censorship resistance | Shared mempool, if peers exist and are paid | Same as plain transactions | None beyond the operator |
| Drain risk | Post-execution settlement, unpriced penalties | Bounded by reserved balance | Operator absorbs it |

## ***Where It Is Now***

---

*As of December 19, 2026: one provider bundles most operations and serves most paymaster volume, the shared mempool is live but partly permissioned, most sponsored traffic no longer touches a paymaster contract, and native account abstraction is scheduled for a fork expected in 2027.*

- **Volume.** BundleBear shows 9.44M UserOps bundled in the partial week of December 7 to 13, 2026 (up 4.1% on the week before), 834 bundle transactions failed because they were frontrun (down 39.6%), and bundlers' combined on-chain revenue for the week of −$31.2k. Paymasters served 4.39M UserOps and spent $78.8k on gas that week ([BundleBear bundlers](https://www.bundlebear.com/erc4337-bundlers/all), [paymasters](https://www.bundlebear.com/erc4337-paymasters/all)).
- **Concentration.** All-time, Alchemy bundled 57.7% of operations and its paymaster served 61.5% of paymaster-backed operations; World Chain was about two-thirds of observed UserOps and Base about a fifth by mid-2026 ([ZeroDev](https://www.zerodev.app/blogs/erc-4337-final-not-finished)).
- **Sponsorship.** Roughly 90 to 99% of monthly volume sponsored, never below about 88% in two years, with operator-paid zero-fee operations over half of sponsored volume by mid-2026 ([ZeroDev](https://www.zerodev.app/blogs/erc-4337-final-not-finished)). ZeroDev's data did not yet include EntryPoint v0.9.
- **Shared mempool.** Live on Ethereum, Arbitrum and Optimism since November 2024; the ERC-4337 docs say the ecosystem is "moving from Stage 1 to Stage 2", with no usage metrics ([ERC-4337 docs](https://docs.erc4337.io/bundlers/censorship-resistance.html)). I found no published share of operations that arrive through the shared mempool, and no confirmation that the announced Polygon launch happened.
- **Native AA.** EIP-8141 remains a Draft in the EIPs repository while being scheduled for Hegotá; ethereum.org (updated December 17) lists Hegotá as "In planning", with the EF favouring Q1 2027 and the page's status box showing Q2 2027 ([ethereum.org](https://ethereum.org/roadmap/hegota/); details in [[Account Abstraction and Smart Accounts]]).
- **Security.** OtterSec's drain classes are the reference checklist; the attack side of EIP-7702 delegations, including ERC-4337 remote triggering with paymaster-covered gas, is in [[EIP-7702 Delegation Phishing and Wallet Defenses]].

## ***Trade-offs & Open Problems***

---

*The market trades openness against the ability to get paid: every step that protects a bundler or paymaster from copycats and drains (private submission, trusted bundlers, off-chain signers, operator-paid bundles) narrows who can include or sponsor an operation.*

- **Private submission vs censorship resistance.** Hiding bundles stops frontrunning but recreates private queues. The shared mempool helps only if operations pay whoever includes them; zero-fee operations and signer-gated paymasters make other bundlers unwilling or unable to step in.
- **Who earns the spread.** Bundler on-chain margins are about a tenth of a cent per operation, and some large bundlers run at an on-chain loss, so bundling is a loss leader for API businesses. A permissionless bundler with no API customers has little to live on. Whether a fee market for bundle slots can work (Rezzoli and Monnot's oracle, shared sequencer or L2-as-bundler options) is unresolved.
- **One implementation, one operator.** With Rundler claiming over 75% of mined operations in 2025 and one company bundling most traffic, an outage or bug is a market-wide outage. There is no equivalent of client-diversity targets for bundlers.
- **Settlement risk.** Paymasters that settle after execution can be drained; the fixes (prefunding, trusted bundlers) cost either user experience or openness. EIP-8141's reservation accounting bounds exposure but only for the canonical template.
- **Programmable sponsorship vs public relay.** EIP-8141 allows only one pending transaction per non-canonical paymaster, so ERC-20 and rule-based sponsors (including SuperPaymaster-style on-chain eligibility) will likely depend on private mempools or builder deals. That is the [[Based Preconfirmations and Proposer Lookahead|orderflow-deal]] problem in another form.
- **Measurement.** BundleBear labels cover most traffic but 16.4% of bundled operations and 11.4% of paymaster operations are "Unknown", and operator-paid operations leave no paymaster trace, so sponsorship by any given company is undercounted.
- **Privacy of payment.** A paymaster sees every operation it signs for, and the payer is visible on chain; the draft `privacyPaymaster` capability is only a wallet-side request format.

## ***Resources***

---

*Data first, then the specifications, then the market and security analyses.*

**Data**
- [BundleBear, bundler metrics](https://www.bundlebear.com/erc4337-bundlers/all) and [paymaster metrics](https://www.bundlebear.com/erc4337-paymasters/all) (read Dec 19, 2026)
- [BundleBear (0xKofi), ERC-4337 bundle frontrunning on Polygon](https://www.bundlebear.com/research/polygon-mev) (Sep 23, 2024)
- [ZeroDev (Taek Lee), ERC-4337: Final, Not Finished](https://www.zerodev.app/blogs/erc-4337-final-not-finished) (Aug 12, 2026)

**Specifications and project docs**
- [ERC-4337](https://eips.ethereum.org/EIPS/eip-4337), [ERC-7562](https://eips.ethereum.org/EIPS/eip-7562), [EIP-8141](https://eips.ethereum.org/EIPS/eip-8141)
- [ERC-4337 docs: censorship resistance](https://docs.erc4337.io/bundlers/censorship-resistance.html) and [UserOp mempool overview](https://docs.erc4337.io/bundlers/userop-mempool-overview.html)
- [ERC-4337 team, mempool stages framework](https://erc4337.substack.com/p/erc-4337-mempool-stages-a-framework) (Nov 11, 2024)
- [Unified ERC-4337 mempool notes](https://notes.ethereum.org/@yoav/unified-erc-4337-mempool)
- [Etherspot, shared mempool launch](https://etherspot.io/blog/erc-4337-shared-mempool-official-launch-on-ethereum-mainnet-arbitrum-and-optimism/) (Nov 12, 2024)
- [World Chain specs, PBH](https://worldcoin.github.io/world-chain/print.html); [Alchemy, PBH on mainnet](https://www.alchemy.com/blog/world-pbh-mainnet) (Jun 26, 2025)
- [ethereum.org, Hegotá](https://ethereum.org/roadmap/hegota/) (updated Dec 17, 2026)

**Economics and pricing**
- [Rezzoli and Monnot, Embedded fee markets and ERC-4337 (part 2)](https://ethresear.ch/t/embedded-fee-markets-and-erc-4337-part-2/20384) (Sep 5, 2024)
- [FastLane, On ERC-4337, intents, and MEV](https://www.fastlane.xyz/blog/on-4337-intents-and-mev) (Apr 17, 2024; vendor)
- [Pimlico pricing](https://www.pimlico.io/pricing); [Alchemy Gas Manager pricing](https://alchemy.com/docs/reference/gas-manager-coverage-api-pricing) (undated pages, read Dec 19, 2026)

**Security and alternatives**
- [OtterSec (Nicholas Putra), ERC-4337 paymasters: better UX, hidden risks](https://osec.io/blog/paymasters-evm) (Dec 2, 2025)
- [Jiao and Udomlertsakul, SuperPaymaster](https://arxiv.org/html/2605.05774) (2026)
- [Etherspot weekly, privacy paymasters, GasLiteAA, EIP-8141 revision](https://etherspot.io/blog/wallet-led-privacy-paymasters-emerge-gasliteaa-eip-8141-tightens-frame-transaction-design-privacy-path-for-frame-transactions-ethgas-etherfi-3b-blockspace-deal/) (Apr 22, 2026)

## ***Related Notes***

---

*The mechanics this market runs on, the other inclusion markets it resembles, and the admission-control ideas behind its defences.*

- [[Account Abstraction and Smart Accounts]] — UserOperations, the EntryPoint, ERC-7562 rules, reputation, EIP-7702 and EIP-8141 mechanics.
- [[EIP-7702 Delegation Phishing and Wallet Defenses]] — ERC-4337 remote triggering with sponsored gas, and bundler-side defences.
- [[Blockspace Auctions and Builder Markets]] — the block auction bundles end up in, and who wins it.
- [[Enshrined Proposer-Builder Separation]] — the block builders that include bundles on L1, and where bundler-as-builder leads.
- [[Shared Sequencers]] — the L2 sequencers that include bundles, and Rezzoli and Monnot's shared-sequencer option.
- [[Fair Ordering]] — frontrunning and who decides order.
- [[Based Preconfirmations and Proposer Lookahead]] — private orderflow and inclusion deals.
- [[Proving Markets and Prover Incentives]] — another market where the work is cheap to check and the question is who pays.
- [[Intent-Based Interop and Solvers]] — EIL's `CrossChainPaymaster` and solver markets.
- [[Database Admission Control]] and [[Rate Limiting]] — bounded pre-checks, quotas and reputation.
- [[Distributed Transactions]] — prepare-then-commit, and why the paymaster must hold the payment at validation.
- [[Gossip and Membership]] — how the shared mempool spreads operations.
- [[Differential Testing of Consensus Clients]] — client diversity, the problem one dominant bundler implementation recreates.
- [[Restaking and Shared Security]] — stake as an identity cost, which ERC-7562 uses for paymasters.
- [[Onchain Threat Monitoring and Shared Blocklists]] — how sweeper and drainer detections are produced and shared with wallets and explorers.
- [[Private Order Flow and Protected Transactions]] — the private mempools and protect RPCs that non-canonical sponsors would rely on, and their trust model.
- Planned: [[Transaction Relay and Mempool Sync]], [[Encrypted Mempools and Threshold Decryption]].
