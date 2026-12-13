---
tags:
  - compilers
  - foundations
  - lambda-calculus
  - cost-models
  - complexity
  - invariance-thesis
  - abstract-machines
  - explicit-substitutions
  - sharing
status: complete
sources:
  - https://arxiv.org/pdf/1601.01233
  - https://arxiv.org/pdf/1405.3311
  - https://arxiv.org/pdf/1202.1641
  - https://arxiv.org/pdf/cs/0511045
  - https://arxiv.org/pdf/1701.00649
  - https://arxiv.org/pdf/1406.2370
  - https://ifip-wg-rewriting.cs.ru.nl/events/slides/BA.pdf
  - https://arxiv.org/pdf/1902.07515
  - https://arxiv.org/abs/2203.00362v6
  - https://jfp.episciences.org/en/articles/17809
  - https://arxiv.org/abs/2102.06928
  - https://arxiv.org/pdf/2102.05985
  - https://popl21.sigplan.org/details/POPL-2021-research-papers/51/The-In-Efficiency-of-Interaction
  - https://www.cs.cmu.edu/~scandal/papers/fpca-pal.html
  - https://research.chalmers.se/en/publication/178519
  - https://bibtex.github.io/ICFP-1996-LawallM.html
  - https://researchr.org/publication/AspertiM98
  - https://arxiv.org/pdf/1701.04240
  - https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.FSCD.2025.5
  - https://arxiv.org/pdf/2507.15843
  - https://link.springer.com/chapter/10.1007/978-981-95-3585-9_6
  - https://sites.google.com/site/beniaminoaccattoli/
  - https://arxiv.org/pdf/2207.08795
created: 2026-12-13
updated: 2026-12-13
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Cost Models and the Invariance Thesis|Cost Models and the Invariance Thesis]]
    - [[#Strategies Weak and Strong|Strategies Weak and Strong]]
    - [[#Reasonable versus Efficient|Reasonable versus Efficient]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Size Explosion Worked Example|Size Explosion Worked Example]]
    - [[#Why Weak Evaluation Is Easy|Why Weak Evaluation Is Easy]]
    - [[#Explicit Substitutions and Distillation|Explicit Substitutions and Distillation]]
    - [[#Useful Sharing for Strong Evaluation|Useful Sharing for Strong Evaluation]]
    - [[#Machine Overheads Compared|Machine Overheads Compared]]
    - [[#Space|Space]]
    - [[#What This Means for Compilers|What This Means for Compilers]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Is "number of β-steps" an honest measure of how long a functional program takes? Since 2014 the answer is yes for the main evaluation strategies, but only if the implementation shares terms instead of copying them, and only after decades of work on why the naive answer fails.*

- **The question.** A *cost model* assigns a price to each computation step. It is *reasonable* if it agrees with Turing machines up to a polynomial, the standard set by the *invariance thesis* of Slot and van Emde Boas (1984): reasonable machines simulate each other with polynomial overhead in time and constant-factor overhead in space (as stated in [Forster, Kunze and Roth, POPL 2020](https://arxiv.org/pdf/1902.07515)).
- **The obstacle is size explosion.** A term of size $O(n)$ can reduce in $n$ β-steps to a term of size about $2^n$ ([Accattoli and Dal Lago, LMCS 2016](https://arxiv.org/pdf/1601.01233)). Writing the result down takes exponential time, so counting steps looks like cheating.
- **The fix is sharing.** Represent substitutions as shared bindings (environments, explicit substitutions) and never build the exploded term. For *weak* evaluation (no reduction under λ), ordinary abstract machines already do this: invariance results for call-by-value date from 1995 and 2002, and Accattoli and coauthors covered call-by-name, call-by-value and call-by-need machines uniformly in 2014. For *strong* evaluation (to full normal form), Accattoli and Dal Lago needed a new idea, *useful sharing*, to prove in 2014 that leftmost-outermost β-steps are reasonable.
- **Efficient is stricter than reasonable.** An abstract machine is *efficient* when its overhead is linear in both the input size and the number of β-steps ("bilinear") ([Accattoli, WPTE 2016](https://arxiv.org/pdf/1701.00649)). Many textbook machines are reasonable but not efficient.
- **Late 2026:** time is largely settled for the main strategies; the open fronts are space (a logarithmic-space-capable model, 2022 to 2024; a type-based account in JFP, August 2026), refinements of call-by-need (skeletal call-by-need, FSCD 2025), and the cost of compilation steps such as closure conversion (PPDP 2025) and sharing (APLAS 2025).

## ***The Problem***

---

*Complexity theory is built on Turing machines and RAMs. Functional programmers reason about cost by counting function calls, which are β-steps. The two only agree if a β-step can be implemented in time polynomial in the size of what came before, and literal substitution breaks that.*

When you say a functional sort is $O(n \log n)$, you are counting something: recursive calls, applications, β-steps. That is the λ-calculus's natural unit of time. For that count to mean anything, a real machine has to be able to perform $k$ β-steps in time polynomial in $k$ and in the size of the input. If it cannot, "polynomial time" in the λ-calculus would not be the class P, and every cost argument stated in steps would be suspect.

Three things make this hard:

| Difficulty | What goes wrong |
|---|---|
| Substitution copies | $(\lambda x.\,M)\,N \to M[x := N]$ copies $N$ once per occurrence of $x$. One step can multiply the term's size. |
| Size explosion | Repeating that copying $n$ times gives a term of size $2^n$ in $n$ steps ([Accattoli and Dal Lago](https://arxiv.org/pdf/1601.01233)). No machine can even write that term in polynomial time. |
| The strategy matters | Different reduction orders take different numbers of steps on the same term. Lévy's optimal parallel strategy takes very few steps but is "unreasonable" ([Accattoli's slides](https://ifip-wg-rewriting.cs.ru.nl/events/slides/BA.pdf); Asperti and Mairson, [POPL 1998](https://researchr.org/publication/AspertiM98)). So "is the λ-calculus reasonable?" really asks "which strategy, implemented how?" |

The way out is that the exploded term is usually never needed in full. If the implementation keeps one shared copy and a pointer to it, the step count can be honest again. The research question is exactly when this works, and what it costs.

## ***Foundations***

---

*Three ideas: what an invariant cost model is, which reduction strategies are being priced, and the difference between a reasonable implementation and an efficient one.*

### Cost Models and the Invariance Thesis

*A cost model is reasonable if it is polynomially related to Turing-machine time. That is the bar every result below aims at.*

The *invariance thesis* of Slot and van Emde Boas (STOC 1984) says that "reasonable" models of computation simulate each other with polynomially bounded overhead in time and constant-factor overhead in space. The *weak* form drops the space requirement and keeps only polynomial time; that is the form Accattoli and Dal Lago use ([LMCS 2016](https://arxiv.org/pdf/1601.01233)). Accattoli's slides call the belief that all sensible models are reasonable in this sense the "Effective Church-Turing Thesis" ([slides](https://ifip-wg-rewriting.cs.ru.nl/events/slides/BA.pdf)).

For the λ-calculus there are two natural candidates:

| Cost model | Price of a step | Status |
|---|---|---|
| *Unitary* | Every β-step costs 1 | The intuitive one. Reasonable for the main strategies, but only via sharing implementations. |
| *Size-aware* ("difference cost") | Step $M \to N$ costs $\max\{1, \lvert N\rvert - \lvert M\rvert\}$, plus the initial size | Dal Lago and Martini's model for weak call-by-value: charge for growth, so size explosion is paid for ([arXiv cs/0511045](https://arxiv.org/pdf/cs/0511045)). |

The size-aware model is safe but awkward: it charges for growth that a sharing implementation never performs. The unitary model is what programmers use, and proving it reasonable is the harder, more useful result.

### Strategies Weak and Strong

*A strategy is the rule for which redex to reduce next. Weak strategies stop at a λ; strong ones reduce inside it. That single difference decides how hard the cost question is.*

| Strategy | Reduces under λ? | Shares arguments? | Real-world analogue |
|---|---|---|---|
| Weak call-by-value | No | Evaluates first, so values are shared | ML, OCaml, Scheme |
| Weak call-by-name | No | No: re-evaluates at each use | Algol 60 by-name parameters |
| Weak call-by-need | No | Yes: evaluates on first use, then shares | Haskell ([[Lazy Evaluation and the STG Machine]]) |
| Strong (leftmost-outermost) | Yes | Strategy itself does not | Proof-assistant conversion checking ([[Proof Assistant Kernels]], [[Normalization by Evaluation]]) |
| Strong call-by-value | Yes | Values shared | Rocq's `vm_compute` (see [[Environment Machines]]) |
| Lévy-optimal (parallel) | Yes | Shares redex *families* | Lamping's graphs, interaction nets ([[Interaction Nets and Optimal Reduction]]) |

Programs only ever run under weak strategies. Strong strategies matter because type checkers for dependent types must normalize open terms, and because the leftmost-outermost strategy is the one that defines "the normal form" of a term in the untyped calculus.

### Reasonable versus Efficient

*Reasonable means "polynomial overhead". Efficient means "linear overhead in both the input size and the step count". The first is a theorem about the calculus; the second is a quality bar for an implementation.*

Accattoli measures an abstract machine's overhead as a function of two numbers: $\lvert t_0\rvert$, the size of the initial term, and $\lvert\rho\rvert_\beta$, the number of β-steps the strategy takes. A machine is *reasonable* if its overhead is polynomial in both, and *efficient* if it is "linear in both the input and the strategy" ([WPTE 2016](https://arxiv.org/pdf/1701.00649)):

$$
\text{reasonable: } \operatorname{cost} \in \mathrm{poly}(\lvert t_0\rvert, \lvert\rho\rvert_\beta)
\qquad
\text{efficient: } \operatorname{cost} \in O\big(\lvert t_0\rvert \cdot (\lvert\rho\rvert_\beta + 1)\big)
$$

*In words:* a reasonable machine may be slow but never exponentially so; an efficient machine does a bounded amount of bookkeeping, proportional to the program's size, per β-step.

The slides add a distinction that is easy to miss: reasonability is a property of a strategy on its own, while efficiency is "a comparative property", and "length is an efficiency metric only for reasonable strategies" ([slides](https://ifip-wg-rewriting.cs.ru.nl/events/slides/BA.pdf)). Comparing step counts of two strategies only tells you which is faster if both are reasonable.

## ***How We Got Here***

---

*Thirty years of results, split into two stories: weak evaluation, solved with ordinary machines by the early 2000s, and strong evaluation, which needed explicit substitutions and useful sharing in 2014. Space came last.*

```mermaid
timeline
    title Cost models for the λ-calculus
    1984 : Slot and van Emde Boas state the invariance thesis
    1995 : Blelloch and Greiner, call-by-value with work and depth (FPCA)
    1996 : Lawall and Mairson ask what isn't a cost model (ICFP)
    1998 : Asperti and Mairson, parallel β is not elementary recursive (POPL)
    2002 : Sands, Gustavsson and Moran, linear speedups and call-by-need
    2005 : Dal Lago and Martini's size-aware invariant cost model (arXiv)
    2012 : Head reduction is invariant (Accattoli and Dal Lago)
    2014 : Leftmost-outermost β is invariant via useful sharing; distilling abstract machines
    2016 : Complexity of abstract machines survey (WPTE)
    2020 : Weak call-by-value reasonable for time and space (POPL)
    2021 : Strong call-by-value reasonable; the (in)efficiency of interaction (POPL)
    2022 : Reasonable logarithmic space (arXiv; LMCS 2024)
    2025 : Skeletal call-by-need (FSCD); closure conversion (PPDP); positive sharing (APLAS)
    2026 : Multi types and reasonable space (JFP)
```

- **1984, the yardstick.** Slot and van Emde Boas's invariance thesis fixes what "reasonable" means, and later papers measure against it ([Forster et al.](https://arxiv.org/pdf/1902.07515); [Accattoli and Dal Lago](https://arxiv.org/pdf/1601.01233)).
- **1995, call-by-value with parallelism.** Blelloch and Greiner's PAL model is "based on the call-by-value lambda-calculus" and measures work and parallel depth; they simulate it on butterfly, hypercube and PRAM machines with work-efficient simulations and at most $O(\log P)$ slowdown on $P$ processors ([FPCA 1995](https://www.cs.cmu.edu/~scandal/papers/fpca-pal.html)). Accattoli and Dal Lago cite this, with Sands et al., as the first invariance results for weak call-by-value ([LMCS 2016](https://arxiv.org/pdf/1601.01233)).
- **1996 to 2001, the optimal-reduction detour.** Lévy's optimal strategy minimizes β-steps by sharing whole redex families, and Lamping's graphs implement it. Lawall and Mairson's ICFP 1996 paper asked directly "What Isn't a Cost Model of the λ Calculus?" ([entry](https://bibtex.github.io/ICFP-1996-LawallM.html)), and Asperti and Mairson showed parallel β-reduction is not elementary recursive ([POPL 1998](https://researchr.org/publication/AspertiM98); journal version 2001). Asperti later summed up: "the length of family reduction is not a good measure of the intrinsic complexity of terms" ([About the efficient reduction of lambda terms, 2017](https://arxiv.org/pdf/1701.04240)).
- **2002, call-by-need.** Sands, Gustavsson and Moran proved that the call-by-value equational theory "cannot speed up (or slow down) programs by more than a constant factor", that the same holds for call-by-need, and that for call-by-name "a single beta reduction can change the program's asymptotic complexity" ([Essence of Computation, 2002](https://research.chalmers.se/en/publication/178519)).
- **2005, charging for growth.** Dal Lago and Martini's difference cost, with a simulation of the λ-calculus on a multi-tape Turing machine in $O(\mathrm{Time}(M)^4)$ steps and of Turing machines in the calculus with linear overhead ([arXiv cs/0511045](https://arxiv.org/pdf/cs/0511045)).
- **2012 to 2014, strong evaluation.** Accattoli and Dal Lago first proved invariance for head reduction ([2012, arXiv 1202.1641](https://arxiv.org/pdf/1202.1641)), then for leftmost-outermost reduction to full normal form ([CSL-LICS 2014](https://arxiv.org/pdf/1405.3311); long version [LMCS 2016](https://arxiv.org/pdf/1601.01233)). In the same year, Accattoli, Barenbaum and Mazza's "Distilling Abstract Machines" related the classic machines to a calculus with explicit substitutions and showed they run in bilinear time ([ICFP 2014](https://arxiv.org/pdf/1406.2370)).
- **2020 to 2024, space.** Forster, Kunze and Roth proved weak call-by-value reasonable for time *and* space ([POPL 2020](https://arxiv.org/pdf/1902.07515)). Accattoli, Dal Lago and Vanoni then gave the first reasonable space model that can "accommodate logarithmic space" ([arXiv March 2022; LMCS 20(4), 2024](https://arxiv.org/abs/2203.00362v6)).
- **2021, strong call-by-value.** Two independent results: Accattoli, Condoluci and Sacerdoti Coen with a machine that "realizes useful sharing and having a linear overhead" ([arXiv 2102.06928](https://arxiv.org/abs/2102.06928)), and Biernacka, Charatonik and Drab with a machine derived from an NbE interpreter by the functional correspondence ([arXiv 2102.05985](https://arxiv.org/pdf/2102.05985)).

## ***How It Works***

---

*Watch a term explode, see why environments stop the explosion for weak evaluation, then see why strong evaluation needs something more: sharing that is only unfolded when the copy will actually be used.*

### Size Explosion Worked Example

*Here is the term family that makes naive step counting fail. Each term is linear in size, takes $n$ steps, and produces an output of exponential size.*

Accattoli and Dal Lago define ([LMCS 2016](https://arxiv.org/pdf/1601.01233)):

$$
t_1 := \lambda y_1.\,(y_1\,y_1)
\qquad
t_{n+1} := \lambda y_{n+1}.\,\big(t_n\,(y_{n+1}\,y_{n+1})\big)
$$

and write $x^{@0} := x$, $x^{@(k+1)} := x^{@k}\,x^{@k}$, a complete binary tree of applications. Their Proposition 1.1: $t_n\,x$ reduces in $n$ leftmost-outermost β-steps to $x^{@n}$, which has $2^{n+1} - 1$ nodes, while $t_n$ itself has size $O(n)$.

For $n = 2$, by hand:

```text
t2 x  =  (λy2. t1 (y2 y2)) x
      →  t1 (x x)                      step 1: copy x twice
      =  (λy1. y1 y1) (x x)
      →  (x x) (x x)                   step 2: copy (x x) twice
```

Each step doubles the argument, because the body uses its variable twice. At $n = 30$, 30 steps produce a term with about two billion nodes. If β-steps are the unit of time, that is 30 units of time to write two billion symbols, so either the unit is a lie or the machine must avoid writing them.

*The reduction above is a hand derivation, not machine-checked output.*

### Why Weak Evaluation Is Easy

*If you never reduce under a λ and you evaluate closed programs, every term the machine ever handles is a piece of the original program. That "subterm property" caps the cost of each step.*

An environment machine ([[Environment Machines]]) never performs $M[x := N]$. It pushes the binding $x \mapsto N$ into an environment and keeps running $M$. For weak evaluation of closed terms this gives the *subterm invariant*: every piece of code the machine copies or inspects is a subterm of the initial term $t_0$. So any single transition costs at most $O(\lvert t_0\rvert)$, and size explosion "has been circumvented" ([WPTE 2016](https://arxiv.org/pdf/1701.00649)).

Applied to the example: run $t_2\,x$ on such a machine and it ends in a state like "code `y1 y1`, environment `y1 ↦ (y2 y2), y2 ↦ x`". The exploded tree exists only implicitly. For a weak strategy that is fine, because the result of a closed program is a value, typically a λ-abstraction or a constructor, and nobody asks to print its body with all bindings substituted.

That is why weak strategies became reasonable first, with machines that already existed: Accattoli's slides list Blelloch and Greiner (call-by-value), Sands, Gustavsson and Moran, and Dal Lago and Martini for the closed weak calculus, "decomposed" for call-by-value, call-by-name and call-by-need by Accattoli et al. in 2014 ([slides](https://ifip-wg-rewriting.cs.ru.nl/events/slides/BA.pdf)).

### Explicit Substitutions and Distillation

*The *linear substitution calculus* (LSC) puts environments into the syntax: a substitution is a term former, and it is applied one variable occurrence at a time. Abstract machines turn out to be strategies of this calculus plus bookkeeping.*

The LSC adds a constructor $t[x \leftarrow u]$, "$t$ with $x$ bound to $u$", and splits β into two kinds of steps:

| LSC step | What it does | Machine counterpart |
|---|---|---|
| Multiplicative ($\mathsf{m}$) | $(\lambda x.\,t)\,u \to t[x \leftarrow u]$: create a binding, copy nothing | A β-transition that extends the environment |
| Exponential ($\mathsf{e}$) | Replace *one* occurrence of $x$ by $u$ | A variable lookup |
| (none) | Search for the next redex, reshuffle environments | *Commutative* transitions |

Accattoli, Barenbaum and Mazza call the correspondence *distillation*: the machine's *principal* transitions map to LSC steps, and its commutative transitions map to a structural equivalence $\equiv$ that is a strong bisimulation and so can be ignored when counting. They distill the KAM and their new Milner Abstract Machine (MAM) for call-by-name; the CEK, a split CEK and a Leroy-style right-to-left machine for call-by-value; and three call-by-need machines including a simplified Sestoft machine. The key bound is

$$
\lvert\rho\rvert_c = O\big((\lvert t\rvert + 1)\cdot\lvert\rho\rvert_p\big)
$$

([ICFP 2014](https://arxiv.org/pdf/1406.2370)). *In words:* the number of bookkeeping transitions is at most the initial term's size times the number of principal transitions, so every distilled machine is bilinear. The number of principal transitions is in turn bounded by the number of β-steps, which is how "count β-steps" becomes a sound cost model for these strategies.

### Useful Sharing for Strong Evaluation

*Under a strong strategy the machine must eventually produce the normal form, which may be exponentially large. Useful sharing says: unfold a binding only when the unfolded copy will feed a future β-redex, and otherwise leave the result shared.*

Strong evaluation breaks the subterm property: reducing under λ means the machine handles open terms that were built during evaluation, and the naive way to find the next redex is to unfold substitutions, which re-creates the explosion. Accattoli and Dal Lago's answer has three parts ([LMCS 2016](https://arxiv.org/pdf/1601.01233)):

1. **Compute a shared normal form.** The target is not the normal form itself but a compact LSC term that *unfolds* to it.
2. **Only make useful substitutions.** A substitution step counts as *useful* only if it contributes to a future β-redex, either by duplicating a redex or by creating one in an applicative position. Usefulness is checked by looking at the binding's *relative unfolding* in its context, which is a global property, so it cannot be a plain local rewrite rule.
3. **Bound the overhead.** Leftmost-outermost useful reduction in the LSC implements leftmost-outermost β-reduction with polynomial (in fact quadratic) overhead.

On the size-explosion family, useful evaluation stops at

$$
(y_1\,y_1)[y_1 \leftarrow y_2\,y_2]\cdots[y_n \leftarrow x]
$$

which has size $O(n)$ and unfolds to the $2^n$-node tree only if someone asks ([LMCS 2016](https://arxiv.org/pdf/1601.01233)). *In words:* the machine has done all the β-work, $n$ steps of it, and the output is an honest, small description of the answer.

The consequence, in the paper's terms, is that the number of leftmost-outermost β-steps is an invariant cost model, so classes such as P and EXP can be defined by counting them. The same programme was later carried to strong call-by-value ([2102.06928](https://arxiv.org/abs/2102.06928); [2102.05985](https://arxiv.org/pdf/2102.05985)).

```mermaid
flowchart LR
    T["λ-term t₀"] --> LO["Leftmost-outermost β<br/>(n steps, output may be 2ⁿ)"]
    T --> LSC["LSC + useful sharing<br/>(poly(n, |t₀|) steps)"]
    LSC --> SNF["Shared normal form<br/>(small)"]
    SNF -.->|"unfold on demand"| NF["Normal form"]
    LO --> NF
    LSC --> TM["Turing machine / RAM<br/>simulation, polynomial overhead"]
```

### Machine Overheads Compared

*Not every reasonable machine is efficient. The choice of environment representation, global versus local, array versus list, changes the bound.*

From Accattoli's 2016 survey ([WPTE 2016](https://arxiv.org/pdf/1701.00649)) and later papers:

| Machine | Strategy | Overhead | Verdict |
|---|---|---|---|
| Milner Abstract Machine (MAM) | Weak call-by-name, global environment | $O(\lvert t_0\rvert \cdot (\lvert\rho\rvert_\beta^2 + 1))$ | Reasonable, not efficient: "growing chains of renamings" |
| Efficient MAM | Weak call-by-name | Linear in both | Efficient |
| KAM, environments as arrays | Weak call-by-name | $O(\lvert t_0\rvert^2 \cdot (\lvert\rho\rvert_\beta^2 + 1))$ | Worse than MAM: each application copies an environment |
| KAM, environments as lists sharing tails | Weak call-by-name | Same as MAM | Reasonable |
| Searching AM | Weak call-by-name, no subterm invariant | Duplicated terms can explode | "Unreasonable" |
| Distilled CbV and CbNeed machines | Weak | Bilinear ([ICFP 2014](https://arxiv.org/pdf/1406.2370)) | Efficient |
| Useful MAM / LSC useful reduction | Strong leftmost-outermost | Quadratic in β-steps ([LMCS 2016](https://arxiv.org/pdf/1601.01233)) | Reasonable |
| Accattoli, Condoluci, Sacerdoti Coen | Strong call-by-value | Linear in β-steps; logarithmic on some families thanks to "implosive sharing" ([2021](https://arxiv.org/abs/2102.06928)) | Reasonable; exponential speed-ups on some terms |
| Biernacka, Charatonik, Drab | Strong call-by-value (right-to-left) | $O((1+n)\cdot\lvert t_0\rvert)$ transitions, each costing an environment operation $E(\lvert t_0\rvert)$ ([2021](https://arxiv.org/pdf/2102.05985)) | Reasonable, near-efficient |
| [[Geometry of Interaction and Token Machines\|GoI interaction machine (IAM)]] | Weak | Some families run exponentially slower than environment machines; the jumping variant is at most quadratically slower ([POPL 2021](https://popl21.sigplan.org/details/POPL-2021-research-papers/51/The-In-Efficiency-of-Interaction)) | Not reasonable for time; its space, long conjectured reasonable, is not ([Multi Types and Reasonable Space](https://arxiv.org/pdf/2207.08795)) |

The array-versus-list row is a good reminder that cost results depend on data-structure choices: with lists, "the two copies of the environment can only be extended differently on the head, so that the tail of the list can be shared" ([WPTE 2016](https://arxiv.org/pdf/1701.00649)). Real implementations pick flat or linked closures for other reasons (see [[Closure Conversion and Defunctionalization]]); the PPDP 2025 paper below shows the asymptotic complexity survives that choice.

### Space

*Time is the easy half. Space needs a different measure, because a sharing implementation's pointers themselves take space, and the naive measure "size of the biggest intermediate term" can be exponential for no good reason.*

Forster, Kunze and Roth take time as the number of β-steps to reach an abstraction and space as "the size of the largest term" in the reduction ([POPL 2020](https://arxiv.org/pdf/1902.07515)). Two simple strategies each fail one test:

| Strategy | Time | Space |
|---|---|---|
| Substitution-based | Can be exponential (size explosion) | Within a constant factor |
| Heap-based (closures, shared heap) | Polynomial | "Pointer explosion": pointers add a $\log n$ factor |

Their contribution is "a space-aware interleaving of the two strategies": run the substitution strategy while terms are small and switch to the heap strategy once terms are big enough to pay for the pointers. Result: polynomial time overhead and constant-factor space overhead in both directions, for weak call-by-value programs that return booleans, with the machine part formalized in Coq ([POPL 2020](https://arxiv.org/pdf/1902.07515)).

That still could not express logarithmic space, where the input does not count and the work tape is tiny. Accattoli, Dal Lago and Vanoni's Space KAM, a variant of the Krivine machine, is the first reasonable space model that can ([LMCS 2024](https://arxiv.org/abs/2203.00362v6)). The *Multi Types and Reasonable Space* paper, published in JFP volume 36 on August 14, 2026, reads the Space KAM's space usage off derivations in a non-idempotent intersection ("multi") type system, and with small changes its time usage as well ([JFP](https://jfp.episciences.org/en/articles/17809)).

### What This Means for Compilers

*The theory explains three pieces of compiler folklore: why value-β is always safe to apply, why lazy-language inliners worry about duplicating work, and why sharing representations matter in type checkers.*

- **β-value is cost-safe in strict languages.** Sands, Gustavsson and Moran's result means rewriting with the call-by-value theory can change running time by at most a constant factor ([2002](https://research.chalmers.se/en/publication/178519)). An optimizer for a strict language can therefore substitute *values* freely, as in [[Inlining]] of known functions, without changing asymptotic cost.
- **β-name is not.** Under call-by-name, "a single beta reduction can change the program's asymptotic complexity" (same paper). Substituting an unevaluated expression into a function body that uses it many times turns one evaluation into many. Our reading: this is the formal version of the work-duplication caution in lazy-language inliners, which is why they treat a let-bound expression differently depending on whether it is cheap (see [[Lazy Evaluation and the STG Machine]] and [[Inlining]]).
- **Sharing in conversion checking.** Dependent type checkers normalize open terms, a strong strategy, and normal forms can be exponentially larger than the terms that produce them (see [[Normalization by Evaluation]] and [[Proof Assistant Kernels]]). Useful sharing is the theory's explanation of why kernels keep terms shared and compare them lazily instead of fully expanding.
- **Source-level cost semantics.** Resource-bound analyses state bounds in source-level steps (see [[Amortized Resource Analysis]] and [[Loop Bound Analysis]]). Invariance results are what make such bounds meaningful on real hardware, up to the constant or polynomial factor of the implementation.

## ***Where It Is Now***

---

*As of December 2026, time cost for the main strategies is settled and the action is in refinements: call-by-need variants, space, and what compiler transformations do to cost. Most of it comes from Accattoli's group and close collaborators.*

- **Skeletal call-by-need (FSCD 2025).** Accattoli, Magliocca, Peyrot and Sacerdoti Coen give a family of terms on which skeletal (fully lazy) call-by-need is exponentially faster than ordinary call-by-need in both time and space, which they describe as the first evidence of such a gap, and an abstract machine for it with bilinear overhead, built from Shivers and Wand's skeleton reconstruction ([LIPIcs 337, published July 7, 2025](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.FSCD.2025.5)).
- **Closure conversion is cost-neutral (PPDP 2025).** Flat closure conversion "decreases various dynamic costs while increasing the size of the initial code", and "the overall complexity of the machines before and after closure conversion turns out to be the same" ([arXiv 2507.15843](https://arxiv.org/pdf/2507.15843)). See [[Closure Conversion and Defunctionalization]].
- **Positive sharing (APLAS 2025, best paper per Accattoli's page).** The natural machine for a call-by-value calculus with sharing still has a quadratic slowdown, removed with a "slicing" technique ([Springer](https://link.springer.com/chapter/10.1007/978-981-95-3585-9_6); [Accattoli's publication list](https://sites.google.com/site/beniaminoaccattoli/)). Details are in [[Environment Machines#Where It Is Now|Environment Machines]].
- **Space via types (JFP, August 2026).** *Multi Types and Reasonable Space*, the journal version of an ICFP 2022 paper, extracts the Space KAM's space and time from type derivations ([JFP 36](https://jfp.episciences.org/en/articles/17809)). JFP's page lists Gabriele Vanoni as author; Accattoli's publication list gives Accattoli, Dal Lago and Vanoni.
- **Call-by-need theory (LMCS 2026).** Accattoli and Lancelot's *Mirroring Call-by-Need, or Values Acting Silly*, the long version of an FSCD 2024 paper, is listed as a 2026 LMCS article ([Accattoli's publication list](https://sites.google.com/site/beniaminoaccattoli/)). This run did not read the paper itself.
- **Survey.** Accattoli's 2025 habilitation thesis, *Back to the Future of λ: Refreshing the λ-Calculus for the 21st Century* (Institut Polytechnique de Paris), collects the programme ([publication list](https://sites.google.com/site/beniaminoaccattoli/)).
- **Still open:** whether the length of the *sequential* optimal strategy is a reasonable cost model ([slides](https://ifip-wg-rewriting.cs.ru.nl/events/slides/BA.pdf)). The parallel Lévy-optimal strategy is known to be unreasonable.

## ***Trade-offs & Open Problems***

---

*The unitary cost model is simple and honest, but only relative to a sharing implementation and a fixed strategy. Space, laziness variants and parallel strategies are where the questions remain.*

| Choice | Gains | Costs |
|---|---|---|
| Unitary cost (count β-steps) | Matches how programmers reason; enables complexity classes defined by step counts | Only valid for reasonable strategies and with sharing; hides a polynomial factor |
| Size-aware cost (Dal Lago and Martini) | Safe without sharing; size explosion is paid for | Overcharges compared with any real implementation |
| Global environment (MAM) | Simple, distills cleanly | Renaming chains give a quadratic factor unless fixed |
| Local environments as arrays | O(1) lookup | Copying environments costs $O(\lvert t_0\rvert)$ per application |
| Useful sharing | Strong evaluation becomes reasonable | Usefulness is a global check; the output is a shared term, not a plain normal form |
| Heap-based space accounting | Polynomial time | Pointers cost a $\log n$ factor in space |
| Interaction / GoI machines | Often small token state, no environments | Exponentially slower than environment machines on some families; space not a reasonable cost model in general |

Open problems:

- **Sequential optimal reduction.** Is its length reasonable? Asked explicitly in Accattoli's talk ([slides](https://ifip-wg-rewriting.cs.ru.nl/events/slides/BA.pdf)). This matters for optimal evaluators such as interaction-net runtimes ([[Interaction Nets and Optimal Reduction]]).
- **Space for richer strategies.** Reasonable space is established for weak call-by-value and, at logarithmic scale, via the Space KAM; strong and lazy strategies are less settled.
- **Which call-by-need?** Skeletal call-by-need beats ordinary call-by-need exponentially on some terms (FSCD 2025), so "call-by-need" is not one cost model but a family.
- **From machine cost to compiled cost.** Results stop at abstract machines and Turing machines. Closure conversion is now covered (PPDP 2025); other passes such as [[CPS and ANF|CPS conversion]], unboxing and register allocation are not, which is the same gap [[Amortized Resource Analysis]] faces between source-level and target-level costs.
- **Polynomial versus linear.** Invariance allows polynomial overhead. For practical reasoning, the efficient (bilinear) machines are the ones that justify "β-steps times a constant"; not every strategy has one yet.

## ***Resources***

---

*Start with the 2016 LMCS paper for the strong case and the size-explosion example, the WPTE survey for machine overheads, and the POPL 2020 paper for space.*

- [Accattoli and Dal Lago, "(Leftmost-Outermost) Beta Reduction is Invariant, Indeed" (LMCS 2016)](https://arxiv.org/pdf/1601.01233): size explosion, useful sharing, the main theorem, and a related-work history. Conference version: [CSL-LICS 2014](https://arxiv.org/pdf/1405.3311).
- [Accattoli and Dal Lago, "On the Invariance of the Unitary Cost Model for Head Reduction" (2012)](https://arxiv.org/pdf/1202.1641).
- [Accattoli, "The Complexity of Abstract Machines" (WPTE 2016)](https://arxiv.org/pdf/1701.00649): reasonable versus efficient machines, MAM versus KAM.
- [Accattoli, Barenbaum and Mazza, "Distilling Abstract Machines" (ICFP 2014)](https://arxiv.org/pdf/1406.2370): the LSC and bilinear machines for CbN, CbV and CbNeed.
- [Accattoli, "(In)Efficiency and Reasonable Cost Models" (slides)](https://ifip-wg-rewriting.cs.ru.nl/events/slides/BA.pdf): the clearest map of which strategies are reasonable.
- [Dal Lago and Martini, "An Invariant Cost Model for the Lambda Calculus"](https://arxiv.org/pdf/cs/0511045): the size-aware model.
- [Forster, Kunze and Roth, "The Weak Call-by-Value λ-Calculus is Reasonable for Both Time and Space" (POPL 2020)](https://arxiv.org/pdf/1902.07515).
- [Accattoli, Dal Lago and Vanoni, "Reasonable Space for the λ-Calculus, Logarithmically" (LMCS 2024)](https://arxiv.org/abs/2203.00362v6) and ["Multi Types and Reasonable Space" (JFP 2026)](https://jfp.episciences.org/en/articles/17809).
- [Accattoli, Condoluci and Sacerdoti Coen, "Strong Call-by-Value is Reasonable, Implosively"](https://arxiv.org/abs/2102.06928) and [Biernacka, Charatonik and Drab, "Strong Call by Value is Reasonable for Time"](https://arxiv.org/pdf/2102.05985).
- [Accattoli, Dal Lago and Vanoni, "The (In)Efficiency of Interaction" (POPL 2021)](https://popl21.sigplan.org/details/POPL-2021-research-papers/51/The-In-Efficiency-of-Interaction).
- [Blelloch and Greiner, "Parallelism in Sequential Functional Languages" (FPCA 1995)](https://www.cs.cmu.edu/~scandal/papers/fpca-pal.html).
- [Sands, Gustavsson and Moran, "Lambda Calculi and Linear Speedups" (2002)](https://research.chalmers.se/en/publication/178519).
- [Lawall and Mairson, "Optimality and Inefficiency: What Isn't a Cost Model of the λ Calculus?" (ICFP 1996)](https://bibtex.github.io/ICFP-1996-LawallM.html) and [Asperti and Mairson, "Parallel Beta Reduction is not Elementary Recursive" (POPL 1998)](https://researchr.org/publication/AspertiM98).
- [Asperti, "About the Efficient Reduction of Lambda Terms" (2017)](https://arxiv.org/pdf/1701.04240): what family-reduction counts do and do not measure.
- [Accattoli, Magliocca, Peyrot and Sacerdoti Coen, "The Cost of Skeletal Call-By-Need, Smoothly" (FSCD 2025)](https://drops.dagstuhl.de/entities/document/10.4230/LIPIcs.FSCD.2025.5).
- [Accattoli et al., "Closure Conversion, Flat Environments, and the Complexity of Abstract Machines" (PPDP 2025)](https://arxiv.org/pdf/2507.15843) and [Accattoli, Sacerdoti Coen and Wu, "Positive Sharing and Abstract Machines" (APLAS 2025)](https://link.springer.com/chapter/10.1007/978-981-95-3585-9_6).

## ***Related Notes***

---

*The machines whose overheads are measured here, the graph-based alternatives, and the places where step-counting cost models are used.*

- [[Environment Machines]] — The KAM, CEK, ZAM and friends; this note prices them.
- [[Graph Reduction and Combinator Compilation]] — The other way to avoid copying: share subgraphs instead of using environments.
- [[Lazy Evaluation and the STG Machine]] — Call-by-need in practice; why sharing evaluated thunks keeps lazy programs within a constant factor.
- [[Interaction Nets and Optimal Reduction]] — Lévy-optimal reduction, whose step count is not a reasonable cost model.
- [[Geometry of Interaction and Token Machines]] — The IAM and JAM: token-passing machines, their exponential and quadratic overheads, and why IAM space is not reasonable.
- [[Closure Conversion and Defunctionalization]] — Flat versus linked environments, and the PPDP 2025 result that closure conversion keeps complexity unchanged.
- [[Normalization by Evaluation]] — Strong evaluation in type checkers, and the strong call-by-value machine derived from an NbE interpreter.
- [[Proof Assistant Kernels]] — Where strong reduction and size explosion bite in practice.
- [[Amortized Resource Analysis]] — Static bounds stated in a source-level cost model.
- [[Loop Bound Analysis]] — Bounds for imperative programs, the first-order cousin of step counting.
- [[Inlining]] — Value-β is cost-safe; name-β can duplicate work.
- [[CPS and ANF]] — A compilation step whose effect on machine cost is not yet covered by these results.
- [[Operational Semantics]] — Small-step semantics, of which reduction strategies and machines are refinements (planned note).
