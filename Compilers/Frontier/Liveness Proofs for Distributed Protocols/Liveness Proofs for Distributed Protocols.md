---
tags:
  - compilers
  - frontier
  - verification
  - liveness
  - temporal-logic
  - fairness
  - ranking-functions
  - distributed-protocols
  - ivy
  - tla
status: complete
sources:
  - https://ecommons.cornell.edu/entities/publication/2ed32f4f-cc5c-413b-ba16-5498641f1939
  - https://www.microsoft.com/en-us/research/uploads/prod/1991/12/The-Temporal-Logic-of-Actions-Previous.pdf
  - https://groups.csail.mit.edu/tds/papers/Lynch/jacm88.pdf
  - https://people.kth.se/%7Eartho/papers/BiereArthoSchuppan-FMICS02.pdf
  - https://www.microsoft.com/en-us/research/publication/ironfleet-proving-practical-distributed-systems-correct/
  - https://www.microsoft.com/en-us/research/wp-content/uploads/2015/10/ironfleet.pdf
  - https://www.wisdom.weizmann.ac.il/~padon/reducing-liveness-to-safety-in-first-order-logic/
  - https://popl18.sigplan.org/details/POPL-2018-papers/60/Reducing-Liveness-to-Safety-in-First-Order-Logic
  - https://arxiv.org/pdf/2106.00966
  - https://www.wisdom.weizmann.ac.il/~padon/oded_padon_phd_thesis.pdf
  - https://arxiv.org/pdf/1905.07805
  - https://www.wisdom.weizmann.ac.il/~padon/ivy-cav2020.pdf
  - https://www.cs.columbia.edu/~rgu/publications/popl24-yao.pdf
  - https://arxiv.org/pdf/2412.13996
  - https://arxiv.org/abs/2601.13325
  - https://www.cs.tau.ac.il/~netaelad/assets/tacas26-preprint.pdf
  - https://www.usenix.org/conference/osdi24/presentation/sun-xudong
  - https://www.usenix.org/system/files/osdi24-sun-xudong.pdf
  - https://github.com/anvil-verifier/anvil
  - https://cathy-cai.page/pubs/welder26.pdf
  - https://flint.cs.yale.edu/flint/publications/sp26.pdf
  - https://arxiv.org/abs/2410.14906
  - https://arxiv.org/pdf/2611.02849
  - https://arxiv.org/abs/2612.22330
  - https://verse-lab.org/InVeil/
  - https://arxiv.org/pdf/2608.21935
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Safety, Liveness and the Shape of a Counterexample|Safety, Liveness and the Shape of a Counterexample]]
    - [[#Fairness: What the Scheduler Owes You|Fairness: What the Scheduler Owes You]]
    - [[#Why Consensus Needs an Escape Hatch: FLP and Partial Synchrony|Why Consensus Needs an Escape Hatch: FLP and Partial Synchrony]]
    - [[#The Two Classic Proof Shapes|The Two Classic Proof Shapes]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Running Example: A Ticket Lock|Running Example: A Ticket Lock]]
    - [[#Leads-To Chains and WF1: The TLA Route|Leads-To Chains and WF1: The TLA Route]]
    - [[#Liveness to Safety in First-Order Logic|Liveness to Safety in First-Order Logic]]
    - [[#Temporal Prophecy|Temporal Prophecy]]
    - [[#Rankings Without Numbers: LVR, Implicit Rankings and Timers|Rankings Without Numbers: LVR, Implicit Rankings and Timers]]
    - [[#Paxos, Raft and Partial Synchrony in Practice|Paxos, Raft and Partial Synchrony in Practice]]
    - [[#Why Invariant Inference Tools Stop at Safety|Why Invariant Inference Tools Stop at Safety]]
    - [[#Why a Compiler Person Should Care|Why a Compiler Person Should Care]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Safety says nothing bad ever happens; liveness says something good eventually happens. A protocol that does nothing is safe, so a safety proof never shows that a cluster elects a leader, commits a write or stops reconfiguring. Liveness proofs need two extra ingredients: assumptions about fairness and timing, and an argument that progress cannot be postponed forever.*

- **The goal.** Properties like $\mathit{request} \leadsto \mathit{reply}$ ("every request is eventually answered"), proved for any number of nodes. A counterexample is an infinite run, not a finite trace, so the inductive-invariant machinery of [[Inductive Invariant Inference for Distributed Protocols]] does not apply directly.
- **The assumptions do real work.** Consensus cannot be live in a fully asynchronous system with one crash; proofs assume the network eventually delivers within a bound after an unknown stabilization time, and that enabled actions eventually run ([Dwork, Lynch, Stockmeyer, JACM 1988](https://groups.csail.mit.edu/tds/papers/Lynch/jacm88.pdf); [IronFleet, SOSP 2015](https://www.microsoft.com/en-us/research/wp-content/uploads/2015/10/ironfleet.pdf)).
- **Two proof routes.** Chain "leads-to" steps, each justified by a fairness rule and a measure that goes down (TLA, IronFleet, Anvil). Or reduce liveness to safety: watch the run for a fair cycle and prove, with an ordinary inductive invariant, that none exists. Padon et al. made that sound for infinite-state first-order models with a dynamically frozen finite set, and gave the first mechanized liveness proofs of Stoppable Paxos and TLB shootdown ([POPL 2018](https://www.wisdom.weizmann.ac.il/~padon/reducing-liveness-to-safety-in-first-order-logic/)).
- **Rankings came back in a new form.** LVR synthesizes linear ranking functions over counts and needed 47 times fewer lines than IronFleet for Multi-Paxos liveness ([POPL 2024](https://www.cs.columbia.edu/~rgu/publications/popl24-yao.pdf)); implicit rankings express measures that first-order logic cannot define ([TACAS 2025](https://arxiv.org/pdf/2412.13996)); prophecy timers drop fairness from the reduction entirely ([Lotan, Elad, Padon, Shoham, 2026](https://arxiv.org/abs/2601.13325)).
- **As of December 2026** liveness is the frontier of protocol verification. Only about 30% of surveyed consensus-verification work addresses it ([SoK, Aug 2026](https://arxiv.org/pdf/2608.21935)). The new results are Welder's compositional liveness for Kubernetes control planes (SOSP 2026), a Rocq liveness proof of Mysticeti that first found a real liveness bug in the protocol, and a temporal proof mode added to Veil for LLM-driven proofs (December 2026).

---

## ***The Problem***

---

*Most production consensus outages are not split-brain; they are clusters that stay safe and stop making progress. Proving that cannot happen, under stated assumptions, is a different and harder kind of proof than proving agreement.*

Three examples of what safety proofs miss:

| Failure | What happened | Kind |
| --- | --- | --- |
| Raft election storms | A partially connected node keeps starting elections and the cluster has no stable leader; production Raft adds PreVote and CheckQuorum to protect liveness (see [[Raft]]) | liveness |
| Kubernetes controllers that oscillate | Anvil's verification found a RabbitMQ controller naming collision that made it oscillate forever, a bug also present in the reference controller ([Anvil, OSDI 2024](https://www.usenix.org/system/files/osdi24-sun-xudong.pdf)) | liveness |
| Mysticeti (Sui's DAG consensus) | A mechanized liveness proof attempt produced "an explicit counterexample to the liveness of Mysticeti"; the fix changes only the round-jumping rule ([Qiu, Xiao, Shao](https://flint.cs.yale.edu/flint/publications/sp26.pdf)) | liveness |

Each protocol was safe the whole time. A safety proof would have passed.

Why liveness is harder to check and prove:

- **Counterexamples are infinite.** A safety violation is a finite trace ending in a bad state. A liveness violation is an infinite run where the good thing never happens. In a finite system it can be shown as a *lasso*: a prefix plus a loop. In an infinite-state system (unbounded nodes, rounds, tickets) there may be no repeating state at all.
- **Liveness depends on assumptions.** Without fairness, a scheduler that never runs the leader makes any protocol stall. Without timing assumptions, consensus cannot be live at all (FLP, below). The proof must state exactly what the environment promises, and a wrong assumption makes the proof vacuous.
- **Induction alone does not do it.** An inductive invariant shows a bad state is unreachable. Liveness needs an argument that the run must *move toward* the goal, which is a well-founded measure (a ranking function) or an equivalent cycle argument. Finding that measure over unbounded sets is the analogue of termination analysis ([[Termination Analysis and Ranking Functions]] (planned)), with concurrency and fairness on top.

---

## ***Foundations***

---

*Four ideas carry the rest: the safety/liveness split and what counterexamples look like, fairness as an assumption about the scheduler, partial synchrony as an assumption about the network, and the two ways to prove "eventually".*

### Safety, Liveness and the Shape of a Counterexample

Alpern and Schneider made the informal split precise: a liveness property requires that some "good" thing eventually happens, and "every property can be written as the intersection of a safety property and a liveness property" ([Defining Liveness, Cornell TR 1985](https://ecommons.cornell.edu/entities/publication/2ed32f4f-cc5c-413b-ba16-5498641f1939)). In linear temporal logic, with $\Box$ "always" and $\Diamond$ "eventually":

$$
\text{Safety: } \Box\,\neg \mathit{Bad} \qquad \text{Liveness: } \Box(P \Rightarrow \Diamond Q) \;\equiv\; P \leadsto Q.
$$

*In words: safety forbids a bad state; liveness says that whenever $P$ holds, $Q$ holds at that point or later. $P \leadsto Q$ is read "$P$ leads to $Q$".* Formal Methods in Practice ([[Formal Methods in Practice#Safety and Liveness|Safety and Liveness]]) gives the industrial view; this note is about proving the second kind for every cluster size.

For a finite-state system a liveness counterexample is a lasso, and model checkers find it with nested DFS or SCC algorithms ([[LTL Model Checking and Büchi Automata]] (planned); [[Symbolic Model Checking]] covers fair-cycle fixpoints with BDDs).

### Fairness: What the Scheduler Owes You

Fairness constraints rule out runs where the scheduler starves an action that could run. Lamport's TLA defines them with leads-to ([The Temporal Logic of Actions, 1990 SRC version](https://www.microsoft.com/en-us/research/uploads/prod/1991/12/The-Temporal-Logic-of-Actions-Previous.pdf)):

$$
\mathrm{WF}(A) \triangleq \Box\,\mathit{Enabled}(A) \leadsto \langle A \rangle, \qquad \mathrm{SF}(A) \triangleq \Box\Diamond\,\mathit{Enabled}(A) \leadsto \langle A \rangle.
$$

*Weak fairness: if $A$ stays enabled from some point on, it eventually happens. Strong fairness: if $A$ is enabled again and again (even if not continuously), it eventually happens.* Strong fairness is needed when other steps can briefly disable $A$, for example a lock that keeps being grabbed by others. Most protocol proofs get by with weak fairness for "each node's main loop keeps running" and "a message that is resent keeps being delivered".

### Why Consensus Needs an Escape Hatch: FLP and Partial Synchrony

Fischer, Lynch and Paterson showed that in a fully asynchronous system no deterministic consensus protocol tolerates even one crash with guaranteed termination. Dwork, Lynch and Stockmeyer's **partial synchrony** is the standard way out: message delay and relative speed bounds either exist but are unknown, or are known but hold only after a **global stabilization time (GST)** "unknown to the processors". Under it, crash-tolerant consensus is possible iff $N \ge 2t+1$ and Byzantine consensus iff $N \ge 3t+1$ ([JACM 1988](https://groups.csail.mit.edu/tds/papers/Lynch/jacm88.pdf); see also [[Failure Models]] and [[Asynchronous Consensus]]).

Every consensus liveness proof therefore has the shape "after GST, with a non-faulty quorum and a stable leader, a decision follows". The Paxos family splits the goal exactly this way: safety always, liveness once the network behaves ([[Paxos]]).

### The Two Classic Proof Shapes

| Shape | Argument | Finite-state version | Infinite-state difficulty |
| --- | --- | --- | --- |
| **Ranking (well-founded measure)** | Map states to a well-founded set; every step keeps the rank or lowers it, fair steps lower it, so the good state must come | variant functions, Manna-Pnueli rules | the natural measure ("number of nodes ahead of me", "rounds left") is a cardinality or sum that first-order logic cannot define |
| **Fair-cycle detection (liveness to safety)** | A counterexample is a fair lasso; augment the system to detect one and prove the detector never fires | Biere, Artho, Schuppan 2002 | with infinitely many states a run need never repeat, so naive loop detection is unsound |

Biere, Artho and Schuppan's construction for finite systems saves a state nondeterministically, records whether $p$ and each fairness condition was seen since, and flags a loop when the saved state recurs. Liveness of $\Diamond p$ becomes the safety property "when the saved state recurs, $p$ was seen", at the cost of roughly doubling the state variables ([FMICS 2002, ENTCS 66(2)](https://people.kth.se/%7Eartho/papers/BiereArthoSchuppan-FMICS02.pdf)). That idea is the seed of the first-order reduction below.

---

## ***How We Got Here***

---

*The line runs from definitions in the 1980s, through hand-written TLA-style proofs over code (IronFleet), to automated first-order reductions in Ivy, and since 2024 to ranking synthesis, Verus-based systems proofs and LLM-driven provers.*

```mermaid
timeline
    title Liveness proofs for distributed protocols
    1985 : Alpern and Schneider define liveness
    1988 : Dwork, Lynch, Stockmeyer partial synchrony
    1990 : TLA weak and strong fairness, WF rule
    2002 : Biere, Artho, Schuppan liveness to safety for finite systems
    2015 : IronFleet proves IronRSL and IronKV liveness in Dafny
    2018 : Liveness to safety in first-order logic (POPL); temporal prophecy (FMCAD)
    2019 : Threshold protocols in Ivy, liveness of Bosco and hybrid reliable broadcast (CAV)
    2020 : Ivy l2s tactic in the multi-modal Ivy tool (CAV)
    2024 : LVR ranking synthesis (POPL); Anvil eventually stable reconciliation (OSDI best paper)
    2025 : Implicit rankings (TACAS)
    2026 : Timers and rankings; Welder (SOSP); Mysticeti liveness in Rocq; Veil temporal proof mode
```

**Definitions and assumptions (1985 to 1990).** Alpern and Schneider's definition, partial synchrony, and Lamport's fairness operators gave the vocabulary every later tool uses.

**Proofs over real code (2015).** IronFleet proved that "if a client repeatedly sends a request to all replicas, it eventually receives a reply" for a Multi-Paxos library, under assumptions including that "eventually, any message sent between replicas in Q and/or the client arrive within ∆". It embedded TLA in Dafny and proved 40 basic TLA rules there ([SOSP 2015](https://www.microsoft.com/en-us/research/wp-content/uploads/2015/10/ironfleet.pdf)).

**Decidable reductions (2018 to 2020).** Padon, Hoenicke, Losa, Podelski, Sagiv and Shoham reduced first-order liveness to first-order safety, kept the checks in [[Effectively Propositional Logic and Decidable Fragments|EPR]], and proved Paxos, Multi-Paxos and Stoppable Paxos liveness in Ivy ([POPL 2018](https://www.wisdom.weizmann.ac.il/~padon/reducing-liveness-to-safety-in-first-order-logic/)). Temporal prophecy made the reduction more precise ([arXiv 2106.00966](https://arxiv.org/pdf/2106.00966)), Berkovits et al. used it for threshold-based Byzantine protocols ([CAV 2019](https://arxiv.org/pdf/1905.07805)), and Ivy exposed it as the `l2s` tactic ([CAV 2020](https://www.wisdom.weizmann.ac.il/~padon/ivy-cav2020.pdf)).

**Rankings and systems (2024 to 2026).** LVR synthesized ranking functions automatically; implicit rankings and then prophecy timers made rankings expressible in first-order logic; Anvil and Welder used IronFleet's TLA-in-a-verifier approach on Kubernetes controllers in Verus; LLM agents began attempting temporal proofs.

---

## ***How It Works***

---

*One small protocol, proved four ways: as a leads-to chain, as a liveness-to-safety reduction, and with explicit and implicit rankings. Then what changes for Paxos and Raft, and why the invariant-inference tools do not do this yet.*

### Running Example: A Ticket Lock

Threads take a ticket from a counter `next`, wait until `serving` equals their ticket, enter the critical section, and on leaving increment `serving`.

```text
take(i):   pc[i] = idle                      -> pc[i] := wait(next); next := next + 1
enter(i):  pc[i] = wait(t) and t = serving   -> pc[i] := crit(t)
leave(i):  pc[i] = crit(t)                   -> pc[i] := idle; serving := serving + 1
```

**Property:** $\mathit{wait}(k) \leadsto \mathit{crit}(k)$ for every thread $k$.
**Assumptions:** weak fairness of `enter(i)` and `leave(i)` for every $i$. Without fairness of `leave`, a thread could stay in the critical section forever, and the property fails.

**Ranking argument.** Let thread $k$ wait with ticket $m$. Let $h = 1$ if the thread holding ticket `serving` is still waiting and $h = 0$ if it is in the critical section. Define

$$
\mathit{rank} = 2\,(m - \mathit{serving}) + h.
$$

*In words: two steps per ticket ahead of me (the holder enters, then leaves), plus one if the current holder has not yet entered.* The **helpful** step is the holder's next step: `enter` if $h = 1$, `leave` if $h = 0$. Each lowers the rank by exactly 1 (an `enter` drops $h$; a `leave` drops $2(m - \mathit{serving})$ by 2 and the new holder is waiting, so $h$ goes back to 1). Every other step, such as another thread's `take`, leaves the rank unchanged. The helpful step stays enabled until it is taken, so weak fairness forces it. The rank is a natural number, so it cannot fall forever, and thread $k$ enters.

This relies on a **safety invariant**: every ticket in $[\mathit{serving}, \mathit{next})$ belongs to exactly one thread, waiting or in the critical section. Liveness proofs nearly always sit on top of such invariants, which is why the safety tools matter here too.

I checked these conditions with a small Python script on a finite instance (3 threads, tickets capped at 7, no SMT solver): 182 reachable states, 93 with thread 0 waiting; in all of them exactly one holder exists, its helpful step is enabled, and over 64 helpful and 42 other transitions there were zero violations of "helpful lowers the rank, others do not raise it". The highest rank was 5, which is $2(N-1)+1$ for 3 threads. A finite check is evidence for the argument, not a proof.

That last number is the crux for unbounded proofs: the rank grows with the number of threads ahead of $k$. In a model where `thread` and `ticket` are unbounded first-order sorts, "the number of tickets between `serving` and $m$" is not a first-order term. The methods below are four ways around that.

### Leads-To Chains and WF1: The TLA Route

TLA-style proofs break $P \leadsto Q$ into a chain $P = C_0 \leadsto C_1 \leadsto \dots \leadsto C_n = Q$ and justify each link with a fairness rule. Lamport's WF rule has three premises ([TLA, 1990](https://www.microsoft.com/en-us/research/uploads/prod/1991/12/The-Temporal-Logic-of-Actions-Previous.pdf)):

$$
\frac{\{P\}\,A\,\{Q\} \qquad \{P\}\,N \land \neg A\,\{P \lor Q\} \qquad P \Rightarrow \mathit{Enabled}(A)}{\Box[N] \land \mathrm{WF}(A) \;\Rightarrow\; (P \leadsto Q)}
$$

*In words: the helpful action $A$ takes $P$ to $Q$; any other step keeps $P$ or reaches $Q$; and $A$ is enabled while $P$ holds. Then weak fairness of $A$ gives $P \leadsto Q$.* For the ticket lock, one link per helpful step, with an induction over $m - \mathit{serving}$ to glue an unbounded number of links: the ranking argument above in leads-to form.

**IronFleet's version in Dafny.** IronFleet encodes behaviors as maps from integers to states and treats $\Box$ and $\Diamond$ as quantification over steps, keeping them opaque to avoid solver blowup ([SOSP 2015](https://www.microsoft.com/en-us/research/wp-content/uploads/2015/10/ironfleet.pdf)). Two engineering choices stand out:

- **Always-enabled actions.** Instead of "grant the lock if you hold it", the action is "grant if you hold it, otherwise do nothing", so every action is always enabled and fairness becomes "each action runs infinitely often". The authors note this departs from Lamport's form and can admit specs that are not machine closed.
- **A round-robin main loop.** The implementation's event loop runs each action in turn, so "if HostNext is a round-robin scheduler that runs infinitely often, then each action runs infinitely often". The fairness assumption is discharged by code structure.

The IronRSL liveness chain runs: a replica receives a request, suspects the current view, tells the potential next leader, which starts the next view once it has a quorum of suspicions. Liveness cost 7,869 proof lines for IronRSL and 2,093 for IronKV, about a quarter of the project's 39,253 proof lines, in a project that took about 3.7 person-years (same paper, Figure 12).

**Anvil and Welder** reuse this approach in Verus with a TLA embedding (`verus-tla`), WF1 and leads-to transitivity (used over 50 times in Anvil's case studies). Their target property is Eventually Stable Reconciliation, explained in [[Reconciliation and Control Loops]] ([Anvil, OSDI 2024](https://www.usenix.org/system/files/osdi24-sun-xudong.pdf); [Anvil repository](https://github.com/anvil-verifier/anvil)).

### Liveness to Safety in First-Order Logic

Padon et al. lift Biere-Artho-Schuppan to first-order models with unbounded sorts. The core problem is that an infinite run need never repeat a state. The fix is **dynamic abstraction** ([POPL 2018 project page](https://www.wisdom.weizmann.ac.il/~padon/reducing-liveness-to-safety-in-first-order-logic/); definitions as restated in the temporal prophecy paper, [arXiv 2106.00966](https://arxiv.org/pdf/2106.00966)):

1. **Tableau product.** Negate the property and build a product with a tableau that adds a relation per temporal subformula. Fairness requires each eventuality to be discharged infinitely often, so "eventually" cannot be postponed forever.
2. **Footprint.** The footprint of a state is the set of elements named by its constants (e.g. the waiting thread $k$, its ticket $m$, the value of `serving`). The footprint of a finite prefix is the union, which is finite.
3. **Freeze point.** A monitor nondeterministically picks an index $i$ and freezes the footprint of the prefix up to $i$. From then on it looks at states only through that finite set.
4. **Abstract lasso.** A run is flagged if, after the prefix $[0, i]$ is fair, it reaches states $s_j$ and $s_k$ ($j < k$) that agree on the frozen set and the segment $[j, k]$ is fair for every constraint instantiated with footprint elements. The monitor keeps a shadow copy of $s_j$, the **saved state**.
5. **Safety goal.** "No abstract lasso" is a safety property, and the absence of abstract lassos implies the absence of fair counterexamples (Lemma 3 in the prophecy paper). The user proves it with an inductive invariant over the augmented system, in EPR, so Z3 decides each check.

```mermaid
flowchart LR
    S[Protocol model in FOL] --> P[Product with tableau of not property]
    P --> M[Monitor: freeze footprint, save a state, track fairness]
    M --> G{Safety goal: no abstract lasso}
    G --> I[User writes inductive invariant of the augmented system]
    I --> Z[Z3 checks it in EPR]
```

*Why this works for the ticket lock (my reading of the construction).* Freeze at the moment thread $k$ requests: the frozen set contains `serving`'s value and $k$'s ticket $m$, and the tickets in between are a finite set fixed at that moment. A fair loop must let the holder leave, which increments `serving`. Because `serving` only increases and stays within the frozen finite range until it reaches $m$, the state restricted to the frozen set cannot repeat across a fair segment. The invariant the user writes says, roughly, "since the saved state, `serving` has moved forward", using Ivy's `$was$` operator to refer to the saved copy ([Ivy, CAV 2020](https://www.wisdom.weizmann.ac.il/~padon/ivy-cav2020.pdf)).

Padon's thesis adds a **nesting structure** that breaks a termination argument into levels, like a lexicographic order, which "strictly increases the power of the reduction" ([thesis](https://www.wisdom.weizmann.ac.il/~padon/oded_padon_phd_thesis.pdf)). The POPL 2018 artifact covers the ticket protocol, the alternating bit protocol, TLB shootdown termination, and Paxos, Multi-Paxos and Stoppable Paxos liveness ([project page](https://www.wisdom.weizmann.ac.il/~padon/reducing-liveness-to-safety-in-first-order-logic/)).

### Temporal Prophecy

A single frozen set can be too coarse. In a ticket protocol where each thread in the critical section works through a task queue, a thread can loop inside the critical section decrementing a counter that is not in the frozen set, so the abstract state never changes and a spurious lasso appears: "no fixed finite abstraction is precise enough" ([arXiv 2106.00966](https://arxiv.org/pdf/2106.00966)).

**Temporal prophecy** adds formulas the proof may case-split on, and fresh constants as witnesses (the general idea of auxiliary variables is in [[Prophecy and History Variables]] (planned)). For the task-queue ticket protocol, the prophecy $\exists x.\ \Diamond\Box\,\mathit{critical}(x)$ splits runs in two. If some thread eventually stays in the critical section forever, a witness constant names it, its counter enters the footprint, and it must decrease in any loop. If not, every thread leaves infinitely often and the loop must change the abstract state. The prophecy formulas postpone the freeze point, strengthen the fairness the loop must satisfy, and add relations to the compared state.

| Protocol | Prophecy formulas | Witnesses | Lines | Ivy time |
| --- | --- | --- | --- | --- |
| Ticket with task queues | 1 | 2 | 90 | 9.4 s |
| Alternating bit protocol | 4 | 1 | 143 | 32 s |
| TLB shootdown | 6 | 3 | 468 | 283 s |

The paper says the alternating bit protocol "cannot be proven without temporal prophecy", and that the TLB shootdown proof became simpler and avoided a non-stratified quantifier alternation that the nesting-based proof needed. It also states plainly that "completeness is not possible" (same paper; conference version at FMCAD 2018, journal version in Formal Methods in System Design 2021).

### Rankings Without Numbers: LVR, Implicit Rankings and Timers

The liveness-to-safety invariant must talk about a saved copy of the state, which users find hard. Lotan and Shoham put it directly: "one has to find an invariant of the augmented transition system that justifies that the current state is never equal to the saved state" ([arXiv 2412.13996](https://arxiv.org/pdf/2412.13996)). Three recent lines go back to rankings.

**LVR (POPL 2024).** Yao, Tao, Gu and Nieh reduce $\mathit{trigger} \leadsto \mathit{good}$ to four safety checks: while trigger holds and good does not, the rank strictly decreases, stays nonnegative, some transition is enabled (no deadlock), and the state stays in trigger-or-good. The rank is a linear combination of integer quantities that static analysis infers: counts of elements in a relation, bounded timers, differences of tickets. Fairness is modelled as a bounded timer ("each process is scheduled within $M$ steps"). Z3 solves for coefficients, each query under a second; lexicographic **tiers** handle phases. The safety side goes to mypyvy and P-FOL-IC3 from [[Inductive Invariant Inference for Distributed Protocols]], which handled 37 of 40 safety obligations automatically. Eight protocols were verified, including ticket lock, TLB shootdown, Paxos, Multi-Paxos and Stoppable Paxos. Multi-Paxos took 165 lines against IronFleet's 7,869, and the sliding-window protocol 128 against 2,093 ([POPL 2024](https://www.cs.columbia.edu/~rgu/publications/popl24-yao.pdf)). Its limit is the shape: polynomial ranks over integer variables, and only "eventually" properties.

**Implicit rankings (TACAS 2025).** Lotan and Shoham never define the rank. An implicit ranking is a pair of first-order formulas, a *reduction* formula and a *conservation* formula, that "soundly approximate the reduction of some ranking function without defining it explicitly". Constructors build them from parts: a binary flag, position in a finite order, pointwise and lexicographic combinations, and domain-based aggregation that quantifies over a sort, including a permuted-pointwise form that approximates unbounded sums and weighted cardinalities. The domain constructors are sound because the domains are finite but unbounded, a fact first-order logic cannot state but the proof can use. The examples include a mutex ring, Chang-Roberts leader election and Dijkstra's 3-state and 4-state self-stabilizing protocols, reported as their first SMT-based verification; all verify in under 10 minutes with Z3 ([arXiv 2412.13996](https://arxiv.org/pdf/2412.13996); TACAS 2025 per the 2026 follow-up's bibliography).

**Timers and rankings (2026).** Lotan, Elad, Padon and Shoham replace the tableau's fairness with **prophecy timers**: each subformula gets a counter predicting how many steps remain until it next holds, or $\infty$. Positive timers decrease each step and a zero timer forces the formula to hold, so "the well-foundedness of the natural numbers ensures" bad traces do not exist; "our reduction does not introduce fairness assumptions". The system satisfies the property exactly when the product with the timer system terminates, which implicit rankings extended to infinite domains then prove ([arXiv 2601.13325](https://arxiv.org/abs/2601.13325); [preprint](https://www.cs.tau.ac.il/~netaelad/assets/tacas26-preprint.pdf)).

| Example | Time | Proof tokens | Liveness-to-safety proof tokens |
| --- | --- | --- | --- |
| Ticket | 2 s | 256 | 407 |
| Paxos | 101 s | 238 | 521 |
| Alternating bit | 4 s | 539 | 860 |
| Hybrid reliable broadcast (correct nodes) | 135 s | 99 | 446 |
| Hybrid reliable broadcast (relay) | 56 s | 316 | 593 |
| Ackermann | 0.8 s | 211 | 748 |

*In words: on every example that also had a liveness-to-safety proof, the timer proof is shorter, which the authors attribute to not needing "a finite abstraction or a monitored copy of the state".* The same table covers SAT solver termination (backtracking and CDCL) and Dijkstra's k-state protocol.

| Method | What the user writes | Fairness | Decidable checks | Shown on |
| --- | --- | --- | --- | --- |
| Leads-to chains (IronFleet, Anvil, Welder) | every link, invariants, measures | weak fairness, discharged by loop structure | no (Dafny, Verus) | Multi-Paxos library, Kubernetes controllers |
| Liveness to safety (Ivy `l2s`) | invariant of the augmented system, prophecy formulas | tableau constraints | yes, EPR | Paxos family, TLB shootdown, threshold protocols |
| LVR | extra variables, tiers, some invariants | bounded timers | partly | Paxos family, TLB shootdown |
| Implicit rankings and timers | ranking built from constructors, hints | none needed with timers | per query | self-stabilization, Paxos, broadcast |

### Paxos, Raft and Partial Synchrony in Practice

The Paxos liveness theorems proved in Ivy follow Stoppable Paxos: the protocol makes progress once there is, eventually, a unique non-faulty leader with a high enough ballot that can communicate with a non-faulty quorum ([Padon thesis, §1.5](https://www.wisdom.weizmann.ac.il/~padon/oded_padon_phd_thesis.pdf)). The proof does not show that such a leader emerges; that is the job of a leader-election layer, timeouts and partial synchrony. IronFleet went one step further and proved view changes lead to such a leader under its timing assumptions.

Mechanized proofs with an explicit GST look like this in 2026:

- **Mysticeti in Rocq.** Qiu, Xiao and Shao assume $3f+1$ processes, partial synchrony with unknown GST and known bound $\Delta$, reliable timer resets after GST, and a leader schedule that admits three consecutive honest leaders. They refine the protocol to their LiDO-DAG framework, cut traces into segments of length $\Delta$ after GST, and use a pacemaker abstraction that "reduces liveness to safety-style properties" checked at nine checkpoints per round. The proof attempt produced a counterexample to the original protocol's liveness; strong liveness holds for the fixed version. The Mysticeti-specific proofs are 6,271 lines by two people over two months ([paper](https://flint.cs.yale.edu/flint/publications/sp26.pdf); its artifact appendix names it an IEEE S&P 2026 paper). See [[Reliable Broadcast]] for Mysticeti's place among DAG protocols.
- **Threshold-based Byzantine protocols.** Berkovits et al. verified safety and liveness of Bosco and hybrid reliable broadcast in Ivy, using the liveness-to-safety reduction and splitting the quorum-intersection reasoning into BAPA ([CAV 2019](https://arxiv.org/pdf/1905.07805)). The automatic counting methods of [[Parameterized Verification and Counter Abstraction]] cover liveness of such threshold automata directly.

**Raft.** I found no published mechanized proof of Raft's election liveness for unbounded clusters in an Ivy-family tool or Dafny as of December 2026; none of the LVR, implicit-ranking or timer evaluations includes Raft. Raft's elections rely on randomized timeouts making it likely that one server times out first ([[Raft]]); a deterministic proof has to replace that with an explicit assumption such as "eventually one candidate's timer fires well before the others", or reason about probability. The December 2026 agentic Veil work reports an etcd Raft liveness violation in TLAPS-Bench ([InVeil](https://verse-lab.org/InVeil/)).

### Why Invariant Inference Tools Stop at Safety

[[Inductive Invariant Inference for Distributed Protocols]] describes I4, DistAI, DuoAI, P-FOL-IC3, Basilisk and Veil. All of them stop at safety, for structural reasons:

- **The object is different.** Inference searches for a set of states closed under steps. A liveness proof needs a relation between two states (current and saved, or before and after) that is well-founded. Data-driven tools learn from reachable *states*; a ranking is a property of *transitions*.
- **The augmented system is unnatural.** Liveness to safety produces an invariant over a product with a tableau, a saved copy and a frozen set. Its CTIs mention monitor variables that do not appear in the protocol, so small-instance generalisation (I4, DistAI) has nothing natural to learn from.
- **Assumptions are part of the model.** Fairness and GST must be encoded before any search starts, and a wrong encoding makes the property vacuous.
- **Scope choices.** Basilisk states that liveness is out of scope; Veil "did not yet support liveness" as of March 2026 ([SoK](https://arxiv.org/pdf/2608.21935)). LVR is the exception that reuses inference: it hands its safety side-conditions to P-FOL-IC3.

The December 2026 Veil work adds "a temporal proof mode to Veil" because liveness is what "prior agentic verifiers largely ignore" ([arXiv 2612.22330](https://arxiv.org/abs/2612.22330)).

### Why a Compiler Person Should Care

Liveness of a protocol is termination of a nondeterministic program under a fair scheduler. The tools are the same ones compilers and program analysers use: ranking-function synthesis, lexicographic measures, prophecy variables and the liveness-to-safety construction used in hardware model checking ([[Symbolic Model Checking]]). A compiler's own fixpoint iterations ([[Dataflow Analysis]], [[Abstract Interpretation]]) terminate for the same reason the ticket lock does: a measure on a well-founded order goes down.

---

## ***Where It Is Now***

---

*As of December 2026: the first-order methods are maturing toward rankings that need no fairness bookkeeping, systems proofs reach production-style Kubernetes controllers and a production DAG consensus protocol, and LLM agents have started on temporal proofs. Raft and dynamic membership remain largely unproved for liveness.*

- **Survey baseline (Aug 2026).** About 30% of surveyed consensus-verification work addresses liveness ([SoK, arXiv 2608.21935](https://arxiv.org/pdf/2608.21935)).
- **Timers and rankings (Jan 2026).** Fairness-free reduction to termination plus implicit rankings over infinite domains; shorter proofs than liveness-to-safety on all six shared examples ([arXiv 2601.13325](https://arxiv.org/abs/2601.13325)).
- **Welder (SOSP 2026).** Cai, Date, Gu, Rivera, Chajed, Padon, Xu and Sun show that per-controller liveness does not compose: controllers that each satisfy Anvil's property can still fail together, because an upper layer's updates "contradict" a lower controller's stability premise, and shared objects let one controller always lose version races, which weak and strong fairness do not rule out. Their CORE specification is a rely-guarantee form, $\mathit{Model} \models ((\mathit{Rely} \land \mathit{Depend}) \Rightarrow \mathit{Success}) \land \mathit{Guarantee}$, with composition rules for independent and acyclically dependent controller sets. They verified ReplicaSet, Deployment, StatefulSet and a RabbitMQ controller (about 37,500 proof lines, about 1.5 person-years, about 7 minutes to check on an 8-core laptop) and found seven bugs, six of which existing testing tools could not detect ([paper](https://cathy-cai.page/pubs/welder26.pdf); [Anvil repository](https://github.com/anvil-verifier/anvil)).
- **Mysticeti liveness (2026).** A mechanized liveness proof found a real liveness bug in a deployed protocol design before proving the fixed version ([paper](https://flint.cs.yale.edu/flint/publications/sp26.pdf)).
- **Structural temporal logic.** Ticl gives Rocq structural lemmas for liveness of effectful, nondeterministic programs, with examples including distributed consensus ([arXiv 2410.14906](https://arxiv.org/abs/2410.14906), DOI 10.1145/3763091).
- **TLAPS-Bench (Nov 2026).** Of its 70 active proof targets, 9 are liveness. Agents proved all 8 FLASH liveness targets but none proved the Ivy TLB `NonStarvation` target, because the agent "could not prove that the actions in the fairness assumptions are enabled" ([arXiv 2611.02849](https://arxiv.org/pdf/2611.02849)). Enabledness is the same premise WF1 needs.
- **Veil temporal mode and InVeil (Dec 2026).** An LLM agent with Veil and the Lean LTL library Lentil reports 92 of 95 TLAPS-Bench tasks proved and three property violations found, including the etcd Raft liveness one. The project page does not break out liveness results, so how far the temporal mode reaches is not yet clear ([InVeil](https://verse-lab.org/InVeil/); [arXiv 2612.22330](https://arxiv.org/abs/2612.22330)).

---

## ***Trade-offs & Open Problems***

---

*Every method trades how much the user writes against how much the solver can decide, and every proof is only as good as its fairness and timing assumptions.*

| Choice | Gain | Cost |
| --- | --- | --- |
| Leads-to chains in a general verifier | proves code, handles arithmetic and real timing | thousands of lines; IronFleet liveness was about 10,000 proof lines |
| Liveness to safety in EPR | every check decidable, counterexamples are small | invariants over a monitored product are hard to write and to infer |
| Explicit rankings (LVR) | small proofs, coefficients synthesized | linear integer measures only; user adds variables and tiers |
| Implicit rankings and timers | expresses cardinality-like measures, no fairness bookkeeping | new formalism; hints needed for existentials; small benchmark sets |

- **Assumptions are trusted.** "Faults eventually stop" (Anvil), "three consecutive honest leaders" (Mysticeti), "messages arrive within $\Delta$ after GST" (IronFleet) are all stated, not proved. A proof under a false assumption is vacuous.
- **Randomization.** Raft's randomized timeouts and randomized asynchronous consensus need probabilistic liveness ("with probability 1"), which these deterministic methods do not cover (see [[Probabilistic Termination and Almost-Sure Liveness]] (planned)). Threshold-automata tools prove almost-sure termination for some randomized protocols ([[Parameterized Verification and Counter Abstraction]]).
- **Automation.** No published tool infers liveness proofs for Paxos-class protocols end to end; LVR comes closest and still needs user-added variables and some invariants.
- **Composition.** Welder shows that liveness of parts does not give liveness of the whole without rely-guarantee conditions, and its composition rule covers only acyclic dependencies.
- **Model vs. code.** Ivy and LVR prove models. Connecting a proved model to running code needs refinement ([[Refinement Proofs from Protocol to Code]] (planned)) or testing ([[Deterministic Simulation Testing]]).
- **Reconfiguration and dynamic membership.** Liveness under membership change is barely touched; see [[Reconfiguration]].

---

## ***Resources***

---

*Primary sources, grouped by role.*

**Definitions and assumptions**
- Alpern, Schneider, [Defining Liveness](https://ecommons.cornell.edu/entities/publication/2ed32f4f-cc5c-413b-ba16-5498641f1939), Cornell TR 85-650, 1985.
- Lamport, [The Temporal Logic of Actions](https://www.microsoft.com/en-us/research/uploads/prod/1991/12/The-Temporal-Logic-of-Actions-Previous.pdf), DEC SRC version, 1990 (journal version TOPLAS 1994).
- Dwork, Lynch, Stockmeyer, [Consensus in the Presence of Partial Synchrony](https://groups.csail.mit.edu/tds/papers/Lynch/jacm88.pdf), JACM 1988.
- Biere, Artho, Schuppan, [Liveness Checking as Safety Checking](https://people.kth.se/%7Eartho/papers/BiereArthoSchuppan-FMICS02.pdf), FMICS 2002 (ENTCS 66(2)).

**First-order reductions**
- Padon, Hoenicke, Losa, Podelski, Sagiv, Shoham, [Reducing Liveness to Safety in First-Order Logic](https://www.wisdom.weizmann.ac.il/~padon/reducing-liveness-to-safety-in-first-order-logic/), POPL 2018 ([program page](https://popl18.sigplan.org/details/POPL-2018-papers/60/Reducing-Liveness-to-Safety-in-First-Order-Logic)).
- Padon, Hoenicke, McMillan, Podelski, Sagiv, Shoham, [Temporal Prophecy for Proving Temporal Properties of Infinite-State Systems](https://arxiv.org/pdf/2106.00966), FMCAD 2018, FMSD 2021.
- Padon, [PhD thesis](https://www.wisdom.weizmann.ac.il/~padon/oded_padon_phd_thesis.pdf), Tel Aviv University, chapter 7.
- Berkovits, Lazić, Losa, Padon, Shoham, [Verification of Threshold-Based Distributed Algorithms by Decomposition to Decidable Logics](https://arxiv.org/pdf/1905.07805), CAV 2019.
- McMillan, Padon, [Ivy: A Multi-modal Verification Tool for Distributed Algorithms](https://www.wisdom.weizmann.ac.il/~padon/ivy-cav2020.pdf), CAV 2020.

**Rankings**
- Yao, Tao, Gu, Nieh, [Mostly Automated Verification of Liveness Properties for Distributed Protocols with Ranking Functions](https://www.cs.columbia.edu/~rgu/publications/popl24-yao.pdf) (LVR), POPL 2024.
- Lotan, Shoham, [Implicit Rankings for Verifying Liveness Properties in First-Order Logic](https://arxiv.org/pdf/2412.13996), TACAS 2025.
- Lotan, Elad, Padon, Shoham, [Verifying First-Order Temporal Properties of Infinite-State Systems via Timers and Rankings](https://arxiv.org/abs/2601.13325), 2026 ([preprint](https://www.cs.tau.ac.il/~netaelad/assets/tacas26-preprint.pdf)).

**Systems proofs**
- Hawblitzel et al., [IronFleet: Proving Practical Distributed Systems Correct](https://www.microsoft.com/en-us/research/wp-content/uploads/2015/10/ironfleet.pdf), SOSP 2015 ([publication page](https://www.microsoft.com/en-us/research/publication/ironfleet-proving-practical-distributed-systems-correct/)).
- Sun et al., [Anvil: Verifying Liveness of Cluster Management Controllers](https://www.usenix.org/conference/osdi24/presentation/sun-xudong), OSDI 2024, best paper ([PDF](https://www.usenix.org/system/files/osdi24-sun-xudong.pdf); [repository](https://github.com/anvil-verifier/anvil)).
- Cai et al., [Welder: Compositional Liveness Verification of Cluster Control Planes](https://cathy-cai.page/pubs/welder26.pdf), SOSP 2026.
- Qiu, Xiao, Shao, [Mechanized Safety and Liveness Proofs for the Mysticeti Consensus Protocol under the LiDO-DAG Framework](https://flint.cs.yale.edu/flint/publications/sp26.pdf), 2026.
- Ioannidis, Zakowski, Zdancewic, Angel, [Structural Temporal Logic for Mechanized Program Verification](https://arxiv.org/abs/2410.14906).

**Benchmarks, agents and surveys**
- Cheng et al., [TLAPS-Bench](https://arxiv.org/pdf/2611.02849), November 2026.
- Feng et al., [Efficient Multi-modal Verification of Distributed Protocols](https://arxiv.org/abs/2612.22330), December 2026 ([InVeil page](https://verse-lab.org/InVeil/)).
- Bondarev, Ziborov, Yanovich, [Systematization of Knowledge: Formal Verification of Consensus Protocols](https://arxiv.org/pdf/2608.21935), August 2026.

---

## ***Related Notes***

---

*The safety side this note builds on, the termination and model-checking machinery it borrows, and the distributed-systems notes whose protocols it proves.*

- [[Inductive Invariant Inference for Distributed Protocols]]: the safety proofs every liveness proof sits on, and the tools that stop at safety.
- [[Parameterized Verification and Counter Abstraction]]: counting methods, threshold automata and their liveness results.
- [[Symbolic Model Checking]]: fair-cycle fixpoints and finite-state liveness.
- [[LTL Model Checking and Büchi Automata]] (planned): tableaux, lassos and liveness-to-safety for finite systems.
- [[Termination Analysis and Ranking Functions]] (planned): ranking-function synthesis for sequential programs.
- [[Loop Invariants and Hoare Logic]]: invariants and variants for single programs.
- [[Prophecy and History Variables]] (planned): auxiliary variables, of which temporal prophecy and prophecy timers are instances.
- [[Probabilistic Termination and Almost-Sure Liveness]] (planned): liveness with probability 1, for randomized consensus and randomized timeouts.
- [[Effectively Propositional Logic and Decidable Fragments]]: why the reduction keeps checks decidable.
- [[Refinement Proofs from Protocol to Code]] (planned): tying a proved model to the implementation.
- [[Formal Methods in Practice]]: safety vs liveness in industrial TLA+ use.
- [[Reconciliation and Control Loops]]: Anvil's Eventually Stable Reconciliation explained.
- [[Paxos]], [[Raft]], [[Reliable Broadcast]], [[Failure Models]], [[Asynchronous Consensus]] and [[Reconfiguration]]: the protocols and the assumptions they need.
- [[Deterministic Simulation Testing]]: finding liveness bugs in implementations by testing.
