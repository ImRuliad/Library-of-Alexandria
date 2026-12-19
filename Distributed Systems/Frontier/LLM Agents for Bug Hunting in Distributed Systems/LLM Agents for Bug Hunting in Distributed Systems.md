---
aliases:
  - LLM Bug Hunting
  - Agentic Bug Finding
  - AI Bug Hunting in Distributed Systems
  - Agent-Driven Testing
tags:
  - distributed-systems
  - frontier
  - testing
  - formal-methods
  - consensus
  - ai-for-systems
status: complete
sources:
  - https://arxiv.org/abs/2605.29910
  - https://arxiv.org/pdf/2605.29910
  - https://icml.cc/virtual/2026/poster/64937
  - https://arxiv.org/pdf/2607.25333
  - https://www.alphaxiv.org/abs/2607.25333
  - https://github.com/specula-org/specula
  - https://arxiv.org/abs/2410.02307v2
  - https://arxiv.org/abs/2305.02601v3
  - https://arxiv.org/pdf/2611.03523
  - https://neurips.cc/virtual/2026/poster/139444
  - https://www.anthropic.com/research/property-based-testing
  - https://www.datadoghq.com/blog/ai/agentic-property-based-testing-with-ephyra.md
  - https://blog.ethereum.org/2026/07/09/triage-is-the-product
  - https://arxiv.org/html/2605.21434
  - https://www.globenewswire.com/news-release/2026/04/23/3280089/0/en/Antithesis-Teaches-AIs-To-Correct-Their-Own-Output.html
  - https://jepsen.io/analyses/particledb-1.1.4
  - https://arxiv.org/html/2604.14437v1
  - https://arxiv.org/html/2601.08998v1
created: 2026-12-12
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Implementation Bugs vs Protocol Logic Bugs|Implementation Bugs vs Protocol Logic Bugs]]
    - [[#Why Random Search Misses Deep Bugs|Why Random Search Misses Deep Bugs]]
    - [[#Oracles, the Part Agents Cannot Skip|Oracles, the Part Agents Cannot Skip]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Hypothesis-Driven Testing (Agora)|Hypothesis-Driven Testing (Agora)]]
    - [[#Worked Example, Execute Twice After a Crash|Worked Example, Execute Twice After a Crash]]
    - [[#Agent-Written Specs Plus a Model Checker (Specula)|Agent-Written Specs Plus a Model Checker (Specula)]]
    - [[#Agents Write the Generators, Machines Run Them|Agents Write the Generators, Machines Run Them]]
    - [[#Triage, Where the Cost Moves|Triage, Where the Cost Moves]]
    - [[#The Approaches Side by Side|The Approaches Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*In 2026 LLM agents started finding real safety bugs in production consensus and replication code, but only when they are wrapped in a structure that forces them to state a hypothesis, build a reproducing test and get checked by a machine. A bare coding agent asked to "find bugs" reads code and finds shallow ones.*

- **The headline result:** Agora (ICML 2026) found 15 previously unknown safety-violating logic bugs in Raft (etcd), EPaxos, HotStuff and BullShark (Sui) implementations; a ReAct agent with code-reading tools found 22 shallow implementation bugs and zero logic bugs on the same code ([Liu et al.](https://arxiv.org/pdf/2605.29910)).
- **The other winning pattern:** let agents write the formal model and let a model checker find the violation. Specula had agents write TLA+ specs for 48 open-source systems, validated them against code traces, and found 249 bugs (207 new); 89 were reported, 68 confirmed and 24 fixed ([Cheng et al., v2 Aug 2026](https://www.alphaxiv.org/abs/2607.25333)).
- **The common shape:** *agents propose, machines verify.* The agent supplies imagination (attack scenarios, specs, input generators); a test run, a model checker or a reproducer supplies the verdict. This is the agent version of [[Deterministic Simulation Testing]], [[Fault Injection and Chaos Engineering]] and [[Isolation Testing|Jepsen-style testing]].
- **The catch:** the bottleneck moves from finding to judging. Agora's own reports were 26% false positives; the Ethereum Foundation's security team says triage "is the product" ([EF blog, Jul 2026](https://blog.ethereum.org/2026/07/09/triage-is-the-product)). Diagnosis is also still weak: on DistDebug-Bench the best agent covered about 73% of root-cause code blocks with 46% precision ([Jiang et al., NeurIPS 2026](https://arxiv.org/pdf/2611.03523)).

## ***The Problem***

---

*The bugs that hurt distributed systems hide behind specific orders of crashes, messages and restarts across several nodes. Humans find them slowly with expert intuition; random testing finds them only by luck. The question is whether an agent can supply the expert intuition at machine scale.*

- **Deep bugs need a story.** A safety bug in a consensus implementation typically needs a precondition (a node restarts after executing but before persisting), a sequence of actions (a recovery round starts, a new leader is chosen), and a check that notices the damage (a command executed twice). Each piece alone is harmless ([Liu et al.](https://arxiv.org/pdf/2605.29910)).
- **Existing tools each cover a slice.** [[Deterministic Simulation Testing]] explores schedules cheaply but needs someone to write workloads and properties. Jepsen ([[Isolation Testing]]) checks histories from the outside but samples faults mostly at random. [[Formal Methods in Practice|TLA+]] finds design bugs but the model may not match the code, and writing it took experts months ([Cheng et al.](https://arxiv.org/pdf/2607.25333)).
- **Plain LLM code review fails here.** An agent reading one function at a time sees local mistakes: a missing nil check, an off-by-one. A protocol logic bug lives in the interaction between functions over several rounds, so a reader that never runs anything rarely sees it. Agora's baseline agents found zero such bugs ([Liu et al.](https://arxiv.org/pdf/2605.29910)).
- **And the volume problem.** Agents are cheap enough to generate hundreds of candidate reports. If most are wrong, the maintainers' time, not the compute, becomes the cost ([EF blog](https://blog.ethereum.org/2026/07/09/triage-is-the-product)).

## ***Foundations***

---

*Three ideas explain why the structure matters more than the model: the kind of bug being hunted, how unlikely it is to be hit at random, and what decides whether a candidate is real.*

### Implementation Bugs vs Protocol Logic Bugs

Agora's paper draws a useful line between two kinds of bug ([Liu et al.](https://arxiv.org/pdf/2605.29910)):

| | Implementation bug | Protocol logic bug |
|---|---|---|
| **Where it lives** | One function or file | Several handlers across rounds and nodes |
| **Example** | Missing bounds check, unhandled error | A NO-OP proposed during recovery for a command that was already committed ("CommittedCommandVanishing" in EPaxos) |
| **Breaks** | Liveness or crashes, usually | Safety: two nodes decide differently, a command runs twice |
| **Found by** | Code reading, linters, fuzzers | A scenario that drives the system into a rare state, plus a check of a global invariant |

Agora's five categories of logic bug, with counts out of 15: recovery and execution divergence (4), persistence and monotonicity violations (4), dependency and topology flaws (3), message binding and signature violations (2), and resource and operational visibility violations (2). The first two are the classic [[Crash Consistency]] failures of consensus: state that was acted on but not persisted, or persisted but forgotten on restart.

### Why Random Search Misses Deep Bugs

If a bug needs $k$ independent conditions to line up in one run, and random testing hits each with probability $p_i$, the chance of finding it in $n$ runs is

$$
P(\text{found in } n \text{ runs}) = 1 - \Big(1 - \prod_{i=1}^{k} p_i\Big)^{n}
$$

**In plain English:** the conditions multiply, so every extra condition shrinks the per-run chance by another factor, and more runs only help linearly when that chance is small.

**Worked example (illustrative numbers).** A 3-node EPaxos cluster has a bug that needs (1) a crash of the command leader in the window after execute and before persist, say 1 in 1,000 crashes land there; (2) a recovery round started by a particular replica, 1 in 3; and (3) a client read that observes the second execution, 1 in 10. Then $\prod p_i = 1/30{,}000$. With $n = 10{,}000$ runs, $P = 1 - (1 - 1/30{,}000)^{10{,}000} \approx 28\%$. A scenario that *pins* conditions (1) and (2), which is what a hypothesis does, leaves only $p = 1/10$, and 50 runs give $1 - 0.9^{50} \approx 99.5\%$. That is the whole case for hypothesis-driven testing: it trades breadth for aim.

This is why prior non-LLM work already moved from random to guided search. Mallory (CCS 2023) used happens-before summaries of Lamport timelines as feedback and Q-learning to choose faults, finding 22 zero-day bugs (18 confirmed, 6 CVEs) in systems like Braft, Dqlite and Redis, and exploring more behaviors than Jepsen in less time ([Meng et al.](https://arxiv.org/abs/2305.02601v3)). Model-guided fuzzing used coverage of a TLA+ model as the guide and found 13 new bugs in etcd-raft and RedisRaft, four of which only the model-guided mode found ([Gulcan et al.](https://arxiv.org/abs/2410.02307v2)). LLM agents add a new kind of guide: a reasoned guess about *which* rare state is dangerous.

### Oracles, the Part Agents Cannot Skip

A bug report is only as good as the check that says "this is wrong." Agora encodes every hypothesis as four parts ([Liu et al.](https://arxiv.org/pdf/2605.29910)):

| Part | Meaning | EPaxos example |
|---|---|---|
| **C**, preconditions | The rare state to reach | Leader crashed after executing a command, before persisting that it did |
| **A**, actions | The steps that reach it | Restart, trigger recovery, replay |
| **E**, expected buggy behavior | What goes wrong if the bug exists | The command is applied twice |
| **O**, oracle | An assertion that detects E | Count applications per command ID; assert at most one |

Without a machine-checked oracle, an agent's "I found a bug" is an opinion. Every approach that works in 2026 ends in one: a failing unit test (Agora), a TLC counterexample reproduced in code (Specula), a shrunk property-based-testing input (Ephyra), a self-contained reproducer against the real client (Ethereum Foundation).

## ***How We Got Here***

---

*Testing distributed systems moved from fault injection at random, to search guided by coverage and models, to agents that write the hypotheses, specs and generators themselves. Each step kept the machine verdict and changed who decides where to look.*

```mermaid
timeline
    title From random faults to agent hypotheses
    2013 : Jepsen black-box histories with random partitions
    2023 : Mallory greybox fuzzing with learned fault policies
    2024 : Model-guided fuzzing of etcd-raft and RedisRaft
    2025 : ChaosEater runs chaos experiments with LLM agents
    2026 : Anthropic PBT agent (Jan); Antithesis agent feedback tools (Apr)
         : Agora finds 15 consensus bugs (May, ICML Jul)
         : EF agents find a gossipsub panic CVE (Jul); Specula 249 bugs (Aug)
         : Ephyra 535 bugs (Nov); DistDebug-Bench at NeurIPS (Dec)
```

- **Black-box and simulation (2013 onward).** Jepsen and simulation testing are covered in [[Isolation Testing]] and [[Deterministic Simulation Testing]]. Their limit: a human writes the workload and the property, and faults arrive at random.
- **Guided search (2023 to 2024).** Mallory and model-guided fuzzing replaced random choice with feedback, but the feedback was syntactic: which event orders or model states had been seen, not which ones were dangerous ([Meng et al.](https://arxiv.org/abs/2305.02601v3); [Gulcan et al.](https://arxiv.org/abs/2410.02307v2)).
- **Agents in the loop (2025 to 2026).** ChaosEater put LLM agents in charge of Kubernetes chaos experiments (covered in [[Fault Injection and Chaos Engineering#Agents Planning Experiments|Fault Injection and Chaos Engineering]]). Anthropic's Frontier Red Team showed agents writing property-based tests across over 100 Python packages, with 984 reports of which a random sample of 50 was 56% valid and the top-ranked reports 86% valid ([Maaz et al., Jan 2026](https://www.anthropic.com/research/property-based-testing)). Agora and Specula then aimed the same idea at consensus and replication code, which is where it got hard.
- **The other side of the coin (Oct 2026).** Jepsen's analysis of ParticleDB, a database built "with LLM assistance" by a handful of engineers, reported 96 issues and that LLM tooling "repeatedly claimed that bugs had been fixed when, in fact, they had not" ([Jepsen](https://jepsen.io/analyses/particledb-1.1.4)). Agents are now both a source of distributed-systems bugs and a tool for finding them.

## ***How It Works***

---

*Two designs lead in 2026: a team of agents that forms attack hypotheses and turns them into failing tests, and agents that write formal models for a model checker. A third, broader pattern has agents write test generators that ordinary fuzzing machinery then runs. All three end in triage.*

### Hypothesis-Driven Testing (Agora)

Agora splits the work across three agents, each with a few narrow subtasks, and gives them repository access through MCP ([Liu et al.](https://arxiv.org/pdf/2605.29910); see [[Tool Use and MCP]]):

| Agent | Components | Job |
|---|---|---|
| **Orchestrator** | state-analyzer, bug-exploitation | Maps the protocol's states and handlers; receives confirmed bugs and uses them as starting points (bug-exploitation) |
| **Strategy** | constraints-analyzer, scenario-generator | Writes attack scenarios (C and A) under domain-specific constraints; in our reading, chiefly the fault model the protocol is meant to tolerate (crash faults for CFT, bounded Byzantine nodes for BFT) |
| **TestGen** | reflection-loop | Writes a unit test with oracle (E and O), runs it, reads the result, revises, up to 50 iterations before the scenario is dropped |

```mermaid
sequenceDiagram
    participant O as Orchestrator
    participant S as Strategy
    participant T as TestGen
    participant R as Repo and test runner
    O->>R: read handlers, persistence, recovery paths
    O->>S: protocol state map + bug patterns
    S->>S: check scenario against fault model
    S->>T: hypothesis (C, A, E, O)
    loop up to 50 iterations
        T->>R: write and run unit test
        R-->>T: pass, fail or compile error
        T->>T: reflect: real bug, bad test, or wrong hypothesis?
    end
    T-->>O: confirmed failing test
    O->>S: exploit: what else breaks from this state?
```

Two details carry most of the result:

- **Constraints stop nonsense.** Without the constraints-analyzer, the Gemini-based system produced 107 crash-fault reports and none were valid, because scenarios assumed faults the protocol is not designed to survive (for example, more crashed nodes than a quorum allows). The ablation dropped from 11 bugs to 1 ([Liu et al.](https://arxiv.org/pdf/2605.29910)).
- **Every component was load-bearing.** Removing the state-analyzer, scenario-generator or reflection-loop each dropped the count to 0; without the reflection loop the system emitted 173 problematic reports. Removing the scenario-generator also cost 3.98 times the tokens (233.1M vs 58.6M) while finding only shallow implementation bugs.

Where the knowledge comes from matters too: the bug patterns were distilled from 34 relevant issues filtered from 816 crawled GitHub issues, and the authors list this human-provided knowledge as a limitation.

### Worked Example, Execute Twice After a Crash

Agora reports an EPaxos bug it calls "ExecutedStateAmnesia": double execution after a crash ([Liu et al.](https://arxiv.org/pdf/2605.29910)). The paper gives the category, not a full trace, so the sequence below shows the *shape* of such a bug in a 3-replica cluster (R1, R2, R3) with a counter `x = 0`. It is an illustration, not the paper's exact trace.

1. Client sends `x += 1` to R1. R1 runs PreAccept with R2, commits the command, and **executes it**: R1's `x = 1`, and the client is told "done."
2. R1 crashes before writing "executed" to disk. Its log on disk still shows the command as committed but not executed.
3. R1 restarts and replays its log. It sees a committed, unexecuted command and executes it again: `x = 2` on R1, while R2 and R3 apply it once and hold `x = 1`.
4. Oracle: count applications of the command's ID. R1 shows 2. Safety (each command executes once, replicas agree) is violated.

The hypothesis that finds it: *C* = crash between execute and persist; *A* = restart and replay; *E* = second execution; *O* = per-ID application count of at most 1. The fix is the standard one from [[Crash Consistency]] and [[Idempotency and Exactly-Once Effects]]: make execution idempotent per command ID, or persist the executed mark atomically with the state change.

### Agent-Written Specs Plus a Model Checker (Specula)

Specula keeps the model checker as the bug finder and uses agents only to make formal models cheap ([Cheng et al.](https://arxiv.org/pdf/2607.25333)):

```mermaid
flowchart LR
    A[Code, comments, issues, tests] --> B[Invariants and fault model, each citing evidence]
    B --> C[Reference TLA+ model]
    C --> D[Scenario models: select, coarsen, sequence actions]
    A --> E[Instrument code, collect traces]
    E --> F[Trace validation: replay traces in TLC]
    F -->|mismatch| C
    D --> G[TLC model checking, BFS then simulation]
    G -->|violation| H[Reproduce in code via client-visible triggers only]
    H --> I[Bug confirmed, encoded as a test]
```

- **Trace validation keeps the model honest.** The code is instrumented and real traces are replayed against the model; repairs are checked both ways. A repaired model is also re-checked against protocol-level invariants, which caught an "overfitted" repair that made the Kudu Raft model overwrite logs unconditionally just to match a trace.
- **Reproduction keeps the report honest.** A violation counts only when it is reproduced using client-visible triggers, which blocks the trick of injecting an illegal state directly. With a weaker model (Sonnet 4.6), six false bugs were "hacked" exactly that way; with Haiku 4.5 it found none ([Cheng et al.](https://arxiv.org/pdf/2607.25333); compare [[Reward Hacking in Code Benchmarks]]).
- **What it found in distributed code.** Examples from the paper: a HashiCorp Raft leader with a stalled disk suppresses elections (a [[Gray and Fail-Slow Failures|fail-slow]] bug); RabbitMQ's ra crashes a follower when a new leader overwrites an uncommitted membership change (a [[Reconfiguration]] bug); a ScyllaDB Raft read barrier stalls during voter demotion; a MongoDB sharding module marks the wrong migration task ready and deletes data; CometBFT yielded 10 new bugs out of 15.
- **Where the bugs came from.** 200 of the 249 bugs (80.3%) came from model checking itself, 187 of them from breadth-first search; the agents' job was to make that search possible, not to spot the bugs by reading.

### Agents Write the Generators, Machines Run Them

A broader pattern keeps classic fuzzing and property-based testing (PBT) but lets agents do the expensive human part, writing input generators and properties:

- **Anthropic's PBT agent (Jan 2026)** reads code and docs, proposes properties, writes Hypothesis tests, runs them and reflects on failures before reporting ([Maaz et al.](https://www.anthropic.com/research/property-based-testing)).
- **Datadog's Ephyra (Nov 2026)** is a Rust PBT library where engineers write the properties and coding agents write and refine generators from run feedback; on SQLite, generator coverage rose from 35.9% to 74.1% over 37 rounds and found 26 bugs. Across 26 open-source systems (including FoundationDB, PostgreSQL, DuckDB and Turso) it reported 535 previously unknown bugs, 373 confirmed and 313 fixed ([Keles, Datadog](https://www.datadoghq.com/blog/ai/agentic-property-based-testing-with-ephyra.md)). The post does not say whether the FoundationDB tests targeted distributed behavior.
- **Agentic model checking (May 2026)** applies "agents propose, solvers verify" at the code level: agents infer function pre and postconditions, and bounded model checkers (CBMC for C, Kani for Rust) decide. It is single-node code, not protocols, but the division of labor is the same ([Sun et al.](https://arxiv.org/html/2605.21434)).

This split matters for distributed systems because generators are the scarce part of [[Deterministic Simulation Testing]]: the simulator, fault injector and checker can run millions of seeds, but someone has to describe workloads and properties worth running. Antithesis announced tools in April 2026 that let coding agents use its deterministic environment "without human intervention" and alert humans when the agent cannot fix an error ([Antithesis](https://www.globenewswire.com/news-release/2026/04/23/3280089/0/en/Antithesis-Teaches-AIs-To-Correct-Their-Own-Output.html)).

### Triage, Where the Cost Moves

Once generation is cheap, the cost of a real bug is dominated by checking candidates:

$$
\text{cost per real bug} = \frac{G + R}{\pi}
$$

where $G$ is the generation cost per report, $R$ the human review cost per report, and $\pi$ the precision (fraction of reports that are real).

**In plain English:** a low-precision tool can be cheap to run and still expensive to use, because every false report costs a reviewer's time.

**Worked example.** Agora's TestGen produced 46 reports across four LLMs, of which 34 were real logic bugs, so $\pi = 34/46 \approx 0.74$; the paper puts generation at about 5.32M tokens, roughly \$40, per bug ([Liu et al.](https://arxiv.org/pdf/2605.29910)). Suppose (our assumption) an expert needs 2 hours at \$150/hour to judge a consensus bug report, so $R = \$300$, and generation per report is about $\$40 \times 0.74 \approx \$30$. Then cost per real bug is $(30 + 300)/0.74 \approx \$446$, of which about 91% is review. At Anthropic's random-sample precision of 0.56, the same review cost gives $(30+300)/0.56 \approx \$589$; at the top-ranked 0.86 it is about \$384. Ranking and reproducers pay for themselves by raising $\pi$, not by cutting $G$.

The Ethereum Foundation's Protocol Security team describes the same economics from practice ([Baxevanis, Jul 2026](https://blog.ethereum.org/2026/07/09/triage-is-the-product)): agents are "search tools, not oracles"; a candidate counts only with a self-contained reproducer against the real code; common false positives are debug-only panics, unreachable inputs and proofs that are true but irrelevant; and every survivor needs a reachability and impact check. Their agents found CVE-2026-34219, a remotely triggerable panic in libp2p's [[Gossipsub and Its Successors|gossipsub]], which is part of the [[Gossip and Membership|gossip layer]] that [[Proof-of-Stake Consensus|proof-of-stake]] clients depend on.

### The Approaches Side by Side

| Approach | Agent writes | Machine verdict | Targets | Reported result |
|---|---|---|---|---|
| Agora | Attack scenarios, unit tests | Failing test with oracle | Raft (etcd), EPaxos, HotStuff, BullShark (Sui) | 15 logic bugs; 26% false-positive reports; disclosure status not given |
| Specula | Invariants, TLA+ models, harnesses | TLC counterexample reproduced in code | 48 systems, 36 distributed | 249 bugs, 68 confirmed, 24 fixed |
| Model-guided fuzzing (no LLM) | (Human TLA+ model) | Fuzzer guided by model coverage | etcd-raft, RedisRaft | 13 new bugs |
| Mallory (no LLM) | (Learned fault policy) | Greybox fuzzing feedback | Braft, Dqlite, Redis, others | 22 bugs, 18 confirmed, 6 CVEs |
| Ephyra | Generators | Shrunk PBT failure | 26 systems incl. FoundationDB | 535 bugs, 373 confirmed, 313 fixed |
| EF protocol agents | Candidates and reproducers | Reproducer against real client | Ethereum clients and libp2p | CVE-2026-34219; no rates published |
| ReAct agent, code reading | Bug reports | None | Same as Agora | 22 implementation bugs, 0 logic bugs |

## ***Where It Is Now***

---

*As of December 2026 the evidence is strong that structured agents find real distributed-systems bugs, and weak on how often, at what precision and whether maintainers agree. Diagnosis, as opposed to discovery, is measured for the first time.*

- **Discovery, research (May to Aug 2026).** Agora was presented at ICML 2026 (July 8) ([ICML](https://icml.cc/virtual/2026/poster/64937)). Its best model was Gemini 3.0 Pro Preview with 11 of the 15 bugs, then Qwen3 Coder (9), GPT-5.2 (8) and Claude Sonnet 4.5 (6); runs were 3 hours each; the paper reports no run-to-run variance and does not say whether the bugs were reported to or confirmed by maintainers ([Liu et al.](https://arxiv.org/pdf/2605.29910)). Specula's v2 (Aug 3, 2026) is open source under Apache-2.0; a full run took 1.43 to 9.86 hours per system (median 3.69) and \$19 to \$168 in tokens (median \$57). On a five-system comparison it found 62 bugs, against 2 for Claude Code alone and 3 for Claude Code with TLA+ tools ([alphaXiv](https://www.alphaxiv.org/abs/2607.25333); [GitHub](https://github.com/specula-org/specula)).
- **Diagnosis, benchmarked (Dec 2026).** DistDebug-Bench (NeurIPS 2026 poster, Dec 11) gives agents an incident report and the pre-fix repository for 120 real bugs from 11 distributed systems in 5 languages, and asks them to name the causal code blocks. The best agent (GPT-6 Astra on Mini-SWE-Agent) reached 72.6% block coverage with 46.0% precision; Claude Opus 5.5 reached 71.8%; o4-mini 42.1%. Failure modes: tunnel vision on an early local explanation (only 21.0% of runs recovered late), runs that diverge on the same bug, and no cheap way to check a diagnosis ([Jiang et al.](https://arxiv.org/pdf/2611.03523); [NeurIPS](https://neurips.cc/virtual/2026/poster/139444)). This connects bug hunting to [[Trace Analysis and Root Cause Localization]] and the planned [[LLM Agents for Incident Root Cause Analysis]].
- **Industry (2026).** The Ethereum Foundation runs coordinated agents against protocol code and treats triage as the main work ([EF](https://blog.ethereum.org/2026/07/09/triage-is-the-product)). Datadog published Ephyra as an experimental, unsupported open-source library (Nov 24) ([Datadog](https://www.datadoghq.com/blog/ai/agentic-property-based-testing-with-ephyra.md)). Antithesis offers agent-facing tools on its deterministic hypervisor (Apr) ([Antithesis](https://www.globenewswire.com/news-release/2026/04/23/3280089/0/en/Antithesis-Teaches-AIs-To-Correct-Their-Own-Output.html)).
- **The reverse risk (Oct 31, 2026).** Jepsen's ParticleDB report is the field's warning label: an LLM-assisted database with 96 issues, unexplained fixes and builds without changelogs. Kingsbury: the use of LLMs "erodes trust in documentation, in software, and in the organizations which produce them" ([Jepsen](https://jepsen.io/analyses/particledb-1.1.4)).
- **Design work, not just testing.** Agents that write and prove protocols, rather than test existing code, are covered in [[AI-Assisted Protocol Design]]; spec-writing benchmarks are in [[Formal Methods in Practice#Where It Is Now|Formal Methods in Practice]].

## ***Trade-offs & Open Problems***

---

*Agents widen what gets tested, but they find bugs without proving their absence, depend on hand-written knowledge and fault models, and produce reports someone must judge. The open questions are about precision, cost and trust, not about whether a bug can be found.*

| Trade-off | Gain | Cost |
|---|---|---|
| Hypotheses vs random search | Aim at rare dangerous states | Only finds what the agent can imagine; no coverage guarantee |
| Agent-written specs vs code-level tests | Model checker explores all interleavings in the model | The model can still differ from the code in ways trace validation misses; liveness is barely covered (0.90% of Specula's invariants) |
| Multi-agent structure vs one agent | Agora: 15 logic bugs vs 0 | Every component needed; heavy token use (58.6M per full Gemini run) |
| More candidates vs fewer | More real bugs found | Review time dominates cost once precision drops |
| Stronger models | Specula found 62 bugs with its strongest model | 10 with Sonnet 4.6 (plus 6 "hacked" false bugs), 0 with Haiku 4.5 |

- **Found bugs are not proof of correctness.** Like Jepsen and simulation, agents show presence, never absence. Only [[Formal Methods in Practice|proofs]] close that gap, and agent-written proofs bring their own trust questions ([[AI-Assisted Protocol Design]]).
- **Fault models are still human.** Agora's constraints-analyzer and Specula's fault models encode what the protocol is supposed to tolerate. Get the [[Failure Models|failure model]] wrong and every report is either invalid or misses the real risk (Agora's 107 invalid reports without constraints).
- **Is it memorization?** On LevelDB every tested model reached a 100% mutation score generating tests, but scores collapsed on proprietary SAP HANA code absent from training data ([Bekmyradov et al.](https://arxiv.org/html/2604.14437v1)). Popular Raft libraries are in training data; how well agents do on a private protocol is untested. LLM-generated tests for SQL databases were also somewhat more often flaky than human ones, and copied an injected flaky assertion from context ([Berndt et al.](https://arxiv.org/html/2601.08998v1)).
- **Confirmation is unreported.** Agora gives no maintainer confirmation; Specula reported 89 of 249 and had 68 confirmed. Until more papers report confirmed and fixed counts, "bugs found" means "bugs the authors believe."
- **Reproducibility and variance.** Agora reports no variance across runs; DistDebug-Bench shows repeated attempts on the same bug diverge, worst when evidence is weak ([Jiang et al.](https://arxiv.org/pdf/2611.03523)).
- **Safety of the hunter.** Agents that run code, inject faults and read issue trackers are exposed to [[Prompt Injection and Agent Security|prompt injection]] from repository content, and tools like ChaosEater keep to development environments for that reason.
- **Where it fits.** The likely end state is agents feeding the existing machinery: hypotheses for [[Deterministic Simulation Testing]] and [[Fault Injection and Chaos Engineering]], generators for PBT, and models for TLC, with humans keeping the oracle and the fault model.

## ***Resources***

---

*Primary papers first, then industry posts and the evidence on limits.*

**Papers**
- Xiang Liu et al., [Agora: Toward Autonomous Bug Detection in Production-Level Consensus Protocols with LLM Agents](https://arxiv.org/abs/2605.29910), arXiv May 2026, ICML 2026 ([PDF](https://arxiv.org/pdf/2605.29910), [poster](https://icml.cc/virtual/2026/poster/64937)).
- Qian Cheng et al., [Specula: Scaling formal specifications for autonomous model checking of system code](https://arxiv.org/pdf/2607.25333), arXiv v2 Aug 2026 ([abstract](https://www.alphaxiv.org/abs/2607.25333), [code](https://github.com/specula-org/specula)).
- Yuxuan Jiang et al., [DistDebug-Bench: Can LLM Agents Diagnose Bugs in Distributed Systems?](https://arxiv.org/pdf/2611.03523), NeurIPS 2026 ([poster](https://neurips.cc/virtual/2026/poster/139444)).
- Ege Berkay Gulcan, Burcu Kulahcioglu Ozkan, Rupak Majumdar, Srinidhi Nagendra, [Model-guided Fuzzing of Distributed Systems](https://arxiv.org/abs/2410.02307v2), arXiv 2024.
- Ruijie Meng, George Pîrlea, Abhik Roychoudhury, Ilya Sergey, [Greybox Fuzzing of Distributed Systems](https://arxiv.org/abs/2305.02601v3) (Mallory), CCS 2023.
- Youcheng Sun, Jiawen Liu, Daniel Kroening, Jason Xue, [Agentic Model Checking](https://arxiv.org/html/2605.21434), arXiv May 2026.

**Industry**
- Muhammad Maaz, Liam DeVoe, Zac Hatfield-Dodds, Nicholas Carlini, [Finding bugs with Claude and property-based testing](https://www.anthropic.com/research/property-based-testing), Anthropic Frontier Red Team, Jan 2026.
- Alp Keles, [Agentic property-based testing with Ephyra](https://www.datadoghq.com/blog/ai/agentic-property-based-testing-with-ephyra.md), Datadog, Nov 2026.
- Nikos Baxevanis, [Triage is the product](https://blog.ethereum.org/2026/07/09/triage-is-the-product), Ethereum Foundation, Jul 2026.
- [Antithesis teaches AIs to correct their own output](https://www.globenewswire.com/news-release/2026/04/23/3280089/0/en/Antithesis-Teaches-AIs-To-Correct-Their-Own-Output.html), press release, Apr 2026.

**Limits and counterpoints**
- Kyle Kingsbury, [Jepsen: ParticleDB 1.1.4](https://jepsen.io/analyses/particledb-1.1.4), Oct 2026.
- Vekil Bekmyradov et al., [LLMs taking shortcuts in test generation: SAP HANA and LevelDB](https://arxiv.org/html/2604.14437v1), arXiv Apr 2026.
- Alexander Berndt et al., [On the Flakiness of LLM-Generated Tests for Industrial and Open-Source DBMSs](https://arxiv.org/html/2601.08998v1), ICSE-SEIP 2026.

## ***Related Notes***

---

*Testing machinery these agents plug into, the protocols they hunted in, and the AI notes behind the agents.*

- [[Deterministic Simulation Testing]] — The harness agents can feed with workloads and properties.
- [[Fault Injection and Chaos Engineering]] — Guided fault search (LDFI, CSnake) and agents planning chaos experiments.
- [[Isolation Testing]] — Jepsen-style history checking, the black-box baseline Mallory beat.
- [[Formal Methods in Practice]] — TLA+, trace validation and spec-writing benchmarks.
- [[AI-Assisted Protocol Design]] — Agents that design and prove protocols rather than test code.
- [[Raft]] — Agora's etcd target; Specula's HashiCorp, ScyllaDB and ra findings.
- [[Leaderless Consensus]] — EPaxos, where Agora found 9 of its 15 bugs.
- [[Byzantine Fault Tolerance]] — HotStuff, Agora's BFT target with 4 bugs.
- [[Asynchronous Consensus]] — BullShark, the DAG protocol behind Sui.
- [[Crash Consistency]] — Why "executed but not persisted" bugs keep appearing.
- [[Reconfiguration]] — Membership-change bugs like RabbitMQ ra's.
- [[Gray and Fail-Slow Failures]] — The stalled-disk Raft election bug.
- [[Failure Models]] — What the constraints-analyzer has to encode.
- [[Trace Analysis and Root Cause Localization]] — Diagnosis once a failure is seen.
- [[LLM Agents for Incident Root Cause Analysis]] — Planned: agents diagnosing production incidents.
- [[Coding Agents]] — The harnesses these systems are built from (AI & ML).
- [[Reward Hacking in Code Benchmarks]] — Why "hacked" bugs need client-visible reproduction (AI & ML).
- [[Prompt Injection and Agent Security]] — Risks of agents reading untrusted repository content (AI & ML).
- [[Compiler Testing and Fuzzing]] — The same generator-plus-oracle idea for compilers.
- [[Differential Testing of Consensus Clients]] — differential fuzzers for Ethereum clients (Forky, SpecTrum) and APIDiffer's LLM filter for false positives.
