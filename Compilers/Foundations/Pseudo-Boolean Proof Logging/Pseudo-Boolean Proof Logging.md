---
tags:
  - compilers
  - foundations
  - verification
  - proofs
  - pseudo-boolean
  - cutting-planes
  - veripb
status: complete
sources:
  - https://arxiv.org/pdf/2203.12275
  - https://satcompetition.github.io/2026/downloads/checkers/veripb.pdf
  - https://www.cril.univ-artois.fr/PB26/descr/Documentation_VeriPB_general.pdf
  - https://veripb.org/
  - https://veripb.org/publications.html
  - https://math.uwaterloo.ca/~bico/papers/cpspace.pdf
  - https://www.cs.columbia.edu/~toni/Courses/ProofComplexity2025/ScribeNotes/l3-scribe.pdf
  - https://mlanthology.org/aaai/2020/elffers2020aaai-justifying
  - https://jakobnordstrom.se/docs/publications/VeriPB_CPTAI2020.pdf
  - https://www.csc.kth.se/~jakobn/research/CertifyingParityReasoning_AAAI.pdf
  - https://eprints.gla.ac.uk/270514/2/270514.pdf
  - https://jakobnordstrom.se/docs/publications/CertifiedCoreGuidedMaxSAT_CADE.pdf
  - https://satcompetition.github.io/2023/downloads/satcomp23slides.pdf
  - https://research.chalmers.se/publication/542565/file/542565_Fulltext.pdf
  - https://arxiv.org/pdf/2406.13657
  - https://www.cs.cmu.edu/~bryant/pubdir/fmcad24.pdf
  - https://ijcai.org/proceedings/2024/0938.pdf
  - https://research.chalmers.se/publication/547936/file/547936_Fulltext.pdf
  - https://arxiv.org/html/2511.16637v1
  - https://arxiv.org/html/2511.10273
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol379-cp2026/LIPIcs.CP.2026.43/LIPIcs.CP.2026.43.pdf
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.CP.2026.21
  - https://www.bartbogaerts.eu/articles/2026/012_FMCAD_TrimmingVeriPB/TrimmingPseudoBooleanProofs.pdf
  - https://ceur-ws.org/Vol-4289/paper7.pdf
  - https://www.cril.univ-artois.fr/PB26/files/PB26.pdf
  - https://www.cril.univ-artois.fr/PB26/details.html
  - https://theses.gla.ac.uk/86049/
created: 2026-12-25
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Pseudo-Boolean Constraints|Pseudo-Boolean Constraints]]
    - [[#Cutting Planes: Add, Multiply, Divide|Cutting Planes: Add, Multiply, Divide]]
    - [[#Reverse Unit Propagation, With Slack|Reverse Unit Propagation, With Slack]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Worked Example: Three Pigeons, Two Holes|Worked Example: Three Pigeons, Two Holes]]
    - [[#Redundance: Adding What Isn't Implied|Redundance: Adding What Isn't Implied]]
    - [[#Dominance: Breaking Many Symmetries|Dominance: Breaking Many Symmetries]]
    - [[#Core, Derived and Safe Deletion|Core, Derived and Safe Deletion]]
    - [[#Proving Optimality|Proving Optimality]]
    - [[#From VeriPB to a Verified Checker|From VeriPB to a Verified Checker]]
    - [[#What Different Solvers Log|What Different Solvers Log]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Clause-by-clause proofs work well for plain SAT but become huge when a solver counts, reasons about parity, breaks symmetries or proves optimality. Pseudo-Boolean proofs log those steps as small sums over 0/1 variables, and one checker covers them all.*

- **The idea.** Write every proof line as an inequality such as $x_1 + x_2 + 2\bar x_3 \ge 2$, and justify new lines by adding, multiplying and dividing old ones. This proof system, **cutting planes**, can do everything resolution can, and has short proofs where resolution needs exponentially long ones ([Columbia proof complexity notes, 2025](https://www.cs.columbia.edu/~toni/Courses/ProofComplexity2025/ScribeNotes/l3-scribe.pdf)).
- **VeriPB** is the format and checker. On top of cutting planes it adds two "without loss of generality" rules, **redundance** (which generalizes the RAT rule of [[Clausal Proof Checking for SAT|DRAT]]) and **dominance**, which makes general symmetry breaking checkable ([Bogaerts et al., JAIR 2023](https://arxiv.org/pdf/2203.12275)).
- **One format, many solvers.** SAT, [[MaxSAT Algorithms|MaxSAT]], pseudo-Boolean, constraint programming, subgraph and graph-coloring solvers all emit it ([veripb.org](https://veripb.org/)). The solver doesn't have to reason with inequalities itself; only its proof does.
- **Trust.** VeriPB expands a proof into a stricter kernel format, and **CakePB**, a checker verified in HOL4 down to machine code, checks that ([VeriPB/CakePB, 2026](https://satcompetition.github.io/2026/downloads/checkers/veripb.pdf)).
- **As of December 2026**, the Pseudo-Boolean Competition runs certified tracks for both decision and optimization ([PB26](https://www.cril.univ-artois.fr/PB26/files/PB26.pdf)). Logging is usually cheap. Checking is the bottleneck, taking a median of about 43 times the solving time for one branch-and-bound MaxSAT solver ([AAAI 2026](https://arxiv.org/html/2511.10273)).

---

## ***The Problem***

---

*Many answers compilers and verifiers depend on are claims that nothing better exists. A SAT solver can prove such a claim clause by clause, but the strongest solving techniques do not fit in clauses.*

"This is the smallest circuit", "no schedule is shorter", "this graph can't be colored with 7 registers" and "these packages can't be installed together" are all claims about *absence*. The positive half can be checked by running the artifact. The negative half rests on the solver.

For SAT, [[Clausal Proof Checking for SAT]] solved this: the solver logs clauses and a verified checker replays them. That breaks down in four places:

| Technique | Why clauses struggle | One pseudo-Boolean line instead |
|---|---|---|
| Counting ("at most one of these 100") | needs thousands of clauses or many helper variables | $\sum \bar x_i \ge 99$ |
| Parity (XOR, Gaussian elimination) | adding two XORs takes a chain of helper definitions | add two equalities |
| Symmetry breaking | after the first symmetry is broken, "it is not known how or even if" others can be handled in DRAT ([Faster Certified Symmetry Breaking](https://arxiv.org/html/2511.16637v1)) | one dominance step per constraint |
| Optimality | clauses have no notion of cost | an objective and a bound |

Before proof logging, such solvers either switched these techniques off in certified runs or were trusted. The trust was not always earned: proof logging exposed two bugs in the MaxSAT solver CGSS that it had inherited from its base solver RC2. The final answers happened to be right, but the reasoning behind them wasn't ([CADE 2023](https://jakobnordstrom.se/docs/publications/CertifiedCoreGuidedMaxSAT_CADE.pdf)).

---

## ***Foundations***

---

*Three ideas carry the whole system: a clause is a special case of a 0/1 inequality, dividing and rounding up is the step that resolution lacks, and unit propagation still works once you measure slack.*

### Pseudo-Boolean Constraints

---

*A pseudo-Boolean constraint is a linear inequality over true/false variables counted as 1 and 0.*

$$
\sum_i a_i \ell_i \ge A, \qquad \ell_i \in \{x_i, \bar x_i\}, \quad \bar x_i = 1 - x_i
$$

*In words: give each literal a weight, and require the true ones to weigh at least $A$.* In **normalized form** all coefficients are non-negative, using $\bar x$ where a minus sign would appear.

- The clause $x_1 \vee \bar x_2 \vee x_3$ is $x_1 + \bar x_2 + x_3 \ge 1$.
- "At most one of $x_1, x_2, x_3$" is $\bar x_1 + \bar x_2 + \bar x_3 \ge 2$: at least two are false.
- The negation of a constraint is again a single constraint: $\neg(\sum a_i \ell_i \ge A)$ is $\sum -a_i \ell_i \ge -A + 1$ ([JAIR 2023](https://arxiv.org/pdf/2203.12275)). That is what makes proof by contradiction cheap here.

### Cutting Planes: Add, Multiply, Divide

---

*Cutting planes derives new inequalities from old ones. Adding and multiplying are ordinary algebra; dividing and rounding up is where the integers matter.*

The rules are literal axioms ($\ell \ge 0$), positive integer linear combinations, and **division**:

$$
\frac{\sum_i a_i \ell_i \ge A}{\sum_i \lceil a_i/d \rceil\, \ell_i \ge \lceil A/d \rceil}
$$

*In words: divide a normalized inequality by $d$ and round everything up. This is safe because the left side is always a whole number, so "at least 1.5" means "at least 2".* A refutation ends in $0 \ge 1$.

The idea comes from integer programming: Dantzig, Fulkerson and Johnson, then Gomory, used cuts to solve problems, and Chvátal recast them as a proof system ([Cook, 1990](https://math.uwaterloo.ca/~bico/papers/cpspace.pdf)). It is strictly stronger than resolution. Each resolution step becomes a constant number of cutting-planes steps, while the pigeonhole principle, which needs exponential size in resolution, has polynomial-size cutting-planes proofs ([Columbia notes](https://www.cs.columbia.edu/~toni/Courses/ProofComplexity2025/ScribeNotes/l3-scribe.pdf)). It has limits too: clique-coclique formulas need exponential size, by the same feasible-interpolation argument described in [[Craig Interpolation in Synthesis and Verification]].

A [[Linear Arithmetic in SMT Solvers|Farkas certificate]] is the same thing without division: a list of multipliers that sums to a contradiction. That is enough over the reals, but not over 0/1 values.

### Reverse Unit Propagation, With Slack

---

*Solvers don't want to spell out every step, so the RUP shortcut from clausal proofs carries over: assume the negation, propagate, find a conflict.*

For a normalized constraint and a partial assignment $\rho$, the **slack** is

$$
\text{slack}(\rho) = \sum_{\ell_i \text{ not false under } \rho} a_i \; - \; A
$$

*In words: how much weight can still be lost before the constraint fails.* Negative slack is a conflict. If an unassigned literal has a coefficient larger than the slack, it must be true. On clauses this is ordinary unit propagation.

A constraint $C$ is **RUP** when $F \wedge \neg C$ propagates to a conflict, just as in [[Clausal Proof Checking for SAT#RUP: Checking a Clause by Unit Propagation|clausal proofs]]. So a [[CDCL SAT Solving|SAT solver]] can log each learned clause as one `rup` line and use explicit arithmetic only where it did something cleverer.

---

## ***How We Got Here***

---

*Cutting planes was a theory tool for decades. In 2020 it became a logging format for constraint solvers, in 2022 to 2023 it gained rules strong enough for symmetry, and since 2023 it has had a verified back end and a place in competitions.*

```mermaid
timeline
    title Pseudo-Boolean proof logging
    1987 : Cook, Coullard, Turán compare cutting planes with resolution
    2020 : All-different justified with pseudo-Boolean reasoning (AAAI) : Subgraph and clique solvers certified (IJCAI, CP)
    2021 : Parity reasoning, redundance rule (AAAI)
    2022 : Auditable constraint programming solver (CP) : QMaxSATpb, a certified MaxSAT solver (LPNMR)
    2023 : Dominance and symmetry breaking (JAIR) : VeriPB and CakePB accepted in the SAT Competition
    2024 : Verified subgraph solving end to end (AAAI) : Dominance system shown equivalent to G1
    2025 : Practical certified pseudo-Boolean optimization (CP)
    2026 : Orders with auxiliary variables (AAAI) : Enumeration and graph coloring (CP) : Proof trimming (FMCAD) : PBLean
```

**It started in constraint programming, not SAT (2020).** Constraint solvers have global constraints such as all-different, whose propagators use graph algorithms. Reusing SAT proofs meant weaker propagation or very long proofs. Elffers, Gocht, McCreesh and Nordström showed that all-different has clean pseudo-Boolean justifications ([AAAI 2020](https://mlanthology.org/aaai/2020/elffers2020aaai-justifying)). The follow-up pitch was aimed at implementers: log backtracks as RUP lines, add a few lines of arithmetic where the solver was clever, and let a checker that knows nothing about the problem confirm it. The authors said this found bugs "that conventional testing had missed" ([VeriPB overview, 2020](https://jakobnordstrom.se/docs/publications/VeriPB_CPTAI2020.pdf)).

**Then parity (2021).** Gocht and Nordström added substitution redundancy, making the system a strict generalization of DRAT, and used it for Gaussian elimination. On 39 SAT competition instances, average checking time was 1.71 s against 3,291 s with DRAT ([AAAI 2021](https://www.csc.kth.se/~jakobn/research/CertifyingParityReasoning_AAAI.pdf)).

**Then symmetry (2022 to 2023).** [[Symmetry Breaking in SAT|Symmetry breaking]] had been the best-known hole in certified SAT solving. The dominance rule closed it, and BreakID-kissat, by Bogaerts, Nordström, Oertel and Yıldırımoğlu, won a special prize at the 2023 SAT Competition, the year VeriPB/CakePB was one of three verified checkers entrants could choose ([SAT Competition 2023 slides](https://satcompetition.github.io/2023/downloads/satcomp23slides.pdf)).

**Then trust in the checker itself (2024 on).** CakePB gave the format a verified back end, and later work widened the set of solvers and cut the cost, as the next sections describe.

---

## ***How It Works***

---

*The solver writes constraints and short justifications. Most lines are RUP or explicit arithmetic. A few use a "witness" substitution to argue that a constraint can be added without losing the best solution.*

```mermaid
flowchart LR
    P["Problem<br/>CNF, OPB, graph, CP model"] --> S["Solver<br/>(untrusted)"]
    S -->|"augmented proof<br/>rup, pol, red, dom, soli"| V["VeriPB<br/>checks and elaborates"]
    P --> V
    V -->|"kernel proof<br/>explicit hints and subproofs"| C["CakePB<br/>(verified in HOL4)"]
    P --> C
    C --> R{{"verified conclusion:<br/>UNSAT, or bounds on the optimum"}}
```

| Line | What it does | Is the new constraint implied? |
|---|---|---|
| `pol` | cutting-planes arithmetic, in postfix order | yes |
| `rup` | derived by propagation | yes |
| `red` | redundance-based strengthening, with a witness | not necessarily |
| `dom` | dominance-based strengthening, with a witness and an order | not necessarily |
| `soli` | logs a solution and demands a better one from now on | no, but no better solution is lost |
| `del`, `core` | delete a constraint, or move it to the core set | n/a |

### Worked Example: Three Pigeons, Two Holes

---

*Pigeonhole is the standard formula resolution can't handle at scale. In cutting planes the proof is the argument you'd give aloud: three pigeons, two holes, one too many.*

Variables: $x_1, x_2$ say pigeon 1 is in hole 1 or 2; $x_3, x_4$ the same for pigeon 2; $x_5, x_6$ for pigeon 3. As clauses:

```text
p cnf 6 9
1 2 0      c 1: pigeon 1 has a hole
3 4 0      c 2: pigeon 2 has a hole
5 6 0      c 3: pigeon 3 has a hole
-1 -3 0    c 4: hole 1, not both 1 and 2
-1 -5 0    c 5: hole 1, not both 1 and 3
-3 -5 0    c 6: hole 1, not both 2 and 3
-2 -4 0    c 7: hole 2
-2 -6 0    c 8: hole 2
-4 -6 0    c 9: hole 2
```

The proof, in VeriPB 3.0 syntax (`%` starts a comment):

```text
pseudo-Boolean proof version 3.0
f 9;
pol 4 5 + 6 + 2 d;          % ID 10
pol 7 8 + 9 + 2 d;          % ID 11
pol 1 2 + 3 + 10 + 11 +;    % ID 12
output NONE;
conclusion UNSAT : 12;
end pseudo-Boolean proof;
```

1. **Line 10** adds clauses 4, 5 and 6: $2\bar x_1 + 2\bar x_3 + 2\bar x_5 \ge 3$. Dividing by 2 and rounding up gives $\bar x_1 + \bar x_3 + \bar x_5 \ge 2$, "at most one pigeon in hole 1". Three pairwise clauses became one counting constraint; this is **cardinality detection**.
2. **Line 11** does the same for hole 2.
3. **Line 12** adds everything. The left side has each variable with its negation, which is 6 in total; the right side is $1+1+1+2+2 = 7$. So $6 \ge 7$, or $0 \ge 1$.

*This proof is hand-written. Its arithmetic was checked with a small Python script, not with VeriPB itself.* For $n$ pigeons, the same plan needs one counting constraint per hole and one final sum.

### Redundance: Adding What Isn't Implied

---

*Solvers often add constraints that don't follow from the problem, such as definitions of new variables. The redundance rule accepts one if any solution that breaks it can be patched into one that doesn't, at no extra cost.*

Leaving out the order (next section), $C$ may be added to $F$ with objective $f$ if there is a witness substitution $\omega$ with

$$
F \wedge \neg C \;\vdash\; (F \wedge C)\vert_\omega \;\wedge\; f\vert_\omega \le f
$$

*In words: take any solution that violates $C$. Rewrite it with $\omega$. The result still satisfies $F$, now satisfies $C$, and costs no more.* With a single-literal witness on clauses this is RAT; the general rule corresponds to the [[Clausal Proof Checking for SAT#Beyond RAT: PR and SR|SR rule]] plus an objective.

**Example: name a counting condition.** Introduce a fresh $y$ meaning "at least two of $x_1, x_2, x_3$ are true":

```text
red +2 ~y +1 x1 +1 x2 +1 x3 >= 2 : y -> 0;
red +2 y +1 ~x1 +1 ~x2 +1 ~x3 >= 2 : y -> 1;
```

- The first line says $y$ implies the condition. If a solution breaks it, setting $y = 0$ fixes it.
- The second says the condition implies $y$. If a solution breaks it, then $y = 0$ and at least two of the $x$'s are true, so setting $y = 1$ fixes it without breaking the first line.

One variable and two lines define a threshold that would need a small circuit in clauses. (Hand-written; the two patching arguments were checked over all 16 assignments by script.)

**Parity uses the same trick.** An XOR over $k$ variables is written as $\sum x_i = b + 2B$, where $B$ is an integer made of helper variables that absorb the even part. Adding two such equalities gives a valid equality for the combined XOR, so a Gaussian elimination step is one addition. On Tseitin formulas the proofs grow linearly with formula size, against quadratically for DRAT ([AAAI 2021](https://www.csc.kth.se/~jakobn/research/CertifyingParityReasoning_AAAI.pdf)).

### Dominance: Breaking Many Symmetries

---

*If swapping two things changes nothing, the solver should try only one order. Proving that is easy for one symmetry and hard for several, because fixing one can un-fix another. Dominance avoids the clash with an argument about always moving downhill.*

Suppose $F$ is unchanged by swapping $x_1$ and $x_2$. We'd like to add $x_2 \ge x_1$, which rules out the mirror image $(1, 0)$. Redundance can do this once, with the swap as the witness. But the patched solution must satisfy *everything added so far*, and with several overlapping symmetries "this approach no longer works" ([JAIR 2023, Sec. 4.2](https://arxiv.org/pdf/2203.12275)).

Dominance fixes an order $\preceq$ on solutions, typically lexicographic, and splits the constraints into a **core** set $\mathcal C$ (essentially the original problem) and a **derived** set $\mathcal D$ (what was added later). To add $C$, show for a witness $\omega$:

$$
\mathcal C \wedge \mathcal D \wedge \neg C \;\vdash\; \mathcal C\vert_\omega \;\wedge\; (z\vert_\omega \prec z) \;\wedge\; f\vert_\omega \le f
$$

*In words: a solution that violates $C$ can be mapped to another solution of the core problem that is strictly smaller in the order and costs no more.* (The paper states "strictly smaller" as two proof goals, one of them a contradiction.)

The difference from redundance is what's missing: the new solution need not satisfy $\mathcal D$ or even $C$. If it breaks one of them, "we can repeat the argument" from there. Each step goes strictly down and there are finitely many assignments, so the process ends at a solution that satisfies everything. The checker never runs this loop; knowing that it ends is enough. Each symmetry can therefore be handled on its own.

*Small check:* with $F = \{x_1 + x_2 + x_3 \ge 2\}$, the swap $x_1 \leftrightarrow x_2$ and $C = (x_2 \ge x_1)$, the only solution violating $C$ is $(1,0,1)$. It maps to $(0,1,1)$, which satisfies $F$ and is lexicographically smaller.

**How strong is this?** DRAT, PR and SR in full generality are all equivalent to extended resolution. The dominance system with a lexicographic order is equivalent to G1, the next proof system up, so it is "plausibly strictly stronger" than DRAT, though nobody has proved the two levels differ. A *single* symmetry can be broken inside extended resolution, and so in DRAT ([Kołodziejczyk and Thapen, 2024](https://arxiv.org/pdf/2406.13657)).

**The cost of the order.** Lexicographic order was first encoded as one inequality with weights $2^{n-1}, \dots, 2, 1$:

$$
\sum_{i=1}^{n} 2^{\,n-i}(v_i - u_i) \ge 0
$$

For a symmetry over $k$ of $n$ variables, those big numbers cost $O(nk)$ to log and $O(n^2 + nk^2)$ to check. Encoding the order with helper variables brings that down to $O(k)$ to log and $O(n)$ to check. Among 982 SAT competition instances, CakePB verified 799 with the new encoding and 732 with the old ([AAAI 2026](https://arxiv.org/html/2511.16637v1)).

### Core, Derived and Safe Deletion

---

*In DRAT, deleting a clause can only make the checker's job harder. Once rules can add constraints that aren't implied, careless deletion can make a proof wrong.*

With dominance in play, "arbitrary deletion is unsound, as it can turn satisfiable instances into unsatisfiable ones" ([JAIR 2023, Sec. 3.4](https://arxiv.org/pdf/2203.12275)). So:

- Derived constraints can be deleted freely.
- Deleting a core constraint needs a proof that it could be added back by redundance (**checked deletion**).
- Unchecked core deletion is allowed for plain refutations, under restrictions, and then weaker claims are made: the proof still shows UNSAT, but can no longer show that the reformulated problem is equivalent to the original ([VeriPB/CakePB, 2026](https://satcompetition.github.io/2026/downloads/checkers/veripb.pdf)).

VeriPB also doesn't copy the [[Clausal Proof Checking for SAT#Deletions and the Two Flavors of DRAT|DRAT checkers' habit]] of quietly ignoring deletions of unit clauses.

### Proving Optimality

---

*An optimality proof is a solution plus a refutation: here is a solution of cost 12, and here is why 11 is impossible.*

1. The solver logs each improving solution with `soli`. The checker confirms it and adds $f \le f(\rho) - 1$, "beat this from now on".
2. The solver keeps reasoning, with that bound available like any other constraint.
3. When it derives $0 \ge 1$, no better solution exists.
4. The proof ends with `conclusion BOUNDS LB UB`, giving a proved lower and upper bound. If they match, the value is optimal; if the solver ran out of time, the gap is still certified.

[[MaxSAT Algorithms|Core-guided MaxSAT]] fits this directly: each core becomes a constraint on the objective, and the reformulated objective is justified line by line. Integer-programming cuts fit too. Chvátal-Gomory cuts are exactly the division rule, and mixed-integer rounding cuts can be logged as a short proof by contradiction ([CP 2025](https://research.chalmers.se/publication/547936/file/547936_Fulltext.pdf)).

### From VeriPB to a Verified Checker

---

*VeriPB is a large, convenient, unverified program. It is not the last word: it rewrites each proof into a stricter form for a small verified checker.*

- **Augmented format:** what solvers write. RUP lines need no hints, constraints can be named by position, simple proof goals are found automatically.
- **Kernel format:** what VeriPB's elaboration produces. Propagation hints are listed, IDs are absolute, and `red` and `dom` carry explicit subproofs.
- **CakePB** checks the kernel format. It is verified in HOL4 and compiled by the verified CakeML compiler (see [[Verified Compilers]]). For CNF input the guarantee is that if it prints `s VERIFIED UNSAT`, the input file is unsatisfiable. It may run out of memory, but won't claim something false ([VeriPB/CakePB, 2026](https://satcompetition.github.io/2026/downloads/checkers/veripb.pdf)).

**Verifying the encoding too.** A proof about a list of inequalities says nothing about whether they describe your graph. For subgraph problems, CakePB's front end includes a verified *encoder* from graphs to constraints, so the theorem is about the graph itself. What remains trusted is the definition of the problem, the graph parser's specification, HOL4, and the model of the machine ([AAAI 2024](https://research.chalmers.se/publication/542565/file/542565_Fulltext.pdf)). This closes the "trusting the input" gap that plain clausal checking leaves open.

**PBLean** brings the certificates into Lean 4, so the result is a Lean theorem rather than a checker's verdict. It runs a checker proved sound in Lean as compiled code, which means trusting Lean's compiler, and it is slower: about 3.5 minutes for a 63,000-line proof that CakePB checks in under a second ([Szeider, PoS 2026](https://ceur-ws.org/Vol-4289/paper7.pdf)). Its trade-off is the one in [[Proof Assistant Kernels#Compilers Inside the Kernel: vm_compute, native_compute and native_decide|`native_decide`]].

### What Different Solvers Log

---

*The same few rules cover very different solvers, but at very different prices.*

| Solver type | What the proof has to explain | Cost reported |
|---|---|---|
| SAT with symmetry breaking (BreakID and Kissat) | lex-leader constraints by dominance, learned clauses by RUP | logging slowed the symmetry-breaking step by at most 32% on 99% of instances; 671 of 721 solved instances verified ([JAIR 2023](https://arxiv.org/pdf/2203.12275)) |
| Core-guided MaxSAT (CGSS) | cores, objective rewriting, hardening | median 8.8% slower; checking about 3 times solving ([CADE 2023](https://jakobnordstrom.se/docs/publications/CertifiedCoreGuidedMaxSAT_CADE.pdf)) |
| Pseudo-Boolean optimization (RoundingSat) | conflict analysis, LP Farkas certificates, cuts | logging median 2.7%, worst 46.2%; checking median about 1.4 times solving ([CP 2025](https://research.chalmers.se/publication/547936/file/547936_Fulltext.pdf)) |
| Branch-and-bound MaxSAT (MaxCDCL) | look-ahead bounds, decision-diagram encodings | logging median 19%; checking median 43 times solving, 485 of 695 proofs checked ([AAAI 2026](https://arxiv.org/html/2511.10273)) |
| Constraint programming, 2022 prototype | every propagation of every global constraint | 8 to 61 times slower, with logging its authors call "deliberately pessimal" ([CP 2022](https://eprints.gla.ac.uk/270514/2/270514.pdf)) |
| Constraint programming, table and automaton constraints | propagations, using RUP alone | about 2 to 10 times slower ([CP 2023, IJCAI 2024 abstract](https://ijcai.org/proceedings/2024/0938.pdf)) |
| Subgraph solvers (Glasgow) | the search's filtering and bounding steps | clique: 50 of 54 DIMACS instances verified end to end ([AAAI 2024](https://research.chalmers.se/publication/542565/file/542565_Fulltext.pdf)) |

These come from different papers, machines and time limits, so read down the "what the proof has to explain" column rather than comparing the numbers closely.

---

## ***Where It Is Now***

---

*As of December 25, 2026, pseudo-Boolean proofs are routine in competitions and spreading to new problem types. This year's work is mostly about making checking affordable.*

- **Pseudo-Boolean Competition 2026** had certified tracks for linear decision and optimization problems ([PB26 results](https://www.cril.univ-artois.fr/PB26/files/PB26.pdf)). Counting only checked answers, a RoundingSat variant won each:

  | Track | Winner | Solved, of which certified |
  |---|---|---|
  | DEC-LIN-CERT (492 instances) | roundingsat-satsuma-MIR | 387: 244 checked UNSAT, 143 SAT |
  | OPT-LIN-CERT (585 instances) | roundingsat-opt | 317: 304 checked optimal, 13 checked UNSAT |

  The best solver in the uncertified tracks, Local-PB, solved 399 and 369. It is a different solver, so the gap isn't a pure measure of what certification costs.
- **Input and output were a real limit there.** Solvers could write proofs of up to 100 GiB each. The organizers built a compressing cache file system and ran 13 solvers per node instead of 16, which they put at about a 25% slowdown. Over 5 TB of compressed proofs were produced, about 700 GB of them useful. Checking had 5 hours of CPU time, with VeriPB piped straight into CakePB ([PB26 details](https://www.cril.univ-artois.fr/PB26/details.html)). Not every answer could be checked.
- **SAT Competition 2026** accepts VeriPB/CakePB as one of its verified pipelines, next to the clausal ones ([VeriPB/CakePB, 2026](https://satcompetition.github.io/2026/downloads/checkers/veripb.pdf)).
- **Trimming arrived.** A new VeriPB mode walks the proof backward and drops what the contradiction never used, as DRAT-trim does for clauses, now for the full format including strengthening. On a benchmark set of 2,656 instance-proof pairs (some excluded, such as those where elaboration timed out), geometric means show proofs shrinking by a factor of 6.37 and CakePB's time by 2.57; total checking time improved by 1.81 ([FMCAD 2026](https://www.bartbogaerts.eu/articles/2026/012_FMCAD_TrimmingVeriPB/TrimmingPseudoBooleanProofs.pdf)).
- **Enumeration.** New rules let a proof certify "these are all the solutions", counted over a chosen set of variables, which ordinary strengthening and deletion would break. Both VeriPB and CakePB support it ([McCreesh et al., CP 2026](https://drops.dagstuhl.de/storage/00lipics/lipics-vol379-cp2026/LIPIcs.CP.2026.43/LIPIcs.CP.2026.43.pdf)).
- **Graph coloring.** ZykovColor now emits VeriPB proofs that CakePB checks end to end, which its authors call "the first example of state-of-the-art certified graph colouring" ([CP 2026](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.CP.2026.21)).

**What this means for compilers.** No compiler was found that emits these proofs today. The closest matches are places where compilers already call exact solvers: [[Exact Logic Synthesis]] ("no smaller circuit exists", usually with heavy symmetry breaking), optimal [[Register Allocation]] and [[Stack Frame Layout and Slot Coloring|slot coloring]] (both forms of graph coloring), constraint-based [[Instruction Scheduling]], and [[Superoptimization]]. That list is this note's inference from the solver types above.

---

## ***Trade-offs & Open Problems***

---

*A richer proof system makes proofs shorter and logging easier, and moves the difficulty into the checker.*

| Choice | Gains | Costs |
|---|---|---|
| Pseudo-Boolean instead of clausal | counting, parity, symmetry and optimality in one format | checker does arithmetic, sometimes with very large numbers; no benefit for plain clause learning |
| RUP lines | trivial to log | the checker must propagate over the whole database |
| Explicit `pol` lines | fast to check | the solver must track where each constraint came from |
| Dominance | any number of symmetries | needs an order, a core set and restricted deletion |
| Translate to LRAT instead | reuses existing clausal checkers | proofs over 1,000 times larger on average, and no strengthening rules ([Nukala et al., FMCAD 2024](https://www.cs.cmu.edu/~bryant/pubdir/fmcad24.pdf)) |

- **Checking is the bottleneck.** For branch-and-bound MaxSAT the authors sum it up as "proof logging is feasible with limited overhead, while proof checking remains a challenge" ([AAAI 2026](https://arxiv.org/html/2511.10273)). In clausal proofs the fix was for solvers to write hints. Here the hints are normally filled in by VeriPB's elaboration, which is part of the checking time.
- **Is dominance really needed?** Nobody has shown that redundance alone can't handle general symmetry breaking efficiently; the JAIR paper leaves that as an open question ([JAIR 2023](https://arxiv.org/pdf/2203.12275)). Separating G1 from extended resolution is open too ([Kołodziejczyk and Thapen](https://arxiv.org/pdf/2406.13657)).
- **Not every propagator has a known short proof.** All-different, circuit, regular, table and multiplication constraints are done, each needing its own work; McIlree's 2026 thesis argues that many more can follow ([Glasgow thesis](https://theses.gla.ac.uk/86049/)).
- **Encodings remain a weak spot.** Outside problems with a verified encoder, the proof is about the inequalities, not about the program, circuit or schedule they came from. A compiler would need its own verified encoder, the same obligation as in [[Translation Validation]].
- **Theories are out of scope.** This is reasoning over 0/1 variables. Bounded integers can be encoded in bits, but unbounded arithmetic, arrays and quantifiers need the formats in [[Unsat Cores and Proof Production in SMT]].

---

## ***Resources***

---

*Start with the JAIR paper for the rules, the 2026 VeriPB description for the syntax, and veripb.org for the list of solvers.*

**The system**

- Bogaerts, Gocht, McCreesh, Nordström, [Certified Dominance and Symmetry Breaking for Combinatorial Optimisation](https://arxiv.org/pdf/2203.12275), JAIR 2023.
- [VeriPB and CakePB for the SAT Competition 2026](https://satcompetition.github.io/2026/downloads/checkers/veripb.pdf) and the [general documentation for the PB Competition 2026](https://www.cril.univ-artois.fr/PB26/descr/Documentation_VeriPB_general.pdf).
- [veripb.org](https://veripb.org/) and its [publication list](https://veripb.org/publications.html) (36 entries when read).
- Nordström and coauthors, [VeriPB: The Easy Way to Make Your Combinatorial Search Algorithm Trustworthy](https://jakobnordstrom.se/docs/publications/VeriPB_CPTAI2020.pdf), 2020, a short introduction for implementers.

**Theory**

- Cook, [Cutting-Plane Proofs in Polynomial Space](https://math.uwaterloo.ca/~bico/papers/cpspace.pdf), 1990.
- Columbia, [Proof Complexity 2025, lecture 3 notes](https://www.cs.columbia.edu/~toni/Courses/ProofComplexity2025/ScribeNotes/l3-scribe.pdf): cutting planes against resolution, pigeonhole, lower bounds.
- Kołodziejczyk, Thapen, [The Strength of the Dominance Rule](https://arxiv.org/pdf/2406.13657), 2024.

**Applications**

- Elffers, Gocht, McCreesh, Nordström, [Justifying All Differences Using Pseudo-Boolean Reasoning](https://mlanthology.org/aaai/2020/elffers2020aaai-justifying), AAAI 2020 (abstract read).
- Gocht, Nordström, [Certifying Parity Reasoning Efficiently Using Pseudo-Boolean Proofs](https://www.csc.kth.se/~jakobn/research/CertifyingParityReasoning_AAAI.pdf), AAAI 2021.
- Gocht, McCreesh, Nordström, [An Auditable Constraint Programming Solver](https://eprints.gla.ac.uk/270514/2/270514.pdf), CP 2022.
- Berg, Bogaerts, Nordström, Oertel, Vandesande, [Certified Core-Guided MaxSAT Solving](https://jakobnordstrom.se/docs/publications/CertifiedCoreGuidedMaxSAT_CADE.pdf), CADE 2023.
- McIlree, McCreesh, [Proof Logging for Smart Extensional Constraints](https://ijcai.org/proceedings/2024/0938.pdf), CP 2023 (IJCAI 2024 extended abstract).
- Gocht, McCreesh, Myreen, Nordström, Oertel, Tan, [End-to-End Verification for Subgraph Solving](https://research.chalmers.se/publication/542565/file/542565_Fulltext.pdf), AAAI 2024.
- [Practically Feasible Proof Logging for Pseudo-Boolean Optimization](https://research.chalmers.se/publication/547936/file/547936_Fulltext.pdf), CP 2025.
- [Certified Branch-and-Bound MaxSAT Solving](https://arxiv.org/html/2511.10273), AAAI 2026.
- McIlree, [Pseudo-Boolean Proof Logging for Constraint Propagation Algorithms](https://theses.gla.ac.uk/86049/), PhD thesis, Glasgow 2026 (abstract read).
- [End-to-End Certified Graph Colouring](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.CP.2026.21), CP 2026 (abstract read).

**Faster and wider checking**

- [Faster Certified Symmetry Breaking Using Orders With Auxiliary Variables](https://arxiv.org/html/2511.16637v1), AAAI 2026.
- [Trimming Pseudo-Boolean Proofs](https://www.bartbogaerts.eu/articles/2026/012_FMCAD_TrimmingVeriPB/TrimmingPseudoBooleanProofs.pdf), FMCAD 2026.
- McCreesh, Nordström, Oertel, Tan, [Proof Logging for Projected Enumeration (and Counting?) Problems in VeriPB](https://drops.dagstuhl.de/storage/00lipics/lipics-vol379-cp2026/LIPIcs.CP.2026.43/LIPIcs.CP.2026.43.pdf), CP 2026.
- Szeider, [PBLean: Pseudo-Boolean Proof Certificates for Lean 4](https://ceur-ws.org/Vol-4289/paper7.pdf), PoS 2026.
- [Translating Pseudo-Boolean Proofs into Boolean Clausal Proofs](https://www.cs.cmu.edu/~bryant/pubdir/fmcad24.pdf), FMCAD 2024.
- [PB26 results](https://www.cril.univ-artois.fr/PB26/files/PB26.pdf) and [technical details](https://www.cril.univ-artois.fr/PB26/details.html).

---

## ***Related Notes***

---

*The clausal proofs this extends, the solvers that use it, and the checkers it rests on.*

- [[CDCL SAT Solving]]: the clause-based search, and why it can't count.
- [[Clausal Proof Checking for SAT]]: DRUP, DRAT, LRAT, PR and SR, the clause-based system that VeriPB generalizes.
- [[Bit-Vector Solving and Bit-Blasting]]: multiplier circuits, where counting arguments beat clauses.
- [[MaxSAT Algorithms]]: the core-guided, hitting-set and branch-and-bound solvers whose optimality claims these proofs certify.
- [[Linear Arithmetic in SMT Solvers]]: Farkas certificates and integer cuts, the same arithmetic without the 0/1 restriction.
- [[Unsat Cores and Proof Production in SMT]]: proof formats for theories beyond 0/1 variables.
- [[Kernel-Checked SMT Proofs in Proof Assistants]]: bringing solver certificates into Lean, Isabelle and Rocq, as PBLean does here.
- [[Proof Assistant Kernels]]: HOL4 and Lean, the trusted base under CakePB and PBLean.
- [[Verified Compilers]]: CakeML, which carries CakePB's proof down to machine code.
- [[Craig Interpolation in Synthesis and Verification]]: feasible interpolation, the source of cutting-planes lower bounds.
- [[Minimal Unsatisfiable Subsets and Correction Sets]]: cores, which trimming produces as a by-product.
- [[Exact Logic Synthesis]]: optimality claims and symmetry breaking in circuit synthesis.
- [[Register Allocation]] and [[Instruction Scheduling]]: compiler problems with exact, solver-based formulations.
- [[Binary Decision Diagrams]]: the route used to translate these proofs into clauses.
- [[Translation Validation]]: the same check-the-answer-not-the-tool pattern for compilers.
- [[Proof Complexity for Solver Builders]]: cutting planes compared with its neighbors, and why solvers lose that strength on plain clauses.
- [[Symmetry Breaking in SAT]]: where the lex-leader constraints come from that dominance certifies.
- [[XOR and Algebraic Reasoning in Solvers]]: where parity steps come from, and the XOR-native proof format that competes with this one.
