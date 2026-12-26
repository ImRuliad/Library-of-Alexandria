---
aliases:
  - Consensus Client Differential Testing
  - Multi-Client Testing
  - Spec Conformance Testing
  - Fork Choice Compliance Tests
  - Client Diversity Testing
tags:
  - distributed-systems
  - infrastructure
  - testing
  - fuzzing
  - consensus
  - blockchain
  - ethereum
  - proof-of-stake
status: complete
sources:
  - https://en.wikipedia.org/wiki/Differential_testing
  - https://www.kth.se/social/files/564df871f2765419e306178d/KnightLeveson.pdf
  - https://ethereum.org/developers/docs/nodes-and-clients/client-diversity/
  - https://collective.flashbots.net/t/a-consensus-layer-client-diversity-snapshot/5431
  - https://ethereum.github.io/consensus-specs
  - https://ethresear.ch/t/fork-choice-compliance-test-suites-test-generator/19954
  - https://hackmd.io/@ericsson49/fork-choice-compliance-initial-implementation-report
  - https://hackmd.io/@nixorokish/CL-hardening-summary
  - https://github.com/sigp/beacon-fuzz
  - https://www.usenix.org/conference/osdi21/presentation/yang
  - https://conf.researchr.org/details/icse-2025/icse-2025-research-track/145/Fork-State-Aware-Differential-Fuzzing-for-Blockchain-Consensus-Implementations
  - https://softsec.kaist.ac.kr/~sangkilc/papers/kim-icse25.pdf
  - https://arxiv.org/html/2608.17738
  - https://arxiv.org/html/2603.06029v1
  - https://steel.ethereum.foundation/blog/2026-06-11_specs-as-models/
  - https://arxiv.org/html/2501.08550v2
  - https://raw.githubusercontent.com/ethereum/hive/master/docs/overview.md
  - https://notes.ethereum.org/@ethpandaops/testing-overview-doc
  - https://ethpandaops.io/posts/fcr-simulator/
  - https://investigations.ethpandaops.io/2026-05/fcr-implementation-divergence
  - https://antithesis.com/case_studies/ethereum_merge
  - https://notes.ethereum.org/@djrtwo/2023-fork-choice-reorg-disclosure
  - https://prysm.offchainlabs.com/docs/resources/mainnet-postmortems/
  - https://cointelegraph.com/news/month-old-ethereum-client-bug-blamed-prysm-outage
  - https://notes.ethereum.org/Qcl9AZy6SiWAoTCSwDUTJg
  - https://hackmd.io/@nethermindclient/ByW9sX_R6
  - https://sigmaprime.io/blog/pectra-holesky-incident/
  - https://github.com/sigp/lighthouse/pull/9710
  - https://pkg.go.dev/github.com/OffchainLabs/prysm/v6/testing/spectest/shared/common/forkchoice
  - https://github.com/ChainSafe/lodestar/pull/9761
  - https://notes.ethereum.org/@bbusa/epbs-testing
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Differential Testing and the Oracle Problem|Differential Testing and the Oracle Problem]]
    - [[#Independent Implementations Fail Together More Than Chance|Independent Implementations Fail Together More Than Chance]]
    - [[#Why Share Thresholds Turn Bugs Into Outages|Why Share Thresholds Turn Bugs Into Outages]]
    - [[#Kinds of Disagreement|Kinds of Disagreement]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Testing Stack at a Glance|The Testing Stack at a Glance]]
    - [[#Spec Test Vectors|Spec Test Vectors]]
    - [[#Generated Fork Choice Compliance Tests|Generated Fork Choice Compliance Tests]]
    - [[#Differential Fuzzing of the State Transition|Differential Fuzzing of the State Transition]]
    - [[#Fork-Aware Fuzzing|Fork-Aware Fuzzing]]
    - [[#Mainnet Replay Through Several Clients|Mainnet Replay Through Several Clients]]
    - [[#Worked Example: The Teku parentBlockSupport Divergence|Worked Example: The Teku parentBlockSupport Divergence]]
    - [[#Whole-Network Tests|Whole-Network Tests]]
    - [[#Attribution: Who Is Wrong|Attribution: Who Is Wrong]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Ethereum runs one consensus protocol through about six independent consensus clients and five or six execution clients. Their independence is a safety feature only if they agree on every valid input, so the ecosystem feeds the same inputs to all of them, and to an executable spec, and treats any difference as a bug.*

- **What it is.** *Differential testing* gives the same input to several implementations and flags any output that differs ([Wikipedia, citing McKeeman 1998](https://en.wikipedia.org/wiki/Differential_testing)). For Ethereum the inputs are beacon states, blocks, attestations, fork-choice event sequences and API calls; the outputs are post-states, accept or reject verdicts, the chosen head, and API responses.
- **Why it matters.** A client that disagrees with the rest on a valid block follows a different chain. With more than a third of stake on it, finality stops; with two thirds, the wrong chain can finalize ([ethereum.org, client diversity](https://ethereum.org/developers/docs/nodes-and-clients/client-diversity/)).
- **The layers.** Spec test vectors generated from the Python spec; generated fork choice *compliance* suites; differential fuzzers (beacon-fuzz, Forky, SpecTrum); API differs (APIDiffer); mainnet replay through several clients (ethPandaOps' FCR simulator); and whole-network tests (Hive, Kurtosis, devnets, shadow forks, Antithesis).
- **The headline case.** Replaying Dec 2025 to Jan 2026 mainnet data through Lighthouse and a Teku branch showed Teku fast-confirming 2,388 slots Lighthouse did not, traced to a `parentBlockSupport` term that is not in the spec ([ethPandaOps, May 14, 2026](https://investigations.ethpandaops.io/2026-05/fcr-implementation-divergence)). See [[Fast Confirmation Rules]].
- **Where it is now (Dec 2026).** Fork choice compliance tests are being wired into clients (Lodestar v1.48.0 includes them; a Lighthouse PR covers Fulu and Gloas). SpecTrum (ASE '26) reported 27 cross-client divergences to the bug bounty. Sigma Prime's beacon-fuzz is archived and a replacement is being built privately. Fork choice is still "the area where implementations diverge most from spec" ([CL hardening summary, Apr 30, 2026](https://hackmd.io/@nixorokish/CL-hardening-summary)).

## ***The Problem***
---
*Many clients make a bug in one of them survivable, but only if the others are right and the buggy one is small. Testing has to find disagreements before mainnet does, and it has to find the ones that only show up under real load, real timing and odd but valid inputs.*

- **One protocol, many codebases.** Consensus clients today are Lighthouse (Rust), Prysm (Go), Teku (Java), Nimbus (Nim), Lodestar (TypeScript) and Grandine (Rust); execution clients include Geth, Nethermind, Besu, Erigon and Reth ([ethereum.org](https://ethereum.org/developers/docs/nodes-and-clients/client-diversity/); [APIDiffer, arXiv 2603.06029](https://arxiv.org/html/2603.06029v1)). Each reimplements the same spec, so each can misread it differently.
- **Every disagreement is a consensus event.** On a normal service a bug corrupts one response. Here a client that rejects a valid block, or computes a different state root, leaves the network with its whole stake share. Nethermind 1.23.0 to 1.25.1 treated a valid mainnet block as invalid on Jan 21, 2024, because decoding a revert message raised an unhandled overflow, and every validator on those versions stopped attesting until a fix 4 to 5 hours later ([Nethermind post-mortem](https://hackmd.io/@nethermindclient/ByW9sX_R6)).
- **Agreement can also be wrong.** On Holesky in Feb 2025, Geth, Nethermind and Besu shared a misconfigured deposit contract address and accepted an invalid block; because "a super-majority of the network" ran them, it became part of a justified checkpoint and the testnet went through a long stretch without finality ([Sigma Prime, Apr 8, 2025](https://sigmaprime.io/blog/pectra-holesky-incident/)). A majority vote among clients would have blamed the clients that were right.
- **Some bugs are not wrong answers but slow ones.** Prysm's Dec 4, 2025 incident produced no wrong output at all: rebuilding old states to check stale attestations exhausted resources, 248 of 1,344 slots were missed and validators lost about 382 ETH of rewards. The bug had been on testnets for a month without its trigger firing ([Prysm post-mortems](https://prysm.offchainlabs.com/docs/resources/mainnet-postmortems/); [Cointelegraph](https://cointelegraph.com/news/month-old-ethereum-client-bug-blamed-prysm-outage)).
- **The spec itself can be ambiguous or wrong.** Forky found that Prysm and Teku chose heads non-deterministically for an input where Lighthouse and Nimbus agreed, because "the spec gives no precise interpretation for handling future attestations" ([Kim et al., ICSE 2025](https://softsec.kaist.ac.kr/~sangkilc/papers/kim-icse25.pdf)); APIDiffer found three bugs in the official API specs ([arXiv 2603.06029](https://arxiv.org/html/2603.06029v1)).

## ***Foundations***
---
*Four ideas: comparing implementations replaces a missing oracle; independent teams still share mistakes; stake shares decide how bad a disagreement gets; and disagreements come in kinds that need different detectors.*

### Differential Testing and the Oracle Problem

For most inputs nobody can write down the expected output by hand; that is the *oracle problem*. William McKeeman's 1998 *Digital Technical Journal* paper named the workaround: give the same input to several "similar applications" and treat a difference as a bug candidate ([Wikipedia](https://en.wikipedia.org/wiki/Differential_testing)). Compilers made it famous (Csmith, EMI; see [[Compiler Testing and Fuzzing]]), and GPU stacks use it the same way ([[Differential Testing and Fuzzing of GPU Compilers and Libraries]]).

Ethereum has an unusual advantage: an **executable reference** (see [[Executable Specifications as Test Oracles]]). The consensus specs are markdown with Python code blocks that build into a runnable "pyspec", and every client must pass test vectors generated from it ([consensus-specs](https://ethereum.github.io/consensus-specs); [STEEL, Jun 2026](https://steel.ethereum.foundation/blog/2026-06-11_specs-as-models/)). So there are two kinds of comparison:

| Comparison | Oracle | Finds | Misses |
|---|---|---|---|
| Client vs client | Each other | Any case where outputs differ | Mistakes every client shares |
| Client vs pyspec | The spec | Departures from the spec, with blame | Bugs in the spec itself, and anything the pyspec doesn't model (networking, timing, resources) |

Formally, for input $x$, clients $C_1..C_n$ and reference $R$:

$$
\text{flag}(x) \iff \exists\, i,j:\; C_i(x) \neq C_j(x) \qquad \text{blame}(x) = \{\, i : C_i(x) \neq R(x) \,\}
$$

**In plain English:** the client-vs-client check only says *something* is wrong; the spec check says *who*. **Example:** five clients, three return state root `0xaa`, two return `0xbb`, the pyspec returns `0xbb`. The flag fires, and blame falls on the three-client majority, which is the Holesky pattern.

### Independent Implementations Fail Together More Than Chance

*N-version programming* assumes independently written versions fail independently. Knight and Leveson tested that in 1986: 27 programs written separately from one specification, one million test inputs. Two programs failed on the same input 551 times and eight failed together twice; the independence hypothesis was rejected at $\alpha = 0.01$ with $z = 100.55$ ([Knight and Leveson, IEEE TSE 12(1), 1986](https://www.kth.se/social/files/564df871f2765419e306178d/KnightLeveson.pdf)).

Two lessons carry over. Hard parts of a spec are hard for everyone, so bugs cluster on the same inputs; and shared inputs (one spec, one config file, one library like `blst`, which beacon-fuzz also hit twice) create common-mode failures ([beacon-fuzz](https://github.com/sigp/beacon-fuzz)). Client diversity reduces risk but does not make failures independent, which is why the spec, not the majority, has to be the judge. The general version of this argument is in [[Byzantine Fault Tolerance]].

### Why Share Thresholds Turn Bugs Into Outages

Let $s_c$ be the share of stake running client $c$ (or execution client $e$). Finality in [[Proof-of-Stake Consensus|Casper FFG]] needs two thirds of stake voting for the same checkpoints. If $c$ diverges on a valid input:

$$
s_c > \tfrac{1}{3} \;\Rightarrow\; \text{neither side reaches } \tfrac{2}{3} \;\Rightarrow\; \text{no finality}
\qquad
s_c \ge \tfrac{2}{3} \;\Rightarrow\; \text{the buggy side can finalize alone}
$$

**In plain English:** a bug in a client over a third of stake stops finality for everyone; a bug in a client over two thirds can finalize the wrong chain, which then can't be undone without slashing or a costly exit and re-entry for those validators ([ethereum.org](https://ethereum.org/developers/docs/nodes-and-clients/client-diversity/)).

**Worked example.** Using ethereum.org's snapshot of consensus shares (Lighthouse 42.7%, Prysm 30.9%, Teku 13.9%, Nimbus 8.7%, Lodestar 2.7%, Grandine 1.0%):

| Buggy client | Share | Rest | Outcome |
|---|---|---|---|
| Prysm | 30.9% | 69.1% | Rest still above 66.7%: chain keeps finalizing; Prysm validators lose rewards |
| Lighthouse | 42.7% | 57.3% | Neither side reaches 66.7%: finality stops until the [[Proof-of-Stake Consensus|inactivity leak]] shrinks the offline side |
| Lighthouse + Teku sharing one mistake | 56.6% | 43.4% | Same outcome; still under two thirds, so no wrong finality |

The Dec 2025 Prysm incident fits the first row: participation fell from about 97% to about 77%, roughly Prysm's share ([Post-Fusaka summary](https://notes.ethereum.org/Qcl9AZy6SiWAoTCSwDUTJg)). Share estimates disagree by source: a Flashbots relay sample for Dec 7 to 13, 2025 found Lighthouse alone in 39% of slots and involved in up to 69% counting Vouch setups ([Flashbots, Dec 16, 2025](https://collective.flashbots.net/t/a-consensus-layer-client-diversity-snapshot/5431)), and Cointelegraph cites 52.6% ([Cointelegraph](https://cointelegraph.com/news/month-old-ethereum-client-bug-blamed-prysm-outage)). The thresholds, not the exact number, are the point.

### Kinds of Disagreement

| Kind | What differs | Example | Detector that sees it |
|---|---|---|---|
| Crash or hang | One client panics, loops or runs out of memory on an input | Teku infinite loop decoding an SSZ BitList ([beacon-fuzz](https://github.com/sigp/beacon-fuzz)) | Coverage fuzzing |
| Accept vs reject | One client rejects what others accept | Nethermind Jan 2024 | Spec vectors, differential fuzzing, replay |
| Silent post-state | Both accept, different state roots | SpecTrum: "clients accept the same input but compute different post-states" ([arXiv 2608.17738](https://arxiv.org/html/2608.17738)) | Differential fuzzing with state comparison |
| Head choice | Same messages, different head | Forky #7, Prysm/Teku maps vs Lighthouse/Nimbus queues | Fork choice vectors, fork-aware fuzzing |
| Derived signal | Same chain, different confirmation or safety verdict | Teku `parentBlockSupport` ([ethPandaOps](https://investigations.ethpandaops.io/2026-05/fcr-implementation-divergence)) | Mainnet replay |
| Resource or timing | Same answers, one client too slow | Prysm May 2023 and Dec 2025 | Mainnet-scale networks with misbehaving peers |
| API | Same chain, different RPC responses | 72 bugs across 11 clients ([APIDiffer](https://arxiv.org/html/2603.06029v1)) | API differential testing |

## ***How We Got Here***
---
*From an old finding about correlated failures, through crash-hunting fuzzers before the Beacon Chain, to generated fork choice suites and replay of real mainnet traffic in 2026. The shift has been from "does it crash" to "does it agree, on the parts of the spec nobody tested".*

```mermaid
timeline
    title Differential testing of Ethereum clients
    1986 : Knight and Leveson, independent versions fail together
    1998 : McKeeman names differential testing
    2019-2020 : beacon-fuzz, differential fuzzing of Phase 0 clients
    2021 : Fluffy (OSDI), multi-transaction EL differential fuzzing
    2022 : Antithesis tests the Merge, dozens of bugs
    2024 : Nethermind invalid-block bug : fork choice compliance generator : beacon-fuzz archived
    2025 : Holesky Pectra incident : Forky (ICSE) : Prysm Fusaka incident
    2026 : APIDiffer, 72 API bugs : FCR mainnet replay, Teku divergence : SpecTrum, 27 divergences
```

- **Before the Beacon Chain (2019 to 2020).** Sigma Prime's beacon-fuzz paired a coverage-guided crash fuzzer (`eth2fuzz`) with `eth2diff`, which replayed its samples across Lighthouse, Lodestar, Nimbus, Prysm and Teku to find crashes and output differences; its trophy list has 38 entries, several marked as consensus bugs, such as an off-by-one in Prysm's attestation processing ([beacon-fuzz](https://github.com/sigp/beacon-fuzz)).
- **Execution layer, 2021.** Fluffy fuzzed sequences of transactions and used several clients as each other's oracle; it found two exploitable consensus bugs in Geth, and one was triggered on mainnet four months after the report, splitting nodes still on the old version ([Yang, Kim and Chun, OSDI 2021](https://www.usenix.org/conference/osdi21/presentation/yang)).
- **The Merge, 2022.** Antithesis ran all eight execution and consensus clients in a reproducible simulation with fault injection for about a year before Sep 15, 2022, finding 13 panic, crash or denial-of-service bugs and 22 affecting chain operation including fork choice ([Antithesis case study](https://antithesis.com/case_studies/ethereum_merge)). This is whole-system testing against properties, not client-vs-client comparison; see [[Deterministic Simulation Testing]].
- **Fork choice fixes, 2022 to 2023.** A class of reorg attacks exploiting that "FFG information is processed on-chain only at epoch boundaries" led to spec changes that every client had to match, tested in early 2023 ([EF disclosure](https://notes.ethereum.org/@djrtwo/2023-fork-choice-reorg-disclosure)); see [[Proposer Boost and Reorg Attacks]].
- **2023 to 2025 incidents.** Prysm's May 2023 finality incidents (participation down to 30.7%, about 28 ETH of penalties), Nethermind in Jan 2024, Holesky in Feb 2025 and Prysm again in Dec 2025 each showed a different gap: resource behavior, consensus-adjacent code, shared config, and triggers that testnets never produce ([Prysm post-mortems](https://prysm.offchainlabs.com/docs/resources/mainnet-postmortems/)).
- **Generated fork choice tests, 2024.** Consensys' TxRx team, with an EF grant, built a generator that models block trees and justification in MiniZinc and produced suites of 135, 1,472 and 13,240 tests ([ethresear.ch, Jul 2, 2024](https://ethresear.ch/t/fork-choice-compliance-test-suites-test-generator/19954)).
- **Research fuzzers, 2025 to 2026.** Forky (ICSE 2025) added fork-shape feedback; APIDiffer (OOPSLA 2026) compared API responses across 11 clients; SpecTrum (ASE 2026) used a mechanized spec to aim mutations at validity checks ([Kim et al.](https://softsec.kaist.ac.kr/~sangkilc/papers/kim-icse25.pdf); [Ma et al.](https://arxiv.org/html/2603.06029v1); [Jeong et al.](https://arxiv.org/html/2608.17738)).
- **Mainnet replay, 2026.** ethPandaOps replayed a year of mainnet attestations through four clients' Fast Confirmation Rule code, a large differential run on a new consensus feature before any client shipped it ([ethPandaOps, May 26, 2026](https://ethpandaops.io/posts/fcr-simulator/)).

## ***How It Works***
---
*No single layer catches everything. Spec vectors pin down known cases, generators and fuzzers reach the cases nobody wrote, replay checks agreement on real traffic, and network tests catch timing and resource failures that never show up as a different output.*

### The Testing Stack at a Glance

| Layer | Input | Oracle | Catches | Misses |
|---|---|---|---|---|
| Spec test vectors | Hand-written scenarios run through the pyspec | Expected outputs from the pyspec | Known edge cases, regressions | What nobody thought to write |
| Fork choice compliance | Event sequences generated from models | pyspec | Block-tree shapes and orderings at scale | Real timing, networking |
| Differential fuzzing | Mutated states, blocks, operations | Other clients, then pyspec | Crashes, accept/reject and post-state differences | Unreachable starting states give false alarms |
| Fork-aware fuzzing | Mutated block trees and attestations | Other clients | Head-choice divergence | Spec ambiguities look like bugs |
| API differential | Generated RPC requests | Other clients, filtered | Response mismatches | Consensus logic |
| Mainnet replay | Real blocks and attestations | Other clients | Divergence on real data, at scale | Inputs mainnet never produced |
| Hive, Kurtosis, Assertoor | Scripted multi-client networks | Assertions | Interop, sync, Engine API | Mainnet-scale load |
| [[Testnet Lifecycle and Shadow Forks|Devnets, shadow forks]] | Live networks, often forked from mainnet state | Operators watching | Upgrade bugs under realistic state | Rare triggers (Prysm Dec 2025) |
| Simulation (Antithesis) | Whole network with faults | Properties | Liveness, crashes, ordering bugs | Depends on the workload |

### Spec Test Vectors

The consensus specs are organized "by upgrade", each upgrade specifying only what it changes, and reference tests are published as release assets and nightly artifacts ([consensus-specs](https://ethereum.github.io/consensus-specs)). Each client has a runner that loads a vector (a pre-state, an input such as a block or an operation, and the expected post-state or failure) and checks its own code against it. Fork choice vectors are a sequence: an anchor state, then steps such as `tick`, `block` (with a `valid` flag), `attestation`, `attester_slashing`, blobs or data columns, mocked execution `payload_status`, and `checks` that pin the expected head, justified and finalized checkpoints, proposer boost root, `get_proposer_head` and whether to override the forkchoice update ([Prysm's runner types](https://pkg.go.dev/github.com/OffchainLabs/prysm/v6/testing/spectest/shared/common/forkchoice); [ethresear.ch](https://ethresear.ch/t/fork-choice-compliance-test-suites-test-generator/19954)).

Vectors are differential testing with a fixed oracle, and they are only as good as their coverage. SpecTrum counted the validity conditions ("if-premises") in a mechanized spec and found the official tests exercised both outcomes of only 46.3% of them, leaving 151 conditions uncovered ([arXiv 2608.17738](https://arxiv.org/html/2608.17738)). The EF's STEEL team applied category-partition testing to single functions: `process_proposer_slashing` had 18 of 25 scenarios covered (72%), and one added PR took it to 96%; the analysis also found a spec bug in `update_next_withdrawal_validator_index` under Gloas ([STEEL](https://steel.ethereum.foundation/blog/2026-06-11_specs-as-models/)).

### Generated Fork Choice Compliance Tests

Hand-written fork choice tests cover a handful of tree shapes. The compliance generator produces thousands ([ethresear.ch, Jul 2024](https://ethresear.ch/t/fork-choice-compliance-test-suites-test-generator/19954)):

```mermaid
flowchart LR
    M[MiniZinc models: block trees, justification links, filter_block_tree predicates] --> S[Solver finds abstract solutions]
    S --> I[Random instantiation: anchor state + tick / block / attestation / slashing events]
    I --> X[Mutations: time shift, drop, duplicate, shuffle]
    X --> P[Run through pyspec to record expected heads]
    P --> V[Vectors in the standard fork choice format, plus one small optional addition]
    V --> C1[Client runner A]
    V --> C2[Client runner B]
```

- **Coverage targets:** tree shapes, block weights, invalid messages, slashings, event orderings, and combinations of the predicates in `filter_block_tree`.
- **Cost:** about 10 to 15 s per test single-threaded, about 2 s with multiprocessing on an M1; the 13,240-test suite takes about 8 hours, and the planned 100K suite was deferred.
- **First consumer:** Teku's runner and the pyspec on the minimal preset; no bugs were reported in the initial report ([TxRx report](https://hackmd.io/@ericsson49/fork-choice-compliance-initial-implementation-report)).

Wiring the suite into a client turns up places where the client's fork choice code is shaped differently from the spec. Lighthouse's PR needed several changes "to get tests passing", such as treating queued future-slot attestations as import failures and recomputing the head before each block import ([lighthouse#9710](https://github.com/sigp/lighthouse/pull/9710)). Those are harness differences, not necessarily bugs, and telling the two apart is much of the work.

### Differential Fuzzing of the State Transition

```mermaid
sequenceDiagram
    participant F as Fuzzer
    participant L as Lighthouse
    participant P as Prysm
    participant T as Teku
    participant S as pyspec
    F->>L: pre-state + mutated block
    F->>P: same input
    F->>T: same input
    L-->>F: post-state root A
    P-->>F: post-state root A
    T-->>F: error: invalid
    F->>S: same input
    S-->>F: post-state root A
    Note over F: Teku disagrees with two clients and the spec: report Teku
```

- **beacon-fuzz.** Fuzz targets were core state-transition functions (`attestation`, `block`, `deposit`) on the mainnet config; `beaconfuzz_v2` linked clients in-process through FFI for speed. The repo was archived on Jun 4, 2024, and work moved to a private repository "because of the sensitive nature of the work" ([beacon-fuzz](https://github.com/sigp/beacon-fuzz)).
- **SpecTrum.** Writes the spec in the SpecTec DSL (see [[Mechanized Language Specifications]]) with every implicit validity condition as an explicit premise (2,632 lines, 392 premises, 104 of them inserted guards), checks it agrees with 910 official tests, then mutates inputs to flip uncovered premises. Premise coverage rose from 46.3% to 91.1%, and five clients plus the pyspec produced 27 divergences, 22 of which "cannot be found without the premises inserted in our mechanization" ([arXiv 2608.17738](https://arxiv.org/html/2608.17738)).
- **The reachability trap.** A fuzzer that edits a state directly can build states that no valid chain reaches. Clients may legitimately disagree there, which wastes triage; the CL teams' rule is "any fuzzer must start from states reachable via valid state transitions", and one proposer-index mismatch was traced to spec-invalid states ([CL hardening summary](https://hackmd.io/@nixorokish/CL-hardening-summary)).

### Fork-Aware Fuzzing

Code coverage barely moves when the same fork-choice code runs over a different block tree, so a coverage fuzzer stops exploring forks early. Forky adds a second feedback signal: each reorganization gets a *reorg type* (for Ethereum, eight features including how many blocks were replaced, branch sizes, weight gap, boost and epoch gap), and an input that produces a new reorg type joins the corpus even with no new coverage. It found five Ethereum discrepancies in Lighthouse 3.5.1, Prysm 4.0.7, Teku 23.6.2 and Nimbus 23.5.1, three of them confirmed ([Kim et al., ICSE 2025](https://softsec.kaist.ac.kr/~sangkilc/papers/kim-icse25.pdf)).

**Worked example (Forky #7).** One validator double-votes, and both attestations arrive early, for a future slot. Lighthouse and Nimbus keep future attestations in a queue and process them in arrival order, so both always switch to branch C. Prysm and Teku keep them in a map, whose iteration order isn't fixed, so the head can come out as either branch on different runs. Nobody is "wrong" by the spec text, which is the real bug: two nodes with identical messages can disagree on the head.

### Mainnet Replay Through Several Clients

ethPandaOps' FCR simulator replays history rather than inventing it ([ethPandaOps, May 26, 2026](https://ethpandaops.io/posts/fcr-simulator/)):

- **Inputs:** canonical blocks from `era` files, orphaned blocks from Tracoor, and single attestations from Xatu's gossip capture that voted before the 12-second cutoff, queried once and stored so every client sees identical data. Aggregates are left out.
- **Harness:** an orchestrator starts one *engine* per client and feeds it data over HTTP; each engine runs its client's own FCR code. Nodes are warmed with 10 epochs of attestations first.
- **Scale:** 96 beacon nodes on 6 servers with databases in RAM, sharded as Kubernetes jobs, about 25x to 35x faster than replaying in sequence; 5.15 million slot evaluations across four clients, 0.36% of slots excluded for pipeline problems.
- **Results:** zero false confirmations; Lighthouse and Grandine agreed on every shared slot (95.8165%), Lodestar differed by one slot, and Teku confirmed 97.3926%, about 12,500 more slots.

The design choice that matters: replay compares clients on inputs that actually happened, so every divergence it finds is one mainnet would hit. It cannot find bugs on inputs mainnet never produced, and Xatu's view of attestations is "not a perfect recreation" of any one node's.

### Worked Example: The Teku parentBlockSupport Divergence

A follow-up run compared a Lighthouse build with a Teku branch over epochs 412000 to 418139, 195,190 slots ([ethPandaOps, May 14, 2026](https://investigations.ethpandaops.io/2026-05/fcr-implementation-divergence)):

| | Both confirmed | Both unconfirmed | Teku only | Lighthouse only |
|---|---|---|---|---|
| Slots | 186,874 | 5,785 | 2,388 | 143 |

First the investigation ruled out the input feed: the two runs took attestations from different sources, so it sampled 299 slots and found block-included voters exceeded gossip voters in all of them, by about 76 validators on average. A data difference would have pushed Lighthouse *up*, not down.

Then it compared intermediate values for slot 13,184,078. The rule confirms a block when support beats a safety threshold, and the threshold is lowered by a *support discount* for empty slots:

$$
\text{confirm} \iff \text{support} > \text{safety\_threshold}
$$

| Field | Lighthouse | Teku |
|---|---|---|
| support | 1,660,301 ETH | 1,654,605 ETH |
| support_discount | 0 | 544,432 ETH |
| safety_threshold | 1,893,004 ETH | 1,620,788 ETH |
| Verdict | fail by about 233k ETH | pass by about 34k ETH |

**Reading it:** the spec's `compute_empty_slot_support_discount` returns 0 when the parent is in the immediately previous slot, and Lighthouse does exactly that. Teku added a second term, `parentBlockSupport`, equal here to the weight of the 16,194 validators who voted for the parent, so its threshold fell by 272,216 ETH (half the discount in this slot) and the block passed. Every one of the 2,388 Teku-only slots traces to the same term. The extra confirmations were *unsafe* relative to the spec's proof, even though none turned out false on mainnet. The page does not say the branch was fixed, and the 143 Lighthouse-only slots were not investigated. (The page's own text gives Lighthouse support as 1,656,717 ETH from a separate calculation, against 1,660,301 in its table.)

This is the case differential testing exists for: one client was more permissive than the spec, the difference was 1.15 percentage points of slots, and no unit test written from the spec would have looked for a term the spec doesn't contain.

### Whole-Network Tests

- **Hive** builds a Docker image per client and per *simulator*; a simulator starts clients through Hive's HTTP API, runs scenarios over RPC and p2p, and reports results, which a public instance at hive.ethpandaops.io publishes continuously for suites like `ethereum/engine`, `ethereum/sync` and `devp2p` ([Hive overview](https://raw.githubusercontent.com/ethereum/hive/master/docs/overview.md)). It is best for "deterministic tests that have a known testing target" ([ethPandaOps testing overview](https://notes.ethereum.org/@ethpandaops/testing-overview-doc)).
- **Kurtosis and Assertoor** stand up multi-client networks from YAML and assert network-level facts (every client proposes, deposits and withdrawals land); **Attacknet** adds Chaos Mesh faults; **Blobber** injects conflicting or late blobs; **[[Testnet Lifecycle and Shadow Forks|shadow forks]]** start from snapshots of real chains ([ethPandaOps testing overview](https://notes.ethereum.org/@ethpandaops/testing-overview-doc)). See [[Fault Injection and Chaos Engineering]].
- **Multi-client assertions for upgrades.** The ePBS scenario catalog lists 173 scenarios, including CD-3, "All clients converge on same fork choice head despite implementation differences" ([ePBS testing scenarios](https://notes.ethereum.org/@bbusa/epbs-testing)); see [[Enshrined Proposer-Builder Separation]].

### Attribution: Who Is Wrong

A divergence is a lead, not a verdict. The usual triage order:

1. **Reproduce deterministically** with the exact input (vector, fuzz case, or replayed slot range).
2. **Rule out the harness and the data.** Different input feeds, test-runner shortcuts (fake signatures, skipped steps) and unreachable states cause many false alarms. APIDiffer's raw false discovery rate was 65.38% for Geth before an LLM-based filter cut it to 28.00% ([arXiv 2603.06029](https://arxiv.org/html/2603.06029v1)).
3. **Run the pyspec.** If one client differs from the spec, it has the bug. If the spec has no answer (Forky #7) or the wrong one (APIDiffer's proof-size bug), it is a spec bug.
4. **Diff intermediate values**, as in the Teku example, to find the line.
5. **Disclose privately.** Consensus divergences are exploitable chain splits; SpecTrum's 27 went to the Ethereum Protocol Bug Bounty Program, and Sigma Prime keeps its fuzzer private ([arXiv 2608.17738](https://arxiv.org/html/2608.17738); [beacon-fuzz](https://github.com/sigp/beacon-fuzz)).

## ***Where It Is Now***
---
*December 2026: generated fork choice tests are landing in clients, academic fuzzers report dozens of divergences, mainnet replay has been used to vet a new consensus feature before release, and the CL teams' own list of hardening work is mostly unfinished going into Glamsterdam.*

- **Fork choice compliance in clients.** In April the CL teams agreed each team should merge the compliance PRs and triage failures with Mikhail Kalinin ([CL hardening summary, Apr 30, 2026](https://hackmd.io/@nixorokish/CL-hardening-summary)). Lodestar's Gloas compliance PR passes all compliance tests and shipped in v1.48.0; review of it found that payload attestation (PTC) signatures were no longer verified anywhere in block processing, a possible "consensus split" that CI "did not catch" because runners use fake signatures, fixed in a separate PR ([lodestar#9761](https://github.com/ChainSafe/lodestar/pull/9761)). Lighthouse's PR for Fulu and Gloas was close to merge when last seen in Sep 2026 ([lighthouse#9710](https://github.com/sigp/lighthouse/pull/9710)).
- **Fuzzing gaps.** As of April: beaconfuzz sunset with Sigma Prime building a replacement, Lighthouse fuzzing its database, Lodestar planning Glamsterdam fuzzing, Prysm not fuzzing its state transition and dropped from one fuzzing cluster over justification-bits handling. About 4 of 38 hardening items from the Berlin brainstorm were done in the past year, and the teams said they "likely can't handle" 10 epochs of non-finality with maximal forking today ([CL hardening summary](https://hackmd.io/@nixorokish/CL-hardening-summary)); see [[Non-Finality Resilience Testing]].
- **Research tools.** SpecTrum (ASE '26, Oct 12 to 16, Munich): 27 divergences across Lighthouse, Lodestar, Nimbus, Prysm and Teku, "awaiting triage" at submission ([arXiv 2608.17738](https://arxiv.org/html/2608.17738)). APIDiffer (OOPSLA 2026): 72 API bugs, 65 confirmed or fixed, 63 new ([arXiv 2603.06029](https://arxiv.org/html/2603.06029v1)). The same model-plus-simulator approach appears outside Ethereum: Sonic's FMDSE checks Go consensus traces against a TLA+ model ([arXiv 2501.08550](https://arxiv.org/html/2501.08550v2)); see [[Formal Methods in Practice]].
- **Replay as a gate.** The FCR replay preceded the rule shipping behind flags in Lighthouse, Prysm and Lodestar; differential fuzzing between client pairs for FCR was proposed with no owner ([[Fast Confirmation Rules]]).
- **Glamsterdam.** ePBS forked Sepolia on Oct 6 and Hoodi on Dec 15, 2026, with mainnet targeted for Jan 26, 2027 ([[Enshrined Proposer-Builder Separation]]). Its multi-client scenario catalog shows no scenario marked passing on the page ([ePBS testing scenarios](https://notes.ethereum.org/@bbusa/epbs-testing)), and a Hive-style CL simulator (load a checkpoint state, feed signed blocks over p2p, assert the end state) was still unassigned in April ([CL hardening summary](https://hackmd.io/@nixorokish/CL-hardening-summary)).

## ***Trade-offs & Open Problems***
---
*Differential testing is cheap at finding disagreements and expensive at everything after: deciding who is right, reaching the inputs that matter, and seeing failures that don't change an output.*

- **Majority is not truth.** Shared configs, shared libraries and shared misreadings (Knight and Leveson's correlation) mean the odd one out may be the correct one, as on Holesky. Only the spec can assign blame, and the spec can be wrong.
- **Spec ambiguity shows up as bugs.** Forky's future-attestation case and FCR's empty-slot discount were both about the spec not pinning behavior tightly enough. Each one costs a spec change and a coordinated fix in several codebases.
- **Test harnesses hide real paths.** Fake BLS, skipped verification and test-only import paths let the Lodestar PTC signature gap pass every vector. Tests that run with real signatures cost more but check what mainnet checks.
- **Reachability.** Fuzzing raw states finds disagreements no chain can reach; fuzzing only valid chains is slower to reach deep cases. SpecTrum's premise-guided mutation is one answer; generating via `on_block` (block-level tests) is another not yet built ([STEEL](https://steel.ethereum.foundation/blog/2026-06-11_specs-as-models/)).
- **Timing and resource bugs don't diff.** Prysm's 2023 and 2025 incidents gave correct answers too slowly. The post-mortem's lesson is testing "with misbehaving nodes at mainnet-like scale" ([Prysm post-mortems](https://prysm.offchainlabs.com/docs/resources/mainnet-postmortems/)); that is [[Deterministic Simulation Testing]] and [[Fault Injection and Chaos Engineering]] territory, not differential testing; for Ethereum specifically see [[Non-Finality Resilience Testing]].
- **Replay fidelity.** Replay uses an observer's view of gossip, not any node's, and leaves out aggregates; a divergence that depends on message arrival order may not reproduce.
- **Noise and triage cost.** Legitimate differences (timestamps, optional fields, error wording) drown signals unless filtered, and filters can hide real bugs. See [[LLM Agents for Bug Hunting in Distributed Systems]] on triage as the bottleneck.
- **Secrecy versus shared tooling.** Consensus divergences are exploits, so the strongest fuzzers run privately; that slows sharing of harnesses and corpora across teams.
- **Ownership.** Several pieces (pairwise FCR fuzzing, the CL Hive simulator) had no owner in 2026. Differential testing spans teams, so it falls between them.

## ***Resources***
---
*Primary sources for the methods, then the incidents that show why each layer exists.*

- [Fork choice compliance test generator](https://ethresear.ch/t/fork-choice-compliance-test-suites-test-generator/19954) (TxRx, Jul 2024) and [initial report](https://hackmd.io/@ericsson49/fork-choice-compliance-initial-implementation-report).
- [beacon-fuzz](https://github.com/sigp/beacon-fuzz) (Sigma Prime): eth2fuzz, eth2diff, beaconfuzz_v2, trophy list.
- [Fork State-Aware Differential Fuzzing for Blockchain Consensus Implementations](https://softsec.kaist.ac.kr/~sangkilc/papers/kim-icse25.pdf) (Kim et al., ICSE 2025; [abstract](https://conf.researchr.org/details/icse-2025/icse-2025-research-track/145/Fork-State-Aware-Differential-Fuzzing-for-Blockchain-Consensus-Implementations)).
- [SpecTrum: Specification-Guided Differential Fuzzing for Ethereum Consensus Clients](https://arxiv.org/html/2608.17738) (Jeong, Dan, Ryu, Hwang, ASE 2026).
- [When Specifications Meet Reality: APIDiffer](https://arxiv.org/html/2603.06029v1) (Ma et al., OOPSLA 2026).
- [Finding Consensus Bugs in Ethereum via Multi-transaction Differential Fuzzing](https://www.usenix.org/conference/osdi21/presentation/yang) (Fluffy, OSDI 2021).
- [Specs as Models: category-partition testing for the consensus layer](https://steel.ethereum.foundation/blog/2026-06-11_specs-as-models/) (EF STEEL, Jun 2026).
- [ethPandaOps FCR simulator](https://ethpandaops.io/posts/fcr-simulator/) and [implementation divergence investigation](https://investigations.ethpandaops.io/2026-05/fcr-implementation-divergence).
- [Hive overview](https://raw.githubusercontent.com/ethereum/hive/master/docs/overview.md) and [ethPandaOps testing overview](https://notes.ethereum.org/@ethpandaops/testing-overview-doc).
- [CL hardening summary](https://hackmd.io/@nixorokish/CL-hardening-summary) (Apr 30, 2026) and [ePBS testing scenarios](https://notes.ethereum.org/@bbusa/epbs-testing).
- [Antithesis: Testing the Ethereum Merge](https://antithesis.com/case_studies/ethereum_merge).
- [Knight and Leveson, An Experimental Evaluation of the Assumption of Independence in Multi-Version Programming](https://www.kth.se/social/files/564df871f2765419e306178d/KnightLeveson.pdf) (IEEE TSE, 1986).
- [Formal Model Guided Conformance Testing for Blockchains](https://arxiv.org/html/2501.08550v2) (Sonic Research).
- Incidents: [Prysm post-mortems (May 2023, Dec 2025)](https://prysm.offchainlabs.com/docs/resources/mainnet-postmortems/), [Post-Fusaka summary](https://notes.ethereum.org/Qcl9AZy6SiWAoTCSwDUTJg), [Nethermind Jan 2024](https://hackmd.io/@nethermindclient/ByW9sX_R6), [Pectra Holesky incident](https://sigmaprime.io/blog/pectra-holesky-incident/), [2023 fork choice reorg disclosure](https://notes.ethereum.org/@djrtwo/2023-fork-choice-reorg-disclosure).
- Client diversity: [ethereum.org](https://ethereum.org/developers/docs/nodes-and-clients/client-diversity/), [Flashbots CL snapshot](https://collective.flashbots.net/t/a-consensus-layer-client-diversity-snapshot/5431).

## ***Related Notes***
---
*The consensus being tested, the features that exposed divergences, and the testing methods next door.*

- [[Fast Confirmation Rules]] — the rule whose mainnet replay found the Teku divergence.
- [[Validator Reward Design and Anti-Correlation Penalties]] — EIP-7716, which would charge validators more when a shared client bug takes them down together.
- [[Proof-of-Stake Consensus]] — Gasper, finality thresholds and the inactivity leak that set what a divergence costs.
- [[Liquid Staking and Stake Concentration]] — how much stake one client bug reaches through a large pool.
- [[Proposer Boost and Reorg Attacks]] — the fork-choice rules every client must match exactly.
- [[Enshrined Proposer-Builder Separation]] — Gloas, PTC votes and the 2026 test scenarios.
- [[Byzantine Fault Tolerance]] — correlated failures and why diversity isn't independence.
- [[Deterministic Simulation Testing]] — whole-system simulation, the Antithesis approach.
- [[Fault Injection and Chaos Engineering]] — Attacknet-style faults and blast radius.
- [[Executable Specifications as Test Oracles]] — how the pyspec and EELS are built, filled into vectors, and checked for coverage.
- [[Formal Methods in Practice]] — executable specs, models and trace checking.
- [[Mechanized Language Specifications]] — SpecTec, the DSL SpecTrum uses to make the consensus spec's validity conditions explicit (Compilers).
- [[LLM Agents for Bug Hunting in Distributed Systems]] — agents that generate hypotheses and triage findings.
- [[Safe Configuration Rollout]] — config errors like Holesky's deposit contract address.
- [[Compiler Testing and Fuzzing]] — McKeeman, Csmith and EMI, where differential testing grew up (Compilers).
- [[Differential Testing and Fuzzing of GPU Compilers and Libraries]] — the same idea for GPU stacks (GPU Programming).
- [[Shadow Traffic and Differential Testing]] — (planned) old and new code side by side on production requests.
- [[Weak Subjectivity and Checkpoint Sync]] — (planned) the checkpoint states replay and simulators start from.
- [[Non-Finality Resilience Testing]] — the survival half of client testing: devnets that break finality on purpose, and what Holesky 2025 did to client memory and disk.
- [[Testnet Lifecycle and Shadow Forks]] — the ladder of devnets, shadow forks and public testnets these tests feed into, and how each network is retired.
