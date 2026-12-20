---
tags:
  - compilers
  - frontier
  - verification
  - inductive-invariants
  - invariant-inference
  - distributed-protocols
  - ivy
  - epr
  - ic3
  - first-order-logic
status: complete
sources:
  - https://pldi16.sigplan.org/details/pldi-2016-papers/47/Ivy-Safety-Verification-by-Interactive-Generalization
  - https://www.wisdom.weizmann.ac.il/~padon/Decidability_of_Inferring_Inductive_Invariants_POPL16.pdf
  - https://arxiv.org/pdf/1710.07191
  - https://www.tau.ac.il/~sharonshoham/papers/jacm17.pdf
  - https://web.eecs.umich.edu/~manosk/assets/papers/i4-sosp19.pdf
  - https://pldi20.sigplan.org/details/pldi-2020-papers/58/First-Order-Quantified-Separators
  - https://arxiv.org/pdf/2103.14831
  - https://www.usenix.org/conference/nsdi21/presentation/hance
  - https://www.andrew.cmu.edu/user/bparno/papers/swiss.pdf
  - https://www.cs.columbia.edu/~nieh/pubs/osdi2021_distai.pdf
  - https://www.cs.columbia.edu/~nieh/pubs/osdi2022_duoai.pdf
  - https://www.usenix.org/conference/osdi22/presentation/yao
  - https://arxiv.org/pdf/2112.05304
  - https://arxiv.org/pdf/2205.06360
  - https://arxiv.org/pdf/2405.10308
  - https://arxiv.org/html/2404.18048v1
  - https://usenix.org/conference/osdi24/presentation/zhang-nuda
  - https://www.andrew.cmu.edu/user/bparno/papers/basilisk.pdf
  - https://www.usenix.org/conference/osdi25/presentation/zhang-tony
  - https://ilyasergey.net/assets/pdf/papers/veil-cav25.pdf
  - https://ilyasergey.net/news/2026-02-09-post/
  - https://arxiv.org/pdf/2605.24619
  - https://repositum.tuwien.at/bitstream/20.500.12708/219559/1/Xia-2025-Guiding%20Likely%20Invariant%20Synthesis%20on%20Distributed%20Systems%20with%20L...-vor.pdf
  - https://arxiv.org/pdf/2604.15266
  - https://arxiv.org/pdf/2610.15408
  - https://arxiv.org/pdf/2608.21935
  - https://arxiv.org/abs/2612.22330
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Makes an Invariant Inductive|What Makes an Invariant Inductive]]
    - [[#Protocols as First-Order Transition Systems|Protocols as First-Order Transition Systems]]
    - [[#EPR: Checking Is Decidable, Inference Is Not|EPR: Checking Is Decidable, Inference Is Not]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Running Example: A Lock Server|Running Example: A Lock Server]]
    - [[#Interactive Generalization in Ivy|Interactive Generalization in Ivy]]
    - [[#Making Paxos Decidable|Making Paxos Decidable]]
    - [[#Property-Directed Search: PDR∀, fol-ic3 and P-FOL-IC3|Property-Directed Search: PDR∀, fol-ic3 and P-FOL-IC3]]
    - [[#Small Instances: I4 and IC3PO|Small Instances: I4 and IC3PO]]
    - [[#Enumerate and Weaken: SWISS, DistAI, DuoAI, flyvy|Enumerate and Weaken: SWISS, DistAI, DuoAI, flyvy]]
    - [[#Leaving Decidable Logic: Kondo and Basilisk|Leaving Decidable Logic: Kondo and Basilisk]]
    - [[#TLA+ Tools and LLM Proposers|TLA+ Tools and LLM Proposers]]
    - [[#What Each Tool Needs From You|What Each Tool Needs From You]]
    - [[#Why a Compiler Person Should Care|Why a Compiler Person Should Care]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*To prove a protocol safe for any number of nodes you need an inductive invariant: a property that holds initially, survives every step and implies safety. Writing it is the hard part of the proof, and a decade of tools has turned finding it into a search problem.*

- **The object.** Model the protocol in first-order logic over unbounded sets of nodes, rounds and values. Find a formula $I$ with $\mathit{Init} \Rightarrow I$, $I \land T \Rightarrow I'$ and $I \Rightarrow \mathit{Safe}$. Once an SMT solver accepts those three checks, safety holds for every cluster size at once (the deductive route in [[Parameterized Verification and Counter Abstraction]]).
- **Keep the checks decidable.** Ivy restricts models so that every check lands in [[Effectively Propositional Logic and Decidable Fragments|EPR]], a fragment of first-order logic where satisfiability is decidable and Z3 does not loop ([Ivy, PLDI 2016](https://pldi16.sigplan.org/details/pldi-2016-papers/47/Ivy-Safety-Verification-by-Interactive-Generalization); [Paxos Made EPR, OOPSLA 2017](https://arxiv.org/pdf/1710.07191)). Inferring the invariant stays undecidable in general ([POPL 2016](https://www.wisdom.weizmann.ac.il/~padon/Decidability_of_Inferring_Inductive_Invariants_POPL16.pdf)).
- **Four families of search.** IC3-style property-directed search lifted to quantifiers (PDR∀, fol-ic3, P-FOL-IC3); learn on a small finite instance and generalise (I4, IC3PO); enumerate candidates true on simulated states and weaken until inductive (SWISS, DistAI, DuoAI); derive invariants from the protocol's structure (Basilisk).
- **Paxos is the yardstick.** It needs $\forall\exists$ invariants. DistAI and I4 cannot express them; DuoAI proved Paxos in 60.4 s where SWISS took about 4.6 hours in DuoAI's runs ([DuoAI, OSDI 2022](https://www.cs.columbia.edu/~nieh/pubs/osdi2022_duoai.pdf)); Basilisk proved 16 protocols, Multi-Paxos included, in Dafny with zero user-written invariants ([OSDI 2025, best paper](https://www.usenix.org/conference/osdi25/presentation/zhang-tony)).
- **As of December 2026** LLMs propose clauses inside IC3-style loops: IC3Syn reports 29 of 29 TLA+ protocols with Claude Opus 4.6 proposing and TLAPS checking the result for unbounded instances ([arXiv, May 2026](https://arxiv.org/pdf/2605.24619)). Proof engineering is also being split into smaller pieces, through forward-backward reasoning with prophecy (PLDI 2026) and scenario proofs.

---

## ***The Problem***

---

*Model checking a protocol with three nodes finds bugs but proves nothing about four. An unbounded proof needs an inductive invariant, and the safety property alone is almost never inductive.*

A design team that writes a protocol in TLA+ or P checks three or five replicas (see [[Formal Methods in Practice]]). That catches most bugs, but the deployed system runs at whatever size the operator picks. A proof for every size needs induction over steps: show that some property $I$ holds at the start and is preserved by every action of every node.

The natural candidate, the safety property itself, fails. "At most one client holds the lock" is preserved by every step *from a reachable state*, but induction only knows that the current state satisfies $I$, not that it is reachable. A state where client 1 holds the lock and a grant message for client 2 is in flight satisfies "at most one holder", and one more step breaks it. Such a state is a **counterexample to induction (CTI)**. The proof needs extra conjuncts, lemmas that rule out every CTI, and for real protocols there are dozens:

| Protocol | Invariant effort reported |
| --- | --- |
| Disk Paxos in Isabelle/HOL | "about 6,500 lines of proof script" ([Paxos Made EPR, related work](https://arxiv.org/pdf/1710.07191)) |
| Paxos and Flexible Paxos in Dafny (Kondo) | 20 user-written invariants each ([Basilisk paper, Table](https://www.andrew.cmu.edu/user/bparno/papers/basilisk.pdf)) |
| Consensus protocols in general (2026 survey) | "highly labor-intensive, often requiring many auxiliary invariants and substantial proof engineering" ([SoK, Aug 2026](https://arxiv.org/pdf/2608.21935)) |

Invariant inference asks the machine to find those lemmas, and to say something useful when it cannot.

---

## ***Foundations***

---

*Three ideas carry the field: the three conditions for an inductive invariant, modelling a protocol as a first-order transition system over unbounded sorts, and the EPR fragment that keeps each check decidable.*

### What Makes an Invariant Inductive

For a transition system with initial states $\mathit{Init}$, transition relation $T(s, s')$ and safety property $\mathit{Safe}$, an **inductive invariant** is a formula $I$ with

$$
\mathit{Init} \Rightarrow I, \qquad I(s) \land T(s, s') \Rightarrow I(s'), \qquad I \Rightarrow \mathit{Safe}.
$$

*In words: it holds at the start, no single step can break it, and it is strong enough to rule out bad states.* Each condition is one validity query to an SMT solver. If the middle one fails, the solver returns a model: a state in $I$ and a step leaving $I$. That model is the CTI, and an inference tool's whole job is to turn CTIs into new conjuncts. This is the same idea as a loop invariant in [[Loop Invariants and Hoare Logic]]; the protocol's "loop" is "pick any enabled action of any node".

### Protocols as First-Order Transition Systems

Tools in this area (Ivy, mypyvy, Veil, and with different logics Dafny and TLA+) describe a protocol with:

- **Sorts** for unbounded sets: `node`, `round`, `value`, `quorum`.
- **Relations and functions** for state: `voted(n, r, v)`, `leader(n)`, `msg_1b(n, r, maxr, maxv)`.
- **Axioms** for the environment, such as "any two quorums intersect": $\forall q_1, q_2.\ \exists n.\ \mathit{member}(n, q_1) \land \mathit{member}(n, q_2)$.
- **Actions** as guarded updates, quantified over the node that takes the step.

Invariants are quantified formulas over these sorts. Because nothing fixes the size of `node`, a proof covers every cluster size, which is what makes this a [[Parameterized Verification and Counter Abstraction|parameterized]] method.

### EPR: Checking Is Decidable, Inference Is Not

**EPR** (effectively propositional logic, the Bernays-Schönfinkel-Ramsey class) allows relations and formulas with an $\exists^*\forall^*$ prefix. Its satisfiability is decidable and it has the finite model property: "a satisfiable formula is guaranteed to have a finite model" ([Padon et al., OOPSLA 2017](https://arxiv.org/pdf/1710.07191)). The practical extension used by Ivy allows functions and quantifier alternation as long as the **quantifier alternation graph** is acyclic, called *stratified*. The edge rule is simple: a $\forall x{:}A\ \exists y{:}B$ pattern (or a function $A \to B$) adds an edge $A \to B$. Without a cycle, the solver needs only finitely many ground terms; with one, "solvers such as Z3 often diverge into infinite loops while instantiating quantifiers" (same paper).

*In plain terms: keep the "for every A there is a B" dependencies one-directional and the solver always answers.* The finite model also matters for usability: a failed check comes with a small, concrete CTI that a person can read.

Checking a candidate is decidable; finding one is not. For heap programs, inferring universal invariants is decidable but non-elementary for singly linked lists, undecidable once invariants may be alternation-free, and undecidable with one unrestricted binary relation ([Padon, Immerman, Shoham, Karbyshev, Sagiv, POPL 2016](https://www.wisdom.weizmann.ac.il/~padon/Decidability_of_Inferring_Inductive_Invariants_POPL16.pdf)). Every tool below is therefore a heuristic search over a bounded space of formulas, complete at best for that space.

---

## ***How We Got Here***

---

*The line starts with interactive proof in a decidable logic, adds automated search lifted from hardware model checking, then turns to data and small instances, and in 2025 to 2026 to static structure and language models.*

```mermaid
timeline
    title Inductive invariant inference for distributed protocols
    2015 : PDR∀ lifts IC3 to universal invariants with diagrams (CAV 2015, JACM 2017)
    2016 : Ivy interactive generalization of CTIs (PLDI); decidability limits of inference (POPL)
    2017 : Paxos Made EPR puts six Paxos variants in a decidable fragment (OOPSLA)
    2019 : I4 generalizes finite-instance IC3 invariants (SOSP)
    2020 : fol-ic3 with quantified separators (PLDI)
    2021 : IC3PO symmetry to quantifiers; SWISS (NSDI); DistAI data-driven enumeration (OSDI); P-FOL-IC3 preprint
    2022 : DuoAI solves Paxos in about a minute (OSDI); endive for TLA+ (FMCAD)
    2024 : Kondo invariant taxonomy in Dafny (OSDI); flyvy computes strongest invariants
    2025 : Basilisk provenance invariants (OSDI best paper); Veil in Lean (CAV)
    2026 : IC3Syn LLM-guided IC3; forward-backward proofs with prophecy (PLDI); scenario proofs
```

**Interactive proof in a decidable logic (2015 to 2017).** Ivy's PLDI 2016 paper set the template: when a check fails, "Ivy graphically displays a concrete counterexample to induction" and the user generalises it into a new conjunct; a restricted language "ensures that all verification conditions can be checked algorithmically" ([PLDI 2016](https://pldi16.sigplan.org/details/pldi-2016-papers/47/Ivy-Safety-Verification-by-Interactive-Generalization)). Padon and colleagues then showed that Paxos, Multi-Paxos, Vertical Paxos, Fast Paxos, Flexible Paxos and Stoppable Paxos can be modelled so every check is in EPR, with checks taking 1.0 to 4.7 seconds where unrestricted first-order checks timed out ([OOPSLA 2017](https://arxiv.org/pdf/1710.07191)). In parallel, Karbyshev, Bjørner, Itzhaky, Rinetzky and Shoham lifted IC3 to universal invariants ([JACM 2017](https://www.tau.ac.il/~sharonshoham/papers/jacm17.pdf)).

**Automation from model checking (2019 to 2022).** I4 ran a hardware model checker on a small instance and generalised the result ([SOSP 2019](https://web.eecs.umich.edu/~manosk/assets/papers/i4-sosp19.pdf)); fol-ic3 found each lemma as a *separator* between good and bad states ([PLDI 2020](https://pldi20.sigplan.org/details/pldi-2020-papers/58/First-Order-Quantified-Separators)); IC3PO read quantifiers off symmetry ([arXiv 2103.14831](https://arxiv.org/pdf/2103.14831)); P-FOL-IC3 scaled separation to Paxos-class invariants with alternations ([arXiv 2112.05304](https://arxiv.org/pdf/2112.05304)).

**Data-driven enumeration (2021 to 2024).** SWISS bet that real protocols have small invariants and searched exhaustively ([NSDI 2021](https://www.usenix.org/conference/nsdi21/presentation/hance)). DistAI simulated the protocol and kept candidate clauses true on every sample ([OSDI 2021](https://www.cs.columbia.edu/~nieh/pubs/osdi2021_distai.pdf)); DuoAI extended this to $\forall\exists$ ([OSDI 2022](https://www.cs.columbia.edu/~nieh/pubs/osdi2022_duoai.pdf)); flyvy computed the *strongest* invariant in a language with an abstract-interpretation fixpoint ([arXiv 2405.10308](https://arxiv.org/pdf/2405.10308)).

**Beyond decidable logic, and LLMs (2024 to 2026).** Kondo and Basilisk moved to Dafny and derived invariants from protocol structure rather than search ([Kondo, OSDI 2024](https://usenix.org/conference/osdi24/presentation/zhang-nuda); [Basilisk, OSDI 2025](https://www.usenix.org/conference/osdi25/presentation/zhang-tony)). Veil brought Ivy-style automation into Lean ([CAV 2025](https://ilyasergey.net/assets/pdf/papers/veil-cav25.pdf)). In 2026 LLMs became clause proposers inside IC3 ([IC3Syn](https://arxiv.org/pdf/2605.24619)).

---

## ***How It Works***

---

*One small protocol first, with its CTI, its invariant and a check of how instance size affects learning, then each family of tools, a table of what they ask from you, and the link back to compilers.*

### Running Example: A Lock Server

A server hands out one lock. Clients ask, the server replies with a grant message, the client holds the lock, then sends an unlock message back. In a mypyvy/Ivy-like syntax:

```text
sort client
mutable relation server_holds        # the server has the lock
mutable relation lock_msg(client)    # request in flight
mutable relation grant_msg(client)   # grant in flight
mutable relation holds(client)
mutable relation unlock_msg(client)

init server_holds & forall C. !lock_msg(C) & !grant_msg(C) & !holds(C) & !unlock_msg(C)

transition send_lock(c)   lock_msg(c) := true
transition recv_lock(c)   require lock_msg(c) & server_holds;
                          server_holds := false; lock_msg(c) := false; grant_msg(c) := true
transition recv_grant(c)  require grant_msg(c); grant_msg(c) := false; holds(c) := true
transition unlock(c)      require holds(c);  holds(c) := false;   unlock_msg(c) := true
transition recv_unlock(c) require unlock_msg(c); unlock_msg(c) := false; server_holds := true

safety forall C1, C2. holds(C1) & holds(C2) -> C1 = C2
```

**The safety property is not inductive.** A brute-force search for a CTI with two clients finds: server free, `holds(c0)`, `grant_msg(c1)`. Taking `recv_grant(c1)` gives two holders. The state is unreachable, but nothing in "at most one holder" says so.

**The invariant.** The lock is a token that sits in exactly one place: with the server, in one grant message, with one holder, or in one unlock message. Written as universal clauses over two client variables:

$$
\begin{aligned}
&\forall c_1, c_2.\ \neg(X(c_1) \land Y(c_2)) &&\text{for distinct } X, Y \in \{\mathit{grant}, \mathit{holds}, \mathit{unlock}\}\\
&\forall c_1, c_2.\ X(c_1) \land X(c_2) \Rightarrow c_1 = c_2 &&\text{for each } X \in \{\mathit{grant}, \mathit{holds}, \mathit{unlock}\}\\
&\forall c.\ \neg(\mathit{server\_holds} \land X(c)) &&\text{for each } X \in \{\mathit{grant}, \mathit{holds}, \mathit{unlock}\}
\end{aligned}
$$

*Read it as nine mutual-exclusion facts among the four places the token can be.* The cross clauses cover $c_1 = c_2$ too: a client never holds the lock while its own grant is still in flight. `lock_msg` appears nowhere, because requests do not carry the token. Every clause has the form $\forall^*.\ \neg(\text{cube})$, so every check is in EPR.

**Learning it from samples, DistAI-style.** I ran a small Python script (no SMT solver; it enumerates states exhaustively) that does what DistAI and I4 do in miniature: collect all reachable states of a finite instance, enumerate every clause $\forall c_1, c_2.\ \neg(L_1 \land L_2)$ (optionally "$\lor\ c_1 = c_2$") over the ten atoms, keep the ones true on every sample, drop those implied by a stronger survivor, and check the conjunction for inductiveness on *every* state of a bigger instance.

| Learned on | Reachable samples | Candidates kept | Inductive at a larger size? |
| --- | --- | --- | --- |
| 1 client | 6 | 45 | no, at 3 clients (8,192 states checked) |
| 2 clients | 28 | 21 | yes, at 4 clients (131,072 states checked) |
| 3 clients | 80 | 21 (same set) | yes, at 3 clients |

With one client, clauses like "two different clients never both have requests in flight" survive vacuously, because there are no two different clients; at three clients they are false, so the conjunction is not even an invariant. Two clients are enough for two-variable clauses, which is the intuition behind I4's iterative deepening on instance size and DistAI's sampling at several sizes. The 21 survivors are the nine clauses above written out once per variable naming (`grant(c1) ∧ holds(c2)` and `grant(c2) ∧ holds(c1)` both appear, as does the $c_1 = c_2$ instance); real tools quotient by that symmetry. A finite check like this one is evidence, not proof; the tools hand the final conjunction to an SMT solver over unbounded sorts.

### Interactive Generalization in Ivy

Ivy's loop is the manual version of the search:

```mermaid
flowchart LR
    A[Candidate invariant I] --> B{SMT check of the three conditions}
    B -- all valid --> P[Proved for every size]
    B -- step fails --> C[CTI: a small concrete state and step]
    C --> D[User picks the facts that make it bad]
    D --> E[Generalize: forall over the nodes involved, negate]
    E --> F{Bounded check: is the new clause true on reachable states?}
    F -- no, too strong --> D
    F -- yes --> A
```

The user looks at the CTI as a graph, picks the few relations that make it impossible (here, "`holds(c0)` and `grant_msg(c1)`"), and Ivy turns that sub-structure into a universal clause by negating it and quantifying over its elements. Before adding it, a bounded model check makes sure the clause does not exclude reachable states ([PLDI 2016](https://pldi16.sigplan.org/details/pldi-2016-papers/47/Ivy-Safety-Verification-by-Interactive-Generalization)). The automated tools below replace "the user picks the facts" with a search.

### Making Paxos Decidable

Paxos does not fit EPR as written. Its invariant says that if a value was proposed in round $r$, then for every lower round $r'$ there is a quorum whose members all either voted the same value or "left" round $r'$. The "left" part, "node $n$ has joined some round higher than $r$", is an existential inside a universal and creates a cycle between `node` and `round`. Padon and colleagues introduce **derived relations**: a new relation `left_round(n, r)` that the model updates explicitly whenever a node joins a higher round, plus a conjunct defining it. Using `left_round` instead of the existential breaks the cycle. Two derived relations (`left_round`, `joined_round`) and a rewrite of the max-vote computation put all six Paxos variants in EPR, and the paper calls Vertical, Fast and Stoppable Paxos's proofs the first mechanized ones ([OOPSLA 2017](https://arxiv.org/pdf/1710.07191)).

| Variant | EPR check, mean seconds | Unrestricted first-order, mean seconds (timeouts out of 10) |
| --- | --- | --- |
| Paxos | 1.0 | 278 (9) |
| Multi-Paxos | 1.2 | 229 (7) |
| Vertical Paxos | 2.2 | 274 (9) |
| Fast Paxos | 4.7 | 300 (10) |
| Flexible Paxos | 1.0 | 275 (9) |
| Stoppable Paxos | 3.8 | 300 (10) |

These models, written as `*-epr` files, became the shared benchmarks for every tool that followed.

### Property-Directed Search: PDR∀, fol-ic3 and P-FOL-IC3

IC3/PDR ([[Craig Interpolation in Synthesis and Verification]], [[Symbolic Model Checking]]) keeps frames $F_0 \supseteq F_1 \supseteq \dots$ of over-approximations of states reachable in $\le i$ steps, blocks bad states by learning clauses, and stops when two frames are equal. The question is how to turn a blocked *state* into a quantified *clause*.

- **PDR∀ (UPDR)** uses the state's **diagram**: an existential formula describing the state up to isomorphism (e.g. $\exists c_0 \ne c_1.\ \mathit{holds}(c_0) \land \mathit{grant}(c_1) \land \dots$). Its negation is a universal clause blocking every state that contains that pattern, "without the need for user-supplied abstraction predicates". If the abstract search finds a counterexample that is not real, it has shown that *no universal invariant* exists ([JACM 2017](https://www.tau.ac.il/~sharonshoham/papers/jacm17.pdf)).
- **fol-ic3** finds each new lemma as a **separator**: a quantified formula true on all known good states, false on the bad state, and consistent with implication pairs (if $s$ is in, its successor $t$ must be). Separation over a fixed prefix is solved by SAT ([PLDI 2020](https://pldi20.sigplan.org/details/pldi-2020-papers/58/First-Order-Quantified-Separators)).
- **P-FOL-IC3** makes separation scale: it searches all quantifier prefixes in parallel, in balanced groups, and restricts the quantifier-free body to **k-term pseudo-DNF**, where one cube is negated so that "(cube) → (cube)" shapes fit in $k = 2$. It uniquely solved multi-, fast- and stoppable-paxos-epr in its evaluation (medians 4,272 s for Multi-Paxos, over 18,000 s for Stoppable), but not Vertical Paxos ([arXiv 2112.05304](https://arxiv.org/pdf/2112.05304)). It runs in mypyvy, the Python framework many of these tools share.

### Small Instances: I4 and IC3PO

**I4** compiles the Ivy model to a finite instance (say 2 nodes and 4 epochs), runs the Averroes hardware model checker to get a finite inductive invariant, minimises it, universally quantifies each clause, and keeps only what Ivy accepts for the unbounded system, growing the instance if needed. It proved lock server, leader election, distributed lock, Chord, learning switch, database chain replication and two-phase commit, with Chord the slowest at about 10.5 minutes, but it "currently [does] not support inductive invariants that include existential quantifiers" and could not do Paxos ([SOSP 2019](https://web.eecs.umich.edu/~manosk/assets/papers/i4-sosp19.pdf)).

**IC3PO** uses symmetry twice. When IC3 learns a clause on a finite instance, it adds the clause's whole symmetric orbit at once. Then it reads quantifiers off how the clause uses a sort's constants: a clause mentioning only some of them becomes $\forall$, one mentioning all of them identically becomes $\exists$, a mix becomes $\forall\exists$. It reports solving all 29 safe protocols in its set, and on one toy consensus benchmark a "factorial reduction" in SMT queries compared with I4's 7,814 ([arXiv 2103.14831](https://arxiv.org/pdf/2103.14831)). Its cutoff check, deciding when the instance is big enough, is heuristic: "we still do not have a formal convergence proof" (same paper).

### Enumerate and Weaken: SWISS, DistAI, DuoAI, flyvy

These tools are [[Loop Invariants and Hoare Logic#Houdini: Guess Many, Keep the Survivors|Houdini]] at scale: guess many clauses, keep the ones that survive.

- **SWISS** "performs an exhaustive search within a given space of candidate invariants", pruning with counterexamples, on the bet that protocols have concise invariants. It solved 19 of its 28 benchmark rows, Paxos in 15,146 seconds (about 20 minutes with user-supplied template hints), and timed out on Multi-, Fast-, Stoppable- and Vertical Paxos ([NSDI 2021 paper](https://www.andrew.cmu.edu/user/bparno/papers/swiss.pdf)); DuoAI's rerun measured 16,665 seconds ([DuoAI](https://www.cs.columbia.edu/~nieh/pubs/osdi2022_duoai.pdf)).
- **DistAI** translates the Ivy model to Python, simulates random runs at several sizes, enumerates the strongest universal clauses true on all samples (as in the example above), then weakens failing ones by adding literals until Ivy's SMT check passes. It proved 13 of 14 protocols, "up to an order of magnitude faster than I4", all in under a minute, and is guaranteed to find an $\exists$-free invariant if one exists in its space. It failed on Paxos ([OSDI 2021](https://www.cs.columbia.edu/~nieh/pubs/osdi2021_distai.pdf)).
- **DuoAI** organises candidates in a **minimum implication graph**, a DAG whose edges go from each formula to the next-weaker ones, so enumeration and weakening walk it instead of re-checking everything. A top-down pass weakens; a bottom-up pass starts from a universal core and adds small sets of $\exists$-containing candidates; both run in parallel. It solved 26 of 27 protocols, Paxos in 60.4 s and Flexible Paxos in 78.7 s, and ran out of memory on Vertical Paxos, which no tool in its comparison solved ([OSDI 2022](https://www.cs.columbia.edu/~nieh/pubs/osdi2022_duoai.pdf)).
- **flyvy** asks a different question: what is the *strongest* inductive invariant expressible in a given language? It treats sets of formulas as an [[Abstract Interpretation|abstract domain]], weakens the set by each reachable state it meets, and computes the least fixpoint. A trie-like `LSet` structure finds the formulas a state violates without scanning. For paxos-epr the fixpoint has 1,438 $\forall^*\exists^*\forall^*$ formulas and took about 620 s; four harder Paxos variants timed out ([Frenkel, Chajed, Padon, Shoham, arXiv 2405.10308](https://arxiv.org/pdf/2405.10308)). It is written in Rust.

### Leaving Decidable Logic: Kondo and Basilisk

Staying in EPR forces modelling tricks like derived relations. The Dafny line accepts undecidable verification conditions and leans on the protocol's shape instead. **Kondo** sorted the invariants of Dafny protocol proofs into a taxonomy and generated the routine kinds (monotonicity, ownership, message-send facts), leaving inter-host "protocol invariants" to the developer ([OSDI 2024](https://usenix.org/conference/osdi24/presentation/zhang-nuda)).

**Basilisk** generates those too with **provenance invariants**: "if this local fact holds now but did not initially, some step that sets it must have run", and "a message in the network was sent by one of these steps". Chaining them across hosts gives facts like "a participant decided Commit only if the coordinator decided Commit". To know which steps can set which variables, **atomic sharding** statically computes each step's write footprint and groups variables always updated together. On 16 protocols (Paxos, Multi-Paxos, Flexible Paxos, two- and three-phase commit, Raft leader election and more) it needed no user-written invariants, against Kondo's 49 across 10 protocols, and provenance hints in only 6 of 64 host-provenance invariants. Generation takes under 2 seconds and Dafny checks each proof in 5.0 to 61.5 seconds ([Basilisk paper](https://www.andrew.cmu.edu/user/bparno/papers/basilisk.pdf)). It covers crash-fault safety only; liveness and Byzantine faults are out of scope, and it is "not guaranteed to be complete".

### TLA+ Tools and LLM Proposers

Industrial specs are often in TLA+, which Ivy-family tools cannot read.

- **endive** generates candidate predicates from a grammar, filters them with the TLC model checker on a finite instance, and builds an invariant from those that rule out sampled CTIs; TLAPS can check the result ([Schultz, Dardik, Tripakis, FMCAD 2022](https://arxiv.org/pdf/2205.06360)).
- **Inductive proof slicing** (tool: Scimitar) organises the proof as an **inductive proof graph**: lemma nodes, and action nodes recording which lemmas each action needs. Synthesis runs locally at each node over only the variables that action touches, and a failed node shows the user exactly where help is needed. It proved ElectionSafety for a 583-line asynchronous Raft spec in about 3.75 hours, where endive timed out on its three largest benchmarks ([Schultz, Ashton, Howard, Tripakis, arXiv 2404.18048](https://arxiv.org/html/2404.18048v1)).
- **IC3Syn** keeps the IC3 controller symbolic (Apalache answers frame queries) and asks an LLM only for blocking clauses at predecessor-free bad states. TLC screens batches of LLM candidates against reachable states, and a clause enters a frame only if $\mathit{Init} \Rightarrow c$ and $F \land c \land T \Rightarrow c'$ check. With Claude Opus 4.6 it solved all 29 benchmarks (Endive solved 24 of 28, IC3PO 26 of 29, SWISS 17 of 29, a direct LLM with no IC3 23 of 29). Its IC3 checks are on finite instances, so the authors proved each final invariant for unbounded instances in TLAPS, mostly with LLM agents ([Cao et al., arXiv, May 2026](https://arxiv.org/pdf/2605.24619)).
- **Likely invariants from traces** (FMCAD 2025) has an LLM propose predicates or whole invariants for Promela models, refined against runtime traces and optionally Spin ([Xia et al.](https://repositum.tuwien.at/bitstream/20.500.12708/219559/1/Xia-2025-Guiding%20Likely%20Invariant%20Synthesis%20on%20Distributed%20Systems%20with%20L...-vor.pdf)). These are *likely* invariants, not checked inductive ones.

The pattern in every sound LLM pipeline is the same as in [[Loop Invariants and Hoare Logic#LLMs as Invariant Proposers|LLMs for loop invariants]]: the model proposes, a solver or proof checker disposes.

### What Each Tool Needs From You

| Tool | Input | User effort | Quantifiers found | Guarantee on failure |
| --- | --- | --- | --- | --- |
| Ivy (interactive) | Ivy model in decidable fragment | choose facts in each CTI | any you write | none; you stop |
| PDR∀ | EPR model | none | $\forall$ | can prove no universal invariant exists |
| I4 | Ivy model, starting instance size | sometimes one manual concretization | $\forall$ | none |
| IC3PO | Ivy/VMT model | none | $\forall$, $\exists$, $\forall\exists$ | none (heuristic cutoff) |
| DistAI | Ivy model | none (bounds on clause size) | $\forall$ | complete for its $\forall$ space |
| DuoAI | Ivy model | none | $\forall$, $\forall\exists$ | complete for its space (top-down) |
| P-FOL-IC3 | mypyvy model | none | up to $\forall\exists\forall$ | none |
| flyvy | mypyvy-style model, a language | choose the language | as the language allows | computes the strongest invariant in it |
| Basilisk | Dafny protocol, steps split if conditional | rare provenance hints | whatever Dafny accepts | not complete; add clauses by hand |
| IC3Syn | TLA+ spec | TLAPS proof for unbounded case | from LLM clauses | finite-instance check only until TLAPS |

### Why a Compiler Person Should Care

- **It is loop-invariant inference with a different loop.** The checks are [[Loop Invariants and Hoare Logic|verification conditions]], the search families are the ones used for loops (Houdini, ICE-style learning from examples, PDR over Horn clauses), and flyvy is literally an [[Abstract Interpretation|abstract interpreter]] whose domain is sets of formulas.
- **Separators are synthesis.** fol-ic3's "find a formula consistent with positive, negative and implication examples" is the CEGIS shape of [[Program Synthesis]], solved with SAT; its failure cores are the [[Minimal Unsatisfiable Subsets and Correction Sets|MUS]] machinery.
- **Decidable fragments are a language-design choice.** Ivy's stratification rule is a type-level restriction on the modelling language that makes every verification condition decidable, the same trade [[Dependent and Refinement Types|refinement types]] make with decidable predicate languages.
- **Basilisk is a static analysis.** Atomic sharding is a write-set (mod/ref) analysis over Dafny step functions, in the family of [[Dataflow Analysis]] and [[Pointer and Alias Analysis|mod/ref]] summaries. A footprint that is too small makes it unsound, the same rule as for compiler side-effect summaries.

---

## ***Where It Is Now***

---

*As of December 2026: Basilisk set the bar for automation outside decidable logic, LLMs have entered as clause proposers checked by solvers, and new proof shapes try to make invariants simpler rather than find bigger ones faster.*

- **Basilisk (OSDI 2025, best paper).** Zero user-written invariants on 16 crash-fault protocols in Dafny; the USENIX page marks it "Awarded Best Paper" ([USENIX](https://www.usenix.org/conference/osdi25/presentation/zhang-tony)).
- **Veil (CAV 2025, updates through 2026).** A Lean 4 framework with an imperative protocol language, a VC generator proven sound in Lean, SMT checks via cvc5 or Z3, and interactive Lean proofs when automation fails. On 16 case studies it verified all, where Ivy timed out on two, and 14 of 16 in under 15 seconds. The CAV paper listed invariant inference as future work ([Pîrlea et al.](https://ilyasergey.net/assets/pdf/papers/veil-cav25.pdf)); a February 2026 post describes Veil as combining "TLA+-style model checking with formal proofs" and says it "enables AI-powered invariant inference", without details ([Sergey, Feb 2026](https://ilyasergey.net/news/2026-02-09-post/)). Veil did not yet support liveness as of March 2026 ([SoK, Aug 2026](https://arxiv.org/pdf/2608.21935)); a December 2026 paper adds a temporal proof mode to Veil ([arXiv 2612.22330](https://arxiv.org/abs/2612.22330); see [[Liveness Proofs for Distributed Protocols]]). See [[AI-Assisted Protocol Design]] for how it is used with LLMs.
- **IC3Syn (May 2026).** LLM-proposed blocking clauses inside IC3 over TLA+, 29 of 29 benchmarks including MongoDB's logless dynamic Raft reconfiguration, with TLAPS proofs for unbounded instances ([arXiv 2605.24619](https://arxiv.org/pdf/2605.24619)).
- **Simpler proofs instead of bigger invariants (PLDI 2026).** Frenkel, McMillan, Padon and Shoham combine forward induction, backward induction on the reversed system and prophecy witnesses. Each step uses simpler predicates: forward-backward steps made the predicates clausal in most examples, and prophecy removed existential quantification from round-value Paxos variants and from an EPR model of Raft. The proofs are checked in mypyvy with Z3, each reported check under 4 seconds ([PACMPL 10, PLDI 2026](https://arxiv.org/pdf/2604.15266)). The authors caution that "there is no guarantee that similar simplifications will occur in other protocols."
- **Scenario proofs (October 2026 preprint).** Ang, Pîrlea and Mathur propose proving safety over designer-written "scenarios", regex-like descriptions of representative executions, plus a coverage check; classical inductive invariants are the special case of the most permissive scenario. Case studies (ring leader election, Paxos, two-phase commit, a lock, a multi-signature protocol) are hand-written, with no tool numbers yet ([arXiv 2610.15408](https://arxiv.org/pdf/2610.15408)).
- **Unsolved yardstick.** Vertical Paxos defeated both DuoAI (out of memory) and P-FOL-IC3 in their papers, and flyvy timed out on it; I found no 2026 paper claiming a fully automatic Vertical Paxos invariant in an Ivy-family tool.
- **Practice.** A 2026 survey of consensus verification describes deductive proofs as "highly labor-intensive" and finds only about 30% of surveyed works address liveness ([SoK](https://arxiv.org/pdf/2608.21935)). Industrial teams still mostly model check small instances ([[Formal Methods in Practice]]).

---

## ***Trade-offs & Open Problems***

---

*Every tool trades expressiveness of the invariant language against search cost and decidability of checks, and none of them closes the gap between the model and the running code.*

- **Decidability vs. modelling effort.** EPR gives fast, terminating checks and readable CTIs, but Paxos needs derived relations to get there. Dafny (Basilisk) and Lean (Veil) accept natural models at the price of solver timeouts or manual proof.
- **Expressiveness vs. search space.** Each added quantifier, literal or alternation multiplies the candidates. DistAI is fast and complete for $\forall$ but cannot do Paxos; DuoAI and P-FOL-IC3 reach $\forall\exists$ at more cost; Vertical Paxos remains out of reach of the automatic Ivy-family tools above.
- **Small-instance overfitting.** Learning from too small an instance yields clauses that are vacuously true, as the 1-client run above shows; I4 and IC3PO grow the instance, but IC3PO's cutoff has no convergence proof.
- **No invariant found means nothing.** Only PDR∀ can certify that no invariant of a class exists; most tools just time out.
- **Liveness.** Almost all of this is safety. Liveness needs ranking arguments or fairness and is largely manual; see [[Liveness Proofs for Distributed Protocols]] for liveness-to-safety in Ivy, LVR's ranking synthesis and implicit rankings, and [[Termination Analysis and Transition Invariants]] (planned).
- **Byzantine and dynamic membership.** Basilisk is crash-fault only; threshold-automata methods in [[Parameterized Verification and Counter Abstraction]] cover Byzantine counting but not arbitrary data. Reconfiguration protocols are a common failure case (see [[Reconfiguration]]).
- **Model vs. code.** All of these prove a model. Linking it to the implementation needs refinement proofs (IronFleet-style in Dafny), trace checking, or [[Deterministic Simulation Testing]].
- **LLM pipelines.** Soundness rests on the final checker. Pipelines that check only finite instances (IC3Syn before its TLAPS step, likely-invariant work) produce candidates, not proofs.
- **Readability.** A 1,438-formula strongest invariant is correct and useless to a human. Inductive proof graphs, forward-backward proofs and scenarios all aim at proofs people can maintain.

---

## ***Resources***

---

*Primary papers for each tool, in the order the note uses them.*

**Foundations and decidable modelling**
- Padon, McMillan, Panda, Sagiv, Shoham, [Ivy: Safety Verification by Interactive Generalization](https://pldi16.sigplan.org/details/pldi-2016-papers/47/Ivy-Safety-Verification-by-Interactive-Generalization), PLDI 2016.
- Padon, Immerman, Shoham, Karbyshev, Sagiv, [Decidability of Inferring Inductive Invariants](https://www.wisdom.weizmann.ac.il/~padon/Decidability_of_Inferring_Inductive_Invariants_POPL16.pdf), POPL 2016.
- Padon, Losa, Sagiv, Shoham, [Paxos Made EPR: Decidable Reasoning about Distributed Protocols](https://arxiv.org/pdf/1710.07191), OOPSLA 2017.

**Property-directed and small-instance search**
- Karbyshev, Bjørner, Itzhaky, Rinetzky, Shoham, [Property-Directed Inference of Universal Invariants or Proving Their Absence](https://www.tau.ac.il/~sharonshoham/papers/jacm17.pdf), JACM 2017 (CAV 2015).
- Ma, Goel, Jeannin, Kapritsos, Kasikci, Sakallah, [I4: Incremental Inference of Inductive Invariants for Verification of Distributed Protocols](https://web.eecs.umich.edu/~manosk/assets/papers/i4-sosp19.pdf), SOSP 2019.
- Koenig, Padon, Immerman, Aiken, [First-Order Quantified Separators](https://pldi20.sigplan.org/details/pldi-2020-papers/58/First-Order-Quantified-Separators), PLDI 2020.
- Goel, Sakallah, [On Symmetry and Quantification: A New Approach to Verify Distributed Protocols](https://arxiv.org/pdf/2103.14831) (IC3PO), NFM 2021.
- Koenig, Padon, Shoham, Aiken, [Inferring Invariants with Quantifier Alternations: Taming the Search Space Explosion](https://arxiv.org/pdf/2112.05304) (P-FOL-IC3).

**Enumeration**
- Hance, Heule, Martins, Parno, [Finding Invariants of Distributed Systems: It's a Small (Enough) World After All](https://www.usenix.org/conference/nsdi21/presentation/hance) (SWISS), NSDI 2021.
- Yao, Tao, Gu, Nieh, Jana, Ryan, [DistAI: Data-Driven Automated Invariant Learning for Distributed Protocols](https://www.cs.columbia.edu/~nieh/pubs/osdi2021_distai.pdf), OSDI 2021.
- Yao, Tao, Gu, Nieh, [DuoAI: Fast, Automated Inference of Inductive Invariants for Verifying Distributed Protocols](https://www.cs.columbia.edu/~nieh/pubs/osdi2022_duoai.pdf), OSDI 2022.
- Frenkel, Chajed, Padon, Shoham, [Efficient Implementation of an Abstract Domain of Quantified First-Order Formulas](https://arxiv.org/pdf/2405.10308) (flyvy), 2024.

**Beyond decidable logic, TLA+ and LLMs**
- Zhang, Hance, Kapritsos, Chajed, Parno, [Inductive Invariants That Spark Joy](https://usenix.org/conference/osdi24/presentation/zhang-nuda) (Kondo), OSDI 2024.
- Zhang, Singh, Chajed, Kapritsos, Parno, [Basilisk: Using Provenance Invariants to Automate Proofs of Undecidable Protocols](https://www.andrew.cmu.edu/user/bparno/papers/basilisk.pdf), OSDI 2025 ([USENIX page](https://www.usenix.org/conference/osdi25/presentation/zhang-tony)).
- Pîrlea, Gladshtein, Kinsbruner, Zhao, Sergey, [Veil](https://ilyasergey.net/assets/pdf/papers/veil-cav25.pdf), CAV 2025; [Feb 2026 update](https://ilyasergey.net/news/2026-02-09-post/).
- Schultz, Dardik, Tripakis, [Plain and Simple Inductive Invariant Inference for Distributed Protocols in TLA+](https://arxiv.org/pdf/2205.06360) (endive), FMCAD 2022.
- Schultz, Ashton, Howard, Tripakis, [Scalable, Interpretable Distributed Protocol Verification by Inductive Proof Slicing](https://arxiv.org/html/2404.18048v1).
- Cao, Wu, Yao, Wei, Chen, Ma, [Synthesizing Inductive Invariants for Distributed Protocols via IC3 and Large Language Models](https://arxiv.org/pdf/2605.24619), May 2026.
- Xia, Pingle, Sur, Ravi, Raghothaman, Deshmukh, [Guiding Likely Invariant Synthesis on Distributed Systems with Large Language Models](https://repositum.tuwien.at/bitstream/20.500.12708/219559/1/Xia-2025-Guiding%20Likely%20Invariant%20Synthesis%20on%20Distributed%20Systems%20with%20L...-vor.pdf), FMCAD 2025.

**New proof shapes and surveys**
- Frenkel, McMillan, Padon, Shoham, [Simplifying Safety Proofs with Forward-Backward Reasoning and Prophecy](https://arxiv.org/pdf/2604.15266), PLDI 2026.
- Ang, Pîrlea, Mathur, [Scenario Proofs for Verification of Distributed Protocols](https://arxiv.org/pdf/2610.15408), 2026.
- Bondarev, Ziborov, Yanovich, [Systematization of Knowledge: Formal Verification of Consensus Protocols](https://arxiv.org/pdf/2608.21935), August 2026.

---

## ***Related Notes***

---

*The single-program versions of the same idea, the model-checking engines the search borrows, and the distributed-systems notes whose protocols are the benchmarks.*

- [[SMT Quantifier Instantiation and Triggers]]: how Z3 instantiates quantifiers outside EPR, and why it can diverge there.
- [[Effectively Propositional Logic and Decidable Fragments]]: the logic behind Ivy's checks, the quantifier alternation graph, how Z3 and cvc5 instantiate quantifiers, and what happens outside the fragment.
- [[Parameterized Verification and Counter Abstraction]]: decision procedures for "every $n$", and the short version of this note's deductive route.
- [[Loop Invariants and Hoare Logic]]: inductive invariants for loops, Houdini, ICE learning, PDR over Horn clauses and LLM proposers.
- [[Craig Interpolation in Synthesis and Verification]] and [[Symbolic Model Checking]]: IC3/PDR and the frame machinery that PDR∀, P-FOL-IC3, I4 and IC3Syn lift to quantifiers.
- [[Abstract Interpretation]]: the fixpoint view that flyvy implements directly.
- [[Program Synthesis]]: separators and CEGIS-style example-driven search.
- [[Minimal Unsatisfiable Subsets and Correction Sets]]: cores that shrink CTIs and invariants.
- [[Symmetry Reduction]] (planned): the orbit idea IC3PO uses to read off quantifiers.
- [[Population Protocols and Chemical Reaction Networks]] (planned): another protocol class where invariants prove "for every population size".
- [[Liveness Proofs for Distributed Protocols]]: the liveness side this note mostly leaves out: liveness to safety in first-order logic, ranking functions, fairness and partial synchrony.
- [[Termination Analysis and Transition Invariants]] (planned): ranking arguments for termination, the sequential core of liveness.
- [[Formal Methods in Practice]]: TLA+, P and small-model checking in industry, the baseline these tools try to go beyond.
- [[AI-Assisted Protocol Design]]: LLM workflows around Veil and protocol proofs.
- [[Paxos]], [[Raft]], [[Reconfiguration]] and [[Byzantine Fault Tolerance]]: the protocols in the benchmark sets.
- [[Deterministic Simulation Testing]]: checking the implementation that the proved model describes.
