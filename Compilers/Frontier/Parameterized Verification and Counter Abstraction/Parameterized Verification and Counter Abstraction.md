---
tags:
  - compilers
  - frontier
  - verification
  - model-checking
  - parameterized-verification
  - counter-abstraction
  - cutoffs
  - threshold-automata
  - concurrency
  - distributed-algorithms
status: complete
sources:
  - https://lics.siglog.org/1987/SistlaGerman-ReasoningwithManyPr.html
  - https://projects.csail.mit.edu/jacm/References/germans1992:675.html
  - https://www.dare.uva.nl/id/90971eaa-11c1-4617-aa4d-d5b13f82ce4d
  - https://www.cs.utexas.edu/ftp/techreports/tr00-03.pdf
  - https://www.wisdom.weizmann.ac.il/~verify/publications/2002/PXZ02.html
  - https://arxiv.org/pdf/1505.03273
  - https://arxiv.org/pdf/1405.1841
  - https://www.springerprofessional.de/doi/10.1007/978-3-642-14295-6_55
  - https://ora.ox.ac.uk/objects/uuid:1d16b4b5-524a-40db-b7bf-062374f8679c/files/rdj52w503s
  - https://arxiv.org/pdf/1303.2201
  - https://user.it.uu.se/~parosha/tutorials/view-tutorial
  - https://arxiv.org/pdf/1204.0131
  - https://cubicle.lmf.cnrs.fr/
  - https://pldi16.sigplan.org/details/pldi-2016-papers/47/Ivy-Safety-Verification-by-Interactive-Generalization
  - https://www.usenix.org/conference/osdi22/presentation/yao
  - https://www.usenix.org/conference/osdi25/presentation/zhang-tony
  - https://arxiv.org/abs/2011.14789
  - https://arxiv.org/abs/1608.05327
  - https://arxiv.org/abs/2007.06248
  - https://arxiv.org/pdf/1703.04367
  - https://arxiv.org/html/2605.06118
  - https://arxiv.org/html/2606.27867
  - https://arxiv.org/abs/2408.05954
  - https://arxiv.org/pdf/2606.27172
  - https://arxiv.org/pdf/2611.18175
  - https://arxiv.org/abs/2502.15391
  - https://arxiv.org/html/2608.21935v1
  - https://finkbeiner.groups.cispa.de/publications/BJKKRVW15.html
created: 2026-12-19
updated: 2026-12-25
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Templates, Instances and the Parameterized Question|Templates, Instances and the Parameterized Question]]
    - [[#Why the General Question Is Undecidable|Why the General Question Is Undecidable]]
    - [[#Cutoffs|Cutoffs]]
    - [[#Counter Abstraction: Exact and Truncated|Counter Abstraction: Exact and Truncated]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Running Example: A Lock for Any Number of Threads|Running Example: A Lock for Any Number of Threads]]
    - [[#The Communication Primitive Sets the Price|The Communication Primitive Sets the Price]]
    - [[#Cutoffs in Practice: Static, Dynamic and View-Based|Cutoffs in Practice: Static, Dynamic and View-Based]]
    - [[#Threshold Automata for Fault-Tolerant Algorithms|Threshold Automata for Fault-Tolerant Algorithms]]
    - [[#Real Code: BFC for Multithreaded C and Soter for Erlang|Real Code: BFC for Multithreaded C and Soter for Erlang]]
    - [[#The Deductive Route: Quantified Invariants|The Deductive Route: Quantified Invariants]]
    - [[#Why a Compiler Person Should Care|Why a Compiler Person Should Care]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Parameterized verification proves a property of a system made of $n$ identical processes for every $n$ at once, not just for the three or five a model checker can enumerate. The two workhorse ideas are cutoffs (a small instance that provably stands for all larger ones) and counter abstraction (forget who is who and count how many processes sit in each local state).*

- **The question.** Given a process template $P$, does $P^{(n)}$, the parallel composition of $n$ copies, satisfy a property $\varphi$ for **all** $n$? In general this is undecidable, as Apt and Kozen's three-page 1986 note on the "limits for automatic verification" showed ([Apt's retrospective](https://www.dare.uva.nl/id/90971eaa-11c1-4617-aa4d-d5b13f82ce4d)).
- **What makes it decidable** is mostly the way processes talk. With rendez-vous and no leader, coverability is in PTIME; with a leader it is EXPSPACE-complete; with broadcast it is decidable but not primitive recursive ([Esparza, STACS 2014 survey](https://arxiv.org/pdf/1405.1841)).
- **Cutoffs.** For guarded protocols, a system with about $|B| + k + 1$ copies (template size plus the number of processes the property names) behaves like every larger one, so a finite model checker suffices ([Außerlechner, Jacobs, Khalimov](https://arxiv.org/pdf/1505.03273), refining [Emerson and Kahlon 2000](https://www.cs.utexas.edu/ftp/techreports/tr00-03.pdf)).
- **Counter abstraction.** Count processes per local state. Exact counts give a [[Vector Addition Systems and Coverability|vector addition system]] and a [[Well-Structured Transition Systems|well-structured]] coverability problem; truncated counts $\{0, 1, \infty\}$ give a finite system that a plain model checker can handle, with extra fairness needed for liveness ([Pnueli, Xu, Zuck, CAV 2002](https://www.wisdom.weizmann.ac.il/~verify/publications/2002/PXZ02.html)).
- **Threshold automata** model Byzantine and crash-tolerant algorithms whose steps wait for "at least $t+1$ messages" under $n > 3t$. Because message counters only grow, reachability is NP-complete ([Balasubramanian, Esparza, Lazić](https://arxiv.org/abs/2007.06248)) and SMT-based checkers verify reliable broadcast, consensus variants and one round of Tendermint for every $n$ ([Konnov et al., LMCS 2023](https://arxiv.org/abs/2011.14789)).
- **Real code.** BFC proves multithreaded C (via predicate abstraction to Boolean programs) for unboundedly many threads ([Kaiser's thesis](https://ora.ox.ac.uk/objects/uuid:1d16b4b5-524a-40db-b7bf-062374f8679c/files/rdj52w503s)); Soter does the same for Erlang modules ([D'Osualdo, Kochems, Ong](https://arxiv.org/pdf/1303.2201)).
- **As of December 2026** the old Byzantine Model Checker is unmaintained and TACO, a Rust toolsuite, replaces it ([TACO](https://arxiv.org/html/2605.06118)); new work reduces round-based algorithms such as Ben-Or, Bracha and Raft leader election to finite-counter systems that nuXmv's IC3 proves in seconds ([Bertrand, Ghorpade, Rubin](https://arxiv.org/html/2606.27867)).

---

## ***The Problem***

---

*Protocols, runtimes and thread libraries are written for "any number" of participants, but model checkers explore one fixed number. A proof for four threads says nothing certain about five, and fault-tolerant algorithms are deployed at hundreds of nodes.*

A model checker such as TLC, SPIN or [[Symbolic Model Checking|a symbolic checker]] explores the states of one concrete configuration. That is why design specs check three or five replicas: the state count grows exponentially with the number of nodes (see [[Formal Methods in Practice]]). [[Partial Order Reduction]] and [[Symmetry Reduction]] (planned) push the limit up, but they still need a number.

Many systems have no fixed number:

| System | The parameter | A property that must hold for every value |
| --- | --- | --- |
| A mutex in a language runtime | threads that call `lock()` | at most one thread in the critical section |
| An Erlang server that spawns a worker per request | live processes and messages | no mailbox grows without bound |
| Byzantine reliable broadcast | $n$ processes, $t$ tolerated faults, $f$ actual faults, with $n > 3t$ | if no correct process sends, no correct process accepts |
| A cache-coherence protocol | caches | at most one cache holds a line exclusively |
| A population protocol computing majority | agents | every input gets the right answer |

The authors of the threshold-automata survey make the point bluntly: these algorithms were designed for about ten processes and now run at hundreds or thousands, so they must be verified for all parameter values ([Konnov, Lazić, Stoilkovska, Widder](https://arxiv.org/abs/2011.14789)). Finding a bug at $n = 4$ is useful; proving absence of bugs needs a statement about every $n$.

---

## ***Foundations***

---

*Four ideas: the template-and-instance model, why the general problem has no algorithm, what a cutoff is, and the two flavours of counter abstraction.*

### Templates, Instances and the Parameterized Question

A **template** $P$ is a finite-state process with local states $Q$. The **instance** $P^{(n)}$ runs $n$ copies, interleaved, plus whatever shared state they communicate through (a global variable, a lock, a broadcast channel, a message pool). Some settings add one distinguished **controller** or **leader** next to the $n$ identical **users** or **contributors**; Sistla and German's LICS 1987 paper already treated both cases, giving a polynomial procedure for identical processes and a doubly exponential one for one controller plus many users ([LICS 1987 abstract](https://lics.siglog.org/1987/SistlaGerman-ReasoningwithManyPr.html); journal version [JACM 39(3), 1992](https://projects.csail.mit.edu/jacm/References/germans1992:675.html)).

Properties are **indexed**: they quantify over process identities, for example

$$
\forall i \neq j.\ \mathbf{G}\, \neg(\mathit{crit}_i \wedge \mathit{crit}_j).
$$

In words: for any two distinct processes, they are never in the critical section together. Because the processes are identical, it is enough to check the formula for $i = 1, j = 2$; symmetry covers the rest ([Emerson and Kahlon](https://www.cs.utexas.edu/ftp/techreports/tr00-03.pdf) use indexed CTL\*\X, which drops the "next" operator so that steps by other processes are invisible).

The **parameterized model checking problem** (PMCP) is: given $P$ and $\varphi$, is $P^{(n)} \models \varphi$ for every $n \ge 1$?

### Why the General Question Is Undecidable

With unboundedly many finite-state processes and a rich enough way to talk, the processes can lay out a tape: process $k$ stores cell $k$, and neighbour-to-neighbour messages simulate a Turing machine head. So PMCP cannot be decided in general. Apt and Kozen's 1986 note in *Information Processing Letters* is the classic statement; Apt later called it his most-cited paper per page ([Apt, 2012](https://www.dare.uva.nl/id/90971eaa-11c1-4617-aa4d-d5b13f82ce4d)). The same pattern recurs in 2026 papers: shared counters with zero tests simulate a two-counter Minsky machine ([Roupin](https://arxiv.org/pdf/2611.18175)), and asynchronous round-based algorithms are undecidable even for simple specifications ([Bertrand, Ghorpade, Rubin](https://arxiv.org/html/2606.27867)).

The field therefore works in two directions: find **decidable classes** (restricted communication, restricted topologies, restricted properties) and build **sound but incomplete methods** for the rest. The monograph *Decidability of Parameterized Verification* by Bloem, Jacobs, Khalimov, Konnov, Rubin, Veith and Widder (Morgan & Claypool, 2015) catalogues the decidable classes ([record](https://finkbeiner.groups.cispa.de/publications/BJKKRVW15.html)).

### Cutoffs

A number $c$ is a **cutoff** for a class of systems and properties if, for every $n \ge c$,

$$
P^{(n)} \models \varphi \iff P^{(c)} \models \varphi .
$$

In words: once you have checked $c$ copies, every larger instance gives the same answer, so checking $1, \dots, c$ settles all $n$. A cutoff is **tight** if no smaller number works. Außerlechner, Jacobs and Khalimov insist on this two-sided definition because Emerson and Kahlon's original one could call a value a cutoff even when it was below the tight cutoff ([arXiv 1505.03273](https://arxiv.org/pdf/1505.03273)).

Cutoffs turn an infinite family into a finite check that any model checker can run. They exist only for restricted classes, and when they exist they are often small but not trivially small: they grow with the template size.

### Counter Abstraction: Exact and Truncated

Identical processes are interchangeable, so a configuration of $P^{(n)}$ can be described by how many processes are in each local state, a vector $\kappa \in \mathbb{N}^{Q}$ with $\sum_q \kappa[q] = n$. A step by one process from $q$ to $q'$ is $\kappa[q] \mathrel{-}= 1,\ \kappa[q'] \mathrel{+}= 1$.

- **Exact counter abstraction** keeps the full counts. It loses nothing about the reachable *multisets* and it handles all $n$ at once, because the initial set "any number of processes in the initial state" is one upward-closed set. The result is a [[Vector Addition Systems and Coverability|VASS]] (for lock or rendez-vous communication) or a richer [[Well-Structured Transition Systems|well-structured system]] (for broadcast), and mutual exclusion becomes "is $\kappa[\mathit{crit}] \ge 2$ coverable?". Kaiser calls this "counterising" the state space ([thesis](https://ora.ox.ac.uk/objects/uuid:1d16b4b5-524a-40db-b7bf-062374f8679c/files/rdj52w503s)).
- **Truncated counter abstraction** keeps each count only up to a bound: Pnueli, Xu and Zuck's $(0,1,\infty)$ version records whether zero, one, or two-or-more processes sit in each state. The abstract system is finite (at most $3^{|Q|}$ count vectors), so an ordinary model checker can explore it ([CAV 2002](https://www.wisdom.weizmann.ac.il/~verify/publications/2002/PXZ02.html)). It over-approximates: "many minus one" may be one or many.

Both forget **identities and positions**. If the protocol depends on processes' order in a ring or an array (Szymanski's or Burns' mutual exclusion, priority by index), plain counting loses that information and needs extra auxiliary variables or a refined representation such as Rezine's ordered counter abstraction ([arXiv 1204.0131](https://arxiv.org/pdf/1204.0131)).

---

## ***How We Got Here***

---

*From a three-page undecidability note to SMT-based checkers for Byzantine consensus: decidable classes and cutoffs first, abstraction for real software next, and threshold automata for fault-tolerant distributed algorithms last.*

```mermaid
timeline
    title Parameterized verification
    1986 : Apt and Kozen, the general problem is undecidable
    1987-1992 : Sistla and German, one controller plus many identical users
    1995-2000 : Emerson and Namjoshi on token rings; Emerson and Kahlon, cutoffs for guarded protocols
    1999 : Esparza, Finkel, Mayr, broadcast protocols are well-structured
    2002 : Pnueli, Xu, Zuck, (0,1,∞)-counter abstraction with fairness for liveness
    2010-2013 : Dynamic cutoff detection, BFC and Soter, Cubicle, view abstraction
    2014-2017 : Esparza's crowd survey; threshold automata and ByMC; short counterexamples (POPL 2017); Peregrine
    2015-2016 : Bloem et al. decidability monograph; tight cutoffs; Ivy
    2020-2023 : Threshold-automata reachability NP-complete; DuoAI; LMCS survey of ByMC
    2025-2026 : Basilisk (OSDI 2025); TACO; round-based algorithms via finite-counter systems; tree topologies
```

**Decidable classes (1986 to 2000).** After Apt and Kozen, Sistla and German gave decision procedures for systems of identical CCS processes and for one controller with many users ([LICS 1987](https://lics.siglog.org/1987/SistlaGerman-ReasoningwithManyPr.html)). Emerson and Namjoshi reduced token rings of any size to rings up to a small cutoff (POPL 1995), and Emerson and Kahlon did the same for asynchronous systems whose transitions are guarded by "some other process is in state $q$" (disjunctive) or "no other process is in state $q$" (conjunctive) ([UT Austin report, 2000](https://www.cs.utexas.edu/ftp/techreports/tr00-03.pdf)). Esparza, Finkel and Mayr showed broadcast protocols decidable for safety by viewing them as well-structured systems ([[Well-Structured Transition Systems]]).

**Abstraction for liveness and for software (2002 to 2013).** Pnueli, Xu and Zuck's counter abstraction made liveness work by deriving sound fairness conditions for the abstract system, and handled Szymanski's mutual exclusion and, by counting processes satisfying chosen assertions, the Bakery algorithm ([CAV 2002](https://www.wisdom.weizmann.ac.il/~verify/publications/2002/PXZ02.html)). Kaiser, Kroening and Wahl then connected the theory to C: predicate abstraction gives Boolean programs, counting threads gives a monotone system, and coverability or a detected cutoff answers the question ([CAV 2010](https://www.springerprofessional.de/doi/10.1007/978-3-642-14295-6_55)). D'Osualdo, Kochems and Ong built Soter for Erlang on top of their tool BFC ([arXiv 1303.2201](https://arxiv.org/pdf/1303.2201)).

**Fault-tolerant distributed algorithms (2014 onward).** Konnov, Veith, Widder and colleagues introduced threshold automata and the Byzantine Model Checker (ByMC), proved that counterexamples have length independent of the parameters ([POPL 2017](https://arxiv.org/abs/1608.05327)), and summarised a decade of the line in a 2023 survey ([LMCS](https://arxiv.org/abs/2011.14789)). Balasubramanian, Esparza and Lazić pinned reachability at NP-complete ([arXiv 2007.06248](https://arxiv.org/abs/2007.06248)).

**Invariants instead of algorithms (2016 onward).** In parallel, systems researchers stopped looking for decision procedures and searched for universally quantified inductive invariants: Ivy (PLDI 2016), DuoAI (OSDI 2022) and Basilisk (OSDI 2025), covered below.

---

## ***How It Works***

---

*A worked counter-abstraction proof first, then the map of what is decidable, cutoff methods, threshold automata in detail, the tools that reach real C and Erlang, and the invariant-inference route that distributed-systems researchers prefer.*

### Running Example: A Lock for Any Number of Threads

Each thread runs this template; `lock` is one shared bit, and acquiring it is atomic.

```c
// template P, run by n threads
while (true) {
  /* I: idle */   ;                      // I -> W
  /* W: wait */   atomic { await lock == 0; lock = 1; }   // W -> C
  /* C: crit */   lock = 0;              // C -> I
}
```

**Exact counter system.** A configuration is $(\kappa_I, \kappa_W, \kappa_C, \mathit{lock})$, starting from $(n, 0, 0, 0)$ for any $n$. The three transitions are

| Transition | Guard | Effect |
| --- | --- | --- |
| request | $\kappa_I \ge 1$ | $\kappa_I \mathrel{-}=1,\ \kappa_W \mathrel{+}=1$ |
| acquire | $\kappa_W \ge 1 \wedge \mathit{lock}=0$ | $\kappa_W \mathrel{-}=1,\ \kappa_C \mathrel{+}=1,\ \mathit{lock}=1$ |
| release | $\kappa_C \ge 1$ | $\kappa_C \mathrel{-}=1,\ \kappa_I \mathrel{+}=1,\ \mathit{lock}=0$ |

Mutual exclusion is "$\kappa_C \ge 2$ is not coverable". A one-line inductive invariant proves it for every $n$ at once:

$$
\kappa_C = \mathit{lock} \quad \wedge \quad \mathit{lock} \le 1 .
$$

In words: the number of threads in the critical section always equals the lock bit. It holds initially ($0 = 0$), acquire raises both sides by one but only when `lock` was 0, and release lowers both by one. A backward coverability search ([[Vector Addition Systems and Coverability]]) would find the same fact automatically: the only predecessor of $\kappa_C \ge 2$ is "$\kappa_C \ge 1$, $\kappa_W \ge 1$, `lock` $= 0$", which the invariant rules out.

**Truncated $(0,1,\infty)$ abstraction.** Replace each count by one of $0$, $1$, $\infty$. Incrementing maps $0 \to 1$, $1 \to \infty$, $\infty \to \infty$; decrementing maps $1 \to 0$ and $\infty \to \{1, \infty\}$ (a nondeterministic choice). The abstract system has at most $3^3 \times 2 = 54$ states, and its reachable set never contains $\kappa_C = \infty$, because the only way into $C$ needs `lock` $= 0$ and every abstract state with $\kappa_C \ne 0$ also has `lock` $= 1$. A finite model checker proves mutual exclusion for all $n$.

**Where truncation hurts.** Liveness ("every waiting thread eventually enters") is harder. An abstract run can keep $\kappa_W = \infty$ forever while threads cycle through $C$, and the abstraction cannot tell whether the same thread keeps waiting (real starvation) or different threads take turns (no starvation). Abstract runs with no fair concrete counterpart make liveness proofs fail spuriously; Pnueli, Xu and Zuck's contribution was the set of weak and strong fairness requirements that remove them soundly ([CAV 2002](https://www.wisdom.weizmann.ac.il/~verify/publications/2002/PXZ02.html)). This particular test-and-set lock can genuinely starve a thread; a ticket lock serves threads in order, and it is one of the worked safety examples in Kaiser's thesis ([Oxford](https://ora.ox.ac.uk/objects/uuid:1d16b4b5-524a-40db-b7bf-062374f8679c/files/rdj52w503s)).

### The Communication Primitive Sets the Price

Esparza's survey sorts "crowds" of identical finite-state processes by how they communicate and by whether one distinguished **leader** process exists. The question in each cell is coverability ("can some process reach the unsafe state, for some $n$?") ([arXiv 1405.1841](https://arxiv.org/pdf/1405.1841)).

| Communication | With an initial leader | Leaderless |
| --- | --- | --- |
| Broadcast (one process speaks, all listen) | decidable (Esparza, Finkel, Mayr); $\mathcal{F}_\omega$-hard, so not primitive recursive (Schmitz, Schnoebelen) | not split by leader in the survey |
| Rendez-vous (two processes synchronise) | EXPSPACE-complete | PTIME (already in German and Sistla) |
| Global store with locking | reduces to Petri-net coverability (EXPSPACE) | not split by leader in the survey |
| Global store without locking | NP-complete (Esparza, Ganty, Majumdar) | PTIME |

The pattern: the less a process can tell who heard it, the cheaper verification gets. Without locking, contributors cannot coordinate counts reliably, which keeps the problem in NP even when each process is a polynomial-time Turing machine. Rendez-vous with a leader is as hard as Petri nets, because the leader can simulate a locked global store. Broadcast is the most expressive, and its cost lives in the fast-growing hierarchy discussed in [[Well-Structured Transition Systems]] and [[Fast-Growing Complexity Hierarchies]] (planned).

Topology matters as much. On a line of processes, rendez-vous safety is undecidable; on trees it becomes decidable if the depth is bounded (between $\mathcal{F}_{\Omega_{d-1}}$ and $\mathcal{F}_{\Omega_d}$ for fixed depth $d \ge 2$, EXPSPACE-complete at depth one) or if processes switch between talking up and talking down a bounded number of times (EXPSPACE-complete for a fixed bound) ([Delpy, Muscholl, Sutre 2026](https://arxiv.org/pdf/2606.27172)).

### Cutoffs in Practice: Static, Dynamic and View-Based

**Static cutoffs** come from a theorem about a syntactic class. For guarded protocols the tight values are ([Außerlechner, Jacobs, Khalimov](https://arxiv.org/pdf/1505.03273)):

| Guards | Property over $k$ processes, no fairness | Deadlock detection, no fairness | Property, unconditional fairness | Deadlock, strong fairness |
| --- | --- | --- | --- | --- |
| Disjunctive ("some other process is in $q$") | $\lvert B\rvert + k + 1$ | $2\lvert B\rvert - 1$ | $2\lvert B\rvert + k - 1$ | $2\lvert B\rvert - 1$ |
| Conjunctive ("no other process is in $q$") | $k + 1$ | $2\lvert B\rvert - 2$ | $k + 1$ | $2\lvert B\rvert - 2$ |

Here $|B|$ is the number of local states of the template. Read the first row as: to check a two-process mutual-exclusion property of a 10-state template with disjunctive guards, model check 13 copies and you are done for every $n$. The conjunctive deadlock rows hold only for "1-conjunctive" guards, and the fairness rows need runs where processes keep returning to their initial state.

**Dynamic cutoffs** are found during the search instead of predicted. Kaiser, Kroening and Wahl explore $P^{(1)}, P^{(2)}, \dots$ and stop at a **thread-state cutoff**, a number of threads that already reaches every reachable local state; a check during exploration detects it and a cheap coverability query confirms it ([CAV 2010](https://www.springerprofessional.de/doi/10.1007/978-3-642-14295-6_55)).

**View abstraction** gets a cutoff-like effect for systems laid out in an array. A configuration is abstracted to its set of **views**, subwords of length at most $k$. One procedure computes the reachable configurations of the concrete instance of size $k$ (a bug there is real); another computes a fixpoint of views using concrete configurations of size $k+1$ (if no concretisation is bad, the system is safe for every $n$). Raise $k$ until one side answers. Burns' mutual exclusion is proved at $k = 2$ ([Abdulla, Haziza, Holík, tutorial](https://user.it.uu.se/~parosha/tutorials/view-tutorial); VMCAI 2013).

```mermaid
flowchart LR
    A["k = 1"] --> B{"bad state in<br/>instance of size k?"}
    B -- yes --> U["unsafe (real bug)"]
    B -- no --> C{"bad state in<br/>γ(view fixpoint at k)?"}
    C -- no --> S["safe for every n"]
    C -- yes --> D["k := k + 1"] --> B
```

### Threshold Automata for Fault-Tolerant Algorithms

Byzantine and crash-tolerant algorithms share a shape: a process waits until it has received "enough" messages, where enough is a linear expression in the parameters. Threshold automata capture exactly that ([Konnov et al., LMCS 2023](https://arxiv.org/abs/2011.14789)).

- **Locations** are a process's local states. **Shared variables** count messages sent by correct processes.
- **Rules** are edges labelled $\varphi \mapsto \mathit{act}$, where $\varphi$ is a conjunction of **threshold guards** like $x \ge t + 1 - f$ and $\mathit{act}$ may increment shared variables.
- **Parameters** $n, t, f$ are constrained by a **resilience condition** such as $n > 3t \wedge t \ge f \ge 0$. Only the $N = n - f$ correct processes are modelled; the faulty ones appear only through the $-f$ in the guards.

**Example: Srikanth-Toueg reliable broadcast (simplified from the survey).** Locations $v_0$ (did not get the sender's message), $v_1$ (got it), $\mathit{se}$ (sent echo), $\mathit{ac}$ (accepted); one shared counter $x$ of echoes from correct processes.

```mermaid
flowchart LR
    V1["v1"] -- "true ↦ x++" --> SE["se"]
    V0["v0"] -- "x ≥ t+1−f ↦ x++" --> SE
    SE -- "x ≥ n−t−f" --> AC["ac"]
    V0 -- "x ≥ n−t−f ↦ x++" --> AC
    V1 -- "x ≥ n−t−f ↦ x++" --> AC
```

Why $t + 1 - f$: $x$ counts only echoes from correct processes, but up to $f$ faulty processes may also have sent one, so a process may already hold $t + 1$ echoes once $x \ge t + 1 - f$. Waiting for $t + 1$ echoes guarantees at least one came from a correct process (since $f \le t$), which is what makes "if no correct process got the message, nobody accepts" (unforgeability) true. The survey and TACO both use this form of guard ([LMCS survey](https://arxiv.org/abs/2011.14789); [TACO](https://arxiv.org/html/2605.06118)).

**Semantics.** The counter system has one counter $\kappa[\ell]$ per location; a rule fires by moving one process and applying the increments, if the guard holds under the current parameter values.

**Why it is tractable.** Shared variables only increase, so a guard $x \ge e$ that has become true stays true. Along any run the guards switch on in some order, and there are only finitely many orders. Between two switches, the enabled rules commute, so many firings of the same rule can be **accelerated** into one step "rule $r$ fires $k$ times" with $k$ symbolic. The sequence of accelerated rules for one guard order is a **schema**; each schema is one SMT query in linear integer arithmetic. The number and length of schemas depend on the automaton, not on $n$, which is the **short counterexample property** ([Konnov, Lazić, Veith, Widder, POPL 2017](https://arxiv.org/abs/1608.05327)). For liveness, counterexamples are lassos, cut at the points where atomic propositions or guards change, and specifications are written in the fragment ELTL$_{FT}$ that uses only $\mathbf{F}$, $\mathbf{G}$ and zero tests on counters ([LMCS survey](https://arxiv.org/abs/2011.14789)).

Reachability, coverability, safety and liveness for threshold automata are all **NP-complete**, via a characterisation of the reachability relation as an existential Presburger formula; synthesising the threshold expressions themselves is $\Sigma_2^p$-complete ([Balasubramanian, Esparza, Lazić](https://arxiv.org/abs/2007.06248)).

**Older encoding, for contrast.** Before schemas, ByMC used a parametric interval abstraction, a cousin of $(0,1,\infty)$ counting whose cut points are the thresholds: for reliable broadcast the intervals were $[0,1)$, $[1,t+1)$, $[t+1,n-t)$, $[n-t,\infty)$. The resulting models were far larger and scaled poorly, which is what pushed the line to SMT ([LMCS survey](https://arxiv.org/abs/2011.14789)).

**What has been verified.** Safety and liveness for reliable broadcast variants, asynchronous Byzantine agreement, non-blocking atomic commit, condition-based consensus and Bosco; almost-sure termination of Ben-Or and other randomized consensus algorithms under round-rigid adversaries; synchronous FloodSet, FloodMin, Phase King and Phase Queen. One round of Tendermint's safety was checked in 2 seconds for $N = 125$, where TLC handled only $N \le 20$; multi-round Tendermint is open because it uses messages from past rounds ([LMCS survey](https://arxiv.org/abs/2011.14789)).

### Real Code: BFC for Multithreaded C and Soter for Erlang

**BFC (C programs).** The pipeline in Kaiser's thesis ([Oxford, 2013](https://ora.ox.ac.uk/objects/uuid:1d16b4b5-524a-40db-b7bf-062374f8679c/files/rdj52w503s)):

```mermaid
flowchart LR
    C["multithreaded C,<br/>n threads"] -->|"predicate abstraction<br/>(SatAbs)"| BP["Boolean program<br/>per thread"]
    BP -->|"count threads per<br/>local state"| CS["counter system"]
    CS -->|"monotonicity closure"| WS["well-quasi-ordered<br/>system"]
    WS -->|"backward coverability<br/>+ forward hints"| R{"error state<br/>coverable?"}
```

The counter system that predicate abstraction produces is not automatically monotone, so the thesis adds a monotonicity closure that makes the counter system well-quasi-ordered. BFC searches backward from the error states, widening each target to its downward closure so that small, cheap configurations are settled first, and backtracking when a guess is coverable; a Karp-Miller-like forward engine supplies coverable states early. For a ticket lock the final proof tree has 17 vertices, where the older checker Boom proved the same lock only up to 3 threads within 30 minutes. The experiments include FreeBSD and Solaris device-driver code of a few thousand lines. The coverability algorithm itself is the subject of [[Vector Addition Systems and Coverability]].

**Soter (Erlang).** D'Osualdo, Kochems and Ong compile an Erlang module to Core Erlang and abstract it in three ways: processes are grouped into classes and counted per control state, mailboxes forget message order and count messages per class, and message payloads are cut to a fixed depth in a 0-CFA style ([[Control-Flow Analysis for Higher-Order Programs]]). The result is a vector addition system whose dimension is polynomial in the program, checked by BFC. On 16 benchmarks it proved 10 safe, was inconclusive on 5 where the property holds, and found 1 real counterexample, in 0.02 to 6.46 seconds each. Programs whose correctness depends on mailbox order or on the call stack are out of reach ([arXiv 1303.2201](https://arxiv.org/pdf/1303.2201)).

### The Deductive Route: Quantified Invariants

Decision procedures need restricted models. Distributed-systems researchers more often write the protocol in first-order logic over an unbounded set of nodes and look for an **inductive invariant** quantified over nodes, such as "for all nodes $a, b$: if both are leaders then $a = b$". Once found and checked, it holds for every $n$, just like $\kappa_C = \mathit{lock}$ above (see [[Loop Invariants and Hoare Logic]] and [[Craig Interpolation in Synthesis and Verification]] for the inductive-invariant idea).

| Tool | How it finds the invariant | Reported reach |
| --- | --- | --- |
| [Cubicle](https://cubicle.lmf.cnrs.fr/) (CAV 2012) | backward reachability over "cubes" with an embedded Alt-Ergo SMT solver; BRAB seeds candidate invariants from a finite instance | German cache-coherence variants, FLASH (full version about 5m40s); last release 1.1.2, January 2018 |
| [Ivy](https://pldi16.sigplan.org/details/pldi-2016-papers/47/Ivy-Safety-Verification-by-Interactive-Generalization) (PLDI 2016) | shows a counterexample to induction graphically; the user generalises it; restricted language keeps checks decidable | several distributed protocols; later Stellar consensus, HotStuff variants ([SoK 2026](https://arxiv.org/html/2608.21935v1)) |
| [DuoAI](https://www.usenix.org/conference/osdi22/presentation/yao) (OSDI 2022) | enumerates candidates true on simulated states, then weakens or strengthens with existential candidates | more than two dozen protocols, Paxos variants over 100 times faster than earlier methods |
| [Basilisk](https://www.usenix.org/conference/osdi25/presentation/zhang-tony) (OSDI 2025, best paper) | "provenance invariants" from static analysis of which step set each variable, without a decidable-logic restriction | 16 protocols with little or no developer help |

The trade is completeness for reach: these tools handle protocols outside any decidable class, but a failure to find an invariant proves nothing. [[Inductive Invariant Inference for Distributed Protocols]] covers these tools, their search algorithms and the 2026 LLM-guided ones in depth.

**Population protocols** sit between the two routes. Anonymous agents interact in pairs and a configuration is a multiset, so they are counter systems by construction. Checking that a protocol computes an answer for every one of its infinitely many inputs is decidable but at least EXPSPACE-hard; Peregrine instead checks stronger sufficient conditions with Z3, proving majority (4 states) in 0.1 s and protocols with up to 70 states and over 2,500 transitions within an hour ([Blondin, Esparza, Jaax, Meyer](https://arxiv.org/pdf/1703.04367)).

### Why a Compiler Person Should Care

- **Runtimes are parameterized programs.** Thread pools, work-stealing schedulers, lock and channel implementations, garbage-collector handshakes and actor runtimes all run code written for "any number of threads". Counter abstraction is the standard route from such code to a finite or well-structured model, as BFC and Soter show.
- **The analyses rhyme with compiler analyses.** Soter's abstraction is a control-flow analysis plus counting; BFC's front end is predicate abstraction; the backward search is a fixpoint over upward-closed sets in the style of [[Abstract Interpretation]]; quantified-invariant search is the multi-process version of loop-invariant inference.
- **Symmetry is the lever.** Counting works because processes are identical. [[Symmetry Reduction]] (planned) exploits the same fact without giving up the finite state space, and [[Partial Order Reduction]] exploits commutativity, the same property that lets threshold-automata checkers accelerate rules.
- **Memory models complicate everything.** Store buffers turn even a fixed number of threads into an infinite-state problem ([[Concurrency Memory Models]], [[Verification Under Weak Memory Models]] (planned)); parameterized results usually assume sequential consistency.

---

## ***Where It Is Now***

---

*As of December 2026: a maintained successor to the Byzantine Model Checker, a reduction that lets IC3 prove round-based consensus for every $n$, new decidable fragments, and invariant inference becoming the default for industrial protocols.*

- **TACO (2026).** CISPA, the American University of Beirut and the University of Luxembourg released TACO, an open-source toolsuite in safe Rust that reads ByMC's `.ta` format and a fragment of TLA+. It has three checkers: an SMT checker (reachability as an existential Presburger formula, Z3 by default), a $(0,1)$-counter-abstraction checker with BDD-based backward search (via CUDD), and a checker that treats the abstract counter system as a [[Well-Structured Transition Systems|WSTS]]. The authors describe ByMC as unmaintained and other tools as hard-to-use prototypes. On 86 benchmarks with a 20-minute timeout, a TACO checker was fastest in 59, and no benchmark ByMC solved was left unsolved by TACO; ByMC's `cav15` mode produced invalid counterexamples on three benchmarks. Liveness is not yet supported ([arXiv 2605.06118](https://arxiv.org/html/2605.06118)).
- **Round-based algorithms via finite-counter systems (2026).** Bertrand, Ghorpade and Rubin show that asynchronous algorithms with unboundedly many rounds are undecidable to verify even for simple specifications, then give a sound and complete reduction to LTL model checking of finite-counter systems. With nuXmv's IC3 engine they verify agreement, validity and restricted termination of Ben-Or (crash and Byzantine) and Bracha, and leader uniqueness for Raft's leader election, each in under 15 seconds; weakened variants produce counterexamples in seconds ([arXiv 2606.27867](https://arxiv.org/html/2606.27867)).
- **Precise $(0,1)$-counter abstraction.** Eichler, Jacobs and Weil-Kennedy show that, for systems well-structured under a particular order, a finite "01-counter system" decides control-state reachability, coverability and target problems, unifying reconfigurable broadcast networks, disjunctive systems and systems with finitely many shared finite-domain variables ([arXiv 2408.05954](https://arxiv.org/abs/2408.05954), revised March 2026). TACO's second checker builds on this line.
- **New decidable fragments (2025 to 2026).** Tree topologies with bounded depth or bounded phases ([Delpy, Muscholl, Sutre](https://arxiv.org/pdf/2606.27172)); networks sharing counters with increments, decrements and zero tests, decidable (NL to PTIME) with one counter or without zero tests ([Roupin](https://arxiv.org/pdf/2611.18175)); networks whose shape is generated by a graph grammar, over-approximated by finitely many Petri nets, with a decidable fragment whose coverability is in 2EXPTIME ([Bozga, Iosif, Sangnier, Villani](https://arxiv.org/abs/2502.15391)).
- **What industry-facing verification uses.** An August 2026 systematization of consensus verification lists threshold automata (ByMC) as proving protocols automatically for any $n \ge 3f+1$, but only for symmetric, round-based structure and struggling with DAG-based designs and dynamic validator sets. Apalache bounded model checking scales to about 10 nodes and TLC to about 4; Ivy, Lean-based Veil and proof assistants give parametric proofs at higher human cost; only about 30% of surveyed works address liveness ([Bondarev, Ziborov, Yanovich](https://arxiv.org/html/2608.21935v1)).

---

## ***Trade-offs & Open Problems***

---

*Every method trades generality, automation and completeness against each other. The open problems are liveness, protocols whose structure is not symmetric or round-based, and getting from verified models to verified code.*

| Approach | Automatic? | Complete? | Main restriction |
| --- | --- | --- | --- |
| Static cutoff | yes (then any model checker) | yes, inside its class | syntactic class (guards, rings, rendez-vous); cutoff grows with template size |
| Exact counter abstraction + coverability | yes | yes for safety in monotone classes | identical processes; costs EXPSPACE or worse |
| Truncated $(0,1,\infty)$ abstraction | yes | no (over-approximates) | loses order and exact counts; liveness needs extra fairness |
| Threshold automata (schemas, SMT) | yes | yes for the model (NP-complete) | threshold guards, monotone counters, round structure |
| Quantified invariant inference | mostly | no | finds proofs, not counterexamples, when it fails |
| Proof assistants | no | n/a | proof-engineering cost |

- **Liveness.** Counter abstraction needs hand-derived fairness, TACO does not yet check liveness, and the 2026 SoK finds liveness addressed in a minority of work ([SoK](https://arxiv.org/html/2608.21935v1)). See [[LTL Model Checking and Büchi Automata]] (planned) for the finite-state machinery these methods lean on. Deductive liveness proofs for unbounded protocols (liveness to safety in Ivy, ranking functions) are covered in [[Liveness Proofs for Distributed Protocols]].
- **Order and identity.** Ring positions, process IDs used as priorities, and mailbox order all break plain counting; refinements such as ordered counter abstraction ([Rezine](https://arxiv.org/pdf/1204.0131)) and channel systems ([[Well-Structured Transition Systems]]) handle some cases at a cost.
- **Model versus code.** Threshold automata and Ivy models are written by hand from pseudocode. BFC and Soter start from code but give up when their abstractions are too coarse (Soter's five inconclusive benchmarks). Nothing yet closes the loop from a production Byzantine implementation to a parameterized proof.
- **Beyond symmetric rounds.** Multi-round Tendermint, DAG-based BFT protocols and dynamic committees fall outside threshold automata today ([LMCS survey](https://arxiv.org/abs/2011.14789); [SoK](https://arxiv.org/html/2608.21935v1)).
- **Tooling.** The theory outpaced the tools for years; TACO's authors say most implementations remain prototypes that non-experts find hard to use ([TACO](https://arxiv.org/html/2605.06118)).
- **Complexity cliffs.** Small changes in the communication primitive move a problem from PTIME to EXPSPACE or to non-primitive-recursive ([Esparza](https://arxiv.org/pdf/1405.1841)), so tool designers have to know which class a model falls in.

---

## ***Resources***

---

*Start with Esparza's short survey for the map, the threshold-automata survey for the distributed-algorithms line, and the BFC thesis for software.*

**Surveys and books**
- Javier Esparza, [Keeping a Crowd Safe: On the Complexity of Parameterized Verification](https://arxiv.org/pdf/1405.1841), STACS 2014 (corrected version).
- Konnov, Lazić, Stoilkovska, Widder, [Survey on Parameterized Verification with Threshold Automata and the Byzantine Model Checker](https://arxiv.org/abs/2011.14789), LMCS 19(1), 2023.
- Bloem, Jacobs, Khalimov, Konnov, Rubin, Veith, Widder, [Decidability of Parameterized Verification](https://finkbeiner.groups.cispa.de/publications/BJKKRVW15.html), Morgan & Claypool, 2015.
- Bondarev, Ziborov, Yanovich, [SoK: Formal Verification of Consensus Protocols](https://arxiv.org/html/2608.21935v1), arXiv, August 2026.

**Founding papers**
- Apt and Kozen, Limits for Automatic Verification of Finite-State Concurrent Systems, *Information Processing Letters* 22(6), 1986 (see [Apt's retrospective](https://www.dare.uva.nl/id/90971eaa-11c1-4617-aa4d-d5b13f82ce4d)).
- Sistla and German, [Reasoning with Many Processes](https://lics.siglog.org/1987/SistlaGerman-ReasoningwithManyPr.html), LICS 1987; German and Sistla, [Reasoning about Systems with Many Processes](https://projects.csail.mit.edu/jacm/References/germans1992:675.html), JACM 1992.
- Emerson and Kahlon, [Reducing Model Checking of the Many to the Few](https://www.cs.utexas.edu/ftp/techreports/tr00-03.pdf), CADE 2000 (UT Austin report).
- Pnueli, Xu, Zuck, [Liveness with (0,1,∞)-Counter Abstraction](https://www.wisdom.weizmann.ac.il/~verify/publications/2002/PXZ02.html), CAV 2002.

**Cutoffs and abstractions**
- Außerlechner, Jacobs, Khalimov, [Tight Cutoffs for Guarded Protocols with Fairness](https://arxiv.org/pdf/1505.03273).
- Kaiser, Kroening, Wahl, [Dynamic Cutoff Detection in Parameterized Concurrent Programs](https://www.springerprofessional.de/doi/10.1007/978-3-642-14295-6_55), CAV 2010.
- Abdulla, Haziza, Holík, [View Abstraction: A Tutorial](https://user.it.uu.se/~parosha/tutorials/view-tutorial).
- Rezine, [Ordered Counter-Abstraction](https://arxiv.org/pdf/1204.0131).
- Eichler, Jacobs, Weil-Kennedy, [Parameterized Verification of Systems with Precise (0,1)-Counter Abstraction](https://arxiv.org/abs/2408.05954).

**Threshold automata**
- Konnov, Lazić, Veith, Widder, [A Short Counterexample Property for Safety and Liveness Verification of Fault-Tolerant Distributed Algorithms](https://arxiv.org/abs/1608.05327), POPL 2017.
- Balasubramanian, Esparza, Lazić, [Complexity of Verification and Synthesis of Threshold Automata](https://arxiv.org/abs/2007.06248).
- Eichler, Baumeister, Sakr, Kalateh Dowlati, Völp, Jacobs, [TACO: A Toolsuite for the Verification of Threshold Automata](https://arxiv.org/html/2605.06118), 2026.
- Bertrand, Ghorpade, Rubin, [Parameterized Verification of Asynchronous Round-Based Distributed Algorithms via Reduction to Finite-Counter Systems](https://arxiv.org/html/2606.27867), 2026.

**Software and protocols**
- Alexander Kaiser, [Monotonicity in Shared-Memory Program Verification](https://ora.ox.ac.uk/objects/uuid:1d16b4b5-524a-40db-b7bf-062374f8679c/files/rdj52w503s), Oxford DPhil thesis, 2013 (BFC).
- D'Osualdo, Kochems, Ong, [Automatic Verification of Erlang-Style Concurrency](https://arxiv.org/pdf/1303.2201), SAS 2013 (Soter).
- [Cubicle](https://cubicle.lmf.cnrs.fr/) model checker for array-based systems.
- Padon, McMillan, Panda, Sagiv, Shoham, [Ivy: Safety Verification by Interactive Generalization](https://pldi16.sigplan.org/details/pldi-2016-papers/47/Ivy-Safety-Verification-by-Interactive-Generalization), PLDI 2016.
- Yao, Tao, Gu, Nieh, [DuoAI](https://www.usenix.org/conference/osdi22/presentation/yao), OSDI 2022.
- Zhang, Singh, Chajed, Kapritsos, Parno, [Basilisk](https://www.usenix.org/conference/osdi25/presentation/zhang-tony), OSDI 2025.
- Blondin, Esparza, Jaax, Meyer, [Towards Efficient Verification of Population Protocols](https://arxiv.org/pdf/1703.04367) (Peregrine).

**2025 to 2026 theory**
- Delpy, Muscholl, Sutre, [On Parameterized Verification Over Tree Topologies](https://arxiv.org/pdf/2606.27172).
- Roupin, [Safety Analysis of Parameterized Networks with Shared Counters](https://arxiv.org/pdf/2611.18175).
- Bozga, Iosif, Sangnier, Villani, [Counting Abstraction for the Verification of Structured Parameterized Networks](https://arxiv.org/abs/2502.15391).

---

## ***Related Notes***

---

*The infinite-state theory counter abstraction lands in, the finite-state techniques it builds on, and the distributed-systems notes whose protocols it verifies.*

- [[Vector Addition Systems and Coverability]]: where exact counter abstraction lands, with Karp-Miller, backward coverability and BFC's algorithm.
- [[Well-Structured Transition Systems]]: broadcast protocols, transfer nets and the generic decidability argument.
- [[Petri Net Structural Reductions and Invariants]]: linear invariants like $\kappa_C = \mathit{lock}$, found by linear algebra.
- [[Partial Order Reduction]] and [[Symmetry Reduction]] (planned): commutativity and symmetry for a fixed number of processes.
- [[Symbolic Model Checking]] and [[Craig Interpolation in Synthesis and Verification]]: BDDs and IC3, the engines TACO and nuXmv run on the abstracted systems.
- [[LTL Model Checking and Büchi Automata]] (planned): the liveness machinery counter abstraction has to be made fair for.
- [[Liveness Proofs for Distributed Protocols]]: liveness for every cluster size by deduction: liveness to safety in first-order logic, rankings, fairness and partial synchrony.
- [[Fast-Growing Complexity Hierarchies]] (planned): why broadcast and tree-shaped systems land beyond primitive recursion.
- [[Control-Flow Analysis for Higher-Order Programs]]: the 0-CFA style abstraction in Soter's front end.
- [[Inductive Invariant Inference for Distributed Protocols]]: Ivy, EPR, IC3-style search, DistAI/DuoAI enumeration and Basilisk in depth, the deductive route of this note.
- [[Effectively Propositional Logic and Decidable Fragments]]: the decidable first-order fragment those deductive checks are kept in, and why threshold arithmetic falls outside it.
- [[Presburger Arithmetic and Quantifier Elimination]]: the logic that threshold automata's reachability formulas are written in, and what deciding it costs.
- [[Loop Invariants and Hoare Logic]] and [[Abstract Interpretation]]: inductive invariants and fixpoints, the single-process versions.
- [[Concurrency Memory Models]] and [[Verification Under Weak Memory Models]] (planned): what breaks when the processes do not see a sequentially consistent memory.
- [[Formal Methods in Practice]]: TLA+ and P on small instances, the industrial baseline parameterized methods try to go beyond.
- [[Byzantine Fault Tolerance]], [[Asynchronous Consensus]] and [[Raft]]: the protocols threshold automata and finite-counter reductions verify.
- [[Locks and Synchronization]]: the lock implementations in the running example and in BFC's benchmarks.
