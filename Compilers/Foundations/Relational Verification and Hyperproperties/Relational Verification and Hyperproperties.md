---
tags:
  - compilers
  - formal-methods
  - relational-verification
  - hyperproperties
  - program-equivalence
  - information-flow
status: complete
sources:
  - https://ecommons.cornell.edu/bitstream/1813/11660/4/hyperproperties-tr.pdf
  - https://arxiv.org/pdf/2007.06421v1
  - https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/correctnesspopl2004.pdf
  - https://cs.famaf.unc.edu.ar/~dargenio/node/27.html
  - http://www2.eecs.berkeley.edu/Pubs/TechRpts/2005/Archive/CSD-05-1396.pdf
  - https://web.mst.edu/~ff/classes/6600/mclean-sp94.pdf
  - https://www.cis.upenn.edu/~alur/Icalp06.pdf
  - https://ofers.dds.technion.ac.il/publications/grand-challenge.pdf
  - https://arxiv.org/pdf/2207.14364
  - https://cseweb.ucsd.edu/~lerner/papers/pldi09-pec.pdf
  - https://link.springer.com/content/pdf/10.1007%2F978-3-642-21437-0_17.pdf
  - https://www.cs.utexas.edu/~isil/pldi16-chl.pdf
  - https://theory.stanford.edu/~aiken/publications/papers/pldi19.pdf
  - https://arxiv.org/abs/1905.07705v2
  - https://shubhani.compiler.ai/pubs/oopsla20.pdf
  - https://a-hamza-r.github.io/static/pdfs/TACAS_paper.pdf
  - https://www.cs.yale.edu/homes/antonopoulos-timos/POPL-2023.pdf
  - https://arxiv.org/pdf/2404.08106
  - https://arxiv.org/pdf/2301.10037
  - https://arxiv.org/pdf/2501.08063
  - https://people.mpi-sws.org/~dg/papers/csf2019.pdf
  - https://members.loria.fr/VLaporte/files/CSF2018_ConstantTimePreservation.pdf
  - https://people.csail.mit.edu/lamanda/assets/documents/LiuPOPL2022.pdf
  - https://arxiv.org/pdf/2505.14348
  - https://arxiv.org/pdf/2504.15550
  - https://arxiv.org/pdf/2509.04777
  - https://arxiv.org/html/2604.12870
  - https://arxiv.org/pdf/2609.34089
  - https://eprint.iacr.org/2026/2510
  - https://arxiv.org/html/2611.36678
  - https://arxiv.org/pdf/2511.12638
  - https://2024.splashcon.org/details/splash-2024-oopsla/99/Hypra-A-Deductive-Program-Verifier-for-Hyper-Hoare-Logic
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Properties and Hyperproperties|Properties and Hyperproperties]]
    - [[#Counting Runs - k-Safety|Counting Runs - k-Safety]]
    - [[#A Hoare Logic With Two Programs|A Hoare Logic With Two Programs]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Two Runs Become One Program|Two Runs Become One Program]]
    - [[#Alignment Is Everything|Alignment Is Everything]]
    - [[#Worked Example: The Same Proof, Aligned and Not|Worked Example: The Same Proof, Aligned and Not]]
    - [[#Finding the Alignment|Finding the Alignment]]
    - [[#When No Alignment Exists|When No Alignment Exists]]
    - [[#For Every Run There Is a Run|For Every Run There Is a Run]]
- [[#Why a Correct Compiler Can Still Break It|Why a Correct Compiler Can Still Break It]]
- [[#Where Compilers Use It|Where Compilers Use It]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Some statements can't be checked by watching one run of one program. "The optimized loop does the same as the original" needs two programs. "The timing doesn't depend on the key" needs two runs.*

- **The idea:** put both runs side by side and prove facts that link them, such as "`i` is the same on both sides". Such a link is often trivial even when each program alone is hard to describe.
- **The names:** a statement about several runs is a **hyperproperty**. If a violation always shows up in at most *k* runs, it is **k-safety**. Proving such statements is **relational verification**.
- **The trick:** two runs can be glued into one *product program*. Then any ordinary verifier will do.
- **The catch:** the glue matters. Step the two programs together at the right moments and the proof is easy. Run one after the other and you may have to work out what the program computes. In [[#Worked Example: The Same Proof, Aligned and Not|my small test]] below, the same checker succeeds or fails depending only on this.
- **Why compilers care:** [[Translation Validation]], constant-time code, reproducible builds and scheduling proofs are all statements of this kind. And a compiler can be proved correct and still destroy some of them.
- **As of December 2026:** tools find alignments automatically for many loops, including unrolled and vectorized ones. Reordered loops (interchange, tiling) and "there exists a run" statements are the hard edges.

---

## ***The Problem***

---

*Ordinary verification asks whether a run can go wrong. Many of the questions compiler people ask don't have that form.*

"No array access is out of bounds" is about one run. If it is false, one bad run proves it.

Now try these:

| Question | What you must compare |
|---|---|
| Is this optimization right? | One run of the old code with one run of the new code |
| Does this function leak the key through timing? | Two runs with the same public input and different keys |
| Is this build [[Reproducible Builds\|reproducible]]? | Two builds from the same source |
| Is my sort comparator consistent? | Three calls: if `a < b` and `b < c`, is `a < c`? |

No single run can refute any of these. A program that takes 40 ms hasn't leaked anything. It leaks if *another* run, with another key, takes 41.

The last row looks harmless, but it is easy to get wrong. Here is a Java comparator that looks fine:

```java
(p, q) -> p - q
```

The subtraction overflows. With `a` the smallest `int`, `b = 0` and `c = 1`, I get:

```text
compare(a, b) = -2147483648    a comes before b
compare(b, c) = -1             b comes before c
compare(a, c) =  2147483647    a comes AFTER c
```

Each call on its own returns a perfectly legal number. Only the three together show the bug. A sort that relies on the order can then [lose elements or fail to sort](https://www.cs.utexas.edu/~isil/pldi16-chl.pdf).

**There is an obvious way out, and it's expensive.** Describe exactly what each program computes, then compare the descriptions. For the comparator that's fine. For a compiler checking a loop nest, it means finding out what the loop is *for*. Relational verification exists to avoid that.

---

## ***Foundations***

---

*Three ideas: what kind of statement this is, how many runs it takes to refute it, and a logic whose assertions talk about two states at once.*

### Properties and Hyperproperties

---

*A property sorts runs into good and bad. A hyperproperty sorts whole programs, by looking at all their runs together.*

Clarkson and Schneider gave the [definitions](https://ecommons.cornell.edu/bitstream/1813/11660/4/hyperproperties-tr.pdf) in 2008:

- A **trace** is one run, written as the sequence of its states.
- A **property** is a set of traces: the allowed ones. A program satisfies it if every one of its traces is in the set.
- A **hyperproperty** is a set of *sets* of traces. A program satisfies it if its complete set of traces is one of the allowed sets.

The extra level matters. Take **noninterference**: what an outsider sees must not depend on secrets. Whether one trace is acceptable depends on [which other traces exist](https://ecommons.cornell.edu/bitstream/1813/11660/4/hyperproperties-tr.pdf). So you can't sort traces one by one, and noninterference is not a property in the first sense.

Average response time is another example. No single slow answer breaks an average.

### Counting Runs - k-Safety

---

*If a violation can always be shown with k finite runs, ordinary tools still help. That covers most of what compilers need.*

A **k-safety** hyperproperty is one where the bad thing [never involves more than k traces](https://ecommons.cornell.edu/bitstream/1813/11660/4/hyperproperties-tr.pdf). Think of *k* as the size of the bug report: how many runs must you attach?

| Statement | Runs in the bug report |
|---|---|
| Array index stays in bounds | 1 |
| Same input gives same output (determinism) | 2 |
| Secrets don't influence public output, or timing | 2 |
| Bigger input never gives smaller output (monotone) | [2](https://www.cs.utexas.edu/~isil/pldi16-chl.pdf) |
| Comparator is transitive | [3](https://www.cs.utexas.edu/~isil/pldi16-chl.pdf) |
| An operation is associative | [4](https://www.cs.utexas.edu/~isil/pldi16-chl.pdf) |
| Average response time is below 1 s | No fixed number is enough |

Several of these are things a compiler quietly relies on. [[Dataflow Analysis]] terminates because its transfer functions are monotone. A reduction loop can be split across [[Vectorization|vector lanes]] only if the operation is associative.

The two rows on determinism and secrets assume that you ignore runs that never finish. Whether a run finishes can leak something too, and that stronger statement is [no longer k-safety](https://ecommons.cornell.edu/bitstream/1813/11660/4/hyperproperties-tr.pdf), because no finite piece of a run shows that it goes on forever.

Associativity needs four because `(x+y)+z` against `x+(y+z)` is four calls of the operation.

### A Hoare Logic With Two Programs

---

*The same before-and-after triples as always, only that the formulas may mention variables from both sides.*

[[Loop Invariants and Hoare Logic|Hoare logic]] writes {P} c {Q}: if P holds before, Q holds after. Nick Benton's [relational Hoare logic](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/correctnesspopl2004.pdf) (2004) has two programs in the middle:

$$
\vdash\; c_1 \sim c_2 \;:\; \Phi \Rightarrow \Psi
$$

*In words: start $c_1$ and $c_2$ in two states that are linked by $\Phi$. When they finish, the two final states are linked by $\Psi$.*

$\Phi$ is a relation such as $x_1 = x_2$, where the index says which side a variable belongs to. Two uses fall out at once:

- **An optimization is right:** $c_1$ is the original, $c_2$ the optimized code. Equal inputs, equal outputs.
- **No leak:** $c_1$ and $c_2$ are *the same* program. Equal public inputs, equal public outputs. Nothing is assumed about the secrets.

The rule for loops is the heart of it:

$$
\frac{\vdash\; c_1 \sim c_2 : \Phi \wedge b_1 \wedge b_2 \;\Rightarrow\; \Phi \wedge (b_1 = b_2)}
{\vdash\; \mathsf{while}\ b_1\ \mathsf{do}\ c_1 \;\sim\; \mathsf{while}\ b_2\ \mathsf{do}\ c_2 : \Phi \wedge (b_1 = b_2) \;\Rightarrow\; \Phi \wedge \neg b_1 \wedge \neg b_2}
$$

*In words: if one round of both bodies keeps the link $\Phi$, and both loops always agree on whether to go on, then the link still holds when both stop.*

$\Phi$ is a **relational invariant**. It says how the two loops relate, not what either of them computes. Benton used the logic to justify [moving a computation out of a loop](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/correctnesspopl2004.pdf), among other classic optimizations.

One detail of the 2004 version: it also requires that both sides finish or both run forever. Many later systems drop this and only speak about runs that end. It pays to check which one a tool means.

---

## ***How We Got Here***

---

*Security people and compiler people found the same idea separately, and it took until 2004 for the two lines to meet.*

```mermaid
timeline
    title Reasoning about two runs
    1983 : Francez, product properties
    1994 : McLean, security is not a trace property
    1998 : Translation validation
    2004 : Benton, relational Hoare logic
         : Self-composition for information flow
    2005 : Terauchi and Aiken name 2-safety
    2008 : Hyperproperties
    2009 : PEC proves loop optimizations once and for all
    2011 : Product programs
    2016 : Cartesian Hoare logic for k runs
    2019 : Alignment found from test runs
    2023 : An algebra of alignment
    2024 : A logic for arbitrary hyperproperties, with a tool
    2025 : KestRel, alignment with e-graphs
    2026 : Heap programs, exists-statements, proofs by language models
```

- **1983.** Nissim Francez described proofs over a product of two programs. David Naumann, who traced the [history](https://arxiv.org/pdf/2007.06421v1), thinks the paper was simply overlooked.
- **1994.** John McLean showed that a whole family of security conditions are [not properties of traces](https://web.mst.edu/~ff/classes/6600/mclean-sp94.pdf), so the usual theory of safety and liveness doesn't cover them.
- **2004.** Two papers in one year. Benton's logic treated optimizations and information flow [as the same problem](https://www.microsoft.com/en-us/research/publication/simple-relational-correctness-proofs-for-static-analyses-and-program-transformations/). Barthe, D'Argenio and Rezk [turned noninterference into a statement about one program](https://cs.famaf.unc.edu.ar/~dargenio/node/27.html), by running it after itself.
- **2005.** Terauchi and Aiken tried that on a real verifier and [it didn't work](http://www2.eecs.berkeley.edu/Pubs/TechRpts/2005/Archive/CSD-05-1396.pdf). Their explanation of why started the search for good alignments.
- **2008.** Clarkson and Schneider gave the general theory, and proved that the self-composition trick works for [every k-safety hyperproperty](https://ecommons.cornell.edu/bitstream/1813/11660/4/hyperproperties-tr.pdf).
- **2011.** Barthe, Crespo and Kunz defined [product programs](https://link.springer.com/content/pdf/10.1007%2F978-3-642-21437-0_17.pdf) in general, with standard loop optimizations among the examples.

---

## ***How It Works***

---

*Glue the runs together, choose where to step them in sync, find the invariant that links them, and hand the result to an ordinary verifier.*

```mermaid
flowchart LR
    A["Program 1"] --> C["Choose an alignment"]
    B["Program 2, or the same one again"] --> C
    C --> P["Product program"]
    P --> I["Find relational invariants"]
    I --> V["Ordinary verifier, SMT solver"]
    V -->|"proved"| OK["The link holds for all inputs"]
    V -->|"stuck"| C
```

### Two Runs Become One Program

---

*Rename the variables of one copy, and the two runs can live in one memory without touching each other.*

This is **self-composition**. For a program `P`, make a copy `P'` in which every variable has a new name. Then check a single program:

```text
assume public == public'
P ; P'
assert output == output'
```

That is an ordinary assertion in an ordinary program. Every verifier can take it, and in theory [nothing is lost](http://www2.eecs.berkeley.edu/Pubs/TechRpts/2005/Archive/CSD-05-1396.pdf): the assertion holds exactly if the 2-safety statement does. With two *different* programs it works the same way.

**In practice it often fails.** Terauchi and Aiken wrote a program that computes a Fibonacci number and has no secret at all. It is trivially secure: the same calculation, twice. The verifier BLAST [never finished](http://www2.eecs.berkeley.edu/Pubs/TechRpts/2005/Archive/CSD-05-1396.pdf).

The reason is where the two copies meet. By the time `P'` starts, `P` is over. To know that `P'` will end with the same number, the verifier must first write down which number that was. That is a complete description of the Fibonacci loop.

### Alignment Is Everything

---

*You may interleave the two copies in any order you like, because they don't share memory. Pick the order in which they stay similar.*

An **alignment** says when each side takes a step:

| Alignment | Picture | Works when | Fails when |
|---|---|---|---|
| **One after the other** | `AAAA BBBB` | You can describe exactly what each side computes | There is a loop worth the name |
| **Lock step** | `AB AB AB` | Both loops run equally often | One side was unrolled, or skips rounds |
| **Fixed ratio** | `AAB AAB` | Unrolling, vectorizing | The ratio depends on the data |
| **Depends on the state** | `AB A AB B` | Early exits, skipped rounds | You can't find the condition |

An old idea from compiler proofs is hidden in the last row. A **stuttering** simulation lets one side make several steps, or none, while the other makes one. The none case needs a counter that goes down, or a program that hangs would "match" one that finishes. [[Simulation Proofs for Compiler Correctness#Standing Still, but Not Forever|How that works]] has a note of its own.

Naumann's survey adds a [sobering remark](https://arxiv.org/pdf/2007.06421v1): on paper, "one after the other" is already complete. Everything that is true can be proved that way, given strong enough assertions. So the usual completeness theorems say nothing about whether a relational logic is any *good*. The survey proposes another yardstick: does the logic support every alignment?

### Worked Example: The Same Proof, Aligned and Not

---

*A 63-line checker of my own. The two programs, the facts it may use and the way it searches stay the same. Only the alignment changes.*

The original, and what [[Division by Constants and Strength Reduction|strength reduction]] makes of it:

```c
// original                         // multiplication replaced
for (i = 0; i < n; i++)             for (i = 0, t = 0; i < n; i++) {
    s += 3*i;                           s += t;  t += 3;
                                    }
```

**By hand, in lock step.** The link after every round is:

$$
i_1 = i_2 \quad\wedge\quad s_1 = s_2 \quad\wedge\quad t_2 = 3\, i_2
$$

*In words: same counter, same sum so far, and `t` is what the original is about to add.* One round of both bodies keeps all three. When the loops stop, $s_1 = s_2$. Done, and nobody asked what the sum is.

**By hand, one after the other.** When the first loop has finished, all you can carry over is a statement about $s_1$ alone. The one you need is:

$$
s_1 = \tfrac{3\,n(n-1)}{2}
$$

*In words: the closed formula for the sum.* You have to discover it, although the question was only whether two loops agree.

**By machine.** My checker starts with about 2,450 candidate facts: every linear equation over up to three variables with coefficients from −3 to 3, and `counter ≤ n`. It throws out each fact that one step can break, until the rest supports itself. That is the [[Loop Invariants and Hoare Logic#Houdini: Guess Many, Keep the Survivors|Houdini]] method. It tries every state with 3-bit numbers, so there is no solver involved.

| Pair | Alignment | Same result proved? |
|---|---|---|
| Strength reduction | Lock step | **Yes** |
| Strength reduction | One after the other | No |
| Strength reduction | One after the other, with the closed formula added as a candidate | **Yes** |
| Loop unrolled by two, `n` even | Two rounds to one | **Yes** |
| Loop unrolled by two, `n` even | One round to one | No |

The third row is the honest one. The bad alignment isn't *wrong*. It just needs a fact that somebody has to think of. The formula is quadratic, so no set of linear equations could have replaced it.

The last two rows show that lock step isn't magic either. An unrolled loop does two rounds in one. Step them one to one, and `s` on one side races ahead of the other.

**What this toy doesn't show:** 3-bit numbers are not a proof for 32 bits, there is no memory, and I gave it the alignment. Finding that is the next section.

### Finding the Alignment

---

*For a compiler this has to be automatic. Four families of tools, in order of appearance.*

**Follow the syntax.** If both programs have the same shape, match loop with loop and branch with branch. Regression verification does this with recursive functions. Assume that the recursive calls agree, and show that the bodies agree. In practice the calls on both sides are replaced by the same [unknown function](https://arxiv.org/pdf/2207.14364). It is quick, and it fails when one side reaches its base case while the other still recurses.

**Watch the programs run.** Churchill and others run both programs on test inputs and look for a condition under which the two states match, then [build the product from it](https://theory.stanford.edu/~aiken/publications/papers/pldi19.pdf). Tests only suggest the alignment. The proof is still a proof.

- It verified 55 of 56 [[Vectorization|vectorized]] loops from GCC and Clang.
- It verified the hand-tuned `strlen` of the GNU C library in 3.3 minutes on one core.
- The typical loop was not that cheap: 45 hours of CPU time at the median.

**Search, guided by counterexamples.** [Counter](https://shubhani.compiler.ai/pubs/oopsla20.pdf) compares unoptimized LLVM IR with optimized x86. It extends the product piece by piece and uses the solver's counterexamples to drop bad choices. The need for guidance is plain from one of their figures: a *small* example has about $10^{14}$ possible products. [Alien](https://a-hamza-r.github.io/static/pdfs/TACAS_paper.pdf) (2023) cuts the source loop into pieces that match the target's loops, then uses plain lock step on each. It solved 103 of 104 loops in 3.7 seconds on average. On the same set, its authors report, Counter solved 15.

**Keep all alignments at once.** [KestRel](https://arxiv.org/pdf/2404.08106) (2025) writes the pair as a term, and "these two orders are the same" as rewrite rules. An [[E-Graphs and Equality Saturation|e-graph]] then holds all the alignments together. Which one is best? It runs candidates on random inputs and prefers those where the loops move together.

Its evaluation is my example on a larger scale. With Dafny as the verifier, the unaligned version proved 5 of 31 pairs, exactly the five that have no loops. With KestRel's alignment it was 28. Sixteen went through without human hints.

A related question is whether alignment and invariants should be searched for *together*, since each decides whether the other is any good. [Property-directed self-composition](https://arxiv.org/abs/1905.07705v2) does that, within a fixed set of building blocks.

### When No Alignment Exists

---

*Loop interchange computes the same things in a different order. In between, the two memories have nothing to say to each other.*

Take a matrix, filled row by row on one side and column by column on the other. After ten steps, different cells are full. No simple link holds until the very end. Churchill's method, Counter and others [say plainly](https://theory.stanford.edu/~aiken/publications/papers/pldi19.pdf) that they can't handle this. Interchange, tiling and unbounded fusion fall into this group.

The answer is a second kind of argument. [PEC](https://cseweb.ucsd.edu/~lerner/papers/pldi09-pec.pdf) (2009) states it as a theorem:

1. Every iteration of the old loop appears exactly once in the new one.
2. Any two iterations whose order was swapped **commute**: doing them either way round gives the same state.

Then the results are the same. The second condition is what [[Loop Optimizations|dependence analysis]] checks. PEC proved 18 optimizations this way, as general rules and not for single programs. Six of them needed the reordering theorem: interchange, reversal, skewing, alignment, fusion and distribution. The rest, from copy propagation to software pipelining, went through with aligned steps.

A more radical way out is to change the language. If tensor programs are pure functions, "fill the cells in another order" isn't a change of behavior at all. In a [verified scheduling framework](https://people.csail.mit.edu/lamanda/assets/documents/LiuPOPL2022.pdf) for Coq, each rewrite is a proved equation. Every scheduling step extends the proof. The price moves to index arithmetic: most rewrites must show that accesses stay in bounds.

### For Every Run There Is a Run

---

*As soon as a program may choose, "the runs agree" is the wrong question. The right one mixes "for all" with "there is", and that's much harder.*

So far each input had one result. Real specifications leave things open: where `malloc` puts a block, which thread goes first. Then an optimized program is right if everything it does is something the original *could* have done:

$$
\forall\, \text{run of the new program} \;\; \exists\, \text{run of the old program} : \text{same behavior}
$$

This is **refinement**, the notion behind [[Translation Validation#Refinement, Not Equivalence|Alive2]]. It is no longer k-safety. A single run of the new program is no counterexample, until you've shown that *no* run of the old one matches it.

Security has the same pattern. *Generalized noninterference* says: for any two runs there is a third, with the [secrets of the first and the visible part of the second](https://arxiv.org/pdf/2501.08063). So an observer can never rule out a secret.

What it costs, in the setting where the question is decidable at all (finite systems, with formulas in the temporal logic HyperLTL): each switch between "for all" and "there is" adds [another exponential](https://arxiv.org/pdf/2501.08063).

For programs, the work is in naming the matching run:

- **Turn it back into "for all".** The user states which choices on the right-hand side are the useful ones. Extra assertions [check that at least one is left](https://arxiv.org/pdf/2509.04777). Without them one could rule out every choice, and prove anything.
- **Talk about sets.** [Hyper Hoare Logic](https://arxiv.org/pdf/2301.10037) has assertions about the whole *set* of reachable states. That covers "for all", "there is" and any mix of the two. It can also prove that a hyperproperty is violated.

---

## ***Why a Correct Compiler Can Still Break It***

---

*A correctness proof says that the output does nothing the source couldn't do. Two kinds of hyperproperty slip through, for two different reasons.*

What survives is easy to state. Correct means: the target's set of behaviors is a subset of the source's. Any hyperproperty that stays true for [smaller sets](https://ecommons.cornell.edu/bitstream/1813/11660/4/hyperproperties-tr.pdf) therefore survives. That includes all of k-safety. If no two runs of the source clash, no two of the target's clash, because they are among the same runs.

**Gap 1: the compiler makes a choice.** "There is another run" can become false when runs disappear. The smallest example I can think of:

| | Output when the secret is 0 | Output when the secret is 1 |
|---|---|---|
| Source: `out = any bit` | 0 or 1 | 0 or 1 |
| Target: `out = secret` | 0 | 1 |

The target is a flawless refinement: every output it shows was allowed. The source tells you nothing about the secret. The target tells you everything. This has been known [since the 1990s](https://web.mst.edu/~ff/classes/6600/mclean-sp94.pdf), and it means that ordinary refinement [doesn't preserve secrecy](https://www.cis.upenn.edu/~alur/Icalp06.pdf) in general.

It's not only theory. "Any value" is just what [[Undefined Behavior and Compiler Semantics|`undef` and unspecified values]] mean, and leftover data in a register is a convenient value.

To preserve *every* hyperproperty, a compiler [may not remove behaviors at all](https://people.mpi-sws.org/~dg/papers/csf2019.pdf). No optimizing compiler for C could accept that.

**Gap 2: the behavior leaves something out.** Timing is 2-safety, so by the argument above it ought to survive. But the correctness theorem only speaks about inputs and outputs. Branches and addresses aren't in the picture, so nothing is promised about them. That is how a correct compiler [turns a masked select into a branch on the key](https://members.loria.fr/VLaporte/files/CSF2018_ConstantTimePreservation.pdf).

The repair is a second, relational proof on top. Take two runs of the source and the two matching runs of the target. Show that if the source runs leak the same, the target runs do too. The usual proof is a square: one step of the source, one of the target, linked at both ends. This one is [[Simulation Proofs for Compiler Correctness#Two Runs at Once - The Cube|a cube]]. Barthe, Grégoire and Laporte [worked it out](https://members.loria.fr/VLaporte/files/CSF2018_ConstantTimePreservation.pdf) for passes such as constant propagation, spilling and loop peeling. [[Constant-Time Code Generation]] has the practical side.

---

## ***Where Compilers Use It***

---

*Once you look for the pattern, much of the vault's verification part is an instance of it.*

| Use | The two sides | Alignment |
|---|---|---|
| [[Translation Validation]] | IR before and after a pass | From the pass's structure, or by unrolling |
| [[Verified Compilers]] | Any source program and its output | Fixed by hand, once per pass, as a simulation |
| [[Verified Assembly and Machine-Code Proofs\|Scheduled assembly]] | Readable and tuned version | A map from each instruction to its new place |
| [[Constant-Time Code Generation]] | One program, two secrets | Lock step. If the runs take different branches, that *is* the leak |
| [[Reproducible Builds]] and [[Determinism in ML Compilers]] | One build or model, run twice | Not proved, but tested by doing it twice |
| [[Logic Equivalence Checking]] | Two circuits | Clock by clock, with matched registers |
| [[Binary Lifting and Decompilation\|Checking decompilers]] | Output of a model, and of an ordinary decompiler | From symbolic execution |
| GPU kernels | Reference and tuned kernel | None: [both are run on symbols](https://arxiv.org/pdf/2511.12638), and the formulas compared. See [[LLM-Written Kernels]] |

The constant-time row explains why such checks work well in practice. Two runs of a secure program take the same path *by definition*. So lock step is always the right alignment, and the tool never has to search.

**Regression verification** deserves more use than it gets. "Version 2 behaves like version 1, except here" needs [no specification](https://ofers.dds.technion.ac.il/publications/grand-challenge.pdf), because the old version is the specification. The effort should depend on the size of the change, not of the program. That is the same bargain that makes translation validation practical.

---

## ***Where It Is Now***

---

*As of December 26, 2026. For "for all" statements about loops the tools work. The current research is about memory, choice, and who writes the proof.*

| When | What | Result |
|---|---|---|
| **April 2025** | [KestRel](https://arxiv.org/pdf/2404.08106) (OOPSLA) | Alignment from e-graphs: 28 of 31 pairs with Dafny |
| **June 2025** | [Constant time for programs that may choose](https://arxiv.org/pdf/2504.15550) (PLDI) | Comparing two runs breaks down when even the same input can give different traces. Reformulated, and proved for a compiler from C-like code to RISC-V |
| **2025** | [Relational logic for Arm and x86 machine code](https://arxiv.org/pdf/2505.14348) (CAV) | Counts the steps of each side, so the two may run at different speeds. Used on shipped cryptography |
| **April 2026** | [Hyper Separation Logic](https://arxiv.org/html/2604.12870) | Mixes of "for all" and "there is" for programs with pointers. Sequential programs only |
| **September 2026** | [Faultless](https://arxiv.org/pdf/2609.34089) | Compares neural decompilers' output with an ordinary decompiler's. Over 90% of checks take less than a second. The authors name known gaps in soundness |
| **October 2026** | [Side-channel countermeasures with randomness](https://eprint.iacr.org/2026/2510) | Proves that a model of the Jasmin compiler keeps *masking* intact, without reasoning about probabilities in each pass |
| **October 2026** | ["For all, there is" by filtering](https://arxiv.org/pdf/2509.04777), third version | All benchmarks from four earlier tools verified. Humans still supply the alignment |
| **November 2026** | [Can language models write these proofs?](https://arxiv.org/html/2611.36678) | See below |

**Language models as relational provers.** The November paper gave five models 200 pairs of small equivalent programs and asked for a proof in relational Hoare logic, which a checker then examined.

- Without feedback, 56.4% of the proofs were accepted. With the checker's feedback, 80%. The two best models passed 97%.
- **Read the acceptance rate with care.** A proof may contain steps marked as assumptions, which a solver then tests. For two of the models, more than 93% of the statements in accepted proofs were such assumptions. The authors say it themselves: "Higher acceptance need not mean more model-derived reasoning."
- **Loops are the hard part here too.** The strongest prover used the loop rule in 77% of its accepted proofs. Two others did so in about 17%, and otherwise assumed what the loop does.
- "The same" and "provably the same" are different skills. One model predicted the outputs right on over 90% of the pairs, and had the fewest proofs accepted.

---

## ***Trade-offs & Open Problems***

---

*The method saves you from describing what a program does. It doesn't save you from describing how two programs correspond.*

- **Relational or absolute?** If the two sides are similar, relate them. If they use different algorithms, there may be no simple link, and two ordinary correctness proofs are the shorter way.
- **Two wrongs match.** Equivalence with a buggy original is still equivalence. For an optimizer that is exactly right. For "version 2 is fine" it may not be.
- **Search space against robustness.** Syntax is quick and brittle. Test runs find odd alignments, but cost hours. E-graphs keep everything, up to a limit: KestRel still fails on loop tiling.
- **Reordering needs a second theorem.** One pipeline vectorizes, unrolls *and* interchanges. PEC settles the reordering first and aligns what is left. The [algebra of alignment](https://www.cs.yale.edu/homes/antonopoulos-timos/POPL-2023.pdf) can rewrite one program into a better shape before aligning it. But that is work by hand, and its equations are undecidable in general.
- **Which hyperproperties should a compiler promise?** Today: none, officially. Constant time shows what happens when users rely on one anyway. Nobody has a list of the others.
- **Termination is often missing.** "If both finish, they agree" is satisfied by a program that never finishes. Regression verification [defines it this way](https://arxiv.org/pdf/2207.14364) on purpose. An optimizer that adds an endless loop needs a stronger check.
- **Floating point.** Reordered sums aren't equal, only close. "Close" is relational too, but it doesn't add up nicely over many steps. See [[Floating-Point Error Analysis Tools]]. The GPU checker above sidesteps it by [computing with real numbers](https://arxiv.org/pdf/2511.12638).

---

## ***Resources***

---

*Start with Naumann's survey for the history and the proof rules, then KestRel for what a modern tool does.*

**Read first**

- Naumann, [Thirty-Seven Years of Relational Hoare Logic](https://arxiv.org/pdf/2007.06421v1), 2020.
- Clarkson and Schneider, [Hyperproperties](https://ecommons.cornell.edu/bitstream/1813/11660/4/hyperproperties-tr.pdf), 2008.
- Dickerson et al., [KestRel](https://arxiv.org/pdf/2404.08106), OOPSLA 2025.

**Foundations**

- Benton, [Simple Relational Correctness Proofs](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/correctnesspopl2004.pdf), POPL 2004.
- Barthe, D'Argenio, Rezk, [Secure Information Flow by Self-Composition](https://cs.famaf.unc.edu.ar/~dargenio/node/27.html), CSFW 2004 (abstract read).
- Terauchi and Aiken, [Secure Information Flow as a Safety Problem](http://www2.eecs.berkeley.edu/Pubs/TechRpts/2005/Archive/CSD-05-1396.pdf), SAS 2005 (read as the Berkeley report).
- McLean, [A General Theory of Composition for Trace Sets](https://web.mst.edu/~ff/classes/6600/mclean-sp94.pdf), S&P 1994.
- Alur, Černý, Zdancewic, [Preserving Secrecy under Refinement](https://www.cis.upenn.edu/~alur/Icalp06.pdf), ICALP 2006.
- Finkbeiner, [Logics and Algorithms for Hyperproperties](https://arxiv.org/pdf/2501.08063), 2025: HyperLTL and what it costs.
- Dardinier and Müller, [Hyper Hoare Logic](https://arxiv.org/pdf/2301.10037), PLDI 2024, and its verifier [Hypra](https://2024.splashcon.org/details/splash-2024-oopsla/99/Hypra-A-Deductive-Program-Verifier-for-Hyper-Hoare-Logic), OOPSLA 2024 (abstract read).

**Products and alignment**

- Barthe, Crespo, Kunz, [Relational Verification Using Product Programs](https://link.springer.com/content/pdf/10.1007%2F978-3-642-21437-0_17.pdf), FM 2011 (abstract read).
- Sousa and Dillig, [Cartesian Hoare Logic](https://www.cs.utexas.edu/~isil/pldi16-chl.pdf), PLDI 2016: k-safety, tested on Java comparators.
- Churchill et al., [Semantic Program Alignment](https://theory.stanford.edu/~aiken/publications/papers/pldi19.pdf), PLDI 2019.
- Shemer et al., [Property Directed Self Composition](https://arxiv.org/abs/1905.07705v2), CAV 2019 (abstract read).
- Gupta et al., [Counter](https://shubhani.compiler.ai/pubs/oopsla20.pdf), OOPSLA 2020.
- Hamza and Fedyukovich, [Lockstep Composition for Unbalanced Loops](https://a-hamza-r.github.io/static/pdfs/TACAS_paper.pdf), TACAS 2023: Alien.
- Antonopoulos et al., [An Algebra of Alignment](https://www.cs.yale.edu/homes/antonopoulos-timos/POPL-2023.pdf), POPL 2023.
- Nagasamudram et al., [Forall-Exists by Filtering](https://arxiv.org/pdf/2509.04777), version of October 2026.

**Compilers**

- Kundu, Tatlock, Lerner, [Parameterized Program Equivalence](https://cseweb.ucsd.edu/~lerner/papers/pldi09-pec.pdf), PLDI 2009.
- Liu et al., [Verified Tensor-Program Optimization](https://people.csail.mit.edu/lamanda/assets/documents/LiuPOPL2022.pdf), POPL 2022.
- Strichman and Godlin, [Regression Verification](https://ofers.dds.technion.ac.il/publications/grand-challenge.pdf), and Sayedoff and Strichman on [recursion out of step](https://arxiv.org/pdf/2207.14364).
- Barthe, Grégoire, Laporte, [Secure Compilation of Side-Channel Countermeasures](https://members.loria.fr/VLaporte/files/CSF2018_ConstantTimePreservation.pdf), CSF 2018.
- Abate et al., [Journey Beyond Full Abstraction](https://people.mpi-sws.org/~dg/papers/csf2019.pdf), CSF 2019: which classes of hyperproperties a compiler can keep, even against hostile code.

---

## ***Related Notes***

---

*Translation Validation is the main customer. Loop Invariants and Hoare Logic is the one-program version of all this.*

- [[Simulation Proofs for Compiler Correctness]]: the same idea with one proof per compiler pass, for all programs at once.
- [[Translation Validation]]: relating the input and output of each compiler run.
- [[Loop Invariants and Hoare Logic]]: triples and invariants for a single program.
- [[Verified Compilers]]: simulation proofs, once per pass.
- [[Verified Assembly and Machine-Code Proofs]]: relational proofs on real instructions.
- [[Constant-Time Code Generation]] and [[Spectre Mitigations in Compilers]]: the 2-safety statement that compilers break most often.
- [[Taint Analysis]] and [[Information-Flow Control]] (planned): cheaper, rougher ways to rule out leaks.
- [[Loop Optimizations]] and [[Vectorization]]: the passes that decide how hard the alignment is.
- [[E-Graphs and Equality Saturation]]: how KestRel stores all alignments.
- [[Logic Equivalence Checking]]: the hardware twin, with a miter as the product.
- [[Symbolic Model Checking]]: where products of finite systems are searched exhaustively.
- [[Craig Interpolation in Synthesis and Verification]]: interpolants between two copies of a formula.
- [[Compiler Testing and Fuzzing]]: differential and metamorphic testing, the same comparisons without the proof.
- [[Undefined Behavior and Compiler Semantics]]: where the compiler's freedom to choose comes from.
- [[Reproducible Builds]] and [[Determinism in ML Compilers]]: 2-safety that people check by running twice.
- [[Superoptimization]] and [[Verified Lifting]]: searches that end in an equivalence question.
- [[Hardened C++ Standard Libraries]]: what `std::sort` does when a comparator isn't consistent.
- [[Formally Verified OS Components]]: noninterference proved for a kernel.
- [[Secure Compilation and Property Preservation]]: preserving secrecy when the compiled code is linked with an attacker.
