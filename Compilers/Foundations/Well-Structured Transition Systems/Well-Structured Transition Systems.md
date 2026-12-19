---
tags:
  - compilers
  - foundations
  - verification
  - model-checking
  - well-quasi-orders
  - well-structured-transition-systems
  - lossy-channel-systems
  - coverability
  - complexity
  - concurrency
status: complete
sources:
  - https://www.irif.fr/~schmitz/teach/2016_esslli/lecturenotes.pdf
  - https://lics.siglog.org/1996/AbdullaCeransJonsso-Generaldecidability.html
  - https://lics.siglog.org/1993/AbdullaJonsson-Verifyingprogramswi.html
  - https://lics.siglog.org/1999/EsparzaFinkelMayr-OntheVerificationof.html
  - https://www.inf.ed.ac.uk/publications/report/1199.html
  - https://link.springer.com/chapter/10.1007/978-3-642-15155-2_54
  - https://arxiv.org/pdf/1103.4399
  - https://arxiv.org/abs/1007.2989
  - https://arxiv.org/pdf/0902.1587
  - https://arxiv.org/pdf/1208.4549
  - https://arxiv.org/abs/1904.10703
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.MFCS.2017.85
  - https://link.springer.com/10.1007/978-3-319-24537-9_8
  - https://arxiv.org/pdf/cs/0306121
  - https://www.microsoft.com/en-us/research/publication/on-the-verification-problem-for-weak-memory-models/
  - https://arxiv.org/html/2511.21559
  - https://arxiv.org/pdf/2512.20939
  - https://arxiv.org/abs/2609.26312
  - https://arxiv.org/abs/2504.21674
  - https://user.it.uu.se/~parosha/tutorials/bsl10.pdf
  - https://arxiv.org/pdf/1710.07258
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Well-Quasi-Orders and Their Toolkit|Well-Quasi-Orders and Their Toolkit]]
    - [[#The Definition: Compatibility|The Definition: Compatibility]]
    - [[#Upward Closed Sets, Bases and Ideals|Upward Closed Sets, Bases and Ideals]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Three Generic Algorithms|The Three Generic Algorithms]]
    - [[#Running Example: A Lossy Channel and Higman's Lemma|Running Example: A Lossy Channel and Higman's Lemma]]
    - [[#Broadcast Protocols, Transfer and Reset Nets|Broadcast Protocols, Transfer and Reset Nets]]
    - [[#Forward Analysis with Ideals: Completions and Clovers|Forward Analysis with Ideals: Completions and Clovers]]
    - [[#How Long Does It Take: Length Function Theorems|How Long Does It Take: Length Function Theorems]]
    - [[#Where Termination and Decidability Fail|Where Termination and Decidability Fail]]
    - [[#Why a Compiler Person Should Care|Why a Compiler Person Should Care]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A well-structured transition system is any infinite-state system whose states carry a well-quasi-order and whose steps never get worse when you start from a bigger state. That one pattern makes coverability and termination decidable for Petri nets, lossy channels, broadcast protocols, reset nets and more, but the generic algorithms can take Ackermannian or worse time.*

- **The recipe.** Pick a **well-quasi-order** (wqo) $\le$ on states, show steps are **compatible** with it (if $s \to s'$ and $s \le t$, then $t \to t'$ for some $t' \ge s'$), and you get a WSTS ([Schmitz and Schnoebelen notes](https://www.irif.fr/~schmitz/teach/2016_esslli/lecturenotes.pdf), Sec. 1.2).
- **What you get for free.** Coverability ("can we reach anything at least this bad?") is decidable when you can compute a finite basis of predecessors; termination is decidable when the system is finitely branching and successors are computable ([same](https://www.irif.fr/~schmitz/teach/2016_esslli/lecturenotes.pdf), Prop. 1.15 and 1.17).
- **The models.** [[Vector Addition Systems and Coverability|Petri nets and VAS]] (Dickson's lemma), **lossy channel systems** (Higman's lemma on subwords), broadcast protocols and transfer nets, reset nets, timed and relational automata ([Abdulla et al., LICS 1996](https://lics.siglog.org/1996/AbdullaCeransJonsso-Generaldecidability.html)).
- **The cost.** The algorithms terminate because bad sequences are finite, and the **length function theorems** bound how long they can be: level $\mathcal{F}_d$ for $\mathbb{N}^d$, level $\mathcal{F}_{\omega^{p-1}}$ for words over $p$ letters. Lossy channel reachability is $\mathcal{F}_{\omega^\omega}$-complete, beyond Ackermann ([Schmitz and Schnoebelen, ICALP 2011](https://arxiv.org/pdf/1103.4399)).
- **The modern view.** Downward-closed sets are finite unions of **ideals**, which gives forward analyses (clovers) and cleaner complexity proofs ([Finkel and Goubault-Larrecq](https://arxiv.org/pdf/1208.4549); [Lazić and Schmitz](https://link.springer.com/10.1007/978-3-319-24537-9_8)).
- **As of December 2026**, new work extends the framework to probabilistic and stochastic systems ([arXiv 2609.26312](https://arxiv.org/abs/2609.26312), [arXiv 2512.20939](https://arxiv.org/pdf/2512.20939)) and to continuous counters ([arXiv 2511.21559](https://arxiv.org/html/2511.21559)).

---

## ***The Problem***

---

*Real concurrent systems have unbounded queues, unbounded numbers of processes and counters. Most such systems are Turing-powerful, so almost everything is undecidable. WSTS theory explains which ones are not, and why.*

Take two finite-state processes talking over an unbounded FIFO queue, like a sender and receiver in a link protocol. That model is already undecidable in general: reachability for communicating finite-state machines with unbounded queues is undecidable (Brand and Zafiropulo 1983, as stated in [Pachl 1982](https://arxiv.org/pdf/cs/0306121)). The same holds for counter machines with zero tests, which is why [[Vector Addition Systems and Coverability|vector addition systems]] (no zero tests) are interesting.

But real protocols are designed for **unreliable** channels. If messages can be lost at any moment, the model gets **weaker** in a useful way: Abdulla and Jonsson showed that reachability, safety against regular trace sets, and eventuality become decidable for such *lossy channel systems*, and used this to check sliding-window protocols ([LICS 1993](https://lics.siglog.org/1993/AbdullaJonsson-Verifyingprogramswi.html)).

Why does losing messages help? Because the property you want to check is usually **upward closed**: "some bad message pattern appears", "two processes are in the critical section". If a bad pattern can arise from a configuration, it can arise from any bigger one, and messages that are lost do not matter. The [[Vector Addition Systems and Coverability]] note shows this for counters with Dickson's lemma. This note is about the general pattern behind it: what any infinite-state system needs so that the same backward fixpoint terminates, what it costs, and where it breaks.

---

## ***Foundations***

---

*Three ideas: well-quasi-orders and how to build them, the compatibility condition that makes a system well-structured, and the two finite representations (bases of minimal elements and ideal decompositions) that algorithms store.*

### Well-Quasi-Orders and Their Toolkit

A quasi-order $(X, \le)$ is a **wqo** if every infinite sequence $x_0, x_1, \dots$ has some $i < j$ with $x_i \le x_j$. A sequence with no such pair is called **bad**, so a wqo is one where every bad sequence is finite. Equivalent forms: $\le$ is well-founded and has no infinite antichain; every upward-closed set has a finite basis; every increasing chain of upward-closed sets stabilises ([Schmitz and Schnoebelen notes](https://www.irif.fr/~schmitz/teach/2016_esslli/lecturenotes.pdf), Ch. 1).

The power comes from **closure rules**: build complex wqos from simple ones.

| Construction | Order | Name of the result | Typical use |
| --- | --- | --- | --- |
| Finite set $Q$ | equality | trivial | control states |
| $\mathbb{N}$ | $\le$ | well-order | a counter |
| $\mathbb{N}^d$ | componentwise | **Dickson's lemma** | Petri net markings, VAS |
| $\Sigma^*$ | subword embedding $\sqsubseteq$ | **Higman's lemma** | channel contents |
| finite labelled trees | homeomorphic embedding | Kruskal's tree theorem | terms, process trees |
| finite graphs | minors | Robertson-Seymour | graph rewriting |

(These four lemmas are listed together in the [Schmitz and Schnoebelen notes](https://www.irif.fr/~schmitz/teach/2016_esslli/lecturenotes.pdf), Ch. 1.)

**Subword embedding**: $u \sqsubseteq v$ if $u$ can be obtained from $v$ by deleting letters. For example `abc` $\sqsubseteq$ `xaybzc`, but `ba` $\not\sqsubseteq$ `ab`. Higman's lemma says $(\Sigma^*, \sqsubseteq)$ is a wqo for a finite alphabet. In plain English: in any infinite list of words, some earlier word is "scattered inside" a later one.

Non-examples show what can go wrong: $(\mathbb{Z}, \le)$ and $(\mathbb{Q}, \le)$ are not well-founded; divisibility on positive integers has an infinite antichain (the primes); lexicographic order on $\Sigma^*$ is not well-founded ([notes](https://www.irif.fr/~schmitz/teach/2016_esslli/lecturenotes.pdf), Ch. 1).

### The Definition: Compatibility

A **well-structured transition system** is a transition system $(S, \to)$ with a wqo $\le$ on $S$ such that

$$
s \to s' \;\wedge\; s \le t \;\implies\; \exists t'.\; t \to t' \;\wedge\; s' \le t' .
$$

Read it as: **a bigger state can always do at least as well**. Whatever $s$ can do in one step, $t$ can match and stay ahead ([notes](https://www.irif.fr/~schmitz/teach/2016_esslli/lecturenotes.pdf), Sec. 1.2). This is the monotonicity the [[Vector Addition Systems and Coverability|VAS note]] uses, stated abstractly.

There are useful variants, which matter for which algorithms apply:

| Variant | Condition | Why it matters |
| --- | --- | --- |
| **(upward) compatibility** | one step matched by one step | backward coverability |
| **transitive** | one step matched by one or more steps | still enough for coverability |
| **reflexive transitive** | matched by zero or more steps | needed for lossy channels with explicit loss steps |
| **strict** | $s < t$ implies $s' < t'$ | Karp-Miller-style forward acceleration |
| **downward** | a smaller state can match | the dual algorithms |

(Variants as in the notes' exercises 1.16 to 1.19; Abdulla's tutorial covers the same ground in its own terms, [BSL](https://user.it.uu.se/~parosha/tutorials/bsl10.pdf).)

### Upward Closed Sets, Bases and Ideals

An **upward-closed** set $U$ satisfies $x \in U, x \le y \Rightarrow y \in U$. In a wqo, $U$ is determined by its finitely many minimal elements, its **basis**: $U = \uparrow\{m_1, \dots, m_k\}$. Bad-state sets for safety properties are typically upward closed, and backward algorithms store them by their bases.

The complement, a **downward-closed** set, is in a wqo always a finite union of **ideals** (downward-closed, directed subsets). Ideals are the "limit points" of the wqo:

| wqo | Ideals look like | Example |
| --- | --- | --- |
| $\mathbb{N}^d$ | vectors over $\mathbb{N} \cup \{\omega\}$ | $(\omega, 1, 0)$: anything, at most 1, zero |
| $\Sigma^*$ with $\sqsubseteq$ | **products** of atoms $(a + \varepsilon)$ and $A^*$ | $(a+\varepsilon)\,\{a,b\}^*$: optionally an `a`, then anything over `a`, `b` |

The word case is Finkel and Goubault-Larrecq's Prop. 4.1: the ideals of $\Sigma^*$ are exactly such products, and the downward-closed subsets of $\Sigma^*$ are exactly the **simple regular expressions** (finite unions of products) ([Part I](https://arxiv.org/pdf/0902.1587)). So a downward-closed set of channel contents is always regular, which is what makes lossy channels tractable at all.

The ideal view gives a uniform toolkit: algorithms for inclusion, intersection and complement on upward- and downward-closed sets, built compositionally alongside the wqo itself ([Goubault-Larrecq, Halfon, Karandikar, Narayan Kumar, Schnoebelen](https://arxiv.org/abs/1904.10703); [Schnoebelen, MFCS 2017](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.MFCS.2017.85)).

---

## ***How We Got Here***

---

*Petri nets had their own decidability proofs from the 1960s and 1970s. In the late 1980s and 1990s, Finkel and the Abdulla-Jonsson group saw the common wqo argument, and the 2000s and 2010s turned it from "decidable" into precise complexity bounds.*

```mermaid
timeline
    title Well-structured transition systems
    1952-1960 : Higman's lemma (subwords); Kruskal's tree theorem
    1969 : Karp and Miller coverability tree for vector addition systems
    1987 : Finkel generalises Karp-Miller beyond Petri nets
    1993 : Abdulla and Jonsson, lossy channel systems decidable
    1996 : Abdulla, Cerans, Jonsson, Tsay, general decidability theorems
    1998-1999 : Reset and transfer nets; broadcast protocols (Esparza, Finkel, Mayr)
    2001 : Finkel and Schnoebelen survey, WSTS everywhere
    2000s : Mayr, undecidability via lossy counter machines
    2008-2011 : Lossy channels at F_omega^omega; Dickson and Higman length functions
    2009-2020 : Ideal completions and clovers (Finkel, Goubault-Larrecq)
    2010 : Reset nets and lossy counter machines Ackermann-hard
    2015-2019 : Ideal view of Rackoff; ideal-based algorithms
    2025-2026 : Continuous counters; stochastic and probabilistic WSTS
```

| Year | Who | What changed |
| --- | --- | --- |
| 1969 | Karp, Miller | Forward coverability tree for VAS; terminates by Dickson's lemma ([Blondin, Finkel, Goubault-Larrecq](https://arxiv.org/pdf/1710.07258)). |
| 1987 | Finkel | Karp-Miller generalised beyond Petri nets to systems with strict monotonicity ([Blondin et al.](https://arxiv.org/pdf/1710.07258)). |
| 1993 | Abdulla, Jonsson | Lossy channel systems: reachability, safety and eventuality decidable ([LICS 1993](https://lics.siglog.org/1993/AbdullaJonsson-Verifyingprogramswi.html)). |
| 1996 | Abdulla, Čerāns, Jonsson, Tsay | "Well-structured systems": a wqo and monotone transitions give decidable reachability (of upward-closed sets), eventuality and simulation, subsuming Petri nets, lossy channels, timed automata and relational automata ([LICS 1996](https://lics.siglog.org/1996/AbdullaCeransJonsso-Generaldecidability.html)). |
| 1999 | Esparza, Finkel, Mayr | Broadcast protocols: safety decidable by the upward-closed-set procedure; liveness model checking and the existence of infinite behaviour undecidable ([LICS 1999](https://lics.siglog.org/1999/EsparzaFinkelMayr-OntheVerificationof.html)). |
| 1999 | Dufourd, Jančar, Schnoebelen | Boundedness of reset nets undecidable with three reset arcs, decidable with two resettable places; reset nets are harder than the more expressive transfer nets for boundedness-related problems (ICALP 1999, [record](https://www.informatik.uni-hamburg.de/TGI/pnbib/d/dufourd_c1.html)). |
| 2001 | Finkel, Schnoebelen | "Well-structured transition systems everywhere!", the survey that fixed the name and framework (TCS 256, DOI 10.1016/S0304-3975(00)00102-X). |
| 2000s | Mayr | Lossy counter machines as a tool for undecidability: structural termination undecidable, which transfers to lossy channels, reset nets and broadcast protocols ([report](https://www.inf.ed.ac.uk/publications/report/1199.html)). |
| 2008 to 2011 | Chambart, Schnoebelen; Schmitz, Schnoebelen; Figueira et al. | Lossy channel reachability $\mathcal{F}_{\omega^\omega}$-complete; length function theorems for Higman ([ICALP 2011](https://arxiv.org/pdf/1103.4399)) and Dickson ([LICS 2011](https://arxiv.org/abs/1007.2989)). |
| 2009 to 2012 | Finkel, Goubault-Larrecq | Forward analysis through ideal completions; clovers and the Clover procedure ([Part I](https://arxiv.org/pdf/0902.1587), [Part II](https://arxiv.org/pdf/1208.4549)). |
| 2010 | Schnoebelen | Coverability and termination not primitive recursive for lossy counter machines and reset Petri nets ([MFCS 2010](https://link.springer.com/chapter/10.1007/978-3-642-15155-2_54)). |
| 2015 | Lazić, Schmitz | Rackoff's VAS bounds recovered directly from the backward algorithm via ideal decompositions ([RP 2015](https://link.springer.com/10.1007/978-3-319-24537-9_8)). |
| 2017 to 2019 | Schnoebelen; Goubault-Larrecq et al. | Ideal-based algorithms as the practical representation ([MFCS 2017](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.MFCS.2017.85), [arXiv 1904.10703](https://arxiv.org/abs/1904.10703)). |

---

## ***How It Works***

---

*The three generic algorithms, one small lossy-channel example solved backward, the extensions that keep or break the theory, the ideal-based forward view, the complexity bounds, and the places where it stops working.*

### The Three Generic Algorithms

All three use only the wqo and compatibility, plus a few effectiveness assumptions ([notes](https://www.irif.fr/~schmitz/teach/2016_esslli/lecturenotes.pdf), Sec. 1.2):

| Problem | Algorithm | Needs | Why it terminates |
| --- | --- | --- | --- |
| **Coverability**: can $s_0$ reach some $t \ge t_{bad}$? | backward: $U_0 = \uparrow t_{bad}$, $U_{n+1} = U_n \cup \mathrm{Pre}_\exists(U_n)$ | decidable $\le$; **effective pred-basis** (a finite basis of predecessors of $\uparrow s$) | increasing chains of upward-closed sets stabilise |
| **Termination**: is every run from $s_0$ finite? | search for a finite run $s_0 \to \dots \to s_i \to \dots \to s_j$ with $s_i \le s_j$ | finite branching, computable successors, decidable $\le$ | that witness exists iff an infinite run does (Lemma 1.14); otherwise the tree is finite by Kőnig's lemma |
| **Boundedness** (strict compatibility) | Karp-Miller-style tree with accelerations | strict monotonicity, computable accelerations | strictly growing pumps are detected on every infinite branch |

The backward fixpoint in symbols:

$$
U_0 = \uparrow t_{bad}, \qquad U_{n+1} = U_n \cup \mathrm{Pre}_\exists(U_n), \qquad \text{stop when } U_{n+1} = U_n .
$$

In plain English: start from the bad states, keep adding every state that can step into the set, and represent each set by its finite basis. Compatibility guarantees $\mathrm{Pre}_\exists$ of an upward-closed set is upward closed (Lemma 1.16), so the iteration is a chain of upward-closed sets, and in a wqo such a chain cannot grow forever. Then $t_{bad}$ is coverable iff $s_0 \in U_\infty$ (Prop. 1.17).

The termination witness is worth noticing: a run that revisits a **bigger** state can be pumped forever, because the bigger state can replay the loop and stay ahead. That is a **[[Loop Bound Analysis|ranking argument]] in reverse**: a wqo has no infinite bad sequences, so any infinite run must contain a "good" pair.

### Running Example: A Lossy Channel and Higman's Lemma

One control automaton, one channel `c`, alphabet $\{a, b\}$. A configuration is (control state, channel word). Messages can be lost at any time.

| Transition | From | Action | To | Meaning |
| --- | --- | --- | --- | --- |
| $t_1$ | $p$ | `c!a` | $p$ | send `a` (append to the back) |
| $t_2$ | $p$ | `c!b` | $q$ | send `b`, switch to $q$ |
| $t_3$ | $q$ | `c?a` | $q$ | receive an `a` from the front |

Order: $(s, u) \le (s', v)$ iff $s = s'$ and $u \sqsubseteq v$. This is a wqo (finite set times Higman), and losses make the system compatible: a bigger channel can first lose its extra letters and then do what the smaller one did (reflexive-transitive compatibility). Initial configuration $(p, \varepsilon)$. Bad: any channel where an `a` sits **behind** a `b`, that is $\uparrow (q, ba)$.

Minimal predecessors for channel actions:
- **Send** `c!x` into $\uparrow(s', w')$: the minimal $w$ with $w \cdot x \sqsupseteq w'$ is $w'$ minus its last letter if that letter is $x$, else $w'$ itself.
- **Receive** `c?x` into $\uparrow(s', w')$: the minimal channel is $x \cdot w'$.

| Step | Expand | New minimal predecessors | Basis after |
| --- | --- | --- | --- |
| 0 | | | $(q, ba)$ |
| 1 | $(q, ba)$ | $t_2$ (send `b`): `ba` ends in `a`, so $(p, ba)$; $t_3$ (receive `a`): $(q, aba)$, subsumed by $(q, ba)$ | $(q, ba), (p, ba)$ |
| 2 | $(p, ba)$ | $t_1$ (send `a`): `ba` ends in `a`, so $(p, b)$, which subsumes $(p, ba)$ | $(q, ba), (p, b)$ |
| 3 | $(p, b)$ | $t_1$: `b` does not end in `a`, so $(p, b)$ again | fixpoint |

The fixpoint reads: "bad is reachable from $q$ with `ba` scattered in the channel, or from $p$ with any `b` already queued". The initial $(p, \varepsilon)$ is above neither, so the system is **safe**: no `a` can ever follow a `b`. Termination of this loop is Higman's lemma at work: every basis element added must be incomparable to the earlier ones, and words under $\sqsubseteq$ have no infinite bad sequence.

### Broadcast Protocols, Transfer and Reset Nets

Petri nets move a fixed number of tokens. Three extensions move or destroy **all** tokens in a place in one step:

| Model | Extra operation | Compatible? | Coverability | Other questions |
| --- | --- | --- | --- | --- |
| **Transfer net** | move all tokens from $p$ to $p'$ | yes | decidable (backward) | boundedness-related problems are easier than for reset nets ([Dufourd, Jančar, Schnoebelen](https://www.informatik.uni-hamburg.de/TGI/pnbib/d/dufourd_c1.html)) |
| **Broadcast protocol** | one process broadcasts, all others react at once (a transfer) | yes | decidable; safety via upward-closed sets ([EFM 1999](https://lics.siglog.org/1999/EsparzaFinkelMayr-OntheVerificationof.html)) | liveness and "has an infinite run" undecidable (same) |
| **Reset net** | set $p$ to zero | yes (resetting a bigger marking still gives a bigger one) | decidable, but not primitive recursive ([Schnoebelen 2010](https://link.springer.com/chapter/10.1007/978-3-642-15155-2_54)) | boundedness undecidable with three reset arcs, decidable with two resettable places ([DJS 1999](https://www.informatik.uni-hamburg.de/TGI/pnbib/d/dufourd_c1.html)); structural termination and structural boundedness undecidable ([Mayr](https://www.inf.ed.ac.uk/publications/report/1199.html)) |

The lesson is that **a zero test is fatal, but a reset is not**. A reset forgets how many tokens there were without asking, and forgetting is monotone. A zero test (as in Minsky machines) asks, and a bigger state would answer differently, so compatibility breaks.

Broadcast protocols are the bridge to parameterised verification: a protocol for $n$ identical processes, checked for every $n$ at once, is a single WSTS after counter abstraction (see [[Parameterized Verification and Counter Abstraction]] (planned)). The generalised Karp-Miller procedure does **not** terminate on transfer nets and broadcast protocols ([Blondin et al.](https://arxiv.org/pdf/1710.07258)), which is one reason backward algorithms dominate there.

### Forward Analysis with Ideals: Completions and Clovers

Backward search answers one query. Forward search computes a description of everything reachable, which you can query many times. For a WSTS the exact reachable set is usually not computable, but its **downward closure**, the *cover*, can be described: it is downward closed, so it is a finite union of ideals.

Finkel and Goubault-Larrecq made Karp-Miller work in general by **completing** the state space with its ideals ([Part I](https://arxiv.org/pdf/0902.1587)):

1. **Completion.** Replace $X$ by $\mathrm{Idl}(X)$, its ideals ordered by inclusion. For $\mathbb{N}^d$ this adds $\omega$; for words it adds products like $\{a,b\}^*$.
2. **Lub-acceleration.** If a sequence of transitions $g$ takes $x$ to something strictly bigger, jump straight to the limit $g^\infty(x) = \sup_n g^n(x)$, an ideal. This is the Karp-Miller $\omega$ move, generalised.
3. **Clover.** The finite set of maximal elements of the completed cover, $\mathrm{Clover}(s_0)$, always exists and represents the cover exactly ([Part II](https://arxiv.org/pdf/1208.4549), Prop. 3.7, 3.9).

The **Clover procedure** keeps adding accelerated successors until no successor escapes the current set. Facts from [Part II](https://arxiv.org/pdf/1208.4549):

- It is correct when it terminates (Thm. 5.5), and it terminates on strictly more systems than the generalised Karp-Miller tree (Prop. 5.6, a reset-net example).
- It terminates exactly on the systems that are (weakly or strongly) **clover-flattable**: cover-equivalent to a system without nested loops (Thm. 5.21 with Prop. 5.18). Petri nets qualify.
- Whether it terminates is **undecidable** in general (Prop. 5.8).
- Completion only behaves well for **$\omega^2$-WSTS**: the completion of a WSTS is again a complete WSTS iff the wqo is an $\omega^2$-wqo (Thm. 4.4). Rado's structure is a wqo whose completion has an infinite antichain (Prop. 4.2). All the common datatypes (naturals, products, sums, words, multisets, finite trees) are fine (Prop. 4.5).
- For lossy channel systems, the cover is always a simple regular expression, but it is **not computable** in general, because it would decide boundedness, which is undecidable for lossy channels (Prop. 4.6, citing Cécé, Finkel, Purushothaman Iyer 1996).

The analogy to [[Abstract Interpretation]] is close: ideals are an abstract domain that is **exact** for downward closures, and lub-acceleration is a widening that loses nothing for coverability. The price is that it may not terminate, and you cannot tell in advance.

### How Long Does It Take: Length Function Theorems

"Bad sequences are finite" gives termination but no bound. The fix is to look at **controlled** bad sequences: the $i$-th element has size at most $g^i(n)$ for a control function $g$ (the size growth per step of the algorithm). The **length function** $L_g(n)$ is the longest such bad sequence, and it bounds the number of iterations of the generic algorithms ([notes](https://www.irif.fr/~schmitz/teach/2016_esslli/lecturenotes.pdf), Ch. 2).

The bounds live in the **fast-growing hierarchy** $(\mathcal{F}_\alpha)$: $\mathcal{F}_2$ is elementary, $\bigcup_k \mathcal{F}_k$ is primitive recursive, $\mathcal{F}_\omega$ is Ackermann, and ordinal indices like $\omega^\omega$ go further (same, Ch. 2).

| wqo | Control | Length bound | Source |
| --- | --- | --- | --- |
| $\mathbb{N}^d$ (Dickson) | linear | $\mathcal{F}_d$, tight; $\mathcal{F}_\omega$ (Ackermann) if $d$ is part of the input | [Figueira et al., LICS 2011](https://arxiv.org/abs/1007.2989) |
| $\mathbb{N}^d \times \Gamma^p$ | in $\mathcal{F}_\gamma$ | $\mathcal{F}_{\gamma + d}$ | [notes](https://www.irif.fr/~schmitz/teach/2016_esslli/lecturenotes.pdf), Thm. 2.8 |
| $\Gamma_p^*$ (Higman, $p$ letters) | primitive recursive | $\mathcal{F}_{\omega^{p-1}}$, essentially tight | [Schmitz, Schnoebelen, ICALP 2011](https://arxiv.org/pdf/1103.4399) |

What that means for concrete problems:

| Problem | Complexity | Source |
| --- | --- | --- |
| VAS coverability | EXPSPACE (Rackoff), far below the generic bound | [[Vector Addition Systems and Coverability]]; [Lazić, Schmitz](https://link.springer.com/10.1007/978-3-319-24537-9_8) |
| Karp-Miller on $k$-dim VAS | time in $\mathcal{F}_{k+1}$ | [Figueira et al.](https://arxiv.org/abs/1007.2989), Sec. 7.3 |
| Reset nets, lossy counter machines: coverability, termination | not primitive recursive | [Schnoebelen, MFCS 2010](https://link.springer.com/chapter/10.1007/978-3-642-15155-2_54) |
| Lossy channel systems: reachability | $\mathcal{F}_{\omega^\omega}$-complete | [Schmitz, Schnoebelen](https://arxiv.org/pdf/1103.4399), with Chambart-Schnoebelen 2008 lower bound |
| TSO weak-memory reachability (Atig et al. 2010); MTL model checking; 1-clock timed automata universality | $\mathcal{F}_{\omega^\omega}$-complete | listed in [Schmitz, Schnoebelen](https://arxiv.org/pdf/1103.4399) |

Two readings. First, the generic algorithm is often wildly pessimistic: for VAS, Lazić and Schmitz show the backward algorithm itself runs within Rackoff's EXPSPACE bound, once you look at its sets through ideals ([RP 2015](https://link.springer.com/10.1007/978-3-319-24537-9_8)). Second, for lossy channels and resets the huge bounds are **real**: matching lower bounds exist.

For reset nets, an Ackermann upper bound follows from the Dickson row with $d$ as input, so their coverability sits at the Ackermann level; this last step is my reading of the bounds above, not a sentence from the sources I could open.

### Where Termination and Decidability Fail

| Failure | Example | What breaks |
| --- | --- | --- |
| **Not a wqo** | integers, rationals; divisibility | infinite descending chains or antichains, so no finite bases |
| **Not compatible** | zero tests; perfect (non-lossy) FIFO channels | a bigger state cannot match; Minsky machines and CFSMs are Turing-powerful ([Pachl](https://arxiv.org/pdf/cs/0306121)) |
| **Non-upward property** | exact reachability; "the channel is empty"; liveness | the target set is not upward closed, so the backward fixpoint does not apply; liveness and infinite behaviour are undecidable for broadcast protocols ([EFM 1999](https://lics.siglog.org/1999/EsparzaFinkelMayr-OntheVerificationof.html)) |
| **No effective pred-basis** | systems where predecessors of $\uparrow s$ cannot be computed | the backward algorithm cannot run although the fixpoint exists |
| **Forward acceleration diverges** | generalised Karp-Miller on transfer nets and broadcast protocols; Clover on non-flattable systems | forward tree or Clover never closes ([Blondin et al.](https://arxiv.org/pdf/1710.07258); [Part II](https://arxiv.org/pdf/1208.4549)) |
| **Cover not computable** | lossy channel systems | covers exist and are regular, but computing them would decide boundedness ([Part II](https://arxiv.org/pdf/1208.4549), Prop. 4.6) |
| **Structural questions** | structural termination of lossy counter machines; boundedness of reset nets | undecidable ([Mayr](https://www.inf.ed.ac.uk/publications/report/1199.html); [DJS 1999](https://www.informatik.uni-hamburg.de/TGI/pnbib/d/dufourd_c1.html)) |
| **Wqo too weak for completion** | Rado's structure | completion is not a wqo, so forward analysis loses its footing ([Part II](https://arxiv.org/pdf/1208.4549), Prop. 4.2) |

The pattern: WSTS theory gives you **upward-closed** questions for free and almost nothing else. The [[Vector Addition Systems and Coverability|Petri net reachability]] result (decidable, Ackermann-complete) needs entirely different, model-specific machinery.

```mermaid
flowchart TD
    A["Infinite-state model"] --> B{"wqo on states?"}
    B -- no --> X["No WSTS guarantees"]
    B -- yes --> C{"Steps compatible?<br/>(no zero tests, losses allowed)"}
    C -- no --> X
    C -- yes --> D["WSTS"]
    D --> E{"Effective pred-basis?"}
    E -- yes --> F["Coverability decidable<br/>(backward fixpoint)"]
    D --> G{"Finitely branching,<br/>computable Post?"}
    G -- yes --> H["Termination decidable"]
    D --> I{"Strict compatibility,<br/>omega^2-wqo, flattable?"}
    I -- yes --> J["Forward cover (Clover) computable"]
    F --> K["Cost: length function theorems<br/>F_d, F_omega, F_omega^omega"]
```

### Why a Compiler Person Should Care

- **Termination proofs are wqo arguments.** A disjunctive termination argument (a set of transition invariants, each well-founded) is a Dickson-style argument, and with linear ranking functions it bounds loop iterations at level $\mathcal{F}_{k+1}$ for $k$ invariants ([Figueira et al.](https://arxiv.org/abs/1007.2989), Sec. 7.1). That is the theory behind the ranking-function methods in [[Loop Bound Analysis]], and it explains why a termination proof does not imply a usable complexity bound.
- **Weak memory is a channel system.** Under TSO each thread's stores sit in a FIFO buffer; Atig, Bouajjani, Burckhardt and Musuvathi showed state reachability decidable for TSO and PSO, undecidable once read-read/write relaxations are added, and repeated reachability undecidable for all of them ([POPL 2010](https://www.microsoft.com/en-us/research/publication/on-the-verification-problem-for-weak-memory-models/)). The decidable cases are $\mathcal{F}_{\omega^\omega}$-complete ([Schmitz, Schnoebelen](https://arxiv.org/pdf/1103.4399)). See [[Concurrency Memory Models]] for the models themselves.
- **Fixpoints without widening.** The backward algorithm is a [[Dataflow Analysis]] over an infinite-height lattice that still terminates, because the wqo forbids infinite strictly increasing chains of upward-closed sets. It is a clean example of when a static analysis can be exact on an infinite domain.
- **Message-passing and actor runtimes.** Counter abstractions of Erlang and asynchronous programs land in Petri nets ([[Vector Addition Systems and Coverability]]); keeping mailbox order needs channel systems, which are decidable only if you accept losses.

---

## ***Where It Is Now***

---

*As of December 2026 the core theory is settled and textbook-level; new work pushes WSTS into probabilistic, stochastic, continuous and logical settings, and the ideal-based view is the standard way to present algorithms and bounds.*

- **Probabilistic WSTS (September 2026).** Faure, Finkel, Fougea and Ye define pWSTS (Markov chains whose underlying system is a WSTS, with no finite-branching assumption), covering probabilistic VAS and probabilistic lossy channel systems. Approximate quantitative coverability is solvable over bounded horizons, and over infinite horizons when the system is decisive; every stochastically monotone pWSTS is decisive for upward-closed targets; multi-type Galton-Watson processes fit the class ([arXiv 2609.26312](https://arxiv.org/abs/2609.26312), submitted September 22, 2026).
- **Stochastic WSTS (December 2025).** Aspnes adds a probabilistic scheduler and covers population protocols, chemical reaction networks and gossip models: closed systems reach or lose an upward-closed target in expected polynomial time, and phase clocks eventually fail ([arXiv 2512.20939](https://arxiv.org/pdf/2512.20939)). This links the theory to [[Gossip and Membership]]-style distributed protocols.
- **Continuous counters (November 2025).** Balasubramanian, Hague, Majumdar, Thinniyam and Zetzsche show that runs reaching a target with continuous counters form an effectively regular language, with an Ackermannian upper bound and a non-elementary lower bound on automaton size; since WSTS are closed under products with finite-state systems, coverability stays decidable for a WSTS extended with continuous counters, and the same holds for lossy channel systems ([arXiv 2511.21559](https://arxiv.org/html/2511.21559)).
- **Logic (April 2025).** Galatos, Greati, Ramanayake and St. John classify substructural logics with an underlying wqo in the fast-growing hierarchy, with many tight Ackermannian and hyper-Ackermannian bounds ([arXiv 2504.21674](https://arxiv.org/abs/2504.21674)); the relevance-logic example in the [Schmitz-Schnoebelen notes](https://www.irif.fr/~schmitz/teach/2016_esslli/lecturenotes.pdf) is the classic precursor.
- **Teaching and representation.** The Schmitz-Schnoebelen lecture notes (ESSLLI 2016) and the ideal-based algorithms of Goubault-Larrecq et al. ([arXiv 1904.10703](https://arxiv.org/abs/1904.10703)) are the reference presentations; the lossy-channel and VAS tools described in [[Vector Addition Systems and Coverability]] are the main practical implementations. I found no new general-purpose WSTS tool in 2025 to 2026 sources.

---

## ***Trade-offs & Open Problems***

---

*Generality against cost, backward against forward, and the gap between what the theory decides and what real programs need.*

| Choice | Gains | Costs |
| --- | --- | --- |
| Generic backward coverability | works for any WSTS with a pred-basis; basis is a readable proof | bounds from length functions can be Ackermannian or worse |
| Model-specific analysis (Rackoff for VAS) | tight bounds (EXPSPACE) | must be redone per model |
| Forward Clover / Karp-Miller | full cover, many queries | may not terminate; termination undecidable; needs $\omega^2$-wqo |
| Lossy abstraction of channels | decidability | over-approximates: real channels do not lose messages, so "safe" is sound but "unsafe" may be spurious |
| Resets and transfers instead of zero tests | still well-structured | reachability and boundedness can become undecidable |

- **Abstraction must preserve compatibility.** Turning a perfect channel into a lossy one, or a zero test into a reset, is an over-approximation that keeps safety proofs sound but can report false alarms; deciding when the extra behaviours are harmless is model specific.
- **The generic bounds are huge.** $\mathcal{F}_{\omega^\omega}$ is not a practical complexity, and it is tight for lossy channels ([Schmitz, Schnoebelen](https://arxiv.org/pdf/1103.4399)). Practical success depends on instances staying far from the worst case.
- **Beyond coverability.** Liveness, exact reachability and structural properties are often undecidable ([EFM 1999](https://lics.siglog.org/1999/EsparzaFinkelMayr-OntheVerificationof.html); [Mayr](https://www.inf.ed.ac.uk/publications/report/1199.html)). Repeated reachability under weak memory is undecidable ([Atig et al.](https://www.microsoft.com/en-us/research/publication/on-the-verification-problem-for-weak-memory-models/)).
- **Which forward analyses terminate.** Clover termination is characterised (flattability) but undecidable, so the practical question of when forward analysis will finish has no general answer ([Part II](https://arxiv.org/pdf/1208.4549)).
- **Quantitative extensions are new.** The 2025 to 2026 probabilistic and stochastic results give approximation schemes and expected-time bounds; exact quantitative questions and tool support are open ([arXiv 2609.26312](https://arxiv.org/abs/2609.26312)).

---

## ***Resources***

---

*Start with the lecture notes, then the founding papers, the ideal-based forward analysis, and the complexity results.*

**Textbook-level**
- Sylvain Schmitz and Philippe Schnoebelen, [Algorithmic Aspects of WQO Theory](https://www.irif.fr/~schmitz/teach/2016_esslli/lecturenotes.pdf), ESSLLI 2016 lecture notes (author's page).
- Parosh Aziz Abdulla, [Well (and Better) Quasi-Ordered Transition Systems](https://user.it.uu.se/~parosha/tutorials/bsl10.pdf), Bulletin of Symbolic Logic (author's copy).
- Alain Finkel and Philippe Schnoebelen, Well-structured transition systems everywhere!, Theoretical Computer Science 256, 2001 (DOI 10.1016/S0304-3975(00)00102-X).

**Founding papers**
- Abdulla and Jonsson, [Verifying Programs with Unreliable Channels](https://lics.siglog.org/1993/AbdullaJonsson-Verifyingprogramswi.html), LICS 1993.
- Abdulla, Čerāns, Jonsson, Tsay, [General Decidability Theorems for Infinite-State Systems](https://lics.siglog.org/1996/AbdullaCeransJonsso-Generaldecidability.html), LICS 1996.
- Esparza, Finkel, Mayr, [On the Verification of Broadcast Protocols](https://lics.siglog.org/1999/EsparzaFinkelMayr-OntheVerificationof.html), LICS 1999.
- Dufourd, Jančar, Schnoebelen, [Boundedness of Reset P/T Nets](https://www.informatik.uni-hamburg.de/TGI/pnbib/d/dufourd_c1.html), ICALP 1999 (Petri Nets Bibliography record with abstract).
- Richard Mayr, [Undecidable Problems in Unreliable Computations](https://www.inf.ed.ac.uk/publications/report/1199.html).
- Jan Pachl, [Reachability Problems for Communicating Finite State Machines](https://arxiv.org/pdf/cs/0306121), 1982 report.

**Ideals and forward analysis**
- Finkel and Goubault-Larrecq, [Forward Analysis for WSTS, Part I: Completions](https://arxiv.org/pdf/0902.1587) and [Part II: Complete WSTS](https://arxiv.org/pdf/1208.4549).
- Blondin, Finkel, Goubault-Larrecq, [Forward Analysis for WSTS, Part III: Karp-Miller Trees](https://arxiv.org/pdf/1710.07258).
- Goubault-Larrecq, Halfon, Karandikar, Narayan Kumar, Schnoebelen, [The Ideal Approach to Computing Closed Subsets in Well-Quasi-Orderings](https://arxiv.org/abs/1904.10703).
- Schnoebelen, [Ideal-Based Algorithms for the Symbolic Verification of Well-Structured Systems](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.MFCS.2017.85), MFCS 2017 invited talk.

**Complexity**
- Figueira, Figueira, Schmitz, Schnoebelen, [Ackermannian and Primitive-Recursive Bounds with Dickson's Lemma](https://arxiv.org/abs/1007.2989), LICS 2011.
- Schmitz and Schnoebelen, [Multiply-Recursive Upper Bounds with Higman's Lemma](https://arxiv.org/pdf/1103.4399), ICALP 2011.
- Schnoebelen, [Revisiting Ackermann-Hardness for Lossy Counter Machines and Reset Petri Nets](https://link.springer.com/chapter/10.1007/978-3-642-15155-2_54), MFCS 2010.
- Lazić and Schmitz, [The Ideal View on Rackoff's Coverability Technique](https://link.springer.com/10.1007/978-3-319-24537-9_8), RP 2015.

**Applications and recent work**
- Atig, Bouajjani, Burckhardt, Musuvathi, [On the Verification Problem for Weak Memory Models](https://www.microsoft.com/en-us/research/publication/on-the-verification-problem-for-weak-memory-models/), POPL 2010.
- Balasubramanian, Hague, Majumdar, Thinniyam, Zetzsche, [General Decidability Results for Systems with Continuous Counters](https://arxiv.org/html/2511.21559), arXiv 2025.
- Aspnes, [Stochastic Well-Structured Transition Systems](https://arxiv.org/pdf/2512.20939), arXiv 2025.
- Faure, Finkel, Fougea, Ye, [Quantitative Coverability for Probabilistic Well-Structured Transition Systems](https://arxiv.org/abs/2609.26312), arXiv 2026.
- Galatos, Greati, Ramanayake, St. John, [Complexities of Well-Quasi-Ordered Substructural Logics](https://arxiv.org/abs/2504.21674), arXiv 2025.

---

## ***Related Notes***

---

*The counter-based special case, the finite-state techniques it extends, and the compiler analyses that share its fixpoints and termination arguments.*

- [[Vector Addition Systems and Coverability]]: the Petri-net instance, with Dickson's lemma, Karp-Miller, backward minimal bases and tight bounds.
- [[Petri Net Structural Reductions and Invariants]]: linear-algebra pruning for (mostly bounded) Petri nets.
- [[Parameterized Verification and Counter Abstraction]] (planned): broadcast protocols and threshold automata for any number of processes.
- [[Symbolic Model Checking]] and [[Saturation and Decision Diagrams for State Spaces]]: finite-state fixpoints that WSTS generalise.
- [[Craig Interpolation in Synthesis and Verification]]: IC3, which has an adaptation to well-structured systems.
- [[LTL Model Checking and Büchi Automata]] (planned): liveness, which WSTS theory mostly cannot decide.
- [[Abstract Interpretation]] and [[Dataflow Analysis]]: fixpoints, widening and why wqo iteration terminates without it.
- [[Loop Bound Analysis]]: ranking functions and why termination proofs do not give bounds without length-function analysis.
- [[Concurrency Memory Models]]: TSO store buffers, whose verification problem is a channel-system problem.
- [[Formal Methods in Practice]]: model checking of distributed protocols.
- [[Gossip and Membership]]: gossip protocols, one of the classes stochastic WSTS cover.
