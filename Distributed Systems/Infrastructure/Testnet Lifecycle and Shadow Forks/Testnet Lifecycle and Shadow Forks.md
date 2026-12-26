---
aliases:
  - Testnet Lifecycle
  - Shadow Forks
  - Mainnet Shadow Forks
  - Ethereum Testnets
  - Devnets
tags:
  - distributed-systems
  - infrastructure
  - testing
  - deployment
  - blockchain
  - ethereum
  - proof-of-stake
status: complete
sources:
  - https://blog.ethereum.org/2026/08/17/plataberget-testnet
  - https://blog.ethereum.org/2025/03/18/hoodi-holesky
  - https://blog.ethereum.org/2025/09/01/holesky-shutdown-announcement
  - https://blog.ethereum.org/2025/09/26/fusaka-testnet-announcement
  - https://blog.ethereum.org/2025/03/05/sepolia-pectra-incident
  - https://blog.ethereum.org/2026/10/22/glamsterdam-hoodi-delay
  - https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule
  - https://blog.ethereum.org/category/protocol
  - https://ethereum.org/developers/docs/networks/
  - https://notes.ethereum.org/@parithosh/shadowfork-tutorial
  - https://notes.ethereum.org/@ethpandaops/testing-overview-doc
  - https://notes.ethereum.org/@ethpandaops/glamsterdam-devnet-9
  - https://notes.ethereum.org/@ethpandaops/glamsterdam-devnet-11
  - https://notes.ethereum.org/@ethpandaops/post-finality-path-forward-holesky
  - https://notes.ethereum.org/@ethpandaops/hoodi
  - https://notes.ethereum.org/@parithosh/mekong-deprecation
  - https://notes.ethereum.org/@marioevz/pectra-mainnet-testing
  - https://mariusvanderwijden.github.io/blog/2025/03/08/Sepolia
  - https://ethereum-magicians.org/t/proposal-predictable-ethereum-testnet-lifecycle/11575
  - https://etherworld.co/sepolias-sunset-ethereum-plots-testnet-replacement-with-parallel-run/
  - https://www.theblock.co/news/ecosystems/2022-04-12-ethereum-largely-passes-first-major-test-for-proof-of-stake-141609
  - https://dev.coindesk.com/tech/2022/07/27/ethereums-mainnet-shadow-fork-10-goes-live-ahead-of-september-merge
  - https://www.theblock.co/amp/post/344994/ethereum-researchers-look-to-prevent-major-delay-of-networks-next-pectra-upgrade-after-testnet-mishaps-core-devs-say
  - https://hotfix.coindesk.com/tech/2025/03/17/hello-hoodi-ethereum-welcomes-a-new-testnet
  - https://blockworks.com/news/ethereum-holesky-testnet-launch-failed
  - https://cryptobriefing.com/ethereum-glamsterdam-upgrade-october-test/
  - https://thedefiant.io/news/blockchains/ethereum-s-glamsterdam-goes-live-on-final-testnet
  - https://thedefiant.io/news/blockchains/ethereum-targets-jan-26-for-glamsterdam-mainnet-upgrade
  - https://github.com/ethereum/consensus-specs/blob/master/specs/electra/beacon-chain.md
  - https://sigmaprime.io/blog/pectra-holesky-incident/
  - https://prysm.offchainlabs.com/docs/resources/mainnet-postmortems/
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#A Ladder of Networks|A Ladder of Networks]]
    - [[#What a Testnet Can and Cannot Copy|What a Testnet Can and Cannot Copy]]
    - [[#Why Testnets Wear Out|Why Testnets Wear Out]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Devnets|Devnets]]
    - [[#Sizing a Devnet Like Mainnet|Sizing a Devnet Like Mainnet]]
    - [[#Shadow Forks|Shadow Forks]]
    - [[#Short-Lived Public Testnets|Short-Lived Public Testnets]]
    - [[#Long-Lived Public Testnets|Long-Lived Public Testnets]]
    - [[#The Fork Schedule|The Fork Schedule]]
    - [[#After Mainnet|After Mainnet]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Ethereum can't roll a protocol upgrade out to 1% of nodes first: every node must switch at the same block. So the staged rollout happens across networks instead, from throwaway devnets to shadow forks of real chain state, to short public testnets, to the long-lived testnets, and only then mainnet.*

- **What it is.** A ladder of test networks, each closer to mainnet than the last: **devnets** (days to weeks, run by client teams and ethPandaOps), **shadow forks** (a few nodes split off a real chain and fork early, keeping its real state), **short-lived public testnets** (Mekong for Pectra in 2024, Platåberget for Glamsterdam in 2026), and the **long-lived public testnets** (Sepolia for apps, Hoodi for validators). Each network is itself built, used up and retired on a schedule.
- **Why it matters.** A hard fork is an all-at-once change to a replicated state machine; the testnet ladder is how Ethereum gets the safety of a [[Safe Configuration Rollout|staged rollout]] without one. Testnets have caught real failures: the Holesky Pectra misconfiguration of Feb 2025 ([Sigma Prime](https://sigmaprime.io/blog/pectra-holesky-incident/)) and the Sepolia deposit-log failure a week later ([Marius van der Wijden](https://mariusvanderwijden.github.io/blog/2025/03/08/Sepolia)).
- **The lifecycle problem.** A test network decays: its ETH gets hoarded (Goerli), a long outage leaves its exit queue full for a year or more (Holesky), and it drifts away from mainnet. Ethereum replaced Holesky with Hoodi in Mar 2025 and shut Holesky down after Fusaka ([EF blog, Mar 18, 2025](https://blog.ethereum.org/2025/03/18/hoodi-holesky); [EF blog, Sep 1, 2025](https://blog.ethereum.org/2025/09/01/holesky-shutdown-announcement)).
- **Where it is now (Dec 19, 2026).** Glamsterdam went devnets → Platåberget (Aug) → a 1,000-node non-finality devnet with 3,000,000 exited validators at genesis (Sep) → Sepolia (Oct 6) → Hoodi (Dec 15, after an October postponement), with mainnet targeted for Jan 26, 2027 ([EF blog](https://blog.ethereum.org/category/protocol); [devnet-9 spec](https://notes.ethereum.org/@ethpandaops/glamsterdam-devnet-9); [The Defiant](https://thedefiant.io/news/blockchains/ethereum-targets-jan-26-for-glamsterdam-mainnet-upgrade)).

## ***The Problem***
---
*Most staged rollouts limit damage by changing a small slice of the fleet first. A consensus protocol upgrade can't do that, so the only way to limit damage is to rehearse on other networks that look enough like the real one.*

- **No canary on the real network.** In a web service, [[Safe Configuration Rollout]] sends a change to one cell, then a region, watching health at each step. A hard fork changes the rules of a [[Replication|replicated state machine]]: a node that upgrades early or late rejects the others' blocks and leaves the network. Activation is a fixed epoch or timestamp for everyone.
- **Bugs hide in state, scale and people.** Spec tests and [[Differential Testing of Consensus Clients|differential testing]] check that clients compute the same answers on given inputs. They can't show what happens with mainnet's state size, a million validators, real contracts, a misconfigured deployment or an operator who upgraded only one of their two clients. Prysm's Dec 4, 2025 bug had been on testnets for a month without its trigger firing ([Prysm post-mortems](https://prysm.offchainlabs.com/docs/resources/mainnet-postmortems/)).
- **Test networks are infrastructure too.** Each public testnet is run by client teams, infrastructure providers, staking operators and app developers. Breaking or replacing one moves work onto all of them, and a testnet that has drifted far from mainnet stops being a good rehearsal.

## ***Foundations***
---
*Three ideas: a ladder of networks where each rung trades control for realism; the list of things a testnet can and can't copy from mainnet; and why every testnet eventually has to be retired.*

### A Ladder of Networks

| Rung | Who runs validators | Lifetime | State | What it catches |
|---|---|---|---|---|
| Local / Kurtosis network | One developer, YAML-defined | Minutes | Empty | Interop basics, "semi-reproducible tests both locally and at scale" ([ethPandaOps testing overview](https://notes.ethereum.org/@ethpandaops/testing-overview-doc)) |
| Devnet | ethPandaOps and client teams | Days to weeks | Synthetic, can be made large | Spec and interop bugs, fork transitions, chaos scenarios |
| Shadow fork | ethPandaOps, a handful of nodes | Days | Real (copied from a live chain) | Upgrade bugs under real state and real transactions |
| Short-lived public testnet | Small, publicly joinable set | A few months | New | Tooling, wallets, staking setups before the big testnets |
| Long-lived public testnet | Permissioned (Sepolia) or open (Hoodi) | Years | Years of real use | Operator upgrades, apps, the full validator lifecycle |
| Mainnet | Everyone | Forever | Real | What all of the above missed |

```mermaid
flowchart LR
    A[Spec tests and Hive] --> B[Devnets<br/>devnet-0 ... devnet-N]
    B --> C[Shadow forks<br/>of mainnet or a testnet]
    B --> D[Short-lived public testnet<br/>Mekong, Platåberget]
    C --> E[Sepolia<br/>apps, permissioned validators]
    D --> E
    E --> F[Hoodi<br/>validators, open set]
    F --> G[Mainnet]
```

The rungs aren't strictly in order: shadow forks and devnets run alongside each other, and a bad result on any rung sends the fork back down (Holesky in 2025, Hoodi in 2026).

### What a Testnet Can and Cannot Copy

| Property | Devnet | Shadow fork | Public testnet |
|---|---|---|---|
| Client code | Yes | Yes | Yes |
| Validator count | Chosen at genesis | Chosen at genesis | Grows over years |
| Execution state (contracts, storage) | Synthetic | Real, at fork point | Real for that network, not mainnet's |
| Transactions | Spammers | Real ones still gossiped from the source chain for "a few days" ([shadow fork tutorial](https://notes.ethereum.org/@parithosh/shadowfork-tutorial)) | Real users of the testnet |
| Operators and their mistakes | No | No | Yes |
| Economic stakes | None | None | None |

**In plain English:** no rung copies everything. Shadow forks are the only way to see mainnet's own state, but they have no outside operators; public testnets have outside operators but their own, different state. The [[Non-Finality Resilience Testing]] note gives the most important gap: nobody has seen days of non-finality on a network with mainnet's state, peers and value.

### Why Testnets Wear Out

A test network decays in three ways:

1. **Its currency gets scarce or hoarded.** Goerli had a capped supply of test ETH that was hoarded, which made testing harder; Holesky was created partly to fix that ([Blockworks, Sep 2023](https://blockworks.com/news/ethereum-holesky-testnet-launch-failed)).
2. **Its validator queues fill.** Validators enter and leave through a rate-limited *churn*. After Electra the per-epoch limit on activations and exits is measured in ETH ([consensus specs, Electra](https://github.com/ethereum/consensus-specs/blob/master/specs/electra/beacon-chain.md)):

$$
\text{churn} = \min\!\Big(256\ \text{ETH},\ \max\big(128\ \text{ETH},\ \tfrac{\text{total active stake}}{65{,}536}\big)\Big)\ \text{per epoch}
$$

**In plain English:** on any large network at most 256 ETH can exit per epoch, so a queue drains at about 256 × 225 = 57,600 ETH per day. **Worked example:** if an outage leaves 21 million ETH waiting to exit, the queue takes 21,000,000 / 57,600 ≈ 365 days. During that year nobody can test exiting a validator in a reasonable time, which is what happened to Holesky after its 2025 inactivity leak: the EF said exits would take "about one year" ([EF blog](https://blog.ethereum.org/2025/03/18/hoodi-holesky)) and ethPandaOps said the queue was "full for the next ~1.5 years" ([ethPandaOps](https://notes.ethereum.org/@ethpandaops/post-finality-path-forward-holesky)). (The 21M figure is this note's illustration, not Holesky's actual queue.)

3. **It drifts from mainnet.** Its state, client mix and validator count stop matching mainnet's, so a pass there means less each year.

The 2022 *Predictable Ethereum Testnet Lifecycle* proposal answered this with a schedule: a new testnet every two years, four years of life plus up to one year of long-term support, and "at least two public testnets" always available ([q9f, Ethereum Magicians, Nov 2, 2022](https://ethereum-magicians.org/t/proposal-predictable-ethereum-testnet-lifecycle/11575)).

## ***How We Got Here***
---
*The ladder grew out of the Merge, where shadow forks were invented; it was then tested by two broken testnets in a single week in 2025, which produced Hoodi and the habit of short public testnets.*

```mermaid
timeline
    title Testnets and shadow forks
    2022 : First mainnet shadow fork (Apr 11) : Tenth mainnet shadow fork (Jul 27) : Testnet lifecycle proposal (Nov)
    2023 : Holesky launch fails (Sep 15), then relaunches
    2024 : Mekong, first short-lived public testnet (Nov 7)
    2025 : Holesky Pectra incident (Feb 24) : Sepolia Pectra incident (Mar 5) : Hoodi launches (Mar 17) : Fusaka on Holesky, Sepolia, Hoodi (Oct) : Holesky shut down
    2026 : Platåberget (Aug 20 fork) : devnet-9, 1,000 nodes (Sep 1) : Sepolia (Oct 6) : Hoodi (Dec 15)
```

- **2022, the Merge invents shadow forks.** On Apr 11, 2022 a few nodes split off mainnet and switched to proof of stake on their own, producing blocks at about 13-second intervals; Parithosh Jayanthi reported "minor issues" in Nethermind and Besu ([The Block, Apr 12, 2022](https://www.theblock.co/news/ecosystems/2022-04-12-ethereum-largely-passes-first-major-test-for-proof-of-stake-141609)). The tenth mainnet shadow fork went live on Jul 27, 2022, ahead of the Goerli merge, "the final testnet hard fork before the real Ethereum Merge" ([CoinDesk, Jul 27, 2022](https://dev.coindesk.com/tech/2022/07/27/ethereums-mainnet-shadow-fork-10-goes-live-ahead-of-september-merge)).
- **Nov 2022, a lifecycle policy.** The two-year cadence proposal set planned dates: Goerli EOL in 2023, Sepolia EOL Q4 2026, Holesky to launch Q4 2023 and end Q4 2028 ([Ethereum Magicians](https://ethereum-magicians.org/t/proposal-predictable-ethereum-testnet-lifecycle/11575)).
- **Sep 2023, Holesky.** Meant to be larger than mainnet ("We need to launch Holesky with such a large number of validators", Parithosh Jayanthi); its first launch on Sep 15 "failed to launch due to a misconfiguration and will require a relaunch" ([Blockworks](https://blockworks.com/news/ethereum-holesky-testnet-launch-failed)).
- **Nov 2024, Mekong.** A short-lived public testnet for Pectra, aimed at wallets and stakers; deprecated Mar 7, 2025, once Pectra was live on Sepolia and Holesky ([Mekong deprecation](https://notes.ethereum.org/@parithosh/mekong-deprecation)).
- **Feb to Mar 2025, two testnets break in a week.** On Holesky, three execution clients shared a misconfigured deposit contract address and accepted an invalid block that a supermajority then built on; it took about two weeks to finalize again (detail in [[Non-Finality Resilience Testing]]). On Sepolia on Mar 5, its *token-gated* deposit contract emitted an extra ERC-20 `transfer` log; every client followed EIP-6110 and rejected blocks with deposits, so nodes made empty blocks for hours, and an attacker kept it going with zero-value token transfers ([Marius van der Wijden](https://mariusvanderwijden.github.io/blog/2025/03/08/Sepolia)). The EF: "This issue is due to Sepolia's configuration and could not occur on the Ethereum mainnet" ([EF blog, Mar 5, 2025](https://blog.ethereum.org/2025/03/05/sepolia-pectra-incident)).
- **Mar 2025, choosing a replacement.** ethPandaOps listed four options: a new testnet, promote devnet-6, a Holesky shadow fork with a fresh validator set, or a hack to drain Holesky's queue faster ([ethPandaOps](https://notes.ethereum.org/@ethpandaops/post-finality-path-forward-holesky)). On the Mar 6 call one developer objected that "a shadow fork would only be a test, it wouldn't be a testnet" ([The Block, Mar 6, 2025](https://www.theblock.co/amp/post/344994/ethereum-researchers-look-to-prevent-major-delay-of-networks-next-pectra-upgrade-after-testnet-mishaps-core-devs-say)). Hoodi, a new testnet, launched on Mar 17, 2025 and forked to Pectra on Mar 26 ([CoinDesk](https://hotfix.coindesk.com/tech/2025/03/17/hello-hoodi-ethereum-welcomes-a-new-testnet); [EF blog](https://blog.ethereum.org/2025/03/18/hoodi-holesky)). Pectra reached mainnet at epoch 364032 on May 7, 2025 ([Pectra mainnet testing](https://notes.ethereum.org/@marioevz/pectra-mainnet-testing)).
- **Oct 2025, Holesky's last fork.** Fusaka hit Holesky on Oct 1, Sepolia on Oct 14 and Hoodi on Oct 28, each followed by two blob-parameter-only (BPO) forks about a week apart; "Fusaka will be the last network upgrade deployed to Holesky" ([EF blog, Sep 26, 2025](https://blog.ethereum.org/2025/09/26/fusaka-testnet-announcement)). Most of Holesky's nodes were shut down two weeks after Fusaka finalized there ([EF blog](https://blog.ethereum.org/2025/09/01/holesky-shutdown-announcement)).

## ***How It Works***
---
*Each rung has its own mechanics: devnets are configured, often oversized, from a genesis file; shadow forks are cut from a stalled copy of a live chain; public testnets are scheduled forks with announced epochs that operators must upgrade for.*

### Devnets

A devnet is a fresh network from a generated genesis: chosen clients, chosen validator keys (all held by ethPandaOps and client teams), and fork epochs set close to genesis. Kurtosis deploys them "to docker or kubernetes" from YAML ([ethPandaOps testing overview](https://notes.ethereum.org/@ethpandaops/testing-overview-doc)). Devnets are numbered and replaced as the spec changes: Glamsterdam ran from devnet-0 in Jun 2026 through at least devnet-11 in Sep. Each devnet usually has one job:

| Devnet | Genesis | Size | Purpose |
|---|---|---|---|
| glamsterdam-devnet-8 | 2026 | 84 nodes | Adversarial testing stays here ([devnet-11 spec](https://notes.ethereum.org/@ethpandaops/glamsterdam-devnet-11)) |
| glamsterdam-devnet-9 | Sep 1, 2026 | 1,000 nodes, 1,000,000 active validators | Clean fork from a large state, then non-finality ([devnet-9 spec](https://notes.ethereum.org/@ethpandaops/glamsterdam-devnet-9)) |
| glamsterdam-devnet-11 | Sep 14, 2026 | 84 nodes, 84,000 validators | "Happy-path fork-transition devnet for L2s" such as Lido, Optimism and Arbitrum; gas limit 60M → 200M ([devnet-11 spec](https://notes.ethereum.org/@ethpandaops/glamsterdam-devnet-11)) |

The fork epoch sits a day or two after genesis (epoch 225 on devnet-9, epoch 450 on devnet-11), so the network runs on the old rules long enough to have history, then forks.

### Sizing a Devnet Like Mainnet

Running a million validators costs machines; *registering* them costs only state. devnet-9 used this:

- 1,000,000 active validators (1,000 per node), plus **3,000,000 exited validators** injected at genesis through extra mnemonics with an exited status, for a registry of about 4,000,000 ([devnet-9 spec](https://notes.ethereum.org/@ethpandaops/glamsterdam-devnet-9)).
- `genesis.ssz` grew to about 560 MB, from 14.4 MB on devnet-8; total stake 32M ETH, from 2.7M.

**Why exited validators?** Many costs in a consensus client scale with the size of the validator registry (state size, hashing, epoch processing, checkpoint states), not with how many validators are signing. Exited entries make the state as big as a mature network's while only 1M keys need to run. The same trick helps [[Non-Finality Resilience Testing]], where state size is exactly what blows up. Hoodi's planning used a similar idea in reverse: one option was to "start with a bigger state than mainnet -> consolidate later -> big queue" ([Hoodi planning note](https://notes.ethereum.org/@ethpandaops/hoodi)).

### Shadow Forks

A shadow fork copies a live chain's real state and forks it early on a few nodes. The ethPandaOps tutorial's steps ([shadow fork tutorial](https://notes.ethereum.org/@parithosh/shadowfork-tutorial)):

```mermaid
sequenceDiagram
    participant Src as Source chain (mainnet or testnet)
    participant EL as ~10 nodes: execution clients
    participant CL as ~10 nodes: consensus clients
    participant Gen as Genesis generator
    EL->>Src: Sync fully (consensus by checkpoint sync)
    CL->>CL: Stop all at the same slot
    Note over EL: No new consensus messages,<br/>EL stalls at its head
    Gen->>EL: Read latest block via SHADOW_FORK_RPC
    Gen->>CL: New CL genesis: new validators,<br/>future genesis time, fork epochs,<br/>latest EL block as first payload
    CL->>CL: Wipe CL data, restart with --testnet-dir
    CL->>EL: At genesis time: build on the current head
    Note over EL,CL: First new block differs from the source chain,<br/>the fork has started
    Src-->>EL: Real transactions still arrive by gossip for a few days
```

- **What it keeps:** the execution layer's full state: every contract, storage slot and account, so an upgrade meets real data.
- **What it replaces:** the validator set. The tutorial also records a variant that keeps the finalized validator set and replaces the first 1.2M keys with keys ethPandaOps controls.
- **Hazard:** the two chains stay peered, so a transaction sent to the shadow fork "may leak" to the real chain. A shadow fork is a test run by the people running it, not a network others can join.
- **Speed-ups:** ethPandaOps' Snapshotter "takes a snapshot of an Ethereum node for quicker shadowforks" ([testing overview](https://notes.ethereum.org/@ethpandaops/testing-overview-doc)).

**Worked example (the Merge, 2022):** the first mainnet shadow fork on Apr 11 started around 12:00 UTC; its proof-of-stake chain made blocks about every 13 seconds and finalized, surfacing issues in two of the execution clients ([The Block](https://www.theblock.co/news/ecosystems/2022-04-12-ethereum-largely-passes-first-major-test-for-proof-of-stake-141609)). By Jul 27 there had been ten mainnet shadow forks, alongside the merges of the public testnets themselves.

### Short-Lived Public Testnets

Between private devnets and the big testnets sits a public network meant to live a few months. Platåberget, announced Aug 17, 2026, is "a short-term testnet aimed for testing changes by the community" ([EF blog](https://blog.ethereum.org/2026/08/17/plataberget-testnet)):

- **Genesis:** "relatively small but publically joinable"; the validator set was bootstrapped from public deposits (through the Dora explorer) plus some ETH given at genesis, rather than stake held by a few teams.
- **Fork:** Glamsterdam on Aug 20, with ePBS, block-level access lists, gas repricings toward a 200M gas target and larger contracts.
- **Audience:** dApp and wallet developers alongside infrastructure operators; tools that hardcode a maximum gas limit "will break".
- **End:** like Mekong, retired once the long-lived testnets carry the fork.

### Long-Lived Public Testnets

| Network | Role | Validators | Status (Dec 2026) |
|---|---|---|---|
| Sepolia | "Recommended default testnet for application development" | Permissioned, run by client and testing teams | Live; forked to Glamsterdam Oct 6, 2026 |
| Hoodi | Validators, staking operators, protocol upgrades | Open | Live since Mar 17, 2025; Glamsterdam Dec 15, 2026 |
| Ephemery | Short validator tests | Open | Resets to genesis every 28 days |
| Holesky | Was validators | Open | Deprecated Sep 2025 |

Sources: [ethereum.org networks page](https://ethereum.org/developers/docs/networks/) (updated Sep 23, 2026); [EF blog, Mar 18, 2025](https://blog.ethereum.org/2025/03/18/hoodi-holesky).

The roles follow from what goes wrong. Sepolia's permissioned validators keep it stable for apps, but that took a custom, token-gated deposit contract, which is what broke at Pectra. Hoodi's open set lets anyone test deposits, exits and consolidations, which only works while its queues stay short. Ephemery's resets make a queue impossible to fill.

### The Fork Schedule

For each public testnet the EF blog announces an activation epoch or timestamp and the client releases that support it; "only use a release whose notes explicitly confirm support for the scheduled Glamsterdam activation on Hoodi" ([EF blog, Dec 1, 2026](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule)). The eth-clients repository is described as "the authoritative source for testnet fork parameters" ([EtherWorld, Sep 2025](https://etherworld.co/sepolias-sunset-ethereum-plots-testnet-replacement-with-parallel-run/)).

**Worked example: Glamsterdam, 2026.**

| Date | Step | Source |
|---|---|---|
| Jun 16 | devnet-0 | [The Defiant](https://thedefiant.io/news/blockchains/ethereum-glamsterdam-final-devnet-200m-gas-limit-target) |
| Aug 20 | Platåberget forks | [EF blog](https://blog.ethereum.org/2026/08/17/plataberget-testnet) |
| Sep 1 | devnet-9: 1,000 nodes, non-finality | [devnet-9 spec](https://notes.ethereum.org/@ethpandaops/glamsterdam-devnet-9) |
| Sep 14 | devnet-11: rehearsal the Sepolia date depended on | [devnet-11 spec](https://notes.ethereum.org/@ethpandaops/glamsterdam-devnet-11); [Crypto Briefing](https://cryptobriefing.com/ethereum-glamsterdam-upgrade-october-test/) |
| Oct 6 | Sepolia forks | [EF blog](https://blog.ethereum.org/category/protocol) |
| Oct 22 | Hoodi (set for Oct 26) postponed "to allow for further investigation of interactions of EIP-8037 with mainnet smart contracts" | [EF blog](https://blog.ethereum.org/2026/10/22/glamsterdam-hoodi-delay) |
| Dec 15 | Hoodi forks at epoch 143,616 with no protocol changes, gas limit to 200M | [EF blog](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule) |
| Jan 26, 2027 | Mainnet target | [The Defiant](https://thedefiant.io/news/blockchains/ethereum-targets-jan-26-for-glamsterdam-mainnet-upgrade) |

The October pause shows a limit of testnets: the open question was how a gas change (EIP-8037, state creation gas) would treat contracts that exist on *mainnet*, which no testnet holds. Answering it needed mainnet's own contracts, not another fork.

### After Mainnet

The last rung is mainnet itself. After Pectra's mainnet fork finalized on May 7, 2025 (epoch 364034), developers sent real test transactions to mainnet with the EEST `execute` command, at about 0.0105 ETH, and ran consolidation, deposit and withdrawal requests against a live validator ([Pectra mainnet testing](https://notes.ethereum.org/@marioevz/pectra-mainnet-testing)). This is the same idea as verifying a production deploy with synthetic probes.

## ***Where It Is Now***
---
*As of December 19, 2026: Glamsterdam has passed every public testnet and waits for a mainnet date; Sepolia has outlived its planned end of life with no public successor yet; and devnets have grown to mainnet scale.*

- **Glamsterdam.** On Hoodi it forked and finalized on Dec 15, but with 13 missed slots in each of the first two epochs and participation falling from 93.5% to about 84% at the fork ([The Defiant](https://thedefiant.io/news/blockchains/ethereum-s-glamsterdam-goes-live-on-final-testnet)). Mainnet is targeted for Jan 26, 2027 ([The Defiant](https://thedefiant.io/news/blockchains/ethereum-targets-jan-26-for-glamsterdam-mainnet-upgrade)); see [[Enshrined Proposer-Builder Separation]].
- **Sepolia's end of life has passed on paper.** In Mar 2025 the EF gave Sepolia an expected end of life of Sep 30, 2026, Hoodi Sep 30, 2028, and said a Sepolia replacement was "expected to launch in March 2026" ([EF blog](https://blog.ethereum.org/2025/03/18/hoodi-holesky)). Developers later discussed running Sepolia and its replacement "side by side" for a grace period ([EtherWorld, Sep 19, 2025](https://etherworld.co/sepolias-sunset-ethereum-plots-testnet-replacement-with-parallel-run/)). Sepolia took Glamsterdam on Oct 6, 2026, and ethereum.org still calls it the recommended default (Sep 23, 2026). *I couldn't find an announcement of the replacement or a new Sepolia end date as of Dec 19, 2026.*
- **Devnets at mainnet scale.** devnet-9's 1,000 nodes and 4M-entry registry are the largest so far; scale is now a deliberate test input rather than a side effect of a testnet's age.
- **Lean Ethereum's own devnets.** The next consensus design runs on separate "lean" devnets (see [[Post-Quantum Signature Aggregation]] and [[Ebb-and-Flow Protocols and Dynamic Availability]]), a parallel ladder that will need its own path to a public testnet.

## ***Trade-offs & Open Problems***
---
*Every rung trades realism for control and cost, and each long-lived testnet is a shared resource that slowly stops looking like mainnet.*

- **Realism vs control.** Shadow forks have real state but no outside operators; public testnets have operators but not mainnet's state. The Hoodi pause over EIP-8037 and the Sepolia deposit-log bug are opposite failures: one needed mainnet data no testnet had, the other came from a testnet-only difference.
- **A testnet's differences cause their own bugs.** Sepolia's permissioning contract existed only to make Sepolia stable, and broke it. Each customization for stability is one more way the rehearsal differs from the show.
- **Scale vs cost.** Running mainnet-sized networks is expensive, hence exited-validator padding. Padding grows state, but not peers, bandwidth or real validator diversity.
- **Lifecycle vs migration pain.** Short lives keep testnets fresh; long lives save everyone migrations. The two-year cadence proposal tried to make the trade predictable, but actual retirements came from incidents (Holesky) and planned dates slipped (Sepolia).
- **Staggered vs combined testnet forks.** A combined release is simpler, but "if one network fails, the entire process risks delays"; staggering spreads risk but needs more coordination ([EtherWorld, ACDC #165](https://etherworld.co/sepolias-sunset-ethereum-plots-testnet-replacement-with-parallel-run/)).
- **Rare triggers.** A month on testnets didn't fire Prysm's Dec 2025 bug ([Prysm post-mortems](https://prysm.offchainlabs.com/docs/resources/mainnet-postmortems/)). Time on a testnet is not coverage; [[Deterministic Simulation Testing]] and [[Fault Injection and Chaos Engineering]] go after triggers directly.
- **Shadow fork isolation.** Shadow forks stay peered with the source chain, so test transactions can leak; isolating them more cuts off the real transactions that make them useful.

## ***Resources***
---
*The EF blog has every testnet announcement and lifecycle decision; ethPandaOps' notes have the devnet specs and shadow fork mechanics; the Holesky and Sepolia write-ups are the best case studies.*

- EF blog: [Platåberget](https://blog.ethereum.org/2026/08/17/plataberget-testnet) (Aug 17, 2026), [Hoodi and Holesky](https://blog.ethereum.org/2025/03/18/hoodi-holesky) (Mar 18, 2025), [Holesky shutdown](https://blog.ethereum.org/2025/09/01/holesky-shutdown-announcement) (Sep 1, 2025), [Fusaka testnets](https://blog.ethereum.org/2025/09/26/fusaka-testnet-announcement) (Sep 26, 2025), [Sepolia Pectra incident](https://blog.ethereum.org/2025/03/05/sepolia-pectra-incident), [Glamsterdam Hoodi delay](https://blog.ethereum.org/2026/10/22/glamsterdam-hoodi-delay) and [reschedule](https://blog.ethereum.org/2026/12/01/glamsterdam-hoodi-reschedule), [protocol announcements](https://blog.ethereum.org/category/protocol).
- [ethereum.org: Networks](https://ethereum.org/developers/docs/networks/).
- ethPandaOps: [shadow fork tutorial](https://notes.ethereum.org/@parithosh/shadowfork-tutorial), [testing overview](https://notes.ethereum.org/@ethpandaops/testing-overview-doc), [glamsterdam-devnet-9](https://notes.ethereum.org/@ethpandaops/glamsterdam-devnet-9), [glamsterdam-devnet-11](https://notes.ethereum.org/@ethpandaops/glamsterdam-devnet-11), [post-finality path forward for Holesky](https://notes.ethereum.org/@ethpandaops/post-finality-path-forward-holesky), [Hoodi planning](https://notes.ethereum.org/@ethpandaops/hoodi), [Mekong deprecation](https://notes.ethereum.org/@parithosh/mekong-deprecation).
- [Sepolia Pectra fork incident recap](https://mariusvanderwijden.github.io/blog/2025/03/08/Sepolia) (Marius van der Wijden, Mar 8, 2025) and [The Pectra Holesky Incident](https://sigmaprime.io/blog/pectra-holesky-incident/) (Sigma Prime).
- [Pectra mainnet testing](https://notes.ethereum.org/@marioevz/pectra-mainnet-testing) (Mario Vega).
- [Proposal: Predictable Ethereum Testnet Lifecycle](https://ethereum-magicians.org/t/proposal-predictable-ethereum-testnet-lifecycle/11575) (q9f, Nov 2022).
- [Consensus specs, Electra beacon chain](https://github.com/ethereum/consensus-specs/blob/master/specs/electra/beacon-chain.md) (churn limits).
- News: [first mainnet shadow fork](https://www.theblock.co/news/ecosystems/2022-04-12-ethereum-largely-passes-first-major-test-for-proof-of-stake-141609), [tenth shadow fork](https://dev.coindesk.com/tech/2022/07/27/ethereums-mainnet-shadow-fork-10-goes-live-ahead-of-september-merge), [Holesky launch failure](https://blockworks.com/news/ethereum-holesky-testnet-launch-failed), [Pectra shadow fork plan](https://www.theblock.co/amp/post/344994/ethereum-researchers-look-to-prevent-major-delay-of-networks-next-pectra-upgrade-after-testnet-mishaps-core-devs-say), [Hoodi launch](https://hotfix.coindesk.com/tech/2025/03/17/hello-hoodi-ethereum-welcomes-a-new-testnet), [Sepolia's sunset plan](https://etherworld.co/sepolias-sunset-ethereum-plots-testnet-replacement-with-parallel-run/), [Glamsterdam rehearsal](https://cryptobriefing.com/ethereum-glamsterdam-upgrade-october-test/), [Glamsterdam on Hoodi](https://thedefiant.io/news/blockchains/ethereum-s-glamsterdam-goes-live-on-final-testnet), [Jan 26 mainnet target](https://thedefiant.io/news/blockchains/ethereum-targets-jan-26-for-glamsterdam-mainnet-upgrade).

## ***Related Notes***
---
*The staged-rollout idea this adapts, the client testing that happens on these networks, and the fork being rehearsed now.*

- [[Safe Configuration Rollout]] — staged, health-gated rollout where a canary is possible; this note is what you do when it isn't.
- [[Differential Testing of Consensus Clients]] — the input-level tests that run before and alongside devnets and shadow forks.
- [[Non-Finality Resilience Testing]] — the Holesky 2025 incident and the non-finality devnets in detail.
- [[Shadow Traffic and Differential Testing]] — (planned) the web-service cousin of a shadow fork: real requests through new code.
- [[Executable Specifications as Test Oracles]] — the pyspec and EELS that generate the tests run before any devnet.
- [[Fault Injection and Chaos Engineering]] — Attacknet-style faults on devnets.
- [[Deterministic Simulation Testing]] — finding rare triggers that time on a testnet misses.
- [[Change Risk and Deployment Analytics]] — measuring how risky a change is before it ships.
- [[Proof-of-Stake Consensus]] — the validator lifecycle, churn and finality the testnets exercise.
- [[Inactivity Leak Attacks and Partition Safety]] — the leak that filled Holesky's exit queue.
- [[Liquid Staking and Stake Concentration]] — the same exit queue on mainnet, and EIP-8061's wider limit.
- [[Enshrined Proposer-Builder Separation]] — Glamsterdam's headline change, the fork on this ladder in 2026.
- [[Quick Slots and Slot Deadlines]] — the next timing change that will need the same ladder.
- [[Weak Subjectivity and Checkpoint Sync]] — (planned) checkpoint sync, which shadow fork nodes use to start.
- [[Reconfiguration]] — changing a replicated system's membership or rules while it runs.
- [[Consensus-Layer Performance Characterization]] — perf-devnets, bloatnet and network-limit devnets, and the consensus-layer perf-net that was never built.
- [[Network Simulation for Protocol Design]] — the step before a devnet: thousands of simulated nodes in Shadow (a simulator, unrelated to shadow forks).
