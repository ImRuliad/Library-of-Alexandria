---
tags:
  - compilers
  - foundations
  - hoare-logic
  - loop-invariants
  - weakest-preconditions
  - verification-conditions
  - program-verification
  - invariant-inference
  - smt
  - llm-verification
status: complete
sources:
  - https://www.diag.uniroma1.it/degiacom/didattica/metodiformali/aa2011-12/materiale/3-Pre-Post-program-analysis/references/Hoare-CACM-69.pdf
  - https://www.i2m.univ-amu.fr/perso/lionel.vaux/ens/imd-seminaire/Floyd-AssigningMeanings1967.pdf
  - https://en.wikipedia.org/wiki/Hoare_logic
  - https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html
  - https://www.cs.utoronto.ca/~sacook/homepage/soundness.pdf
  - https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/tr-2004-34.pdf
  - https://www.microsoft.com/en-us/research/publication/weakest-precondition-of-unstructured-programs/
  - https://microsoft.com/en-us/research/wp-content/uploads/2016/12/krml203.pdf
  - https://raw.githubusercontent.com/dafny-lang/dafny/master/README.md
  - https://ftp.mirrorservice.org/sites/www.bitsavers.org/pdf/dec/tech_reports/SRC-TN-2000-003.pdf
  - https://www.cs.utexas.edu/~tdillig/cs395/non-linear.pdf
  - https://www.algosyn.rwth-aachen.de/wp-publications/dblpconfcav0001lmn14/index.html
  - https://core.ac.uk/download/158300585.pdf
  - https://ece.uwaterloo.ca/~agurfink/ece750t29f18/assets/pdf/07_CHC_LIA.pdf
  - https://www.cs.mcgill.ca/~xsi/data/nips18.pdf
  - https://arxiv.org/html/2310.04870v5
  - https://arxiv.org/html/2409.13082v3
  - https://arxiv.org/html/2509.21629v1
  - https://arxiv.org/html/2603.15510v1
  - https://arxiv.org/html/2605.17914v1
  - https://www.sosy-lab.org/research/pub/2026-TACAS.Evaluating_Software_Verifiers_for_C_Java_and_SV-LIB_Report_on_SV-COMP_2026.pdf
  - https://arxiv.org/html/2406.03003v1
  - https://popl26.sigplan.org/details/CPP-2026-papers/9/Verified-VCG-and-Verified-Compiler-for-Dafny
created: 2026-11-29
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Hoare Triples|Hoare Triples]]
    - [[#The Rules|The Rules]]
    - [[#What a Loop Invariant Is|What a Loop Invariant Is]]
    - [[#Weakest Preconditions|Weakest Preconditions]]
    - [[#Partial vs Total Correctness|Partial vs Total Correctness]]
    - [[#Two Meanings of Loop Invariant|Two Meanings of Loop Invariant]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Worked Example: Proving a Sum Loop|Worked Example: Proving a Sum Loop]]
    - [[#The Verifier Is a Compiler|The Verifier Is a Compiler]]
    - [[#Cutting Loops and Avoiding Blow-Up|Cutting Loops and Avoiding Blow-Up]]
    - [[#Inferring Invariants|Inferring Invariants]]
    - [[#Houdini: Guess Many, Keep the Survivors|Houdini: Guess Many, Keep the Survivors]]
    - [[#Templates and Farkas' Lemma|Templates and Farkas' Lemma]]
    - [[#ICE: Learning From a Verifier|ICE: Learning From a Verifier]]
    - [[#Horn Clauses and PDR|Horn Clauses and PDR]]
    - [[#LLMs as Invariant Proposers|LLMs as Invariant Proposers]]
    - [[#Where Compilers Meet This|Where Compilers Meet This]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Hoare logic proves programs correct one statement at a time, and loops are the only place it needs a creative step: a loop invariant, a fact that is true every time control reaches the loop head. Everything else is mechanical. Fifty-seven years of work since 1969 has been about generating the mechanical part cheaply and finding the creative part automatically.*

- **A Hoare triple** $\{P\}\ S\ \{Q\}$ says: if $P$ holds before $S$ runs, $Q$ holds after (if $S$ finishes). Each language construct gets a rule, and a proof of a whole program is a tree of rule uses.
- **Loops need an invariant.** The `while` rule asks for a predicate $I$ that the body preserves. Once you have $I$, proving the loop correct for *every* iteration count reduces to three finite checks: $I$ holds on entry, one iteration keeps it, and $I$ plus the exit condition implies the goal.
- **Weakest preconditions** (Dijkstra, 1975) run the rules backwards and turn a program plus its spec into one logical formula, the **verification condition (VC)**. An SMT solver such as Z3 checks it. Dafny, Boogie, Frama-C, Verus and every verified lifter work this way.
- **Finding invariants is the hard part.** It is undecidable in general, so tools search a restricted space: Houdini keeps the largest valid subset of guessed facts, template methods solve for coefficients, ICE learns from a verifier's counterexamples, PDR/Spacer builds invariants from Horn clauses, and since 2023 LLMs propose candidates that a verifier then checks.
- **As of November 2026,** classical tools still win head to head: UAutomizer took first place in SV-COMP 2026's C Overall category, and InvBench found that on its hard split no LLM sped verification up in more than 0.9% of cases. LLM pipelines that keep the verifier in the loop do well on small numeric loops (LORIS: 445 of 460 programs, TOPLAS May 2026) and on Rust proofs (AutoVerus: 137 of 150).

## ***The Problem***
---
*Testing checks some inputs. A proof covers all of them, and a loop is where "all inputs" becomes "all iteration counts," which no amount of unrolling can cover.*

Straight-line code is easy to reason about exhaustively: a solver can treat the whole thing as one formula. Loops break that. The loop

```c
while (i < n) { s = s + i; i = i + 1; }
```

runs a number of times that depends on `n`, so there is no fixed formula for "what the loop does." There are three ways around this, and they map onto the three levels of guarantee seen elsewhere in the vault:

| Approach | What you check | Gap | Where in the vault |
|---|---|---|---|
| Test | Some concrete inputs | Every untested input | [[Compiler Testing and Fuzzing]] |
| Unroll $k$ times (bounded model checking) | All inputs, up to $k$ iterations | Iteration $k{+}1$ onward | Alive2 in [[Translation Validation]] |
| Find a loop invariant | All inputs, all iteration counts | None, if the spec is right | This note; [[Verified Lifting]] |

The invariant is the only route to an unbounded proof, and it is also the bottleneck. Compiler people meet it whenever they want to *prove* a transformation correct rather than test it: [[Translation Validation]] of loop passes, [[Verified Lifting]] of loops into DSLs, [[Verified Compilers]], and the refinement checkers behind [[Dependent and Refinement Types]].

## ***Foundations***
---
*Six ideas carry the rest: the triple, the rules, the invariant, the weakest precondition, the difference between partial and total correctness, and the fact that compiler writers use the phrase "loop invariant" for something else.*

### Hoare Triples

Hoare wrote $P\ \{Q\}\ R$ to mean "If the assertion $P$ is true before initiation of a program $Q$, the assertion $R$ will be true on its completion" ([Hoare 1969](https://www.diag.uniroma1.it/degiacom/didattica/metodiformali/aa2011-12/materiale/3-Pre-Post-program-analysis/references/Hoare-CACM-69.pdf)). Modern notation puts braces round the assertions instead: $\{P\}\ S\ \{Q\}$. $P$ is the **precondition**, $Q$ the **postcondition**.

Two details matter from the start:

- **"On its completion."** If $S$ loops forever, the triple is trivially true. This is **partial correctness**; see [[#Partial vs Total Correctness|below]].
- **Assertions are formulas over program variables.** $\{x > 0\}\ x := x - 1\ \{x \ge 0\}$ is a claim about every state where $x > 0$, not about one run.

### The Rules

*Each construct gets one rule. Only the loop rule asks for something you cannot compute from the program text.*

| Rule | Statement | Plain English |
|---|---|---|
| Assignment | $\{Q[E/x]\}\ x := E\ \{Q\}$ | To make $Q$ true after setting $x$ to $E$, make $Q$ with $E$ written in place of $x$ true before. |
| Composition | $\dfrac{\{P\}\,S\,\{R\} \quad \{R\}\,T\,\{Q\}}{\{P\}\,S;T\,\{Q\}}$ | Chain two proofs through a middle assertion $R$. |
| Conditional | $\dfrac{\{P \land B\}\,S_1\,\{Q\} \quad \{P \land \lnot B\}\,S_2\,\{Q\}}{\{P\}\ \textbf{if } B \textbf{ then } S_1 \textbf{ else } S_2\ \{Q\}}$ | Prove each branch with its guard added. |
| While | $\dfrac{\{I \land B\}\,S\,\{I\}}{\{I\}\ \textbf{while } B \textbf{ do } S\ \{I \land \lnot B\}}$ | If the body preserves $I$, the loop does, and on exit $B$ is false. |
| Consequence | $\dfrac{P' \Rightarrow P \quad \{P\}\,S\,\{Q\} \quad Q \Rightarrow Q'}{\{P'\}\,S\,\{Q'\}}$ | You may strengthen what you assume and weaken what you promise. |

Rules as stated in [Wikipedia's Hoare logic article](https://en.wikipedia.org/wiki/Hoare_logic), which follows Hoare's D0 to D3 ([Hoare 1969](https://www.diag.uniroma1.it/degiacom/didattica/metodiformali/aa2011-12/materiale/3-Pre-Post-program-analysis/references/Hoare-CACM-69.pdf)). Hoare himself pointed out that the assignment "axiom" is really a schema, "describing an infinite set of axioms," one per postcondition.

The assignment rule runs **backwards**, and that surprises everyone the first time. To prove $\{?\}\ x := x + 1\ \{x = 5\}$, substitute $x + 1$ for $x$ in the postcondition: $\{x + 1 = 5\}$, i.e. $\{x = 4\}$. The tempting forward version ("replace $x$ with $E$ in the precondition") is unsound, and the Wikipedia article warns that it "leads to nonsensical examples." This backward flow is why verifiers compute from postconditions toward preconditions.

### What a Loop Invariant Is

*A loop invariant is an assertion true at the loop head before every iteration, including before the first and after the last. It is a summary of "what the loop has done so far."*

The `while` rule leaves $I$ unspecified: the prover must supply it. Hoare's paper describes it as an assertion that "will still be true after any number of iterations of the statement S (even no iterations)." To use the rule on a loop with precondition $P$ and postcondition $Q$, combine it with Consequence. That yields the three checks every verifier generates for a loop:

$$
\begin{aligned}
&\textbf{Initiation:} && P \Rightarrow I \\
&\textbf{Consecution:} && \{I \land B\}\ S\ \{I\} \\
&\textbf{Exit:} && I \land \lnot B \Rightarrow Q
\end{aligned}
$$

*In words: the invariant holds when the loop starts; if it holds and the loop runs once more, it still holds; and when the loop stops, the invariant plus the failed guard gives you what you wanted.* [[Verified Lifting]] writes exactly these three as "Init," "Preserve" and "Exit," with $Q$ being "output equals the program summary."

Three properties matter, and beginners confuse them:

| Property | Meaning | Example for `i = 0; while (i < n) i++;` with $n \ge 0$ |
|---|---|---|
| **True** (an invariant) | Holds at the loop head on every run | $i \ge 0$; also $i \le n$; also $\text{true}$ |
| **Inductive** | Initiation and consecution hold *for every state satisfying $I$*, not just reachable ones | $0 \le i \le n$ is inductive. $i \ne -1$ is true (i starts at 0 and only grows) but not inductive: the unreachable state $i = -2$ satisfies it and the guard, and one step reaches $-1$. |
| **Adequate** (strong enough) | Exit implies the postcondition | To prove $i = n$ at the end you need $i \le n$; $i \ge 0$ alone is true and inductive but useless. |

A verifier needs all three. Being merely *true* is not enough, because the checks quantify over all states that satisfy $I$, and the solver does not know which ones are reachable. Most invariant debugging is strengthening a true invariant until it becomes inductive.

### Weakest Preconditions

*Dijkstra turned the rules into a function. Given a statement and a postcondition, $wp$ computes the least you must assume beforehand. Applied to a whole program, it produces one formula to hand to a solver.*

Dijkstra defined $wp(S, R)$ as the weakest condition on the initial state that guarantees $S$ terminates in a state satisfying $R$ ([EWD 472, CACM 1975](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html)):

$$
\begin{aligned}
wp(x := E,\ R) &= R[E/x] \\
wp(S_1; S_2,\ R) &= wp(S_1,\ wp(S_2,\ R)) \\
wp(\textbf{if } B \textbf{ then } S_1 \textbf{ else } S_2,\ R) &= (B \Rightarrow wp(S_1, R)) \land (\lnot B \Rightarrow wp(S_2, R))
\end{aligned}
$$

*In words: an assignment substitutes; a sequence works from the last statement back; a branch requires each side's condition under its guard.* (Dijkstra's guarded-command version also requires that some guard holds; the two-branch `if` above is the special case.)

For loops, Dijkstra's exact definition is an infinite disjunction: $wp(\textbf{do}, R) = \exists k \ge 0.\ H_k(R)$, where $H_k$ is "terminates after at most $k$ iterations in $R$." That is precise but not computable. Practical verifiers replace it with the user's invariant $I$:

$$
wp(\textbf{while } B \textbf{ invariant } I \textbf{ do } S,\ R) \;=\; I \;\land\; \forall \vec{x}.\ \big((I \land B) \Rightarrow wp(S, I)\big) \land \big((I \land \lnot B) \Rightarrow R\big)
$$

*In words: the invariant must hold now, and, for any values of the variables the loop modifies ($\vec{x}$), it must be preserved by the body and must give $R$ on exit.* The $\forall$ is what "forget everything the loop changed except $I$" looks like in logic. The **verification condition** of a program is $Pre \Rightarrow wp(S, Post)$; the program is correct relative to its invariants iff the VC is valid.

There is also $wlp$, the *weakest liberal* precondition, which drops the termination requirement and matches partial-correctness triples.

### Partial vs Total Correctness

| | Partial | Total |
|---|---|---|
| Triple | $\{P\}\,S\,\{Q\}$ | $[P]\,S\,[Q]$ |
| Promise | If $S$ ends, $Q$ holds | $S$ ends, and $Q$ holds |
| Extra loop obligation | none | A **variant** (ranking function) $t$ that strictly decreases each iteration in a well-founded order |
| Predicate transformer | $wlp$ | $wp$ |

The variant idea is Floyd's: give each point a value in a well-ordered set, show every step decreases it, and since "no infinite decreasing sequence is possible in a well-ordered set," the program halts ([Floyd 1967](https://www.i2m.univ-amu.fr/perso/lionel.vaux/ens/imd-seminaire/Floyd-AssigningMeanings1967.pdf)). Dafny calls the variant a `decreases` clause and checks on each back edge that the "post-iteration" metric is strictly smaller than the "pre-iteration" one ([Leino, Dafny](https://microsoft.com/en-us/research/wp-content/uploads/2016/12/krml203.pdf)). Finding ranking functions automatically is its own field, planned as [[Termination Analysis and Ranking Functions]].

### Two Meanings of Loop Invariant

*Compiler engineers and verification engineers both say "loop invariant," and mean different things.*

| | In [[Loop Optimizations]] (LICM) | In Hoare logic |
|---|---|---|
| What is invariant | An **expression** whose value is the same on every iteration | A **predicate** that is true at the loop head on every iteration |
| Example | `n * 4` inside `for (i...)`, hoisted out | $0 \le i \le n \land s = i(i-1)/2$ |
| Who finds it | The compiler, automatically, from [[SSA Form]] def-use chains | Historically the programmer; now inference tools |
| Purpose | Speed | Proof |

The two do meet. A compiler's [[Dataflow Analysis]] and [[Abstract Interpretation]] compute *Hoare-style* invariants automatically: an interval analysis that concludes $0 \le i < n$ at the loop head has found an inductive invariant in the interval domain, and [[Bounds Check Elimination]] uses exactly that fact to delete a check. Abstract interpretation is invariant inference restricted to one fixed shape of formula.

## ***How We Got Here***
---
*The core ideas date from 1967 to 1978. Everything after is engineering: making VCs small, making solvers fast, and automating the invariant.*

```mermaid
timeline
    title From inductive assertions to LLM invariants
    1967 : Floyd, Assigning Meanings to Programs (flowcharts, tagged edges, well-founded termination)
    1969 : Hoare, An Axiomatic Basis for Computer Programming (triples, while rule)
    1975 : Dijkstra, guarded commands and weakest preconditions
    1977 : Cousot and Cousot, abstract interpretation (automatic invariants in fixed domains)
    1978 : Cook proves Hoare logic relatively complete
    2001 : Houdini (Flanagan and Leino) and compact VCs (Flanagan and Saxe) for ESC/Java
    2003 : Template invariants via Farkas' lemma (Colon, Sankaranarayanan, Sipma)
    2005 : Barnett and Leino, wp of unstructured programs (Boogie)
    2010 : Dafny compiles to Boogie, Boogie to Z3
    2014 : ICE learning (Garg, Loding, Madhusudan, Neider) and Spacer CHC solving
    2018 : Code2Inv learns invariants with reinforcement learning
    2024 : Lemur, LLM proposes and verifier checks (ICLR)
    2025 : AutoVerus for Rust, InvBench for LLM invariants
    2026 : LORIS (TOPLAS), Wonda data curation, UAutomizer wins SV-COMP 2026
```

**Floyd (1967).** Floyd attached "a proposition with each connection in the flow of control" of a flowchart and gave each command a verification condition linking its entry and exit propositions ([Floyd](https://www.i2m.univ-amu.fr/perso/lionel.vaux/ens/imd-seminaire/Floyd-AssigningMeanings1967.pdf)). Crucially, the tags could be filled in mechanically "provided that initially there is no closed loop in the flowchart all of whose edges are not tagged." In other words: tag one edge in every loop (the invariant), and the rest is computation. Modern verifiers still work exactly this way on control-flow graphs.

**Hoare (1969).** Hoare moved Floyd's method from flowcharts to program text; he says "the treatment given below is essentially due to Floyd" ([Hoare](https://www.diag.uniroma1.it/degiacom/didattica/metodiformali/aa2011-12/materiale/3-Pre-Post-program-analysis/references/Hoare-CACM-69.pdf)). His worked example proved a division-by-repeated-subtraction loop leaves $x = r + y \times q$ with $r < y$. He argued for proofs on cost grounds (errors whose cost "may be almost incalculable") and noted, presciently, that a failed proof from machine-independent axioms reveals "the presence of a machine-dependent feature": integer overflow is a proof failure, not a surprise at run time.

**Dijkstra (1975).** Weakest preconditions made the rules computable and also gave a *design* method: start from the postcondition and derive the program ([EWD 472](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html)).

**Cook (1978).** Cook proved the system "sound, and in a certain sense complete": if the assertion language can express the needed intermediate assertions, every true triple is provable, given an oracle for the underlying logic ([Cook, SIAM J. Comput. 1978](https://www.cs.utoronto.ca/~sacook/homepage/soundness.pdf)). This is **relative completeness**. It says invariants always *exist* in an expressive enough logic; it says nothing about *finding* them, and the underlying arithmetic is itself undecidable.

**ESC and Boogie (2000s).** The Extended Static Checker for Java needed VCs that a prover could handle on real code, which led to compact VC generation (Flanagan and Saxe, POPL 2001) and to Houdini for guessing annotations. At Microsoft Research, Leino showed that the ESC/Java technique is ordinary weakest preconditions on a program first put into "something like an SSA form" ([Leino 2004](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/tr-2004-34.pdf)), and Barnett and Leino extended wp to unstructured programs with loops ([PASTE 2005](https://www.microsoft.com/en-us/research/publication/weakest-precondition-of-unstructured-programs/)). The result was **Boogie**, an intermediate verification language. Dafny is built on it: it translates programs "into the intermediate verification language Boogie 2," which generates "first-order verification conditions" for Z3 ([Leino, Dafny](https://microsoft.com/en-us/research/wp-content/uploads/2016/12/krml203.pdf)).

**Inference (2003 to now).** Each decade added a new way to find invariants automatically: constraint solving over templates (2003), learning from counterexamples (2014), Horn-clause solvers derived from hardware model checking (2014), neural networks (2018), and LLMs (2023 on). They are covered in [[#Inferring Invariants|How It Works]].

## ***How It Works***
---
*A verifier is a compiler from annotated programs to logical formulas. This section walks one proof by hand, shows the pipeline that automates it, and then surveys the five families of invariant inference.*

### Worked Example: Proving a Sum Loop

*One loop, one invariant, three checks. Then the same loop with a weaker invariant, to show what failure looks like.*

```c
// requires n >= 0
i = 0; s = 0;
while (i < n) {        // invariant I
  s = s + i;
  i = i + 1;
}
// ensures s == n*(n-1)/2
```

Candidate invariant:

$$
I \;\triangleq\; 0 \le i \le n \;\land\; s = \tfrac{i(i-1)}{2}
$$

*In words: $i$ stays in range, and $s$ is the sum of $0, 1, \ldots, i-1$, the part of the job already done.* This "result so far equals the answer on the prefix processed so far" shape is the most common invariant shape there is, and it is exactly the shape [[Verified Lifting]] searches for.

**Initiation.** After `i = 0; s = 0`, with $n \ge 0$: $0 \le 0 \le n$ and $0 = \frac{0 \cdot (-1)}{2}$. Valid.

**Consecution.** Compute $wp(\text{body}, I)$ backwards. The body is `s = s + i; i = i + 1`:

$$
\begin{aligned}
wp(i := i+1,\ I) &= 0 \le i+1 \le n \;\land\; s = \tfrac{(i+1)\,i}{2} \\
wp(s := s+i,\ \cdot) &= 0 \le i+1 \le n \;\land\; s + i = \tfrac{(i+1)\,i}{2}
\end{aligned}
$$

The VC is $I \land i < n \Rightarrow$ that. Range: from $0 \le i$ and $i < n$ we get $0 \le i + 1 \le n$. Sum: $s + i = \frac{i(i-1)}{2} + i = \frac{i^2 + i}{2} = \frac{(i+1)\,i}{2}$. Valid.

**Exit.** $I \land i \ge n$ gives $i \le n$ and $i \ge n$, so $i = n$, so $s = \frac{n(n-1)}{2}$. Valid.

**Termination.** Variant $t = n - i$: it is $\ge 0$ while the guard holds and drops by 1 each iteration.

**What a too-weak invariant looks like.** Drop the range conjunct and try $I' \triangleq s = \frac{i(i-1)}{2}$. Initiation and consecution still pass. Exit fails: from $I' \land i \ge n$ the solver cannot conclude $i = n$, and returns a counterexample such as $n = 0, i = 3, s = 3$. That state is unreachable, but the solver only knows what $I'$ tells it. The fix is to add the conjunct that rules it out, which is the daily work of anyone using Dafny or Verus.

The same proof in Dafny (illustrative; not run here, because this run could not install a verifier):

```dafny
method Sum(n: int) returns (s: int)
  requires n >= 0
  ensures s == n * (n - 1) / 2
{
  var i := 0;
  s := 0;
  while i < n
    invariant 0 <= i <= n
    invariant s == i * (i - 1) / 2
    decreases n - i
  {
    s := s + i;
    i := i + 1;
  }
}
```

Note the arithmetic: the sum conjunct is **non-linear** ($i \cdot (i-1)$). [[Nonlinear Arithmetic in SMT Solvers|Non-linear integer arithmetic]] is undecidable, so SMT solvers handle it heuristically, and a proof like this can work in one solver version and time out in the next.

### The Verifier Is a Compiler

*Modern verifiers are built like compilers, with a front end, an intermediate language, passes, and a back end that emits formulas instead of machine code.*

```mermaid
flowchart LR
    subgraph Front["Front end"]
        A["Dafny / Verus / C+ACSL<br/>with requires, ensures,<br/>invariant, decreases"]
    end
    subgraph IVL["Intermediate verification language (Boogie, Why3)"]
        B["Desugar to assert / assume / havoc"]
        C["Cut loops at back edges<br/>using invariants"]
        D["Passify: SSA-style renaming,<br/>assignments become assumes"]
    end
    subgraph Back["Back end"]
        E["wp / VC generation"]
        F["SMT solver (Z3, cvc5)"]
    end
    A --> B --> C --> D --> E --> F
    F -->|valid| G["Verified"]
    F -->|counterexample| H["Error at a specific<br/>assert or invariant"]
```

The parallels with an ordinary [[Compiler Pipeline]] are direct:

| Compiler | Verifier |
|---|---|
| Source language | Annotated source (Dafny, Verus, C with ACSL) |
| [[Intermediate Representations]] (LLVM IR) | Intermediate verification language (Boogie) |
| [[SSA Form]] | Passive form: SSA renaming, with assignments turned into `assume x1 == x0 + 1` |
| Loops in a CFG | Loops cut into a loop-free graph by invariants |
| Machine code | A first-order formula |
| CPU | SMT solver |

Leino's observation is the bridge: once a program is passive (no variable changes after it is defined), $wp$ and $wlp$ can be computed from $wp(S, \text{true})$ and $wlp(S, \text{false})$, giving a formula "quadratic in the size of S" instead of exponential ([Leino 2004](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/tr-2004-34.pdf)). SSA, invented to make optimizations simpler, makes verification conditions smaller for the same reason: every name has one meaning.

### Cutting Loops and Avoiding Blow-Up

*Two engineering problems sit between the rules and a working tool: loops make the graph cyclic, and naive wp duplicates formulas exponentially.*

**Cutting loops.** A loop with invariant $I$ is replaced by loop-free code. In Boogie-style pseudocode:

```
assert I;              // initiation
havoc i, s;            // forget everything the loop modifies
assume I;              // ...except the invariant
if (i < n) {
  s := s + i; i := i + 1;
  assert I;            // consecution
  assume false;        // this path is done
}
// fall through: I && !(i < n) holds here; continue to the postcondition
```

*In words: check the invariant on entry, then pretend to be in an arbitrary iteration where only the invariant is known; check one iteration preserves it; and continue after the loop knowing only the invariant and the failed guard.* `havoc` is the $\forall \vec{x}$ from the loop's wp rule. This is Floyd's "tag one edge in each loop" turned into a program transformation, and Barnett and Leino generalized it to arbitrary unstructured CFGs ([PASTE 2005](https://www.microsoft.com/en-us/research/publication/weakest-precondition-of-unstructured-programs/)), the same territory as [[Irreducible Control Flow]].

**Avoiding blow-up.** Expanding wp syntactically copies the postcondition into both arms of every branch; in Leino's words, "a verification condition whose size is exponential in the size of the program" ([Leino 2004](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/tr-2004-34.pdf)). Naming shared subformulas with `let` restores linear size on paper, but the prover still has to reason about every path. Passification plus the $wp/wlp$ trick is what keeps VCs manageable, and it is why Flanagan and Saxe's ESC/Java paper was titled *Avoiding exponential explosion*.

### Inferring Invariants

*Everything above assumes someone wrote $I$. Removing that assumption is the open problem, and five families of methods attack it.*

| Family | Idea | Finds | Limits | Key work |
|---|---|---|---|---|
| Abstract interpretation | Run the program over an abstract domain until fixpoint | Invariants in one fixed shape (intervals, octagons, polyhedra) | Domain decides what can be found; widening loses precision | [[Abstract Interpretation]] |
| Houdini | Guess many candidate facts, delete the refuted ones, repeat | The largest valid conjunction of the guesses | Only conjunctions; only what you guessed | Flanagan and Leino, 2001 |
| Templates | Fix the shape, solve for the coefficients | Linear (and some polynomial) invariants | Non-linear constraints on the unknowns | Colón, Sankaranarayanan, Sipma, 2003 |
| Learning (ICE) | A learner fits examples; the verifier returns counterexamples | Boolean combinations over chosen features | Features must be chosen | Garg et al., 2014 and 2016 |
| Horn clauses / PDR | Encode the program as clauses with an unknown predicate; a solver finds it | Invariants in the solver's theory | Arithmetic and quantifier support vary | Spacer in Z3 |
| Neural / LLM | A model proposes; a verifier checks | Anything the model can write | Unreliable proposals; cost | Code2Inv 2018, Lemur 2024, LORIS 2026 |

### Houdini: Guess Many, Keep the Survivors

Houdini "conjectures a large number of possible candidate annotations" from heuristics: compare integer fields with each other and with $-1, 0, 1$; assume references are non-null; and so on ([Flanagan and Leino](https://ftp.mirrorservice.org/sites/www.bitsavers.org/pdf/dec/tech_reports/SRC-TN-2000-003.pdf)). It then runs the checker with *all* candidates assumed, removes every candidate the checker refutes, and repeats until nothing changes.

```
candidates = {i >= 0, i <= n, i < n, s >= 0, s == 0, i == 0}
round 1: refutes i < n (false on entry when n = 0) and i == 0 (not preserved)
         s == 0 survives: with i == 0 still assumed, s + i stays 0
round 2: refutes s == 0 (now i can be positive)
round 3: {i >= 0, i <= n, s >= 0} all hold on entry and are preserved -> fixpoint
```

Round 1 shows why Houdini iterates: candidates are checked *assuming all the others*, so removing one can expose another.

The result is "a maximal valid subset of the candidate set," and it is unique. The algorithm terminates because the set only shrinks. Its blind spot is stated in the paper: "Houdini cannot infer disjunctions or implications of candidate predicates." On ESC/Java's Cobalt benchmark, about 31% of 25,703 candidates survived, and the full run took 62 hours.

Houdini is a fixpoint computation over a finite lattice of conjunctions, the same shape as the [[Dataflow Analysis]] worklist algorithm, just with an SMT solver as the transfer function. It is still in use: AutoVerus (2025) runs Houdini over LLM-proposed invariants to "find a correct subset of annotations" ([AutoVerus](https://arxiv.org/html/2409.13082v3)).

### Templates and Farkas' Lemma

Template methods fix the *form* of the invariant and solve for its *numbers*. For a linear template $c_1 x_1 + \dots + c_n x_n + d \le 0$, the coefficients $c_i, d$ are unknowns. Farkas' lemma (a linear inequality follows from a set of linear inequalities iff it is a non-negative combination of them) turns "initiation and consecution hold" into constraints on the $c_i$ ([Colón, Sankaranarayanan, Sipma, CAV 2003](https://www.cs.utexas.edu/~tdillig/cs395/non-linear.pdf)).

The catch: consecution multiplies a Farkas multiplier $\mu$ by unknown coefficients, so the constraints become non-linear in the unknowns. The paper solves them with quantifier elimination and simplifications. On its example it finds $-j \le 0$ and $-i + 2j + 2 \le 0$, the same invariants abstract interpretation over polyhedra finds. Templates trade generality for completeness *within the template*: if a linear invariant exists, the constraints find it.

### ICE: Learning From a Verifier

*Machine learning from positive and negative examples is not enough for invariants. ICE adds a third kind of example and makes the loop between learner and verifier robust.*

A learner proposes a candidate $H$; a verifier (the "teacher") checks the three VCs. If initiation fails, the teacher can return a reachable state $H$ must include (positive). If exit fails, it can return a bad state $H$ must exclude (negative). But if *consecution* fails, the teacher has a pair of states $(x, y)$ where $x \in H$, one iteration from $x$ reaches $y$, and $y \notin H$. It cannot tell whether $x$ should be out or $y$ should be in. With only positive and negative labels, "the teacher is stuck" ([Garg, Neider, Madhusudan, Roth](https://core.ac.uk/download/158300585.pdf)).

**ICE** (Implication CounterExamples) lets the teacher return the pair itself as a constraint: *if $x$ is in, $y$ is in* ([Garg, Löding, Madhusudan, Neider, CAV 2014](https://www.algosyn.rwth-aachen.de/wp-publications/dblpconfcav0001lmn14/index.html)).

```mermaid
sequenceDiagram
    participant L as Learner
    participant T as Teacher (verifier)
    L->>T: Candidate H
    T->>T: Check initiation, consecution, exit
    alt all valid
        T-->>L: Done, H is an inductive invariant
    else initiation fails
        T-->>L: Positive state p (must include)
    else exit fails
        T-->>L: Negative state q (must exclude)
    else consecution fails
        T-->>L: Implication (x, y): x in H means y in H
    end
    L->>L: Fit all samples, propose new H
```

The follow-up ICE-DT learner builds decision trees over features like $\pm x \pm y \le c$ (octagons) and was "on average one order of magnitude faster" than the constraint-solving ICE learner; on about 50 programs it had no timeouts against five for ICE-CS ([Garg et al.](https://core.ac.uk/download/158300585.pdf)). ICE-DT remained a standard baseline: Code2Inv's 2018 comparison has it solving 100 of 133 benchmarks.

### Horn Clauses and PDR

A different route treats the invariant as an unknown relation and asks a solver to find it. The program becomes a set of **constrained Horn clauses** (CHCs). For

```c
z = x; i = 0; assume(y > 0);
while (i < y) { z++; i++; }
assert(z == x + y);
```

the clauses are ([Gurfinkel, CHC lecture](https://ece.uwaterloo.ca/~agurfink/ece750t29f18/assets/pdf/07_CHC_LIA.pdf)):

```
Init:    z = x & i = 0 & y > 0                      -> Inv(x, y, z, i)
Step:    Inv(x, y, z, i) & i < y & z1=z+1 & i1=i+1  -> Inv(x, y, z1, i1)
Safety:  Inv(x, y, z, i) & i >= y & z != x+y        -> false
```

*In words: the start state is in `Inv`; one step from `Inv` stays in `Inv`; and no state in `Inv` that has exited the loop violates the assertion.* These are initiation, consecution and exit again, now with `Inv` as a variable. The program is safe iff the clauses are satisfiable, and the satisfying interpretation is the invariant. Z3's Spacer solver returns $Inv \equiv z = x + i \land z \le x + y$.

Spacer is built on **IC3/PDR**, an algorithm from hardware model checking that incrementally learns lemmas blocking paths to bad states, extended to SMT theories. CHCs are a popular back end because they decouple the verifier front end (SeaHorn for LLVM bitcode, for example) from the inference engine, the same separation of concerns as a compiler IR.

### LLMs as Invariant Proposers

*LLMs are good at guessing the "result so far equals the answer on the prefix" shape that humans write. They are bad at guaranteeing anything, so every serious system keeps a verifier as the judge.*

The design is always **propose, check, repair**:

- **Code2Inv** (NeurIPS 2018), a pre-LLM neural approach, encodes the program as a graph from its SSA form, CFG and AST, decodes invariants with a neural network, and trains by reinforcement learning with Z3 as the reward. It "solves 106 problems, versus 73 by C2I, 77 by LOOPINVGEN, and 100 by ICE-DT" on 133 benchmarks ([Si et al.](https://www.cs.mcgill.ca/~xsi/data/nips18.pdf)). Its benchmark set became the standard one.
- **Lemur** (ICLR 2024) is a proof calculus: the LLM proposes sub-goals and invariants as *assumptions*, a verifier (ESBMC or UAutomizer) checks them, and failed ones are repaired. It is sound by construction: success means the property holds. GPT-4 Lemur solved 107 of the 133 Code2Inv tasks and 25 of 47 SV-COMP tasks that neither ESBMC nor UAutomizer solved in 10 minutes; with 12 hours, those tools reached only 2 and 4 ([Lemur](https://arxiv.org/html/2310.04870v5)).
- **AutoVerus** (OOPSLA 2025) generates Verus proofs for Rust: an agent proposes about five invariant candidates, static analysis filters them, Houdini picks a valid subset, specialized agents fix common invariant mistakes, and about ten repair agents act on specific Verus errors such as "loop invariant not satisfied before the loop." It proved 137 of 150 Verus-Bench tasks against 67 for direct GPT-4o prompting ([AutoVerus](https://arxiv.org/html/2409.13082v3)).
- **LLMLift** asks the model for loop invariants *in Python*, because the authors found LLMs handle SMT-LIB poorly, then checks them with a solver ([LLMLift](https://arxiv.org/html/2406.03003v1); see [[Verified Lifting]]).

Soundness never depends on the model: a wrong invariant fails a VC. What the model affects is how often and how fast a proof is found, and whether it is found faster than a classical tool would have found it anyway. That second question is what the 2025 to 2026 benchmarks measure.

### Where Compilers Meet This

| Place | Role of invariants |
|---|---|
| [[Abstract Interpretation]], [[Dataflow Analysis]] | The compiler computes invariants automatically in a fixed domain (constants, intervals, nullness) |
| [[Bounds Check Elimination]] | Removes a check when an inferred invariant such as $0 \le i < \text{len}$ proves it redundant |
| [[Translation Validation]] | Validating a loop transformation needs a *relational* invariant linking the two programs' states (see [[Relational Verification and Hyperproperties]]); without one, validators fall back to unrolling |
| [[Verified Lifting]] | Searches for a program summary *and* the invariants that prove it, using the same grammar for both |
| [[Verified Compilers]] | A CPP 2026 paper builds a verified VC generator for a Dafny subset, so the step from invariants to formulas is itself proved ([CPP 2026](https://popl26.sigplan.org/details/CPP-2026-papers/9/Verified-VCG-and-Verified-Compiler-for-Dafny)) |
| [[Dependent and Refinement Types]] | Liquid types and Flux turn refinements into VCs; liquid type inference is predicate-abstraction invariant inference in type form |
| [[Program Synthesis]] | Invariant inference is a synthesis problem: find a formula in a grammar that satisfies a spec (the VCs) |

## ***Where It Is Now***
---
*As of November 2026: classical model checkers still lead on standard benchmarks, LLM pipelines with a verifier in the loop are strong on small numeric loops and on proof-annotated Rust, and the research focus has moved to measuring whether LLMs actually speed proofs up.*

**SV-COMP 2026 (TACAS 2026).** 74 verification tools and 20 validators competed on 36,402 C tasks, 1,731 Java tasks and 254 tasks in the new SV-LIB format. In C Overall, UAutomizer won with 31,472 points, ahead of CPAchecker (27,979) and Symbiotic (25,471). Correctness witnesses, the invariants a verifier emits to justify "this program is safe," use the format 2.0; format 2.1 can claim that invariants are inductive, but SV-COMP 2026 did not support it yet. The competition report does not mention LLM-based participants ([SV-COMP 2026 report](https://www.sosy-lab.org/research/pub/2026-TACAS.Evaluating_Software_Verifiers_for_C_Java_and_SV-LIB_Report_on_SV-COMP_2026.pdf)).

**InvBench (Wei, Suresh, Sun, Wu, Wang, Aiken; arXiv Sep 2025).** Asks a sharper question than "can an LLM write a correct invariant": does the invariant make a verifier *faster* than UAutomizer alone? On 226 SV-COMP instances, the best model on the easy split (o3) produced correct invariants 39.8% of the time and sped verification up in 28.3% of cases, by 1.37× on average. On the hard split the best speedup rate was 0.9%. Among full verifiers, Lemur was the only one to beat UAutomizer at a 10-second limit. Fine-tuning on 3,589 synthetic instances raised Qwen3-Coder-480B's speedup cases "from 8% to 29.2%," with no gain on the hard split ([InvBench](https://arxiv.org/html/2509.21629v1)).

**Wonda (Pinto, Elboher, Wu, Narodytska, Katz; arXiv Mar 2026).** Argues the bottleneck is training data, not model size: it normalizes and simplifies invariants emitted by UAutomizer, re-verifies them, and fine-tunes small models on the result. A 4B model "matches the utility of a GPT-OSS-120B baseline" on hard InvBench instances, and the paper proposes scoring the LLM and the symbolic tool as a parallel portfolio rather than a pipeline ([Wonda](https://arxiv.org/html/2603.15510v1)).

**LORIS (Li, Yan, Liu, Di, Zhang; TOPLAS 48(2), May 2026).** Makes the repair step precise. When a VC fails in Frama-C, the LLM writes a step-by-step proof of that VC, a second LLM formalizes each step as an implication, and Z3 finds the exact step that is wrong. That local error becomes the feedback. With GPT-4.1 it solved 445 of 460 numeric-loop programs, against 414 for LaM4Inv and 409 for Clause2Inv, and 45 to 47 of 50 non-linear programs depending on the model ([LORIS](https://arxiv.org/html/2605.17914v1)).

**The pattern across 2026.** Small numeric loops from the Code2Inv and SV-COMP "loop" sets are close to saturated by LLM-plus-verifier pipelines. Hard SV-COMP instances are not, and there the classical solvers remain the baseline to beat. Verification-aware languages (Dafny, Verus) are where LLM-written invariants are being used in practice, with Houdini-style filtering doing the cleanup.

## ***Trade-offs & Open Problems***
---
*Invariant inference is undecidable, so every method chooses which invariants it can find. The newer problems are about trust: in the solver, in the VC generator, and above all in the specification.*

- **Undecidable in general.** Whether a program satisfies its spec is undecidable, so no inference method finds every invariant. Cook's relative completeness promises invariants *exist* in an expressive logic, not that they can be found or checked: integer arithmetic with multiplication is undecidable.
- **Expressiveness vs automation.**

| Method | Automatic? | Expressive? |
|---|---|---|
| Abstract interpretation | Fully | Only its domain |
| Houdini, templates | Fully, given candidates or a template | Only what you guessed |
| ICE, PDR | Fully | Bounded by features or theory |
| LLM + verifier | Mostly | Anything, but unreliable |
| Human-written (Dafny, Verus) | No | Anything |

- **Inductive vs true.** Most of the effort goes into strengthening invariants that are true but not inductive. Quantified invariants over arrays and heaps (`forall k :: 0 <= k < i ==> a[k] <= a[i]`) are the hardest case for every method, and heap-shaped invariants need [[Separation Logic]].
- **Solver instability.** Non-linear arithmetic and quantifiers are handled by heuristics ([[SMT Quantifier Instantiation and Triggers|triggers and E-matching]] for quantifiers), so a proof that passes today can time out after a solver upgrade or a harmless edit. This is a known pain in Verus and Dafny projects ([[Formally Verified OS Components]] discusses proof stability).
- **Modeling the machine.** Proofs over mathematical integers say nothing about 32-bit overflow; Hoare saw this in 1969. Verifiers must choose [[Bit-Vector Solving and Bit-Blasting|bit-vector]] or bounded-integer semantics, and floating point is worse (see [[Floating-Point Decision Procedures]], [[Floating-Point Semantics]] and [[Undefined Behavior and Compiler Semantics]]).
- **Trusting the pipeline.** A bug in the VC generator or the solver can make a wrong program "verify." Verified VC generators (the CPP 2026 Dafny work) and proof-producing solvers attack this; see [[Proof Assistant Kernels]] for the small-trusted-core alternative.
- **The specification gap.** A verifier proves the code meets the spec, not that the spec is what anyone wanted. With LLMs writing both code and specs, this becomes the weak link, the same issue as statement fidelity in [[Autoformalization]] and test-oracle weakness in [[Reward Hacking in Code Benchmarks]].
- **Do LLMs help, or just look busy?** InvBench's answer for hard instances in 2025 was "barely." Whether fine-tuned small models (Wonda) or precise feedback (LORIS) close that gap on hard benchmarks is the open question for 2027.
- **Relational invariants.** Proving two programs equivalent, as [[Translation Validation]] must for loop optimizations, needs invariants over *pairs* of states, and the inference methods above are much weaker there.

## ***Resources***
---
*The original papers are short and readable; start with Hoare 1969, then Dijkstra's EWD 472, then Leino's Dafny paper to see the modern pipeline.*

**Foundational papers**
- [An Axiomatic Basis for Computer Programming](https://www.diag.uniroma1.it/degiacom/didattica/metodiformali/aa2011-12/materiale/3-Pre-Post-program-analysis/references/Hoare-CACM-69.pdf): Hoare, CACM 1969.
- [Assigning Meanings to Programs](https://www.i2m.univ-amu.fr/perso/lionel.vaux/ens/imd-seminaire/Floyd-AssigningMeanings1967.pdf): Floyd, 1967. Inductive assertions on flowcharts; well-founded termination.
- [Guarded commands, non-determinacy and formal derivation of programs](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html): Dijkstra, EWD 472, CACM 18(8), 1975.
- [Soundness and Completeness of an Axiom System for Program Verification](https://www.cs.utoronto.ca/~sacook/homepage/soundness.pdf): Cook, SIAM J. Computing 7(1), 1978.
- [Hoare logic](https://en.wikipedia.org/wiki/Hoare_logic): Wikipedia, a clear statement of the rules.

**VC generation and verifiers**
- [Efficient weakest preconditions](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/tr-2004-34.pdf): Leino, MSR-TR-2004-34.
- [Weakest-Precondition of Unstructured Programs](https://www.microsoft.com/en-us/research/publication/weakest-precondition-of-unstructured-programs/): Barnett and Leino, PASTE 2005.
- [Dafny: An Automatic Program Verifier for Functional Correctness](https://microsoft.com/en-us/research/wp-content/uploads/2016/12/krml203.pdf): Leino, LPAR 2010.
- [Dafny README](https://raw.githubusercontent.com/dafny-lang/dafny/master/README.md).
- [Verified VCG and Verified Compiler for Dafny](https://popl26.sigplan.org/details/CPP-2026-papers/9/Verified-VCG-and-Verified-Compiler-for-Dafny): Nezamabadi, Myreen, Tan, CPP 2026.

**Invariant inference**
- [Houdini, an Annotation Assistant for ESC/Java](https://ftp.mirrorservice.org/sites/www.bitsavers.org/pdf/dec/tech_reports/SRC-TN-2000-003.pdf): Flanagan and Leino, FME 2001.
- [Linear Invariant Generation Using Non-linear Constraint Solving](https://www.cs.utexas.edu/~tdillig/cs395/non-linear.pdf): Colón, Sankaranarayanan, Sipma, CAV 2003.
- [ICE: A Robust Framework for Learning Invariants](https://www.algosyn.rwth-aachen.de/wp-publications/dblpconfcav0001lmn14/index.html): Garg, Löding, Madhusudan, Neider, CAV 2014.
- [Learning Invariants using Decision Trees and Implication Counterexamples](https://core.ac.uk/download/158300585.pdf): Garg, Neider, Madhusudan, Roth (ICE-DT).
- [Constrained Horn clauses for LIA](https://ece.uwaterloo.ca/~agurfink/ece750t29f18/assets/pdf/07_CHC_LIA.pdf): Gurfinkel, Waterloo ECE 750 lecture on CHCs and Spacer.

**Neural and LLM approaches**
- [Learning Loop Invariants for Program Verification](https://www.cs.mcgill.ca/~xsi/data/nips18.pdf): Si, Dai, Raghothaman, Naik, Song, NeurIPS 2018 (Code2Inv).
- [Lemur](https://arxiv.org/html/2310.04870v5): Wu, Barrett, Narodytska, ICLR 2024.
- [AutoVerus](https://arxiv.org/html/2409.13082v3): OOPSLA 2025.
- [InvBench](https://arxiv.org/html/2509.21629v1): Wei et al., arXiv 2025.
- [Not All Invariants Are Equal (Wonda)](https://arxiv.org/html/2603.15510v1): Pinto et al., arXiv 2026.
- [LORIS: Guiding LLM-based Loop Invariant Synthesis via Feedback on Local Reasoning Errors](https://arxiv.org/html/2605.17914v1): Li et al., TOPLAS 2026.
- [LLMLift](https://arxiv.org/html/2406.03003v1): invariants in a Python IR for verified lifting.

**State of the field**
- [SV-COMP 2026 report](https://www.sosy-lab.org/research/pub/2026-TACAS.Evaluating_Software_Verifiers_for_C_Java_and_SV-LIB_Report_on_SV-COMP_2026.pdf): Beyer, TACAS 2026.

## ***Related Notes***
---
*The compiler analyses that compute invariants automatically, the verification work that needs them, and the notes on what can go wrong with the proof's assumptions.*

- [[Simulation Proofs for Compiler Correctness]] — An invariant that spans two programs, source and target.
- [[Nonlinear Arithmetic in SMT Solvers]]: what the solver tries on products of variables, and why a manual lemma helps.
- [[Linear Arithmetic in SMT Solvers]]: how the solver decides the arithmetic in verification conditions; Farkas' lemma as a certificate.
- [[Loop Bound Analysis]]: a variant's starting value is a bound on the loop's iteration count, used for timing and complexity analysis.
- [[Abstract Interpretation]] — Automatic invariant inference in a fixed domain; the compiler's version of this note.
- [[Dataflow Analysis]] — Fixpoint computation over a lattice; Houdini is the same algorithm with a solver inside.
- [[SSA Form]] — Passive form for VC generation is SSA with assignments turned into assumptions.
- [[Loop Optimizations]] — LICM's "loop-invariant code," the other meaning of the phrase.
- [[Bounds Check Elimination]] — Uses inferred range invariants to delete checks.
- [[Irreducible Control Flow]] — Loop cutting on arbitrary CFGs, as in Barnett and Leino's wp.
- [[Verified Lifting]] — Searches for summaries and the invariants that prove them.
- [[Translation Validation]] — Needs relational invariants to validate loop passes without unrolling.
- [[Verified Compilers]] — CompCert, CakeML, and the verified Dafny VC generator.
- [[Dependent and Refinement Types]] — Refinement checkers generate VCs; liquid inference finds invariants.
- [[Program Synthesis]] — Invariant inference as synthesis against a logical spec.
- [[SMT Quantifier Instantiation and Triggers]] — How the solver uses quantified invariants and axioms, and why proofs become unstable.
- [[Presburger Arithmetic and Quantifier Elimination]] — The decidable core of verification conditions about indices and counters.
- [[Proof Assistant Kernels]] — The small-trusted-core alternative to trusting a VC generator and solver.
- [[Undefined Behavior and Compiler Semantics]] — What the verifier's model of the machine must agree with.
- [[Floating-Point Semantics]] — Why proofs over reals do not transfer to floats.
- [[Reward Hacking in Code Benchmarks]] — Weak oracles overstating correctness; the spec gap in another form.
- [[Autoformalization]] — Statement fidelity, the weak link when LLMs write specs.
- [[Separation Logic]] — Hoare logic extended to heap-manipulating programs.
- [[Termination Analysis and Ranking Functions]] — Automating the variant for total correctness.
- [[Liveness Proofs for Distributed Protocols]] — Variants and ranking functions for protocols under fairness: liveness to safety, LVR and implicit rankings.
- [[Constrained Horn Clause Solving]] — Spacer, Eldarica and PDR as invariant-inference back ends.
- [[Inductive Invariant Inference for Distributed Protocols]] — The same inference problem for protocols over unbounded nodes: Ivy, Houdini-style DistAI/DuoAI, quantified IC3.
- [[Craig Interpolation in Synthesis and Verification]] — Invariants read off SAT and SMT refutations: McMillan's IMC, BLAST predicates and IMPACT.
- [[Formal Methods in Practice]] — Where Dafny-style proofs sit among TLA+, model checking and testing in distributed systems.
- [[Formally Verified OS Components]] — Auto-active verifiers (Dafny, Verus) on systems code, and proof stability.
- [[Proof Stability in Auto-Active Verifiers]] — Why VC proofs flip after harmless edits or solver upgrades, and the opacity, fuel and pruning fixes.
- [[Neural Network Verification]] — Another verification problem where soundness and scale pull against each other.
- [[Verified Assembly and Machine-Code Proofs]] — The same before-and-after reasoning with a processor in place of a programming language.
- [[Relational Verification and Hyperproperties]] — Hoare logic for two programs at once, where the invariant links both loops.
