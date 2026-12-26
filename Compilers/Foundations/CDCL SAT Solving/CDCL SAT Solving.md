---
tags:
  - compilers
  - foundations
  - verification
  - sat
  - cdcl
  - decision-procedures
status: complete
sources:
  - https://www.cs.princeton.edu/~zkincaid/courses/fall18/readings/SATHandbook-CDCL.pdf
  - https://homepages.uc.edu/~martinj/Papers/History%20of%20Satisfiability%20-%20H%20of%20S%20(web%20version).pdf
  - https://eprints.soton.ac.uk/262031/1/jpms-iccad96.pdf
  - https://websrv.cecs.uci.edu/~papers/compendium94-03/papers/2001/dac01/pdffiles/33_1.pdf
  - https://core.ac.uk/download/16323146.pdf
  - https://fmv.jku.at/papers/BiereJarvisaloKiesl-SAT-Handbook-2021-Preprocessing-Chapter-Manuscript.pdf
  - https://homepage.cs.uiowa.edu/~tinelli/papers/NieOT-JACM-06.pdf
  - https://ijcai.org/proceedings/2009/0074.pdf
  - https://arxiv.org/pdf/1401.3868
  - https://ai.dmi.unibas.ch/_files/teaching/fs21/ai/material/ai32-katebi-et-al-sat2011.pdf
  - https://www.cs.helsinki.fi/u/mjarvisa/papers/jarvisalo-heule-biere.ijcar12.pdf
  - https://fmv.jku.at/papers/BiereFroehlich-SAT15.pdf
  - https://cca.informatik.uni-freiburg.de/papers/CaiZhangFleuryBiere-JAIR22.pdf
  - https://www.cs.rochester.edu/users/faculty/schubert/444/lecture-notes/sat-solving-fichte-et-al23.pdf
  - https://cs.stanford.edu/~niemetz/publications/2023/FazekasNPKSB-SAT23.pdf
  - https://arxiv.org/pdf/2307.01904
  - https://cca.informatik.uni-freiburg.de/papers/FleuryLammich-CADE29-2023.pdf
  - https://cca.informatik.uni-freiburg.de/papers/BiereFallerFazekasFleuryFroleyksPollitt-CAV24.pdf
  - https://cca.informatik.uni-freiburg.de/papers/BiereFazekasFleuryFroleyks-SAT24.pdf
  - https://cca.informatik.uni-freiburg.de/papers/BiereFallerFazekasFleuryFroleyksPollitt-SAT-Competition-2024-solvers.pdf
  - https://cca.informatik.uni-freiburg.de/papers/PollittFleuryBiereSakallahHeuleChenFisseha-POS25.pdf
  - https://cca.informatik.uni-freiburg.de/papers/GstreinPollittSchidlerFleuryBiere-SAT25.pdf
  - https://satcompetition.github.io/2025/satcomp25slides.pdf
  - https://satcompetition.github.io/2026/
  - https://satcompetition.github.io/2026/downloads/satcomp26slides.pdf
  - https://repositum.tuwien.at/bitstream/20.500.12708/232006/2/Fazekas-2026-Proceedings%20of%20SAT%20Competition%202026%20%20Solver%20and%20Benchmark%20De...-vor.pdf
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.40/LIPIcs.SAT.2026.40.pdf
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.28/LIPIcs.SAT.2026.28.pdf
  - https://arxiv.org/pdf/2602.20829
  - https://arxiv.org/pdf/2509.07367v1
  - https://ijcai.org/proceedings/2026/257
  - https://zenodo.org/records/25298565
  - https://www.cs.mun.ca/~nfleming/papers/HCS.pdf
  - https://www.cs.mun.ca/~nfleming/papers/RestartsSeparation.pdf
  - https://www.csc.kth.se/~miksa/papers/LongProofs_SAT.pdf
  - https://arxiv.org/pdf/2603.16156v1
  - https://clang.llvm.org/doxygen/WatchedLiteralsSolver_8cpp_source.html
  - https://dart.googlesource.com/pub.git/+/764500b8/doc/solver.md
created: 2026-12-25
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Clauses, Units and Conflicts|Clauses, Units and Conflicts]]
    - [[#Resolution, the Only Rule of Inference|Resolution, the Only Rule of Inference]]
    - [[#From Trying Values to Learning Clauses|From Trying Values to Learning Clauses]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Loop|The Loop]]
    - [[#Worked Example: Learning from One Conflict|Worked Example: Learning from One Conflict]]
    - [[#Two Watched Literals|Two Watched Literals]]
    - [[#Which Variable Next|Which Variable Next]]
    - [[#Which Value First|Which Value First]]
    - [[#Restarts and the Two Modes|Restarts and the Two Modes]]
    - [[#Forgetting Clauses|Forgetting Clauses]]
    - [[#Inprocessing: Simplify, Search, Repeat|Inprocessing: Simplify, Search, Repeat]]
    - [[#Assumptions and Failed Assumptions|Assumptions and Failed Assumptions]]
    - [[#Inside an SMT Solver|Inside an SMT Solver]]
- [[#What Each Part Is Worth|What Each Part Is Worth]]
- [[#What Makes an Instance Hard|What Makes an Instance Hard]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A SAT solver guesses, follows the consequences, and when it hits a contradiction works out which guesses were to blame. It writes that reason down as a new clause, so it never makes the same mistake twice. Everything else in a modern solver exists to do this faster or to have fewer variables to do it on.*

- **The algorithm** is conflict-driven clause learning, CDCL. It is the engine under [[Bit-Vector Solving and Bit-Blasting|bit-vector solving]], [[Logic Equivalence Checking]], [[Translation Validation]], bounded [[Symbolic Model Checking|model checking]] and most SMT solvers.
- **Learning is what matters.** A small solver written for this note needs exactly as many conflicts as there are inputs to prove a 12-bit adder identity without learning: 16,777,216. With learning it needs 347, and the 64-bit version takes 2,374.
- **Three ideas from 1996 to 2001 carry it:** learn a clause from every conflict (GRASP), look at only two literals per clause, and branch on variables from recent conflicts (both Chaff).
- **Two later ones made it robust:** throw most learned clauses away, but keep the right ones, and keep simplifying the formula while searching.
- **It has a hard limit.** Plain CDCL can only find resolution proofs. Where every such proof is huge, as for the pigeonhole principle, no tuning helps.
- **As of December 2026**, the best solvers are variants of Kissat and CaDiCaL. The 2026 competition was won by putting a symmetry breaker in front of Kissat, and the long-standing measure for which clauses to keep is starting to give way to plain clause length.

---

## ***The Problem***

---

*Many compiler questions come down to "is there any input for which these two things differ?" The inputs can't be listed, and there is no formula to plug in. What is needed is a search that rules out huge regions at once.*

Take a rewrite that a compiler might want to use in either direction:

$$
x + y \;=\; (x \oplus y) + 2 \cdot (x \mathbin{\&} y)
$$

*In words: add without carries, then add the carries, moved one place to the left.*

To check it, build both sides as circuits, compare them bit by bit, and ask whether any bit can differ. If the answer is *unsatisfiable*, the rewrite is right for all inputs. At 64 bits there are $2^{128}$ inputs.

This is what two searches do with the question. They are the same small program, once with learning switched off. That also leaves it without the activity scores described below, since those come from conflict analysis:

| Width | Inputs | Conflicts, backtracking only | Conflicts, with clause learning |
|---|---|---|---|
| 4 | 256 | 256 | 54 |
| 8 | 65,536 | 65,536 | 214 |
| 10 | 1,048,576 | 1,048,576 | 342 |
| 12 | 16,777,216 | 16,777,216 | 347 |
| 16 | $4.3 \cdot 10^{9}$ | stopped after 20 s | 536 |
| 64 | $3.4 \cdot 10^{38}$ | stopped after 20 s | 2,374 (0.03 s) |

*Backtracking alone is brute force here: one conflict per input, to the digit. Learning turns exponential growth into 30 to 40 conflicts per bit from 10 bits up.* The reason is that the work at one bit doesn't depend on how the carry into it came about. A learned clause states that fact once. Backtracking rediscovers it for every combination of the lower bits.

Numbers marked "for this note" come from this solver, about 100 lines of C++. Its answers were compared with exhaustive search on 3,000 random formulas in six configurations, with no mismatch. It is a teaching tool: none of its numbers is output from a production solver.

---

## ***Foundations***

---

*A formula is a list of clauses, forced moves are cheap to find, and there is one rule for combining two clauses into a third. CDCL is a clever way of deciding which clauses to combine.*

### Clauses, Units and Conflicts

---

*A clause is a list of alternatives, at least one of which must hold. When all but one have been ruled out, the last is forced.*

- A **literal** is a variable or its negation: $x$ or $\neg x$.
- A **clause** is an OR of literals: $(\neg e \vee g)$. Read it as a rule: "if $e$, then $g$".
- A formula in **CNF** is an AND of clauses. Any circuit can be put in this form with one extra variable per gate, so the formula grows only linearly. See the Tseitin encoding in [[Bit-Vector Solving and Bit-Blasting#From a Word to Gates|Bit-Vector Solving]].
- A clause is **unit** when all its literals but one are false. The remaining one must be true.
- A clause is a **conflict** when all its literals are false.

**Unit propagation** applies the unit rule until nothing changes. It is the only reasoning done between guesses, and a solver spends most of its time there: more than 90% in most cases, according to the [Chaff paper](https://websrv.cecs.uci.edu/~papers/compendium94-03/papers/2001/dac01/pdffiles/33_1.pdf).

### Resolution, the Only Rule of Inference

---

*If one clause needs $x$ and another needs $\neg x$, then at least one of their other literals must be true.*

$$
\frac{(x \vee A) \qquad (\neg x \vee B)}{(A \vee B)}
$$

*In words: $x$ is either true or false. If false, $A$ has to hold; if true, $B$ has to.*

An unsatisfiable formula always has a chain of such steps that ends in the empty clause, a list with no alternatives left. Two consequences:

- A run of CDCL that answers *unsat* contains such a chain. That is why solvers can write [[Clausal Proof Checking for SAT|proofs]] at almost no cost, and where [[Craig Interpolation in Synthesis and Verification|interpolants]] come from.
- If a formula has no short chain, CDCL can't be fast on it, whatever it guesses ([[#What Makes an Instance Hard]]).

### From Trying Values to Learning Clauses

---

*In 1960 the plan was to combine clauses until a variable is gone. In 1962 memory ran out, so the plan became trying both values. CDCL mixes the two: it tries values, and combines just the clauses that a failed attempt points at.*

| Approach | Moves | Cost |
|---|---|---|
| Davis-Putnam, 1960 | Resolve away one variable at a time | Memory: too many new clauses |
| DPLL, 1962 | Guess a value, propagate, on conflict try the other | Time: repeats the same failures |
| CDCL, 1996 | As DPLL, but derive one clause per conflict and jump back | Must choose which clauses to keep |

The [history chapter](https://homepages.uc.edu/~martinj/Papers/History%20of%20Satisfiability%20-%20H%20of%20S%20(web%20version).pdf) of the Handbook of Satisfiability tells the first step: Loveland and Logemann tried to implement the 1960 method, "found that ground resolution used too much RAM", and split on values instead. The 1960 idea came back 45 years later as a preprocessing step, described [[#Inprocessing: Simplify, Search, Repeat|below]].

---

## ***How We Got Here***

---

*Clause learning is from 1996, the engineering that made it fast from 2001. Since then progress has come from better housekeeping: which clauses to keep, when to restart, and what to simplify away.*

```mermaid
timeline
    title Conflict-driven SAT solving
    1960 : Davis and Putnam eliminate variables
    1962 : DPLL splits on values instead
    1996 : GRASP learns a clause from each conflict (ICCAD)
    2001 : Chaff, watched literals and VSIDS (DAC)
    2003 : MiniSat, small enough to copy
    2005 : Variable elimination returns as preprocessing
    2006 : DPLL(T), the recipe for SMT solvers (JACM)
    2009 : Glucose keeps clauses with few decision levels (IJCAI)
    2012 : A formal account of inprocessing (IJCAR)
    2020 : Kissat becomes the solver to beat
    2023 : IPASIR-UP, a standard plug for theories (SAT)
    2024 : Congruence closure inside the SAT solver (SAT)
    2025 : An AI-tuned Kissat wins the main track
    2026 : CaDiCaL 3.0 (SAT) : Symmetry breaker plus Kissat wins
```

- **GRASP (1996).** By Marques-Silva and Sakallah. Its "most distinguishing feature is the augmentation of basic backtracking search with a powerful conflict analysis procedure" ([ICCAD 1996](https://eprints.soton.ac.uk/262031/1/jpms-iccad96.pdf)). It already had learned clauses, jumping back several levels, and the "unique implication point", an idea from circuit testing at which today's solvers stop their analysis.
- **Chaff (2001).** The same idea, rebuilt around the memory system of real machines. It was one to two orders of magnitude faster on difficult problems.
- **MiniSat (2003)** was under 600 lines of C++, without comments, and written to be extended ([Sörensson's thesis](https://core.ac.uk/download/16323146.pdf)). For years most research solvers were patches on it.
- **Preprocessing (2005).** Variable elimination contributed to what the [Handbook](https://fmv.jku.at/papers/BiereJarvisaloKiesl-SAT-Handbook-2021-Preprocessing-Chapter-Manuscript.pdf) calls "the largest improvement of solver performance witnessed in the history of the SAT competitions".
- **Glucose (2009)** showed that most learned clauses are dead weight and gave a cheap test for the others.

Was it the solvers or the hardware? In 2023, Fichte, Le Berre, Hecher and Szeider compared 20-year-old solvers on new machines with modern solvers on 20-year-old machines. Their conclusion: "algorithmic progress dominates and drives today's SAT solving" ([CACM](https://www.cs.rochester.edu/users/faculty/schubert/444/lecture-notes/sat-solving-fichte-et-al23.pdf)).

---

## ***How It Works***

---

*First the loop and one conflict in full. Then the four decisions a solver keeps making: which variable, which value, when to start over, what to forget. Then the simplifier that runs in between, and the two interfaces that other tools use.*

### The Loop

---

*Propagate until something breaks or nothing moves. If it broke, learn and jump back. If nothing moves, guess.*

```mermaid
flowchart TD
    P[Propagate units] -->|conflict| Z{Any guesses left to undo?}
    Z -->|no| U[unsat]
    Z -->|yes| L[Derive a clause from the conflict]
    L --> B[Jump back until that clause is unit]
    B --> P
    P -->|no conflict| A{All variables set?}
    A -->|yes| S[sat]
    A -->|no| H{Time for housekeeping?}
    H -->|restart, forget, simplify| P
    H -->|no| D[Guess a variable and value]
    D --> P
```

The current assignment is kept as a stack, the **trail**. Each guess opens a new **decision level**, and everything it forces belongs to that level. Each forced literal remembers its **reason**: the clause that forced it.

### Worked Example: Learning from One Conflict

---

*Walk backwards from the contradiction, replacing each forced literal by its reason, until only one literal from the latest guess is left. That literal is the real culprit, and often not the guess itself.*

Four clauses, and the solver guesses $a$, then $b$, then $d$:

$$
c_1: \neg d \vee e \qquad c_2: \neg e \vee \neg a \vee f \qquad c_3: \neg e \vee g \qquad c_4: \neg f \vee \neg g
$$

After the third guess, propagation does the rest: $d$ forces $e$, then $e$ and $a$ force $f$, $e$ forces $g$, and now $c_4$ is violated.

```mermaid
flowchart LR
    a["a, guessed, level 1"] -->|c2| f["f, level 3"]
    b["b, guessed, level 2"]
    d["d, guessed, level 3"] -->|c1| e["e, level 3"]
    e -->|c2| f
    e -->|c3| g["g, level 3"]
    f -->|c4| X((conflict))
    g -->|c4| X
```

This picture is the **implication graph**. Every path from the last guess $d$ to the conflict goes through $e$. Such a point is a **unique implication point** (UIP), and $e$ is the first one, seen from the conflict. To find it, resolve backwards along the trail:

| Step | Clause | Level-3 literals in it |
|---|---|---|
| Start with the violated clause $c_4$ | $\neg f \vee \neg g$ | $f$, $g$ |
| $g$ was forced by $c_3$: resolve | $\neg e \vee \neg f$ | $e$, $f$ |
| $f$ was forced by $c_2$: resolve | $\neg e \vee \neg a$ | $e$ only, so stop |

**The learned clause is $\neg e \vee \neg a$.** Three things follow:

1. **Jump back to level 1,** the second-highest level in the clause. The guess $b$ is undone too, since it had nothing to do with the conflict. This is **non-chronological backtracking**.
2. **The new clause is unit there.** With $a$ true it forces $\neg e$, and then $c_1$ forces $\neg d$. Two facts, no guess.
3. **It is more general than blaming the guesses.** That would give $\neg d \vee \neg a$. The first-UIP clause also covers any other way of making $e$ true.

Stopping at the first UIP is the choice of "the most effective CDCL SAT solvers" ([Handbook, CDCL chapter](https://www.cs.princeton.edu/~zkincaid/courses/fall18/readings/SATHandbook-CDCL.pdf)). The chapter gives a reason: among UIP clauses it allows the longest jump back. Solvers then shorten the clause further, by dropping literals already implied by the others.

### Two Watched Literals

---

*A clause can only become unit or false if one of its last two non-false literals changes. So watch two literals per clause and ignore the rest.*

A counter per clause would work: update it for every clause that contains the variable, and again when backtracking. Chaff does less:

- **Watch any two literals** of the clause that aren't false.
- **When a watched literal becomes false,** look for another non-false literal to watch. If there is none, the other watched literal is forced, or the clause is a conflict.
- **When any other literal changes, do nothing.**
- **When backtracking, do nothing.** "There is no need to modify the watched literals in the clause database" ([Chaff](https://websrv.cecs.uci.edu/~papers/compendium94-03/papers/2001/dac01/pdffiles/33_1.pdf)).

Clauses touched per propagated literal, for this note:

| Problem | Clauses containing the variable | Clauses touched with watches |
|---|---|---|
| 64-bit adder identity | 19 | 3.6 |
| 7-bit $a \cdot b = b \cdot a$ | 121 | 9.8 |
| 200 random variables, 3 per clause | 238 | 20 |
| 10 pigeons, 9 holes | 2,708 | 205 |

*The first column includes learned clauses, which soon outnumber the original ones. It counts one visit per assignment. Counters would need a second round on backtracking.*

It is a data structure for caches. CaDiCaL and Kissat even measure their own effort in **ticks**, an estimate of cache lines touched, because counting conflicts or propagations proved a poor guide to time ([CaDiCaL 3.0](https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.40/LIPIcs.SAT.2026.40.pdf)).

### Which Variable Next

---

*Branch on what has been causing trouble lately. This keeps the search in one part of the problem until that part is settled.*

**VSIDS**, from Chaff, gives every variable a score. Variables involved in a conflict are **bumped**; all scores decay over time. The usual form (EVSIDS, from MiniSat) avoids touching all scores by making later bumps bigger:

$$
s(v) \leftarrow s(v) + \delta \;\text{ for each } v \text{ in the conflict}, \qquad \delta \leftarrow \delta / 0.95
$$

*In words: instead of shrinking every old score by 5% per conflict, let the next reward grow by about 5%. The order comes out the same.*

**VMTF** is simpler still: move bumped variables to the front of a queue and take the first free one. In a careful comparison it did nearly as well, 152 problems solved against 157, while Chaff's original scheme solved 114 ([Biere and Fröhlich, 2015](https://fmv.jku.at/papers/BiereFroehlich-SAT15.pdf)). Recency is most of the effect.

**Why not a fixed order?** On circuits it can work, for a misleading reason. The adder formula numbers its variables from the lowest bit up. Taking them in that order needs only 631 conflicts at 64 bits, against 2,374 for EVSIDS. Give the same variables random names and it falls apart (median over 11 shufflings, for this note, 3 seconds each):

| Width | EVSIDS | Fixed order |
|---|---|---|
| 8 | 230 | 470 |
| 16 | 603 | 10,778 |
| 32 | 1,193 | none finished |
| 64 | 2,450 | none finished |

*Activity finds a good order from the conflicts. A fixed order is only as good as the encoder's numbering.* The same dependence on ordering is what makes or breaks [[Binary Decision Diagrams]].

### Which Value First

---

*Set a variable to the value it had last time. After a jump back, the parts of the problem that were already settled fall into place again.*

- **Phase saving** remembers each variable's last value and uses it for the next guess. Undoing half the trail then costs little, because it tends to be rebuilt as it was.
- **Target phases** remember the longest conflict-free assignment found so far and steer towards it.
- **Rephasing** resets the saved values from time to time: to the original, the inverse, random ones, the best seen, or the result of a short local search.

These mostly help on satisfiable problems. Adding local search in this way took Glucose from 77 to 126 solved *sat* problems on the 2020 competition set, and from 93 to 98 *unsat* ones ([Cai, Zhang, Fleury, Biere, 2022](https://cca.informatik.uni-freiburg.de/papers/CaiZhangFleuryBiere-JAIR22.pdf)).

### Restarts and the Two Modes

---

*A restart drops all guesses and keeps all learned clauses, scores and saved values. It isn't starting over, it is rebuilding the trail in a better order.*

Early guesses were made when the solver knew the least. After a restart, the variables that turned out to matter come first.

How often to restart depends on the answer, which you don't know yet:

| | Focused mode | Stable mode |
|---|---|---|
| Restarts | Very often, when recent clauses look worse than average | Rarely, on a fixed growing schedule |
| Variable choice | VMTF, reacts fast | VSIDS with small bumps |
| Tends to suit | *unsat*: many short clauses | *sat*: settling into one assignment |

Kissat and CaDiCaL switch between the two in phases of growing length. "The idea of stable mode is to change less overall" ([same paper](https://cca.informatik.uni-freiburg.de/papers/CaiZhangFleuryBiere-JAIR22.pdf)).

### Forgetting Clauses

---

*Each conflict adds a clause, and each clause slows propagation. So solvers delete most of what they learn. The question is how to spot the few that will be needed again.*

**LBD, or glue.** Count the distinct decision levels among a clause's literals. In the worked example, $\neg e \vee \neg a$ has LBD 2, since $e$ came from level 3 and $a$ from level 1. Clauses with LBD 2 are called **glue clauses**. They tie one level directly to another, so they fire often. Glucose's authors measured use in conflict analysis ([2009](https://ijcai.org/proceedings/2009/0074.pdf)):

| | 2 | 3 | 4 | 5 |
|---|---|---|---|---|
| Average uses, clauses with this LBD | 1,827 | 295 | 136 | 80 |
| Average uses, clauses with this length | 2,452 | 884 | 305 | 195 |

Keeping low-LBD clauses and halving the rest at intervals solved 176 of 234 industrial problems, where MiniSat solved about 140.

**Tiers.** Kissat keeps tier-1 clauses for good, gives tier-2 clauses a second chance before they go, and takes the rest first. The limits were LBD 2 and 6. Since 2024 it sets them from its own statistics: the LBD below which 50% and 90% of clause uses fall ([Kissat 2024](https://cca.informatik.uni-freiburg.de/papers/BiereFallerFazekasFleuryFroleyksPollitt-SAT-Competition-2024-solvers.pdf)).

**Is LBD needed at all?** The second row of the table already hinted at the answer. In 2025 a group around Kissat tested it on 400 problems ([Learn to Unlearn](https://cca.informatik.uni-freiburg.de/papers/GstreinPollittSchidlerFleuryBiere-SAT25.pdf)):

| Policy | Solved |
|---|---|
| Kissat as submitted | 329 |
| Always keep clauses of up to 10 literals, plus recently used ones | 328 |
| Always keep clauses with LBD up to 3 | 315 |
| Keep everything | 275 |
| Periodically delete everything | 258 |

*Keeping the best clauses unconditionally matters. Whether "best" means short or low LBD hardly does.* Another surprise: for satisfiable problems alone, deleting everything was close to state of the art. Learned clauses there mostly steer the search. For *unsat* they are the proof.

### Inprocessing: Simplify, Search, Repeat

---

*A solver is also an optimizer for formulas. It runs passes that shrink the formula, searches for a while, then runs them again with what it has learned.*

The parallel to a compiler is close: small passes, each with a budget, run in an order found by experiment.

| Pass | What it does | Compiler relative |
|---|---|---|
| Bounded variable elimination (BVE) | Resolve a variable away if the formula doesn't grow | Inlining a definition |
| Subsumption | Delete a clause that a shorter one implies | Redundancy elimination |
| Failed-literal probing | Assume $x$, propagate; on conflict fix $\neg x$ | Branch folding |
| Vivification | Assume a clause's literals false one by one; if propagation settles it early, shorten it | Strength reduction |
| Congruence closure | Find gates in the clauses, merge equal ones | Global value numbering |
| Bounded variable addition (BVA) | Introduce a name for a repeated pattern | Common subexpression elimination |

The last column is my own comparison, meant as a memory aid.

**BVE** is the 1960 method with a brake: remove a variable only if the resolvents are no more than the clauses they replace. CaDiCaL's authors call it "arguably the most effective" technique ([2024](https://cca.informatik.uni-freiburg.de/papers/BiereFallerFazekasFleuryFroleyksPollitt-CAV24.pdf)). For the 32-bit adder identity, a plain version takes the formula from 474 variables to 310 and from 1,419 clauses to 1,206. In the small solver written for this note this did *not* reduce conflicts (1,045 before, 1,080 after), so don't read the smaller formula as a promise.

**BVA** goes the other way and adds variables. If each of two literals appears in front of the same four partial clauses, that is $2 \cdot 4 = 8$ clauses. One new variable does it in $2 + 4 = 6$. A version of it that picks names by structure won the 2023 competition's main track, in front of CaDiCaL ([SBVA](https://arxiv.org/pdf/2307.01904)). It also takes the solver beyond plain resolution.

**Congruence closure** restores what the translation to clauses destroyed. Two identical circuits compared with each other are trivial for a compiler and were very hard for SAT. It shows on the large ones: on 341 such pairs from the 2012 hardware model checking set Kissat went from 338 solved to all 341, and one hard comparison of an optimized circuit with its original went from 2,270 seconds to 1.8 ([SAT 2024](https://cca.informatik.uni-freiburg.de/papers/BiereFazekasFleuryFroleyks-SAT24.pdf)). [[E-Graphs and Equality Saturation]] use the same closure.

**Vivification** helps by a little on average and a lot on some families. Switching it off cost Kissat 9 of 297 problems from 2023 and 5 of 325 from 2024, and 38 of 750 factoring problems ([2025](https://cca.informatik.uni-freiburg.de/papers/PollittFleuryBiereSakallahHeuleChenFisseha-POS25.pdf)).

**The catch: the passes interact.** BVE keeps the formula satisfiable but loses solutions, so the solver logs what it removed and repairs the final assignment by walking that log backwards. Learned clauses and removed clauses must not be mixed up. Järvisalo, Heule and Biere wrote down exact rules for this in 2012, and in doing so found that a version of Biere's own solver Lingeling was wrong, as was its first fix ([Inprocessing Rules](https://www.cs.helsinki.fi/u/mjarvisa/papers/jarvisalo-heule-biere.ijcar12.pdf)). [[Clausal Proof Checking for SAT|Proof checking]] is the practical answer to this kind of bug.

### Assumptions and Failed Assumptions

---

*Most tools don't ask one question but thousands of similar ones. Assumptions let a solver answer them one after the other and keep what it learned.*

`solve(assumptions)` treats a few literals as true for this call only. They are placed as the first guesses. Learned clauses don't depend on them, so they stay valid for the next call. If the answer is *unsat*, the solver reports which assumptions it used: the **failed assumptions**, a ready-made unsat core.

A standard trick turns any clause into an optional one: add a fresh literal, $C \vee \neg s$, and assume $s$ to switch it on. On this one interface rest:

- bounded model checking, one more time step per call ([[Symbolic Model Checking]]);
- [[MaxSAT Algorithms]] and [[Minimal Unsatisfiable Subsets and Correction Sets]], driven by cores;
- [[Exact Logic Synthesis]] and [[SAT-Based Design Debugging]], which raise a size limit step by step.

Inprocessing makes this harder. If a variable was eliminated and the next call mentions it, its clauses must come back. MiniSat had users mark such variables in advance ("freezing"). CaDiCaL restores clauses by itself when needed ([2024](https://cca.informatik.uni-freiburg.de/papers/BiereFallerFazekasFleuryFroleyksPollitt-CAV24.pdf)).

### Inside an SMT Solver

---

*Replace each arithmetic or equality atom by a Boolean variable and let CDCL search. A theory solver watches the assignment and objects, in the form of a clause, when the atoms can't all hold.*

This is **CDCL(T)**, described under the name DPLL(T) by Nieuwenhuis, Oliveras and Tinelli ([JACM 2006](https://homepage.cs.uiowa.edu/~tinelli/papers/NieOT-JACM-06.pdf)). If the search sets $x < 3$ and $x > 5$ both true, the theory solver returns the clause $\neg(x < 3) \vee \neg(x > 5)$. The SAT solver treats it like any other conflict. [[Linear Arithmetic in SMT Solvers]] describes one such theory solver in detail.

For a long time each SMT solver kept its own modified copy of an old SAT solver, because the hooks were deep in the search loop. **IPASIR-UP** (2023) makes the hooks a standard interface ([Fazekas et al.](https://cs.stanford.edu/~niemetz/publications/2023/FazekasNPKSB-SAT23.pdf)):

| Direction | Call | Meaning |
|---|---|---|
| Solver tells the theory | `notify_assignment`, `notify_new_decision_level`, `notify_backtrack` | The trail changed |
| Theory steers | `cb_decide` | Guess this next |
| Theory deduces | `cb_propagate` | This literal follows |
| Theory explains, only if asked | `cb_add_reason_clause_lit` | ... because of this clause |
| Theory has the last word | `cb_check_found_model` | Is this full assignment really a solution? |

The explanation is requested only when conflict analysis needs it, which saves building clauses nobody looks at. With this interface cvc5 replaced its MiniSat-based engine by CaDiCaL and solved 1,080 more of its benchmarks (340,878 against 339,798). The gain was not uniform: on one family of nonlinear problems it lost ground.

**CDCL without a SAT solver.** The idea travels well. Dart's package manager resolves versions with PubGrub, which is "based on the Conflict-Driven Clause Learning algorithm": a version clash is a conflict, and the chain of derived clauses is turned into the error message that explains it ([docs](https://dart.googlesource.com/pub.git/+/764500b8/doc/solver.md)). Clang goes the other way. Its [[Dataflow Analysis|dataflow framework]] has a built-in solver with watched literals but no learning. On a conflict it flips the last guess, and it gives up after a set number of steps ([source](https://clang.llvm.org/doxygen/WatchedLiteralsSolver_8cpp_source.html)). For the small path conditions of one function that is a sensible trade. The first table in this note shows what it would cost on larger ones.

---

## ***What Each Part Is Worth***

---

*One study switched the parts off one at a time. Learning is worth more than everything else, and restarts, for all the attention they get, the least.*

Katebi, Sakallah and Marques-Silva took MiniSat 2.2 and 1,000 problems, each in 10 shuffled versions ([2011](https://ai.dmi.unibas.ch/_files/teaching/fs21/ai/material/ai32-katebi-et-al-sat2011.pdf)):

```mermaid
xychart-beta
    title "Runs solved out of 10,000 (MiniSat 2.2, 1000 s)"
    x-axis ["All on", "No restarts", "No watches", "No VSIDS", "No learning"]
    y-axis "Solved" 0 --> 10000
    bar [9068, 8653, 8409, 6932, 4837]
```

They add a useful distinction. Learning and watched literals helped consistently, on every family. VSIDS and restarts are heuristics, and hurt on some. The study is from 2011 and leaves out inprocessing, which MiniSat did only at the start.

---

## ***What Makes an Instance Hard***

---

*For some formulas there is a proof that CDCL must be slow. For the rest we can mostly tell afterwards.*

**The proven limit.** Plain CDCL builds resolution proofs, so it is never faster than the shortest one. Haken showed in 1985 that "$n+1$ pigeons don't fit into $n$ holes" has only exponentially long resolution proofs (as described by [Mikša and Nordström](https://www.csc.kth.se/~miksa/papers/LongProofs_SAT.pdf)). The small solver shows it: 5,109 conflicts for 7 holes, 24,766 for 8, 147,695 for 9. A person proves it by counting. CDCL can't count. [[Proof Complexity for Solver Builders]] puts this limit next to those of other solver families.

**What gets around it.** New variables (BVA, [[Clausal Proof Checking for SAT|extended resolution]]), [[Pseudo-Boolean Proof Logging|counting arguments]], [[XOR and Algebraic Reasoning in Solvers|linear algebra]] for parity, or [[Symmetry Breaking in SAT|symmetry breaking]], which says "assume pigeon 1 sits in hole 1, since all holes look alike".

**The other direction.** With enough restarts, and ideal guesses, CDCL can find any resolution proof with only polynomial overhead (Pipatsrisawat and Darwiche). Even with random guesses it finds the proofs in which all clauses stay short: with clauses of at most $k$ literals, about $n^{2k+2}$ conflicts are enough ([Atserias, Fichte, Thurley](https://arxiv.org/pdf/1401.3868)). *In words: if short lemmas are enough, CDCL gets there. It is one explanation for why keeping short clauses works.* Backtracking without learning is exponentially weaker. A 2026 result shows this for a concrete, fully deterministic setup with VSIDS, not only for ideal guessing ([arXiv 2603.16156](https://arxiv.org/pdf/2603.16156v1)).

**When learning has nothing to say.** Compare two multipliers, $a \cdot b$ and $b \cdot a$ (for this note):

| Width | Conflicts without learning | With learning |
|---|---|---|
| 5 | 683 | 577 |
| 6 | 2,731 | 2,335 |
| 7 | 10,923 | 9,710 |

Learning saves 11 to 16%, where for the adder it turned $2^{24}$ into 347. Each conflict yields a clause that is too specific to be used again. [[Bit-Vector Solving and Bit-Blasting#Why Multipliers Are Hard for SAT|Bit-Vector Solving]] follows this up.

**Real problems.** SAT is NP-complete, yet industrial formulas with millions of variables get solved. The usual answer is "structure", but no measure of structure explains it. Small backdoors, low treewidth, community structure and the ratio of clauses to variables each fail on data or in theory. In the words of one study, "no parameter proposed to date has been shown to be both strongly correlative and rigorous". Its own candidate, communities within communities, predicts running time fairly well (adjusted $R^2$ about 0.85), less so for cryptography ([Li et al.](https://www.cs.mun.ca/~nfleming/papers/HCS.pdf)).

---

## ***Where It Is Now***

---

*As of December 25, 2026. The search loop is stable. Movement is in what surrounds it: symmetry, structure recovery, proofs, and automated tuning by language models.*

**The 2026 competition** ([slides](https://satcompetition.github.io/2026/downloads/satcomp26slides.pdf), main track, 5,000 seconds per problem):

| Rank | Solver | Solved | Idea |
|---|---|---|---|
| 1 | satsuma-iter+kissat | 276 | Break symmetries in a loop, then Kissat |
| 2 | Kissat-MAB-HyPre | 255 | Kissat picking between heuristics at run time (MAB: multi-armed bandit) |
| 3 | EDA-Kissat-v2 | 240 | Keeps clauses by recent use and length; classifiers pick the settings |

- **[[Symmetry Breaking in SAT|Symmetry]] was the difference.** On unsatisfiable problems the winner solved 149, the next one 121. Its preprocessor finds symmetries, adds only one- and two-literal clauses, simplifies, and repeats. It also writes proofs in the SR format covered in [[Clausal Proof Checking for SAT]]. All results depend on that year's selection of problems, so read this as "this set had symmetric problems", not "symmetry matters most".
- **CaDiCaL 3.0** took over Kissat's recent passes: congruence closure, equivalence sweeping and BVA. On the 400 problems of 2025 it solved 326, against 307 for version 2.0 and 334 for the 2024 Kissat. When the proof has to be checked as well it leads: 166 certified *unsat* answers against 146, because its proofs need no expensive conversion ([SAT 2026](https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.40/LIPIcs.SAT.2026.40.pdf)). Version 3.1.1 came out on [December 16](https://zenodo.org/records/25298565).
- **LBD is losing its place.** The Kissat version sent to the 2026 competition uses clause size "as main metric", where "before it was LBD" ([proceedings](https://repositum.tuwien.at/bitstream/20.500.12708/232006/2/Fazekas-2026-Proceedings%20of%20SAT%20Competition%202026%20%20Solver%20and%20Benchmark%20De...-vor.pdf)). Independently, Cai and colleagues found that on multiplier circuits LBD "has nearly degraded into a simple clause length measure". They replaced it by counting recent uses and then sorting by length. Kissat went from 56 to 60 of 60 circuit problems and about 40% less penalized time, and from 297 to 301 on the 2022 competition set ([2026](https://arxiv.org/pdf/2602.20829)).
- **Tuning by language models.** AE-Kissat-MAB, with heuristics evolved by a language model, won the main track in 2025 with 327 of 400 ([IJCAI 2026](https://ijcai.org/proceedings/2026/257), [2025 slides](https://satcompetition.github.io/2025/satcomp25slides.pdf)). In 2026 such solvers got categories of their own. One of them, Lymphosat, solved the most satisfiable problems (146) with over 100 generated solvers for specific problem families. The organizers ask openly whether that measures generalization or recognition. NVIDIA's SATLUTION reports 347 problems on the 2025 set against 334 for that year's winner. Those are the authors' own runs, not a competition result ([arXiv](https://arxiv.org/pdf/2509.07367v1)).
- **Beyond resolution, carefully.** Factoring gates out of *learned* clauses, not only original ones, gave CaDiCaL some extended-resolution power at "little-to-no overhead" ([SAT 2026](https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.28/LIPIcs.SAT.2026.28.pdf)). The best results are on formulas full of XORs. The authors plan it for the next release.
- **A verified solver exists.** IsaSAT is proved correct in Isabelle down to LLVM IR. In 2023 it solved 166 of the 2022 competition problems, four times its first version, with "still a large gap" to Kissat ([CADE 2023](https://cca.informatik.uni-freiburg.de/papers/FleuryLammich-CADE29-2023.pdf)). Checking the proofs of a fast unverified solver remains the common route.

---

## ***Trade-offs & Open Problems***

---

*Every knob helps one kind of problem and hurts another. The two open questions behind all of them: why it works, and how to tell in advance when it won't.*

| Choice | Helps | Costs |
|---|---|---|
| Keep more clauses | Fewer repeated conflicts | Slower propagation |
| Restart often | *unsat*, escaping bad early guesses | *sat*, where a good assignment gets disturbed |
| More inprocessing | Smaller formula, recovered structure | Time on easy queries, harder incremental use and proofs |
| New variables (BVA) | Shorter proofs, sometimes exponentially | Side conditions when solving incrementally |
| [[Symmetry Breaking in SAT\|Symmetry breaking]] | Counting-type problems, mostly *unsat* ones | Useless without symmetry, can slow down *sat*, needs stronger proof formats |
| One persistent solver with assumptions | Reuses learned clauses | State builds up, order of calls changes the time |

- **Small queries are a different problem.** Competitions reward solving one more hard instance in 5,000 seconds. A compiler or verifier sends thousands of queries that take milliseconds, where start-up cost and incremental reuse count. The incremental tests in the [CaDiCaL 2.0 paper](https://cca.informatik.uni-freiburg.de/papers/BiereFallerFazekasFleuryFroleyksPollitt-CAV24.pdf) show much smaller gains between versions: 133 to 140 of 300.
- **Fragile timing.** Renaming variables or reordering clauses changes the guesses, and sometimes the time by a large factor. Verification tools built on top inherit this; see [[Proof Stability in Auto-Active Verifiers]].
- **Are restarts needed?** For some configurations they give a proven exponential advantage. Whether CDCL *without* restarts can also find every short resolution proof "remain[s] open" ([Li et al.](https://www.cs.mun.ca/~nfleming/papers/RestartsSeparation.pdf)).
- **No warning signs.** Nothing cheap to compute says whether an instance will take a second or a year.
- **Overfitting.** With solvers tuned by models on public benchmarks, held-out evaluation gets harder. The 2026 organizers derived the random seed for selecting problems from the submissions themselves, so that nobody could predict it.

---

## ***Resources***

---

*Read the Handbook chapter for the algorithm, the Chaff paper for the engineering, and the CaDiCaL papers for what a current solver contains.*

**Start here**

- Marques-Silva, Lynce, Malik, [Conflict-Driven Clause Learning SAT Solvers](https://www.cs.princeton.edu/~zkincaid/courses/fall18/readings/SATHandbook-CDCL.pdf), Handbook of Satisfiability.
- Moskewicz et al., [Chaff](https://websrv.cecs.uci.edu/~papers/compendium94-03/papers/2001/dac01/pdffiles/33_1.pdf), DAC 2001. Six pages, still readable as a design document.
- Fichte, Le Berre, Hecher, Szeider, [The Silent (R)evolution of SAT](https://www.cs.rochester.edu/users/faculty/schubert/444/lecture-notes/sat-solving-fichte-et-al23.pdf), CACM 2023.

**The parts**

- Marques-Silva and Sakallah, [GRASP](https://eprints.soton.ac.uk/262031/1/jpms-iccad96.pdf), ICCAD 1996; Sörensson, [Effective SAT Solving](https://core.ac.uk/download/16323146.pdf) (thesis, includes the MiniSat paper).
- Audemard and Simon, [Predicting Learnt Clauses Quality](https://ijcai.org/proceedings/2009/0074.pdf), IJCAI 2009; Gstrein et al., [Learn to Unlearn](https://cca.informatik.uni-freiburg.de/papers/GstreinPollittSchidlerFleuryBiere-SAT25.pdf), SAT 2025; Cai et al., [Rethinking Clause Management](https://arxiv.org/pdf/2602.20829), 2026.
- Biere and Fröhlich, [Evaluating CDCL Variable Scoring Schemes](https://fmv.jku.at/papers/BiereFroehlich-SAT15.pdf), SAT 2015; Cai et al., [Local Search and Target Phases](https://cca.informatik.uni-freiburg.de/papers/CaiZhangFleuryBiere-JAIR22.pdf), JAIR 2022.
- Biere, Järvisalo, Kiesl, [Preprocessing in SAT Solving](https://fmv.jku.at/papers/BiereJarvisaloKiesl-SAT-Handbook-2021-Preprocessing-Chapter-Manuscript.pdf), Handbook, 2021; Järvisalo, Heule, Biere, [Inprocessing Rules](https://www.cs.helsinki.fi/u/mjarvisa/papers/jarvisalo-heule-biere.ijcar12.pdf), IJCAR 2012.
- Biere et al., [Clausal Congruence Closure](https://cca.informatik.uni-freiburg.de/papers/BiereFazekasFleuryFroleyks-SAT24.pdf), SAT 2024; Pollitt et al., [Revisiting Clause Vivification](https://cca.informatik.uni-freiburg.de/papers/PollittFleuryBiereSakallahHeuleChenFisseha-POS25.pdf), 2025; Haberlandt, Green, Heule, [SBVA](https://arxiv.org/pdf/2307.01904), SAT 2023.

**Solvers and interfaces**

- [CaDiCaL 2.0](https://cca.informatik.uni-freiburg.de/papers/BiereFallerFazekasFleuryFroleyksPollitt-CAV24.pdf), CAV 2024, and [CaDiCaL 3.0](https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.40/LIPIcs.SAT.2026.40.pdf), SAT 2026; [Kissat in the 2024 competition](https://cca.informatik.uni-freiburg.de/papers/BiereFallerFazekasFleuryFroleyksPollitt-SAT-Competition-2024-solvers.pdf).
- Nieuwenhuis, Oliveras, Tinelli, [Solving SAT and SAT Modulo Theories](https://homepage.cs.uiowa.edu/~tinelli/papers/NieOT-JACM-06.pdf), JACM 2006; Fazekas et al., [IPASIR-UP](https://cs.stanford.edu/~niemetz/publications/2023/FazekasNPKSB-SAT23.pdf), SAT 2023.
- Fleury and Lammich, [IsaSAT](https://cca.informatik.uni-freiburg.de/papers/FleuryLammich-CADE29-2023.pdf), CADE 2023.

**Why it works, and when it doesn't**

- Katebi, Sakallah, Marques-Silva, [Empirical Study of the Anatomy of Modern SAT Solvers](https://ai.dmi.unibas.ch/_files/teaching/fs21/ai/material/ai32-katebi-et-al-sat2011.pdf), SAT 2011.
- Atserias, Fichte, Thurley, [Many Restarts and Bounded-Width Resolution](https://arxiv.org/pdf/1401.3868); [restarts](https://www.cs.mun.ca/~nfleming/papers/RestartsSeparation.pdf) and [hierarchical community structure](https://www.cs.mun.ca/~nfleming/papers/HCS.pdf).
- [SAT Competition 2026](https://satcompetition.github.io/2026/), with results, solver descriptions and corrections made after the event.

---

## ***Related Notes***

---

*What runs on top of a SAT solver, what checks its answers, and what to use when clauses are the wrong language.*

- [[Bit-Vector Solving and Bit-Blasting]]: where most compiler queries turn into clauses, and why multipliers hurt.
- [[Clausal Proof Checking for SAT]]: how to trust *unsat*, with DRAT, LRAT and the stronger rules.
- [[Linear Arithmetic in SMT Solvers]], [[Nonlinear Arithmetic in SMT Solvers]] and [[SMT Quantifier Instantiation and Triggers]]: the theories around the loop.
- [[Unsat Cores and Proof Production in SMT]] and [[Kernel-Checked SMT Proofs in Proof Assistants]]: what comes out besides yes and no.
- [[Minimal Unsatisfiable Subsets and Correction Sets]] and [[MaxSAT Algorithms]]: loops around failed assumptions.
- [[Pseudo-Boolean Proof Logging]]: reasoning that can count.
- [[Binary Decision Diagrams]]: the older way, which stores all solutions instead of searching for one.
- [[Craig Interpolation in Synthesis and Verification]] and [[Symbolic Model Checking]]: verification built on SAT proofs and incremental calls.
- [[Logic Equivalence Checking]], [[SAT-Based Design Debugging]] and [[Exact Logic Synthesis]]: hardware tools on top.
- [[Translation Validation]], [[Superoptimization]] and [[Program Synthesis]]: compiler tools on top.
- [[Superposition and Saturation Theorem Proving]]: the first-order cousin, which can use a SAT solver inside.
- [[E-Graphs and Equality Saturation]]: congruence closure as the main engine.
- [[Proof Stability in Auto-Active Verifiers]]: living with unpredictable solving times.
- [[Floating-Point Decision Procedures]]: the same learning loop, run on intervals of floats.
- [[Proof Complexity for Solver Builders]]: which formulas no tuning can fix, and which language would.
- [[Symmetry Breaking in SAT]]: the preprocessing step that won the 2026 competition, and why it mostly helps on *unsat*.
- [[XOR and Algebraic Reasoning in Solvers]]: what to add to this loop when a formula is full of parity.
