---
aliases:
  - Restaking
  - Shared Security
  - EigenLayer
  - Symbiotic
  - Interchain Security
  - Liquid Restaking
  - Cascading Slashing
tags:
  - distributed-systems
  - frontier
  - proof-of-stake
  - slashing
  - cryptoeconomics
  - ethereum
  - blockchain
status: complete
sources:
  - https://docs.eigencloud.xyz/html/EigenLayer_WhitePaper-converted-xodo.html
  - https://docs.eigencloud.xyz/eigenlayer/concepts/slashing/unique-stake
  - https://docs.eigencloud.xyz/eigenlayer/concepts/operator-sets/strategies-and-magnitudes
  - https://docs.eigencloud.xyz/eigenlayer/concepts/operator-sets/allocation-deallocation
  - https://docs.eigencloud.xyz/eigenlayer/reference/safety-delays-reference
  - https://docs.eigencloud.xyz/eigenlayer/concepts/slashing/slashing-concept
  - https://docs.eigencloud.xyz/eigenlayer/concepts/slashing/slashable-stake-risks
  - https://docs.eigencloud.xyz/eigenlayer/concepts/slashing/redistribution
  - https://github.com/Layr-Labs/eigenlayer-contracts/blob/dev/docs/core/EigenPodManager.md
  - https://www.eigenlabs.org/blog/slashing-goes-live/
  - https://forum.eigenlayer.xyz/t/redistribution-is-live-on-mainnet-now/14676
  - https://forum.eigenlayer.xyz/t/eigenyields-yield-avs-slashed-250m-on-march-29-2026-delegator-funds-redirected-to-vaults-via-redistributable-slashing/14799
  - https://docs.symbiotic.fi/core-modules/vaults
  - https://docs.symbiotic.fi/core-modules/resolvers
  - https://docs.symbiotic.fi/modules/vault/slasher
  - https://deepwiki.com/symbioticfi/core/1.2-system-components
  - https://resources.symbiotic.fi/symbiotic-arrives-on-mainnet
  - https://arxiv.org/abs/2407.21785
  - https://arxiv.org/abs/2408.00928
  - https://arxiv.org/abs/2503.00170
  - https://arxiv.org/pdf/2509.18338
  - https://arxiv.org/html/2510.02947
  - https://vitalik.eth.limo/general/2023/05/21/dont_overload.html
  - https://docs.cosmos.network/hub/v25/interchain-security/README
  - https://forum.cosmos.network/t/remove-ics-from-the-cosmos-hub-software-upgrades-to-follow/16682
  - https://blockworks.com/news/neutron-cosmos-replicated-security
  - https://eth-fabric.github.io/website/development/l1-components/urc
  - https://hackmd.io/@mteam/unfiedpreconfregistry
  - https://theblock.co/news/ecosystems/2023-06-14-eigenlayer-goes-live-on-ethereum-with-initial-17-million-deposit-limit-234627
  - https://www.theblock.co/post/287435/eigenlayer-restaking-platform-and-eigenda-data-availability-layer-debut-on-ethereum-mainnet
  - https://www.theblock.co/news/business/2024-04-24-renzos-ezeth-depegs-18-3-following-rez-tokenomics-announcement-on-binance-290709
  - https://thedefiant.io/news/defi/etherfi-removes-restaking-from-weeth-nearing-full-eigenlayer-exit
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Cost of Corruption Versus Profit From Corruption|Cost of Corruption Versus Profit From Corruption]]
    - [[#Pooled Stake: Sum Instead of Minimum|Pooled Stake: Sum Instead of Minimum]]
    - [[#The Restaking Graph and Cascading Attacks|The Restaking Graph and Cascading Attacks]]
    - [[#Overcollateralization Bounds the Cascade|Overcollateralization Bounds the Cascade]]
    - [[#Which Faults Can Be Slashed|Which Faults Can Be Slashed]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#EigenLayer: Operators, Operator Sets and Unique Stake|EigenLayer: Operators, Operator Sets and Unique Stake]]
    - [[#EigenLayer: Delays, Burning and Redistribution|EigenLayer: Delays, Burning and Redistribution]]
    - [[#Symbiotic: Vaults, Networks and Veto Slashing|Symbiotic: Vaults, Networks and Veto Slashing]]
    - [[#Cosmos Interchain Security: Replicating a Validator Set|Cosmos Interchain Security: Replicating a Validator Set]]
    - [[#Liquid Restaking Tokens|Liquid Restaking Tokens]]
    - [[#Dedicated Collateral: The URC's ETH-Only Design|Dedicated Collateral: The URC's ETH-Only Design]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Restaking lets stake that already secures one system (usually Ethereum) also be put at risk for other services, so a new service can borrow a large slashable deposit instead of raising its own. The catch is that the same dollar now backs several promises: one slash can leave other services under-collateralized, and an attacker can corrupt several services with one deposit. The field has spent 2024 to 2026 putting walls back between services, and in 2026 much of the money left.*

- **The idea.** In [[Proof-of-Stake Consensus|proof of stake]], misbehaviour is deterred by a deposit that can be slashed. EigenLayer's whitepaper proposed letting Ethereum stakers opt in to *extra* slashing conditions for other services (data availability layers, oracles, bridges), so security is "pooled" rather than each service raising its own ([EigenLayer whitepaper](https://docs.eigencloud.xyz/html/EigenLayer_WhitePaper-converted-xodo.html)).
- **Security is an inequality.** A service is safe when the stake an attacker would lose exceeds what corrupting it would earn. Reusing stake raises the cost of attacking any one service but lets an attacker earn from *several* services for one deposit.
- **Cascades.** Durvasula and Roughgarden proved that a restaking network that is merely secure can lose *all* its stake after an arbitrarily small shock, and that a $\gamma$ margin of overcollateralization caps the loss at $(1 + 1/\gamma)$ times the shock ([arXiv 2407.21785](https://arxiv.org/abs/2407.21785)).
- **Walls back up.** EigenLayer's slashing (live Apr 17, 2025) only lets a service slash **unique stake** that an operator allocated to it alone ([EigenLayer docs](https://docs.eigencloud.xyz/eigenlayer/concepts/slashing/unique-stake)). Symbiotic vaults hold one collateral token each and bound every slash by a stake snapshot ([Symbiotic docs](https://docs.symbiotic.fi/modules/vault/slasher)). Ethereum's preconfirmation registry (the URC) takes plain ETH only and avoids restaking platforms altogether ([Fabric](https://eth-fabric.github.io/website/development/l1-components/urc)).
- **As of December 19, 2026:** DefiLlama (via The Defiant, Aug 6) puts EigenCloud at $5.10B, down from $22.06B in Aug 2025, and Symbiotic at $342.8M, down from $2.70B; ether.fi has removed restaking from its main token ([The Defiant](https://thedefiant.io/news/defi/etherfi-removes-restaking-from-weeth-nearing-full-eigenlayer-exit)). The Cosmos Hub is removing its own shared-security module, Interchain Security, for lack of demand ([Cosmos forum, Feb 2026](https://forum.cosmos.network/t/remove-ics-from-the-cosmos-hub-software-upgrades-to-follow/16682)).

## ***The Problem***

---

*Every system that relies on staked validators needs a large, slashable deposit to be safe. Raising one is slow and expensive, and splitting the world's stake across many small systems makes each of them cheap to attack.*

A service that runs its own [[Byzantine Fault Tolerance|BFT]] committee, such as an oracle, a bridge or a data availability layer, has the same problem a new proof-of-stake chain has: it needs validators whose misbehaviour costs them money. That money has a price. The EigenLayer whitepaper's example: a data availability layer with $10B staked at a 5% expected return must pay stakers about $0.5B a year ([whitepaper](https://docs.eigencloud.xyz/html/EigenLayer_WhitePaper-converted-xodo.html)).

There is also a weakest-link problem. An application that depends on an L1 and three separate services is only as safe as the cheapest of the four to corrupt. If an oracle with $1B staked can be bribed, the application's $10B L1 does not help it.

Restaking's answer is to let one large pool of stake (Ethereum's) back many services at once. That trades the weakest-link problem for three new ones:

1. **Overlap.** The same deposit now backs several promises. A slash for one leaves less for the others.
2. **Combined attacks.** An attacker who controls enough restaked stake can corrupt several services at once and keep the sum of their profits, while losing the deposit only once.
3. **Contagion to the base layer.** If restaked validators are slashed heavily or chase restaking rewards, the base chain's own security and decentralization can suffer, and people may expect the base chain to fork to rescue them ([Buterin, May 2023](https://vitalik.eth.limo/general/2023/05/21/dont_overload.html)).

## ***Foundations***

---

*Three ideas carry the field: security as cost versus profit, the restaking graph in which attacks and losses spread, and overcollateralization as the margin that stops a small loss becoming a total one. A fourth, which faults can be proven at all, limits what slashing can protect.*

### Cost of Corruption Versus Profit From Corruption

*A service is economically secure when every group able to corrupt it would lose more stake than it gains. This is the quantity everything else in restaking is about.*

Write $\sigma_B$ for the slashable stake of a set of validators $B$, and $\pi_A$ for the profit from corrupting a set of services $A$. Each service $s$ has a threshold $\alpha_s$: the fraction of its securing stake an attacker must control (for example $1/3$ to break safety in BFT, $1/2$ for a majority vote). A coalition $(A, B)$ is an **attack** if $B$ holds enough stake to corrupt every service in $A$; it is a **valid attack** if it pays ([Durvasula and Roughgarden](https://arxiv.org/abs/2407.21785)):

$$
\pi_A > \sigma_B
$$

A network is **secure** if no valid attack exists ([Durvasula and Roughgarden](https://arxiv.org/abs/2407.21785)). The whitepaper states the same thing as cost of corruption exceeding profit from corruption, and asks for the cost to be "much greater" for robustness ([whitepaper](https://docs.eigencloud.xyz/html/EigenLayer_WhitePaper-converted-xodo.html)).

**Plain English:** count, for every group of validators, what they could steal by acting together and what they would forfeit. If stealing ever pays, the network is not secure, however honest the validators look today.

**Worked example.** An oracle secured by 4 operators with 10 ETH each, $\alpha = 1/2$. Any 2 operators (20 ETH) can corrupt it. If a corrupted price would let them drain 15 ETH from a lending market, the attack loses money ($15 < 20$): secure. If the lending market grows so a bad price drains 25 ETH, the same pair now profits ($25 > 20$). Nothing about the validators changed; the service's value at risk did.

### Pooled Stake: Sum Instead of Minimum

*Pooling raises the cost of attacking a single service from that service's own stake to the whole pool. It does not raise the cost of attacking all the services at once.*

The whitepaper's claim is that restaking "massively increases the cost-of-corruption, from the minimum-of-the-stake to the sum-of-the-stake": in its example, an application whose weakest dependency has $1B of its own stake would instead face a combined pool of $13B ([whitepaper](https://docs.eigencloud.xyz/html/EigenLayer_WhitePaper-converted-xodo.html)).

The same paper gives the counterexample. A service has $8M restaked and $2M of value at risk, and needs half the stake to corrupt, so corrupting it alone costs at least $4M for a $2M gain: safe. But if the same restakers also secure ten other services with $2M at risk each, a coalition that can corrupt them all gains about $20M while only $8M is at stake ([whitepaper](https://docs.eigencloud.xyz/html/EigenLayer_WhitePaper-converted-xodo.html)). Pooling helps a service only while the pool's total stake exceeds the total profit available from everything it secures.

### The Restaking Graph and Cascading Attacks

*Model validators and services as a bipartite graph. A shock that removes some stake can make a previously unprofitable attack profitable, that attack removes more stake, and so on.*

Durvasula and Roughgarden model restaking as a bipartite **restaking graph**: an edge joins validator $v$ to service $s$ if $v$ restakes for $s$. A **cascade** is a sequence of valid attacks, each launched on the graph left after the previous attackers' stake has been slashed away. $R_\psi(G)$ is the worst-case fraction of all stake lost after an initial shock removes a $\psi$ fraction ([arXiv 2407.21785](https://arxiv.org/abs/2407.21785)).

Their Theorem 2 shows why "secure" is not enough: for any $\varepsilon > 0$ there is a secure network, satisfying the sufficient condition in the EigenLayer whitepaper, where losing an $\varepsilon$ fraction of stake leads to losing all of it ($R_\psi(G) = 1$ for every $\psi \ge \varepsilon$). Their construction is one service with profit 1 needing all its stake ($\alpha = 1$), secured by a tiny validator $a$ and a large one $b$ with stake $1 - \varepsilon$: once $a$ disappears, $b$ alone controls the service and its stake is below the profit, so it attacks ([arXiv 2407.21785](https://arxiv.org/abs/2407.21785)).

**Worked example (my own, in the paper's model).** Three validators $a, b, c$ with 4 ETH each all restake for two services $X$ and $Y$, each with $\pi = 3$ ETH and $\alpha = 1/2$.

```mermaid
flowchart LR
    a["a: 4 ETH"] --- X["X: profit 3, needs 1/2"]
    a --- Y["Y: profit 3, needs 1/2"]
    b["b: 4 ETH"] --- X
    b --- Y
    c["c: 4 ETH"] --- X
    c --- Y
```

| Step | Stake securing each service | Cheapest attack | Profit vs stake lost | Valid? |
|---|---|---|---|---|
| Start | 12 | Any two validators (8) corrupt both services | 6 vs 8 | No: secure |
| $c$ is slashed elsewhere (shock $\psi = 1/3$) | 8 | Either validator alone (4) corrupts both | 6 vs 4 | Yes |
| $a$ attacks, is slashed | — | Services already corrupted | — | — |

The shock took 4 of 12 ETH; the cascade it enabled took 8 of 12. The services were secure the moment before $c$ was slashed for something unrelated to them. This is the risk the preconfirmation SoK has in mind when it warns that with restaked collateral "a single malicious or accidental act by a preconfer could trigger cascading slashings across any protocols" ([SoK, arXiv 2510.02947](https://arxiv.org/html/2510.02947)).

### Overcollateralization Bounds the Cascade

*If every possible attack is short of paying by a margin $\gamma$, a shock can only spread by a bounded factor. The margin is the price of robustness.*

A network is **secure with $\gamma$-slack** if every attack $(A, B)$ satisfies ([arXiv 2407.21785](https://arxiv.org/abs/2407.21785)):

$$
(1 + \gamma)\,\pi_A \;\le\; \sigma_B
$$

Theorem 1 then bounds the total loss after a shock $\psi$:

$$
R_\psi(G) \;<\; \left(1 + \frac{1}{\gamma}\right)\psi
$$

**Plain English:** if every coalition would lose at least $(1+\gamma)$ times what it could steal, then losing a $\psi$ share of stake to an outside shock can cost at most about $\psi/\gamma$ more. The bound is tight: Theorem 3 builds networks that come arbitrarily close to it.

**Worked example.** With $\gamma = 0.1$ (every attack is 10% short of paying), a 0.1% shock can cost at most $(1 + 10) \times 0.1\% = 1.1\%$ of all stake ([arXiv 2407.21785](https://arxiv.org/abs/2407.21785)). In the three-validator example above, the tightest coalition has $\sigma_B / \pi_A = 8/6$, so $\gamma = 1/3$ and the bound is $(1 + 3) \times 1/3 > 1$: no protection at all, which matches what happened.

The same paper shows cascades are at most logarithmic in length when $\gamma > 0$ (Theorem 7), and gives *local* versions, so a single service can check its own neighbourhood. A local guarantee needs a stronger condition than overcollateralizing the attacks themselves: it must cover "attack headers", where outside validators are assumed to join an attack freely (Theorems 5 and 6) ([arXiv 2407.21785](https://arxiv.org/abs/2407.21785)).

Later work disagrees on how to buy the margin:

- **Pay for it.** Chitra and Pai argue that blanket $\gamma$-slack "is often a highly inefficient means of overcollateralizing", and that services can instead set rewards so operators rebalance after an attack, which bounds cascades when attack profit has diminishing returns in the number of services attacked (is submodular) ([arXiv 2408.00928](https://arxiv.org/abs/2408.00928)).
- **Stretch it.** Bar-Zur and Eyal's **elastic restaking** lets validators allocate portions of stake that sum to *more* than they hold; when some allocations are slashed, the remaining stake stretches over the rest. They report better robustness than prior designs ([arXiv 2503.00170](https://arxiv.org/abs/2503.00170)).
- **Sybils break it.** Chitra, Penna and Schneider prove that no slashing mechanism can prevent both of two kinds of identity-splitting attack, and that whether splitting pays depends on the network's shape ([arXiv 2509.18338](https://arxiv.org/pdf/2509.18338)).

### Which Faults Can Be Slashed

*Slashing is only as good as the evidence. Signed equivocation is proof; "the oracle reported the wrong price" or "the data was withheld" often is not.*

[[Accountability and BFT Forensics]] covers faults that leave signed, checkable evidence: two conflicting votes, a broken signed promise. Many restaked services want to punish faults that are not provable on-chain, such as a wrong off-chain computation, a withheld blob or a bad price. EigenLayer leaves this to each service: "Slashing does not have to be objectively attributable", and services "have flexibility to design their protocols to slash for any reason" ([EigenLayer docs](https://docs.eigencloud.xyz/eigenlayer/concepts/slashing/slashing-concept)). The more subjective the rule, the more the staker depends on the service's governance not to slash unfairly, which is why designs add veto committees and resolvers (below; [[Subjective Slashing and Dispute Resolution]] compares the judges). The whitepaper also notes that even an objectively attributable attack on a restaked service will not get Ethereum to hard fork to compensate victims ([whitepaper](https://docs.eigencloud.xyz/html/EigenLayer_WhitePaper-converted-xodo.html)), which is the boundary Buterin asked for: losses must stay "contained to the validators and users who opted in" ([Buterin](https://vitalik.eth.limo/general/2023/05/21/dont_overload.html)).

## ***How We Got Here***

---

*Shared security began as chains lending their validator set to other chains, became a general market for slashable stake with EigenLayer, ran two years without slashing, then added slashing and walls between services, and in 2026 contracted sharply.*

```mermaid
timeline
    title Restaking and shared security
    2023 : Cosmos Hub approves Neutron as first replicated-security consumer chain (May)
         : Buterin, Don't overload Ethereum's consensus (May 21)
         : EigenLayer stage 1 on mainnet, capped LST deposits (Jun 14)
    2024 : EigenLayer operators and EigenDA on mainnet, no slashing (Apr 9)
         : ezETH liquid restaking token briefly depegs (Apr 24)
         : Robust Restaking Networks, cascades and gamma-slack (Jul)
    2025 : Symbiotic mainnet with slashing (Jan 28)
         : Elastic Restaking Networks (Feb)
         : EigenLayer slashing with operator sets and unique stake (Apr 17)
         : EigenLayer redistributable slashing (Jul 22)
         : EigenCloud TVL peaks near 22B dollars (Aug 14)
    2026 : Cosmos Hub moves to remove Interchain Security (Feb)
         : ether.fi strips restaking from weETH (Aug)
```

- **May 2023.** Cosmos Hub governance approves Neutron to launch on Replicated Security (Interchain Security), "a shared security model designed by the Cosmos Hub" ([Blockworks, May 8, 2023](https://blockworks.com/news/neutron-cosmos-replicated-security)).
- **May 21, 2023.** Buterin separates low-risk uses of validator stake, where losses stay with participants, from high-risk ones that expect Ethereum's social consensus to fork to fix an application, which "we should strongly resist" ([Buterin](https://vitalik.eth.limo/general/2023/05/21/dont_overload.html)).
- **Jun 14, 2023.** EigenLayer launches deposits of native ETH and three liquid staking tokens (stETH, rETH, cbETH), capped at 3,200 tokens per LST ([The Block](https://theblock.co/news/ecosystems/2023-06-14-eigenlayer-goes-live-on-ethereum-with-initial-17-million-deposit-limit-234627)).
- **Apr 9, 2024.** Operators and the first service, EigenDA, go live; "The mainnet launch does not entail AVS in-protocol payments to operators or slashing." TVL was about $13.4B ([The Block](https://www.theblock.co/post/287435/eigenlayer-restaking-platform-and-eigenda-data-availability-layer-debut-on-ethereum-mainnet)). For a year, restaking had stake but no penalty.
- **Jan 28, 2025.** Symbiotic launches non-upgradeable core contracts on mainnet as "the first feature-complete shared security protocol with slashing", with nearly 50 networks integrating ([Symbiotic](https://resources.symbiotic.fi/symbiotic-arrives-on-mainnet)).
- **Apr 17, 2025.** EigenLayer slashing goes live with operator sets and unique stake (ELIP-002), so "only one AVS can slash that particular stake" ([Eigen Labs](https://www.eigenlabs.org/blog/slashing-goes-live/)).
- **Jul 22, 2025.** Redistributable slashing goes live: slashed funds can be sent to a chosen recipient instead of burned ([EigenLayer forum](https://forum.eigenlayer.xyz/t/redistribution-is-live-on-mainnet-now/14676)).

## ***How It Works***

---

*EigenLayer and Symbiotic are the two Ethereum designs; both evolved toward isolating each service's slashable stake. Cosmos Interchain Security is the chain-level ancestor. Liquid restaking tokens wrap all of it in a tradable token. The URC shows the alternative: dedicated collateral.*

### EigenLayer: Operators, Operator Sets and Unique Stake

*Stakers deposit, delegate to operators, and operators carve their delegated stake into exclusive slices, one per group of tasks. A service can slash only its own slice.*

The roles:

| Role | What it does |
|---|---|
| **Staker** | Deposits ERC-20 tokens (liquid staking tokens, EIGEN, others) into **strategies**, or restakes native ETH by pointing a beacon-chain validator's withdrawal credentials at an **EigenPod** and proving it ([EigenPodManager docs](https://github.com/Layr-Labs/eigenlayer-contracts/blob/dev/docs/core/EigenPodManager.md)) |
| **Operator** | Receives delegations, runs services' software, decides how much delegated stake each service can slash |
| **AVS** (actively validated service) | Defines one or more **operator sets**, each with its own tasks and slashing conditions ([Eigen Labs](https://www.eigenlabs.org/blog/slashing-goes-live/)) |

An operator allocates **unique stake** to an operator set. "Unique Stake allocations are exclusive to one Operator Set and solely slashable by the AVS that created that Operator Set" ([unique stake docs](https://docs.eigencloud.xyz/eigenlayer/concepts/slashing/unique-stake)). Allocations are tracked with **magnitudes**: each operator starts each strategy with a total magnitude of $10^{18}$, an allocation is a share of it, and "The sum of all of an Operator's Magnitudes cannot exceed" that total ([magnitudes docs](https://docs.eigencloud.xyz/eigenlayer/concepts/operator-sets/strategies-and-magnitudes)). That inequality is the whole wall: no two services can claim the same unit of stake.

$$
\sum_{\text{sets } k} m_{o,k} \;\le\; M_{\text{total}}, \qquad \text{slashable by set } k = \frac{m_{o,k}}{M_{\text{total}}} \times \text{delegated stake}
$$

**Worked example** (the docs' own numbers, with total magnitude shown as 10,000). An operator has 100 EIGEN delegated and allocates 3,000 to AVS 1, 2,500 to AVS 2, 2,000 to EigenDA and leaves 2,500 unallocated. AVS 1 can slash at most 30 EIGEN, AVS 2 at most 25, EigenDA at most 20, and 25 EIGEN is not slashable by anyone. If a staker deposits another 100, the shares stay the same and each slice doubles ([magnitudes docs](https://docs.eigencloud.xyz/eigenlayer/concepts/operator-sets/strategies-and-magnitudes)). If AVS 1 slashes half of its slice, 15 EIGEN is gone; under unique stake, AVS 2's and EigenDA's slices are untouched (my illustration of the docs' rule).

Compare with the [[#The Restaking Graph and Cascading Attacks|graph example]]: with unique stake, each operator's edges carry disjoint amounts, so a slash on one edge cannot reduce another edge's backing. What is still shared is the operator: the same operator runs every service it opted into, and stakers delegate to the operator, not to a slice.

### EigenLayer: Delays, Burning and Redistribution

*Delays make sure stake cannot flee between misbehaving and being punished. Redistribution turns slashing into a payment, which helps victims and creates a new way to steal.*

| Delay (mainnet) | Value | What it controls |
|---|---|---|
| `DEALLOCATION_DELAY` | 100,800 blocks (~14 days) | Between an operator queuing a deallocation and the stake leaving the set |
| `WITHDRAWAL_DELAY` | 100,800 blocks (~14 days) | Between a staker queuing a withdrawal and it becoming "non-slashable and completable" |
| `ALLOCATION_DELAY` | Set by the operator, no protocol constraint | Before a new allocation is live in a set |
| `ALLOCATION_CONFIGURATION_DELAY` | 126,000 blocks (~17.5 days) | Before a change to the operator's allocation delay takes effect |

Source: [safety delays reference](https://docs.eigencloud.xyz/eigenlayer/reference/safety-delays-reference). A deregistered operator "remains slashable for the DEALLOCATION_DELAY period following the deregistration" ([allocation docs](https://docs.eigencloud.xyz/eigenlayer/concepts/operator-sets/allocation-deallocation)).

**Worked example.** A staker sees their operator join a risky set on day 0 and queues a withdrawal at once. Until day 14 the stake can still be slashed for faults committed before the withdrawal; after day 14 it is free. The operator's own `ALLOCATION_DELAY` is the staker's warning window: if it is 3 days, a new allocation becomes slashable on day 3, so a staker who checks less often than that can be exposed for up to 14 days to a set they never agreed to. The docs put the burden on them: "Stakers are responsible for continuing to monitor the allocations of their chosen Operators" ([risks docs](https://docs.eigencloud.xyz/eigenlayer/concepts/slashing/slashable-stake-risks)).

Slashed funds go one of two ways ([slashing docs](https://docs.eigencloud.xyz/eigenlayer/concepts/slashing/slashing-concept)):

- **Burned** (standard operator sets): ERC-20s go to a dead address. Native ETH "remains permanently locked in EigenPod contracts when slashed".
- **Redistributed** (redistributable operator sets): ERC-20s, including liquid staking and AVS tokens, go to a `redistributionRecipient` fixed when the set is created. Native ETH and EIGEN cannot be redistributed. A set must be marked redistributable at creation and can never change, and the docs warn that corrupted AVS governance or collusion between operators and an AVS could drain delegated funds ([redistribution docs](https://docs.eigencloud.xyz/eigenlayer/concepts/slashing/redistribution)).

Either way, slashed shares wait about 7 days (`SLASH_RESOLUTION_DELAY_BLOCKS`, 50,400 blocks, added by ELIP-016) before they can be burned or redistributed ([slashing docs](https://docs.eigencloud.xyz/eigenlayer/concepts/slashing/slashing-concept); [reference](https://docs.eigencloud.xyz/eigenlayer/reference/safety-delays-reference), read December 26, 2026).

The 2023 whitepaper's answer to buggy or malicious slashing was a **veto committee**, a reputation-based multisig that could cancel slashes but "has no power to maliciously trigger slashing by itself", described as "training wheels" ([whitepaper](https://docs.eigencloud.xyz/html/EigenLayer_WhitePaper-converted-xodo.html)). The shipped design dropped it: because slashing is confined to unique stake, "no shared veto committee is needed to launch an AVS" ([unique stake docs](https://docs.eigencloud.xyz/eigenlayer/concepts/slashing/unique-stake)).

### Symbiotic: Vaults, Networks and Veto Slashing

*Symbiotic makes every choice a per-vault module: which token, how stake is split across networks and operators, who can veto a slash and where slashed funds go. Every slash is bounded by a snapshot that stays valid for one epoch.*

A **vault** holds one collateral token (any ERC-20). A **network** is the service that wants security; an **operator** runs it. Modules chosen at deployment ([vault docs](https://docs.symbiotic.fi/core-modules/vaults); [slasher docs](https://docs.symbiotic.fi/modules/vault/slasher)):

| Module | Options |
|---|---|
| Delegator | From most to least shared: **FullRestake** (the same stake counts across multiple networks and operators), **NetworkRestake** (stake shared across networks, split among operators by shares), **OperatorSpecific** (one operator, several networks), **OperatorNetworkSpecific** (one operator, one network: no restaking) ([vault docs](https://docs.symbiotic.fi/core-modules/vaults); [DeepWiki on symbioticfi/core](https://deepwiki.com/symbioticfi/core/1.2-system-components)) |
| Slasher | None; **instant** (request executes in one step); **veto** (request, then a veto window, then execution) |
| Resolver | Per network, one or none: a committee or a dispute system such as UMA (see [[Optimistic Oracles and Challenge Windows\|optimistic oracles]]), Kleros or reality.eth that can cancel a slash. A resolver that does nothing counts as approving ([resolver docs](https://docs.symbiotic.fi/core-modules/resolvers)) |
| Burner | Burns, redistributes, sends to a treasury or insurance pool |

The epoch is the guarantee. A network captures an operator's stake at time $t$; that amount stays slashable until $t$ plus one epoch. Withdrawals take between one and two epochs, and withdrawn funds stay slashable until the following epoch ends. A slash cannot exceed what remains of the captured amount after earlier slashes against the same snapshot, and "Across restaking Networks, one Network's slash can reduce what remains for the others" ([vault docs](https://docs.symbiotic.fi/core-modules/vaults); [slasher docs](https://docs.symbiotic.fi/modules/vault/slasher)). That last sentence is the cascade risk, kept but bounded: a vault that chooses restaking delegation accepts it.

For veto slashing the time left to execute is ([vault docs](https://docs.symbiotic.fi/core-modules/vaults)):

$$
E = \text{EPOCH} - V - (t_{\text{request}} - t_{\text{capture}})
$$

**Plain English:** the guarantee lasts one epoch from the snapshot; the network spends some of it noticing the fault and filing, the resolver gets $V$ to object, and whatever is left is the window to execute. **Example:** a 7-day epoch, a 2-day veto period and a request filed 1 day after capture leave $7 - 2 - 1 = 4$ days. A network that needs 6 days to detect a fault cannot slash at all in such a vault, which is why the docs say the epoch must be long enough to fit detection, veto and execution ([slasher docs](https://docs.symbiotic.fi/modules/vault/slasher)).

```mermaid
sequenceDiagram
    participant N as Network middleware
    participant S as Vault slasher (veto)
    participant R as Resolver
    participant B as Burner
    Note over N,S: t0 capture operator stake (guaranteed for 1 epoch)
    N->>S: requestSlash(operator, amount, t0)
    S->>S: check amount <= remaining guarantee for t0
    S-->>R: veto window V opens
    alt resolver vetoes
        R->>S: veto
        S-->>N: slash cancelled
    else no veto before deadline
        N->>S: executeSlash (before t0 + epoch)
        S->>B: hand over slashed collateral
    end
```

### Cosmos Interchain Security: Replicating a Validator Set

*Before restaking markets, the Cosmos Hub lent its whole validator set to "consumer" chains. It is the cleanest case of shared security, and in 2026 it is being switched off.*

Under Interchain Security the Hub is the **provider**: its validators "also validate consumer chains", and consumers "pay for the security by distributing a portion of the consumer chain revenue to Hub token holders". With **top-N**, validators in the top N% of voting power must run the consumer chain; with **opt-in** (partial set security), only validators that choose to must ([Cosmos Hub docs](https://docs.cosmos.network/hub/v25/interchain-security/README)). Hub validators take on equivocation risk on each consumer chain they run ([Cosmos forum](https://forum.cosmos.network/t/remove-ics-from-the-cosmos-hub-software-upgrades-to-follow/16682)), so a consumer borrows the Hub's stake much as an AVS borrows Ethereum's.

The February 2026 proposal to remove it is the best post-mortem available: "there is no meaningful demand for new consumer chain creation"; consumer chains did not earn enough to cover the cost of validating them; validators ran extra infrastructure for a fraction of staking rewards and took on equivocation risk "with little benefit"; and the module's ties to CometBFT internals slowed Hub performance work ([Cosmos forum](https://forum.cosmos.network/t/remove-ics-from-the-cosmos-hub-software-upgrades-to-follow/16682)). Babylon, which lets Bitcoin holders stake BTC for other chains with slashing by key extraction, is a different route to the same goal; see [[Accountability and BFT Forensics]].

### Liquid Restaking Tokens

*Liquid restaking tokens (LRTs) let a protocol restake on users' behalf and hand back a tradable token. They add a liquidity layer on top of the slashing layer, and the token can lose its peg long before any slash happens.*

An LRT protocol takes deposits, restakes them through EigenLayer or Symbiotic, picks operators, and issues a token. The token's value depends on the protocol's ability to redeem it, which depends on withdrawal queues (14 days on EigenLayer, plus Ethereum's own exit queue for native ETH). When holders rush for the exit, the market price can fall far below the backing: Renzo's ezETH "dipped 18.3% to about $2,642 within the matter of minutes" on Apr 24, 2024, and some trackers showed it near $700, after its token's airdrop terms upset holders ([The Block](https://www.theblock.co/news/business/2024-04-24-renzos-ezeth-depegs-18-3-following-rez-tokenomics-announcement-on-binance-290709)). Lending markets that accept LRTs as collateral turn that into liquidations, so restaking risk reaches people who never restaked. The largest case came on April 18, 2026, when 116,500 unbacked rsETH released by a forged bridge message were used to borrow Aave's WETH, freezing withdrawals for lenders who had never held it ([[Liquid Staking and Stake Concentration#Two Oracles, Two Ways to Fail|how pricing let it through]]).

### Dedicated Collateral: The URC's ETH-Only Design

*Ethereum's preconfirmation community chose not to build on restaking: its shared registry takes plain ETH and leaves restaking to optional extensions.*

[[Based Preconfirmations and Proposer Lookahead|Preconfirmations]] need proposers to post slashable collateral. The Universal Registry Contract (URC) lists "Only ETH for deposits" as a design principle and has "No dependence on any external code (especially restaking platforms)"; each protocol's slashing rule is signed EVM bytecode shared off-chain ([Fabric](https://eth-fabric.github.io/website/development/l1-components/urc)). The unified-registry proposal behind it "explicitly avoid[s] integration with any restaking protocol", preferring "credibly neutral collateral (raw ETH)" that gives users a simple lower bound on what backs a promise; restaked collateral can still be supported through extensions ([mteam](https://hackmd.io/@mteam/unfiedpreconfregistry)).

The SoK gives the reason in systems terms. A protocol designs its slashing rules "assuming all of the deposited collateral is available for slashing", which fails "if collateral in one protocol can be reduced without slashing or withdrawing from that protocol", exactly what restaking allows; so "dedicated collateral used by preconfers to register is less risky for the preconf protocol than restaked collateral" ([SoK, arXiv 2510.02947](https://arxiv.org/html/2510.02947)). The price is capital: a proposer must lock new ETH rather than reuse its validator stake.

## ***Where It Is Now***

---

*As of December 19, 2026: slashing works on both main platforms, but most of the money has left, the Cosmos version is being retired, and the first contested redistributable slash showed the new risk in practice. Research has moved from "is pooling safe" to how to price and bound the overlap.*

| Signal | Figure or event | Source |
|---|---|---|
| EigenCloud (EigenLayer) TVL | $5.10B, down from $22.06B on Aug 14, 2025 | DefiLlama via [The Defiant, Aug 6, 2026](https://thedefiant.io/news/defi/etherfi-removes-restaking-from-weeth-nearing-full-eigenlayer-exit) |
| Symbiotic TVL | $342.8M, down from $2.70B in Dec 2024 | same |
| Liquid restaking deposits | Peaked at $18.3B in Dec 2024 and have contracted since | same |
| ether.fi | weETH is now a plain liquid staking token; restaking only in weETHs, built on Symbiotic; under 1% of ether.fi's assets still on EigenLayer, down from about half in early 2026 | same |
| Cosmos Interchain Security | Hub voting to block new consumer chains, then remove the module; all consumers except Stride and Elys already offboarded | [Cosmos forum, Feb 20, 2026](https://forum.cosmos.network/t/remove-ics-from-the-cosmos-hub-software-upgrades-to-follow/16682) |

- **Why the money left.** ether.fi's CEO wrote that "it was just a bit too early" and that restaking "will come back in one form or another"; the Defiant ties the contraction to incentives drying up since Dec 2024 ([The Defiant](https://thedefiant.io/news/defi/etherfi-removes-restaking-from-weeth-nearing-full-eigenlayer-exit)). The Cosmos reasons are the same in a different form: services did not pay enough to cover validators' costs ([Cosmos forum](https://forum.cosmos.network/t/remove-ics-from-the-cosmos-hub-software-upgrades-to-follow/16682)). The economics in [[#The Problem|The Problem]] cut both ways: borrowing security is cheaper than raising it only if the lender accepts less than the extra risk is worth.
- **A contested redistributable slash.** A May 2026 thread on the EigenLayer forum, started by affected delegators, says an AVS called EigenYields used redistributable slashing on Mar 29, 2026 to move delegators' funds into its own vaults "without delegator consent"; an account posting as the AVS says it announced the move and later issued receipt tokens; the delegator who opened the thread later reported claiming and redeeming those tokens and wrote that "The process worked as EigenYields promised"; a September reply citing on-chain data puts the total near $74M rather than the "~250M" claimed. I found no Eigen Labs statement, so treat the details as unconfirmed ([EigenLayer forum](https://forum.eigenlayer.xyz/t/eigenyields-yield-avs-slashed-250m-on-march-29-2026-delegator-funds-redirected-to-vaults-via-redistributable-slashing/14799)). Whatever the facts, it is the failure mode the redistribution docs warn about: slashing that pays someone is an incentive to slash.
- **Preconfirmations went the other way.** Taiko's planned permissionless preconfirmations register through the ETH-only URC rather than a restaking platform (see [[Based Preconfirmations and Proposer Lookahead]]).
- **Research.** The 2024 to 2025 papers above (cascades, pricing, elastic allocation, Sybil impossibility) are the current theory; I found no 2026 paper that changes their conclusions.

## ***Trade-offs & Open Problems***

---

*Every design sits between capital efficiency and isolation. The open problems are the faults slashing cannot prove, the incentives redistribution creates, and the base chain's exposure.*

| Design | Capital efficiency | Cross-service contagion | Who bears an unfair slash | Example |
|---|---|---|---|---|
| Dedicated collateral per service | Lowest: new money per service | None | That service's stakers | URC (ETH-only), ePBS builder stake |
| Restaking with unique stake | Medium: one deposit, split into exclusive slices | Low: slices are disjoint; operators shared | Stakers delegating to that operator | EigenLayer since Apr 2025 |
| Restaking with shared slices | High: one deposit backs many services | High: one slash shrinks every service's backing | Everyone in the vault | Symbiotic restaking delegators, EigenLayer's original design |
| Elastic allocation | High, with stretching after losses | Bounded by design | Spread across remaining allocations | Research ([Bar-Zur, Eyal](https://arxiv.org/abs/2503.00170)) |
| Replicated validator set | High for the consumer, costly for validators | Equivocation risk carried by the provider's validators | Provider's validators | Cosmos ICS (being removed) |

Open problems:

- **Pricing overlap.** $\gamma$-slack is safe but expensive; incentive-based rebalancing is cheaper but depends on operators reacting in time ([Chitra and Pai](https://arxiv.org/abs/2408.00928)). No production system enforces a network-wide margin; each service checks only itself, and the local conditions that would make that sufficient are stronger than what services check today ([Durvasula and Roughgarden](https://arxiv.org/abs/2407.21785)).
- **Unprovable faults.** Most valuable services (oracles, bridges, off-chain compute) fail in ways that are not signed equivocation. Subjective slashing shifts trust from the stake to whoever decides the slash; vetoes and resolvers move it again ([[Subjective Slashing and Dispute Resolution#The Designs Side by Side|six designs compared]]). See [[Accountability and BFT Forensics]] for what can be proven.
- **Redistribution incentives.** Burning deters; redistribution compensates but makes slashing profitable for the recipient. Immutable recipients and opt-in flags limit the damage, not the incentive.
- **Delegation hides risk.** Stakers choose operators; operators choose services; allocation delays are set by operators. A staker who does not monitor can be exposed to services they never chose for up to the withdrawal delay.
- **Base-layer exposure.** Native restaking puts validator withdrawal credentials under a restaking contract ([EigenPodManager docs](https://github.com/Layr-Labs/eigenlayer-contracts/blob/dev/docs/core/EigenPodManager.md)). If restaking concentrates validators on the same operators and software, one bug that makes them equivocate on Ethereum is punished by [[Proof-of-Stake Consensus|Ethereum's correlation penalty]] as if it were a coordinated attack. Buterin's line, that applications must not expect Ethereum to fork to fix them, is a social rule, not a protocol one ([Buterin](https://vitalik.eth.limo/general/2023/05/21/dont_overload.html)).
- **Sybils.** Splitting one operator into many identities can change who is slashed and by how much; no slashing rule prevents both kinds of splitting attack ([Chitra, Penna, Schneider](https://arxiv.org/pdf/2509.18338)).

## ***Resources***

---

*Start with the EigenLayer whitepaper for the pooled-security argument and its own counterexample, then Durvasula and Roughgarden for why "secure" is not "robust", then the platform docs for what shipped.*

**Papers**

- [EigenLayer: The Restaking Collective](https://docs.eigencloud.xyz/html/EigenLayer_WhitePaper-converted-xodo.html) (Eigen Labs, 2023): pooled security, sufficient condition, veto committee, collusion example.
- [Robust Restaking Networks](https://arxiv.org/abs/2407.21785) (Durvasula, Roughgarden; ITCS 2025): restaking graph, cascades, $\gamma$-slack, local guarantees.
- [How much should you pay for restaking security?](https://arxiv.org/abs/2408.00928) (Chitra, Pai, 2024): reward-based bounds on cascades.
- [Elastic Restaking Networks](https://arxiv.org/abs/2503.00170) (Bar-Zur, Eyal, 2025).
- [On Sybil-proofness in Restaking Networks](https://arxiv.org/pdf/2509.18338) (Chitra, Penna, Schneider, 2025).
- [SoK on preconfirmations](https://arxiv.org/html/2510.02947) (2025): restaked versus dedicated collateral, cascading slashes.

**Platform docs**

- EigenLayer: [unique stake](https://docs.eigencloud.xyz/eigenlayer/concepts/slashing/unique-stake), [magnitudes](https://docs.eigencloud.xyz/eigenlayer/concepts/operator-sets/strategies-and-magnitudes), [allocation and deallocation](https://docs.eigencloud.xyz/eigenlayer/concepts/operator-sets/allocation-deallocation), [safety delays](https://docs.eigencloud.xyz/eigenlayer/reference/safety-delays-reference), [slashing](https://docs.eigencloud.xyz/eigenlayer/concepts/slashing/slashing-concept), [redistribution](https://docs.eigencloud.xyz/eigenlayer/concepts/slashing/redistribution), [stake risks](https://docs.eigencloud.xyz/eigenlayer/concepts/slashing/slashable-stake-risks), [EigenPodManager](https://github.com/Layr-Labs/eigenlayer-contracts/blob/dev/docs/core/EigenPodManager.md).
- Symbiotic: [vaults](https://docs.symbiotic.fi/core-modules/vaults), [slasher](https://docs.symbiotic.fi/modules/vault/slasher), [resolvers](https://docs.symbiotic.fi/core-modules/resolvers).
- [Cosmos Hub Interchain Security](https://docs.cosmos.network/hub/v25/interchain-security/README).
- [Universal Registry Contract](https://eth-fabric.github.io/website/development/l1-components/urc) (Fabric) and [mteam's unified registry proposal](https://hackmd.io/@mteam/unfiedpreconfregistry).

**Positions and history**

- [Don't overload Ethereum's consensus](https://vitalik.eth.limo/general/2023/05/21/dont_overload.html) (Buterin, May 2023).
- [Slashing goes live](https://www.eigenlabs.org/blog/slashing-goes-live/) (Eigen Labs, Apr 2025); [Redistribution is live](https://forum.eigenlayer.xyz/t/redistribution-is-live-on-mainnet-now/14676) (Jul 2025); [Symbiotic arrives on mainnet](https://resources.symbiotic.fi/symbiotic-arrives-on-mainnet) (Jan 2025).
- [Remove ICS from the Cosmos Hub](https://forum.cosmos.network/t/remove-ics-from-the-cosmos-hub-software-upgrades-to-follow/16682) (Feb 2026).
- The Block on [EigenLayer's 2023 launch](https://theblock.co/news/ecosystems/2023-06-14-eigenlayer-goes-live-on-ethereum-with-initial-17-million-deposit-limit-234627), [the 2024 operator launch](https://www.theblock.co/post/287435/eigenlayer-restaking-platform-and-eigenda-data-availability-layer-debut-on-ethereum-mainnet) and [the ezETH depeg](https://www.theblock.co/news/business/2024-04-24-renzos-ezeth-depegs-18-3-following-rez-tokenomics-announcement-on-binance-290709); The Defiant on [ether.fi and 2026 TVL](https://thedefiant.io/news/defi/etherfi-removes-restaking-from-weeth-nearing-full-eigenlayer-exit).

## ***Related Notes***

---

*The consensus whose stake is being reused, the evidence that makes slashing possible, and the Ethereum protocols that chose dedicated collateral instead.*

- [[Validator Reward Design and Anti-Correlation Penalties]] — what the base layer pays, and proposals to price correlated outages.
- [[Proof-of-Stake Consensus]] — the base layer: stake-weighted quorums, Ethereum's slashing and correlation penalty, withdrawal and churn limits.
- [[Liquid Staking and Stake Concentration]] — the plain staking tokens underneath, their exit queue, and depegs compared.
- [[Accountability and BFT Forensics]] — which faults leave slashable evidence; Babylon's key-extraction slashing for Bitcoin staking.
- [[Based Preconfirmations and Proposer Lookahead]] — preconfer collateral, the URC and the SoK's cascading-slash warning.
- [[Enshrined Proposer-Builder Separation]] — builders as a separately staked role with their own deposit.
- [[Weighted and Dynamic Quorums]] — quorum overlap when votes carry weights.
- [[Byzantine Fault Tolerance]] — the thresholds ($\alpha$) a restaked service inherits.
- [[Data Availability Sampling]] — the job EigenDA, the first restaked service, does.
- [[Zonal Isolation and Cell-Based Architecture]] — the same isolation-versus-efficiency trade-off in infrastructure: shared capacity is cheap until one failure spreads.
- [[Intent-Based Interop and Solvers]] — solver bonds (CoW) and EIL's per-network L1 stake, and Across's UMA-arbitrated bundles.
- [[Optimistic Oracles and Challenge Windows]] — UMA's bonded proposals and token-holder vote, one of the resolvers a Symbiotic network can pick.
- [[Prediction Market Resolution]] — cost of corruption worked out for a real token vote.
- [[Upgradeable Contracts and Admin Keys]] — why Symbiotic's non-upgradeable core is a security choice, and what an upgrade path adds to the trust list.
- [[Subjective Slashing and Dispute Resolution]] — who judges faults with no proof: committees, arbitrators, juries and token forks.
- [[DAO Governance Attacks]] — cost against profit for buying a vote, and how veto councils fail or get disputed.
- [[Bribery and Commitment Attacks on Consensus]] — restaked ETH as collateral that makes a proposer's threat believable.
- [[Verifier's Dilemma and Watcher Incentives]] — watchtowers paid from restaked deposits, and why paying per identity buys copies.
- [[Peer Prediction and Truthful Reporting]] — paying operators for reports that no proof can check, and why several identities break it.
- [[Rational Fault Tolerance]] — keeping the loot below the stake inside one chain, by limiting what becomes final.
- Planned: [[Cross-Chain Bridge Security]], [[Distributed Validator Technology]].
