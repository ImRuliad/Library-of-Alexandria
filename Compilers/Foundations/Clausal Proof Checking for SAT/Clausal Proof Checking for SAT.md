---
tags:
  - compilers
  - foundations
  - verification
  - sat
  - proofs
  - drat
  - lrat
status: complete
sources:
  - https://www.cs.utexas.edu/~marijn/publications/druptrim.pdf
  - https://link.springer.com/doi/10.1007/978-3-319-09284-3_31
  - https://www.cs.utexas.edu/~marijn/drat-trim/
  - https://arxiv.org/pdf/1612.02353
  - https://www21.in.tum.de/~lammich/grat
  - https://www.cs.utexas.edu/users/hunt/FMCAD/FMCAD18/papers/paper58.pdf
  - https://www.cs.utexas.edu/~marijn/publications/ijcar18.pdf
  - https://arxiv.org/pdf/1605.00723
  - https://research.chalmers.se/publication/531575/file/531575_Fulltext.pdf
  - https://arxiv.org/pdf/2109.09665
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.SAT.2023.21
  - https://repositum.tuwien.at/bitstream/20.500.12708/200791/1/Codel-2024-Verified%20Substitution%20Redundancy%20Checking-vor.pdf
  - https://repositum.tuwien.at/bitstream/20.500.12708/200775/1/Hitharth-2024-Extending%20DRAT%20to%20SMT-vor.pdf
  - https://satcompetition.github.io/2022/certificates.html
  - https://satcompetition.github.io/2025/output.html
  - https://satcompetition.github.io/2025/satcomp25slides.pdf
  - https://satcompetition.github.io/2026/output.html
  - https://satcompetition.github.io/2026/downloads/checkers/veripb.pdf
  - https://github.com/satcompetition/2026
  - https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.40/LIPIcs.SAT.2026.40.pdf
created: 2026-12-20
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#RUP: Checking a Clause by Unit Propagation|RUP: Checking a Clause by Unit Propagation]]
    - [[#RAT: Redundant but Not Implied|RAT: Redundant but Not Implied]]
    - [[#Beyond RAT: PR and SR|Beyond RAT: PR and SR]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Worked Example: One Refutation in DRUP, DRAT and LRAT|Worked Example: One Refutation in DRUP, DRAT and LRAT]]
    - [[#Worked Example: RAT Introduces a Definition|Worked Example: RAT Introduces a Definition]]
    - [[#Backward Checking and Core-First Propagation|Backward Checking and Core-First Propagation]]
    - [[#Deletions and the Two Flavors of DRAT|Deletions and the Two Flavors of DRAT]]
    - [[#Hints: LRAT, GRAT and FRAT|Hints: LRAT, GRAT and FRAT]]
    - [[#Verified Checkers|Verified Checkers]]
    - [[#Why RAT Breaks Once Theories Arrive|Why RAT Breaks Once Theories Arrive]]
    - [[#Formats and Checkers at a Glance|Formats and Checkers at a Glance]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A SAT solver's "unsatisfiable" is only as trustworthy as its millions of lines of tuned C, so modern solvers also write a proof: a list of clauses they claim to have derived, each checkable by a small, independent program.*

- **The trick is to log the learned clauses, not the reasoning.** Each logged clause must be checkable by unit propagation alone (the RUP property). The checker redoes a tiny amount of reasoning per clause instead of trusting the solver's ([Heule, Hunt, Wetzler, FMCAD 2013](https://www.cs.utexas.edu/~marijn/publications/druptrim.pdf)).
- **DRAT** (clause additions plus deletions, with the RAT rule for clauses that are redundant but not implied) has been the standard text format since 2014, and DRAT-trim its checker ([Wetzler, Heule, Hunt, SAT 2014](https://link.springer.com/doi/10.1007/978-3-319-09284-3_31)).
- **LRAT** adds hints that name the clauses each step uses, so checking becomes a cheap linear replay, cheap enough for checkers proved correct in ACL2, Coq, Isabelle, CakeML and Lean ([Cruz-Filipe et al., CADE 2017](https://arxiv.org/pdf/1612.02353)).
- **As of December 2026**, the SAT Competition Main track requires every UNSAT answer to come with a proof checked by a formally verified pipeline (cake_lpr, GRAT, VeriPB/CakePB or verified SR checking) ([SAT Competition 2026](https://satcompetition.github.io/2026/output.html)), and CaDiCaL 3.0 emits LRAT directly, which its authors call "instant" to check ([CaDiCaL 3.0, SAT 2026](https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.40/LIPIcs.SAT.2026.40.pdf)).
- **The RAT rule only works for pure SAT.** It preserves satisfiability, not models, so a solver for [[Unsat Cores and Proof Production in SMT|SMT]] may only use the RUP part ([Hitarth et al., FMCAD 2024](https://repositum.tuwien.at/bitstream/20.500.12708/200775/1/Hitharth-2024-Extending%20DRAT%20to%20SMT-vor.pdf)).

---

## ***The Problem***

---

*A "satisfiable" answer is easy to check: plug in the model. An "unsatisfiable" answer claims that no assignment out of $2^n$ works, and the only evidence is the solver's word, unless it writes a proof.*

SAT solvers sit under a great deal of compiler and verification tooling: [[Logic Equivalence Checking]] of netlists, [[Translation Validation]] and [[Superoptimization]] queries, [[Bit-Vector Solving and Bit-Blasting|bit-vector decision procedures]], [[Symbolic Model Checking]] and bounded model checking, [[Exact Logic Synthesis]], and the bit-blasting inside SMT solvers and proof assistants. In almost all of these, the interesting answer is UNSAT: "no counterexample exists", "these two circuits are equivalent", "this transformation is correct".

A wrong UNSAT is silent. The tool reports success and nobody looks further. The solvers that produce these answers are large, heavily optimized and full of inprocessing (variable elimination, subsumption, equivalence reasoning, symmetry handling) whose interactions are hard to test. The 2025 SAT Competition rules treat an unchecked UNSAT as worth nothing: an instance is "not solved" if the proof checker times out ([SAT Competition 2025 slides](https://satcompetition.github.io/2025/satcomp25slides.pdf)).

Classic resolution proofs make the answer checkable but cost too much to produce. Recording the antecedents of every learned clause "requires heavy changes to a solver and large memory" ([FMCAD 2013](https://www.cs.utexas.edu/~marijn/publications/druptrim.pdf)). Clausal proofs make the opposite trade: the solver logs only the clauses it learns and deletes, almost for free, and the checker does the reconstruction work. Most of the field's history since 2013 is about pushing that work back toward the solver just far enough that checking becomes fast and the checker small enough to verify formally.

---

## ***Foundations***

---

*Three redundancy notions, each a strict generalization of the one before: RUP clauses are implied, RAT clauses are not implied but adding them keeps a formula satisfiable, and PR and SR widen what "keeps it satisfiable" can be shown with.*

Notation: a formula $F$ in CNF is a set of clauses; $\bar C$ is the assignment that makes every literal of clause $C$ false; $F \vdash_1 \bot$ means unit propagation on $F$ reaches a conflict.

### RUP: Checking a Clause by Unit Propagation

---

*A clause is RUP when assuming it false and propagating units hits a conflict. That is exactly how a CDCL solver learned it, so logging only the clause is enough.*

$$
C \text{ is RUP for } F \iff F \wedge \bar C \vdash_1 \bot
$$

*In words: set every literal of $C$ to false, propagate, and if some clause ends up with all its literals false, $C$ follows from $F$.* Goldberg and Novikov introduced clausal proofs in 2003, and Van Gelder later named the check reverse unit propagation; as the DRUP-trim paper puts it, "If BCP(F, C¯) derives a conflict, then C is logically implied by F" ([FMCAD 2013](https://www.cs.utexas.edu/~marijn/publications/druptrim.pdf)). A refutation is a sequence of RUP clauses ending in the empty clause. Every clause a CDCL solver learns by conflict analysis is RUP with respect to the clauses it had at the time, which is why logging costs the solver so little.

RUP is the "AT" (asymmetric tautology) property under another name ([LRAT paper](https://arxiv.org/pdf/1612.02353)).

### RAT: Redundant but Not Implied

---

*Some solver techniques add clauses that are not consequences of the formula at all, for example definitions of new variables. RAT lets a proof add such a clause as long as doing so cannot turn a satisfiable formula unsatisfiable.*

$$
C \text{ is RAT on } \ell \in C \text{ for } F \iff \forall D \in F \text{ with } \neg\ell \in D:\; C \vee (D \setminus \{\neg\ell\}) \text{ is RUP for } F
$$

*In words: pick a literal $\ell$ of $C$ (the pivot); for every clause that contains its negation, the resolvent on $\ell$ must itself be checkable by unit propagation.* If there is no clause containing $\neg\ell$, the condition holds trivially, which is the case for a brand-new variable ([Cruz-Filipe et al., LRAT](https://arxiv.org/pdf/1612.02353)).

RAT is **satisfiability-preserving, not equivalence-preserving**: $F$ and $F \wedge C$ are equisatisfiable, but $F \wedge C$ may have fewer models. That makes DRAT strong enough to express extended resolution, blocked-clause addition, bounded variable addition and similar preprocessing. Kiesl, Rebola-Pardo and Heule showed the converse too: extended resolution polynomially simulates DRAT, with a conservative worst-case blow-up of roughly the fourth power of the proof size and much smaller growth in practice (about 20 to 30 times on Tseitin formulas) ([IJCAR 2018](https://www.cs.utexas.edu/~marijn/publications/ijcar18.pdf)). So DRAT and extended resolution are, up to polynomial factors, the same proof system: far stronger than plain resolution, which cannot prove the pigeonhole principle in polynomial size.

### Beyond RAT: PR and SR

---

*RAT witnesses redundancy with a single flipped literal. PR allows a partial assignment as the witness and SR a substitution, which lets proofs express symmetry breaking compactly.*

| Rule | Witness that "adding $C$ keeps $F$ satisfiable" | Example use | Checked by |
|---|---|---|---|
| RUP | none needed: $C$ is implied | every [[CDCL SAT Solving\|CDCL]] learned clause | DRAT-trim, any LRAT checker |
| RAT | the pivot literal | extended resolution, blocked clauses, bounded variable addition | DRAT-trim; LRAT with negative hints |
| PR | a partial assignment $\omega$ that satisfies $C$, with $F\vert_{\bar C} \vdash_1 F\vert_\omega$ | short proofs of mutilated chessboard problems; PR-based preprocessing in the 2nd- and 8th-place 2023 SAT Competition solvers | dpr-trim, cake_lpr (LPR format) |
| SR | a substitution $\sigma$ with $F \wedge \bar C \vdash_1 (F \wedge C)\vert_\sigma$ | symmetry breaking that PR cannot express | dsr-trim and a verified Lean checker (LSR format) |

The PR condition reads: *whatever propagation can derive after falsifying $C$ is enough to show that moving to $\omega$ (which satisfies $C$) loses no model.* Restricting $\omega$ to one literal gives RAT; SR "generalizes PR, such that it can succinctly express a broad range of symmetry-breaking techniques that PR cannot" ([Codel, Avigad, Heule, FMCAD 2024](https://repositum.tuwien.at/bitstream/20.500.12708/200791/1/Codel-2024-Verified%20Substitution%20Redundancy%20Checking-vor.pdf); [Tan, Heule, Myreen, TACAS 2021](https://research.chalmers.se/publication/531575/file/531575_Fulltext.pdf)).

A separate line, **[[Pseudo-Boolean Proof Logging|pseudo-Boolean proofs]]** (VeriPB), logs reasoning over linear inequalities with 0/1 variables instead of clauses. It covers cardinality reasoning, Gaussian elimination and symmetry breaking that are awkward to express clause by clause ([VeriPB/CakePB checker description, 2026](https://satcompetition.github.io/2026/downloads/checkers/veripb.pdf)).

---

## ***How We Got Here***

---

*Clausal proofs went from an idea (2003) to a competition requirement (2013), grew deletions and RAT (2013 to 2014), then hints and verified checkers (2017 onward). Since 2023 the hints come straight from the solver.*

```mermaid
timeline
    title Clausal proofs for SAT
    2003 : Clausal (RUP) proofs, Goldberg and Novikov
    2013 : DRUP and DRUP-trim, backward checking (FMCAD) : Certificates required in SAT Competition UNSAT tracks
    2014 : DRAT and DRAT-trim (SAT)
    2016 : Boolean Pythagorean triples, almost 200 TB DRAT proof
    2017 : LRAT with verified ACL2 and Coq checkers (CADE) : GRAT tool chain, Isabelle-verified gratchk
    2018 : Extended resolution simulates DRAT (IJCAR) : Two flavors of DRAT, unit deletions (FMCAD)
    2020 : cake_lpr validates SAT Competition proofs
    2021 : FRAT format and elaborator (TACAS) : cake_lpr paper (TACAS)
    2023 : CaDiCaL emits LRAT natively, lrat-trim (SAT)
    2024 : Verified SR checking in Lean (FMCAD) : eDRAT for SMT, RUP only (FMCAD)
    2025 : Verified checkers only; 45000 s checking limit
    2026 : CaDiCaL 3.0 with LRAT hints and LIDRUPE (SAT)
```

**From resolution traces to clause logs (2003 to 2014).** Resolution-trace formats (TraceCheck and similar) needed the solver to record antecedents. Clausal proofs dropped that, at the cost of making checking about as expensive as solving. The 2013 DRUP paper made checking practical with two ideas, backward checking and deletion information, and reported that core-first DRUP-trim checked all its Glucose proofs from the SAT 2009 application benchmarks within 900 seconds ([FMCAD 2013](https://www.cs.utexas.edu/~marijn/publications/druptrim.pdf)). DRAT followed so that "all presently known SAT solving and preprocessing techniques" could be validated, with checking time "comparable to the running time of the proof-producing solver" ([SAT 2014](https://link.springer.com/doi/10.1007/978-3-319-09284-3_31)).

**Competitions turn proofs into a requirement (2013 onward).** "Certificates of unsatisfiability have been required for the UNSAT tracks since SAT Competition 2013"; the competition's certificates page, whose text dates from shortly after 2014 (it says the format "is the same as in 2014" and does not name its own year), then extends the requirement to "all participants in the Main track". It also records that "During SAT Competition 2014, a few runs produced proofs of over 100GB, the local storage limit" ([certificates page](https://satcompetition.github.io/2022/certificates.html)). A solver that cannot log its inprocessing cannot compete in the Main track.

**The stress test (2016).** Heule, Kullmann and Marek settled the Boolean Pythagorean triples problem: $\{1,\dots,7824\}$ can be 2-colored with no monochromatic triple $a^2+b^2=c^2$, but $\{1,\dots,7825\}$ cannot. The DRAT proof was "almost 200 terabytes"; they published a 68 GB set of cubes from which it can be regenerated, and checking took "about 16,000 CPU hours" with DRAT-trim ([arXiv 1605.00723](https://arxiv.org/pdf/1605.00723)). Mathematics now had a result whose only proof was a SAT certificate, which made the trustworthiness of the checker a real question.

**Hints and verified checkers (2017 to 2021).** LRAT moved the search for "which clauses does this step use" into an unverified elaborator, leaving a checker simple enough to verify: the ACL2 checker handled a 68,667-clause Pythagorean-triples transformation proof in under 9 seconds, "almost as fast as non-certified checking" ([CADE 2017](https://arxiv.org/pdf/1612.02353)). Lammich's GRAT chain did the same with an Isabelle-verified checker ([GRAT](https://www21.in.tum.de/~lammich/grat)). cake_lpr, verified in HOL4 and compiled by the verified CakeML compiler to x64, "was used to validate the unsatisfiability proofs in the 2020 SAT Competition" ([TACAS 2021](https://research.chalmers.se/publication/531575/file/531575_Fulltext.pdf)). FRAT let solvers emit whatever hints were easy and leave the rest to an elaborator ([Baek, Carneiro, Heule](https://arxiv.org/pdf/2109.09665)).

**Hints from the source (2023 to 2026).** Pollitt, Fleury and Biere extended CaDiCaL to "generate LRAT natively for all procedures implemented in CaDiCaL", removing the DRAT-to-LRAT elaboration step that often took longer than solving ([SAT 2023](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.SAT.2023.21)). CaDiCaL 3.0 (2026) kept "efficient linear proof production with hints" while porting Kissat's inprocessing, and added LIDRUPE for incremental solving with bounded variable addition ([SAT 2026](https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.40/LIPIcs.SAT.2026.40.pdf)).

---

## ***How It Works***

---

*The solver streams additions and deletions; an untrusted elaborator turns them into a hinted proof; a small, ideally verified, checker replays the hints against the original CNF.*

```mermaid
flowchart LR
    CNF[DIMACS CNF] --> S[SAT solver]
    S -->|DRAT / FRAT / LRAT log| E["Elaborator (untrusted)<br/>drat-trim -L, gratgen,<br/>FRAT elaborator, lrat-trim, dpr-trim"]
    CNF --> E
    E -->|LRAT / GRAT / LPR| C["Checker (trusted, verified)<br/>cake_lpr, gratchk,<br/>ACL2 / Coq / Lean checkers"]
    CNF --> C
    C --> V{{"s VERIFIED UNSAT"}}
    E -.->|trimmed core, optimized proof| U[Users: MUS tools, interpolation, debugging]
```

### Worked Example: One Refutation in DRUP, DRAT and LRAT

---

*The same tiny refutation in the three formats shows what each adds: DRUP and DRAT list clauses, LRAT also says which clauses justify each one. Hand-written example, checked with a small hand-written Python RUP/RAT checker, not a production tool.*

The formula has every clause over two variables, so it is unsatisfiable. In DIMACS, with clause IDs 1 to 4 for LRAT:

```text
p cnf 2 4
1 2 0        c clause 1:  x1 or x2
1 -2 0       c clause 2:  x1 or not x2
-1 2 0       c clause 3:  not x1 or x2
-1 -2 0      c clause 4:  not x1 or not x2
```

**DRAT (here also DRUP, since no step needs RAT).** Learn $x_1$, delete a clause no longer needed, derive the empty clause:

```text
1 0
d 1 -2 0
0
```

- `1 0` is RUP: assume $\neg x_1$; clause 1 propagates $x_2$; clause 2 is now false. Conflict.
- `d 1 -2 0` tells the checker it may forget clause 2, keeping the active set (and the work) small.
- `0` (the empty clause) is RUP: $x_1$ is now a unit; clause 3 propagates $x_2$; clause 4 is false.

**LRAT.** Each added clause gets an ID and a list of hints: the clauses that become unit, in order, ending with the one that becomes false.

```text
5 1 0 1 2 0
5 d 2 0
6 0 5 3 4 0
```

- `5 1 0 1 2 0`: clause 5 is $(x_1)$; hints 1 then 2. The checker does no search: it falsifies $x_1$, checks clause 1 is unit (giving $x_2$), checks clause 2 is falsified.
- `5 d 2 0`: at step 5, delete clause 2. LRAT deletion lines start with the current step ID ([LRAT paper](https://arxiv.org/pdf/1612.02353)).
- `6 0 5 3 4 0`: the empty clause, from clause 5 (unit $x_1$), clause 3 (unit $x_2$), clause 4 (conflict).

DRAT-trim also accepts a **binary** encoding with variable-byte literals; its own example shrinks a 26-byte proof to 12 bytes, and on disk the saving is "approximatedly a factor of three" ([DRAT-trim page](https://www.cs.utexas.edu/~marijn/drat-trim/)).

### Worked Example: RAT Introduces a Definition

---

*RAT is what lets a proof add a fresh variable defined as the AND of two others, the core move of extended resolution. Hand-written, checked with the same small script.*

Take any formula over $x_1, x_2$ (and maybe others), and let $x_3$ be unused. Extended resolution adds $x_3 \leftrightarrow (x_1 \wedge x_2)$ as three clauses:

```text
-3 1 0
-3 2 0
3 -1 -2 0
```

- `-3 1 0` with pivot $\neg x_3$: no clause contains $x_3$ yet, so the RAT condition is vacuously true. It is usually *not* RUP, because nothing forces $x_1$ when $x_3$ is free.
- `-3 2 0`: same argument.
- `3 -1 -2 0` with pivot $x_3$: the clauses containing $\neg x_3$ are the two just added. Resolving gives $(x_3 \vee \neg x_1 \vee \neg x_2 \vee x_1)$ and $(x_3 \vee \neg x_1 \vee \neg x_2 \vee x_2)$, both tautologies, so both checks pass.

The new clauses are not implied by the original formula (they mention a variable it never constrains), but any model of the original extends to one of the new formula by setting $x_3 = x_1 \wedge x_2$. In LRAT, a RAT step lists negative hints, one per clause containing the negated pivot, each followed by the positive hints for that resolvent; the paper's own example is `9 1 0 -2 6 8 -5 1 8 -7 6 1 0` ([LRAT paper](https://arxiv.org/pdf/1612.02353)).

### Backward Checking and Core-First Propagation

---

*Most learned clauses never contribute to the final contradiction. Checking from the end backward, and only checking clauses that something needed, skips them.*

- **Forward checking** validates every lemma in order. It can run alongside the solver, but it checks lemmas the refutation never uses ([FMCAD 2013](https://www.cs.utexas.edu/~marijn/publications/druptrim.pdf)).
- **Backward checking** first replays the additions and deletions to reach the end state, then walks back from the empty clause. Each RUP check marks the clauses it used during conflict analysis; "only marked clauses need to be checked" ([DRAT-trim page](https://www.cs.utexas.edu/~marijn/drat-trim/)). Unmarked lemmas are skipped.
- **Core-first unit propagation** prefers clauses already marked, so the set of needed clauses stays small. It "is usually faster than conventional BCP", though not on every large benchmark ([FMCAD 2013](https://www.cs.utexas.edu/~marijn/publications/druptrim.pdf)).

Backward checking has two useful by-products. The marked original clauses form an **unsatisfiable core** (`drat-trim -c` writes this trimmed formula, which MUS extractors can start from), and the marked lemmas form a smaller **optimized proof** (`-l`) ([DRAT-trim page](https://www.cs.utexas.edu/~marijn/drat-trim/)). This is the SAT-level version of the cores discussed in [[Minimal Unsatisfiable Subsets and Correction Sets]], and the starting point for proof-based [[Craig Interpolation in Synthesis and Verification|interpolation]].

### Deletions and the Two Flavors of DRAT

---

*Deletions keep the checker's clause database as small as the solver's. One kind, deleting a clause that is currently a unit reason, is quietly ignored by the standard checkers, so "DRAT" in practice is not quite DRAT on paper.*

Without deletions, the checker would carry every clause the solver ever learned; adding deletion information "can significantly lower the costs to check proofs" ([DRAT-trim page](https://www.cs.utexas.edu/~marijn/drat-trim/)). But Rebola-Pardo and Cruz-Filipe found that checkers implement an **operational** flavor in which "specific clause deletion instructions, called unit deletions, are ignored", while the **specified** flavor honors them ([FMCAD 2018](https://www.cs.utexas.edu/users/hunt/FMCAD/FMCAD18/papers/paper58.pdf)).

- Checkers stay sound: "whenever checkers accept a DRAT refutation of a formula, the latter is indeed unsatisfiable."
- The two sets of accepted proofs are incomparable: "simple proofs which are correct but rejected, or incorrect but accepted, exist."
- It mattered in practice. Of 44 proofs from four SAT Competition 2017 solvers, the specified checker agreed with DRAT-trim on only 18; the authors suspected a common MiniSat-based logging patch, since CaDiCaL's proofs showed no discrepancy.

The newer pseudo-Boolean pipeline drew the lesson: in VeriPB "deletion is made also for unit clauses", and "No such patching of formally incorrect proofs is offered" ([VeriPB/CakePB, 2026](https://satcompetition.github.io/2026/downloads/checkers/veripb.pdf)).

### Hints: LRAT, GRAT and FRAT

---

*DRAT checking is slow because the checker must rediscover which clauses propagate. Hinted formats record that once, so a verified checker can be a simple loop.*

- **LRAT** lists, for every step, the clause IDs to propagate in order, plus negative hints for RAT candidates. LRAT was first produced by extending DRAT-trim with `-L`, not by solvers ([CADE 2017](https://arxiv.org/pdf/1612.02353)).
- **GRAT** is Lammich's hinted format. `gratgen` (unverified, multi-threaded with `-j N`) turns DRAT into GRAT and `gratchk` checks it with a checker "formally verified using the Isabelle/HOL theorem prover". Single-threaded on 235 UNSAT certificates the chain took about 44 hours against 72 for DRAT-trim, at about three times the memory ([GRAT](https://www21.in.tum.de/~lammich/grat)).
- **FRAT** sits between DRAT and LRAT: clause IDs, final-clause lines and *optional* hints. The authors note that "checking a DRAT proof typically takes approximately twice as long as solving the original problem", while LRAT verification is "negligible compared to its solution time". On 96 SAT Race 2019 instances their FRAT toolchain had "a median 84% decrease in elaboration time" versus DRAT-trim and "used only 5.4% as much peak memory" ([Baek, Carneiro, Heule](https://arxiv.org/pdf/2109.09665)).

Native LRAT from the solver removes the elaboration step entirely. CaDiCaL 3.0's authors report LRAT checking as "instant", while DRAT checking "can take more than a factor of 100 the time needed for solving" on some instances ([SAT 2026](https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.40/LIPIcs.SAT.2026.40.pdf)).

### Verified Checkers

---

*A checker is the last trusted link, so the field verifies it formally and, in the best cases, verifies the machine code too.*

$$
\textsf{check}(F, P) = \textsf{true} \;\Longrightarrow\; F \text{ is unsatisfiable}
$$

*In words: if the checker accepts proof $P$ for formula $F$, then $F$ really has no model, whatever the solver or elaborator did.*

| Checker | Prover | Formats | What is trusted |
|---|---|---|---|
| acl2-lrat | ACL2 | LRAT | ACL2's logic and evaluator ([CADE 2017](https://arxiv.org/pdf/1612.02353)) |
| coq-lrat | Coq | LRAT (extends GRIT) | Coq and code extraction ([CADE 2017](https://arxiv.org/pdf/1612.02353)) |
| gratchk | Isabelle/HOL | GRAT | Isabelle and code generation ([GRAT](https://www21.in.tum.de/~lammich/grat)) |
| cake_lpr | HOL4 + CakeML | LRAT, LPR | HOL4 and the DIMACS spec; the verified CakeML compiler carries the theorem to x64 code ([TACAS 2021](https://research.chalmers.se/publication/531575/file/531575_Fulltext.pdf)) |
| LSR checker | Lean 4 | LSR (SR, also RAT/PR) | Lean ([FMCAD 2024](https://repositum.tuwien.at/bitstream/20.500.12708/200791/1/Codel-2024-Verified%20Substitution%20Redundancy%20Checking-vor.pdf)) |
| CakePB | HOL4 + CakeML | VeriPB kernel format | as cake_lpr ([VeriPB/CakePB](https://satcompetition.github.io/2026/downloads/checkers/veripb.pdf)) |

cake_lpr's end-to-end theorem says that if the binary prints `s VERIFIED UNSAT`, the parsed DIMACS input is unsatisfiable. It "scales essentially linearly in the size of the proofs (up to ≈ 10 million proof steps)"; on LRAT it ran about 1.2 to 1.3 times slower than acl2-lrat and generally faster than coq-lrat ([TACAS 2021](https://research.chalmers.se/publication/531575/file/531575_Fulltext.pdf)). The Lean LSR checker was roughly 5 times faster than cake_lpr on proofs taking over a second, and about 10 times slower than the unverified C `lsr-check`; SR proofs had about 0.4% as many lines as their RAT equivalents (geometric mean) ([FMCAD 2024](https://repositum.tuwien.at/bitstream/20.500.12708/200791/1/Codel-2024-Verified%20Substitution%20Redundancy%20Checking-vor.pdf)).

The same pattern, an untrusted search producing a certificate for a small trusted checker, runs through [[Translation Validation]], [[Verified Compilers]] (CakeML is one) and [[Proof Assistant Kernels]]. Lean's `bv_decide` puts an LRAT checker verified in Lean inside the proof assistant itself, as described in [[Kernel-Checked SMT Proofs in Proof Assistants]].

### Why RAT Breaks Once Theories Arrive

---

*RAT may delete models. In pure SAT that is harmless because only satisfiability matters; in SMT, the deleted Boolean model may have been the only one the theory allowed.*

Hitarth, Codel, Lachnitt and Dutertre's example: atoms $p := x < 0$, $q := x \ge 1$, $r := x \ge 2$ and

$$
\varphi = (\neg p \vee q) \wedge (p \vee r) \wedge (q \vee \neg r)
$$

The unit clause $p$ is RAT for $\varphi$ (the only clause with $\neg p$ is $\neg p \vee q$; the resolvent $p \vee q$ is RUP, since falsifying both forces $r$ and then falsifies $q \vee \neg r$). Propositionally, $\varphi$ and $\varphi \wedge p$ are equisatisfiable. In arithmetic they are not: $\varphi$ has the model $x = 2$, but $\varphi \wedge p$ forces $x < 0$ and then $x \ge 1$, a contradiction. "The addition of RAT clauses may eliminate some of the Boolean models for ϕ", so their eDRAT format allows only RUP additions, because "adding a RUP clause preserves all the satisfying models" ([FMCAD 2024](https://repositum.tuwien.at/bitstream/20.500.12708/200775/1/Hitharth-2024-Extending%20DRAT%20to%20SMT-vor.pdf)). The propositional half of the example was checked with the same hand-written script. How eDRAT and other SMT proof formats fit together is covered in [[Unsat Cores and Proof Production in SMT]].

### Formats and Checkers at a Glance

---

*Which format to pick depends on who pays: DRAT is cheapest for the solver, LRAT cheapest for the checker, FRAT a negotiated middle, LPR/LSR and VeriPB for reasoning clauses can't express compactly.*

| Format | Steps | Hints | Typical producer | Checked by |
|---|---|---|---|---|
| DRUP | RUP additions, deletions | no | older solvers | DRUP-trim, DRAT-trim |
| DRAT | RUP/RAT additions, deletions; text or binary | no | most CDCL solvers | DRAT-trim (operational), rupee (specified) |
| LRAT | numbered RUP/RAT additions, deletions | yes, required | DRAT-trim `-L`, FRAT elaborator, CaDiCaL natively | cake_lpr, acl2-lrat, coq-lrat, lrat-trim, Lean `bv_decide` |
| GRAT | elaborated RUP/RAT | yes | gratgen | gratchk |
| FRAT | numbered additions, deletions, final clauses | optional | modified CaDiCaL and others | elaborator to LRAT |
| XLRUP | LRAT-style RUP steps plus XOR additions, from [[XOR and Algebraic Reasoning in Solvers#Writing It Down as a Proof\|XOR-aware solvers]] | yes | CryptoMiniSat | cake_xlrup |
| LPR | LRAT plus PR witnesses | yes | dpr-trim | cake_lpr |
| LSR | LPR plus substitution witnesses | yes | dsr-trim | verified Lean checker, lsr-check |
| VeriPB | pseudo-Boolean cutting planes, redundance, dominance | elaborated to kernel format | PB-logging solvers | VeriPB then CakePB |

---

## ***Where It Is Now***

---

*As of December 2026, a competition UNSAT means a proof accepted by a verified checker, and the leading solver writes hinted proofs whose check is close to free.*

- **SAT Competition 2026.** "All participants in the Main track of this competition must output proofs of unsatisfiabiliy", written to `proof.out` and fed to `dpr-trim`, `gratgen` or `veripb` depending on the pipeline chosen ([2026 output rules](https://satcompetition.github.io/2026/output.html)). The verified back ends are cake_lpr (LRAT and LPR), GRAT, VeriPB/CakePB and verified substitution-redundancy checking. An Experimental track runs with no proof checking ([2026 repository](https://github.com/satcompetition/2026)).
- **SAT Competition 2025** used the same three verified pipelines with a 5,000 s solver limit and a 45,000 s limit for the checker tool chain. The organizers noted "Checking time is roughly similar to solving time" but "LRAT checking is much faster", reported proof-checking issues on some big proofs around 20 GB memory crashes, and asked whether a track should combine solver and checker time ([2025 slides](https://satcompetition.github.io/2025/satcomp25slides.pdf); [2025 output rules](https://satcompetition.github.io/2025/output.html)).
- **CaDiCaL 3.0 (SAT 2026)** ports Kissat's clausal congruence closure, equivalence sweeping and bounded variable addition while keeping hinted LRAT output. On the 2025 benchmarks' UNSAT instances its figure shows 170 for CaDiCaL 3.0 against 168 for Kissat sc2024, and with certification 166 (Lrat-Trim or Dpr-Trim) against 146 for Kissat with DRAT; the caption says total time but the values look like solved counts, so treat the exact units with care ([SAT 2026](https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.40/LIPIcs.SAT.2026.40.pdf)).
- **Incremental proofs.** CaDiCaL 3.0's LIDRUPE extends LIDRUP for incremental solving with bounded variable addition, which its authors describe as the first incremental proof-producing solver to go beyond resolution, to their knowledge ([SAT 2026](https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.40/LIPIcs.SAT.2026.40.pdf)). That matters for [[Symbolic Model Checking|model checkers]] and SMT solvers, which call SAT incrementally.
- **SR has a checker before it has solvers.** As of the FMCAD 2024 paper, "no solver supports SR reasoning"; the verified checker came first, as it did for PR ([FMCAD 2024](https://repositum.tuwien.at/bitstream/20.500.12708/200791/1/Codel-2024-Verified%20Substitution%20Redundancy%20Checking-vor.pdf)).
- **Proofs feed other tools.** Clausal proofs are trimmed and replayed for [[Craig Interpolation in Synthesis and Verification|interpolation]] on CaDiCaL's proof tracer, and LRAT is the certificate behind Lean's `bv_decide` ([[Kernel-Checked SMT Proofs in Proof Assistants]]).

---

## ***Trade-offs & Open Problems***

---

*Every design moves cost between solver, elaborator and checker, and each new solver technique needs a proof rule before it can be used in certified settings.*

| Choice | Gains | Costs |
|---|---|---|
| DRAT (no hints) | near-zero logging overhead; easy to add to any solver | checking can take as long as solving, and in bad cases over 100 times longer ([SAT 2026](https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.40/LIPIcs.SAT.2026.40.pdf)) |
| LRAT from the solver | checking nearly free; simple verified checker | every inprocessing technique must track its antecedents |
| FRAT | solver adds hints only where cheap | still needs an elaborator pass |
| PR / SR / pseudo-Boolean | much shorter proofs for symmetric problems (SR proofs averaged about 0.4% of the lines of RAT proofs) | richer checkers; few solvers produce them |
| Verified checker | trust reduced to a prover and a spec of DIMACS | slower than unverified C (about 10 times for LSR) |

- **Proof size.** The Pythagorean triples proof needed almost 200 TB in DRAT and 16,000 CPU hours to check ([arXiv 1605.00723](https://arxiv.org/pdf/1605.00723)). Short of richer proof systems, the answer has been certificates that regenerate the proof (cubes) rather than store it.
- **Spec drift.** The unit-deletion gap shows that "DRAT" was defined twice, by paper and by checker ([FMCAD 2018](https://www.cs.utexas.edu/users/hunt/FMCAD/FMCAD18/papers/paper58.pdf)). Verified checkers fix one definition, but each verified pipeline fixes its own.
- **Trusting the input.** A verified checker proves that the DIMACS file it parsed is unsatisfiable. Whether that file encodes the user's question (the bit-blaster, the Tseitin encoding, the circuit miter) is a separate trust problem, which is why proof assistants check the encoding in-kernel ([[Kernel-Checked SMT Proofs in Proof Assistants]]).
- **Techniques without rules.** Gaussian elimination, cardinality detection and [[Symmetry Breaking in SAT|symmetry breaking]] need a stronger format than DRAT: [[Pseudo-Boolean Proof Logging|pseudo-Boolean proofs]] for all three, or SR proofs for symmetry breaking, as the winner of the 2026 Main track used ([slides](https://satcompetition.github.io/2026/downloads/satcomp26slides.pdf), [solver descriptions](https://repositum.tuwien.at/bitstream/20.500.12708/232006/2/Fazekas-2026-Proceedings%20of%20SAT%20Competition%202026%20%20Solver%20and%20Benchmark%20De...-vor.pdf)). Otherwise they are switched off in certified runs, and the 2026 VeriPB description says PB logging "becomes relevant only if the solver uses more advanced techniques" ([VeriPB/CakePB](https://satcompetition.github.io/2026/downloads/checkers/veripb.pdf)).
- **Theories.** Only RUP carries over to SMT; theory lemmas need their own certificates ([[Unsat Cores and Proof Production in SMT]]; [[Linear Arithmetic in SMT Solvers]] for Farkas certificates).
- **What counts as solved.** The 2025 organizers' open question, whether a track should charge solver and checker time together, would reward solvers whose proofs check quickly, not just solvers that answer quickly ([2025 slides](https://satcompetition.github.io/2025/satcomp25slides.pdf)).

---

## ***Resources***

---

*Primary papers first, then the tools and competition rules they shaped.*

**Papers**

- Heule, Hunt, Wetzler, [Trimming while Checking Clausal Proofs](https://www.cs.utexas.edu/~marijn/publications/druptrim.pdf), FMCAD 2013 (DRUP, backward checking, core-first propagation).
- Wetzler, Heule, Hunt, [DRAT-trim: Efficient Checking and Trimming Using Expressive Clausal Proofs](https://link.springer.com/doi/10.1007/978-3-319-09284-3_31), SAT 2014.
- Cruz-Filipe, Heule, Hunt, Kaufmann, Schneider-Kamp, [Efficient Certified RAT Verification](https://arxiv.org/pdf/1612.02353), CADE 2017 (LRAT).
- Rebola-Pardo, Cruz-Filipe, [Complete and Efficient DRAT Proof Checking](https://www.cs.utexas.edu/users/hunt/FMCAD/FMCAD18/papers/paper58.pdf), FMCAD 2018 (specified vs operational DRAT).
- Kiesl, Rebola-Pardo, Heule, [Extended Resolution Simulates DRAT](https://www.cs.utexas.edu/~marijn/publications/ijcar18.pdf), IJCAR 2018.
- Heule, Kullmann, Marek, [Solving and Verifying the Boolean Pythagorean Triples Problem via Cube-and-Conquer](https://arxiv.org/pdf/1605.00723), SAT 2016.
- Tan, Heule, Myreen, [cake_lpr: Verified Propagation Redundancy Checking in CakeML](https://research.chalmers.se/publication/531575/file/531575_Fulltext.pdf), TACAS 2021.
- Baek, Carneiro, Heule, [A Flexible Proof Format for SAT Solver-Elaborator Communication](https://arxiv.org/pdf/2109.09665) (FRAT; TACAS 2021, extended version).
- Pollitt, Fleury, Biere, [Faster LRAT Checking Than Solving with CaDiCaL](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.SAT.2023.21), SAT 2023.
- Codel, Avigad, Heule, [Verified Substitution Redundancy Checking](https://repositum.tuwien.at/bitstream/20.500.12708/200791/1/Codel-2024-Verified%20Substitution%20Redundancy%20Checking-vor.pdf), FMCAD 2024.
- Hitarth, Codel, Lachnitt, Dutertre, [Extending DRAT to SMT](https://repositum.tuwien.at/bitstream/20.500.12708/200775/1/Hitharth-2024-Extending%20DRAT%20to%20SMT-vor.pdf), FMCAD 2024.
- Pollitt, Fleury, Fazekas, Froleyks, Schidler, Schreiber, Biere, [CaDiCaL 3.0](https://drops.dagstuhl.de/storage/00lipics/lipics-vol377-sat2026/LIPIcs.SAT.2026.40/LIPIcs.SAT.2026.40.pdf), SAT 2026.

**Tools and rules**

- [DRAT-trim](https://www.cs.utexas.edu/~marijn/drat-trim/) (formats, options, binary DRAT, examples).
- [GRAT tool chain](https://www21.in.tum.de/~lammich/grat) (gratgen, gratchk).
- SAT Competition rules: [certificates (history from 2013)](https://satcompetition.github.io/2022/certificates.html), [2025 output](https://satcompetition.github.io/2025/output.html), [2025 slides](https://satcompetition.github.io/2025/satcomp25slides.pdf), [2026 output](https://satcompetition.github.io/2026/output.html), [2026 repository](https://github.com/satcompetition/2026), [VeriPB/CakePB checker description 2026](https://satcompetition.github.io/2026/downloads/checkers/veripb.pdf).

---

## ***Related Notes***

---

*Where SAT proofs are consumed, extended to theories, or checked inside a proof assistant.*

- [[CDCL SAT Solving]]: the solver that writes these proofs: learning, forgetting and the simplifications that need RAT.
- [[Unsat Cores and Proof Production in SMT]]: SMT proof formats (CPC, Alethe, Z3 logs, eDRAT) built on top of RUP, and how theory lemmas are certified.
- [[Bit-Vector Solving and Bit-Blasting]]: where many of these clauses come from, and why the translation needs its own proof.
- [[Pseudo-Boolean Proof Logging]]: proofs over 0/1 inequalities, which cover the counting, parity, symmetry and optimality steps that clauses handle badly.
- [[Kernel-Checked SMT Proofs in Proof Assistants]]: Lean's `bv_decide` and its verified LRAT checker; reflection vs replay.
- [[Proof Assistant Kernels]]: the small trusted cores that verified checkers ultimately rely on.
- [[Minimal Unsatisfiable Subsets and Correction Sets]]: shrinking the core that backward checking produces.
- [[MaxSAT Algorithms]]: core-guided optimization, which repeatedly extracts SAT cores.
- [[Craig Interpolation in Synthesis and Verification]]: DRUP-based interpolants read off trimmed clausal proofs.
- [[Logic Equivalence Checking]] and [[SAT-Based Design Debugging]]: hardware flows whose UNSAT answers these proofs certify.
- [[Symbolic Model Checking]] and [[Binary Decision Diagrams]]: the SAT-based and BDD-based engines whose verdicts need certifying.
- [[Exact Logic Synthesis]]: "no smaller circuit exists" answers are UNSAT claims.
- [[Translation Validation]] and [[Verified Compilers]]: the certificate-plus-checker pattern for compilers; CakeML compiles cake_lpr.
- [[Effectively Propositional Logic and Decidable Fragments]]: first-order fragments that reduce to SAT-like reasoning.
- [[Linear Arithmetic in SMT Solvers]]: Farkas certificates, the arithmetic counterpart of a RUP step.
- [[Hammers and Premise Selection]]: proof assistants calling external provers and reconstructing their proofs.
- [[Proof Complexity for Solver Builders]]: where RAT, PR and SR sit among proof systems, and how much shorter proofs with new variables get.
- [[Symmetry Breaking in SAT]]: what SR proofs are mostly used for, and how the short clauses they justify are chosen.
- [[XOR and Algebraic Reasoning in Solvers]]: the solvers that write XOR steps, and what the detour through clauses costs.
