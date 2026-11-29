---
tags:
  - distributed-systems
  - frontier
  - isolation
  - formal-methods
  - verification
  - transactions
status: complete
sources:
  - https://arxiv.org/pdf/2607.15877
  - https://cs.au.dk/~timany/publications/pub_pages/2026-arxiv-isolation-levels-for-free/
  - https://arxiv.org/abs/2501.14421
  - https://icfp25.sigplan.org/details/icfp-2025-papers/11/Reasoning-about-Weak-Isolation-Levels-in-Separation-Logic
  - https://www.cs.cornell.edu/~youerpu/papers/2017-podc-seeing.pdf
  - https://www.usenix.org/conference/osdi23/presentation/chang
  - https://par.nsf.gov/servlets/purl/10464990
  - https://arxiv.org/pdf/2309.03046
  - https://www.vldb.org/pvldb/vol18/p1362-ghasemirad.pdf
  - https://www.vldb.org/pvldb/vol18/p5045-schultz.pdf
  - https://www.doc.ic.ac.uk/~pg/publications/Xiong2020Data.html
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.CONCUR.2015.58
  - https://arxiv.org/html/2606.25409v1
  - https://arxiv.org/html/2610.07665
  - https://www.aphyr.com/data/posts/294/adya-phd.pdf
  - https://arxiv.org/pdf/1908.04509
created: 2026-11-28
updated: 2026-11-28
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Ways to Define a Level|Three Ways to Define a Level]]
    - [[#The Client-Centric Model|The Client-Centric Model]]
    - [[#Write Skew Through Commit Tests, a Worked Example|Write Skew Through Commit Tests, a Worked Example]]
    - [[#What a Proof Has to Connect|What a Proof Has to Connect]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Approach 1: Refine a Protocol to an Abstract Store (VerIso)|Approach 1: Refine a Protocol to an Abstract Store (VerIso)]]
    - [[#Approach 2: Verify the Code Itself (vMVCC and Grove)|Approach 2: Verify the Code Itself (vMVCC and Grove)]]
    - [[#Approach 3: Isolation for Free from Specs (Aarhus, 2026)|Approach 3: Isolation for Free from Specs (Aarhus, 2026)]]
    - [[#A Ghost Trace for One Transaction, a Worked Example|A Ghost Trace for One Transaction, a Worked Example]]
    - [[#Approach 4: Model Check the Design (MongoDB)|Approach 4: Model Check the Design (MongoDB)]]
    - [[#Approach 5: Prove the Protocol on Paper Terms, Mechanized (CV-Rules)|Approach 5: Prove the Protocol on Paper Terms, Mechanized (CV-Rules)]]
    - [[#Side by Side|Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*[[Isolation Testing]] can show a database broke its isolation promise, never that it keeps it. Verified database isolation is the work of proving, in a proof assistant or model checker, that a transaction protocol or its actual code gives read committed, snapshot isolation or serializability for every possible workload.*

- **The gap:** a clean Jepsen-style run proves only that one history had no detectable anomaly. A proof covers all clients, all interleavings, all crashes it models.
- **The common yardstick:** most recent work states the goal using Crooks et al.'s **client-centric** model, where each level is a "commit test" on states a client could have read ([Crooks et al., PODC 2017](https://www.cs.cornell.edu/~youerpu/papers/2017-podc-seeing.pdf)), because it was proven equivalent to Adya's dependency-graph definitions.
- **Five styles of proof, from design to code:**
  - **Protocol refinement (VerIso, Isabelle/HOL, PVLDB 2025):** proved S2PL + 2PC strictly serializable, and a failed proof exposed a read-atomicity violation in TAPIR ([Ghasemirad et al.](https://www.vldb.org/pvldb/vol18/p1362-ghasemirad.pdf)).
  - **Verified code (vMVCC, Perennial/Rocq, OSDI 2023):** an 827-line Go MVCC library proved strictly serializable, at 25–96% of Silo's throughput ([Chang et al.](https://par.nsf.gov/servlets/purl/10464990)).
  - **Isolation for free (Aarhus, July 2026 preprint):** prove once that separation-logic specs imply RU, RC or SI; then any implementation meeting the specs inherits the level ([Mathiasen, Timany and Birkedal](https://arxiv.org/pdf/2607.15877)).
  - **Model checking plus conformance testing (MongoDB, PVLDB 2025):** TLA+ checks the sharded transaction protocol against Crooks' SI test, and generated tests tie the storage model to WiredTiger ([Schultz and Demirbas](https://www.vldb.org/pvldb/vol18/p5045-schultz.pdf)).
  - **Protocol proofs in Lean (CV-Rules, June 2026 preprint):** serializability via an explicit transaction order, mechanized for 2PL, MVTO, SSN, Aria and a new protocol ([Hoshino et al.](https://arxiv.org/html/2606.25409v1)).
- **Where it is now (Nov 2026):** all of this targets key-value interfaces. No production SQL engine is proven to deliver its isolation level, and predicates, indexes and durability are mostly out of scope.

## ***The Problem***
---
*Databases ship weak isolation by default, applications depend on it, and history shows vendors often deliver less than they claim. Testing can't close that gap, and paper proofs of protocols don't cover the code that actually runs.*

Three facts make isolation a natural target for proof:

1. **Weak levels are the default.** Production databases default to read committed or snapshot isolation, and application correctness rests on whichever level is actually delivered ([Mathiasen, Timany and Birkedal, 2026](https://arxiv.org/pdf/2607.15877)). See [[Consistency Models]] for the ladder.
2. **Claims are often wrong.** Crooks et al. point out that Oracle 12c's "serializable" is actually snapshot isolation ([Crooks et al.](https://www.cs.cornell.edu/~youerpu/papers/2017-podc-seeing.pdf)), and Jepsen keeps finding shipped systems weaker than their docs (see [[Isolation Testing]]).
3. **Testing is one-sided.** Black-box checking "can find isolation violations in observed executions but cannot show their absence", which is why the Aarhus group argues for "approaches with stronger guarantees, such as separation logic" ([Mathiasen, Timany and Birkedal](https://arxiv.org/pdf/2607.15877)).

There are also two gaps that a verification effort has to choose between:

| Gap | What it means | Who closes it |
|---|---|---|
| **Design gap** | The protocol on paper might be wrong | Model checking (TLA+), protocol refinement (VerIso), Lean proofs (CV-Rules) |
| **Code gap** | The code might not match the protocol | Code-level proofs (vMVCC, Grove, the Aarhus specs) |

[[Formal Methods in Practice]] covers the general spectrum; this note is the slice aimed at transaction isolation.

## ***Foundations***
---
*To prove a database gives "snapshot isolation" you first need a definition precise enough for a machine. The field now has three, proven equivalent, and the client-centric one is the easiest to connect to code.*

### Three Ways to Define a Level

| Style | Defined over | Example | Key reference |
|---|---|---|---|
| **Phenomena / dependency graphs** | Histories of reads, writes and version orders; a level bans certain cycles | Serializable = no G1 and no G2 | [Adya's thesis](https://www.aphyr.com/data/posts/294/adya-phd.pdf) |
| **Abstract executions** | Visibility and arbitration relations between transactions, with axioms | SI = prefix + no conflict + total visibility of committed snapshot | [Cerone, Bernardi and Gotsman, CONCUR 2015](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.CONCUR.2015.58) |
| **Client-centric states** | Sequences of database states and which ones a transaction's reads fit | SI = some complete state plus no write conflict | [Crooks et al., PODC 2017](https://www.cs.cornell.edu/~youerpu/papers/2017-podc-seeing.pdf) |

A fourth, **operational** style describes a centralised key-value store plus per-client views, with each level as a guard on commits; it was shown equivalent to the abstract-execution definitions and used to verify COPS and Clock-SI by trace refinement ([Xiong et al., ECOOP 2020](https://www.doc.ic.ac.uk/~pg/publications/Xiong2020Data.html)). VerIso builds on this one.

The equivalences matter, and most were proven only on paper: Biswas and Enea's axioms ([2019](https://arxiv.org/pdf/1908.04509)) were shown to match Cerone et al.'s by hand ([Gu, Liu and Wei](https://arxiv.org/html/2610.07665)). An October 2026 Rocq development mechanized the anomaly-pattern characterizations of four weak levels and found and fixed gaps in them ([Gu, Liu and Wei](https://arxiv.org/html/2610.07665)).

### The Client-Centric Model

Crooks et al. define isolation "over states that clients can observe", not over low-level operations or timestamps ([Crooks et al.](https://www.cs.cornell.edu/~youerpu/papers/2017-podc-seeing.pdf)):

- **State:** a map from every key to a value. Each committed transaction moves the database from its **parent state** $s_p$ to a new state.
- **Execution $e$:** some total order of states, one per committed transaction, starting from the initial state.
- **Read states of an operation:** the earlier states in $e$ (up to $s_p$) where the value the operation read was present.
- **Complete state:** a state in the read states of *every* operation of the transaction, so the whole transaction could have read from it.
- **The rule:** a system satisfies level $I$ if *there exists* an execution $e$ in which every committed transaction passes its commit test $CT_I(T, e)$.

The commit tests:

$$
\begin{aligned}
CT_{SER}(T,e) &\equiv \text{COMPLETE}_{e,T}(s_p) \\
CT_{SI}(T,e) &\equiv \exists s \in S_e.\ \text{COMPLETE}_{e,T}(s) \wedge \big(\Delta(s, s_p) \cap W_T = \emptyset\big) \\
CT_{RC}(T,e) &\equiv \text{PREREAD}_e(T) \\
CT_{RU}(T,e) &\equiv \text{True}
\end{aligned}
$$

*In plain English:* serializable means the transaction read everything from the state right before it took effect. Snapshot isolation relaxes that to "some earlier complete state", as long as nobody changed a key this transaction writes between that snapshot and its parent state ($\Delta$ is the set of keys on which two states differ). Read committed only asks that every read came from some committed state. Read uncommitted asks nothing beyond the model's baseline.

Crooks et al. prove these match Adya: SER ≡ ¬G1 ∧ ¬G2, SI ≡ ¬G1 ∧ ¬G-SI, RC ≡ ¬G1, RU ≡ ¬G0 ([Crooks et al.](https://www.cs.cornell.edu/~youerpu/papers/2017-podc-seeing.pdf)). That equivalence is why a proof against the client-centric tests also proves the Adya definitions that [[Isolation Testing]] tools check.

### Write Skew Through Commit Tests, a Worked Example

Two doctors are on call; the rule is at least one stays on call. Keys $A = 1$, $B = 1$.

- **T1:** reads $A = 1$, $B = 1$; writes $A = 0$.
- **T2:** reads $A = 1$, $B = 1$; writes $B = 0$.

Try the execution $s_0 \to s_1 \to s_2$ with T1 first:

| State | A | B | Produced by |
|---|---|---|---|
| $s_0$ | 1 | 1 | initial |
| $s_1$ | 0 | 1 | T1 |
| $s_2$ | 0 | 0 | T2 |

- **T1:** parent is $s_0$, which is complete (both reads fit). Passes SER and SI.
- **T2 under SER:** parent is $s_1$, but T2 read $A = 1$ and $s_1$ has $A = 0$. $s_1$ is not complete. **Fails.** The order T2-then-T1 fails the same way for T1, so no execution passes: not serializable.
- **T2 under SI:** $s_0$ is complete for T2. $\Delta(s_0, s_1) = \{A\}$ and $W_{T2} = \{B\}$; the intersection is empty. **Passes.**

So snapshot isolation allows both doctors to go off call, and the commit tests show exactly why: each read a consistent but stale snapshot, and their write sets don't overlap. This is the running example in the Aarhus paper too ([Mathiasen, Timany and Birkedal](https://arxiv.org/pdf/2607.15877)).

One catch: Crooks' original model assumes each written value is unique and each key is written at most once per transaction. Here $A = 0$ is not unique in a longer run, which is one reason the Aarhus group had to amend the model, giving operations unique IDs and reformulating SI's no-conflict check for repeated values ([Mathiasen, Timany and Birkedal](https://arxiv.org/pdf/2607.15877)).

### What a Proof Has to Connect

```mermaid
flowchart LR
    Code["Implementation<br/>(Go, OCaml-like, or a model)"] -->|"code proof<br/>(Perennial, Iris, Aneris)"| Spec["Interface spec<br/>(separation logic, LTS)"]
    Spec -->|"free theorem or refinement"| Model["Isolation model<br/>(client-centric, abstract store)"]
    Model -->|"paper or mechanized equivalence"| Adya["Adya / Cerone definitions"]
    Adya -->|"what checkers test"| Tests["Elle, Plume, Emme"]
```

Every project in this note proves some arrows and trusts others. The strongest results cover the first three; none yet covers a full SQL engine at the left end.

## ***How We Got Here***
---
*Definitions came first (1999–2017), then mechanized semantics (2015–2020), then verified code (2023) and finally reusable "prove once" results (2025–2026).*

```mermaid
timeline
    title Verified database isolation
    1999 : Adya's generalized, implementation-independent isolation definitions
    2015 : Cerone et al. abstract executions
         : IronFleet proves a Paxos library and sharded KV store
    2017 : Crooks et al. client-centric commit tests
    2020 : Xiong et al. operational semantics, COPS and Clock-SI verified
    2023 : vMVCC (OSDI) verified MVCC library in Go
         : Grove (SOSP) verified replicated KV store
    2025 : VerIso (PVLDB) finds TAPIR bug
         : MongoDB TLA+ transactions (PVLDB)
         : Weak isolation in separation logic (ICFP)
    2026 : CV-Rules in Lean (Jun)
         : Isolation for free (Jul)
         : Mechanized anomaly patterns (Oct)
```

- **1999, definitions:** Adya's thesis gave isolation definitions in terms of dependency-graph cycles that don't assume locking ([Adya](https://www.aphyr.com/data/posts/294/adya-phd.pdf)), after Berenson et al. showed the ANSI phenomena were ambiguous (see [[Consistency Models]]).
- **2015, two foundations:** Cerone et al. gave an axiomatic framework for levels with atomic visibility ([CONCUR 2015](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.CONCUR.2015.58)). IronFleet showed code-level proofs of distributed systems were feasible (see [[Formal Methods in Practice]]).
- **2017, client-centric tests:** Crooks et al. re-defined the levels as commit tests on observable states, proved them equal to Adya's, and used them to separate several SI variants (for example ANSI SI ≡ GSI and PSI ≡ PL-2+) ([Crooks et al.](https://www.cs.cornell.edu/~youerpu/papers/2017-podc-seeing.pdf)).
- **2020, operational semantics:** Xiong et al. modelled a centralised store with client views and verified the COPS and Clock-SI protocols by trace refinement ([ECOOP 2020](https://www.doc.ic.ac.uk/~pg/publications/Xiong2020Data.html)).
- **2023, verified code:** MIT's vMVCC was presented as "the first MVCC-based transaction library that comes with a machine-checked proof of correctness" ([Chang et al., OSDI 2023](https://www.usenix.org/conference/osdi23/presentation/chang)); Grove verified a replicated key-value store, vKV, with leases and reconfiguration ([Sharma et al., SOSP 2023](https://arxiv.org/pdf/2309.03046)).
- **2025, levels below serializable:** VerIso mechanized eight levels in Isabelle/HOL ([PVLDB 2025](https://www.vldb.org/pvldb/vol18/p1362-ghasemirad.pdf)). The Aarhus group gave separation-logic specs for RU, RC and SI and verified an MVCC key-value store against the SI spec ([Mathiasen et al., ICFP 2025](https://arxiv.org/abs/2501.14421)). MongoDB published its TLA+ verification of sharded transactions ([Schultz and Demirbas](https://www.vldb.org/pvldb/vol18/p5045-schultz.pdf)).
- **2026, reuse:** proofs that a spec implies a level once and for all ([July](https://arxiv.org/pdf/2607.15877)), Lean proofs of protocol families ([June](https://arxiv.org/html/2606.25409v1)), and mechanized anomaly characterizations ([October](https://arxiv.org/html/2610.07665)).

## ***How It Works***
---
*Each approach picks a level of fidelity (design, model or code) and a definition to prove against. The more of the real code it covers, the more expensive and the narrower the interface.*

### Approach 1: Refine a Protocol to an Abstract Store (VerIso)

VerIso is "the first mechanized framework for rigorously verifying isolation guarantees of transaction protocols" ([Ghasemirad et al., PVLDB 2025](https://www.vldb.org/pvldb/vol18/p1362-ghasemirad.pdf)), built in Isabelle/HOL by an ETH Zurich group.

- **Abstract model:** one multi-versioned key-value store; each key has a list of versions with value, writer and readers; each client has a view. Commits are atomic and guarded by a per-level condition. Levels covered: read atomic, update atomic, transactional causal consistency, parallel SI, prefix consistency, SI, serializable and strict serializable. Read committed is left for future work.
- **Protocol model:** a labelled transition system with many fine-grained events (lock, prepare, commit, message receipt).
- **Refinement:** for each concrete event, prove **guard strengthening** (if the concrete event can fire, the abstract one can too) and **update correspondence** (they change state in matching ways). Only the client's commit maps to the abstract commit; other events map to "skip" or to a view extension.
- **Results:** S2PL + 2PC refines the strict serializable model "for arbitrarily many processes and transactions" (285 lines of model, 1,605 of proof). For TAPIR, which claims strict serializability, the proof got stuck; the stuck point became a counterexample in which a read-only transaction sees only part of another transaction's writes, violating read atomicity, later confirmed against TAPIR's implementation with IsoVista.
- **Cost:** the shared framework is 3,093 lines of Isabelle; modeling a protocol takes "a few days" and verifying it "a few weeks to several months".

### Approach 2: Verify the Code Itself (vMVCC and Grove)

MIT's Perennial stack verifies real Go code: **Goose** translates Go into a model, **Perennial** (built on Iris in Rocq, formerly Coq) proves it ([Chang et al.](https://par.nsf.gov/servlets/purl/10464990)).

- **vMVCC:** an in-memory MVCC library with a Silo-like key-value API (Begin, Read, Write, Delete, Commit, Abort). Its top-level spec is "a program-logic formalization of strict serializability".
- **Hard part:** in MVCC a transaction's place in the serial order is fixed when it takes its timestamp in `Begin()`, *before* its body runs. The proof uses **prophecy variables** to guess each transaction's writes and outcome early, and resolve the guess at commit. See [[MVCC and Version Garbage Collection]].
- **Size:** 827 lines of Go, 11,117 lines of proof. Verification caught a GC bug, a missing wait loop in timestamp generation and several off-by-ones.
- **Speed:** 25–96% of Silo's throughput; 96.6% on read-only YCSB, 25.7% on 32-warehouse TPC-C. No durability, no range scans.
- **Grove** extends this to distributed code: a replicated key-value store (vKV) with primary-backup replication, Paxos-based configuration, reconfiguration and time-based [[Leases and Fencing|leases]], proven linearizable (safety only), at a proof-to-code ratio of about 12× ([Sharma et al.](https://arxiv.org/pdf/2309.03046)). It has no multi-key transactions.

### Approach 3: Isolation for Free from Specs (Aarhus, 2026)

The Aarhus group (Mathiasen, Timany, Birkedal) uses Iris and **Aneris**, a separation logic for distributed programs in AnerisLang, an OCaml subset with threads and UDP networking ([Mathiasen, Timany and Birkedal, 2026](https://arxiv.org/pdf/2607.15877)).

- **Step 1 (ICFP 2025):** write specs for a transactional key-value API (`start`, `read`, `write`, `commit`) at three levels. Resources like a global "points-to" from each key to its **history** of values and a local snapshot per transaction describe what a client may assume. SI's spec implies RC's, which implies RU's. An MVCC store following the original SI paper was verified against the SI spec ([Mathiasen et al.](https://arxiv.org/abs/2501.14421)).
- **Step 2 (July 2026):** prove a **free theorem**: any implementation that satisfies those specs produces only executions that pass Crooks' commit tests for the matching level, regardless of whether it is local or distributed and "use[s] all sorts of fancy concurrency measures".
- **Mechanism:** ghost code wraps each operation to emit a pre-event and post-event into a global trace; a global invariant ties the trace to linearization points, the transactions so far, and an execution that passes the commit test. The ghost code changes nothing at runtime and can be erased.
- **Scope:** RU, RC and SI (serializability is left to prior work like vMVCC). More than 13,000 lines of Rocq. Each implementation still has to be proven against the specs.

### A Ghost Trace for One Transaction, a Worked Example

Take T2 from the doctors example running against a verified store. Ghost code records:

| Step | Ghost event | Invariant obligation |
|---|---|---|
| 1 | `pre-start(T2)` then `post-start(T2)` | T2's snapshot is a state already in the execution ($s_0$) |
| 2 | `pre-read(T2, A)` then `post-read(T2, A, 1)` | value 1 is A's value in the snapshot |
| 3 | `pre-read(T2, B)` then `post-read(T2, B, 1)` | same for B |
| 4 | `pre-write(T2, B, 0)` then `post-write` | recorded locally, not yet in the global history |
| 5 | `pre-commit(T2)` then `post-commit(T2, true)` | the extended execution still passes $CT_{SI}$: no key in $W_{T2} = \{B\}$ changed between $s_0$ and the new parent state |

If the implementation could ever return `true` at step 5 while B had changed, the invariant could not be re-established and the proof would fail. Because the invariant is proven for *every* client, the guarantee covers any workload, not just a tested one.

### Approach 4: Model Check the Design (MongoDB)

MongoDB's research team specified its sharded multi-document transaction protocol in TLA+ as a router/shard model (about 571 lines) composed with an abstract storage-engine model (about 332 lines) ([Schultz and Demirbas, PVLDB 2025](https://www.vldb.org/pvldb/vol18/p5045-schultz.pdf)).

- **Isolation definitions:** Crooks' client-centric tests, checked by TLC on small finite instances. An early model produced a 27-step snapshot-isolation counterexample with two transactions.
- **Closing the code gap partly:** TLC enumerates the storage model's reachable states, a tool turns a covering set of paths into unit tests, and those run against WiredTiger. The largest run produced 87,143 tests from 490,360 states and reported conformance.
- **Permissiveness:** they also count how many histories a protocol allows *within* a level, a measure of how much concurrency it leaves on the table.
- **Limit:** finite instances, not proofs. See [[Distributed Transactions]] for the protocol itself.

### Approach 5: Prove the Protocol on Paper Terms, Mechanized (CV-Rules)

A June 2026 preprint from Cybozu Labs, NAUTILUS and LY Corporation replaces "the dependency graph is acyclic" with an explicit serial order the protocol builds, plus two per-read rules: **C-rule** (causality) and **V-rule** (view consistency) ([Hoshino et al.](https://arxiv.org/html/2606.25409v1)).

- **Mechanized in Lean**, "with no additional axioms and no admitted goals", about 11,200 lines.
- **Protocols:** 2PL, multi-version timestamp ordering, Serial Safety Net, Aria (see [[Deterministic Transactions]]) and SnapChain, a new protocol designed from the rules.
- **Findings:** for SSN and Aria, whose papers gave only certification conditions, it identifies the serial order their mechanisms implicitly build, and shows Aria's unique-write constraint is unnecessary for serializability.

### Side by Side

| Approach | Proves | Covers real code? | Tool | Levels | Cost signal |
|---|---|---|---|---|---|
| VerIso | Protocol model refines abstract store | No | Isabelle/HOL | RA to SSER (no RC) | weeks to months per protocol |
| vMVCC | Go library meets strict serializability spec | Yes (827 lines Go) | Perennial/Iris/Rocq | SSER | ~13× proof-to-code |
| Grove | Distributed Go KV store is linearizable | Yes | Perennial/Iris/Rocq | Linearizable, single key | ~12× proof-to-code |
| Aarhus free theorem | Any impl meeting specs gets the level | Via specs (AnerisLang) | Iris/Aneris/Rocq | RU, RC, SI | 13K+ lines, once |
| MongoDB TLA+ | Design passes SI/RC on small instances | Storage model tested against WiredTiger | TLA+, TLC | SI, RC | finite instances |
| CV-Rules | Protocol definitions serializable | No | Lean | SER | ~11K lines |

## ***Where It Is Now***
---
*As of November 2026 the theory is mechanized and reusable, verified code exists for key-value libraries, and industry uses model checking rather than proof. SQL engines remain untouched by full proofs.*

- **Reusable results are arriving.** The Aarhus free theorem (preprint, July 2026, submitted for publication) means a new key-value store only has to meet the specs to inherit RU, RC or SI ([Timany's page](https://cs.au.dk/~timany/publications/pub_pages/2026-arxiv-isolation-levels-for-free/)). The authors describe it as only "partially able to generalize over database implementations", since each implementation still needs its own proof against the specs ([paper](https://arxiv.org/pdf/2607.15877)).
- **Definitions are being machine-checked.** The October 2026 Rocq development of transactional anomalous patterns (1,057 lines) found an incomplete read-atomic characterization and inconsistencies in the definitions behind the Plume checker; the fixes were merged into Plume ([Gu, Liu and Wei](https://arxiv.org/html/2610.07665)). That links proof work directly to [[Isolation Testing]] tools.
- **Protocol families in Lean.** CV-Rules (June 2026 preprint) covers five concurrency-control protocols in one framework ([Hoshino et al.](https://arxiv.org/html/2606.25409v1)).
- **Industry: model checking, not proofs.** MongoDB's published approach is TLA+ with Crooks' definitions plus model-based tests of WiredTiger ([PVLDB 2025](https://www.vldb.org/pvldb/vol18/p5045-schultz.pdf)). No vendor has published a code-level proof of its isolation level as of this writing.
- **Verified code is a library, not a database.** vMVCC is in-memory, key-value, with no durability or range scans ([Chang et al.](https://par.nsf.gov/servlets/purl/10464990)); the Aarhus specs cover a key-value API too. The [[Predicate and SQL Isolation Checking]] note covers the SQL side, where testing is still the only option.

## ***Trade-offs & Open Problems***
---
*A proof is only as good as the model and specs it trusts, and the cost grows fast as you move from design to code to a full SQL engine.*

| Choice | Gains | Costs |
|---|---|---|
| Model check the design | Cheap, finds design bugs fast, industry-ready | Finite instances; code may still differ |
| Refine a protocol model | Unbounded proof of the design; finds real protocol bugs (TAPIR) | Model may not match code; months of expert effort |
| Verify the code | Guarantee covers what actually runs | 11–13× proof-to-code; small APIs; performance gap (25–96% of Silo) |
| Prove a free theorem | Proof reused across implementations | Each implementation still needs a spec proof; trusts the specs |

Open problems:

- **Predicates and SQL.** Every proof here uses get/put interfaces. Phantoms, range scans and `WHERE` clauses (G2 vs G2-item) are not covered.
- **Serializability and SI in one framework.** The Aarhus free theorem stops at SI; vMVCC proves strict serializability in a different style; VerIso skips RC. No single mechanized framework yet covers the whole ladder down to code.
- **Durability and crashes.** vMVCC has no persistence; durable transactional storage (see [[Write-Ahead Logging]]) adds crash-recovery reasoning on top.
- **Trusted base.** Results rely on the specs being right, on the soundness of Iris/Aneris or Isabelle, and, for code-level proofs, on tools like Goose translating Go faithfully.
- **Liveness and performance.** Grove proves safety only; none of these prove a protocol makes progress or meets a latency target (see [[Tail Latency and Hedging]]).
- **Cost.** VerIso's authors say verification "may range from a few weeks to several months" and needs considerable expertise; whether AI help changes that is open (see [[AI-Assisted Protocol Design]]).

## ***Resources***
---
*Primary papers first, then the definitional background.*

- [Verifying Isolation Levels of Database Implementations for Free Using Separation Logic](https://arxiv.org/pdf/2607.15877): Mathiasen, Timany and Birkedal, arXiv, July 2026.
- [Reasoning about Weak Isolation Levels in Separation Logic](https://arxiv.org/abs/2501.14421): Mathiasen, Gondelman, Ducruet, Timany and Birkedal, ICFP 2025 ([program page](https://icfp25.sigplan.org/details/icfp-2025-papers/11/Reasoning-about-Weak-Isolation-Levels-in-Separation-Logic)).
- [Seeing is Believing: A Client-Centric Specification of Database Isolation](https://www.cs.cornell.edu/~youerpu/papers/2017-podc-seeing.pdf): Crooks, Pu, Alvisi and Clement, PODC 2017.
- [Verifying vMVCC, a High-Performance Transaction Library Using Multi-Version Concurrency Control](https://www.usenix.org/conference/osdi23/presentation/chang): Chang et al., OSDI 2023 ([paper](https://par.nsf.gov/servlets/purl/10464990)).
- [Grove: a Separation-Logic Library for Verifying Distributed Systems](https://arxiv.org/pdf/2309.03046): Sharma et al., SOSP 2023 (extended version).
- [VerIso: Verifiable Isolation Guarantees for Database Transactions](https://www.vldb.org/pvldb/vol18/p1362-ghasemirad.pdf): Ghasemirad, Liu, Sprenger, Multazzu and Basin, PVLDB 18(5), 2025.
- [Design and Modular Verification of Distributed Transactions in MongoDB](https://www.vldb.org/pvldb/vol18/p5045-schultz.pdf): Schultz and Demirbas, PVLDB 18(12), 2025.
- [CV-Rules: Serializability Verification of Concurrency Control Protocols via Explicit Transaction Ordering](https://arxiv.org/html/2606.25409v1): Hoshino et al., arXiv, June 2026.
- [Mechanizing Transactional Anomalous Patterns for Weak Isolation Levels](https://arxiv.org/html/2610.07665): Gu, Liu and Wei, arXiv, October 2026.
- [Data Consistency in Transactional Storage Systems: a Centralised Approach](https://www.doc.ic.ac.uk/~pg/publications/Xiong2020Data.html): Xiong, Cerone, Raad and Gardner, ECOOP 2020.
- [A Framework for Transactional Consistency Models with Atomic Visibility](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.CONCUR.2015.58): Cerone, Bernardi and Gotsman, CONCUR 2015.
- [Weak Consistency: A Generalized Theory and Optimistic Implementations for Distributed Transactions](https://www.aphyr.com/data/posts/294/adya-phd.pdf): Adya, PhD thesis, MIT 1999.
- [On the Complexity of Checking Transactional Consistency](https://arxiv.org/pdf/1908.04509): Biswas and Enea, OOPSLA 2019.

## ***Related Notes***
---
*Testing is the other half of this story; the formal-methods and consistency notes give the wider context.*

- [[Isolation Testing]] — checking histories against the same definitions; finds bugs, can't prove absence
- [[Predicate and SQL Isolation Checking]] — the SQL side that proofs don't reach yet
- [[Formal Methods in Practice]] — the spectrum from TLA+ to full code proofs
- [[Consistency Models]] — the isolation ladder these proofs target
- [[MVCC and Version Garbage Collection]] — vMVCC's design and why its linearization point is early
- [[Distributed Transactions]] — 2PC, TAPIR and MongoDB's protocol
- [[Deterministic Transactions]] — Aria, one of the CV-Rules case studies
- [[Leases and Fencing]] — Grove verifies time-based leases
- [[Deterministic Simulation Testing]] — testing the code where proofs are too costly
- [[AI-Assisted Protocol Design]] — agents writing protocol proofs
- [[Proof Assistant Kernels]] — the trusted core under Rocq, Lean and Isabelle (Compilers area)
- [[Verified Compilers]] — the same code-level proof style applied to compilers (Compilers area)
- [[Formally Verified OS Components]] — the same style applied to kernels (Operating Systems area)
