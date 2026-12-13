---
tags:
  - compilers
  - foundations
  - static-analysis
  - type-systems
  - resource-analysis
  - cost-analysis
  - amortized-analysis
  - linear-programming
  - complexity-analysis
status: complete
sources:
  - https://par.nsf.gov/servlets/purl/10336771
  - https://www.cs.yale.edu/homes/hoffmann/papers/HAH12Toplas.pdf
  - https://arxiv.org/pdf/1611.00692
  - https://flint.cs.yale.edu/publications/ccrb.html
  - https://www.cs.yale.edu/homes/hoffmann/papers/parallelcost2014.pdf
  - https://arxiv.org/pdf/1711.08847
  - https://arxiv.org/abs/1902.06056
  - https://www.cs.cmu.edu/~janh/projects/02_nomos
  - https://arxiv.org/abs/2002.09519v2
  - https://arxiv.org/abs/2006.16233
  - https://arxiv.org/pdf/2304.13627
  - https://tcs-informatik.uibk.ac.at/publications/cav2021.pdf
  - https://www.uibk.ac.at/en/theoretical-computer-science/research/software/atlas/
  - https://www.chargueraud.org/research/2015/credits/credits_itp15.pdf
  - https://cs.cmu.edu/~longp/publication/hybrid-aara
  - https://csd.cs.cmu.edu/sites/default/files/phd-thesis/CMU-CS-25-122.pdf
  - https://arxiv.org/pdf/2502.19810
  - https://arxiv.org/abs/2509.22982
  - https://arxiv.org/pdf/2601.12943
  - https://arxiv.org/abs/2603.02260
  - https://2026.splashcon.org/details/oopsla-2026/8/Handling-Exceptions-and-Effects-with-Automatic-Resource-Analysis
  - https://arxiv.org/pdf/2608.11833
  - https://arxiv.org/pdf/2611.12925
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Potential Method|The Potential Method]]
    - [[#A Two-List Queue, Checked|A Two-List Queue, Checked]]
    - [[#From Potential to Types|From Potential to Types]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Linear AARA by Hand - Typing append|Linear AARA by Hand - Typing append]]
    - [[#Polynomial Potential and the Binomial Basis|Polynomial Potential and the Binomial Basis]]
    - [[#Multivariate Potential|Multivariate Potential]]
    - [[#Inference Is a Linear Program|Inference Is a Linear Program]]
    - [[#Cost Metrics and Ticks|Cost Metrics and Ticks]]
    - [[#Imperative Code - C4B and Interval Potential|Imperative Code - C4B and Interval Potential]]
    - [[#Parallel, Probabilistic and Concurrent Programs|Parallel, Probabilistic and Concurrent Programs]]
    - [[#Beyond Polynomials - Exponential and Logarithmic Potential|Beyond Polynomials - Exponential and Logarithmic Potential]]
    - [[#Manual Amortization - Time Credits in Separation Logic|Manual Amortization - Time Credits in Separation Logic]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Amortized resource analysis turns Tarjan's potential method into a type system: values carry "credits" in their types, every operation pays from them, and type inference becomes a linear program whose optimal solution is a cost bound with a proof attached.*

- **The idea.** Annotate each data type with how much potential each piece of it holds, such as "1 unit per list element". An operation that consumes data releases its potential to pay for work; one that builds data must set potential aside. If the books balance everywhere, the potential of the input bounds the total cost ([Hoffmann and Jost 2022 survey](https://par.nsf.gov/servlets/purl/10336771)).
- **Why amortized.** Costs are counted against the whole run, not per call, so a function whose individual calls are sometimes expensive (reversing a list inside a queue) still gets a tight linear total. Per-loop [[Loop Bound Analysis|loop bounds]] multiplied out would over-count.
- **Why it automates.** The annotations are unknown rational numbers; the typing rules generate *linear* inequalities between them, and an off-the-shelf LP solver finds the smallest initial potential. With binomial-coefficient potentials this yields polynomial bounds, multivariate when needed ([Hoffmann, Aehlig, Hofmann, TOPLAS 2012](https://www.cs.yale.edu/homes/hoffmann/papers/HAH12Toplas.pdf)).
- **Where it runs.** RAML for OCaml (47 of 51 `list.ml` functions bounded, all asymptotically tight, [Hoffmann, Das, Weng, POPL 2017](https://arxiv.org/pdf/1611.00692)), C4B for C with certificates ([PLDI 2015](https://flint.cs.yale.edu/publications/ccrb.html)), Absynth for expected cost of probabilistic programs, Nomos for gas in smart contracts, ATLAS for logarithmic bounds on splay trees.
- **Late 2026:** exceptions and effect handlers are now in scope (OOPSLA 2026, [Chu, Guo, Hoffmann](https://arxiv.org/abs/2603.02260)), Rust mutable borrows got "prophecy potentials" ([Lian, Wang](https://arxiv.org/pdf/2502.19810)), lower bounds can be verified by ill-typing ([Chen, Wang](https://arxiv.org/pdf/2611.12925)), and hybrid static plus data-driven analyses fill in where pure AARA gives up.

---

## ***The Problem***

---

*You want a symbolic bound on how much time, memory or gas a whole program uses, as a formula in its input sizes, and you want it to be sound and composable across functions.*

The question "how much does this cost?" comes from several places:

| Who asks | Resource | Why soundness matters |
|---|---|---|
| Embedded and real-time systems | Heap cells, stack, time | A program that runs out of memory or misses a deadline is wrong; see [[Worst-Case Execution Time Analysis]] and [[Static Stack Usage Analysis]] |
| Smart-contract platforms | Gas | Running out of gas aborts a transaction and loses the fee; bounds rule out out-of-gas bugs ([Das et al.](https://arxiv.org/abs/1902.06056)) |
| Security | Time as a side channel, algorithmic-complexity attacks | A bound that depends on secret data leaks it |
| Developers and compilers | Steps, allocations | Catching an accidental quadratic before it ships; choosing among implementations |

The obvious approach, bounding each loop or recursion and multiplying ([[Loop Bound Analysis]]), breaks on three kinds of code that are everywhere in practice:

1. **Expensive operations that are rare.** A functional queue reverses its back list only when the front is empty. One `dequeue` can cost $n$, but $n$ operations cost $O(n)$ in total. Multiplying worst cases gives $O(n^2)$.
2. **Size changes threaded through calls.** `quicksort` on the output of `append` costs something quadratic in the *sum* of two lengths. A per-function bound in terms of its own parameters has to be composed with size information about intermediate results.
3. **Relations between inputs.** A function walking a list of lists has cost depending on outer length times the longest inner list, or on the total number of inner elements. A bound in one variable at a time can't say which.

Amortized analysis solves the first by design and, done in types, solves the second and third by tracking potential through data rather than through loop counters.

---

## ***Foundations***

---

*The potential method, a small checked example of it, and the step from "a function on the data structure" to "an annotation in its type".*

### The Potential Method

*Assign each state a non-negative potential; an operation's amortized cost is its real cost plus the change in potential, and the sum of amortized costs bounds the real total.*

Tarjan's 1985 potential method, which AARA is "based on" ([survey](https://par.nsf.gov/servlets/purl/10336771)), picks a function $\Phi$ from data-structure states to non-negative numbers. For operation $i$ taking state $D_{i-1}$ to $D_i$ with real cost $c_i$, define the amortized cost

$$
\hat c_i = c_i + \Phi(D_i) - \Phi(D_{i-1}).
$$

*In plain English: an operation is charged what it really costs, plus whatever it saves up (or minus whatever it spends from savings).* Summing over $n$ operations, the potential terms telescope:

$$
\sum_{i=1}^{n} c_i = \sum_{i=1}^{n} \hat c_i - \Phi(D_n) + \Phi(D_0) \le \sum_{i=1}^{n} \hat c_i + \Phi(D_0).
$$

*In plain English: because final potential can't go below zero, the real total is at most the sum of the amortized charges plus whatever potential you started with.* The art is picking $\Phi$ so that every $\hat c_i$ is small.

### A Two-List Queue, Checked

*The textbook example: a queue built from two lists has O(1) amortized cost with one unit of potential per element in the back list.*

Enqueue pushes onto `back`; dequeue pops from `front`, first reversing `back` into `front` if `front` is empty. Charge one unit per cons cell allocated and let $\Phi = |\mathit{back}|$:

| Operation | Real cost | $\Delta\Phi$ | Amortized cost |
|---|---|---|---|
| `enqueue` | 1 | +1 | 2 |
| `dequeue`, front non-empty | 0 | 0 | 0 |
| `dequeue`, front empty, back has $k$ | $k$ | $-k$ | 0 |

A short Python check (run for this note; it asserts $\hat c_i \ge c_i + \Delta\Phi$ at every step on random sequences):

```text
    10 ops: actual cost     13, amortized budget     18, worst single op 4
  1000 ops: actual cost   1104, amortized budget   1354, worst single op 213
100000 ops: actual cost 132616, amortized budget 133750, worst single op 33177
c=0 rejected at ('deq', 5, 0, 0)
```

A single dequeue cost 33,177, yet the total stayed under twice the number of enqueues. With zero potential per element ($c = 0$) the first reversal breaks the inequality, which is exactly what a type checker would report.

### From Potential to Types

*AARA's move is to make $\Phi$ a sum of per-value contributions read off annotated types, so the analysis never needs a global potential function.*

Instead of $\Phi = |\mathit{back}|$ written by hand, the queue's type says `back : L¹(int)`, "a list of ints holding 1 unit per element", and `front : L⁰(int)`. The potential of a whole environment is the sum of the potentials of the values in it, as determined by their types. The [survey](https://par.nsf.gov/servlets/purl/10336771) gives the judgment

$$
\Gamma \;\vdash^{q}_{q'}\; e : A
$$

*In plain English: with the variables in $\Gamma$ carrying the potential their types say, plus $q$ spare units, $e$ can run to completion and leave $q'$ spare units, in addition to the potential stored in its result of type $A$.* Soundness says: if the judgment holds and $e$ evaluates, its cost is covered by $q$ plus the potential of $\Gamma$, minus $q'$ and what the result keeps.

Two features make this work and make it different from ordinary types:

- **Potential is linear.** A value with potential can't be used twice for free, or its credits would be spent twice. AARA type systems are therefore affine, and using a variable twice requires a *share* rule that splits its annotation ($q = q_1 + q_2$). This is the same discipline as [[Linear and Uniqueness Types]], applied to credits rather than to memory.
- **Annotations are erased.** The types exist only at compile time; "they are never present at runtime" ([survey](https://par.nsf.gov/servlets/purl/10336771)). The derivation is the proof.

---

## ***How We Got Here***

---

*From a characterization of polynomial time, through heap bounds for first-order programs, to polynomial, multivariate and then exotic potentials across languages and cost models.*

```mermaid
timeline
    title Automatic amortized resource analysis
    1985 : Tarjan's potential method for manual amortized analysis
    2003 : Hofmann and Jost, POPL - linear heap-space bounds for first-order functional programs as a type system
    2006-2010 : Object-oriented programs (ESOP 2006), stack and WCET (2009), higher-order types (POPL 2010)
    2010-2012 : Univariate polynomial potential (ESOP 2010), multivariate (POPL 2011, TOPLAS 2012) - RAML
    2015 : C4B - interval potentials for C with certificates (PLDI), parallel work and depth (ESOP)
    2017 : RAML for a large OCaml subset (POPL)
    2018 : Expected cost of probabilistic programs - Absynth (PLDI); resource-aware session types (LICS)
    2020-2021 : Exponential potential (FoSSaCS 2020), liquid resource types (ICFP 2020), logarithmic potential - ATLAS (CAV 2021), Nomos gas bounds (CSF 2021)
    2023-2024 : Regular recursive types (rose trees), Hybrid AARA with Bayesian inference (PLDI 2024)
    2025-2026 : Linear maps for cost-free types, Rust prophecy potentials, effects and handlers (OOPSLA 2026), two-sided lower bounds
```

- **Origins in implicit complexity.** Martin Hofmann's work on characterizing polynomial time with type systems led to compiling first-order programs to `malloc`-free C, and then to the 2003 POPL paper that the [survey](https://par.nsf.gov/servlets/purl/10336771) calls the introduction of AARA "as a type system" for linear heap bounds.
- **More languages, more resources.** Through the 2000s the same idea went to object-oriented programs, stack space, WCET for the Hume embedded language and higher-order functions, all still with *linear* potential.
- **Polynomials.** Jan Hoffmann's thesis work with Hofmann replaced "$q$ per element" with vectors of coefficients over binomial coefficients, first per data structure (univariate) and then over products across data structures (multivariate). That became Resource Aware ML (RAML), and in 2017 it was extended to a large subset of OCaml, evaluated on 411 functions including CompCert code ([Hoffmann, Das, Weng](https://arxiv.org/pdf/1611.00692)).
- **Out of functional land.** C4B (2015) moved potential from data structures to *differences between integer variables*, which is how C loops consume resources, and produced proof certificates checked against a formal cost semantics ([Carbonneaux, Hoffmann, Shao](https://flint.cs.yale.edu/publications/ccrb.html)).
- **New cost models.** Parallel work and depth, expected cost under randomness, message-passing processes, gas in contracts, and logarithmic amortized bounds for self-adjusting trees each required a new rule for how potential is split or combined.

---

## ***How It Works***

---

*Annotate, generate linear constraints from the typing rules, solve. The sections below show a derivation by hand, then the polynomial machinery, then the major extensions.*

### Linear AARA by Hand - Typing append

*Working one derivation shows where the constraints come from and why the bound depends on how the result will be used.*

```ocaml
let rec append xs ys =
  match xs with
  | [] -> ys
  | x :: xs' -> x :: append xs' ys       (* cost metric: 1 unit per cons allocated *)
```

Give the arguments unknown annotations, `xs : L^a(int)`, `ys : L^b(int)`, the result `L^r(int)`, and let the function take $p$ spare units and return $p'$. Walk the rules:

- **Nil branch.** Return `ys` as the result: its per-element potential must cover the result's, so $b \ge r$; no cost, so $p \ge p'$.
- **Cons branch, matching.** Matching `x :: xs'` against `L^a` releases $a$ units (the head's share) and gives `xs' : L^a`. Available spare: $p + a$.
- **Recursive call.** Needs $p$ spare and the same argument types (it's the same function), returns $p'$ and a result `L^r`. Spare after the call: $a + p'$.
- **Cons the head on.** Costs 1 and must store $r$ units for the new cell: $a + p' \ge 1 + r + p'$, so $a \ge 1 + r$.

Minimizing the input potential $p + a\,|xs| + b\,|ys|$ gives:

| How the result is used next | $r$ | Solution | Bound for `append` |
|---|---|---|---|
| Discarded or used for free | 0 | $a = 1, b = 0$ | $|xs|$ |
| Then traversed at 1 unit per element | 1 | $a = 2, b = 1$ | $|xs|$ for `append` plus $|xs| + |ys|$ prepaid for the traversal |

*In plain English: `append` costs one unit per element of its first list; if the caller will later walk the result at one unit per element, `xs` must carry 2 per element and `ys` 1, which is exactly the cost of both calls together.* The second row is the amortized part: `append` doesn't pay for the traversal, it passes the right amount of potential through to whoever does. The bound for a composed program is read off the types of its inputs, without ever computing the size of the intermediate list.

### Polynomial Potential and the Binomial Basis

*Replacing "a units per element" with coefficients over binomial coefficients gives polynomial bounds while keeping every constraint linear.*

A list annotated $(q_1, \dots, q_k)$ holds potential

$$
\Phi(\ell : L^{(q_1,\ldots,q_k)}) = \sum_{i=1}^{k} q_i \binom{n}{i}, \qquad n = |\ell|,\ q_i \ge 0.
$$

*In plain English: $q_1$ per element, $q_2$ per pair of elements, $q_3$ per triple, and so on.* The basis is chosen because of Pascal's rule, which gives a clean *additive shift* when a list is matched ([TOPLAS 2012](https://www.cs.yale.edu/homes/hoffmann/papers/HAH12Toplas.pdf)):

$$
\sum_i q_i \binom{n+1}{i} = \sum_i q_{i+1}\binom{n}{i} + \sum_i q_i\binom{n}{i},
\qquad
\lhd(q_1,\ldots,q_k) = (q_1 + q_2,\ \ldots,\ q_{k-1}+q_k,\ q_k).
$$

*In plain English: when you pop the head off a list, $q_1$ units come free to pay for this step, and the tail keeps the shifted annotation, so potential meant for "pairs" becomes potential for "elements of the tail".* Because the shift is a linear map on the coefficients, the constraints stay linear even though the bound is a polynomial. The paper's sieve of Eratosthenes example gets

```text
eratos : (L(int), (0, 2, 2)) -> (L(int), (0, 0, 0))     -- heap: 2n + 2·C(n,2)
filter : ((int, L(int)), (0, 4, 2)) -> (L(int), (0, 2, 2))
```

which matches the worst-case heap use $2n + 2\binom{n}{2}$ exactly.

### Multivariate Potential

*Univariate potential can't relate two inputs, so bounds like n·m need potential on products of sizes across data structures.*

For two lists of lengths $n$ and $m$, multivariate potential is

$$
\Phi = \sum_{0 \le i + j \le k} q_{(i,j)} \binom{n}{i}\binom{m}{j}.
$$

*In plain English: a coefficient for every combination of "pairs from the first list" and "elements of the second".* The motivating limitation is that univariate "potential is attached to a single data structure and does not take into account relations between different data structures" ([TOPLAS 2012](https://www.cs.yale.edu/homes/hoffmann/papers/HAH12Toplas.pdf)). A `dyad` that builds all pairs costs $2n + 2nm$, which needs the $(1,1)$ coefficient. And `append` followed by a quadratic function works because of the convolution identity

$$
\binom{n+m}{2} = \binom{n}{2} + \binom{m}{2} + nm,
$$

*In plain English: quadratic potential on the appended list can be paid for by quadratic potential on each input plus a cross term.* For nested structures the indices follow the shape: RAML's quicksort over a list of lists gets $11 + 22KN + 13K^2N + 13L + 15N$, with $K^2N$ coming from sorting each inner list ([Hoffmann, Das, Weng](https://arxiv.org/pdf/1611.00692)). In 2023, Grosen, Kahn and Hoffmann generalized the indices to any regular recursive type, covering rose trees, which earlier AARA systems could not bound ([arXiv 2304.13627](https://arxiv.org/pdf/2304.13627)).

### Inference Is a Linear Program

*Build the ordinary type derivation, fill every annotation with a fresh variable, collect the linear side conditions, and minimize.*

The [survey](https://par.nsf.gov/servlets/purl/10336771) describes inference as two steps:

```mermaid
flowchart LR
    A[Program] --> B["Hindley-Milner<br/>type derivation"]
    B --> C["Fresh rational variable<br/>per annotation coefficient"]
    C --> D["Linear constraints from<br/>match, cons, let, share, app"]
    D --> E["LP solver: minimize input potential,<br/>highest degree first"]
    E --> F["Annotated types =<br/>bound + proof"]
```

- **The shape doesn't depend on the numbers.** The derivation is fixed by the ordinary types; only coefficients are unknown. A derived annotated type can therefore be re-checked cheaply without redoing inference.
- **Degree is a parameter.** RAML fixes a maximum degree. The objective can minimize higher-degree coefficients first, as Absynth does, so you get the asymptotically smallest bound before the smallest constants ([Ngo et al.](https://arxiv.org/pdf/1711.08847)).
- **Polymorphism over resources.** A function called in different contexts needs different annotations (`append` with $r = 0$ and $r = 1$ above). RAML solves this with *resource-polymorphic recursion* plus **cost-free** types: a typing of the function where every operation costs zero, which describes how potential is transferred from inputs to outputs. Computing cost-free types was the expensive part of inference until Kahn, Hoffmann, Reps and Grosen (arXiv, Sep 2025) represented a function's whole family of cost-free types as one linear map, which they report as "exponentially more efficient than the state-of-the-art algorithm" where it applies ([arXiv 2509.22982](https://arxiv.org/abs/2509.22982)).
- **Completeness.** Long Pham's 2025 CMU thesis proves AARA complete for polynomial time in a precise sense (published at CSL 2021) and resource analysis undecidable in general ([CMU-CS-25-122](https://csd.cs.cmu.edu/sites/default/files/phd-thesis/CMU-CS-25-122.pdf)).

### Cost Metrics and Ticks

*The analysis is generic in what "cost" means; the metric is a table of constants per operation, or explicit ticks in the code.*

Each typing rule has a cost constant for its construct: allocating a cons cell, evaluating an application, a pattern match. Choose those constants and the same analysis bounds different resources: evaluation steps, heap cells, or user-defined units via an explicit tick. RAML's evaluation covers steps, heap and ticks, and one case study bounds the number of database queries ([Hoffmann, Das, Weng](https://arxiv.org/pdf/1611.00692)). Resources can also come back, as when memory is freed, so the cost semantics records a pair: what had to be available at the peak, and what is left at the end ([survey](https://par.nsf.gov/servlets/purl/10336771)). Typing with $q$ and $q'$ mirrors that pair, which is why heap use that goes down as well as up still gets a tight high-water-mark bound.

### Imperative Code - C4B and Interval Potential

*In C the resources are consumed by integer loop counters, so C4B puts potential on the gap between two variables instead of on a data structure.*

C4B's base functions are $|[x, y]| = \max(0, y - x)$, the size of the interval between two program variables. A loop `for (i = 0; i < n; i++) tick(1);` types with potential $1 \cdot |[i, n]|$: each iteration increments `i`, the interval shrinks by one, and that unit pays the tick. Rules for assignments shift potential between intervals, which lets the analysis compose sequenced loops, calls, and loops whose counters are changed in several places, the cases that defeat per-loop bounds in [[Loop Bound Analysis]]. C4B was evaluated on more than 2,900 lines of cBench and emits certificates checked against a formal cost semantics ([Carbonneaux, Hoffmann, Shao, PLDI 2015](https://flint.cs.yale.edu/publications/ccrb.html)). The same group's work on verified stack bounds for CompCert is covered in [[Static Stack Usage Analysis]].

### Parallel, Probabilistic and Concurrent Programs

*Each new evaluation model needs a new answer to one question: when control splits, how is potential divided?*

| Setting | The split question | Answer | Source |
|---|---|---|---|
| Parallel `let` (work and depth) | Can both branches use all the potential for depth? | No: that double-counts. The paper's `mult4` would get depth $2|ys|$ against a true $3|ys|$. Share the potential and analyze each branch with the other made cost-free | [Hoffmann, Shao, ESOP 2015](https://www.cs.yale.edu/homes/hoffmann/papers/parallelcost2014.pdf) |
| Probabilistic branch | What potential must the branch point hold? | The probability-weighted sum of what each branch needs; sampling is a nested probabilistic branch. Bounds *expected* cost | [Absynth, PLDI 2018](https://arxiv.org/pdf/1711.08847) |
| Message-passing processes | Who pays for a message? | Potential travels with messages in resource-aware session types (LICS 2018) | [Nomos project](https://www.cs.cmu.edu/~janh/projects/02_nomos) |

**Absynth** derives multivariate polynomial bounds on expected cost for imperative integer programs with procedures, recursion and loops, about 5,000 lines of OCaml, using base functions such as $\max(0, n - x)$ seeded by [[Abstract Interpretation]]. On 39 probabilistic programs and randomized algorithms, "All the examples are processed in less than 10 seconds," and bounds are "often not only asymptotically tight but also contain very precise constant factors" ([Ngo, Carbonneaux, Hoffmann](https://arxiv.org/pdf/1711.08847)). The paper warns that replacing a branch by its average effect "would be unsound in general"; the weighted sum is the correct rule.

**Nomos** combines shared session types for protocols, AARA for cost and linear types for assets in a language for digital contracts. Its types give sound gas bounds, ruling out out-of-gas vulnerabilities as well as re-entrancy, with linear-time type checking ([Das, Balzer, Hoffmann, Pfenning, Santurkar, CSF 2021](https://arxiv.org/abs/1902.06056)). The protocol side is the same family as [[Typestate and Session Types]].

### Beyond Polynomials - Exponential and Logarithmic Potential

*Any basis works if matching a constructor shifts it linearly; Stirling numbers give exponential bounds, and logarithms need a different trick.*

- **Exponential.** Kahn and Hoffmann use Stirling numbers of the second kind as the basis, which play "the same role" for exponentials that binomials play for polynomials, keeping inference linear ([FoSSaCS 2020, arXiv 2002.09519](https://arxiv.org/abs/2002.09519v2)).
- **Value-dependent.** Liquid resource types put potential inside [[Dependent and Refinement Types|refinement types]], so bounds can depend on values, not only sizes; users annotate data-type declarations ([Knoth et al., ICFP 2020](https://arxiv.org/abs/2006.16233)).
- **Logarithmic.** Splay trees and pairing heaps are the classic hard cases: their amortized $O(\log n)$ comes from a "sum of logarithms" potential over subtree sizes, which isn't linear in anything. ATLAS uses Schoenmakers-style rank functions plus templates $\log_2(a_1|t_1| + \dots + b)$, linearizes log inequalities with Farkas' lemma and facts like $2 + \log_2 x + \log_2 y \le 2\log_2(x+y)$, and solves with Z3's optimizer. It derives "the optimal amortised cost of splaying of $3/2 \log_2(|t|)$" and improves several published bounds for splay heaps and splay-tree delete ([Leutgeb, Moser, Zuleger, CAV 2021](https://tcs-informatik.uibk.ac.at/publications/cav2021.pdf)). The Innsbruck group has since extended it to expected costs of randomized splay trees and meldable heaps ([ATLAS page](https://www.uibk.ac.at/en/theoretical-computer-science/research/software/atlas/)).

### Manual Amortization - Time Credits in Separation Logic

*When automation can't find the potential, a proof assistant can carry it: time credits make potential a separation-logic resource.*

Charguéraud and Pottier verified union-find with path compression and union by rank in Coq through CFML, extended with time credits: "A time credit is a resource that represents a right to perform one step of computation." Every function call and loop body pays one credit, and the union-find invariant *contains* the credits for its current potential, giving `find` an amortized cost of $\alpha(N) + 2$ ([ITP 2015](https://www.chargueraud.org/research/2015/credits/credits_itp15.pdf)). This is the potential method with the bookkeeping checked rather than inferred. The two meet in Pham's resource-decomposition framework, which lets AARA handle part of a program and Iris time credits the rest ([CMU-CS-25-122](https://csd.cs.cmu.edu/sites/default/files/phd-thesis/CMU-CS-25-122.pdf)). See [[Loop Invariants and Hoare Logic]] for the separation-logic background.

---

## ***Where It Is Now***

---

*As of December 2026, AARA is a mature research technique with growing language coverage, hybrid methods for what it can't prove, and the first verified lower bounds; it is not yet in a production compiler.*

- **Effects and exceptions (OOPSLA 2026).** Chu, Guo and Hoffmann give "the first automatic resource bound analysis that supports non-local control transfer" between exceptions or effects and their handlers, proved sound against a stack-based abstract machine and implemented for Standard ML with polynomial potential; they report little overhead from handler support ([arXiv 2603.02260](https://arxiv.org/abs/2603.02260), presented Oct 5, 2026 at SPLASH in Oakland). This connects AARA to [[Effect Handlers and Delimited Continuations]].
- **Rust (2025).** RaRust gives mutable borrows a type `&mut(τc, τp)` with a *prophecy* potential for the value at the end of the borrow, checking $\tau_p \le \tau_c$ when the borrow ends; it infers linear bounds for 26 benchmark functions in about 0.3 s, without generics, closures or trait objects yet ([Lian, Wang, arXiv 2502.19810](https://arxiv.org/pdf/2502.19810)). The analogy to [[Flow-Sensitive Borrow Checking]] is direct: potential flows where the borrow checker says data flows.
- **Higher-order without affinity (Jan 2026).** Xu and Wang move potential out of ordinary types into type-level potential functions so variables and partial applications can be used more than once; it is a type theory with worked examples, no implementation yet, and the authors conjecture full inference is undecidable ([arXiv 2601.12943](https://arxiv.org/pdf/2601.12943)).
- **Lower bounds (2026).** Two-sided AARA verifies lower bounds by showing that less potential is ill-typed; a prototype verified lower bounds for all 19 benchmarks and upper bounds for 14, pinning three costs exactly ([Chen, Wang, arXiv 2611.12925](https://arxiv.org/pdf/2611.12925)).
- **Hybrid analyses.** Hybrid AARA (PLDI 2024) lets Bayesian inference over measured costs fill in annotations static AARA can't, with statistical soundness ([Pham, Saad, Hoffmann](https://cs.cmu.edu/~longp/publication/hybrid-aara)). COMPAS (SAS 2026) instead uses concolic execution plus a mixed-integer LP to fit bounds that are sound for the explored input sizes; on 46 programs it bounded 10 where RaML failed or timed out, at the cost of only empirical guarantees ([Frontull, Meitinger, Moser, arXiv 2608.11833](https://arxiv.org/pdf/2608.11833)).
- **Scaling inference.** The linear-map representation of cost-free types (2025) targets the main cost of RAML-style inference and extends to exponential bounds ([arXiv 2509.22982](https://arxiv.org/abs/2509.22982)).
- **Not in production compilers.** No mainstream compiler runs AARA. Its consumers are verification and research tools; production cost analysis is still per-loop trip counts ([[Loop Bound Analysis]]) and, for real-time code, [[Worst-Case Execution Time Analysis]].

---

## ***Trade-offs & Open Problems***

---

*AARA's strength is compositional, certified, often tight bounds; its weaknesses are the fixed shape of bounds it can express and the source-level cost model.*

| Strength | Price |
|---|---|
| Compositional: each function's annotated type is a reusable summary | Resource-polymorphic recursion and cost-free types make inference expensive for large programs |
| Inference is LP, so it's fast and finds the *optimal* bound in the chosen class | Only bounds expressible in the basis: polynomials of sizes by default, no `max`, no logs without a different method; [Hoffmann and Shao](https://www.cs.yale.edu/homes/hoffmann/papers/parallelcost2014.pdf) note bitonic sort's depth isn't representable |
| Amortization across calls gives tight totals where per-loop bounds over-count | Bounds are in terms of sizes, not values, unless refinements are added |
| The derivation is a certificate | The cost model is source-level; a compiler that unrolls, inlines or changes allocation changes the real cost. Bridging source and target costs is ongoing work (Muller and Hoffmann's source-target OCaml analysis, listed on the [Nomos project page](https://www.cs.cmu.edu/~janh/projects/02_nomos)); for why source-level step counts are meaningful at all, see [[Cost Models for the Lambda Calculus]] |
| Affine discipline is simple and sound | Programs that duplicate data freely, or rely on sharing and mutation, are hard; Rust borrows and non-affine variants are recent |

Open problems the [survey](https://par.nsf.gov/servlets/purl/10336771) lists: integrating manual and automatic analyses smoothly, automating bounds for object-oriented programs, and accounting for automatic memory management ([[Garbage Collection]] frees memory at times the program doesn't control, so heap potential can't simply be returned at `free`). Others visible in 2026: lower bounds (now starting), effects and handlers (now starting), and making bounds survive optimization, the same "facts lost in the binary" problem that [[Worst-Case Execution Time Analysis]] faces.

---

## ***Resources***

---

*Start with the survey, then the multivariate paper for the machinery, then whichever extension matches your language.*

**Surveys and foundations**
- Hoffmann and Jost, [Two decades of automatic amortized resource analysis](https://par.nsf.gov/servlets/purl/10336771), *Mathematical Structures in Computer Science*, 2022. The history, rules and soundness in one place.
- Hoffmann, Aehlig, Hofmann, [Multivariate Amortized Resource Analysis](https://www.cs.yale.edu/homes/hoffmann/papers/HAH12Toplas.pdf), TOPLAS 2012 (POPL 2011). Binomial basis, shift, multivariate potentials.
- Hoffmann, Das, Weng, [Towards Automatic Resource Bound Analysis for OCaml](https://arxiv.org/pdf/1611.00692), POPL 2017. RAML on real OCaml.

**Extensions**
- Carbonneaux, Hoffmann, Shao, [Compositional Certified Resource Bounds](https://flint.cs.yale.edu/publications/ccrb.html), PLDI 2015 (C4B).
- Hoffmann, Shao, [Automatic Static Cost Analysis for Parallel Programs](https://www.cs.yale.edu/homes/hoffmann/papers/parallelcost2014.pdf), ESOP 2015.
- Ngo, Carbonneaux, Hoffmann, [Bounded Expectations: Resource Analysis for Probabilistic Programs](https://arxiv.org/pdf/1711.08847), PLDI 2018 (Absynth).
- Das, Balzer, Hoffmann, Pfenning, Santurkar, [Resource-Aware Session Types for Digital Contracts](https://arxiv.org/abs/1902.06056), CSF 2021 (Nomos).
- Kahn, Hoffmann, [Exponential Automatic Amortized Resource Analysis](https://arxiv.org/abs/2002.09519v2), FoSSaCS 2020.
- Knoth, Wang, Polikarpova, Hoffmann, [Liquid Resource Types](https://arxiv.org/abs/2006.16233), ICFP 2020.
- Leutgeb, Moser, Zuleger, [ATLAS](https://tcs-informatik.uibk.ac.at/publications/cav2021.pdf), CAV 2021, and the [ATLAS tool page](https://www.uibk.ac.at/en/theoretical-computer-science/research/software/atlas/).
- Grosen, Kahn, Hoffmann, [AARA with Regular Recursive Types](https://arxiv.org/pdf/2304.13627), 2023.
- Charguéraud, Pottier, [Machine-Checked Verification of the Correctness and Amortized Complexity of an Efficient Union-Find Implementation](https://www.chargueraud.org/research/2015/credits/credits_itp15.pdf), ITP 2015.

**2024-2026**
- Pham, Saad, Hoffmann, [Robust Resource Bounds with Static Analysis and Bayesian Inference](https://cs.cmu.edu/~longp/publication/hybrid-aara), PLDI 2024; Pham, [Hybrid Resource-Bound Analyses of Programs](https://csd.cs.cmu.edu/sites/default/files/phd-thesis/CMU-CS-25-122.pdf), CMU thesis 2025.
- Kahn, Hoffmann, Reps, Grosen, [Efficient Cost Bounds with Linear Maps](https://arxiv.org/abs/2509.22982), arXiv 2025.
- Lian, Wang, [Automatic Linear Resource Bound Analysis for Rust via Prophecy Potentials](https://arxiv.org/pdf/2502.19810), arXiv 2025.
- Xu, Wang, [Dependently-Typed AARA](https://arxiv.org/pdf/2601.12943), arXiv 2026.
- Chu, Guo, Hoffmann, [Handling Exceptions and Effects with Automatic Resource Analysis](https://arxiv.org/abs/2603.02260), OOPSLA 2026 ([talk](https://2026.splashcon.org/details/oopsla-2026/8/Handling-Exceptions-and-Effects-with-Automatic-Resource-Analysis)).
- Frontull, Meitinger, Moser, [Inferring Empirical Sound Resource Bounds via Symbolic Execution and Linear Programming](https://arxiv.org/pdf/2608.11833), SAS 2026.
- Chen, Wang, [Two-Sided Amortized Resource Analysis](https://arxiv.org/pdf/2611.12925), 2026.

---

## ***Related Notes***

---

*Where the bounds come from, who uses them, and the type systems AARA borrows from.*

- [[Loop Bound Analysis]]: per-loop counts, ranking functions, KoAT and Loopus; this note is the type-based, amortized alternative.
- [[Worst-Case Execution Time Analysis]] and [[Static Stack Usage Analysis]]: the real-time consumers of sound resource bounds.
- [[Linear and Uniqueness Types]]: the affine discipline that keeps potential from being duplicated.
- [[Dependent and Refinement Types]]: liquid resource types put potential in refinements.
- [[Effect Types]] and [[Effect Handlers and Delimited Continuations]]: cost as an effect, and the 2026 extension to handlers.
- [[Typestate and Session Types]]: resource-aware session types and Nomos.
- [[Flow-Sensitive Borrow Checking]]: the borrow structure RaRust's prophecy potentials follow.
- [[Type Systems and Inference]]: the Hindley-Milner derivation that AARA annotates.
- [[Abstract Interpretation]]: the invariants Absynth and C4B use to pick base functions.
- [[Loop Invariants and Hoare Logic]]: separation logic and time credits for manual amortized proofs.
- [[Garbage Collection]] and [[Region-Based Memory Management]]: heap bounds meet memory reclamation.
- [[Termination Analysis and Ranking Functions]]: a bound implies termination; a ranking function is a one-dimensional potential.
- [[Cost Models for the Lambda Calculus]]: when counting β-steps is a reasonable time measure, the justification for source-level cost models.
