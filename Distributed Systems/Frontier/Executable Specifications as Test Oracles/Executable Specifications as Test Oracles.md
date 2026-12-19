---
aliases:
  - Executable Specifications
  - Executable Specs
  - Reference Implementations as Oracles
  - Spec-Generated Test Vectors
tags:
  - distributed-systems
  - frontier
  - testing
  - formal-methods
  - specification
  - ethereum
  - conformance
status: complete
sources:
  - https://discovery-pp.ucl.ac.uk/id/eprint/1471263/1/06963470.pdf
  - https://alastairreid.github.io/papers/fmcad2016-trustworthy.pdf
  - https://ethereum.github.io/consensus-specs
  - https://ethereum.github.io/consensus-specs/docs/new-feature
  - https://eth2book.info/latest/appendices/running/
  - https://blog.ethereum.org/2023/08/29/eel-spec
  - https://eest.ethereum.org/main/filling_tests
  - https://steel.ethereum.foundation/docs/execution-specs/specs/adding_a_new_eip/
  - https://steel.ethereum.foundation/blog/2025-11-04_weld_final/
  - https://steel.ethereum.foundation/blog/2026-06-11_specs-as-models/
  - https://arxiv.org/html/2608.17738
  - https://github.com/leanEthereum/leanSpec
  - https://github.com/ethereum/EthLib
  - https://arxiv.org/pdf/2407.01688
  - https://aws.amazon.com/blogs/opensource/lean-into-verified-software-development
  - https://queue.acm.org/detail.cfm?id=3712057
  - https://arxiv.org/html/2404.16075v2
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Where an Oracle Comes From|Where an Oracle Comes From]]
    - [[#Executable Spec, Model or Proof|Executable Spec, Model or Proof]]
    - [[#Two Coverages, Not One|Two Coverages, Not One]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Fill Once, Consume Everywhere|Fill Once, Consume Everywhere]]
    - [[#The Consensus Layer pyspec|The Consensus Layer pyspec]]
    - [[#The Execution Layer - EELS and Its Tests|The Execution Layer - EELS and Its Tests]]
    - [[#Measuring How Much of the Spec Is Tested|Measuring How Much of the Spec Is Tested]]
    - [[#When the Oracle Is Wrong|When the Oracle Is Wrong]]
    - [[#Checking Traces Instead of Outputs|Checking Traces Instead of Outputs]]
    - [[#Beyond Ethereum|Beyond Ethereum]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*An executable specification is a reference implementation written to be read, whose output defines what "correct" means. It turns the oracle problem (who knows the right answer?) into a lookup: run the spec, record the answer, and make every real implementation match it.*

- **The pattern:** write the spec as runnable code, use it to "fill" test vectors, and have every implementation "consume" them. Ethereum does this for both layers: the consensus pyspec and the execution layer's EELS ([consensus-specs](https://ethereum.github.io/consensus-specs); [EEST docs](https://eest.ethereum.org/main/filling_tests)).
- **Why it beats client-vs-client comparison:** comparing implementations says *something* is wrong; comparing against the spec says *who*. See [[Differential Testing of Consensus Clients]] for the comparison side.
- **The catch:** the oracle is only as good as the spec and its tests. In 2026 a mechanized copy of the consensus spec showed the official tests exercised both outcomes of only 46.3% of its validity checks ([SpecTrum, ASE 2026](https://arxiv.org/html/2608.17738)), and a coverage review found a real spec bug no other review had caught ([STEEL, Jun 2026](https://steel.ethereum.foundation/blog/2026-06-11_specs-as-models/)).
- **Outside Ethereum:** AWS checks Cedar's Rust code against a Lean model by differential random testing ([Cedar, FSE 2024](https://arxiv.org/pdf/2407.01688)); ARM ran over 11,000 conformance programs against its executable architecture spec ([Reid, FMCAD 2016](https://alastairreid.github.io/papers/fmcad2016-trustworthy.pdf)); TLA+ trace validation checks logs from real systems against a spec ([Cirstea et al., 2024](https://arxiv.org/html/2404.16075v2)).
- **2026 status:** an Ethereum EIP can only be Considered for Inclusion if it has a reference EELS implementation ([STEEL docs](https://steel.ethereum.foundation/docs/execution-specs/specs/adding_a_new_eip/)), so the spec is written before the clients.

## ***The Problem***

---

*Testing needs an oracle, and for protocols with several independent implementations the oracle has to be exact down to the last bit. Prose specs can't be run, so they drift from the code, and nobody can tell which side is wrong.*

A test needs two things: an input and a way to decide whether the output is right. The second part is the **oracle problem**. Barr, Harman, McMinn, Shahbaz and Yoo define a test oracle as "a procedure that distinguishes between the correct and incorrect behaviors of the System Under Test" ([IEEE TSE 2015](https://discovery-pp.ucl.ac.uk/id/eprint/1471263/1/06963470.pdf)). For a sort function that's easy. For "what is the state root after applying this block to this state under this fork", nobody can work it out by hand.

Three things make it worse for distributed protocols:

- **Bit-exact agreement.** STEEL names five independent consensus clients (Prysm, Lighthouse, Teku, Lodestar, Nimbus) that must produce identical output ([STEEL](https://steel.ethereum.foundation/blog/2026-06-11_specs-as-models/)). A one-bit difference is a chain split, not a cosmetic bug. See [[Proof-of-Stake Consensus]].
- **Majority isn't truth.** If three clients agree and two don't, the three may share a bug. Comparing implementations finds disagreement but can't assign blame ([[Differential Testing of Consensus Clients]]).
- **Prose specs are untested programs.** ARM's architects put it bluntly about their own pseudocode: "Large specifications are as likely to contain errors as large programs" ([Reid, FMCAD 2016](https://alastairreid.github.io/papers/fmcad2016-trustworthy.pdf)). A spec nobody runs is a spec nobody has debugged.

An executable spec addresses all three: it is one implementation everyone agrees is authoritative, written so humans can review it, and run so its bugs show up.

## ***Foundations***

---

*Three ideas: where oracles come from, how an executable spec differs from a model or a proof, and why "how much of the spec do the tests cover" is a separate question from "does the code match the spec".*

### Where an Oracle Comes From

Barr et al. sort oracles into four kinds ([IEEE TSE 2015](https://discovery-pp.ucl.ac.uk/id/eprint/1471263/1/06963470.pdf)):

| Kind | Source of truth | Example in this vault |
|---|---|---|
| **Specified** | A formal specification judges behavior | pyspec vectors, Cedar's Lean model, TLA+ trace validation |
| **Derived** | Other artifacts: docs, past runs, other versions or implementations (a "pseudo-oracle") | Client-vs-client comparison in [[Differential Testing of Consensus Clients]], Csmith in [[Compiler Testing and Fuzzing]] |
| **Implicit** | General knowledge that needs no spec: crashes, deadlocks | Crash fuzzing, [[Deterministic Simulation Testing]] invariants |
| **Human** | A person judges | Reviewing a devnet by eye |

An executable spec is a specified oracle that happens to look like an implementation. The survey notes the catch for any model-based oracle: models "do not usually fully specify the system", so outputs must be compared at a level of abstraction both sides share. Ethereum's specs try to avoid this by being complete for the functions they cover: same inputs, same outputs, bit for bit.

### Executable Spec, Model or Proof

"Formal spec" covers very different artifacts. What matters for testing is what the artifact can answer.

| Artifact | What it answers | Granularity | Example |
|---|---|---|---|
| **Executable spec** | "Given this exact input, what is the exact output?" | Same interface as the implementation | pyspec, EELS, ARM ASL, Cedar's Lean evaluator |
| **Abstract design model** | "Can any interleaving violate this invariant?" | Coarser than code; merges steps | TLA+, P (see [[Formal Methods in Practice]]) |
| **Proof** | "Does this property hold for all inputs?" | Theorem about the model or code | Cedar's Lean proofs, IronFleet |

The rows combine. Cedar's Lean model is executable (used as a test oracle) and proven (seven properties such as "forbid trumps permit" and "default deny") ([Cedar, FSE 2024](https://arxiv.org/pdf/2407.01688)). The trend toward one source that is readable, runnable and provable is covered from the language side in [[Mechanized Language Specifications]].

What an executable spec gives up: **speed and realism**. Ethereum's guidance for spec authors is that "Readability and simplicity are more important than efficiency and optimization" ([consensus-specs, new feature guide](https://ethereum.github.io/consensus-specs/docs/new-feature)). A spec written that way is too slow to run a network, and it leaves out networking, storage and timing.

### Two Coverages, Not One

A test suite generated from a spec can fail in two separate ways:

1. **The implementation departs from the spec** on some input. Vectors catch this only for inputs they include.
2. **The vectors miss part of the spec.** Every branch the tests never take is a place where all clients can be wrong in different ways and still pass.

The second is measured by **premise coverage**: for each boolean condition (premise) $p$ in the spec, record which outcomes the test suite produces.

$$
\text{cov} = \frac{\left|\{\,p \in P_{\text{falsifiable}} : \text{tests make } p \text{ both true and false}\,\}\right|}{|P_{\text{falsifiable}}|}
$$

**In plain English:** a validity check counts as covered only if some test passes it and some test fails it. Checks that can never be false (tautologies) are left out of the denominator.

**Worked example.** A function has four checks: `index < len(validators)`, `not validator.slashed`, `epoch >= activation_epoch`, `total_balance <= UINT64_MAX / 2`. The suite has tests where each of the first three is both true and false, but every test passes the overflow check. Coverage is 3/4 = 75%, and the uncovered branch is exactly where a client written in a language with silent wraparound could differ from one that throws. This is not hypothetical: SpecTrum's running example is an overflow check `total_bal <= $UINT64_MAX / 2` that the official tests evaluated true 21 times and false 0 times ([SpecTrum](https://arxiv.org/html/2608.17738)).

## ***How We Got Here***

---

*From a 1988 test-design method and a 2016 hardware spec that turned out to need debugging, to Ethereum making the executable spec the gate an EIP must pass. The arc is from "the spec describes the code" to "the spec is the first implementation".*

```mermaid
timeline
    title Executable specs as test oracles
    1988 : Ostrand and Balcer, category-partition testing
    2015 : Barr et al. survey the oracle problem
    2016 : ARM ASL made executable, run against conformance suites
    2019-2020 : Beacon Chain pyspec, tests generated from markdown
    2021 : eth1.0-specs begins (later EELS)
    2023 : EELS announced, fills and passes ethereum/tests
    2024 : Cedar Lean model as DRT oracle : TLA+ trace validation (SEFM)
    2025 : The Weld merges EELS and its tests into one repo
    2026 : STEEL category-partition review : SpecTrum premise coverage : leanSpec fills Lstar vectors
```

- **Category-partition, 1988.** Ostrand and Balcer's method splits each input into categories, picks representative choices, and prunes impossible combinations. STEEL's 2026 review cites it as the basis for treating the spec as the model to partition ([STEEL](https://steel.ethereum.foundation/blog/2026-06-11_specs-as-models/)).
- **ARM, 2016.** Reid's team turned over 50,000 lines of ARM pseudocode into an executable language (ASL), changing about 12% of lines in the syntax and type cleanup and adding 8,190 lines of support code, then ran ARM's architecture validation suites against it: over 11,000 AArch64 test programs (2.5 billion instructions) and over 3,500 M-class programs. Pass rates were 98 to 100% by category, and the exercise found bugs in the spec, the test suites and the English text ([FMCAD 2016](https://alastairreid.github.io/papers/fmcad2016-trustworthy.pdf)).
- **Beacon Chain specs.** The consensus specs were written as markdown with Python blocks that build into a runnable package; Ben Edgington notes "Being written in Python, the spec itself is executable", useful above all for generating test cases ([Upgrading Ethereum](https://eth2book.info/latest/appendices/running/)).
- **EELS, 2021 to 2023.** The execution layer had the Yellow Paper, whose notation was hard to read. A ConsenSys Quilt and EF project begun in 2021 as eth1.0-specs became EELS, announced Aug 29, 2023 as "a Python reference implementation of the core components of an Ethereum execution client" that "fills tests, and passes existing ones" ([EF blog](https://blog.ethereum.org/2023/08/29/eel-spec)). Its stated goal: become "the default way to specify Core EIPs".
- **2024.** AWS described Cedar's Lean model, used both for proofs and as the oracle for differential random testing ([AWS blog, Apr 8, 2024](https://aws.amazon.com/blogs/opensource/lean-into-verified-software-development)); Cedar's earlier model was in Dafny ([ACM Queue](https://queue.acm.org/detail.cfm?id=3712057)). Cirstea, Kuppe, Loillier and Merz showed how to check implementation logs against TLA+ specs with TLC ([arXiv 2404.16075](https://arxiv.org/html/2404.16075v2)).
- **2025.** "The Weld" merged EELS and its test framework into one repository ([STEEL, Nov 2025](https://steel.ethereum.foundation/blog/2025-11-04_weld_final/)).
- **2026.** STEEL applied category-partition testing to spec functions and SpecTrum mechanized the consensus spec to measure premise coverage. Both sit at the boundary between this note and [[Differential Testing of Consensus Clients]].

## ***How It Works***

---

*The core loop is simple: run the spec on chosen inputs, freeze the results as vectors, and make every implementation reproduce them. The interesting parts are how each spec is built, how to tell whether the vectors are enough, and what happens when the spec itself is wrong.*

### Fill Once, Consume Everywhere

Ethereum's test docs name the two halves. **Filling** turns Python test cases into JSON fixtures by running them through a transition tool (t8n) that "is mainly responsible for calculating the post-state". **Consuming** is each client running those fixtures through its own runner or through Hive ([EEST docs](https://eest.ethereum.org/main/filling_tests)).

```mermaid
flowchart LR
    T[Python test case: pre-state, inputs, scenario] --> F[fill]
    S[Executable spec: pyspec or EELS] --> F
    F --> V[Test vectors: pre-state, input, expected post-state or failure]
    V --> C1[Client A runner]
    V --> C2[Client B runner]
    V --> C3[Client C runner]
    C1 --> R{Match?}
    C2 --> R
    C3 --> R
    R -->|no| B[Bug in client, or in spec, or in test]
```

Two rules make this work:

- **The filler isn't exempt.** "Clients must consume the tests to be considered correctly tested, even if that client was used to fill the tests" ([EEST docs](https://eest.ethereum.org/main/filling_tests)). A production client can serve as the t8n for an unreleased fork, but it still has to pass the frozen output through its normal code path.
- **Filling isn't proof.** The same page warns that some tests, such as certain gas calculations, "may let subtle inconsistencies pass". A vector checks one input, not a property.

### The Consensus Layer pyspec

The consensus specs are markdown documents "arranged by upgrade", where "Each upgrade builds on the previous, specifying only what it changes" ([consensus-specs](https://ethereum.github.io/consensus-specs)). The build turns them into Python:

1. A feature or fork gets a folder of markdown (`beacon-chain.md`, `fork.md`, often `fork-choice.md`, `validator.md`).
2. A spec builder in `pysetup/spec_builders/` tells the build which markdown files belong to the fork and which fork it extends (`PREVIOUS_FORK_OF`) ([new feature guide](https://ethereum.github.io/consensus-specs/docs/new-feature)).
3. `make pyspec` emits one Python module per fork under `tests/core/pyspec/eth2spec/`, each "built automatically from the markdown source", in a `mainnet` and a `minimal` preset; minimal "runs with lower resource requirements" ([Upgrading Ethereum](https://eth2book.info/latest/appendices/running/)).
4. Tests written against the pyspec are run by generators for every fork in `TESTGEN_FORKS`, and the resulting vectors are published as release assets and nightly artifacts ([consensus-specs](https://ethereum.github.io/consensus-specs); [new feature guide](https://ethereum.github.io/consensus-specs/docs/new-feature)).

The markdown is the spec and the code at once: a reviewer reads `process_proposer_slashing` as a numbered list of `assert`s, and the build runs those same lines. The vector formats (state transitions, operations, fork choice step sequences) and how clients wire them in are in [[Differential Testing of Consensus Clients]].

What a pure Python function can't express stays outside the vectors: gossip timing, peer behavior, resource limits. Those are tested by network simulation and devnets ([[Testnet Lifecycle and Shadow Forks]], [[Non-Finality Resilience Testing]]).

### The Execution Layer - EELS and Its Tests

EELS made the opposite structural choice. Instead of each fork stating a diff, it keeps "a complete snapshot of the protocol at each fork", unlike EIPs (which propose changes) and production clients (which "often mix multiple forks in one codepath") ([EF blog](https://blog.ethereum.org/2023/08/29/eel-spec)).

| Choice | Consensus pyspec | EELS |
|---|---|---|
| Source format | Markdown with Python blocks | "Just regular Python" |
| Fork layout | Each upgrade states only what it changes | Full copy of the protocol per fork (`src/ethereum/forks/<fork>`) |
| Reading one fork | Mentally merge the chain of diffs | Read one folder |
| Seeing what changed | Read the new fork's file | Tooling diffs two forks |
| Test generation | Generators run pyspec tests | `fill` with EELS as the default t8n |

Sources: [consensus-specs](https://ethereum.github.io/consensus-specs), [EF blog](https://blog.ethereum.org/2023/08/29/eel-spec), [STEEL docs](https://steel.ethereum.foundation/docs/execution-specs/specs/adding_a_new_eip/).

By default EELS is the t8n used "to generate test fixtures for all forks that have been deployed to Ethereum mainnet", and EIP authors are encouraged to implement their EIP in EELS so fixtures exist for features still in development ([EEST docs](https://eest.ethereum.org/main/filling_tests)). Since then the encouragement has become a gate: "An EIP can only be CFI'd (Considered For Inclusion) if it has a reference EELS implementation." The workflow is a branch `eips/<fork>/eip-<number>`, code in that fork's folder, then tests; "the reference implementation can then be used to fill the tests and generate the test vectors" ([STEEL docs](https://steel.ethereum.foundation/docs/execution-specs/specs/adding_a_new_eip/)).

Until 2025 the spec and its tests lived in two repositories (execution-specs and execution-spec-tests), which meant pinning an EELS branch in a config file, hard test-to-spec coverage, and no way to step from a test into spec code in a debugger. The Weld merged them. Test PRs now target `forks/<fork>` or `eips/<fork>/<eip>` branches, the branch's EELS is used automatically, and spec line coverage comes from `uv run fill ... --cov=src/ethereum`. Releases for clients still come from `ethereum/execution-spec-tests` ([STEEL, Nov 2025](https://steel.ethereum.foundation/blog/2025-11-04_weld_final/)).

### Measuring How Much of the Spec Is Tested

Two 2026 efforts measure the second coverage from [[#Two Coverages, Not One|Foundations]], from opposite ends.

**SpecTrum: mechanize the spec, then count premises.** Jeong, Dan, Ryu and Hwang translated the consensus spec into the SpecTec DSL (the tool that generates the WebAssembly spec; see [[Mechanized Language Specifications]]): 2,632 lines, 65 state-modifying relations, 138 helper functions and 392 premises, checked against 910 official tests with full agreement ([arXiv 2608.17738](https://arxiv.org/html/2608.17738)).

- **Making implicit checks explicit.** 104 of the premises were guards the authors had to insert because the Python spec relies on exceptions: 80 for fixed-width arithmetic, 23 for index access or list-length agreement, 1 for a non-zero divisor.
- **Coverage.** Of 392 premises, 111 can't be false (56 tautologies, 55 closing branches). The official tests drive both outcomes of 46.3% of the rest; SpecTrum's generated tests reach 91.1%. 151 conditions were uncovered by the official tests, 81 of them inserted premises.
- **Payoff.** Mutations aimed at negating uncovered premises found 27 cross-client divergences across Lighthouse, Lodestar, Nimbus, Prysm and Teku; 22 of the 27 needed the inserted premises. Some were silent: clients accepted the same input and computed different post-states.

**STEEL: partition the Python directly.** Instead of a second formal model, STEEL treats the pyspec as the model: "Every assert defines a partition boundary: inputs that satisfy it and inputs that do not." Each function gets a spec-doc (fields read and written, checks, helpers, constants, existing tests), then an equivalence-partition table of dimensions, classes and ON/IN/OUT boundary values, with constraints pruning combinations that can't happen ([STEEL, Jun 2026](https://steel.ethereum.foundation/blog/2026-06-11_specs-as-models/)).

| Function | Scenarios | Covered before | After |
|---|---|---|---|
| `process_proposer_slashing` | 25 (21 boundaries) | 18 (72%); 5 boundaries untested | 24 (96%) after PR #4871 added 20 tests |
| `process_deposit_request` | 23 | 17 (74%) | PR #4906; two gaps dropped (fixtures too large) |
| `process_withdrawals` | 4-phase pipeline, shared budget of 16 | spec-doc PR #4830 | found a spec bug (PR #4835) |
| `process_attester_slashing` | 7 named scenarios | n/a | CrossHair symbolic execution produced 42 concrete cases for the same behavior |

**Worked example.** `process_proposer_slashing` has 13 dimensions (P1 to P13 in STEEL's table). Take one: the check that the two headers' slots are equal. Its classes are *equal* (valid) and *different* (invalid); boundaries for numeric checks add ON (exactly at the limit), IN (just inside) and OUT (just outside). A suite that only ever sends equal slots covers one class of that dimension. Multiply across dimensions, remove combinations that can't occur (a later check is unreachable if an earlier one fails), and you get 25 meaningful scenarios, each of which needs at least one vector.

The two approaches agree on the lesson: hand-written vectors cover the cases authors thought of, and roughly a quarter to half of the spec's decision points went untested until someone measured.

### When the Oracle Is Wrong

An executable spec moves the trust problem; it doesn't remove it. Every vector filled from a buggy spec encodes the bug, and the client that gets it "right" fails the test.

- **Spec bugs found by review.** STEEL's withdrawals analysis found that `update_next_withdrawal_validator_index`, inherited from Capella, would treat a Gloas index carrying `BUILDER_INDEX_FLAG` as a validator index and reference a validator that doesn't exist: "The bug was real, no other review process had caught it" ([STEEL](https://steel.ethereum.foundation/blog/2026-06-11_specs-as-models/)). See [[Enshrined Proposer-Builder Separation]] for builders in Gloas.
- **Implicit behavior.** Python integers don't overflow, and a failed list index raises. The spec's meaning in those cases is "whatever the Python exception does", which a Rust or Go client has to reproduce explicitly. SpecTrum's 104 inserted guards are a count of how much the spec leaves to the host language ([SpecTrum](https://arxiv.org/html/2608.17738)). This is the same issue as undefined behavior in language specs ([[Undefined Behavior and Compiler Semantics]]).
- **Two sources disagreeing.** At ARM, the English text and the pseudocode disagreed; a test followed one and the simulator the other. Architects ruled the pseudocode correct and all three were fixed ([FMCAD 2016](https://alastairreid.github.io/papers/fmcad2016-trustworthy.pdf)).
- **Bugs testing can't reach.** Cedar's proofs found a non-termination bug in the validator that differential testing had missed "because triggering inputs were extremely unlikely to be generated" ([Cedar](https://arxiv.org/pdf/2407.01688)). A proof about the spec complements tests from the spec.

When a client and the spec disagree, triage has three candidates: the client, the spec, or the test's setup. The attribution steps are in [[Differential Testing of Consensus Clients]].

### Checking Traces Instead of Outputs

Vectors work when the system is a function: state in, state out. A replicated service isn't. Its "output" is a sequence of events across nodes, timing varies, and the spec is an abstract design model, not code. **Trace validation** adapts the oracle idea: log what the implementation did, then ask whether the spec allows that behavior ([Cirstea et al., arXiv 2404.16075](https://arxiv.org/html/2404.16075v2)).

```mermaid
sequenceDiagram
    participant I as Implementation (instrumented)
    participant L as Trace file (JSON, one entry per step)
    participant T as TraceSpec (TLA+)
    participant C as TLC model checker
    I->>L: notifyChange(var, value) and log(event, args)
    L->>T: read trace as a sequence
    T->>C: Spec constrained so step i must match trace entry i
    C->>C: search behaviors of Spec consistent with the trace
    alt some behavior matches every entry
        C-->>I: trace validated
    else no behavior matches
        C-->>I: longest matching prefix, debug with breakpoints
    end
```

The condition TLC checks is that it reached the end of the trace:

$$
\exists\, \sigma \in \text{Behaviors}(\textit{Spec}) :\; \forall i \le n,\; \sigma_i \models \textit{Match}(\tau_i) \qquad \text{checked as}\quad \text{diameter} - 1 = \text{Len}(\textit{Trace})
$$

**In plain English:** some run the spec permits must agree with every logged step. Variables the log doesn't record are left free, and TLC searches over them.

**Worked example (from the paper's two-phase commit case).** A coordinator counts "Prepared" messages and commits when the count reaches the number of resource managers (RMs). With 3 RMs, RM1 sends Prepared, its message is resent, and RM2 sends Prepared: the counter reads 3 and the coordinator commits while RM3 is undecided. The logged trace has a commit step whose precondition in the spec (every RM prepared) is false, so TLC can't extend any behavior past that entry, and the longest matching prefix points at the commit. That was a real bug in a counter-based implementation; the spec counts a set of RMs, not messages ([arXiv 2404.16075](https://arxiv.org/html/2404.16075v2)).

How much you log decides the cost. For 2PC with 16 RMs and a trace of 90 steps, logging variables and events with arguments explored 91 states; logging only event names explored about 557,000 states under DFS, though the bug was still found in under a minute ([arXiv 2404.16075](https://arxiv.org/html/2404.16075v2)). Case studies included two Raft implementations and Microsoft's CCF, where the method uncovered serious safety violations and now runs in CI; the authors note etcd adopted the approach. MongoDB's failed attempt to do the same for its server, and P's PObserve for production logs, are in [[Formal Methods in Practice]].

### Beyond Ethereum

| System | Executable spec | How it is used as an oracle | Numbers |
|---|---|---|---|
| **Cedar** (AWS authorization) | Lean model of evaluator, authorizer and validator | Differential random testing (DRT) of the Rust implementation, daily, with cargo-fuzz and type-directed generators | Lean model 1,673 lines, proofs 5,714, Rust production 15,693; DRT and property tests found 21 bugs, proofs 4; median authorization 6 µs in Lean vs 10 µs in Rust ([Cedar, FSE 2024](https://arxiv.org/pdf/2407.01688)) |
| **ARM v8-A and v8-M** | ASL interpreted by Architecture Explorer | Run ARM's conformance suites and random instruction sequences; bounded model checking of five processors' RTL against it | 11,000+ and 3,500+ test programs; 98 to 100% pass by category ([FMCAD 2016](https://alastairreid.github.io/papers/fmcad2016-trustworthy.pdf)) |
| **TLA+ services** (CCF, Raft implementations) | TLA+ design spec plus a trace spec | TLC checks logged traces | See above ([arXiv 2404.16075](https://arxiv.org/html/2404.16075v2)) |
| **AWS services** | P models, TLA+, executable Rust reference models | PObserve checks production logs; ShardStore compares models to code; Aurora sharding fuzzed against the unsharded engine | Brooker and Desai call specs "test oracles that provide the correct answers" ([ACM Queue](https://queue.acm.org/detail.cfm?id=3712057)) |
| **WebAssembly, Rust, C** | SpecTec, MiniRust, Cerberus | Run test programs to get the allowed results | See [[Mechanized Language Specifications]] |

Cedar is the clearest case of the "the model must be complete" rule. The team's models "should be as feature complete as possible, so that proofs about them ... apply to the full language ... and so that the models can be used as oracles for differential testing" ([Cedar](https://arxiv.org/pdf/2407.01688)). An executable spec that skips features can't judge inputs that use them.

## ***Where It Is Now***

---

*As of December 2026, Ethereum treats the executable spec as the first implementation of every change, measures how much of it its tests reach, and is building the same machinery for its next consensus design. Outside Ethereum the pattern is spreading through trace validation and verification-guided development.*

- **Spec first, by rule.** An EIP needs a reference EELS implementation before it can be Considered for Inclusion, and tests for it are filled from that implementation ([STEEL docs](https://steel.ethereum.foundation/docs/execution-specs/specs/adding_a_new_eip/)). The unified repository's fork branches include `forks/amsterdam` and EIP branches such as `eips/amsterdam/eip-7928` ([STEEL, Nov 2025](https://steel.ethereum.foundation/blog/2025-11-04_weld_final/)). STEEL's stated next steps are shared types between spec and tests, so tests can use spec types directly.
- **Coverage becomes a deliverable.** STEEL's category-partition PRs raised `process_proposer_slashing` scenario coverage from 72% to 96% and found the Gloas withdrawals spec bug ([STEEL, Jun 2026](https://steel.ethereum.foundation/blog/2026-06-11_specs-as-models/)). The author's proposed next step, generating block-level tests by working backwards from an operation-level scenario through `on_block`, is unbuilt: "I have not built this."
- **Mechanized consensus spec.** SpecTrum (ASE '26, Munich, Oct 12 to 16) reported 27 divergences to the Ethereum bug bounty, "awaiting triage" at submission ([arXiv 2608.17738](https://arxiv.org/html/2608.17738)). Its premise-coverage tool is a second, independent check on the pyspec's own tests.
- **The next consensus design starts with a spec.** leanSpec is the "Lean Ethereum protocol specifications and test vector generation framework": Python, with `uv run fill --clean --fork=Lstar` to fill vectors, consensus tests for fork choice, state transition and SSZ, cryptographic subspecs including XMSS signatures, and API conformance tests run against an external client ([leanSpec](https://github.com/leanEthereum/leanSpec)). See [[Post-Quantum Signature Aggregation]].
- **Proven primitives under the spec.** EthLib, under the ethereum GitHub organization, collects "Formally verified Ethereum primitives, written in Lean" (BLS12-381, KZG commitments, XMSS), with Python bindings clients can use "temporarily until a native implementation exists" ([EthLib](https://github.com/ethereum/EthLib)). It doesn't say how it relates to the pyspec; it is the Cedar-style "executable and proven" corner arriving for Ethereum's cryptography.
- **Industry.** AWS describes specs as test oracles across its testing practices ([ACM Queue](https://queue.acm.org/detail.cfm?id=3712057)); Cedar runs DRT daily on supported versions ([Cedar](https://arxiv.org/pdf/2407.01688)). TLA+ trace validation runs in CCF's CI ([arXiv 2404.16075](https://arxiv.org/html/2404.16075v2)).
- **AI.** Writing faithful specs is the expensive step, and 2026 benchmarks show LLMs still struggle to write TLA+ that conforms to real system traces; see [[Formal Methods in Practice]] and [[AI-Assisted Protocol Design]]. STEEL's method was run with AI coding agents and structured prompts ([STEEL](https://steel.ethereum.foundation/blog/2026-06-11_specs-as-models/)).

## ***Trade-offs & Open Problems***

---

*An executable spec buys an unambiguous oracle with readability-first code that someone must maintain at every fork. Its limits are the inputs nobody fills, the behavior a function can't express, and the bugs the spec shares with every client that trusts it.*

| Choice | Gain | Cost |
|---|---|---|
| Readable Python over fast code | Reviewable by researchers and client teams ([new feature guide](https://ethereum.github.io/consensus-specs/docs/new-feature)) | Slow; needs a `minimal` preset to run tests at all |
| Diff per fork (pyspec) | Each change is small and visible | Understanding one fork means merging a chain of files |
| Full copy per fork (EELS) | One folder is the whole protocol ([EF blog](https://blog.ethereum.org/2023/08/29/eel-spec)) | Fixes must be applied to several copies; diffs need tooling |
| Spec as authority | Blame is decidable | Spec bugs propagate into every vector |
| Fixed vectors | Cheap, deterministic, every client runs them | Only cover inputs someone wrote; 46.3% premise coverage ([SpecTrum](https://arxiv.org/html/2608.17738)) |
| Trace validation | Checks real runs of real code | Needs instrumentation; partial logs blow up the search ([arXiv 2404.16075](https://arxiv.org/html/2404.16075v2)) |

Open problems:

- **Who checks the checker.** STEEL's and SpecTrum's results mean the pyspec's own tests had large gaps for years. Measuring spec coverage is new; making it a standing CI metric is not yet done.
- **Host-language semantics leak into the spec.** Python's unbounded integers and exceptions define behavior that clients must emulate. Making those checks explicit, as SpecTrum's inserted premises do, changes the spec's text and its readability.
- **Reaching deep states.** Operation-level vectors start from arbitrary states that no chain may reach. Block-level generation through `on_block` is proposed but unbuilt ([STEEL](https://steel.ethereum.foundation/blog/2026-06-11_specs-as-models/)).
- **What functions can't say.** Timing, gossip, resource exhaustion and liveness are outside a deterministic state-transition spec. They need simulation and network tests ([[Deterministic Simulation Testing]], [[Non-Finality Resilience Testing]]).
- **Abstraction gap for design specs.** Trace validation works best when the spec's steps match the code's; MongoDB's attempt failed because its spec merged steps the code does separately ([[Formal Methods in Practice]]). The paper's remedies (log at linearization points, treat resends as stuttering, compose actions) each need judgment.
- **Completeness versus effort.** A spec that omits a feature can't judge inputs using it (Cedar's "feature complete" rule), but every added feature is more code to review and keep in sync with every fork.

## ***Resources***

---

*Start with the EEST filling docs and the STEEL post for how Ethereum runs the pattern day to day, then Cedar and ARM for the same idea outside blockchains.*

- [EEST: Filling tests](https://eest.ethereum.org/main/filling_tests) — fill vs consume, t8n, EELS as default filler.
- [STEEL: Adding a new EIP to EELS](https://steel.ethereum.foundation/docs/execution-specs/specs/adding_a_new_eip/) — the CFI rule.
- [STEEL: The Weld is complete](https://steel.ethereum.foundation/blog/2025-11-04_weld_final/) (Nov 2025).
- [STEEL: Specs as Models, category-partition testing for the consensus layer](https://steel.ethereum.foundation/blog/2026-06-11_specs-as-models/) (Jun 2026).
- [SpecTrum: Specification-Guided Differential Fuzzing for Ethereum Consensus Clients](https://arxiv.org/html/2608.17738) (ASE 2026).
- [EF blog: Execution Layer Specification (EELS)](https://blog.ethereum.org/2023/08/29/eel-spec) (Aug 2023).
- [consensus-specs](https://ethereum.github.io/consensus-specs) and its [new feature guide](https://ethereum.github.io/consensus-specs/docs/new-feature); [Upgrading Ethereum, Running the spec](https://eth2book.info/latest/appendices/running/).
- [leanSpec](https://github.com/leanEthereum/leanSpec) and [EthLib](https://github.com/ethereum/EthLib).
- [How We Built Cedar: A Verification-Guided Approach](https://arxiv.org/pdf/2407.01688) (FSE 2024 industry) and [Lean Into Verified Software Development](https://aws.amazon.com/blogs/opensource/lean-into-verified-software-development) (AWS, Apr 2024).
- [Reid et al., Trustworthy Specifications of ARM v8-A and v8-M System Level Architecture](https://alastairreid.github.io/papers/fmcad2016-trustworthy.pdf) (FMCAD 2016).
- [Cirstea, Kuppe, Loillier, Merz, Validating Traces of Distributed Programs Against TLA+ Specifications](https://arxiv.org/html/2404.16075v2) (SEFM 2024, extended version).
- [Barr et al., The Oracle Problem in Software Testing: A Survey](https://discovery-pp.ucl.ac.uk/id/eprint/1471263/1/06963470.pdf) (IEEE TSE 2015).
- [Brooker and Desai, Systems Correctness Practices at AWS](https://queue.acm.org/detail.cfm?id=3712057) (ACM Queue).

## ***Related Notes***

---

*The comparison side of the same testing stack, the design-model side, and the language-spec side.*

- [[Differential Testing of Consensus Clients]] — client-vs-client and client-vs-spec comparison, vector runners, fork choice compliance suites and triage.
- [[Formal Methods in Practice]] — TLA+ and P design models, PObserve, ShardStore reference models, MongoDB's conformance attempt.
- [[Mechanized Language Specifications]] — SpecTec, MiniRust and Cerberus: executable and provable specs for languages (Compilers).
- [[Deterministic Simulation Testing]] — implicit oracles and invariants for the behavior a pure function can't express.
- [[Testnet Lifecycle and Shadow Forks]] — where filled vectors stop and live devnets start.
- [[Non-Finality Resilience Testing]] — liveness and resource behavior outside the spec's reach.
- [[Proof-of-Stake Consensus]] — the protocol the pyspec defines.
- [[Enshrined Proposer-Builder Separation]] — Gloas, where the withdrawals spec bug lived.
- [[Compiler Testing and Fuzzing]] — derived oracles (Csmith, EMI) where no spec exists (Compilers).
- [[Undefined Behavior and Compiler Semantics]] — the language-spec version of behavior left to the host (Compilers).
- [[Autoformalization]] — turning prose into formal specs, and why faithfulness is the hard part (Compilers).
- [[Post-Quantum Signature Aggregation]] — the XMSS-based signatures leanSpec specifies.
