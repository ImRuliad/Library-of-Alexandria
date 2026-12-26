---
tags:
  - compilers
  - frontier
  - verification
  - model-checking
  - bdd
  - fixpoints
  - temporal-logic
  - hardware
status: complete
sources:
  - https://lics.siglog.org/1990/BurchClarkeMcMillan-Symbolicmodelchecki.html
  - https://kilthub.cmu.edu/articles/journal_contribution/Symbolic_Model_Checking_10_sup_20_sup_States_and_Beyond/6610118
  - https://apps.dtic.mil/sti/pdfs/ADA250924.pdf
  - https://kilthub.cmu.edu/articles/journal_contribution/Symbolic_Model_Checking_with_Partitioned_Transition_Relations/6610106
  - https://www2.eecs.berkeley.edu/Pubs/TechRpts/1994/2508.html
  - https://www2.eecs.berkeley.edu/Pubs/TechRpts/1994/ERL-94-100.pdf
  - https://www.cs.columbia.edu/~sedwards/papers/brayton1996vis.pdf
  - https://fmv.jku.at/papers/BiereCimattiClarkeZhu-TACAS99.pdf
  - https://fmv.jku.at/bmc
  - https://www.acm.org/media-center/2008/february/acm-turing-award-honors-founders-of-automatic-verification-technology
  - https://www.cs.utexas.edu/~hunt/FMCAD/fmcad11/papers/inv3.pdf
  - https://plv.colorado.edu/papers/iictl-cav12.html
  - https://link.springer.com/content/pdf/10.1007/978-3-662-46681-0_61.pdf
  - https://ris.utwente.nl/ws/files/167913726/Dijk2019_Chapter_Multi_coreOn_The_FlySaturation.pdf
  - https://arxiv.org/abs/2505.11229v1
  - https://ssoelvsten.github.io/publications/2025.arXiv.pdf
  - https://nusmv.fbk.eu/articles/271/
  - https://nuxmv.fbk.eu/release-notes.html
  - https://nuxmv.fbk.eu/features.html
  - https://link.springer.com/10.1007/978-3-319-08867-9_22
  - https://stormchecker.org/documentation/background/engines.html
  - https://hwmcc.github.io/2025/hwmcc25slides.pdf
  - https://mcc.lip6.fr/2025/results.php
  - https://mcc.lip6.fr/2026/pdf/MCC-2026-results.pdf
  - https://projects.laas.fr/tina/manuals/tedd.html
  - https://arxiv.org/pdf/2602.03565
created: 2026-12-19
updated: 2026-12-25
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#States as Boolean Functions|States as Boolean Functions]]
    - [[#Image and Pre-Image|Image and Pre-Image]]
    - [[#CTL as Fixpoints|CTL as Fixpoints]]
    - [[#Worked Example: A Three-State Counter|Worked Example: A Three-State Counter]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Partitioned Transition Relations|Partitioned Transition Relations]]
    - [[#Early Quantification and Scheduling|Early Quantification and Scheduling]]
    - [[#Frontier Sets and Restrict|Frontier Sets and Restrict]]
    - [[#Fairness, Witnesses and Tools|Fairness, Witnesses and Tools]]
    - [[#Asynchronous Systems: Chaining, Saturation and LDDs|Asynchronous Systems: Chaining, Saturation and LDDs]]
    - [[#External Memory and Probabilistic Models|External Memory and Probabilistic Models]]
    - [[#BDDs Versus SAT|BDDs Versus SAT]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Symbolic model checking stores sets of states and the transition relation as [[Binary Decision Diagrams|BDDs]] instead of listing states one by one. Every temporal-logic question then becomes a fixpoint of BDD operations, and a set with $10^{20}$ states can fit in a few thousand nodes. It is how hardware model checking first became practical, and it still wins where the whole state space is wanted.*

- **The idea.** Encode a state as a bit vector $\vec{x}$. A set of states is a Boolean function $S(\vec{x})$, the transitions are a relation $T(\vec{x}, \vec{x}')$, and both are BDDs. Burch, Clarke, McMillan, Dill and Hwang used this to decide CTL, LTL satisfiability, observational equivalence and $\omega$-automata containment through one mu-calculus checker ([LICS 1990](https://lics.siglog.org/1990/BurchClarkeMcMillan-Symbolicmodelchecki.html); [CMU record](https://kilthub.cmu.edu/articles/journal_contribution/Symbolic_Model_Checking_10_sup_20_sup_States_and_Beyond/6610118)).
- **The core step.** One step forward is the **image** $\exists \vec{x}.\, S(\vec{x}) \wedge T(\vec{x}, \vec{x}')$. Reachability, CTL operators and fair cycles are all built from images and pre-images iterated to a fixed point.
- **The engineering.** Never build the full $T$. Split it into a conjunction (synchronous circuits) or disjunction (interleaved processes), quantify each variable as soon as no remaining part mentions it, and apply $T$ only to the **frontier** of newly found states ([McMillan's 1992 thesis](https://apps.dtic.mil/sti/pdfs/ADA250924.pdf); [Ranjan et al. 1994](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1994/ERL-94-100.pdf)).
- **Why it lost the crown.** BDDs need a good variable order and blow up on datapaths and multipliers. SAT-based bounded model checking ([TACAS 1999](https://fmv.jku.at/papers/BiereCimattiClarkeZhu-TACAS99.pdf)), interpolation and then IC3 took over large hardware safety checking. In HWMCC 2025 the bit-level safety track was won by rIC3 with 274 of 330 solved ([slides](https://hwmcc.github.io/2025/hwmcc25slides.pdf)).
- **Where it still wins, December 2026.** Building and counting whole state spaces of concurrent models: decision-diagram tool tedd placed first in the Model Checking Contest's StateSpace category in 2025 and was named again in 2026 ([MCC 2025](https://mcc.lip6.fr/2025/results.php); [MCC 2026](https://mcc.lip6.fr/2026/pdf/MCC-2026-results.pdf)). Also multi-core saturation in LTSmin and Sylvan, external-memory BDDs in Adiar (2025), structured probabilistic models in Storm, and the BDD engines that NuSMV and nuXmv still ship.

---

## ***The Problem***

---

*A system with $n$ bits of state has up to $2^n$ states, and an explicit model checker visits them one at a time. Symbolic model checking asks whether a set of states can be described compactly enough that the visit happens all at once.*

An explicit-state checker, like TLC in [[Formal Methods in Practice]], stores each reachable state in a hash table and expands it. That works for protocol models with millions of states. It does not work for a circuit with 100 latches, because every extra latch can double the state count. This is the **state explosion problem**, and it is the title of McMillan's thesis: *Symbolic Model Checking: An Approach to the State Explosion Problem* ([CMU-CS-92-131, May 1992](https://apps.dtic.mil/sti/pdfs/ADA250924.pdf)).

The thesis gives two clean cases. In a synchronous arbiter, the number of reachable states grows exponentially with the number of cells, but the transition relation grows linearly and run time fits a quadratic curve. In a distributed mutual exclusion (DME) circuit, the size of the largest intermediate BDD grows linearly for the synchronous model and quadratically for the interleaving one. The states explode; the description of the states does not.

That only works when the sets have structure a BDD can share. The same thesis warns that for a circuit computing its function serially, such as one rotating a number bit by bit or a serial multiplier, no variable order gives a compact BDD for the reachable states, so the method "cannot expect" to be efficient there. That limit is the reason SAT-based methods took over large hardware a decade later.

---

## ***Foundations***

---

*Four ideas carry the method: sets and relations are Boolean functions, the image is one conjunction and one quantification, every CTL operator is a least or greatest fixpoint of images, and a fixpoint is detected by pointer equality on canonical BDDs.*

### States as Boolean Functions

*Once a state is a bit vector, a set of states is just the predicate "is this vector in the set?", and a BDD stores that predicate.*

| Object | Explicit view | Symbolic view |
|---|---|---|
| State | one tuple of values | an assignment to $\vec{x} = (x_1, \dots, x_n)$ |
| Set of states $S$ | a hash table of tuples | characteristic function $S(\vec{x})$, a BDD |
| Transition relation | adjacency lists | $T(\vec{x}, \vec{x}')$ over current and next copies, a BDD |
| Union, intersection | merge tables | $S_1 \vee S_2$, $S_1 \wedge S_2$ (BDD Apply) |
| "Is the set empty?" | count entries | is the BDD the 0 leaf? |
| "Did the set change?" | compare tables | pointer comparison, since BDDs are canonical |

The last row is why BDDs, not arbitrary formulas, made this work: equality of two reduced ordered BDDs is a constant-time check (see [[Binary Decision Diagrams]]), so "nothing new was added" costs nothing.

### Image and Pre-Image

*Image moves a set one step forward; pre-image moves it one step back. Each is a conjunction followed by existential quantification, the relational product.*

$$
\mathrm{Img}(S)(\vec{x}') = \exists \vec{x}.\; S(\vec{x}) \wedge T(\vec{x}, \vec{x}')
\qquad
\mathrm{Pre}(S)(\vec{x}) = \exists \vec{x}'.\; T(\vec{x}, \vec{x}') \wedge S(\vec{x}')
$$

In plain English: the image is every state that some state in $S$ can step to; the pre-image is every state that can step into $S$. After an image, the result is over $\vec{x}'$ and is renamed back to $\vec{x}$. Adiar's 2025 paper writes these as $\mathrm{Next} = (\exists \vec{x}: S \wedge R)[\vec{x}'/\vec{x}]$ and $\mathrm{Prev} = \exists \vec{x}': S[\vec{x}/\vec{x}'] \wedge R$, and implements the renaming as a monotone shift $x_i \mapsto x_{i+\beta}$, which is cheap when current and next copies are interleaved in the variable order ([Sølvsten and van de Pol](https://ssoelvsten.github.io/publications/2025.arXiv.pdf)).

### CTL as Fixpoints

*Every CTL operator is a fixpoint of a monotone function built from EX. Least fixpoints compute "eventually", greatest fixpoints compute "forever".*

McMillan's thesis uses the Clarke-Emerson characterizations, with EX computed symbolically as a pre-image ([thesis, Theorem 2](https://apps.dtic.mil/sti/pdfs/ADA250924.pdf)):

$$
\begin{aligned}
\mathrm{EX}\,p &= \exists \vec{x}'.\, T(\vec{x}, \vec{x}') \wedge p(\vec{x}') \\
\mathrm{EF}\,p &= \mu Y.\; p \vee \mathrm{EX}\,Y \\
\mathrm{E}[q \;\mathrm{U}\; p] &= \mu Y.\; p \vee (q \wedge \mathrm{EX}\,Y) \\
\mathrm{EG}\,p &= \nu Y.\; p \wedge \mathrm{EX}\,Y
\end{aligned}
$$

In plain English:

- **EF p** ("$p$ is reachable from here"): start with the $p$ states and keep adding predecessors until nothing changes. $\mu$ means start from the empty set and grow.
- **E[q U p]**: the same, but only through $q$ states.
- **EG p** ("some path stays in $p$ forever"): start from all states and keep removing those with no successor still in the set. $\nu$ means start from everything and shrink.
- The universal operators come from duality, for example $\mathrm{AG}\,p = \neg \mathrm{EF}\,\neg p$.

A property holds for the system when every initial state is in the computed set. Because $\mathrm{EX}$ is monotone and the state space is finite, each iteration terminates. This is the same iterate-to-a-fixpoint loop as [[Dataflow Analysis]] and [[Abstract Interpretation]], but over exact sets of states instead of abstract lattice values.

### Worked Example: A Three-State Counter

*A two-bit counter that cycles $00 \to 01 \to 10 \to 00$ shows forward reachability with frontiers, backward EF, and the greatest fixpoint EG on four states small enough to check by hand.*

State bits are $x_1 x_0$. The next-state functions are

$$
x_0' = \neg x_0 \wedge \neg x_1 \qquad x_1' = x_0
$$

so $T = (x_0' \leftrightarrow \neg x_0 \wedge \neg x_1) \wedge (x_1' \leftrightarrow x_0)$. State $11$ steps to $10$ but nothing steps to $11$. The property is $\mathrm{AG}\,\neg(x_1 \wedge x_0)$: the counter never shows $11$. The sets below were checked by enumeration in a short Python script; no BDD package was run.

**Forward reachability with frontiers.** $R_0 = F_0 = \{00\}$, then $F_{i+1} = \mathrm{Img}(F_i) \setminus R_i$ and $R_{i+1} = R_i \cup F_{i+1}$.

| Step | Frontier $F_i$ | Reached $R_i$ | BDD for $R_i$ |
|---|---|---|---|
| 0 | $\{00\}$ | $\{00\}$ | $\neg x_1 \wedge \neg x_0$ |
| 1 | $\{01\}$ | $\{00, 01\}$ | $\neg x_1$ |
| 2 | $\{10\}$ | $\{00, 01, 10\}$ | $\neg(x_1 \wedge x_0)$ |
| 3 | $\emptyset$ | unchanged | fixpoint: $R_3$ is the same node as $R_2$ |

Image of $\{00\}$ by hand: $\exists x_1, x_0.\; \neg x_1 \wedge \neg x_0 \wedge T$ sets $x_0 = x_1 = 0$, so $x_0' = 1$ and $x_1' = 0$, giving $01$. The reached set never meets $x_1 \wedge x_0$, so the property holds.

**Backward, the same question.** $\mathrm{EF}(x_1 \wedge x_0) = \mu Y.\, (x_1 \wedge x_0) \vee \mathrm{EX}\,Y$. Start with $Y = \{11\}$; its pre-image is empty, so the fixpoint is $\{11\}$. The initial state $00$ is not in it, so $\mathrm{AG}\,\neg(x_1 \wedge x_0)$ holds. Backward search never needed the reachable states.

**Greatest fixpoint.** $\mathrm{EG}\,\neg(x_1 \wedge x_0)$ starts from all four states and removes $11$ (it violates $p$). The other three each have a successor in the set, so the fixpoint is $\{00, 01, 10\}$ after one pass.

```mermaid
flowchart LR
    I([init]) --> R0["R := I, F := I"]
    R0 --> IMG["N := Img(F)"]
    IMG --> NEW["F := N and not R"]
    NEW --> EMPTY{"F is the 0 leaf?"}
    EMPTY -- no --> ADD["R := R or F; check R against bad states"]
    ADD --> IMG
    EMPTY -- yes --> DONE([R is the reachable set])
```

---

## ***How We Got Here***

---

*Model checking was invented around 1981 with explicit state graphs. In 1990 BDDs made it symbolic, and for a decade the work was making images cheaper. From 1999 SAT took over large hardware, and decision diagrams moved to concurrent and structured models, multi-core and external memory.*

```mermaid
timeline
    1981 : Clarke and Emerson, and independently Sifakis, found model checking
    1986 : Bryant, ordered BDDs
    1990 : Burch, Clarke, McMillan, Dill, Hwang, symbolic model checking (LICS)
    1991 : Burch, Clarke, Long, partitioned transition relations
    1992 : McMillan thesis and SMV, errors found in the Gigamax protocol
    1994 : Hojati et al. and Ranjan et al., quantification scheduling
    1996 : VIS from Berkeley and Colorado
    1999 : Biere et al., Symbolic Model Checking without BDDs
    2008 : Turing Award for model checking, symbolic model checking cited
    2011 : IC3 framed against monolithic BDD methods
    2014 : nuXmv, successor to NuSMV
    2015 : LTSmin with Sylvan multi-core decision diagrams
    2019 : multi-core on-the-fly saturation
    2025 : Adiar relational product in external memory
         : tedd first in MCC StateSpace
```

| Year | Who | What changed |
|---|---|---|
| 1981 | Clarke and Emerson; Sifakis | Founding model checking papers, written independently ([ACM](https://www.acm.org/media-center/2008/february/acm-turing-award-honors-founders-of-automatic-verification-technology)). |
| 1990 | Burch, Clarke, McMillan, Dill, Hwang | "Symbolic model checking: $10^{20}$ states and beyond" (LICS 1990): a mu-calculus checker over BDDs, giving decision procedures for CTL, LTL satisfiability, observational equivalence and $\omega$-automata containment, shown on a synchronous pipeline ([LICS](https://lics.siglog.org/1990/BurchClarkeMcMillan-Symbolicmodelchecki.html); [CMU record](https://kilthub.cmu.edu/articles/journal_contribution/Symbolic_Model_Checking_10_sup_20_sup_States_and_Beyond/6610118)). |
| 1991 | Burch, Clarke, Long | "We significantly reduce the complexity of BDD-based symbolic verification by using partitioned transition relations" ([CMU record](https://kilthub.cmu.edu/articles/journal_contribution/Symbolic_Model_Checking_with_Partitioned_Transition_Relations/6610106); venue not confirmed here). |
| 1992 | McMillan | PhD thesis (CMU-CS-92-131): conjunctive and disjunctive partitions, early quantification, frontier restriction, the SMV language and checker; the Encore Gigamax cache protocol model turned up errors "not discovered by simulation" ([thesis](https://apps.dtic.mil/sti/pdfs/ADA250924.pdf)). |
| 1994 | Hojati, Krishnan, Brayton; Ranjan, Aziz, Brayton, Plessier, Pixley | Early quantification posed as a scheduling problem; a greedy cluster-ordering cost function ([UCB/ERL M94/11](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1994/2508.html); [UCB/ERL M94/100](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1994/ERL-94-100.pdf)). |
| 1996 | Brayton, Hachtel, Sangiovanni-Vincentelli, Somenzi et al. | VIS: Verilog to BLIF-MV, MDD-based fair CTL and language emptiness, clustered image computation ([paper](https://www.cs.columbia.edu/~sedwards/papers/brayton1996vis.pdf)). |
| 1999 | Biere, Cimatti, Clarke, Zhu | Bounded model checking with SAT, explicitly to replace BDDs; ETAPS 2017 Test of Time Award ([paper](https://fmv.jku.at/papers/BiereCimattiClarkeZhu-TACAS99.pdf); [JKU page](https://fmv.jku.at/bmc)). |
| 2008 | ACM | 2007 Turing Award to Clarke, Emerson and Sifakis; ACM's release credits Bryant, Clarke, Emerson and McMillan with inventing symbolic model checking, which "greatly extended the size and complexity of systems that could be verified" ([ACM](https://www.acm.org/media-center/2008/february/acm-turing-award-honors-founders-of-automatic-verification-technology)). |
| 2011 | Somenzi, Bradley | "IC3: Where Monolithic and Incremental Meet" (FMCAD 2011): IC3 keeps BDD-style per-step over-approximations but builds them one clause at a time ([paper](https://www.cs.utexas.edu/~hunt/FMCAD/fmcad11/papers/inv3.pdf)). |
| 2014 | Cavada et al. | nuXmv (CAV 2014): finite- and infinite-state, adds SMT-based engines ([Springer](https://link.springer.com/10.1007/978-3-319-08867-9_22)). |
| 2015 | Kant, Laarman, Meijer, van de Pol, Blom, van Dijk | LTSmin (TACAS 2015): language-independent PINS interface with symbolic back ends on Sylvan and LDDmc ([paper](https://link.springer.com/content/pdf/10.1007/978-3-662-46681-0_61.pdf)). |
| 2019 | van Dijk, Meijer, van de Pol | Multi-core on-the-fly saturation (TACAS 2019) ([paper](https://ris.utwente.nl/ws/files/167913726/Dijk2019_Chapter_Multi_coreOn_The_FlySaturation.pdf)). |
| 2025 | Sølvsten, van de Pol | Relational product in Adiar's external-memory BDDs ([arXiv 2505.11229](https://arxiv.org/abs/2505.11229v1)). |

---

## ***How It Works***

---

*The fixpoint loop is simple; the work is keeping every intermediate BDD small. Practical checkers split the transition relation, schedule quantification, apply the relation only to new states, pick an exploration order that suits the model, and fall back to SAT where BDDs cannot cope.*

### Partitioned Transition Relations

*Build $T$ in pieces and never conjoin them all. Synchronous circuits give a conjunction of per-latch relations; interleaved processes give a disjunction of per-process relations.*

McMillan's thesis separates two shapes of model ([thesis](https://apps.dtic.mil/sti/pdfs/ADA250924.pdf)):

| Model | Transition relation | Why it splits that way | Image |
|---|---|---|---|
| Synchronous (circuits) | $T = \bigwedge_i T_i$, with $T_i = (x_i' \leftrightarrow f_i(\vec{x}, \vec{w}))$ | every register updates on every clock | conjoin pieces one by one, quantifying as you go |
| Interleaving (asynchronous processes) | $T = \bigvee_i T_i$, with $T_i$ changing one component and keeping the rest | one process moves per step | $\mathrm{Img}(S) = \bigvee_i \exists \vec{x}.\, S \wedge T_i$, since $\exists$ distributes over $\vee$ |

The monolithic $T$ for a circuit with hundreds of latches is often far bigger than any reachable set, so the first rule of symbolic model checking is not to build it. The thesis's DME experiments make the point: with interleaving and early quantification the checker reached 10 cells before the time limit, while the simultaneous model was limited by space to 7.

### Early Quantification and Scheduling

*In a conjunction of many small relations, a variable can be quantified out as soon as no remaining conjunct mentions it. Choosing the order of conjuncts to make that happen early is the "early quantification problem".*

For a conjunctive partition, the image is

$$
\exists \vec{x}, \vec{w}.\; S \wedge T_1 \wedge T_2 \wedge \dots \wedge T_k
$$

If $x_7$ appears only in $S$, $T_1$ and $T_2$, then after conjoining those three, $\exists x_7$ can be applied before touching $T_3 \dots T_k$. Smaller supports mean smaller intermediate BDDs. McMillan's AndExists does the conjunction and quantification in one bottom-up pass, which he reports saves substantial space ([thesis](https://apps.dtic.mil/sti/pdfs/ADA250924.pdf)). In the counter example, $T_1 = (x_1' \leftrightarrow x_0)$ never mentions $x_1$, so a good schedule conjoins $S$ with $T_0$, quantifies $x_1$, then conjoins $T_1$ and quantifies $x_0$.

Hojati, Krishnan and Brayton stated the problem directly: "The early quantification problem is to compute a schedule for multiplying and existentially quantifying variables," keeping the largest intermediate BDD small; one of their algorithms is optimal for a given linear order of terms, another runs in linear time on sparse structures ([UCB/ERL M94/11](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1994/2508.html)).

Ranjan, Aziz, Brayton, Plessier and Pixley's heuristic, the one VIS-era tools used, first merges small relations into **clusters** up to a size limit, then orders clusters greedily by a weighted cost built from ratios such as variables quantifiable after this cluster over the cluster's support, and next-state variables introduced over those still pending ([UCB/ERL M94/100](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1994/ERL-94-100.pdf)). Reached-state times from their Table 5, in seconds:

| Design | Touati's ordering | Geist and Beer | Ranjan et al. |
|---|---|---|---|
| BIU | 305 | 326 | 315 |
| BDLC | out of memory | 3,023 | 2,231 |
| Gigamax | 4.8 | 7.4 | 4.8 |
| sbc | 116 | 135 | 118 |

The point is not that one heuristic dominates (Touati's was marginally faster on several designs) but that a bad schedule can turn a solvable problem into an out-of-memory one, as on BDLC.

### Frontier Sets and Restrict

*Each iteration only needs the image of states found in the last step. Since $T$ only has to be right on those states, it can be simplified to fit them.*

McMillan writes reachability as $r^{i+1} = r^i \vee R(r^i - r^{i-1})$: the image is taken only of the frontier, the states new in the last step ([thesis](https://apps.dtic.mil/sti/pdfs/ADA250924.pdf)). Two benefits follow:

- **Smaller arguments.** The frontier is often much smaller than the reached set.
- **Smaller relations.** The transition relation only has to be correct "where x is on the frontier". Any BDD that agrees with $T$ there will do, so it can be shrunk with plain conjunction or with the **Restrict** operator of Coudert, Madre and Berthet, which picks a small BDD that agrees with $T$ on a care set.

In the DME experiments, restricting the relation to the frontier kept run time cubic with "a dramatic space improvement" and overtook early quantification alone at about 8 cells. Freedom to choose any set between the frontier and the reached set, picking whichever has the smaller BDD, is the same idea as the don't-cares in [[Don't-Cares and Boolean Relations]]; VIS uses don't-care sets to simplify both the frontier and the transition relation ([VIS](https://www.cs.columbia.edu/~sedwards/papers/brayton1996vis.pdf)).

### Fairness, Witnesses and Tools

*Real specifications need fairness ("each process runs infinitely often") and real users need counterexamples. Both come from the same fixpoints.*

- **Fair CTL.** Plain $\mathrm{EG}\,p$ accepts paths where a process is starved forever. Under fairness constraints, EG must find a path that stays in $p$ and visits each fairness set infinitely often, which needs nested fixpoints rather than the single one of plain EG. VIS checks CTL under Büchi fairness constraints and decides language emptiness by checking the fair "EG true" ([VIS](https://www.cs.columbia.edu/~sedwards/papers/brayton1996vis.pdf)).
- **LTL and automata.** Burch et al. derived LTL satisfiability and $\omega$-automata language containment from the same mu-calculus checker ([LICS 1990](https://lics.siglog.org/1990/BurchClarkeMcMillan-Symbolicmodelchecki.html)), and VIS's language-emptiness check is the same fair-EG computation.
- **Witnesses.** A failed check should come with a trace a designer can replay; VIS reports failures with debug traces, and SMV's errors in the Gigamax protocol came from "complex execution sequences that would occur with very low probability in random simulation runs" ([thesis](https://apps.dtic.mil/sti/pdfs/ADA250924.pdf)).
- **Tools.** SMV came with McMillan's thesis: synchronous dataflow semantics, nondeterminism for abstraction, interleaving of processes and branching-time assertions ([thesis](https://apps.dtic.mil/sti/pdfs/ADA250924.pdf)). NuSMV 2 (LGPL) still uses Somenzi's CUDD for its BDD engine and adds SAT-based BMC; 2.7.1 was released September 25, 2025 ([NuSMV](https://nusmv.fbk.eu/articles/271/)). nuXmv adds interpolation, IC3, k-liveness and SMT engines on top ([features](https://nuxmv.fbk.eu/features.html)).

### Asynchronous Systems: Chaining, Saturation and LDDs

*Interleaved systems have locality: each transition reads and writes a few variables. Exploring in breadth-first layers ignores that; chaining and saturation exploit it, and list decision diagrams store integer-valued states directly.*

LTSmin connects many modelling languages to one set of algorithms through its Partitioned Next-State Interface (PINS): a state vector, a successor function split into $K$ transition groups, and read and write dependency matrices that say which slots each group touches. Projecting onto those slots shrinks each group's relation, and relations are learned on the fly by calling the language front end on short projected states ([TACAS 2015](https://link.springer.com/content/pdf/10.1007/978-3-662-46681-0_61.pdf); [TACAS 2019](https://ris.utwente.nl/ws/files/167913726/Dijk2019_Chapter_Multi_coreOn_The_FlySaturation.pdf)).

Exploration order matters:

| Strategy | What one iteration does | Parallelism | Measured on 2016 MCC Petri nets |
|---|---|---|---|
| BFS | image of the frontier under all groups | best, all groups at once | slowest |
| Chaining | apply groups one after another within an iteration | less | significantly faster than parallel BFS |
| Saturation (Ciardo et al.) | fire all local transitions at the bottom levels to a fixpoint before moving up | hardest to parallelize | significantly faster than chaining |

The paper's explanation is that saturation keeps intermediate decision diagrams smaller than breadth-first exploration does. Van Dijk, Meijer and van de Pol parallelized it in Sylvan with Lace work stealing and lock-free learning of transitions. On 16 cores the cumulative speedup was 4.7x to 7.9x depending on variable order and on whether relations were learned on the fly, though only 1.8x averaged per model; on 48 cores individual models reached 32.5x (pre-learned) and 52.2x (on the fly). With one worker it solved 388 models in 20 minutes against 375 for Meddly's sequential saturation ([TACAS 2019](https://ris.utwente.nl/ws/files/167913726/Dijk2019_Chapter_Multi_coreOn_The_FlySaturation.pdf)).

The states are vectors of small integers, so LTSmin uses **list decision diagrams** (LDDs, multi-valued) as well as BDDs. The compression can be striking: for a Connect Four model, "all 1.75 billion states, divided over 480 BFS levels, are stored in about 1 million MDD nodes", computed within two minutes on 48 cores, and a 6x5 board's $9.78 \times 10^9$ states fit in 41,239 nodes, explored in 2.6 seconds ([TACAS 2015](https://link.springer.com/content/pdf/10.1007/978-3-662-46681-0_61.pdf)).

[[Saturation and Decision Diagrams for State Spaces]] covers the saturation algorithm itself, the MDD, LDD and SDD families, and the variable-order heuristics in depth.

### External Memory and Probabilistic Models

*When the BDDs no longer fit in RAM, Adiar trades speed for disk. When the model has probabilities, MTBDDs carry the numbers.*

- **Adiar.** Depth-first BDD packages chase pointers at random, so they die when the graph spills to disk. Adiar processes BDDs as sorted streams in sweeps. Its 2025 relational product merges the renaming into the quantification's reduce sweep and prunes conjunction nodes about to be quantified, gaining up to 47% on small instances. It is "about one order of magnitude slower" than depth-first packages but "several orders of magnitude faster" than CAL, the only other external-memory package, on large instances, and its running time is "virtually independent" of internal memory ([arXiv 2505.11229](https://arxiv.org/abs/2505.11229v1)). With 9/10 of 384 GiB per package, total reachability time over 149 instances was 44.2 s for BuDDy, 62.4 s for Sylvan, 118.4 s for CUDD and 3,659.7 s for Adiar. Shrinking memory flips the picture: BuDDy needed more than 12 hours on ShieldPPPs 10a with less than 12 GiB, while Adiar slowed by only 23% well below BuDDy's requirement ([full paper](https://ssoelvsten.github.io/publications/2025.arXiv.pdf)).
- **Probabilistic models.** Storm's dd engine stores Markov models as BDDs and MTBDDs: model building is fast for structured models, numerical work is slower because DDs "do not allow for (efficient) random access". Its hybrid engine does qualitative steps on DDs and numerics on an explicit matrix. The docs recommend dd when the model is large, structured (for example symmetric) and the query is not numerically heavy ([Storm](https://stormchecker.org/documentation/background/engines.html)).

### BDDs Versus SAT

*BDDs compute exact sets canonically; SAT finds one assignment at a time without a fixed order. Each wins where the other's weakness bites.*

Biere, Cimatti, Clarke and Zhu named the problems their SAT approach was meant to fix: "For larger systems the BDDs generated during model checking become too large", "selecting the right ordering of BDD variables is very important", and "For many examples no space efficient variable ordering exists". Their results ([TACAS 1999](https://fmv.jku.at/papers/BiereCimattiClarkeZhu-TACAS99.pdf)):

- **16x16 sequential multiplier:** SMV took 43,983 s for bit 6 and over 17 hours for bit 7; the [[CDCL SAT Solving|SAT solver]] SATO took 208 s for bit 6, PROVE 2 s.
- **DME liveness, 8 cells:** SMV took 19,595 s; SATO 1 s at bound 5. But BMC "could not verify the liveness property completely": without a bound on counterexample length, it only finds bugs.

That gap (incompleteness) is what interpolation (2003, see [[Craig Interpolation in Synthesis and Verification]]) and IC3 later closed. Somenzi and Bradley describe BDD reachability as "monolithic": it "spend[s] all of [its] resources in computing one inductive assertion", which "often entails prohibitively large BDDs"; IC3 keeps per-step over-approximations but builds them from small clauses with no unrolling ([FMCAD 2011](https://www.cs.utexas.edu/~hunt/FMCAD/fmcad11/papers/inv3.pdf)). Even CTL, once BDD territory, has a SAT-based checker: IICTL maps EX to a SAT query, EU to IC3 and EG to the FAIR algorithm ([CAV 2012](https://plv.colorado.edu/papers/iictl-cav12.html)). See [[Hardware Model Checking with IC3 and k-Induction]].

| Question | Decision diagrams | SAT-based (BMC, interpolation, IC3) |
|---|---|---|
| Find a shallow bug in a big design | must build the initial-state and image BDDs first | strong: BMC found DME bugs "instantly" |
| Prove a safety property of a datapath-heavy design | weak: multipliers and shifters blow up | strong: the default in HWMCC |
| Compute or count the whole reachable set | strong: canonical, counting is linear in the BDD | not what they compute |
| Many queries over one reachable set (deadlocks, nested CTL) | strong: build once, query cheaply | each query is a new search |
| Highly concurrent, local asynchronous models | strong with saturation and LDDs | interleavings are hard for unrolling |
| Needs a good variable order | yes, and finding one is NP-hard | no |

---

## ***Where It Is Now***

---

*As of December 2026: SAT and IC3 own large hardware safety checking, but decision diagrams still lead on state-space generation for concurrent models, remain inside NuSMV, nuXmv and Storm, and keep getting new back ends for many cores and external memory.*

- **Hardware competition.** HWMCC 2025 (13th edition): bit-level safety, rIC3 274 of 330 solved, rIC3-multi 271, super-prove 255; bit-level liveness, nuXmv 220 of 264, super-prove 182; word-level bit vectors, rIC3 267 of 330. The slides do not describe any entry as BDD-based and do not list engines ([HWMCC 2025](https://hwmcc.github.io/2025/hwmcc25slides.pdf)). The [[Craig Interpolation in Synthesis and Verification]] note gives the certified ranking.
- **Petri nets and concurrency.** In MCC 2025, tedd (from the TINA toolbox; "logic-based symbolic techniques (decision diagrams)" with hierarchical SDD levels and about ten variable-order heuristics) placed first in StateSpace with 26,048 points ahead of GreatSPN+red at 20,777, while Tapaal led the Reachability, CTL and LTL formula categories ([MCC 2025](https://mcc.lip6.fr/2025/results.php); [tedd manual](https://projects.laas.fr/tina/manuals/tedd.html)). At MCC 2026 (June 23, 2026), tedd was again named for StateSpace and Tapaal for the formula categories ([MCC 2026](https://mcc.lip6.fr/2026/pdf/MCC-2026-results.pdf)). The fetched results pages do not say which techniques produced each formula answer. The structural methods these Petri-net tools publish (net reductions, invariants, SMT) are in [[Petri Net Structural Reductions and Invariants]].
- **New symbolic representations.** Morard and Buchs (extended version of a Petri Nets 2024 paper, arXiv February 2026) encode markings as generalized intervals of vectors for global CTL checking, with saturation and clustering, as an alternative to interval decision diagrams ([arXiv 2602.03565](https://arxiv.org/pdf/2602.03565)).
- **Tools.** nuXmv 2.2.0 (June 5, 2026) added a new API, the `rlive` algorithm for finite-state systems and selecting properties by name ([release notes](https://nuxmv.fbk.eu/release-notes.html)). NuSMV 2.7.1 (September 2025) still builds on CUDD ([NuSMV](https://nusmv.fbk.eu/articles/271/)).
- **Libraries.** Sylvan (1.8.1 in Adiar's 2025 comparison), BuDDy and CUDD remain the in-memory baselines; Adiar is the external-memory option ([Adiar 2025](https://ssoelvsten.github.io/publications/2025.arXiv.pdf)). The [[Binary Decision Diagrams]] note covers OxiDD and the rest of the 2026 library landscape.
- **Probabilistic model checking.** Storm keeps dd and hybrid engines alongside its default sparse engine ([Storm](https://stormchecker.org/documentation/background/engines.html)).

---

## ***Trade-offs & Open Problems***

---

*The method is exact and canonical but hostage to variable order, memory and pointer-chasing. Open work is about scaling the data structure, not the logic.*

| Strength | Cost |
|---|---|
| Exact reachable set; it is itself an inductive invariant | size depends on variable order, and finding a good one is NP-hard |
| Fixpoint detection by pointer equality | every image may create huge intermediate BDDs even when the result is small |
| Full CTL, fairness and counting from one machinery | serial datapaths and multipliers have no small BDD in any order ([thesis](https://apps.dtic.mil/sti/pdfs/ADA250924.pdf)) |
| Canonical sets suit many queries over one state space | SAT engines find deep bugs and prove local properties with far less memory |
| Saturation exploits locality in asynchronous models | locality-friendly orders matter; Sylvan's per-model speedup averaged 1.8x at 16 workers |

Open problems:

- **Parallelism.** Relational products recurse and chase pointers. Saturation scales in aggregate on many cores but unevenly per model, and the most efficient exploration orders are the hardest to parallelize ([TACAS 2019](https://ris.utwente.nl/ws/files/167913726/Dijk2019_Chapter_Multi_coreOn_The_FlySaturation.pdf)).
- **Memory.** External memory removes the RAM ceiling at about a tenfold time cost; Adiar is not yet practical for the small BDDs most model checking produces ([Adiar 2025](https://ssoelvsten.github.io/publications/2025.arXiv.pdf)).
- **Hybrids.** IC3 borrowed the stepwise structure of BDD reachability ([FMCAD 2011](https://www.cs.utexas.edu/~hunt/FMCAD/fmcad11/papers/inv3.pdf)); portfolios run both kinds of engine. When to switch between exact BDD sets and SAT over-approximations is still decided by portfolios rather than theory.
- **Representation choice.** BDDs, MDDs, LDDs, SDDs, interval-based encodings: which one suits a given model family is still found by experiment, as the variable-order switches in tools like tedd show.

---

## ***Resources***

---

*Read McMillan's thesis first; it explains partitioning, early quantification and frontiers with experiments. Then the scheduling reports for image computation, the BMC paper for why SAT took over, and the LTSmin papers for the modern asynchronous side.*

**Founding papers**
- J. R. Burch, E. M. Clarke, K. L. McMillan, D. L. Dill, L. J. Hwang, [Symbolic model checking: 10^20 states and beyond](https://lics.siglog.org/1990/BurchClarkeMcMillan-Symbolicmodelchecki.html), LICS 1990 ([CMU record](https://kilthub.cmu.edu/articles/journal_contribution/Symbolic_Model_Checking_10_sup_20_sup_States_and_Beyond/6610118)).
- Kenneth L. McMillan, [Symbolic Model Checking: An Approach to the State Explosion Problem](https://apps.dtic.mil/sti/pdfs/ADA250924.pdf), PhD thesis, CMU-CS-92-131, 1992.
- Jerry Burch, Edmund M. Clarke, David Long, [Symbolic Model Checking with Partitioned Transition Relations](https://kilthub.cmu.edu/articles/journal_contribution/Symbolic_Model_Checking_with_Partitioned_Transition_Relations/6610106), 1991.

**Image computation**
- R. Hojati, S. Krishnan, R. K. Brayton, [Heuristic Algorithms for Early Quantification and Partial Product Minimization](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1994/2508.html), UCB/ERL M94/11, 1994.
- R. K. Ranjan, A. Aziz, R. K. Brayton, B. Plessier, C. Pixley, [Efficient Formal Design Verification: Data Structure + Algorithms](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1994/ERL-94-100.pdf), UCB/ERL M94/100, 1994.
- R. K. Brayton et al., [VIS: A System for Verification and Synthesis](https://www.cs.columbia.edu/~sedwards/papers/brayton1996vis.pdf).

**SAT and the hand-off**
- A. Biere, A. Cimatti, E. M. Clarke, Y. Zhu, [Symbolic Model Checking without BDDs](https://fmv.jku.at/papers/BiereCimattiClarkeZhu-TACAS99.pdf), TACAS 1999 ([JKU BMC page](https://fmv.jku.at/bmc)).
- F. Somenzi, A. R. Bradley, [IC3: Where Monolithic and Incremental Meet](https://www.cs.utexas.edu/~hunt/FMCAD/fmcad11/papers/inv3.pdf), FMCAD 2011.
- Z. Hassan, A. R. Bradley, F. Somenzi, [Incremental Inductive CTL Model Checking](https://plv.colorado.edu/papers/iictl-cav12.html), CAV 2012.

**Modern decision-diagram model checking**
- G. Kant et al., [LTSmin: High-Performance Language-Independent Model Checking](https://link.springer.com/content/pdf/10.1007/978-3-662-46681-0_61.pdf), TACAS 2015.
- T. van Dijk, J. Meijer, J. van de Pol, [Multi-core On-The-Fly Saturation](https://ris.utwente.nl/ws/files/167913726/Dijk2019_Chapter_Multi_coreOn_The_FlySaturation.pdf), TACAS 2019.
- S. C. Sølvsten, J. van de Pol, [Symbolic Model Checking in External Memory](https://arxiv.org/abs/2505.11229v1), 2025 ([author copy](https://ssoelvsten.github.io/publications/2025.arXiv.pdf)).
- D. Morard, D. Buchs, [Symbolic Model Checking using Intervals of Vectors](https://arxiv.org/pdf/2602.03565), 2026.

**Tools and results**
- [NuSMV](https://nusmv.fbk.eu/articles/271/), [nuXmv features](https://nuxmv.fbk.eu/features.html) and [release notes](https://nuxmv.fbk.eu/release-notes.html); R. Cavada et al., [The nuXmv Symbolic Model Checker](https://link.springer.com/10.1007/978-3-319-08867-9_22), CAV 2014.
- [Storm engines](https://stormchecker.org/documentation/background/engines.html); [tedd manual](https://projects.laas.fr/tina/manuals/tedd.html).
- [HWMCC 2025 slides](https://hwmcc.github.io/2025/hwmcc25slides.pdf); [MCC 2025 results](https://mcc.lip6.fr/2025/results.php); [MCC 2026 results](https://mcc.lip6.fr/2026/pdf/MCC-2026-results.pdf).
- [ACM 2007 Turing Award release](https://www.acm.org/media-center/2008/february/acm-turing-award-honors-founders-of-automatic-verification-technology).

---

## ***Related Notes***

---

*The data structure underneath, the SAT methods that replaced it on hardware, and the fixpoint analyses that share its shape.*

- [[CDCL SAT Solving]]: the engine of bounded model checking, called once per time step.
- [[Binary Decision Diagrams]]: canonical form, Apply, the relational product, reordering and today's libraries.
- [[Craig Interpolation in Synthesis and Verification]]: interpolation-based model checking, the first complete SAT method.
- [[Hardware Model Checking with IC3 and k-Induction]] (planned): BMC, k-induction and IC3, the engines that won hardware safety.
- [[Knowledge Compilation and Model Counting]] (planned): other canonical forms and what each makes cheap.
- [[Saturation and Decision Diagrams for State Spaces]]: saturation, MDDs, LDDs and SDDs for concurrent models in depth.
- [[Petri Net Structural Reductions and Invariants]]: invariants and net reductions that settle many Petri-net queries before symbolic search.
- [[Partial Order Reduction]]: the explicit-state answer to interleaving explosion, pruning orders of independent steps instead of compressing the state set.
- [[LTL Model Checking and Büchi Automata]] (planned): LTL via automata products and fair-cycle detection.
- [[Liveness Proofs for Distributed Protocols]]: fair-cycle detection lifted to infinite-state first-order models, and ranking-based alternatives.
- [[Vector Addition Systems and Coverability]]: infinite-state Petri nets, where upward-closed sets and well-quasi-orders replace finite fixpoints.
- [[Well-Structured Transition Systems]]: the general framework for those infinite-state fixpoints, covering lossy channels and broadcast protocols too.
- [[Logic Equivalence Checking]]: BDDs as the first equivalence checker, then SAT sweeping.
- [[Don't-Cares and Boolean Relations]]: the freedom Restrict and frontier simplification exploit.
- [[Logic Synthesis with And-Inverter Graphs]]: the circuit representation SAT-based checkers work on.
- [[Dataflow Analysis]] and [[Abstract Interpretation]]: the same least-fixpoint iteration over lattices, with abstraction instead of exact sets.
- [[Loop Invariants and Hoare Logic]]: inductive invariants, which a reachable set is.
- [[Formal Methods in Practice]]: explicit-state checking with TLC in distributed systems.
- [[Inductive Invariant Inference for Distributed Protocols]]: proofs for every cluster size, with finite-instance model checking (I4, IC3PO, endive) as a source of candidate invariants.
