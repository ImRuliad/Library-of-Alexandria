---
tags:
  - compilers
  - hardware
  - eda
  - logic-synthesis
  - formal-verification
  - sat
  - model-checking
  - craig-interpolation
status: complete
sources:
  - https://en.wikipedia.org/wiki/Craig_interpolation
  - https://www.karlin.mff.cuni.cz/~krajicek/interpol.pdf
  - https://www.cambridge.org/core/journals/journal-of-symbolic-logic/article/interpolation-theorems-lower-bounds-for-proof-systems-and-independence-results-for-bounded-arithmetic/F12076ADD221B77416830DFB41475A95
  - https://www.cambridge.org/core/journals/journal-of-symbolic-logic/article/lower-bounds-for-resolution-and-cutting-plane-proofs-and-monotone-computations/3AE7865B0EF6CB26B4CF7AB8C15E0DB4
  - https://ai.dmi.unibas.ch/research/reading_group/mcmillan-cav2003.pdf
  - https://research-explorer.ista.ac.at/record/4458
  - https://link.springer.com/doi/10.1007/11817963_14
  - https://www.cs.ox.ac.uk/publications/publication3308-abstract.html
  - https://arxiv.org/pdf/1212.4650
  - https://alcom.ee.ntu.edu.tw/assets/publications/iccad07-fd.pdf
  - https://people.eecs.berkeley.edu/~alanmi/publications/2009/fpga09_mfs.pdf
  - https://alcom.ee.ntu.edu.tw/assets/publications/iccad09-r2f.pdf
  - https://experts.umn.edu/en/publications/reduction-of-interpolants-for-logic-synthesis/
  - https://alcom.ee.ntu.edu.tw/assets/publications/iccad10-eco.pdf
  - https://www.epfl.ch/labs/lap/wp-content/uploads/2018/05/PetkovskaNov14_ConstrainedInterpolationForGuidedLogicSynthesis_ICCAD14.pdf
  - https://csaws.cs.technion.ac.il/~yvizel/files/cav2014_avy.pdf
  - https://dblp.uni-trier.de/rec/bibtex/conf/fmcad/VizelG09
  - https://cs.utexas.edu/~hunt/FMCAD/FMCAD14/proceedings/12_cabodi.pdf
  - https://arxiv.org/pdf/2208.05046
  - https://arxiv.org/abs/2305.11667
  - https://arxiv.org/html/2501.02608v2
  - https://cs.stanford.edu/~niemetz/publications/2026/NiemetzP-TACAS26.pdf
  - https://ceur-ws.org/Vol-4228/short2.pdf
  - https://hwmcc.github.io/2025
created: 2026-12-18
updated: 2026-12-25
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Craig's Theorem|Craig's Theorem]]
    - [[#Strongest and Weakest Interpolants|Strongest and Weakest Interpolants]]
    - [[#Interpolants from Resolution Proofs|Interpolants from Resolution Proofs]]
    - [[#Worked Example: Reading an Interpolant off a Proof|Worked Example: Reading an Interpolant off a Proof]]
    - [[#Why the Interpolant Is Small: Feasible Interpolation|Why the Interpolant Is Small: Feasible Interpolation]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Synthesis: Functional Dependency|Synthesis: Functional Dependency]]
    - [[#Worked Example: Rebuilding XOR from Two Divisors|Worked Example: Rebuilding XOR from Two Divisors]]
    - [[#Synthesis: Resubstitution, Relations and ECO Patches|Synthesis: Resubstitution, Relations and ECO Patches]]
    - [[#Verification: Interpolation-Based Model Checking|Verification: Interpolation-Based Model Checking]]
    - [[#Worked Example: Weak Versus Strong Interpolants in IMC|Worked Example: Weak Versus Strong Interpolants in IMC]]
    - [[#Interpolation Sequences, Avy and IC3|Interpolation Sequences, Avy and IC3]]
    - [[#Software: Predicates and Lazy Abstraction|Software: Predicates and Lazy Abstraction]]
    - [[#Interpolation Beyond Pure SAT|Interpolation Beyond Pure SAT]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*When a SAT solver proves that two sets of constraints cannot both hold, its proof contains a small formula that sits between them and talks only about the variables they share. That formula, a Craig interpolant, is how logic synthesis pulls a new gate's function out of a proof, and how model checkers pull an over-approximation of reachable states out of a failed bug search.*

- **The idea.** If $A \wedge B$ is unsatisfiable, an interpolant $I$ satisfies $A \Rightarrow I$, $I \wedge B$ unsatisfiable, and $I$ mentions only variables common to $A$ and $B$. Craig proved such an $I$ always exists in 1957 ([Wikipedia](https://en.wikipedia.org/wiki/Craig_interpolation)).
- **Cheap to compute.** Given a resolution refutation with $N$ steps, McMillan's rules build $I$ as a circuit in time linear in the proof ([CAV 2003](https://ai.dmi.unibas.ch/research/reading_group/mcmillan-cav2003.pdf)). Krajíček showed the circuit is always polynomial in the proof size ([JSL 1997](https://www.karlin.mff.cuni.cz/~krajicek/interpol.pdf)).
- **In synthesis.** Put one copy of a circuit with $x=1$ in $A$ and another with $x=0$ in $B$, glued on candidate signals $G$. If that is UNSAT, the interpolant is a function $h(G)$ that rebuilds $x$. This is how ABC's `mfs` resubstitutes nodes, how functional dependencies are found in 200K-gate designs, and how ECO patches are cut ([ICCAD 2007](https://alcom.ee.ntu.edu.tw/assets/publications/iccad07-fd.pdf); [FPGA 2009](https://people.eecs.berkeley.edu/~alanmi/publications/2009/fpga09_mfs.pdf)).
- **In verification.** Split a bounded model checking query after the first step. The interpolant over-approximates the states reachable in one step without reaching a bug, and iterating to a fixpoint proves the property for all depths. McMillan's 2003 IMC verified 19 of 20 PicoJava properties where BDD model checking verified none ([CAV 2003](https://ai.dmi.unibas.ch/research/reading_group/mcmillan-cav2003.pdf)).
- **Late 2026.** IC3/PDR dominates hardware model checking (rIC3 won HWMCC 2025's bit-level track with 274 solved, [HWMCC 2025](https://hwmcc.github.io/2025)), but interpolation lives on inside Avy, in software verifiers (IMC was second only to k-induction across 6,024 SV-COMP tasks, [Beyer, Lee, Wendler](https://arxiv.org/pdf/2208.05046)), in new word-level interpolators such as Bitwuzla's ([TACAS 2026](https://cs.stanford.edu/~niemetz/publications/2026/NiemetzP-TACAS26.pdf)), and in synthesis, where one proof can now yield many definitions at once ([Slivovsky 2026](https://ceur-ws.org/Vol-4228/short2.pdf)).

---

## ***The Problem***

---

*Synthesis and verification keep asking existence questions: is there a function of these signals that rebuilds that one, is there an invariant that keeps the circuit away from the bad states. A SAT solver answers yes or no. Interpolation turns its "no" into the object you actually wanted.*

Two questions come up again and again in hardware compilers and checkers:

| Question | Where it arises | What a plain SAT call gives you |
|---|---|---|
| Can node $x$ be rewritten as some function of existing signals $G$? | Resubstitution in [[Don't-Cares and Boolean Relations]], register elimination, ECO patches | UNSAT means "yes, some function exists". Not which one. |
| Can a bad state be reached in any number of steps? | Safety checking, [[Logic Equivalence Checking]] of sequential designs | Bounded model checking says "no bug within $k$ steps". Not "no bug ever". |

The obvious way to get the missing object is to quantify: compute the image of $G$ over all inputs with $x=1$, or compute the set of reachable states. With BDDs that is a quantifier elimination over the whole design, and it blows up. McMillan's 2003 experiments are a blunt summary: standard BDD model checking proved none of 20 PicoJava II properties within 1,800 seconds ([CAV 2003](https://ai.dmi.unibas.ch/research/reading_group/mcmillan-cav2003.pdf)).

Interpolation sidesteps quantification. The SAT solver already had to reason about why $A$ and $B$ conflict, and that reasoning, recorded as a resolution proof, can be compressed into a formula over the shared variables. It is not the exact image, but it is *a* valid answer, which is all either question needs.

---

## ***Foundations***

---

*Three facts carry the whole topic: interpolants always exist, they form a range from strongest to weakest, and any resolution proof can be turned into one in linear time. The strength you get depends on which construction you use.*

### Craig's Theorem

William Craig proved in 1957 that if $\varphi \Rightarrow \psi$ is valid, there is a formula $\rho$ built only from the symbols the two share, with $\varphi \Rightarrow \rho$ and $\rho \Rightarrow \psi$ ([Wikipedia, citing JSL 22(3)](https://en.wikipedia.org/wiki/Craig_interpolation)). Verification uses the "refutation" form, with $\psi = \neg B$:

$$
A \wedge B \models \bot \quad\Longrightarrow\quad \exists I.\ \ A \models I,\quad I \wedge B \models \bot,\quad \mathrm{vars}(I) \subseteq \mathrm{vars}(A) \cap \mathrm{vars}(B)
$$

*In plain English: if $A$ and $B$ contradict each other, there is a summary of $A$ written only in the shared vocabulary that already contradicts $B$.*

Variables are sorted into three kinds: **$A$-local** (only in $A$), **$B$-local** (only in $B$) and **shared**. The interpolant is allowed to speak only about the shared ones.

### Strongest and Weakest Interpolants

For propositional logic the interpolants form an interval:

$$
I_{\text{strong}} = \exists \vec{a}.\ A \qquad\qquad I_{\text{weak}} = \neg \exists \vec{b}.\ B
$$

*In plain English: the strongest interpolant is exactly "what $A$ allows on the shared variables"; the weakest is "anything $B$ forbids". Every formula $I$ with $I_{\text{strong}} \Rightarrow I \Rightarrow I_{\text{weak}}$ is an interpolant.*

The gap between them is freedom. In synthesis it is exactly the don't-care set of the new function. In model checking it is how much a state set is over-approximated. Computing either endpoint means quantifier elimination, which is what we were avoiding, so practical systems pick something in between that falls out of the proof.

### Interpolants from Resolution Proofs

A [[CDCL SAT Solving|CDCL SAT solver]] that says UNSAT can log a **resolution refutation**: a DAG whose leaves are input clauses, whose inner nodes resolve two clauses on a pivot variable, and whose root is the empty clause. McMillan's system attaches a partial interpolant $p(c)$ to every node ([CAV 2003](https://ai.dmi.unibas.ch/research/reading_group/mcmillan-cav2003.pdf)):

| Proof node | McMillan's $p(c)$ |
|---|---|
| Leaf clause from $A$ | The disjunction of its shared literals |
| Leaf clause from $B$ | $\top$ |
| Resolution on an $A$-local pivot | $p(c_1) \vee p(c_2)$ |
| Resolution on any other pivot | $p(c_1) \wedge p(c_2)$ |

The interpolant is $p$ at the empty clause. Building it takes $O(N + L)$ time for $N$ proof nodes and $L$ literals, though the proof itself can be exponentially large ([CAV 2003](https://ai.dmi.unibas.ch/research/reading_group/mcmillan-cav2003.pdf)).

McMillan's system is not the only one. The **symmetric** system usually credited to Pudlák (and Huang and Krajíček) gives $A$ leaves $\bot$, $B$ leaves $\top$, uses OR on $A$-local pivots, AND on $B$-local pivots, and a multiplexer $(x \vee p_1) \wedge (\neg x \vee p_2)$ on a shared pivot $x$. D'Silva, Kroening, Purandare and Weissenbacher unified these as **labelled interpolation systems**: each occurrence of a shared variable is labelled $a$, $b$ or $ab$, and a smaller label gives a stronger interpolant ([VMCAI 2010](https://www.cs.ox.ac.uk/publications/publication3308-abstract.html)). On one proof:

$$
\mathrm{Itp}_{M} \;\Rightarrow\; \mathrm{Itp}_{P} \;\Rightarrow\; \mathrm{Itp}_{M'}
$$

*In plain English: McMillan's interpolant is the strongest of the three standard ones, Pudlák's sits in the middle, and "inverse McMillan" is the weakest.* Strength matters beyond size: Gurfinkel, Rollini and Sharygina proved that a single labelled system supports simultaneous abstraction and tree interpolation exactly when it is at least as strong as Pudlák's, so inverse McMillan only suits path interpolation ([arXiv 1212.4650](https://arxiv.org/pdf/1212.4650)).

### Worked Example: Reading an Interpolant off a Proof

Let $A = (a \vee b) \wedge (\neg a \vee c)$ and $B = \neg b \wedge \neg c$. Here $a$ is $A$-local and $b, c$ are shared. The refutation:

| Step | Clause | How | McMillan $p$ | Pudlák $p$ |
|---|---|---|---|---|
| 1 | $a \vee b$ | leaf in $A$ | $b$ | $\bot$ |
| 2 | $\neg a \vee c$ | leaf in $A$ | $c$ | $\bot$ |
| 3 | $\neg b$ | leaf in $B$ | $\top$ | $\top$ |
| 4 | $\neg c$ | leaf in $B$ | $\top$ | $\top$ |
| 5 | $b \vee c$ | resolve 1, 2 on $a$ ($A$-local) | $b \vee c$ | $\bot$ |
| 6 | $c$ | resolve 5, 3 on $b$ (shared) | $(b \vee c) \wedge \top$ | $(b \vee \bot) \wedge (\neg b \vee \top) = b$ |
| 7 | $\square$ | resolve 6, 4 on $c$ (shared) | $b \vee c$ | $(c \vee b) \wedge (\neg c \vee \top) = b \vee c$ |

*In plain English: $A$ says "if $a$ then $c$, else $b$", so one of $b, c$ must hold; $B$ says neither does. The interpolant $b \vee c$ captures exactly that, without mentioning $a$.* Here both systems agree because the interval is a single point; the next worked example has room for them to differ. Both results were checked by brute force over all assignments.

### Why the Interpolant Is Small: Feasible Interpolation

Krajíček proved that if a set of clauses has a resolution refutation with $k$ clauses, the split has an interpolant computed by a circuit of size $k \cdot n^{O(1)}$, and a *monotone* one when the shared atoms occur only positively on one side ([Krajíček, JSL 1997](https://www.karlin.mff.cuni.cz/~krajicek/interpol.pdf); [Cambridge record](https://www.cambridge.org/core/journals/journal-of-symbolic-logic/article/interpolation-theorems-lower-bounds-for-proof-systems-and-independence-results-for-bounded-arithmetic/F12076ADD221B77416830DFB41475A95)). Proof complexity uses that in reverse: combining it with monotone circuit lower bounds gives a $2^{\Omega(n^{1/4})}$ lower bound on resolution refutations of Clique-Colour formulas (same paper, Corollary 7.3). Pudlák proved the analogous result for cutting planes ([JSL 1997](https://www.cambridge.org/core/journals/journal-of-symbolic-logic/article/lower-bounds-for-resolution-and-cutting-plane-proofs-and-monotone-computations/3AE7865B0EF6CB26B4CF7AB8C15E0DB4)).

For engineers the useful reading is the forward one: **the interpolant is never much bigger than the proof**, so whatever the SAT solver could afford to prove, you can afford to turn into a circuit. Whether that circuit is *good* is a separate problem.

---

## ***How We Got Here***

---

*A theorem of 1950s logic became a proof-complexity tool in the 1990s and an engineering tool in 2003, when McMillan used it to make SAT-based model checking complete. Logic synthesis picked it up from 2007, and software model checking at the same time.*

```mermaid
timeline
    title Craig interpolation, from logic to tools
    1957 : Craig's interpolation theorem (JSL)
    1997 : Feasible interpolation for resolution (Krajíček) and cutting planes (Pudlák)
    2003 : Interpolation-based model checking from resolution proofs (McMillan, CAV)
    2004 : Predicates from interpolants in BLAST (Henzinger, Jhala, Majumdar, McMillan, POPL)
    2006 : Lazy abstraction with interpolants, IMPACT (McMillan, CAV)
    2007 : Functional dependency by interpolation and incremental SAT (ICCAD)
    2009 : mfs resubstitution by interpolation (FPGA); functions from large relations (ICCAD); interpolation sequences (FMCAD)
    2010 : Interpolant strength and labelled systems (VMCAI); proof reduction for smaller interpolants (ICCAD); interpolation-based ECO (ICCAD)
    2014 : Avy combines interpolation sequences with PDR (CAV); constrained interpolation for synthesis (ICCAD)
    2022 : IMC adapted to software in CPAchecker (JAR 2024)
    2025 : DRUP-based interpolants on CaDiCaL 2.0's proof tracer
    2026 : Bit-precise word-level interpolation in Bitwuzla (TACAS); many definitions from one proof (FLoC workshop)
```

- **Logic to proof complexity.** Craig's theorem was a model-theory result. In the 1990s Krajíček and Pudlák noticed that resolution and cutting-plane proofs yield interpolant circuits of polynomial size, which turned circuit lower bounds into proof lower bounds ([Krajíček](https://www.karlin.mff.cuni.cz/~krajicek/interpol.pdf)).
- **Proofs to model checking.** McMillan's CAV 2003 paper used the same construction to compute image over-approximations from BMC refutations, giving "a complete method for finite-state reachability analysis ... based entirely on SAT" ([CAV 2003](https://ai.dmi.unibas.ch/research/reading_group/mcmillan-cav2003.pdf)). On IBM Gigahertz Processor properties it beat structural bounding with BMC and BDD target enlargement on 21 benchmark sets against 3, and resolved all but one of the 28 properties that method left open.
- **Software.** At POPL 2004 Henzinger, Jhala, Majumdar and McMillan used interpolants between the past and future of a spurious error trace as the predicates for refinement, which let BLAST handle C programs of over 130,000 lines ([POPL 2004](https://research-explorer.ista.ac.at/record/4458)). McMillan's IMPACT (CAV 2006) dropped predicate abstraction entirely and labelled an unwinding with interpolants, running up to about 100 times faster on device drivers ([CAV 2006](https://link.springer.com/doi/10.1007/11817963_14)).
- **Synthesis.** The National Taiwan University and Berkeley groups turned the same split into a synthesis primitive: functional dependency (2007), resubstitution in `mfs` (2009), functions from relations (2009) and ECO patches (2010). Their story continues in [[Don't-Cares and Boolean Relations]].

---

## ***How It Works***

---

*Every use follows one pattern: write the question as "$A$ and $B$ cannot both hold", choose the split so the shared variables are the vocabulary you want the answer in, run SAT with proof logging, and read the interpolant off the proof. What changes between uses is what $A$, $B$ and the shared variables are.*

| Use | $A$ | $B$ | Shared variables | Interpolant means |
|---|---|---|---|---|
| Functional dependency, resubstitution | Circuit copy with $x = 1$ | Circuit copy with $x = 0$, divisors tied equal | Divisor outputs $G$ | New function $h(G)$ for $x$ |
| Relation determinization | $\neg R(\vec{x}, y{=}0)$ | $\neg R(\vec{x}, y{=}1)$ | Inputs $\vec{x}$ | A valid function for output $y$ |
| ECO patch | Old circuit with rectification point at 0 | Same with it at 1 | Chosen patch inputs | Patch logic |
| Model checking (IMC) | Current states and one transition | Remaining $k-1$ steps and the bad states | Next-state variables | Over-approximate image |
| Software refinement | Prefix of an infeasible trace | Its suffix | Program variables live at the cut | A predicate for that program point |

### Synthesis: Functional Dependency

Lee, Jiang, Huang and Mishchenko asked: given a target $f$ and base functions $g_1, \dots, g_n$, is there an $h$ with $f(X) = h(g_1(X), \dots, g_n(X))$? Exactly when no input with $f=1$ and no input with $f=0$ produce the same $G$ values. They encode two copies of the circuit ([ICCAD 2007](https://alcom.ee.ntu.edu.tw/assets/publications/iccad07-fd.pdf)):

$$
\underbrace{C_{on} \wedge y_0}_{A} \;\wedge\; \underbrace{C_{off} \wedge \neg y_0^{*} \wedge \textstyle\bigwedge_i (y_i \equiv y_i^{*})}_{B}
$$

*In plain English: copy one has the target at 1, copy two has it at 0, and the base functions agree across copies. If that is unsatisfiable, the base functions can tell the two cases apart, and the interpolant over $y_1..y_n$ is a function that does so.*

Two engineering touches made it scale:

- **Switch variables.** Each equality $y_i \equiv y_i^*$ is guarded by an assumption literal $\alpha_i$. The final conflict clause names only the $\alpha_i$ the proof used, so you learn a small sufficient support for free, and learned clauses carry over between targets.
- **Results.** On ISCAS89 and ITC99 transition functions up to b19 (about 224K nodes), the SAT method found 52 dependent flip-flops in s5378 against 25 for the BDD method, and 283 against 173 after retiming; BDDs ran out of memory on several large circuits. Most interpolants had fewer than 10 support variables. The paper itself notes BDDs still handle the dependency's don't-cares better.

### Worked Example: Rebuilding XOR from Two Divisors

Let $x = a \oplus b$ with divisors $g_1 = a \vee b$ and $g_2 = a \wedge b$.

| $(a, b)$ | $x$ | $(g_1, g_2)$ |
|---|---|---|
| (0, 0) | 0 | (0, 0) |
| (0, 1) | 1 | (1, 0) |
| (1, 0) | 1 | (1, 0) |
| (1, 1) | 0 | (1, 1) |

The on-set image is $\{(1,0)\}$ and the off-set image is $\{(0,0), (1,1)\}$. They are disjoint, so the two-copy formula is UNSAT and a dependency exists. The pattern $(0,1)$ never occurs: it is a satisfiability don't-care.

- Strongest interpolant: $g_1 \wedge \neg g_2$ (true only on the on-image).
- Weakest interpolant: $g_1 \oplus g_2$ (false only on the off-image).
- Both rebuild $x$ on every input, which a brute-force check confirms. Which one a solver returns depends on the proof and the labelling, which is why [[Logic Synthesis with And-Inverter Graphs]] runs synthesis on the result afterwards.
- With $a$ alone as the divisor the images overlap ($a = 0$ appears with $x = 0$ and $x = 1$), the formula is satisfiable, and the counterexample says why.

### Synthesis: Resubstitution, Relations and ECO Patches

- **`mfs` resubstitution.** ABC's don't-care optimizer runs the same two-copy check inside a window, with the node's complete care set built in. When a set of divisors is proven sufficient, it reads the new function off the proof; for 6-LUT targets the support is small enough to compute it as a truth table ([FPGA 2009](https://people.eecs.berkeley.edu/~alanmi/publications/2009/fpga09_mfs.pdf)). The window, care set and simulation filters are explained in [[Don't-Cares and Boolean Relations]].
- **Functions from relations.** Jiang, Lin and Hung determinize a Boolean relation one output at a time: the interpolant of $\neg R(\vec{x},0)$ and $\neg R(\vec{x},1)$ is a valid function for that output, which is then substituted back. It scaled to about 1,700 inputs and outputs where BDDs failed on five of ten circuits, but raw results were about 3x larger and 4x deeper until resynthesized ([ICCAD 2009](https://alcom.ee.ntu.edu.tw/assets/publications/iccad09-r2f.pdf)).
- **Many outputs, one proof.** Slivovsky refutes joint definability of all target variables once and extracts every definition from that single proof with a modified McMillan system, in $O(nm)$ for $n$ outputs and proof size $m$. On 594 Boolean functional synthesis benchmarks it solved 551 against 568 for the one-interpolant-per-output baseline, with circuits a median 2.2x larger; in proof-only mode it solved 579 against 568 ([CI-BD-SOQE 2026](https://ceur-ws.org/Vol-4228/short2.pdf)).
- **ECO patches.** A [[Functional ECO and Patch Generation|functional engineering change order]] fixes a netlist to match a revised spec without resynthesizing it. Wu, Yang, Huang and Jiang first try small fixes from an error-model library; when those fail they pick a rectification signal and patch inputs $V$, make two copies of the old network with the signal at 0 and at 1, and take the interpolant over $V$ as the patch. On s38417 the hybrid patch had 122 nodes against 180 for interpolation alone ([ICCAD 2010 paper](https://alcom.ee.ntu.edu.tw/assets/publications/iccad10-eco.pdf)).
- **Making the interpolant better.** Raw interpolants follow the solver's proof, not the designer's intent. Backes and Riedel modify the proof with incremental SAT to get more compact interpolants ([ICCAD 2010](https://experts.umn.edu/en/publications/reduction-of-interpolants-for-logic-synthesis/)). Petkovska, Novo, Mishchenko and Ienne force chosen base functions into the result by Shannon expansion over two constrained interpolants ("carving"); the standard method left out a required base function in 55.71% of single-function cases on arithmetic circuits against 0% for carving, at about twice the runtime ([ICCAD 2014 paper](https://www.epfl.ch/labs/lap/wp-content/uploads/2018/05/PetkovskaNov14_ConstrainedInterpolationForGuidedLogicSynthesis_ICCAD14.pdf)).

### Verification: Interpolation-Based Model Checking

A safety property says no state in $F$ (bad) is reachable from $I$ (initial) under transition relation $T$. McMillan splits a BMC unrolling after the first step ([CAV 2003](https://ai.dmi.unibas.ch/research/reading_group/mcmillan-cav2003.pdf)):

$$
\underbrace{R(s_0) \wedge T(s_0, s_1)}_{A} \;\wedge\; \underbrace{T(s_1, s_2) \wedge \dots \wedge T(s_{k-1}, s_k) \wedge \textstyle\bigvee_{j \le k} F(s_j)}_{B}
$$

*In plain English: $A$ is "one step from the current state set"; $B$ is "a bad state within the next $k-1$ steps". The shared variables are the state bits $s_1$. If the formula is UNSAT, the interpolant is a set of states that contains every successor of $R$ and from which no bug is reachable within the bound.*

```mermaid
flowchart TD
    S[R := Init] --> Q{SAT on A and B?}
    Q -- SAT and R = Init --> CEX[Real counterexample]
    Q -- SAT and R is bigger than Init --> K[Over-approximation hit a bug that may be spurious: raise k, restart]
    K --> S
    Q -- UNSAT --> P[Interpolant P over next-state bits; rename to current state]
    P --> FIX{P implies R?}
    FIX -- yes --> SAFE[Fixpoint: R is an inductive invariant, property holds]
    FIX -- no --> U[R := R or P]
    U --> Q
```

- **Soundness.** A fixpoint $R$ contains $I$, is closed under $T$ and avoids $F$, so the property holds at every depth. McMillan proves that for every system some $k$ (at most the reverse depth) makes the loop terminate, and observes it often stops at $k$ much smaller than that.
- **Why interpolants converge fast.** Exact images grow one step per iteration, as [[Binary Decision Diagrams|BDD]] reachability in [[Symbolic Model Checking]] does. Interpolants generalize, keeping only what the proof needed to rule out a bug within $k$ steps, so they often jump straight to an invariant.
- **Results.** PicoJava II: 19 of 20 properties, versus 18 for proof-based abstraction and none for BDDs, with interpolation winning 16 head-to-head and by two orders of magnitude in five or six cases ([CAV 2003](https://ai.dmi.unibas.ch/research/reading_group/mcmillan-cav2003.pdf)).

### Worked Example: Weak Versus Strong Interpolants in IMC

Take eight states, initial state 0, bad state 7, and transitions $0 \to 1 \to 2 \to 3 \to 1$ and $4 \to 5 \to 6 \to 7 \to 7$. The reachable states are $\{0,1,2,3\}$, and the bad chain $4 \to 5 \to 6 \to 7$ is unreachable but three steps long.

| Bound $k$ | Weakest interpolant from $R = \{0\}$ | IMC with weakest interpolants | IMC with strongest (exact image) |
|---|---|---|---|
| 1 | $\{0, \dots, 6\}$ | Contains 4, 5, 6; next query is SAT: spurious, raise $k$ | Fixpoint $\{0,1,2,3\}$ after 3 iterations |
| 2 | $\{0, \dots, 5\}$ | Spurious again | Same, 3 iterations |
| 3 | $\{0, \dots, 4\}$ | Spurious again | Same, 3 iterations |
| 4 | $\{0,1,2,3\}$ | Fixpoint after 1 iteration | Same, 3 iterations |

*In plain English: a weak interpolant over-approximates aggressively, which converges in one jump once $k$ reaches the length of the unreachable bad chain, but triggers false alarms before that. A strong one never over-approximates and behaves like ordinary forward reachability, one step per iteration.* Real solvers sit between the two and you cannot choose the point exactly; that is the engineering tension in every interpolation-based checker. The table was computed by brute force over the eight states in a short Python script.

### Interpolation Sequences, Avy and IC3

- **Sequences.** Instead of splitting the unrolling once, split it after every frame. An interpolation sequence $I_1, \dots, I_k$ from one proof gives an over-approximation of the states at each depth, the basis of Vizel and Grumberg's interpolation-sequence method ([FMCAD 2009, dblp record](https://dblp.uni-trier.de/rec/bibtex/conf/fmcad/VizelG09)), which Avy builds on.
- **IC3 changed the field.** IC3/PDR builds the per-frame over-approximations itself, one small clause at a time, without unrolling. It is now the default engine; see [[Hardware Model Checking with IC3 and k-Induction]].
- **Avy combines them.** Vizel and Gurfinkel extract a sequence interpolant from a BMC proof, then use PDR's inductive generalization to turn it into clauses and feed them into the next BMC query. On 328 HWMCC'12 and '13 industrial cases with a 900 s limit, Avy solved 100, against 87 for PDR and 88 for ABC's implementation of McMillan's interpolation, and the virtual best of the three solved at least a third more than any one ([CAV 2014](https://csaws.cs.technion.ac.il/~yvizel/files/cav2014_avy.pdf)).
- **Incremental interpolation.** Cabodi, Palena and Pasini's guided-refinement variant beat standard interpolation on several hard Intel benchmarks, but in their own portfolio IC3 covered 47 of 116 solved problems and the interpolation variant 10 ([FMCAD 2014](https://cs.utexas.edu/~hunt/FMCAD/FMCAD14/proceedings/12_cabodi.pdf)). They name the redundancy of interpolant circuits as a central obstacle.

### Software: Predicates and Lazy Abstraction

The same split works on program paths. Take a spurious error trace, cut it at each program point, and the interpolant between "what happened before" and "what happens after" is a predicate over the variables live there that rules out the error. That predicate is exactly the kind of loop fact [[Loop Invariants and Hoare Logic]] asks a human to write, and the kind of abstract domain element [[Abstract Interpretation]] computes by widening.

- **BLAST (POPL 2004)** used such interpolants to choose predicates per location, keeping abstractions small enough for 130K-line C programs ([POPL 2004](https://research-explorer.ista.ac.at/record/4458)).
- **IMPACT (CAV 2006)** labels an unwinding of the program directly with interpolants and covers nodes when labels imply each other, up to about 100x faster than predicate abstraction on drivers ([CAV 2006](https://link.springer.com/doi/10.1007/11817963_14)).
- **IMC for software.** Beyer, Lee and Wendler ported McMillan's hardware algorithm to CPAchecker with large-block encoding (a symbolic program counter gave weak interpolants) and MathSAT5 for interpolation. On 6,024 SV-COMP'22 tasks: IMC 2,766 correct results, k-induction 3,157, IMPACT 2,413, predicate abstraction 2,346, PDR 1,599, with 100 tasks only IMC solved compared with k-induction ([JAR 2024, arXiv 2208.05046](https://arxiv.org/pdf/2208.05046)).

### Interpolation Beyond Pure SAT

Software and word-level hardware need interpolants in theories, not just over bits.

| Solver | How it interpolates (as described in 2026) |
|---|---|
| MathSAT | Layered: reductions such as to linear integer arithmetic, with a bit-level fallback for bit-vectors |
| SMTInterpol | Bit-vectors via non-linear integer arithmetic; tree interpolants with quantifiers from one proof ([arXiv 2305.11667](https://arxiv.org/abs/2305.11667)) |
| OpenSMT | `produce-interpolants`; tree interpolation for propositional problems |
| cvc5 | Rephrases the interpolation query as a SyGuS synthesis problem |
| Z3 | Reduces interpolation to constrained Horn clauses solved by Spacer (see [[Constrained Horn Clause Solving]]) |
| Bitwuzla (2026) | Extracts from SAT proofs, lifts the result back to word level, simplifies |

Rows follow Niemetz and Preiner's survey of related work ([TACAS 2026](https://cs.stanford.edu/~niemetz/publications/2026/NiemetzP-TACAS26.pdf)) except where cited.

---

## ***Where It Is Now***

---

*As of December 2026, interpolation is no longer the headline engine in hardware model checking, but it is a standard building block: inside hybrid checkers, inside software verifiers, inside synthesis passes, and newly inside word-level SMT solvers. The active work is about getting good interpolants out of modern solvers that were not built to log proofs.*

- **Hardware competitions are IC3 territory.** In HWMCC 2025 (October 2025, with FMCAD) the certified bit-level safety ranking was rIC3 274, rIC3-multi 266, supercar 255, aic3 248, then Avy 226, the one entry known to be interpolation-based ([HWMCC 2025](https://hwmcc.github.io/2025)). The competition page does not list each entry's engines.
- **Modern SAT solvers and proofs.** Classic interpolation needs a resolution proof, but modern solvers do heavy inprocessing. Khouri and Vizel rebuilt [[Clausal Proof Checking for SAT|DRUP]]-based interpolation on CaDiCaL 2.0's Tracer API without modifying the solver, trimming and replaying the proof and minimizing the core in a separate solver. On HWMCC'19, the minimizing configuration solved 206 of 317 against 205 for the Glucose baseline; modest gains, but on a solver that can now be upgraded freely ([arXiv 2501.02608](https://arxiv.org/html/2501.02608v2)).
- **Word-level interpolation.** Bitwuzla gained bit-precise interpolants and interpolation sequences in 2026. In the Pono model checker on 839 HWMCC benchmarks it outperformed MathSAT as the interpolator for every engine except ic3ia, while on 786 Lustre models in Kind 2 MathSAT stayed ahead; interpolation was 7.4% of Pono's runtime on average ([TACAS 2026](https://cs.stanford.edu/~niemetz/publications/2026/NiemetzP-TACAS26.pdf)).
- **Software verification.** IMC is a competitive algorithm in CPAchecker, second only to k-induction in correct results on the SV-COMP'22 study ([Beyer, Lee, Wendler](https://arxiv.org/pdf/2208.05046)).
- **Synthesis.** Interpolation-based resubstitution remains in ABC's `mfs` family, run by default in Yosys's LUT flow (details in [[Don't-Cares and Boolean Relations]]). Research has moved to multi-output extraction from a single proof (Slivovsky, July 2026) and to exact synthesis under relations ([[Exact Logic Synthesis]]).
- **A field with its own meeting.** FLoC 2026 in Lisbon hosted a workshop dedicated to Craig interpolation, Beth definability and second-order quantifier elimination ([CI-BD-SOQE 2026](https://ceur-ws.org/Vol-4228/short2.pdf)).

---

## ***Trade-offs & Open Problems***

---

*An interpolant is whatever the proof happened to contain. That makes it cheap and general, and also unpredictable in size, structure and strength.*

| Strength | Weakness |
|---|---|
| Linear-time extraction from a proof you already have | Needs proof logging, which costs memory and fights solver inprocessing |
| Generalizes beyond what was asked (fast IMC convergence, don't-cares for free) | Over-general interpolants cause spurious counterexamples and restarts |
| Works for any split: synthesis, ECO, model checking, software | Quality depends on SAT heuristics that ignore your goal (structure, delay, area) |
| Circuit size polynomial in proof size | Proof size can be exponential, and interpolant circuits are highly redundant |

Open problems:

- **Controlling strength.** Labelled systems give a few fixed points in the interval; picking the right strength per query, or mixing systems, is still mostly empirical ([VMCAI 2010](https://www.cs.ox.ac.uk/publications/publication3308-abstract.html); [arXiv 1212.4650](https://arxiv.org/pdf/1212.4650)).
- **Compaction.** Interpolant circuits need simplification before they are usable; heavy redundancy removal often costs more than it saves ([FMCAD 2014](https://cs.utexas.edu/~hunt/FMCAD/FMCAD14/proceedings/12_cabodi.pdf)).
- **Synthesis quality.** Raw interpolants are often bigger and deeper than a designer's circuit, which is why proof reduction, carving and resynthesis exist ([ICCAD 2009](https://alcom.ee.ntu.edu.tw/assets/publications/iccad09-r2f.pdf); [ICCAD 2014 paper](https://www.epfl.ch/labs/lap/wp-content/uploads/2018/05/PetkovskaNov14_ConstrainedInterpolationForGuidedLogicSynthesis_ICCAD14.pdf)).
- **Multi-output cost.** Single-proof extraction of $n$ definitions is $O(nm)$; reducing that is named as the main open problem ([Slivovsky 2026](https://ceur-ws.org/Vol-4228/short2.pdf)).
- **Theories.** [[Bit-Vector Solving and Bit-Blasting|Bit-vector]] interpolants are still produced by reductions or bit-blasting and lifting, and which solver interpolates best depends on the engine and benchmark family ([TACAS 2026](https://cs.stanford.edu/~niemetz/publications/2026/NiemetzP-TACAS26.pdf)).

---

## ***Resources***

---

*Read McMillan 2003 first; it is short and has everything. Then D'Silva et al. on strength, the ICCAD 2007 paper for the synthesis view, and Avy for how interpolation fits next to IC3.*

**Foundations**

- [Craig interpolation (Wikipedia)](https://en.wikipedia.org/wiki/Craig_interpolation), for Craig's 1957 theorem and its constructive propositional proof.
- Jan Krajíček, [Interpolation theorems, lower bounds for proof systems, and independence results for bounded arithmetic (JSL 1997)](https://www.karlin.mff.cuni.cz/~krajicek/interpol.pdf); [journal record](https://www.cambridge.org/core/journals/journal-of-symbolic-logic/article/interpolation-theorems-lower-bounds-for-proof-systems-and-independence-results-for-bounded-arithmetic/F12076ADD221B77416830DFB41475A95).
- Pavel Pudlák, [Lower bounds for resolution and cutting plane proofs and monotone computations (JSL 1997)](https://www.cambridge.org/core/journals/journal-of-symbolic-logic/article/lower-bounds-for-resolution-and-cutting-plane-proofs-and-monotone-computations/3AE7865B0EF6CB26B4CF7AB8C15E0DB4).
- Vijay D'Silva, Daniel Kroening, Mitra Purandare, Georg Weissenbacher, [Interpolant Strength (VMCAI 2010)](https://www.cs.ox.ac.uk/publications/publication3308-abstract.html).
- Arie Gurfinkel, Simone Fulvio Rollini, Natasha Sharygina, [Interpolation Properties and SAT-based Model Checking (arXiv 1212.4650)](https://arxiv.org/pdf/1212.4650).

**Model checking**

- Kenneth L. McMillan, [Interpolation and SAT-Based Model Checking (CAV 2003)](https://ai.dmi.unibas.ch/research/reading_group/mcmillan-cav2003.pdf), copy hosted by a University of Basel reading group.
- Yakir Vizel, Arie Gurfinkel, [Interpolating Property Directed Reachability (CAV 2014)](https://csaws.cs.technion.ac.il/~yvizel/files/cav2014_avy.pdf).
- G. Cabodi, M. Palena, P. Pasini, [Interpolation with Guided Refinement (FMCAD 2014)](https://cs.utexas.edu/~hunt/FMCAD/FMCAD14/proceedings/12_cabodi.pdf).
- Basel Khouri, Yakir Vizel, [Revisiting DRUP-based Interpolants with CaDiCaL 2.0 (arXiv 2501.02608)](https://arxiv.org/html/2501.02608v2).
- [HWMCC 2025 results](https://hwmcc.github.io/2025).

**Software verification and SMT**

- Thomas A. Henzinger, Ranjit Jhala, Rupak Majumdar, Kenneth McMillan, [Abstractions from Proofs (POPL 2004)](https://research-explorer.ista.ac.at/record/4458).
- Kenneth L. McMillan, [Lazy Abstraction with Interpolants (CAV 2006)](https://link.springer.com/doi/10.1007/11817963_14).
- Dirk Beyer, Nian-Ze Lee, Philipp Wendler, [Interpolation and SAT-Based Model Checking Revisited: Adoption to Software Verification (JAR 2024; arXiv 2208.05046)](https://arxiv.org/pdf/2208.05046).
- Elisabeth Henkel, Jochen Hoenicke, Tanja Schindler, [Choose your Colour: Tree Interpolation for Quantified Formulas in SMT (arXiv 2305.11667)](https://arxiv.org/abs/2305.11667).
- Aina Niemetz, Mathias Preiner, [Bit-Precise Interpolation in Bitwuzla (TACAS 2026)](https://cs.stanford.edu/~niemetz/publications/2026/NiemetzP-TACAS26.pdf).

**Synthesis**

- Chih-Chun Lee, Jie-Hong R. Jiang, Chung-Yang (Ric) Huang, Alan Mishchenko, [Scalable Exploration of Functional Dependency by Interpolation and Incremental SAT Solving (ICCAD 2007)](https://alcom.ee.ntu.edu.tw/assets/publications/iccad07-fd.pdf).
- Alan Mishchenko, Robert Brayton, Jie-Hong Roland Jiang, Stephen Jang, [Scalable Don't-Care-Based Logic Optimization and Resynthesis (FPGA 2009)](https://people.eecs.berkeley.edu/~alanmi/publications/2009/fpga09_mfs.pdf).
- Jie-Hong R. Jiang, Hsuan-Po Lin, Wei-Lun Hung, [Interpolating Functions from Large Boolean Relations (ICCAD 2009)](https://alcom.ee.ntu.edu.tw/assets/publications/iccad09-r2f.pdf).
- John D. Backes, Marc D. Riedel, [Reduction of Interpolants for Logic Synthesis (ICCAD 2010)](https://experts.umn.edu/en/publications/reduction-of-interpolants-for-logic-synthesis/).
- Bo-Han Wu, Chun-Ju Yang, Chung-Yang (Ric) Huang, Jie-Hong Roland Jiang, [A Robust Functional ECO Engine by SAT Proof Minimization and Interpolation Techniques](https://alcom.ee.ntu.edu.tw/assets/publications/iccad10-eco.pdf).
- Ana Petkovska, David Novo, Alan Mishchenko, Paolo Ienne, [Constrained Interpolation for Guided Logic Synthesis](https://www.epfl.ch/labs/lap/wp-content/uploads/2018/05/PetkovskaNov14_ConstrainedInterpolationForGuidedLogicSynthesis_ICCAD14.pdf).
- Friedrich Slivovsky, [Multiple Definitions from a Single Resolution Proof (CI-BD-SOQE 2026)](https://ceur-ws.org/Vol-4228/short2.pdf).

**Demos in this note** are the three worked examples (the proof table, the XOR dependency and the eight-state IMC run), checked by brute-force enumeration in a short pure-Python script (Python 3, December 18 2026). No SAT solver, ABC or model checker was run: this environment cannot install them. The ECO and constrained-interpolation papers' venues (ICCAD 2010 and ICCAD 2014) are taken from their file names; the papers' own text did not state them. The rules of Pudlák's symmetric system are given as they are standardly stated; the fetched sources confirm its place in the strength order but not each rule.

---

## ***Related Notes***

---

*Where interpolants are consumed, and the neighbouring techniques that compete with or feed them.*

- [[CDCL SAT Solving]]: where the resolution proof comes from, one learned clause at a time.
- [[Nonlinear Arithmetic in SMT Solvers]]: the same refinement loop, applied to multiplication.
- [[Linear Arithmetic in SMT Solvers]]: Farkas interpolants, read off a simplex conflict.
- [[Presburger Arithmetic and Quantifier Elimination]]: exact quantifier elimination for integers, the operation interpolation sidesteps.
- [[Don't-Cares and Boolean Relations]]: the windows and care sets that `mfs` builds before reading the new function off an interpolant.
- [[Logic Synthesis with And-Inverter Graphs]]: the AIG flow that resubstitution plugs into, and that cleans up raw interpolants.
- [[Exact Logic Synthesis]]: the other way to get a function from a relation, smallest-circuit search instead of proof extraction.
- [[Logic Equivalence Checking]]: miters, SAT sweeping and the two-copy encodings used here.
- [[Hardware Model Checking with IC3 and k-Induction]] (planned): BMC, k-induction and IC3/PDR, the engines IMC is measured against.
- [[Sequential Logic Optimization]]: register dependencies found by interpolation feed register elimination.
- [[Transduction and High-Effort AIG Optimization]]: rewiring with permissible functions, another consumer of SAT-proven flexibility.
- [[Functional ECO and Patch Generation]]: rectification points and patch extraction in depth.
- [[Interpolation-Based Software Model Checking]] (planned): BLAST, IMPACT and CPAchecker's IMC in depth.
- [[Loop Invariants and Hoare Logic]] and [[Abstract Interpretation]]: the invariants and abstractions interpolants approximate.
- [[Binary Decision Diagrams]]: exact symbolic images and reachability, the method interpolation over-approximates.
- [[Symbolic Model Checking]]: exact BDD image computation, the monolithic method interpolation and IC3 replaced on hardware.
- [[Program Synthesis]]: Skolem functions and functional synthesis, the general form of extracting definitions.
- [[SAT-Based Design Debugging]]: the localization that picks the site before an interpolant builds the fix there.
- [[Vector Addition Systems and Coverability]]: IC3 adapted to well-structured systems (IIC), with downward-closed frames and upward-closed blocked sets.
- [[Inductive Invariant Inference for Distributed Protocols]]: IC3 lifted to quantified first-order invariants (PDR∀, P-FOL-IC3) and LLM-proposed blocking clauses for protocols.
- [[Minimal Unsatisfiable Subsets and Correction Sets]]: the other thing an UNSAT answer yields, a minimal subset of constraints rather than a formula between two parts.
- [[Unsat Cores and Proof Production in SMT]]: the refutation proofs SMT solvers emit, which interpolation reads.
- [[Clausal Proof Checking for SAT]]: DRUP/DRAT proofs and backward trimming, the clausal proofs that DRUP-based interpolation replays.
- [[Pseudo-Boolean Proof Logging]]: cutting planes as a practical proof format, and where its lower bounds matter.
- [[Proof Complexity for Solver Builders]]: what lower bounds from interpolation say about solvers.
