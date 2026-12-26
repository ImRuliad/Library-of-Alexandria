---
tags:
  - compilers
  - foundations
  - verification
  - automated-reasoning
  - theorem-proving
  - term-rewriting
status: complete
sources:
  - https://domino.mpi-inf.mpg.de/internet/reports.nsf/c125634c000710cec125613300585c64/c2de67aa270295ddc12560400038fcc3/$FILE/MPI-I-91-208.pdf
  - https://www.cs.yale.edu/homes/piskac/papers/2013HillenbrandETALHGMemorial.pdf
  - https://www.tcs.ifi.lmu.de/mitarbeiter/jasmin-blanchette/isasup.pdf
  - https://www.tcs.ifi.lmu.de/lehre/ws-2025-26/atp/slides11-completion.pdf
  - https://pure.mpg.de/pubman/item/item_3571489_1/component/file_3571490/978-3-031-38499-8_4.pdf
  - https://matryoshka-project.github.io/pubs/vukmirovic_phd_thesis.pdf
  - https://fm.csl.sri.com/SSFT23/VampireCookies.pdf
  - https://link.springer.com/content/pdf/10.1007/978-3-319-08867-9_46.pdf
  - https://www.uc.pt/en/congressos/ijcar2016/files/presentationIJCAR_Schulz
  - https://arxiv.org/pdf/2102.13564
  - https://arxiv.org/abs/2503.07792
  - https://arxiv.org/html/2503.07792v1
  - https://link.springer.com/chapter/10.1007/978-3-030-79876-5_23
  - https://link.springer.com/chapter/10.1007/978-3-031-30820-8_10
  - https://arxiv.org/abs/2510.18429v1
  - https://arxiv.org/html/2506.03030v3
  - https://smt-comp.github.io/2022/system-descriptions/Vampire.pdf
  - https://arxiv.org/abs/cs/0604054
  - https://cs.unm.edu/~mccune/papers/robbins
  - https://arxiv.org/html/2508.15856v1
  - https://arxiv.org/html/2605.21200v1
  - https://arxiv.org/html/2603.26342
  - https://rawsons.uk/michael/papers/CADE-2025.pdf
  - https://arxiv.org/pdf/1704.03391
  - https://tptp.org/CASC/J13/Proceedings.pdf
  - https://tptp.org/CASC/J13/SystemDescriptions.html
  - https://tptp.org/CASC/J13/WWWFiles/DivisionSummary1.html
  - https://tptp.org/CASC/J13/WWWFiles/ResultsSummary.html
  - https://tptp.org/CASC/30/WWWFiles/DivisionSummary1.html
  - https://program.floc26.org/Vampire-2026-07-24
created: 2026-12-25
updated: 2026-12-25
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Clauses, Refutation and Unification|Clauses, Refutation and Unification]]
    - [[#Term Orderings: Giving Equations a Direction|Term Orderings: Giving Equations a Direction]]
    - [[#Critical Pairs and Knuth-Bendix Completion|Critical Pairs and Knuth-Bendix Completion]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Superposition Rules|The Superposition Rules]]
    - [[#Worked Example: Store-to-Load Forwarding|Worked Example: Store-to-Load Forwarding]]
    - [[#Redundancy: The Licence to Delete|Redundancy: The Licence to Delete]]
    - [[#The Given-Clause Loop: Otter and DISCOUNT|The Given-Clause Loop: Otter and DISCOUNT]]
    - [[#Experiment: What Each Ingredient Buys|Experiment: What Each Ingredient Buys]]
    - [[#Choosing the Next Clause|Choosing the Next Clause]]
    - [[#Term Indexing|Term Indexing]]
    - [[#AVATAR: Handing the Case Splits to a SAT Solver|AVATAR: Handing the Case Splits to a SAT Solver]]
    - [[#Higher-Order Superposition|Higher-Order Superposition]]
    - [[#Superposition, SMT and E-Graphs Compared|Superposition, SMT and E-Graphs Compared]]
    - [[#Why a Compiler Person Should Care|Why a Compiler Person Should Care]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Superposition is a way of proving things about equations and "for all" statements by rewriting: orient every equation from big to small, overlap the rules to find new ones, and throw away anything the smaller facts already imply. Vampire, E and Zipperposition are all built on it, and it is what a hammer usually calls when it says "external prover".*

- **The setup.** Negate the goal, turn everything into clauses, and keep deriving consequences until the empty clause (a contradiction) appears. If nothing new can be derived first, the goal doesn't follow. Bachmair and Ganzinger's theorem: a saturated clause set "is consistent if and only if it does not contain the empty clause" ([1991 report](https://domino.mpi-inf.mpg.de/internet/reports.nsf/c125634c000710cec125613300585c64/c2de67aa270295ddc12560400038fcc3/$FILE/MPI-I-91-208.pdf)).
- **The idea that made it work.** A term ordering decides which side of an equation is bigger. Inferences only touch the biggest parts, and a clause that follows from smaller ones can be deleted without losing any proof.
- **The engine.** The *given-clause loop*: pick one waiting clause, simplify it, combine it with every clause already processed, repeat. Which clause to pick next is the choice that matters most.
- **Compared with SMT.** An [[SMT Quantifier Instantiation and Triggers|SMT solver]] guesses ground instances of quantified facts. A superposition prover never instantiates blindly: it computes with the variables still in place, using unification. That makes it strong on quantifiers and equality, and weak on arithmetic and on large ground case analysis.
- **As of December 2026**, Vampire won every division at the CASC-J13 competition in July. Its new version can let a neural network choose clauses, and it proved 381 of 400 first-order problems against 328 for the previous version ([results](https://tptp.org/CASC/J13/WWWFiles/DivisionSummary1.html)).

---

## ***The Problem***

---

*Equality is the most common relation in program reasoning and the hardest to automate naively. Two obvious approaches, adding equality axioms or replacing equals by equals everywhere, both drown in useless consequences.*

Suppose you know $x \cdot x = e$, plus the laws of a group, and want to show $a \cdot b = b \cdot a$. Every fact is an equation that holds for all values, and each can be applied left to right or right to left, at any position inside any term. From $e \cdot x = x$ read backwards you can grow $a$ into $e \cdot a$, then $e \cdot (e \cdot a)$, and so on for ever.

- **Axiomatize equality.** State that `=` is reflexive, symmetric, transitive, and respected by every function, then run a general prover. Transitivity alone lets any two equations combine.
- **Paramodulation** (1969) builds the replacement of equals by equals into the inference rule. It removes the axioms, but unrestricted it still rewrites in both directions and into every position.

Both are correct in principle, and hopeless in practice without restrictions. Superposition is paramodulation with enough ordering restrictions to make it behave like a rewriting engine, plus a proof that the restrictions don't lose anything.

The word *saturation* has three meanings in this vault, so to be clear:

| Term | What is being saturated | Stops when |
|---|---|---|
| **Saturation theorem proving** (this note) | A set of clauses, under inference rules | The empty clause appears, or every new inference is redundant |
| [[E-Graphs and Equality Saturation\|Equality saturation]] | An e-graph of ground terms, under rewrite rules | No rule adds a new equality |
| [[Saturation and Decision Diagrams for State Spaces\|Saturation on decision diagrams]] | A set of reachable states, one variable level at a time | No event adds a state |

---

## ***Foundations***

---

*You need three things: how a proof becomes a search for a contradiction, how an ordering gives every equation a direction, and how two rules that overlap give birth to a third.*

### Clauses, Refutation and Unification

---

*Provers work on clauses, not on formulas as people write them, and they always try to refute rather than prove. Unification is what lets them reason about all values at once.*

- A **literal** is an equation $s \approx t$ or a disequation $s \not\approx t$. A predicate `P(x)` is encoded as the equation $P(x) \approx \top$, so equality is the only relation needed.
- A **clause** is an "or" of literals, with its variables read as "for all". Existential quantifiers are replaced by fresh function symbols (*Skolemization*).
- A **refutation** starts from the axioms and the *negated* goal, and ends in the **empty clause** $\bot$, an "or" of nothing, which is false.
- **Unification** finds the most general substitution that makes two terms identical. Unifying $f(x, b)$ with $f(a, y)$ gives $\{x \mapsto a,\ y \mapsto b\}$. [[Type Systems and Inference|Type inference]] uses the same algorithm.

First-order logic is only semi-decidable. If the goal follows, a fair prover finds the proof eventually; if it doesn't, the prover may run for ever.

### Term Orderings: Giving Equations a Direction

---

*The ordering is the most important parameter of the calculus. It decides which way each equation runs, which literals may take part in an inference, and what counts as simpler.*

A **reduction ordering** $\succ$ compares terms so that there is no infinite descending chain, and so that the comparison survives putting both terms in the same context or applying the same substitution. If $l \succ r$, then rewriting with $l \to r$ always terminates.

The two standard families are the **Knuth-Bendix ordering (KBO)** and the **lexicographic path ordering (LPO)** ([Vukmirović's thesis](https://matryoshka-project.github.io/pubs/vukmirovic_phd_thesis.pdf) has a clear account of both). KBO gives every symbol a weight and works like this:

$$
s \succ_{\text{KBO}} t \quad\text{if every variable occurs in } s \text{ at least as often as in } t, \text{ and } w(s) > w(t) \text{ or } (w(s) = w(t) \text{ and a tie-break favours } s)
$$

*In words: the heavier term is bigger; if they weigh the same, compare the head symbols by a fixed precedence, then the arguments from left to right. The variable condition makes sure the answer stays true whatever the variables stand for.* (This leaves out a corner case for weight-zero symbols.)

Some equations can't be oriented. $x \cdot y \approx y \cdot x$ is its own mirror image, so neither side can be bigger for all values. Specific instances can still be oriented, and that is enough: "If an equation cannot be oriented, we can still use orientable instances for rewriting" ([LMU lecture](https://www.tcs.ifi.lmu.de/lehre/ws-2025-26/atp/slides11-completion.pdf)).

### Critical Pairs and Knuth-Bendix Completion

---

*Completion is superposition restricted to plain equations, and it is the easiest way to see what the calculus does. It turns a set of equations into a set of rewrite rules that always give one answer.*

If two rules can both rewrite the same term, the two results must be equal. That pair of results is a **critical pair**. Completion orients each equation, computes critical pairs, simplifies them, and keeps the ones that don't collapse to $s \approx s$. If it stops, two terms are equal under the original equations exactly when they rewrite to the same normal form.

The classic example is a group, with only a left identity and a left inverse. Here is the trace of a small completion program I wrote for this note (about 170 lines of Python, KBO with $i$ highest in precedence; `i(x)` is the inverse, and the brackets name the two rules that overlapped). It stopped after 161 critical pairs with 10 rules left. Excerpt:

```text
  1. (ex) = x                    [axiom]
  2. (i(x)x) = e                 [axiom]
  3. ((xy)z) = (x(yz))           [axiom]
  4. (i(x)(xy)) = y              [2,3]
  ...
 16. i(i(x)) = x                 [10,4]
  6. (xe) = x                    [2,4, then rewritten by 16]
 31. (xi(x)) = e                 [16,2]
 32. (x(i(x)y)) = y              [16,4]
 38. i((xy)) = (i(y)i(x))        [4,34]
```

Rule 4 shows an overlap. The term $(i(x) \cdot x) \cdot y$ can be rewritten by rule 2 to $e \cdot y$, which is $y$, or by rule 3 to $i(x) \cdot (x \cdot y)$. So those two are equal. The right identity (6), the right inverse (31) and the inverse of a product (38) were never stated; they fell out. The ten final rules are 1, 2, 3, 4, 6, 16, 31, 32, 38 and $i(e) = e$, and they decide every equation that holds in all groups.

---

## ***How We Got Here***

---

*Two lines of work met around 1990: resolution provers, which handled logic but not equality, and completion, which handled equality but not logic. The rest of the history is engineering, then a SAT solver in the loop, then machine learning.*

```mermaid
timeline
    title From resolution to neural clause selection
    1965 : Robinson's resolution
    1969 : Paramodulation (Robinson and Wos)
    1970 : Knuth-Bendix completion
    1988 : Otter and the given-clause loop
    1990 to 1994 : Superposition (Bachmair and Ganzinger)
    1994 : SPASS started, later E and Vampire
    1996 : EQP settles the Robbins problem
    2014 : AVATAR puts a SAT solver inside Vampire
    2021 : Superposition for full higher-order logic
    2024 : Modular formalization in Isabelle/HOL
    2026 : Vampire 5.0.1 enters CASC with neural guidance
```

**Two halves (1965 to 1970).** Resolution gave first-order logic a single rule that a machine could apply. Paramodulation added equality to it, and in 1970 Knuth and Bendix showed how to convert "a set of equations into an equivalent convergent rewrite system".

**Joining them (1980s to 1994).** Several groups found ordering restrictions for paramodulation that kept it complete. Bachmair and Ganzinger showed that all of the known restrictions could be imposed at once, and called the result superposition. Their proof builds a model out of a saturated clause set, and that construction also gave the general notion of redundancy ([Hillenbrand et al., memorial survey](https://www.cs.yale.edu/homes/piskac/papers/2013HillenbrandETALHGMemorial.pdf)). The same survey calls SPASS, started in 1994, the first high-speed implementation, followed by E and Vampire.

**A famous proof (1996).** On October 10, 1996, William McCune's equational prover EQP settled the Robbins problem, showing that every Robbins algebra is Boolean. The successful search took about 8 days and 30 MB of memory, using paramodulation with associativity and commutativity built into unification ([McCune](https://cs.unm.edu/~mccune/papers/robbins)).

**Modern provers (2014 onward).** AVATAR moved propositional case analysis into a SAT solver. Higher-order superposition removed the need to encode λ-terms away. ENIGMA, Deepire and their successors learned to choose clauses from past proofs.

---

## ***How It Works***

---

*First the inference rules, then the rule for deleting clauses, then the loop that runs them. The experiment in the middle shows how much each ingredient matters on a problem small enough to follow by hand.*

### The Superposition Rules

---

*Three rules generate new clauses. Only the first does real work; the other two handle a clause on its own. The side conditions are what separates this from paramodulation.*

Write $s[u]$ for a term with $u$ somewhere inside it, $\bowtie$ for either $\approx$ or $\not\approx$, and $\sigma$ for the most general unifier.

**Superposition**, the main rule:

$$
\frac{D' \lor t \approx t' \qquad E' \lor s[u] \bowtie s'}{(D' \lor E' \lor s[t'] \bowtie s')\,\sigma} \qquad \sigma = \text{mgu}(t, u),\ u \text{ not a variable}
$$

*In words: if one clause says $t$ equals $t'$ (or else $D'$), and another contains something that matches $t$, replace it there, and carry both "or else" parts along.*

**Equality resolution** removes a disequation that can be made false, and **equality factoring** merges two equations with a common side:

$$
\frac{C' \lor s \not\approx s'}{C'\sigma}\ \ \sigma = \text{mgu}(s, s') \qquad\qquad \frac{C' \lor u' \approx v' \lor u \approx v}{(C' \lor v \not\approx v' \lor u \approx v')\,\sigma}\ \ \sigma = \text{mgu}(u, u')
$$

*In words, for the first: "$x \ne a$, or $C'$" lets you take $x = a$, which leaves $C'$.*

The side conditions, after applying $\sigma$:

1. **Rewrite downwards.** $t'$ must not be bigger than or equal to $t$, and $s'$ must not be bigger than or equal to $s[u]$. So the equation is used big side to small side, and only on the big side of the target.
2. **Only the biggest literal.** Each literal used must be maximal in its clause, or be a negative literal picked by a **selection function**. The calculus stays complete for an arbitrary choice of negative literals.
3. **Not into variables.** $u$ must be a real subterm. Rewriting inside something a variable stands for is never needed.

These conditions are the whole trick. On clauses that are single equations, the superposition rule is exactly the critical pair computation from completion.

### Worked Example: Store-to-Load Forwarding

---

*A compiler wants to replace a load by a value stored earlier, across another store to a different address. This derivation was done by hand for this note, not produced by a prover.*

Memory is an array with the two usual axioms. The second is a clause with two literals, "either the addresses are equal or the write doesn't matter":

$$
\begin{aligned}
(1)\quad & \text{load}(\text{store}(m, i, v), i) \approx v \\
(2)\quad & i \approx j \ \lor\ \text{load}(\text{store}(m, i, v), j) \approx \text{load}(m, j)
\end{aligned}
$$

The program stores 1 at $p$, stores 2 at $q$, then loads $p$. We know $p \ne q$ and claim the load gives 1. Negated:

$$
(3)\quad p \not\approx q \qquad\qquad (4)\quad \text{load}(\text{store}(\text{store}(m_0, p, 1), q, 2), p) \not\approx 1
$$

| Step | Clause | From |
|---|---|---|
| 5 | $q \approx p \ \lor\ \text{load}(\text{store}(m_0, p, 1), p) \not\approx 1$ | Superpose (2) into (4), with $i \mapsto q,\ j \mapsto p$ |
| 6 | $q \approx p \ \lor\ 1 \not\approx 1$ | Rewrite 5 with (1) |
| 7 | $q \approx p$ | $1 \not\approx 1$ is false, drop it |
| 8 | $p \not\approx p$ | Rewrite (3) with 7, taking $q \succ p$ |
| 9 | $\bot$ | Equality resolution |

Two things to notice. The condition $q \approx p$ was carried along as a side literal and settled at the end, which is how the calculus does conditional rewriting. And no one supplied a trigger or an instance: unification found $i \mapsto q$ on its own. The fact $p \ne q$ would come from [[Pointer and Alias Analysis]]; an SMT solver would settle the same goal with its array theory.

### Redundancy: The Licence to Delete

---

*Generating clauses is easy. A prover survives by deleting them, and redundancy is the theorem that says when deletion is safe.*

A ground clause is redundant in a set $N$ if it "is entailed by clauses in N that are smaller" than it ([Desharnais et al.](https://www.tcs.ifi.lmu.de/mitarbeiter/jasmin-blanchette/isasup.pdf)). A clause with variables is redundant if all its ground instances are. An *inference* is redundant when its conclusion already follows from clauses smaller than its biggest premise. **Saturated** means that every remaining inference is redundant.

Full redundancy is undecidable, so provers check cheap special cases:

| Rule | What it does | Example |
|---|---|---|
| **Demodulation** (rewriting) | Replace a clause by its simplified form, using a unit equation | $P(e \cdot a)$ becomes $P(a)$ using $e \cdot x \approx x$ |
| **Subsumption** | Delete a clause that is an instance of another, perhaps with extra literals | $P(x)$ deletes $P(a) \lor Q$ |
| **Tautology deletion** | Delete a clause that is always true | $s \approx s \lor C$ |
| **Subsumption resolution** | Remove one literal, when another clause shows it can't help | $P(x)$ and $\lnot P(a) \lor Q$ give $Q$ |

"Forward" means simplifying a new clause with the old ones. "Backward" means simplifying the old ones with a new clause.

### The Given-Clause Loop: Otter and DISCOUNT

---

*Every saturation prover runs the same loop over two sets of clauses. The two classic variants differ in one decision: do the waiting clauses take part in simplification?*

```mermaid
flowchart LR
    I["axioms and<br/>negated goal"] --> P[("passive<br/>waiting")]
    P -->|"pick the<br/>given clause"| G["given clause"]
    G --> S["simplify with active"]
    S -->|"redundant"| D["delete"]
    S -->|"empty clause"| W["proof found"]
    S --> A[("active<br/>processed")]
    A -->|"infer: given clause<br/>with all of active"| N["new clauses"]
    N --> F["simplify,<br/>drop redundant ones"]
    F --> P
    P -.->|"empty"| X["saturated:<br/>no proof exists"]
```

*Invariant: every non-redundant inference between two active clauses has already been done.* So when passive runs out, the active set is saturated.

| | Otter loop | DISCOUNT loop |
|---|---|---|
| **Simplifies with** | Active and passive clauses | Active clauses only |
| **Passive set** | Kept simplified | "treats the passive set as passive": a pool to choose from, nothing more |
| **Finds a contradiction** | As early as possible, since even waiting clauses are used | Only when the right clause is picked |
| **Cost per step** | Grows with the huge passive set | Stays low |
| **Used by** | Otter (1988); available in Vampire | E, Zipperposition, Twee; available in Vampire |

The definitions follow [Blanchette, Qiu and Tourret](https://pure.mpg.de/pubman/item/item_3571489_1/component/file_3571490/978-3-031-38499-8_4.pdf), who proved four such loops correct in Isabelle/HOL. The DISCOUNT loop is named after a system for distributing proof tasks.

Vampire adds a third variant, the **limited resource strategy**: "try to approximate which clauses are unreachable by the end of the time limit and remove them from the search space" ([Vampire tutorial slides](https://fm.csl.sri.com/SSFT23/VampireCookies.pdf)). That gives up completeness on paper to finish more proofs in practice.

### Experiment: What Each Ingredient Buys

---

*The same toy prover as above, on the classic problem "if every element of a group is its own inverse, the group is commutative". The numbers are from my script and say nothing about real provers' speed, but the pattern is the real one.*

Each cell is the number of equations generated before the proof. "None" means no proof before the cap of 300,000 equations or 40 seconds. All settings drop exact duplicates and instances of known equations.

| Setting | Oldest first | Smallest first | 1 old to 5 small |
|---|---|---|---|
| No ordering, no rewriting (plain paramodulation) | None | 46,653 | 27,548 |
| Ordering, no rewriting | None | None | None |
| Ordering, rewrite new equations | 925 | 78 | 111 |
| Ordering, rewrite new and old equations | 466 | 70 | 102 |

- **Simplification is what matters.** Rewriting cuts the work by a factor of several hundred.
- **Ordering alone doesn't help.** In this test it even did worse than no restriction. Its value is that it makes rewriting and deletion *safe*, and those do the pruning.
- **Oldest first is poor but fair.** Preferring small equations is far better here.

The proof found with the mixed strategy, cut down to the steps it needs:

```text
  1. (ex) = x             [axiom]
  4. (xx) = e             [axiom]
  3. ((xy)z) = (x(yz))    [axiom]
  6. (x(xy)) = y          [4,3]
  8. (xe) = x             [4,6]
 10. (x(y(x(yz)))) = z    [6,3]
 17. (x(yx)) = y          [4,10]
 25. (xy) = (yx)          [17,6]
```

Step 25 overlaps the last two: $x(x(yx))$ is $yx$ by rule 6, and $xy$ by rule 17.

### Choosing the Next Clause

---

*Only one clause leaves the waiting set per step, and most picks are wasted. This is the choice point where heuristics, and now neural networks, make the biggest difference.*

The standard scheme keeps two queues, one by **age** (oldest first) and one by **weight** (fewest symbols first), and alternates in a fixed ratio. Weight finds short proofs quickly. Age guarantees fairness, so no clause waits for ever.

Schulz and Möhrmann measured this in E on 13,774 problems with a 300 s limit ([IJCAR 2016 slides](https://www.uc.pt/en/congressos/ijcar2016/files/presentationIJCAR_Schulz)):

| Clause selection | Problems solved |
|---|---|
| Oldest first | 4,930 (35.8%) |
| Best pure symbol counting | 5,340 (38.8%) |
| 10 by weight, 1 by age | 7,385 (53.6%) |
| Best heuristic evolved automatically | 8,423 (61.2%) |

They also found that about 80% of proofs that are found at all appear within one second, for every heuristic. That is why provers run a **schedule** of many short attempts with different settings rather than one long one.

**Learning it.** Label each clause in a finished run by whether it ended up in the proof, then train a model to spot the useful ones. The imbalance is severe. In one Vampire training set, 3.9 million clauses were selected and about 30 thousand appeared in a proof, under 1% ([Suda, 2021](https://arxiv.org/pdf/2102.13564)). ENIGMA did this for E. The recurring obstacle is speed, since every millisecond spent scoring is not spent inferring: without caching and lazy evaluation, that 2021 system would have spent 73% of its time in the network, and with them 33%.

The current version of the idea in Vampire runs one graph neural network over the input problem, then two small recursive networks that score each derived clause from its history and its syntax. It is trained by reinforcement learning on successful runs, and it solved 20% more unseen problems than the baseline under a short instruction limit ([Suda, 2025](https://arxiv.org/abs/2503.07792)). Compare [[ML-Guided Optimization]], where a compiler has the same problem of paying for the model inside the hot loop.

### Term Indexing

---

*The loop asks the same few questions millions of times: which stored terms match this one, unify with it, or contain it? Without an index, each question scans the whole clause set.*

| Question | Used for | Structure in E 3.5 |
|---|---|---|
| Which rule's left side matches this term? | Rewriting new clauses | Perfect discrimination trees, a trie over the symbols of a term |
| Which stored subterms unify with this one? | Superposition | Fingerprint indexing, comparing the symbols at a few sampled positions |
| Which old clauses can this new rule rewrite? | Backward rewriting | Fingerprint indexing |
| Which clause is a more general version of this one? | Subsumption | Feature vector indexing, comparing counts such as symbol occurrences |

The E column is from its [CASC-J13 description](https://tptp.org/CASC/J13/Proceedings.pdf). Vampire uses substitution trees and **code trees**, which compile a set of patterns into a small program and run it on the query term, the same trick that [[Pattern Matching Compilation]] uses and that Z3 uses for triggers ([[SMT Quantifier Instantiation and Triggers]]).

### AVATAR: Handing the Case Splits to a SAT Solver

---

*Superposition is bad at "either this or that" reasoning: long clauses multiply. AVATAR breaks clauses into independent pieces and lets a SAT solver decide which pieces to assume.*

If a clause falls into parts that share no variables, like $P(x) \lor Q(y)$, then one of the parts holds for all values. AVATAR gives each part a propositional name and works like this ([Voronkov, CAV 2014](https://link.springer.com/content/pdf/10.1007/978-3-319-08867-9_46.pdf)):

1. Send $[P(x)] \lor [Q(y)]$ to an incremental [[CDCL SAT Solving|SAT solver]].
2. The SAT solver returns a model, say $[P(x)]$ is true. The prover assumes the much shorter clause $P(x)$, tagged with that assertion.
3. Inferences collect the tags of their premises. If the empty clause appears with tags $[P(x)], [R]$, the clause $\lnot[P(x)] \lor \lnot[R]$ goes back to the SAT solver.
4. The solver finds a new model and the prover switches to it. Clauses whose tags are no longer true are set aside, not deleted.
5. When the SAT solver says "unsatisfiable", the whole problem is refuted.

On 6,892 unsatisfiable TPTP problems, the best setting without splitting solved 3,880 and AVATAR solved 4,716, including 421 that neither Vampire without AVATAR nor any other prover had solved. The structure is close to an SMT solver's, with the superposition prover in the place of the theory solver. If the SAT solver is swapped for an SMT solver, ground arithmetic can go to it as well.

### Higher-Order Superposition

---

*Proof assistants speak a logic with functions as values and λ-terms. For years provers needed those encoded away; now several handle them directly.*

The difficulty is that higher-order unification can have infinitely many answers and that λ-terms don't fit standard term orderings. The calculus for full higher-order logic keeps terms βη-normalized, applies superposition only at first-order-like positions, and adds extra rules for the rest, with a completeness proof ([Bentkamp et al., CADE 2021](https://link.springer.com/chapter/10.1007/978-3-030-79876-5_23)). [[Normalization by Evaluation]] covers the normalization side.

Two implementation styles exist:

- **Zipperposition** implements the calculus closely. Because an inference may have endless results, its loop stores *streams* of conclusions and takes a few at a time.
- **E** extended its first-order engine in a "pragmatic" and incomplete way. It solved 20% more higher-order TPTP problems than its λ-free predecessor, with no measurable slowdown on first-order ones ([TACAS 2023](https://link.springer.com/chapter/10.1007/978-3-031-30820-8_10)).

### Superposition, SMT and E-Graphs Compared

---

*Three technologies reason about equality, and compilers meet all three. They differ in whether variables stay in the terms and in whether anything is ever thrown away.*

| | Superposition prover | SMT solver | E-graph rewriting |
|---|---|---|---|
| **"For all" facts** | Kept as clauses with variables, combined by unification | Turned into ground instances, chosen by triggers or models | Rewrite rules, applied to ground terms by e-matching |
| **Equality** | Directed by an ordering; the big side is rewritten away | Congruence closure on ground terms | Both sides kept in one class |
| **Case analysis** | Weak alone, SAT solver through AVATAR | Core strength | None |
| **Arithmetic, bit-vectors** | Mostly axioms or a special calculus | Dedicated solvers ([[Linear Arithmetic in SMT Solvers]]) | Rewrite rules |
| **Needs hints?** | No triggers, but a schedule of strategies | Often triggers | Rule set and limits |
| **If there is no proof** | Usually runs for ever; sometimes saturates | Model for ground problems, else "unknown" | Reports what it reached |

Vampire's own SMT-COMP description draws the line the same way. It "deals directly with non-ground clauses", has no special handling for ground problems, and doesn't enter the quantifier-free divisions ([2022](https://smt-comp.github.io/2022/system-descriptions/Vampire.pdf)). The split isn't absolute. On some data-structure theories, such as records and lists, superposition provably terminates, so a general prover becomes a decision procedure, and E compared favourably with the solvers CVC and CVC Lite on such benchmarks ([Armando et al.](https://arxiv.org/abs/cs/0604054)).

### Why a Compiler Person Should Care

---

*You will rarely call Vampire from a compiler, but its ideas and its output turn up in several places near one.*

- **Completion runs inside the Swift compiler.** The Requirement Machine turns generic requirements into rewrite rules and completes them with Knuth-Bendix, to decide whether two type parameters are the same ([[Trait Solving]]). It has the textbook problem too: completion may not stop, so the compiler imposes limits.
- **It proves the lemmas behind verified code.** [[Hammers and Premise Selection|Sledgehammer, CoqHammer and LeanHammer]] send goals from [[Verified Compilers|compiler]] and kernel proofs to E, Vampire and Zipperposition.
- **It explains why rewrite order matters.** A peephole optimizer whose rules overlap without joining gives results that depend on rule order. Checking critical pairs finds those overlaps. Equality saturation is the other way out: keep both results.
- **It is an alternative to triggers.** Verification goals heavy in quantifiers and light on arithmetic are where a superposition prover complements an SMT solver ([[Proof Stability in Auto-Active Verifiers]]).

---

## ***Where It Is Now***

---

*As of December 25, 2026: one prover dominates the competition, learned clause selection has reached it, and the energy is going into checkable proofs and use from proof assistants.*

**CASC-J13** was held on July 27, 2026 at IJCAR in Lisbon. Problems solved ([summary](https://tptp.org/CASC/J13/WWWFiles/DivisionSummary1.html)):

| Division | Problems | Vampire 5.0.1 | Vampire 5.0 (2025 winner) | Best other |
|---|---|---|---|---|
| First-order theorems | 400 | **381** | 328 | E 3.5.1 and CSI_PP 1.0, 264 |
| Unit equality | 400 | **370** | 322 | Twee 2.7, 286 |
| Higher-order theorems | 400 | 352 | **354** | Zipperposition 2.1.9999, 347 |
| First-order non-theorems | 150 | **143** | not entered (4.8 solved 131) | iProver 3.9.4, 71 |

- **Neural guidance has arrived.** Vampire 5.0.1's description lists clause selection "based on Graph and Recursive Neural Networks", with networks trained on the TPTP library for the event, and says selection can be handed to the network entirely ([system descriptions](https://tptp.org/CASC/J13/SystemDescriptions.html)). The jump from 328 to 381 is large, but 5.0.1 changed other things as well, and I found no published breakdown. The team itself notes that performance on held-out problems was lower than on training problems.
- **Higher-order is close.** Zipperposition solved nearly as many as Vampire, and E beat both Vampire versions on problems without equality, 73 to 70 and 67 of 100 ([full results](https://tptp.org/CASC/J13/WWWFiles/ResultsSummary.html)). A new "optimistic" calculus that postpones expensive unification was published in October 2025, but the authors "have yet to implement it in a prover" ([Bentkamp et al.](https://arxiv.org/abs/2510.18429v1)).
- **Proofs you can check.** A 2026 export replays Vampire's first-order proofs in Lean, one theorem per inference, with AVATAR's SAT refutation checked by `bv_decide`. Lean accepted about 98% of 3,860 clause-form proofs and 85% of 3,897 proofs from full formulas ([Lean on Vampire Proofs](https://arxiv.org/html/2603.26342)). A separate 2025 check with SMT solvers found no unsound inference, apart from rediscovering one known arithmetic bug ([CADE 2025](https://rawsons.uk/michael/papers/CADE-2025.pdf)). CASC-J13 also scored proof *checkers*. This is the superposition side of the story in [[Kernel-Checked SMT Proofs in Proof Assistants]].
- **Mathematics at scale.** For the Equational Theories Project's 22,028,942 implications between 4,694 algebraic laws, Vampire settled all but 1,062. It proved every one that holds and refuted most of the rest, mainly with its finite model builder ([Janota, 2025](https://arxiv.org/html/2508.15856v1)). Machine proofs can be hard to read, so a 2026 tool shortens them: one 62-step Vampire proof that Terence Tao had asked to have explained came down to 20 steps ([Krympa](https://arxiv.org/html/2605.21200v1)).
- **More than pure logic.** Vampire now has a calculus for linear real arithmetic with quantifiers (ALASCA), extended to mixed integer-real problems, plus built-in induction ([The Vampire Diary, CAV 2025](https://arxiv.org/html/2506.03030v3)).
- **What the developers are working on.** The July 2026 Vampire workshop had talks on machine-learned clause selection, ProofAtlas (a new open-source prover with neural selection built in), and turning proofs from any prover into Lean ([program](https://program.floc26.org/Vampire-2026-07-24)).

---

## ***Trade-offs & Open Problems***

---

*Most of these come from one fact: the search space is infinite and the prover can't tell a slow proof from no proof.*

| Trade-off | One side | The other side |
|---|---|---|
| **Complete vs effective** | A complete strategy finds every proof eventually | Dropping clauses and using incomplete selection finds more proofs within a time limit |
| **Otter vs DISCOUNT** | More simplification, earlier contradictions | Cheaper steps, more of them |
| **Smart vs fast selection** | A neural score picks better clauses | A symbol count costs almost nothing |
| **Strong ordering vs goal direction** | Working from big terms to small prunes hard | The search is blind to the goal, so irrelevant axioms get saturated too |
| **One strategy vs a schedule** | Easy to understand and reproduce | Schedules win competitions, and are tuned on the benchmark library |

Open problems:

- **Irrelevant axioms.** Give a prover a whole library and it derives consequences of all of it. Filtering happens outside, in the [[Hammers and Premise Selection|premise selector]].
- **Associativity and commutativity.** $x \cdot y \approx y \cdot x$ can't be oriented, and together with associativity it generates huge numbers of equal clauses.
- **Theories with quantifiers.** Quantified formulas mixing arithmetic with free functions have no complete procedure, so every approach there is partial.
- **Debugging failure.** A timeout says nothing about whether the goal is false, an axiom is missing or the strategy was wrong. Finite model builders and saturation help only when a small counterexample exists or the set closes.
- **Trust.** Vampire is a large C++ program, roughly 194,000 lines in 2017, and testing had found unsound steps in preprocessing and in theory axioms ([Reger et al.](https://arxiv.org/pdf/1704.03391)). Skolemization, other preprocessing and induction are still the hardest steps to check independently.
- **Learning beyond the benchmark.** The models above are trained and tested on problems from the same public libraries. How well they carry over to verification goals, with different symbols and much larger contexts, is less clear.

---

## ***Resources***

---

*Start with the lecture notes, then the given-clause paper, which has the cleanest description of what provers do.*

**Learn it**

- Uwe Waldmann and Jasmin Blanchette, *Automated Theorem Proving* lecture notes, LMU Munich 2025/26 ([PDF](https://www.tcs.ifi.lmu.de/lehre/ws-2025-26/atp/paper.pdf)): completion in chapter 4, superposition in chapter 5. [Completion slides](https://www.tcs.ifi.lmu.de/lehre/ws-2025-26/atp/slides11-completion.pdf).
- [Vampire tutorial slides](https://fm.csl.sri.com/SSFT23/VampireCookies.pdf), SSFT 2023.
- Kovács and Voronkov, [First-Order Theorem Proving and Vampire](https://link.springer.com/doi/10.1007/978-3-642-39799-8_1), CAV 2013: the usual tutorial reference. I couldn't open the full text for this note.

**Theory**

- Bachmair and Ganzinger, [technical report MPI-I-91-208](https://domino.mpi-inf.mpg.de/internet/reports.nsf/c125634c000710cec125613300585c64/c2de67aa270295ddc12560400038fcc3/$FILE/MPI-I-91-208.pdf), 1991.
- Hillenbrand et al., [survey of Harald Ganzinger's work](https://www.cs.yale.edu/homes/piskac/papers/2013HillenbrandETALHGMemorial.pdf), 2013: good history.
- Desharnais et al., [A Modular Formalization of Superposition in Isabelle/HOL](https://www.tcs.ifi.lmu.de/mitarbeiter/jasmin-blanchette/isasup.pdf), ITP 2024.
- Blanchette, Qiu, Tourret, [Verified Given Clause Procedures](https://pure.mpg.de/pubman/item/item_3571489_1/component/file_3571490/978-3-031-38499-8_4.pdf), CADE 2023.
- Armando, Bonacina, Ranise, Schulz, [New Results on Rewrite-Based Satisfiability Procedures](https://arxiv.org/abs/cs/0604054).

**Provers and heuristics**

- Voronkov, [AVATAR](https://link.springer.com/content/pdf/10.1007/978-3-319-08867-9_46.pdf), CAV 2014.
- [The Vampire Diary](https://arxiv.org/html/2506.03030v3), CAV 2025.
- Vukmirović, [PhD thesis](https://matryoshka-project.github.io/pubs/vukmirovic_phd_thesis.pdf): E and Zipperposition from the inside.
- Schulz and Möhrmann, [clause selection heuristics](https://www.uc.pt/en/congressos/ijcar2016/files/presentationIJCAR_Schulz), IJCAR 2016 slides.
- Suda, [Improving ENIGMA-Style Clause Selection](https://arxiv.org/pdf/2102.13564), 2021, and [Efficient Neural Clause-Selection Reinforcement](https://arxiv.org/abs/2503.07792), 2025.

**Higher-order**

- Bentkamp et al., [Superposition for Full Higher-Order Logic](https://link.springer.com/chapter/10.1007/978-3-030-79876-5_23), CADE 2021.
- [Extending a High-Performance Prover to Higher-Order Logic](https://link.springer.com/chapter/10.1007/978-3-031-30820-8_10), TACAS 2023.

**Current results**

- CASC-J13 [proceedings](https://tptp.org/CASC/J13/Proceedings.pdf) and [results](https://tptp.org/CASC/J13/WWWFiles/DivisionSummary1.html); [CASC-30 results](https://tptp.org/CASC/30/WWWFiles/DivisionSummary1.html) (2025) for comparison.

---

## ***Related Notes***

---

*Who calls these provers, who competes with them, and where the same ideas appear in compilers.*

- [[CDCL SAT Solving]]: resolution without quantifiers, steered by conflicts.
- [[Hammers and Premise Selection]]: the main customer, and the filter that makes large libraries usable.
- [[SMT Quantifier Instantiation and Triggers]]: the other way to handle "for all" facts.
- [[E-Graphs and Equality Saturation]]: rewriting that keeps every form instead of the smallest.
- [[Kernel-Checked SMT Proofs in Proof Assistants]] and [[Proof Assistant Kernels]]: how an untrusted prover's result becomes a trusted theorem.
- [[Unsat Cores and Proof Production in SMT]] and [[Clausal Proof Checking for SAT]]: proof output from the neighbouring solver families.
- [[Effectively Propositional Logic and Decidable Fragments]]: a fragment with its own CASC division up to 2025.
- [[Nonlinear Arithmetic in SMT Solvers]]: Gröbner bases, completion for polynomials.
- [[Linear Arithmetic in SMT Solvers]]: what superposition provers lack and borrow.
- [[Craig Interpolation in Synthesis and Verification]] and [[Inductive Invariant Inference for Distributed Protocols]]: other uses of first-order proof search.
- [[Trait Solving]]: Knuth-Bendix completion in the Swift compiler.
- [[Term Rewriting and Knuth-Bendix Completion]] (planned): confluence, termination and completion in their own right.
- [[Type Systems and Inference]] and [[Pattern Matching Compilation]]: unification and matching in their compiler roles.
- [[Normalization by Evaluation]]: the βη-normalization that higher-order provers rely on.
- [[Loop Invariants and Hoare Logic]], [[Proof Stability in Auto-Active Verifiers]] and [[Verified Compilers]]: where the goals come from.
- [[Saturation and Decision Diagrams for State Spaces]]: the same word for a different algorithm.
- [[ML-Guided Optimization]]: learned heuristics under the same time pressure.
- [[Proof Complexity for Solver Builders]]: resolution's limits in the propositional case.
