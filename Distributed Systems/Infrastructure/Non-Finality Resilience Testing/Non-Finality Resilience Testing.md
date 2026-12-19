---
aliases:
  - Non-Finality Testing
  - Long Non-Finality
  - Client Resilience Under Non-Finality
  - Non-Finality Devnets
tags:
  - distributed-systems
  - infrastructure
  - testing
  - chaos-engineering
  - consensus
  - blockchain
  - ethereum
  - proof-of-stake
status: complete
sources:
  - https://sigmaprime.io/blog/pectra-holesky-incident/
  - https://hackmd.io/@philknows/ByxcAAWnye
  - https://www.theblock.co/news/business/2025-03-11-ethereums-holesky-testnet-regains-finality-after-weeks-of-disruption-amid-pectra-testing-345622
  - https://blog.ethereum.org/2025/03/18/hoodi-holesky
  - https://blog.ethereum.org/2025/09/01/holesky-shutdown-announcement
  - https://ethresear.ch/t/cascading-network-effects-on-ethereums-finality/15871
  - https://blog.ethereum.org/2020/08/21/validated-why-client-diversity-matters
  - https://hackmd.io/@benjaminion/wnie2_200822
  - https://eth2book.info/latest/part2/incentives/inactivity/
  - https://arxiv.org/html/2404.16363v2
  - https://ethresear.ch/t/inactivity-leak-unveiled/19774
  - https://hackmd.io/@nixorokish/CL-hardening-summary
  - https://blog.ethereum.org/en/2025/06/19/checkpoint-4
  - https://blog.ethereum.org/en/2026/08/17/plataberget-testnet
  - https://notes.ethereum.org/@ethpandaops/glamsterdam-devnet-9
  - https://ethereum-magicians.org/t/all-core-devs-consensus-acdc-186-september-3-2026/29496
  - https://ethereum-magicians.org/t/all-core-devs-execution-acde-244-august-27-2026/29468
  - https://github.com/sigp/lighthouse/pull/8382
  - https://hackmd.io/@dicethedev/ryFx3knXMg
  - https://ethpandaops.io/posts/assertoor-introduction/
  - https://blog.trailofbits.com/2024/03/18/releasing-the-attacknet-a-new-tool-for-finding-bugs-in-blockchain-nodes-using-chaos-testing/
  - https://prysm.offchainlabs.com/docs/resources/mainnet-postmortems/
  - https://ethereum.org/roadmap/single-slot-finality/
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Finality Versus Liveness|Finality Versus Liveness]]
    - [[#The Inactivity Leak, in Numbers|The Inactivity Leak, in Numbers]]
    - [[#Why Non-Finality Makes Clients Heavier|Why Non-Finality Makes Clients Heavier]]
    - [[#The Feedback Loop|The Feedback Loop]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#What Breaks Inside a Client|What Breaks Inside a Client]]
    - [[#Worked Example: Holesky, February 2025|Worked Example: Holesky, February 2025]]
    - [[#The Scenario Catalog|The Scenario Catalog]]
    - [[#The Test Harnesses|The Test Harnesses]]
    - [[#Large Non-Finality Devnets|Large Non-Finality Devnets]]
    - [[#Recovery Tools Clients Grew|Recovery Tools Clients Grew]]
    - [[#What Counts as Passing|What Counts as Passing]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Ethereum is built to keep producing blocks when it can't finalize, but its client software was mostly tested on a chain that always finalizes. Non-finality resilience testing deliberately breaks finality on test networks to check that clients stay up, keep proposing and attesting, and help the chain recover rather than make it worse.*

- **What it is.** Testing consensus clients in the state where fewer than two thirds of stake agree on checkpoints, so [[Proof-of-Stake Consensus|Casper FFG]] stops finalizing while LMD-GHOST keeps extending the chain. Scenarios cut participation, split the network, add forks and buggy clients, then watch memory, disk, CPU and whether finality comes back.
- **Why it matters.** Without finality a client can't prune: every block, state and fork since the last finalized checkpoint stays "hot", and the inactivity leak changes every validator's balance each epoch. On Holesky in Feb 2025 that took Lighthouse's disk from about 20 GB to over 1 TB and caused out-of-memory crashes across clients ([Sigma Prime, Apr 8, 2025](https://sigmaprime.io/blog/pectra-holesky-incident/)).
- **How it's done.** Reproducible scenarios in the *Diamond* repo built on Kurtosis and Assertoor; chaos faults with Attacknet; short-lived non-finality devnets, the largest so far Glamsterdam devnet-9 with 1,000 nodes and 1,000,000 active validators ([ethPandaOps devnet-9 spec](https://notes.ethereum.org/@ethpandaops/glamsterdam-devnet-9)).
- **Where it is now (Dec 2026).** The client teams floated a target of "Recovery from ~10–20 epochs of non-finality with maximal forking" and acknowledged "we likely can't handle 10 today in a maximally forking scenario"; about 4 to 5 of 38 hardening items were done by April, "not top priority for any team" ([CL hardening summary, Apr 30, 2026](https://hackmd.io/@nixorokish/CL-hardening-summary)).

## ***The Problem***
---
*A chain that stops finalizing is supposed to be a degraded but working chain. In practice the degraded state is where client software is least tested, so the backstop meant to carry the network through an outage can become a second outage.*

- **Non-finality is designed to be survivable.** Gasper separates an *available* chain from a *finalized* prefix: blocks keep coming when more than a third of stake is offline, and the inactivity leak slowly drains the absent validators until the rest are two thirds again (see [[Proof-of-Stake Consensus]]). That design only works if clients run fine for the days or weeks the leak can take.
- **Clients are tuned for the common case.** Databases split data into a *hot* store (since the last finalized checkpoint) and a *cold* or *freezer* store, and caches assume a short hot window. On mainnet finality takes about 15 minutes ([ethereum.org](https://ethereum.org/roadmap/single-slot-finality/)), so the hot window is small. In non-finality it grows without bound.
- **The incidents so far were testnet or short.** Mainnet lost finality twice in May 2023 for minutes (epochs 200552 to 200555 and 200750 to 200759) ([ethresear.ch](https://ethresear.ch/t/cascading-network-effects-on-ethereums-finality/15871)). Holesky lost it for about two weeks in 2025 and the network never fully recovered as a test environment ([EF blog, Mar 18, 2025](https://blog.ethereum.org/2025/03/18/hoodi-holesky)). Nobody has seen days of non-finality on a network with mainnet's state, peers and value.
- **The bad case compounds.** A client that falls behind misses attestations; missed attestations lower participation; lower participation deepens non-finality; deeper non-finality makes clients heavier. Teams found that what really stresses clients is "forks + attestations during non-finality", not quiet non-finality on its own ([CL hardening summary](https://hackmd.io/@nixorokish/CL-hardening-summary)).

## ***Foundations***
---
*Four ideas: blocks and finality are separate; the leak's math sets how long non-finality can last; non-finality removes the pruning that keeps clients small; and slow clients feed the failure that slows them.*

### Finality Versus Liveness

Ethereum's fork choice (LMD-GHOST, with [[Proposer Boost and Reorg Attacks|proposer boost]]) picks a head from whatever votes exist, so blocks keep being built with any participation level. Finality is a separate gadget: a checkpoint is justified when attestations carrying at least two thirds of active stake link to it, and finalized when the next one is justified on top of it ([[Proof-of-Stake Consensus]]).

| Participation (share of stake attesting on time) | Blocks | Justification and finality | Leak |
|---|---|---|---|
| Above 2/3 | Yes | Normal, about 2 epochs behind the head | No |
| Below 2/3, more than 4 epochs | Yes, with gaps from offline proposers | Stalled | Yes |
| Split between two forks, neither above 2/3 | Each fork grows | Stalled on both | Yes, on each fork the other side looks offline |

This is the *availability-finality* split that [[CAP and PACELC]] describes: Ethereum keeps the available ledger and lets the final ledger lag ([ethresear.ch](https://ethresear.ch/t/cascading-network-effects-on-ethereums-finality/15871)).

### The Inactivity Leak, in Numbers

Since Altair each validator has an *inactivity score* $s_i$ stored in the beacon state. The leak starts after more than `MIN_EPOCHS_TO_INACTIVITY_PENALTY` = 4 epochs without finality. During the leak, a validator that missed a correct, timely target vote gets $+4$ (`INACTIVITY_SCORE_BIAS`), one that voted gets $-1$; outside the leak every score also falls by 16 per epoch ([eth2book, Upgrading Ethereum](https://eth2book.info/latest/part2/incentives/inactivity/)). Each epoch the validator loses

$$
\text{penalty}_i = \frac{s_i \cdot B_i}{4 \cdot 2^{24}}, \qquad
B(t) \approx B_0 \, e^{-t^2 / 2^{25}} \text{ for a fully offline validator}
$$

**In plain English:** an offline validator's score grows by 4 every epoch, so its penalty grows linearly and its total loss grows with the square of time; the balance falls to about 61% of its start after 4,096 epochs (18.2 days). A validator is ejected at effective balance 16 ETH, which for a 32 ETH validator happens after about 4,686 epochs, almost three weeks ([eth2book](https://eth2book.info/latest/part2/incentives/inactivity/)). Scores are bounded only for validators above about 80% participation, since the expected score after $N$ epochs is $\max(0, N(4-5p))$.

**Worked example: how long does a 60/40 outage last?** 60% of stake is online and 40% offline. Finality returns when online stake is two thirds of the total, $0.6 \ge \tfrac{2}{3}(0.6 + 0.4x)$, where $x$ is the fraction of balance the offline side has left. That gives $x \le 0.75$, so $t^2/2^{25} \ge \ln(4/3) \approx 0.288$, or $t \approx 3{,}107$ epochs, about 13.8 days at 6.4 minutes per epoch. With a 50/50 split the offline side would need to fall to half its balance, but ejection at 16.75 ETH comes first, at about 4,685 epochs. This is an approximation (effective-balance steps and exit-queue limits move it a little), but it shows the scale: a large outage means *weeks* of non-finality, and clients must run through all of it.

The same math is a safety risk on a partition. Pavloff, Amoussou-Guenou and Tucci-Piergiovanni (DSN 2024) show that in a 50/50 partition each side's leak drains the other side's validators, so "any network partition lasting longer than 4686 epochs will result in a loss of Safety because of conflicting finalization"; with a third of stake Byzantine and voting on both sides, conflicting finalization comes after about 502 epochs, roughly ten times sooner ([arXiv 2404.16363](https://arxiv.org/html/2404.16363v2); [ethresear.ch summary](https://ethresear.ch/t/inactivity-leak-unveiled/19774)). Uneven splits, the attack strategies and what happens after the split heals are in [[Inactivity Leak Attacks and Partition Safety]]. [[Accountability and BFT Forensics]] covers why absence is penalized statistically here rather than proven.

### Why Non-Finality Makes Clients Heavier

A beacon client keeps everything that could still be reorganized. Finalization is the moment it can throw things away.

| Kept in memory or on disk | Bounded by finality because | During non-finality |
|---|---|---|
| Hot states and blocks | Migrated to the cold store and deduplicated once final | Every state since the last finalized checkpoint stays hot |
| Side forks | Pruned when they conflict with the finalized chain | Pile up; Holesky stored "thousands of side chains", many full of skipped slots ([Sigma Prime](https://sigmaprime.io/blog/pectra-holesky-incident/)) |
| Fork choice tree | Pruned below the finalized block | Grows with every block on every fork |
| State diffs between epochs | Small: few balances change | Every validator's balance and inactivity score change every epoch, so states stop sharing structure |
| Committee shufflings | Two epochs of dependent roots cover nearly all lookups | Attestations on old or forked targets need shufflings from states outside that window, forcing state copies and replays ([CL hardening summary](https://hackmd.io/@nixorokish/CL-hardening-summary)) |
| Sync anchors | New nodes checkpoint-sync from a recent finalized state | The finalized state may be days old, so new and restarted nodes must replay everything since ([dicethedev, EPF notes](https://hackmd.io/@dicethedev/ryFx3knXMg)) |

**Worked example: state growth.** Holesky's healthy beacon state was about 200 MB, and inactivity penalties added about 70 MB of changed data at each epoch boundary ([Sigma Prime](https://sigmaprime.io/blog/pectra-holesky-incident/)). Lodestar's checkpoint states reached about 250 MB each; at 225 epochs per day that is 225 × 250 MB ≈ 56 GB per day of checkpoint states on disk, which matches the "~56GB per day" Lodestar measured ([Lodestar retrospective](https://hackmd.io/@philknows/ByxcAAWnye)). Two weeks of that is about 0.8 TB, the same order as Lighthouse's "exceeding 1TB".

### The Feedback Loop

```mermaid
flowchart LR
    A[Participation below 2/3] --> B[No finality: no pruning, leak changes every balance]
    B --> C[Hot DB, caches and fork choice grow]
    C --> D[State replays for old or forked attestations, OOM, slow block import]
    D --> E[Nodes fall behind, lose peers, need to resync from an old anchor]
    E --> F[Missed proposals and attestations]
    F --> A
    G[Peers request non-finalized blocks and blobs] --> D
```

This is a *metastable* failure in the sense used in [[Queueing Theory for Systems]] and [[Failure Models]]: the trigger (a bad block, a clock jump, an attestation bug) can be fixed in an hour, but the load it created keeps the system down after the trigger is gone. May 2023 showed a mild version: Prysm and Teku had to recompute old beacon states to check "valid-but-old" attestations, CPU and caches ran out, and up to 21 of 32 slots per epoch were missed in the second incident ([ethresear.ch](https://ethresear.ch/t/cascading-network-effects-on-ethereums-finality/15871)).

## ***How We Got Here***
---
*Every serious non-finality episode so far was on a testnet or lasted under an hour, and each one moved the testing practice forward: from "the chain survived" in 2020 to scheduled non-finality devnets in 2026.*

```mermaid
timeline
    title Non-finality and client resilience
    2020 : Medalla clock incident, about 5 days without finality
    2021-2022 : Altair inactivity scores : Bellatrix leak quotient 2^24
    2023 : Mainnet loses finality twice in May (Prysm, Teku)
    2024 : Attacknet chaos tool : Assertoor test playbooks
    2025 : Holesky Pectra incident, about 2 weeks : Hoodi replaces Holesky : CL hardening list at Berlinterop
    2026 : Diamond scenarios : 10 to 20 epoch target : Glamsterdam devnet-9 non-finality test
```

- **Medalla, Aug 14 to 19, 2020.** A time server jumped forward and Prysm nodes, then about 62% of the testnet, lost track of time and "flooded the network with short forks"; clients "buckle[d] under the increased workload", fell behind and ran out of memory ([EF blog, Aug 21, 2020](https://blog.ethereum.org/2020/08/21/validated-why-client-diversity-matters)). Memory "gradually bloats up in Teku and Lighthouse"; finality returned "almost exactly 5 days after the original incident" ([Ben Edgington, Aug 22, 2020](https://hackmd.io/@benjaminion/wnie2_200822)). The lesson then was client diversity; the resource lesson came back five years later.
- **Leak tuning, 2020 to 2022.** The inactivity penalty quotient went from $2^{26}$ at launch (kept high to forgive early client bugs) to $3 \cdot 2^{24}$ in Altair, which added per-validator scores, and to $2^{24}$ in Bellatrix, so a leak now restores finality faster ([eth2book](https://eth2book.info/latest/part2/incentives/inactivity/)). Faster recovery is also faster loss for the offline side.
- **Mainnet, May 11 and 12, 2023.** Participation fell to 40.9% and then 30.7%; the second stall ran from 17:20 to 18:24 UTC. Fixes shipped in Prysm v4.0.4 (validate against the head state when possible) and Teku 23.5.0 (drop attestations with old targets), and a devnet with malicious Lighthouse nodes reproduced the problem on May 18 ([ethresear.ch](https://ethresear.ch/t/cascading-network-effects-on-ethereums-finality/15871); [Prysm post-mortems](https://prysm.offchainlabs.com/docs/resources/mainnet-postmortems/)). The leak fired on mainnet for the first time; see [[Proof-of-Stake Consensus]].
- **Tools, 2024.** Trail of Bits and the EF released Attacknet (Kurtosis networks plus Chaos Mesh faults: clock skew, latency, partitions, packet loss, crashes, disk faults), citing May 2023 as the kind of bug normal testing misses and reproducing it with clock skew ([Trail of Bits, Mar 18, 2024](https://blog.trailofbits.com/2024/03/18/releasing-the-attacknet-a-new-tool-for-finding-bugs-in-blockchain-nodes-using-chaos-testing/)). ethPandaOps released Assertoor for YAML test playbooks against multi-client networks ([ethPandaOps, Apr 18, 2024](https://ethpandaops.io/posts/assertoor-introduction/)).
- **Holesky, Feb 24 to Mar 10, 2025.** The worst case so far; see the worked example below. Holesky finalized again at epoch 119090 "nearly two weeks" later ([The Block, Mar 11, 2025](https://www.theblock.co/news/business/2025-03-11-ethereums-holesky-testnet-regains-finality-after-weeks-of-disruption-amid-pectra-testing-345622)), but the leak left an exit queue of about a year, so the EF launched Hoodi for validator lifecycle testing and sunset Holesky after Fusaka ([EF blog, Mar 18, 2025](https://blog.ethereum.org/2025/03/18/hoodi-holesky); [EF blog, Sep 1, 2025](https://blog.ethereum.org/2025/09/01/holesky-shutdown-announcement)).
- **A hardening list, Jun 2025.** At Berlinterop the teams listed "26 areas for improvement" to be addressed "in the next year or so", from checkpoint syncing from a non-finalized state to "how to optimize client resource usage during nonfinality periods" ([EF Checkpoint #4, Jun 19, 2025](https://blog.ethereum.org/en/2025/06/19/checkpoint-4)). The Apr 2026 hardening sync counts the same brainstorm as 38 items ([CL hardening summary](https://hackmd.io/@nixorokish/CL-hardening-summary)).
- **Scheduled non-finality, 2026.** The Apr 30 hardening sync pointed teams at the Diamond scenarios and floated the 10 to 20 epoch target. In Aug the EF said a "non-finality devnet will follow within the month to test pathological consensus scenarios" after the [[Testnet Lifecycle and Shadow Forks|Platåberget testnet]] ([EF blog, Aug 17, 2026](https://blog.ethereum.org/en/2026/08/17/plataberget-testnet)); devnet-9 launched Sep 1 ([devnet-9 spec](https://notes.ethereum.org/@ethpandaops/glamsterdam-devnet-9)).

## ***How It Works***
---
*A non-finality test has three parts: a way to break finality on purpose, a network big and messy enough to look like the real one, and pass criteria that look at resources and recovery, not just at whether blocks still appear.*

### What Breaks Inside a Client

| Component | Failure seen | Incident | Fix or mitigation |
|---|---|---|---|
| Hot database | Full states stored per epoch, disk 20 GB → over 1 TB | Holesky, Lighthouse | Diff-based hot DB ("hot tree-states"), pseudo-finalization endpoint to prune and migrate ([Sigma Prime](https://sigmaprime.io/blog/pectra-holesky-incident/)) |
| State cache | Too many full states held; memory sharing not applied to `inactivity_scores` | Holesky, Lighthouse | Sharing for that list (down to 4 MB), cache default cut from 256 to 32 states |
| Checkpoint states on disk | About 250 MB each, about 56 GB per day | Holesky, Lodestar | A cap on persisted checkpoint states (100 in the rescue branch), which the authors call "generally _not safe_" ([Lodestar](https://hackmd.io/@philknows/ByxcAAWnye)) |
| Heap | Growth to a 60 GB cap, OOM crashes of healthy nodes | Holesky, Lodestar | Pruning fixes held memory at about 10 to 12 GB |
| Serving peers | Requests for non-finalized blocks and blobs triggered state lookups and OOM | Holesky, Lighthouse | Serve from fork choice, not from states |
| Attestation validation | Replaying old states to check committees for old targets | May 2023, Prysm and Teku | Use the head state where valid; drop old-target attestations |
| Sync | Nodes stuck in syncing mode when block gaps exceed an epoch; peers on the wrong fork | Holesky, Lodestar | Larger slot import tolerance, peer pruning that favors peers ahead |

### Worked Example: Holesky, February 2025

Pectra activated on Holesky at epoch 115968, Feb 24, 21:55:12 UTC. Geth, Nethermind and Besu shared a misconfigured deposit contract address and accepted an invalid block at slot 3711006; Erigon and Reth rejected it ([Lodestar retrospective](https://hackmd.io/@philknows/ByxcAAWnye)).

| Time (UTC) | Event |
|---|---|
| Feb 24, 21:55 | Pectra fork at epoch 115968 |
| 22:44 | About 65% of eligible ETH has voted for the bad fork |
| — | Epoch 115968 justified at 71%, on the bad chain |
| 23:24 | Lodestar validators shut down so the bad fork can't finalize; Lighthouse validators shut down too |
| Feb 25, 00:05 | Patched execution clients start deploying |
| Feb 25 to Mar 10 | Long leak; nodes OOM, disks fill, many on the wrong fork or stuck syncing |
| Mar 10 | Finality at epoch 119090 ([The Block](https://www.theblock.co/news/business/2025-03-11-ethereums-holesky-testnet-regains-finality-after-weeks-of-disruption-amid-pectra-testing-345622)) |

The bug was fixed in about an hour. The two weeks after were spent on resilience: with the justified checkpoint on the invalid chain, clients struggled to follow the canonical one, nodes had to be told which block was bad (`invalid-block-root` in Lighthouse, `--chain.blacklistedBlocks` in Lodestar), and operators used a trusted node's state to start others ([Sigma Prime](https://sigmaprime.io/blog/pectra-holesky-incident/); [Lodestar](https://hackmd.io/@philknows/ByxcAAWnye)). The mix of a [[Safe Configuration Rollout|config error]] shared by most clients and a long non-finality tail is the scenario [[Differential Testing of Consensus Clients]] can flag and this kind of testing has to survive.

### The Scenario Catalog

The client teams keep reproducible scenarios in the `eth-clients/diamond` repo, built on Kurtosis and Assertoor ([CL hardening summary](https://hackmd.io/@nixorokish/CL-hardening-summary)):

| Scenario | How finality is broken | What it stresses | Status, Apr 2026 |
|---|---|---|---|
| No blocks for an extended period | Stop proposers | Sync after long gaps, slot import limits, leak catch-up | Exists |
| Blocks but no attestations | Stop attesters | Hot DB growth, leak state churn | Exists |
| Checkpoints during non-finality | Start or restart nodes mid-stall | Sync from an old or unfinalized anchor | Exists |
| Forks plus attestations | Partition, then attest on several forks | Shuffling lookups outside the dependent-root window, fork choice size | Proposed as the most valuable |
| Non-finality plus forking with a buggy CL | Inject a faulty client | Holesky-like recovery | Devnet planned; owners "Pari and clients" |
| ePBS non-finality | No blocks under Gloas | Payload and bid handling with no finality | Proof of concept: Lighthouse and Besu "survive ~1hr without blocks, then heal" |
| Huge exited-validator set at genesis | Not a non-finality trigger | Epoch transition and shuffling cost | Proposed default for devnets |

### The Test Harnesses

```mermaid
flowchart TB
    K[Kurtosis ethereum-package: launch a multi-client devnet] --> S[Scenario: stop proposers or attesters, partition, inject faults]
    S --> AN[Attacknet / Chaos Mesh: clock skew, latency, partitions, crashes, disk faults]
    S --> AS[Assertoor playbooks: drive actions, check health]
    AN --> M[Metrics: memory, disk, CPU, peers, head and finality per client]
    AS --> M
    M --> R[Restore participation and watch recovery]
```

- **Kurtosis** builds the network: any mix of execution and consensus clients, validators split across them, extra services ([ethPandaOps](https://ethpandaops.io/posts/assertoor-introduction/)).
- **Assertoor** runs YAML playbooks of tasks (health checks, block proposal checks, deposits, exits, slashings), in sequence, in parallel or as a matrix, from inside the Kurtosis package or in CI ([ethPandaOps, Apr 2024](https://ethpandaops.io/posts/assertoor-introduction/)).
- **Attacknet** injects one fault at a time and runs health checks on every node after each; failures produce a bundle of logs ([Trail of Bits](https://blog.trailofbits.com/2024/03/18/releasing-the-attacknet-a-new-tool-for-finding-bugs-in-blockchain-nodes-using-chaos-testing/)). General background is in [[Fault Injection and Chaos Engineering]].

Small Kurtosis networks are fast and repeatable, but they miss scale: state size, peer count and the number of forks real validators create. That is why the 2026 tests moved to large devnets.

### Large Non-Finality Devnets

Glamsterdam devnet-9 had two goals: a clean Gloas fork from a large pre-fork state, then "Non-finality testing": drive the network "below the 2/3 participation threshold, hold it in the inactivity leak, observe recovery" ([devnet-9 spec](https://notes.ethereum.org/@ethpandaops/glamsterdam-devnet-9)).

| Parameter | devnet-8 | devnet-9 |
|---|---|---|
| Validator nodes | 84 | 1,000, "mainnet-weighted" |
| Active validators | 84,000 | 1,000,000 (1,000 per node) |
| Extra exited validators | — | 3,000,000 (registry ≈ 4,000,000) |
| `genesis.ssz` | 14.4 MB | ≈ 560 MB |
| Total stake | 2.7M ETH | 32M ETH |
| Gloas fork | epoch 1536 (~6.8 days) | epoch 225 (24 h), Sep 2, 2026 15:00 UTC |
| Clients | — | 7 EL (Geth, Besu, Reth, Nethermind, Erigon, Nimbus-EL, Ethrex), 6 CL (Lodestar, Lighthouse, Prysm, Teku, Nimbus, Grandine) |

The 3 million exited validators are the point: they make the registry, and so every epoch transition and state copy, about mainnet-sized without needing a million live keys. The Sep 3 consensus call discussed "issues with the non-finality DevNet, which had a fork with 1,000 nodes", memory issues on builder nodes, and a bug where "proposing a block with the same hash as the parent could halt the entire network", fixed in Lodestar ([ACDC #186 notes](https://ethereum-magicians.org/t/all-core-devs-consensus-acdc-186-september-3-2026/29496)). Those notes are an automatic summary of the call, and no written devnet-9 report was found.

### Recovery Tools Clients Grew

```mermaid
sequenceDiagram
    participant Op as Operator
    participant N as Stuck node
    participant T as Trusted node
    participant P as Peers
    Op->>N: mark bad block root (invalid-block-root / blacklistedBlocks)
    N->>N: drop the bad block and its descendants from fork choice
    Op->>T: fetch a recent unfinalized checkpoint state
    T-->>N: state + blocks (unfinalized checkpoint sync)
    N->>P: sync forward from that anchor, prune peers on the wrong fork
    Op->>N: pseudo-finalize an old checkpoint to prune and migrate
    N-->>Op: disk and memory back under control, node attests again
```

- **Bad-block marking.** Lighthouse's `invalid-block-root` and Lodestar's `--chain.blacklistedBlocks` tell a node to ignore a block and its descendants; Lodestar warns that misuse could "self-inflict a minority-chain fork" ([Lodestar](https://hackmd.io/@philknows/ByxcAAWnye)).
- **Unfinalized checkpoint sync.** Lodestar can start from a local or remote unfinalized checkpoint state (PR 7509) and used one from a trusted operator during Holesky. Lighthouse's "Safe non-finalized checkpoint sync" PR split fork choice into a *local* irreversible checkpoint and the *on-chain* finalized one; it was closed as stale, with "We need to test this in Diamond before merging", and one open issue is that the execution layer expects finalized and justified hashes the node doesn't have ([lighthouse#8382](https://github.com/sigp/lighthouse/pull/8382)). The general problem of safe starting points is [[Weak Subjectivity and Checkpoint Sync]].
- **Pseudo-finalization.** Lighthouse added an endpoint to prune side chains and move old data to the freezer without real finality ([Sigma Prime](https://sigmaprime.io/blog/pectra-holesky-incident/)). It trades safety (a pruned fork can't be followed later) for survival.
- **Load shedding.** Proposals include disabling attesting during sync, prioritizing consensus-critical work under stress, and stopping many concurrent requests for the same missing state ([dicethedev, EPF notes](https://hackmd.io/@dicethedev/ryFx3knXMg)), the same ideas as [[Reliability Patterns]] for services.

### What Counts as Passing

Non-finality tests can't compare a client's output with an oracle the way [[Differential Testing of Consensus Clients|differential testing]] does; they check properties over time, as [[Deterministic Simulation Testing]] does:

- **Stays up:** no crash or OOM; memory stays flat or bounded; disk growth per epoch is bounded and close to the size of real changes, not to full states.
- **Keeps working:** proposals and attestations stay timely for the validators the node runs, so the client is not making participation worse.
- **Follows the right head:** all clients on the correct fork agree on the head, and nodes started mid-stall find it.
- **Recovers:** once participation is restored, justification and finality come back within a few epochs and pruning catches up without manual steps.

## ***Where It Is Now***
---
*December 2026: non-finality testing is on the schedule for every upgrade, a mainnet-scale devnet has run it once, and the client teams still say they can't meet their own target of 10 to 20 epochs of forked non-finality.*

- **The target is floated but not met.** As of Apr 30, 2026: "Recovery from ~10–20 epochs of non-finality with maximal forking" was floated but not agreed, with "we likely can't handle 10 today in a maximally forking scenario"; "~4–5 of the original 38 Berlin brainstorm items implemented; not top priority for any team"; no named owners for individual scenarios ([CL hardening summary](https://hackmd.io/@nixorokish/CL-hardening-summary)). No later public status was found.
- **Unfinalized checkpoint sync.** As of April: Lodestar "supported", Lighthouse "started" (its PR was later closed as stale), Prysm, Teku and Nimbus "not started" ([CL hardening summary](https://hackmd.io/@nixorokish/CL-hardening-summary); [lighthouse#8382](https://github.com/sigp/lighthouse/pull/8382)).
- **Devnets.** Glamsterdam devnet-9 (Sep 2026) was the first non-finality test with a mainnet-sized registry. On the same Sep 3 call developers chose Oct 6 for the Sepolia fork, later than the Sep 28 date on the agenda ([ACDC #186 notes](https://ethereum-magicians.org/t/all-core-devs-consensus-acdc-186-september-3-2026/29496)). Glamsterdam then forked Sepolia on Oct 6 and Hoodi on Dec 15, with mainnet targeted for Jan 26, 2027 ([[Enshrined Proposer-Builder Separation]]).
- **Why Glamsterdam raises the stakes.** ePBS adds builders, payload envelopes and payload-timeliness votes to fork choice, all new state that must stay bounded with no finality; the Apr 2026 proof of concept covered only one hour without blocks ([CL hardening summary](https://hackmd.io/@nixorokish/CL-hardening-summary)). Shorter slots planned for a later fork ([[Quick Slots and Slot Deadlines]]) mean more epochs per hour of outage.
- **Mainnet has not had long non-finality.** The longest mainnet stall is still the roughly hour-long May 12, 2023 event ([ethresear.ch](https://ethresear.ch/t/cascading-network-effects-on-ethereums-finality/15871)); the Dec 2025 Prysm incident cut participation to about 77% but kept finality (see [[Differential Testing of Consensus Clients]]).

## ***Trade-offs & Open Problems***
---
*Testing non-finality is expensive, slow and easy to deprioritize, and the fixes that help a node survive often weaken its ability to follow a fork it pruned. The hardest cases are the ones that only appear at mainnet scale over days.*

- **Short-lived versus long-running.** Sigma Prime's lesson from Holesky is that non-finality testnets should be "short-lived" and run on a schedule rather than left running ([Sigma Prime](https://sigmaprime.io/blog/pectra-holesky-incident/)). A long leak also leaves a permanent exit queue, which is why Holesky stopped being useful for validator testing ([EF blog](https://blog.ethereum.org/2025/03/18/hoodi-holesky)). But real outages last days, and a one-hour test can't show a disk that fills on day four.
- **Scale costs money.** A 1,000-node devnet with a 4-million-entry registry is the only way to see mainnet-sized state churn; small Kurtosis networks are repeatable but miss it.
- **Survival versus safety.** Capping checkpoint states, pseudo-finalizing and pruning forks keep a node alive but may leave it unable to follow a fork that later wins; Lodestar calls its cap "generally _not safe_" ([Lodestar](https://hackmd.io/@philknows/ByxcAAWnye)).
- **Manual recovery is a new attack surface.** Bad-block flags, trusted states and manual finalization all depend on an operator choosing right; a wrong root can split the operator off the network, and Lighthouse's manual finalization accepted a wrong epoch in review ([lighthouse#8382](https://github.com/sigp/lighthouse/pull/8382)).
- **The leak itself is a safety clock.** A long 50/50 partition ends in conflicting finalization after about 4,686 epochs, sooner with Byzantine stake ([[Inactivity Leak Attacks and Partition Safety]]) ([arXiv 2404.16363](https://arxiv.org/html/2404.16363v2)). Faster leaks recover liveness sooner and break partition safety sooner.
- **Ownership.** Non-finality work spans every client and the testing team, so it falls between them; teams agreed "slow progress is acceptable as long as there is *some* progress" ([CL hardening summary](https://hackmd.io/@nixorokish/CL-hardening-summary)). The [[Differential Testing of Consensus Clients]] note sees the same pattern for shared test tooling.
- **Pass criteria are informal.** There is no agreed definition of "handles N epochs", so different clients' results are hard to compare.

## ***Resources***
---
*The Holesky write-ups are the best primary sources on what breaks; the leak math is in eth2book and the DSN paper; the current status is in the hardening summary and the devnet spec.*

- [The Pectra Holesky Incident](https://sigmaprime.io/blog/pectra-holesky-incident/) (Sigma Prime, Apr 8, 2025).
- [Lodestar Holesky Rescue Retrospective](https://hackmd.io/@philknows/ByxcAAWnye) (ChainSafe).
- [Holesky regains finality](https://www.theblock.co/news/business/2025-03-11-ethereums-holesky-testnet-regains-finality-after-weeks-of-disruption-amid-pectra-testing-345622) (The Block, Mar 11, 2025), [Hoodi and Holesky](https://blog.ethereum.org/2025/03/18/hoodi-holesky) and [Holesky shutdown](https://blog.ethereum.org/2025/09/01/holesky-shutdown-announcement) (EF blog).
- [Cascading Network Effects on Ethereum's Finality](https://ethresear.ch/t/cascading-network-effects-on-ethereums-finality/15871) (May 2023 incidents) and [Prysm mainnet post-mortems](https://prysm.offchainlabs.com/docs/resources/mainnet-postmortems/).
- [Validated: why client diversity matters](https://blog.ethereum.org/2020/08/21/validated-why-client-diversity-matters) and [What's New in Eth2, Aug 22, 2020](https://hackmd.io/@benjaminion/wnie2_200822) (Medalla).
- [Upgrading Ethereum: Inactivity](https://eth2book.info/latest/part2/incentives/inactivity/) (Ben Edgington).
- [Byzantine Attacks Exploiting Penalties in Ethereum PoS](https://arxiv.org/html/2404.16363v2) (Pavloff, Amoussou-Guenou, Tucci-Piergiovanni, DSN 2024) and its [ethresear.ch summary](https://ethresear.ch/t/inactivity-leak-unveiled/19774).
- [CL hardening summary](https://hackmd.io/@nixorokish/CL-hardening-summary) (Apr 30, 2026) and [Checkpoint #4: Berlinterop](https://blog.ethereum.org/en/2025/06/19/checkpoint-4).
- [Glamsterdam devnet-9 spec](https://notes.ethereum.org/@ethpandaops/glamsterdam-devnet-9), [Platåberget announcement](https://blog.ethereum.org/en/2026/08/17/plataberget-testnet), [ACDE #244](https://ethereum-magicians.org/t/all-core-devs-execution-acde-244-august-27-2026/29468) and [ACDC #186](https://ethereum-magicians.org/t/all-core-devs-consensus-acdc-186-september-3-2026/29496) notes.
- [Safe non-finalized checkpoint sync](https://github.com/sigp/lighthouse/pull/8382) (Lighthouse PR) and [EPF notes on non-finality and checkpoint sync](https://hackmd.io/@dicethedev/ryFx3knXMg).
- [Assertoor introduction](https://ethpandaops.io/posts/assertoor-introduction/) and [Releasing the Attacknet](https://blog.trailofbits.com/2024/03/18/releasing-the-attacknet-a-new-tool-for-finding-bugs-in-blockchain-nodes-using-chaos-testing/).

## ***Related Notes***
---
*The consensus mechanism being stressed, the neighboring testing methods, and the general reliability ideas this is a case of.*

- [[Proof-of-Stake Consensus]] — Gasper, finality thresholds and the inactivity leak.
- [[Differential Testing of Consensus Clients]] — the other half of client testing: agreement on inputs, rather than survival over time.
- [[Fault Injection and Chaos Engineering]] — Attacknet-style faults and experiment design.
- [[Deterministic Simulation Testing]] — whole-network property checking, the Antithesis approach.
- [[Weak Subjectivity and Checkpoint Sync]] — (planned) safe anchors, including unfinalized ones.
- [[Enshrined Proposer-Builder Separation]] — Glamsterdam, the fork whose devnets ran the 2026 tests.
- [[Proposer Boost and Reorg Attacks]] — the fork choice rules that keep blocks flowing without finality.
- [[Quick Slots and Slot Deadlines]] — (planned) shorter slots and what they do to outage arithmetic.
- [[Accountability and BFT Forensics]] — why absence is penalized statistically by the leak.
- [[Weighted and Dynamic Quorums]] — the leak as a dynamic quorum.
- [[Safe Configuration Rollout]] — the shared config error that started Holesky.
- [[Gray and Fail-Slow Failures]] — nodes that are up but too slow, the May 2023 pattern.
- [[Queueing Theory for Systems]] — overload and metastable failure.
- [[Reliability Patterns]] — load shedding and prioritization applied to clients.
- [[CAP and PACELC]] — the availability-finality split.
- [[Inactivity Leak Attacks and Partition Safety]] — the safety side of the leak: partitions, double finality and the attacks on it.
- [[Testnet Lifecycle and Shadow Forks]] — where non-finality devnets sit among devnets, shadow forks and public testnets, and why Holesky was replaced by Hoodi.
