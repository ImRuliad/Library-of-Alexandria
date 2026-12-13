---
tags:
  - compilers
  - frontier
  - lambda-calculus
  - interaction-nets
  - interaction-combinators
  - optimal-reduction
  - sharing-graphs
  - graph-rewriting
  - parallelism
  - gpu
  - hvm
  - bend
status: complete
sources:
  - https://bibtex.github.io/POPL-1990-Lamping.html
  - https://dcreager.net/papers/Lafont1997/
  - https://en.wikipedia.org/wiki/Interaction_nets
  - https://lclem.github.io/bibliographer/articles/10.1145/143165.143172
  - https://arxiv.org/pdf/cs/0407055
  - https://www.cambridge.org/core/services/aop-cambridge-core/content/view/1F2763B0F931680F9B15BDC750BEB343/S0956796800001994a.pdf/bologna_optimal_higherorder_machine.pdf
  - https://mitpressbookstore.mit.edu/book/9780521621120
  - https://arxiv.org/pdf/1701.04240
  - https://link.springer.com/doi/10.1007/3-540-48168-0_16
  - https://rd.springer.com/chapter/10.1007/978-3-540-25979-4_11
  - https://hackage-content.haskell.org/package/graph-rewriting-lambdascope
  - https://arxiv.org/pdf/1609.03644
  - https://arxiv.org/pdf/1701.04691
  - https://arxiv.org/pdf/2010.12988
  - https://arxiv.org/pdf/2505.20314
  - https://raw.githubusercontent.com/HigherOrderCO/HVM/main/paper/HVM2.pdf
  - https://raw.githubusercontent.com/HigherOrderCO/HVM/main/README.md
  - https://raw.githubusercontent.com/HigherOrderCO/HVM3/main/README.md
  - https://raw.githubusercontent.com/HigherOrderCO/HVM4/main/README.md
  - https://raw.githubusercontent.com/HigherOrderCO/HVM4/main/docs/theory/interaction_calculus.md
  - https://raw.githubusercontent.com/bendlang/bend/main/README.md
  - https://raw.githubusercontent.com/bendlang/bend/main/paper/BendRT.pdf
  - https://crates.io/crates/hvm
  - https://crates.io/crates/bend-lang
  - https://github.com/VineLang/vine
  - https://vine-dev.pages.dev/docs/ivy-ivm/ivm
  - https://mlir.llvm.org/OpenMeetings/2025-04-10-Inet-Dialect.pdf
created: 2026-12-13
updated: 2026-12-13
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Interaction Nets|Interaction Nets]]
    - [[#Interaction Combinators|Interaction Combinators]]
    - [[#Lévy Optimality and Redex Families|Lévy Optimality and Redex Families]]
    - [[#Sharing Graphs Fans and Bookkeeping|Sharing Graphs Fans and Bookkeeping]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#From λ-Terms to Nets|From λ-Terms to Nets]]
    - [[#Sharing Inside a Lambda Worked Example|Sharing Inside a Lambda Worked Example]]
    - [[#Labels and the Unsound Case|Labels and the Unsound Case]]
    - [[#Running Nets in Parallel|Running Nets in Parallel]]
    - [[#What Interactions Cost|What Interactions Cost]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Interaction nets are a graph-rewriting model where every rewrite touches exactly two nodes, so rewrites never conflict and can all run at once. The same machinery, used for the λ-calculus, gives "optimal" reduction that never repeats work, even inside function bodies. The catch has always been the bookkeeping that keeps it correct, and whether "fewest steps" means "fastest".*

- **The model.** Lafont's *interaction nets* (POPL 1990) are graphs of *agents*, each with one *principal port*. Only two agents joined by their principal ports (an *active pair*) may rewrite, and each pair has exactly one rule. The result is *strong confluence*: the number of rewrites to normal form does not depend on order, and every active pair can be rewritten in parallel with no synchronization ([Wikipedia](https://en.wikipedia.org/wiki/Interaction_nets); [HVM2 paper](https://raw.githubusercontent.com/HigherOrderCO/HVM/main/paper/HVM2.pdf)).
- **The universal kernel.** Lafont's *interaction combinators* (1997) have "only three symbols and six rules" yet are "a universal model of distributed computation" ([Lafont 1997](https://dcreager.net/papers/Lafont1997/)).
- **Optimal reduction.** Lévy defined which β-redexes are "the same" (a redex *family*); reducing each family once is optimal. Lamping (POPL 1990) gave the first graph algorithm that achieves it, using *fans* to share and *brackets* to keep track of scope ([Asperti 2017](https://arxiv.org/pdf/1701.04240)). Its graphs are interaction nets.
- **Fewest steps is not fastest.** The bookkeeping part (the "oracle") is costly and its overhead is unproven, sharing a single family can cost a non-elementary amount of work ([Asperti and Mairson](https://arxiv.org/pdf/1701.04240)), and the BOHM prototype ran about ten times slower than Caml Light on ordinary code while winning big on sharing-heavy terms ([BOHM, JFP 1996](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/1F2763B0F931680F9B15BDC750BEB343/S0956796800001994a.pdf/bologna_optimal_higherorder_machine.pdf)).
- **HVM2 and Bend 1 on GPUs (2024).** HVM2 drops the oracle and laziness and runs interaction combinators at up to 74 billion interactions per second on an RTX 4090, but some terms "can not be soundly reduced" and single-threaded it is "about 5x slower than GHC" ([HVM2 paper](https://raw.githubusercontent.com/HigherOrderCO/HVM/main/paper/HVM2.pdf)).
- **Late 2026.** HVM4, a lazy optimal evaluator of the *Interaction Calculus*, is pre-launch; Bend 2 ships on BendRT, which "does not execute interaction nets" and trades optimal sharing for near-C sequential speed ([BendRT paper](https://raw.githubusercontent.com/bendlang/bend/main/paper/BendRT.pdf)). Vine, an MLIR dialect prototype and Δ-Nets keep the model alive in research.

## ***The Problem***

---

*Lazy evaluation shares the value of an argument, but not the work inside a function body that is copied. Optimal reduction asks for sharing at every level, and the hard part is copying a function incrementally without mixing up which copy owns which piece.*

[[Lazy Evaluation and the STG Machine|Call-by-need]] evaluates a thunk once and overwrites it with its value. That shares *data*. It does not share work that sits inside a λ when the λ itself is used twice:

```haskell
g x = \y -> (expensive x, y)
f   = g 2
main = print (f 10, f 20)   -- expensive 2 runs twice
```

Each call of `f` instantiates the body again, so `expensive 2` is evaluated twice. GHC's full-laziness pass can float `expensive x` out of the inner λ here (see [[Graph Reduction and Combinator Compilation]]), but that is a compile-time transformation for cases it can see. The general question is: can an evaluator guarantee that no redex is ever reduced twice, including redexes that only appear after a function has been copied?

Lévy answered what "the same redex" means, and that a strategy reducing each such family once uses the minimum number of β-steps ([Asperti 2017](https://arxiv.org/pdf/1701.04240)). Implementing it needs a representation where a function body can be shared by several copies and duplicated lazily, piece by piece, only where the copies differ. Doing that without confusing nested copies is the whole difficulty, and it is why [[Cost Models for the Lambda Calculus|cost-model]] work treats optimal reduction as a special case: its step count is small, but the work hidden in each step is not.

The parallel motive came later. A graph in which every rewrite is local and conflict-free looks like ideal input for thousands of GPU threads, which is the pitch of HVM2 and Bend 1.

## ***Foundations***

---

*Four ideas: the interaction-net rewriting discipline, Lafont's three universal combinators, Lévy's definition of optimality, and Lamping's sharing graphs that implement it.*

### Interaction Nets

- **Agents and ports.** Each agent has a type, an arity $n$, one *principal port* and $n$ *auxiliary ports*. A wire joins exactly two ports ([Wikipedia](https://en.wikipedia.org/wiki/Interaction_nets)).
- **Active pairs and rules.** Rewriting happens only where two principal ports meet. A rule replaces the pair with a net that has the same free wires. There is at most one rule per pair of agent types.
- **Normal form.** A net with no active pairs.
- **Strong confluence (one-step diamond).**

$$
N \to N_1,\; N \to N_2,\; N_1 \neq N_2 \;\Longrightarrow\; \exists N_3:\; N_1 \to N_3 \;\wedge\; N_2 \to N_3
$$

In plain English: two different rewrites available in the same net never interfere, because each agent has one principal port and so belongs to at most one active pair. Every reduction to normal form therefore has the same length, and all active pairs can be rewritten at once. HVM2 states the consequence directly: "the number of reductions is invariant to the order in which interaction rules are applied" ([HVM2 paper](https://raw.githubusercontent.com/HigherOrderCO/HVM/main/paper/HVM2.pdf)).

### Interaction Combinators

Lafont's 1997 system has three agents: a binary *constructor* γ, a binary *duplicator* δ and a nullary *eraser* ε. Three symbols give six unordered pairs, hence six rules ([Lafont 1997](https://dcreager.net/papers/Lafont1997/); [HVM2 paper](https://raw.githubusercontent.com/HigherOrderCO/HVM/main/paper/HVM2.pdf)):

| Active pair | Rule | What happens |
|---|---|---|
| γ ⋈ γ | annihilate | Both agents vanish; their auxiliary wires are joined pairwise |
| δ ⋈ δ | annihilate | Same, for two duplicators |
| ε ⋈ ε | vanish | Both erasers disappear |
| γ ⋈ δ | commute | Each agent is copied past the other: two δ on γ's side, two γ on δ's side, cross-wired |
| γ ⋈ ε | erase | γ disappears; an ε goes to each of its auxiliary wires |
| δ ⋈ ε | erase | Same for δ |

Commutation is where copying happens. A duplicator meeting a constructor copies it one node at a time:

```mermaid
flowchart LR
  subgraph Before
    a1([a]) --- G((γ))
    b1([b]) --- G
    G ===|active pair| D((δ))
    D --- c1([c])
    D --- d1([d])
  end
  subgraph After
    a2([a]) --- D1((δ))
    b2([b]) --- D2((δ))
    D1 --- G1((γ))
    D1 --- G2((γ))
    D2 --- G1
    D2 --- G2
    G1 --- c2([c])
    G2 --- d2([d])
  end
```

Lafont proved these six rules can simulate any interaction system, which is why the HVM2 paper treats them as a target the way Turing machines are a target for sequential computation. Mazza's *symmetric* interaction combinators (2007), whose semantics HVM2 follows, are the variant most implementations use ([HVM2 paper](https://raw.githubusercontent.com/HigherOrderCO/HVM/main/paper/HVM2.pdf)).

### Lévy Optimality and Redex Families

Two redexes are in the same *family* when Lévy's labelled λ-calculus marks them as copies of one ancestor: "Two redexes that are sharable according to Lévy are said to belong to a same family" ([Asperti 2017](https://arxiv.org/pdf/1701.04240)). Reducing a whole family in one step is *family reduction*. It also has the one-step diamond property, so the number of family steps to normal form does not depend on the strategy as long as only needed families are reduced. Ordinary strategies that reduce one redex of a term at a time cannot reach this bound in general, because the copies of a redex only exist after duplication; the Δ-Nets paper cites Lévy's result that no single reduction order is optimal for all λ-terms ([Salvadori 2025](https://arxiv.org/pdf/2505.20314)).

### Sharing Graphs Fans and Bookkeeping

Lamping's graphs represent λ, application and sharing as nodes. A *fan* (a duplicator) marks a subgraph used in two places; when it reaches a λ or application at that node's principal port, it copies the node and moves on, which is the γ ⋈ δ rule above. Asperti splits the work into three kinds: firing β-redexes, *duplication*, and *bookkeeping* ([Asperti 2017](https://arxiv.org/pdf/1701.04240)).

Bookkeeping answers one question: when two fans meet, are they the two ends of the same sharing (annihilate) or different, nested sharings (commute)? Lamping gives fans integer *levels*, and adds control nodes that change levels as they cross scope boundaries; in BOHM these are *brackets* (raise a level) and *croissants* (lower it) ([BOHM, JFP 1996](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/1F2763B0F931680F9B15BDC750BEB343/S0956796800001994a.pdf/bologna_optimal_higherorder_machine.pdf)). The fans-only part is called the *abstract algorithm*; the control part is the *oracle*. Gonthier, Abadi and Lévy (POPL 1992) related Lamping's reduction to Girard's geometry of interaction: "Lamping's sharing reduction was proved to be a way to compute Girard's execution formula" ([PELCR paper](https://arxiv.org/pdf/cs/0407055); [GAL 1992 entry](https://lclem.github.io/bibliographer/articles/10.1145/143165.143172)).

## ***How We Got Here***

---

*A theoretical optimum (1978), two independent 1990 papers that turned out to fit together, a decade of prototypes and complexity results, then a 2020s burst of GPU runtimes and a 2026 retreat from the model in the most visible of them.*

```mermaid
timeline
    title Interaction nets and optimal reduction
    1978 : Lévy defines redex families and optimal reduction
    1990 : Lamping's optimal algorithm (POPL) : Lafont's interaction nets (POPL)
    1992 : Gonthier, Abadi and Lévy link sharing graphs to geometry of interaction
    1996 : BOHM prototype (JFP)
    1997 : Lafont's interaction combinators
    1998 : Asperti and Guerrini's book : Asperti and Mairson, not elementary recursive
    1999-2004 : Closed reduction and Mackie's efficient interaction-net evaluator : Lambdascope
    2016-2018 : Token-passing optimal reduction; "Optimal Reduction without Oracle?"
    2021 : The (In)Efficiency of Interaction (POPL)
    2022 : HVM1 prototype
    2024 : HVM2 and Bend 1 on CUDA
    2025 : Vine, MLIR inet dialect, Δ-Nets
    2026 : HVM4 pre-launch; Bend 2 on BendRT, no interaction nets
```

- **1978, the target.** Lévy's thesis defined families and optimality, decades before anyone could implement it ([Asperti 2017](https://arxiv.org/pdf/1701.04240)).
- **1990, two papers.** Lamping's "An Algorithm for Optimal λ Calculus Reduction" ([POPL 1990, pp. 16–30](https://bibtex.github.io/POPL-1990-Lamping.html)) and Lafont's "Interaction Nets" (POPL 1990). Lamping solved "the sharing and unsharing problem for the first time" ([Asperti 2017](https://arxiv.org/pdf/1701.04240)); sharing graphs were later recognised as interaction nets.
- **1992, the theory.** Gonthier, Abadi and Lévy's "The geometry of optimal lambda reduction" ([POPL 1992](https://lclem.github.io/bibliographer/articles/10.1145/143165.143172)) explained the algorithm through linear logic.
- **1996, the first real test.** BOHM, "a prototype implementation of the core of a functional language based on (a variant of) Lamping's optimal graph reduction technique" in C ([JFP 6(6), 763–810](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/1F2763B0F931680F9B15BDC750BEB343/S0956796800001994a.pdf/bologna_optimal_higherorder_machine.pdf)). Results are in [[#What Interactions Cost|What Interactions Cost]].
- **1997, the universal system.** Lafont's interaction combinators ([Information and Computation 137(1):69–101](https://dcreager.net/papers/Lafont1997/)).
- **1998, the book and the bad news.** Asperti and Guerrini's *The Optimal Implementation of Functional Programming Languages* ([Cambridge Tracts 45](https://mitpressbookstore.mit.edu/book/9780521621120)) is still the reference. Asperti and Mairson showed parallel β-reduction is not elementary recursive (POPL 1998; journal 2001), covered in [[Cost Models for the Lambda Calculus]].
- **1999 to 2004, non-optimal but efficient nets.** Fernández and Mackie's *closed reductions*, "a strategy for a calculus of explicit substitutions" that moves only closed substitutions ([CSL 1999](https://link.springer.com/doi/10.1007/3-540-48168-0_16)), led to Mackie's interaction-net λ-evaluator, "out performing existing interaction net implementations, as well as other approaches" ([RTA 2004](https://rd.springer.com/chapter/10.1007/978-3-540-25979-4_11)). Van Oostrom, van de Looij and Zwitserlood's *Lambdascope* replaced brackets and croissants with a single indexed delimiter (2004; a Haskell implementation, [graph-rewriting-lambdascope 0.5.11](https://hackage-content.haskell.org/package/graph-rewriting-lambdascope), was uploaded March 2024). PELCR ran optimal reduction on MPI clusters at "up to 70/80% of the ideal speedup" ([PELCR](https://arxiv.org/pdf/cs/0407055)).
- **2016 to 2018, oracle-free attempts.** Salikhmetov's token-passing evaluator with read-back inside the net ([arXiv 1609.03644](https://arxiv.org/pdf/1609.03644)) and "Optimal Reduction without Oracle?", which "partially eliminates the need in the oracle" and lists a counterexample ([arXiv 1701.04691](https://arxiv.org/pdf/1701.04691)).
- **2021, the machine view.** Accattoli, Dal Lago and Vanoni showed the [[Geometry of Interaction and Token Machines|geometry-of-interaction machine (IAM)]] can be exponentially slower than environment machines on some families of terms ([POPL 2021, arXiv 2010.12988](https://arxiv.org/pdf/2010.12988)).
- **2022 to 2024, HVM.** HVM1 was "a 2022 prototype"; HVM2 is "simpler, faster and, most importantly, more correct" ([HVM README](https://raw.githubusercontent.com/HigherOrderCO/HVM/main/README.md)). HVM2 dropped HVM1's lazy mode for "ultra-eager" evaluation and introduced Bend as its source language ([HVM2 paper](https://raw.githubusercontent.com/HigherOrderCO/HVM/main/paper/HVM2.pdf)).

## ***How It Works***

---

*Encode a λ-term as a net, watch a duplicator copy a function body one node at a time so inner work is done once, see why same-label fans can be wrongly matched, then see how HVM2 maps all this onto atomic operations on a GPU and what the step counts do and do not tell you.*

### From λ-Terms to Nets

In the standard encoding, both λ and application become γ nodes (the λ's principal port faces its use; an application's principal port faces its function), a variable used twice gets a δ fan, and an unused variable gets an ε. HVM2 writes nets textually: `(a b)` is a CON (γ) node with auxiliary ports `a`, `b`; `{a b}` is a DUP (δ); `*` is ERA (ε); a variable name appears exactly twice and stands for a wire. The paper's example encodes $\lambda s.\lambda z.\, s\,(s\,z)$ ([HVM2 paper §3.1](https://raw.githubusercontent.com/HigherOrderCO/HVM/main/paper/HVM2.pdf)):

```text
@succ = ({(a b) (b R)} (a R))
```

Reading it: the outer `( … (a R))` is the λs node; its first port is `s`, which is a DUP `{ … }` because `s` is used twice. Each copy is an application node, `(a b)` and `(b R)`, wired so the result of the inner application `b` feeds the outer one, and `(a R)` is the λz binding `z = a` with body `R`. Two nodes per λ, one fan per shared variable: the encoding is linear, which is why erasure and duplication are explicit nodes rather than runtime decisions.

HVM2 extends the three combinators with REF (a global definition expanded in one interaction), NUM, OPE and SWI for native integers and branching. Its rule table keeps one rule per pair, so it keeps strong confluence ([HVM2 paper §4](https://raw.githubusercontent.com/HigherOrderCO/HVM/main/paper/HVM2.pdf)).

### Sharing Inside a Lambda Worked Example

HVM4's documentation shows the effect in its *Interaction Calculus* syntax, where `! F &= v; t` duplicates `v` into `F₀` and `F₁`, and `&{a, b}` is a *superposition*, two values in one place, the dual of a duplication ([HVM4 Interaction Calculus doc](https://raw.githubusercontent.com/HigherOrderCO/HVM4/main/docs/theory/interaction_calculus.md)). Abridged trace from that document:

```text
! F &= (λx. λy. ! z &= x; ((z₀ + z₁), y) 2);
(F₀(10), F₁(20))
-------------------------------------------- APP-LAM, DUP-NUM
! F &= λy.((2 + 2), y);
(F₀(10), F₁(20))
-------------------------------------------- DUP-LAM
! B &= ((2 + 2), &{y0, y1});
((λy0.B₀ 10), (λy1.B₁ 20))
-------------------------------------------- APP-LAM (x2), DUP-CTR
! H &= (2 + 2);  ! T &= &{10, 20};
((H₀, T₀), (H₁, T₁))
-------------------------------------------- OP2-NUM (shared!)
((4, 10), (4, 20))
```

The key step is DUP-LAM: duplicating `λy.body` produces two λs whose bound variables are fed by one superposition `&{y0, y1}`, and the *body* stays shared under a new duplication `B`. The body is then copied lazily, layer by layer, and `(2 + 2)` is reduced once, before the copy reaches it. This is the `expensive 2` case from [[#The Problem|The Problem]] solved by the evaluator rather than by a compiler pass. The document's four core rules are APP-LAM, DUP-SUP, APP-SUP and DUP-LAM, which correspond to the γ ⋈ γ, δ ⋈ δ and γ ⋈ δ interactions ([HVM4 Interaction Calculus doc](https://raw.githubusercontent.com/HigherOrderCO/HVM4/main/docs/theory/interaction_calculus.md)).

### Labels and the Unsound Case

When a DUP meets a SUP, should they annihilate (pair projection) or commute (all combinations)? In HVM4 the answer comes from *labels*: same label annihilates, different labels commute ([HVM4 Interaction Calculus doc](https://raw.githubusercontent.com/HigherOrderCO/HVM4/main/docs/theory/interaction_calculus.md)). Static labels are not enough for the full λ-calculus. HVM2, which has one duplicator type, gives the counterexample ([HVM2 paper §13.1](https://raw.githubusercontent.com/HigherOrderCO/HVM/main/paper/HVM2.pdf)):

$$
C_4 = (\lambda f.\lambda x.\, f\,(f\,x))\;(\lambda f.\lambda x.\, f\,(f\,x))
$$

Church 2 applied to Church 2 "can not be soundly reduced by HVM2". The outer function duplicates its argument `f`, and that argument is itself a λ that duplicates *its* argument. Copying it pushes one fan through the other; the two fans carry the same label, so they annihilate where they should have commuted, and the wires end up connected to the wrong copies. HVM2's rule for source languages is: "A higher-order lambda that clones its variable can not be cloned." Data can still be cloned freely, and loops, recursion and pattern matching work.

The three fixes, as HVM2 lists them:

- **More labels.** Distinct duplicator labels allow "nested copies"; a type system such as Elementary Affine Logic inference can choose them.
- **Lamping's bookkeeping.** Levels and brackets handle the full λ-calculus, at "a constant-time overhead, decreasing performance by about 10x" by HVM2's estimate.
- **Both.** A type checker accepts safe programs and a bookkeeping fallback handles the rest; HVM2 leaves this as future work.

Asperti's survey gives the theory behind the first option: terms typable in elementary linear logic can be reduced on sharing graphs "without the use of brackets" ([Asperti 2017](https://arxiv.org/pdf/1701.04240)). This is the same affine-typing line that [[Linear and Uniqueness Types]] covers.

### Running Nets in Parallel

HVM2's implementation choices, all from the paper ([HVM2 paper §5–§9](https://raw.githubusercontent.com/HigherOrderCO/HVM/main/paper/HVM2.pdf)):

- **Compact nodes.** Main ports are implicit, so a binary node stores only its two auxiliary ports: two 32-bit ports in one 64-bit word, which allows hardware atomics on whole nodes.
- **Lock-free linking.** Rewrites are local, but variables (wires) link distant parts of the graph, so two threads can race on the same wire. HVM2 keeps a substitution map and an atomic linker so threads finish each other's links without locks.
- **A bag of redexes.** Threads pull active pairs from per-thread redex bags; on the GPU, a node buffer and substitution map in shared memory moved one benchmark "from about 13,000 MIPS to 54,000 MIPS by this change alone".
- **Laziness only at REF.** Because evaluation is eager, a recursive function whose recursive call sits in an untaken branch unrolls forever; programs must split such calls into separate global definitions, since "REFs unfold lazily".

| Configuration | Throughput (interactions/s) |
|---|---|
| Apple M3 Max, 1 thread | 400 million |
| Apple M3 Max, 16 threads | 5,200 million |
| NVIDIA RTX 4090, 32,768 threads | 74,000 million |

Source: [HVM2 paper abstract](https://raw.githubusercontent.com/HigherOrderCO/HVM/main/paper/HVM2.pdf). These are interaction rates, not program speedups over a fast sequential baseline; see the next section and the paper's own limits in [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]. Load balancing work over many workers is the same problem treated generally in [[Work Stealing and Dynamic Load Balancing]] and [[GPU-Resident Task Schedulers]].

### What Interactions Cost

- **Steps are not time.** Optimal reduction minimizes family steps, but Asperti and Mairson showed "the cost of *sharing* a single redex cannot be bound by any elementary function"; Asperti, Coppola and Martini (2004) then located that cost in duplication, not bookkeeping. Asperti's conclusion: "the length of family reduction is not a good measure of the intrinsic complexity of terms" ([Asperti 2017](https://arxiv.org/pdf/1701.04240)). See [[Cost Models for the Lambda Calculus]].
- **Bookkeeping overhead is open.** Asperti conjectures that "bookkeeping only adds a polynomial overhead" but notes there is no proof; mishandled brackets "can easily accumulate, resulting in an exponential overhead" ([Asperti 2017](https://arxiv.org/pdf/1701.04240)).
- **Good news in restricted settings.** Bookkeeping-free optimal reduction keeps the expected complexity class for bounded-complexity terms (Baillot, Coppola and Dal Lago 2011), and against a standard graph-rewriting machine "sharing graphs can only improve performances" (Guerrini et al. 2012), both as summarized in [Asperti 2017](https://arxiv.org/pdf/1701.04240).
- **Machines from the same theory can lose badly.** The IAM, a token-passing machine from [[Geometry of Interaction and Token Machines|geometry of interaction]], is exponentially slower than the KAM on the family $t_1 = I,\; t_{n+1} = t_n\,I$, while the JAM variant is at most quadratically slower ([POPL 2021](https://arxiv.org/pdf/2010.12988)). Compare [[Environment Machines]].
- **Measured, 1996.** BOHM against Caml Light: BOHM was slower by "approximately ten times for pure lambda calculus, and even worse (up to 50 times!)" on numeric code without sharing, a slowdown that "looks constant". Where sharing mattered it won outright: mergesort on a 50-element test, 179.80 s for Caml Light versus 3.13 s for BOHM; Tartaglia's triangle row 40, Caml Light "explodes" and BOHM takes 14.73 s ([BOHM, JFP 1996](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/1F2763B0F931680F9B15BDC750BEB343/S0956796800001994a.pdf/bologna_optimal_higherorder_machine.pdf)). Memory, not speed, was the main problem ([Asperti 2017](https://arxiv.org/pdf/1701.04240)).
- **Measured, 2024.** HVM2 single-threaded is "about 5x slower than GHC, and this number can grow to 100x on programs that involve loops and mutable arrays"; λ-encoded data costs "a 2x-5x memory overhead"; 29-bit addresses cap the heap at about 500 million nodes (4 GB) ([HVM2 paper §13](https://raw.githubusercontent.com/HigherOrderCO/HVM/main/paper/HVM2.pdf)).

## ***Where It Is Now***

---

*As of December 2026, the most visible interaction-net project has moved its shipping language off interaction nets, its optimal evaluator is pre-launch, and the model lives on in a handful of research runtimes and papers.*

- **HVM2 and Bend 1 are frozen.** The `hvm` crate's last release is 2.0.22 (August 9, 2024) and `bend-lang`'s is 0.2.38 (February 23, 2025), per crates.io as read December 13, 2026 ([hvm](https://crates.io/crates/hvm); [bend-lang](https://crates.io/crates/bend-lang)). The README says HOC "provides long-term support for all features listed on its PAPER"; CUDA support "currently only works on Nvidia GPUs" ([HVM README](https://raw.githubusercontent.com/HigherOrderCO/HVM/main/README.md)).
- **HVM3 and HVM4: back to lazy and optimal.** HVM3 (Haskell, "Work In Progress") implements the Interaction Calculus, "similar to the Lambda Calculus, but theoretically optimal", with affine λs, global-scoped variables, first-class duplications and superpositions, and says this allows "optimal beta-reduction, allowing some expressions to be evaluated with an exponential speedup" ([HVM3 README](https://raw.githubusercontent.com/HigherOrderCO/HVM3/main/README.md)). HVM4 is a C evaluator built with `clang -O2`; its README reads "you're here before launch. Use at your own risk" ([HVM4 README](https://raw.githubusercontent.com/HigherOrderCO/HVM4/main/README.md)). Its documentation describes "optimal lazy evaluation" with labelled duplications and superpositions ([HVM4 IC doc](https://raw.githubusercontent.com/HigherOrderCO/HVM4/main/docs/theory/interaction_calculus.md)). No published HVM4 benchmarks were found.
- **Bend 2 left interaction nets.** Bend 2 lives at github.com/bendlang/bend and is now pitched as a dependently typed language whose `LAWS.bend` proofs check AI-written code; its README says "Bend 1 programs and HVM do not carry over" ([Bend README](https://raw.githubusercontent.com/bendlang/bend/main/README.md)). The runtime paper says plainly: "Readers of the author's earlier runtimes may expect interaction nets here; there are none." BendRT uses affine ownership from the type checker, compiled deallocation, counted shares, and a 128 × 128 "cube" of task rings with no work stealing; the program must split work evenly. On an Apple M4 Max (pin of 2026-08-31) sequential code runs at 0.8 to 1.5 times hand-written C, 16 threads give 9 to 12 times over one, and the integrated GPU up to 67 times. Its verdict on HVM: "Lost is optimal reduction of shared redexes; gained are native-speed sequential code, flat memory and a cost model a programmer can read" ([BendRT paper](https://raw.githubusercontent.com/bendlang/bend/main/paper/BendRT.pdf)). The paper states it was written by an AI model from the author's design notes and reviewed by the author.
- **Vine.** "An experimental new programming language based on interaction nets" that compiles to Ivy, "a low-level interaction-combinator programming language", run by the IVM ([Vine README](https://github.com/VineLang/vine)). IVM has a parallel mode with worker threads fed active pairs by a dispatch thread, and side effects through *extrinsic* agents such as `IO` ([IVM docs](https://vine-dev.pages.dev/docs/ivy-ivm/ivm)).
- **MLIR.** Martin Coll presented an `inet` dialect at the MLIR Open Design Meeting of April 10, 2025: the three symmetric combinators as ops plus "co-operations" so MLIR's directed rewrite framework can express undirected rules; a prototype with no front end or benchmarks ([slides](https://mlir.llvm.org/OpenMeetings/2025-04-10-Inet-Dialect.pdf)). See [[Intermediate Representations]] for MLIR dialects generally.
- **Δ-Nets (2025).** Salvadori proposes replacing delimiters with level-carrying *replicators*, covering λL, λA, λI and λK fragments, and claims leftmost-outermost order is optimal for the latter three and constant memory on $(\lambda x.xx)(\lambda y.yy)$ ([arXiv 2505.20314](https://arxiv.org/pdf/2505.20314)). The paper reports no benchmarks and its claims were not independently checked in this run.

## ***Trade-offs & Open Problems***

---

*Every design here trades among three goods: optimal sharing, a cheap and predictable per-step cost, and correctness on the whole λ-calculus. HVM2 took parallelism and speed per step and gave up full correctness; BendRT took predictable cost and gave up optimality.*

| Design | Optimal sharing | Full λ-calculus | Lazy | Parallel | Main cost |
|---|---|---|---|---|---|
| Lamping / BOHM / Lambdascope | Yes | Yes (with oracle) | Yes | Not by design | Bookkeeping, memory |
| Closed reduction nets (Mackie) | No | Yes | Strategy-dependent | Possible | Some work repeated |
| HVM2 | Yes, within the safe fragment | No (one duplicator label) | No (REF only) | Yes, GPU | Unsound terms; 5× behind GHC single-thread |
| HVM4 (pre-launch) | Yes, per its docs | Not stated | Yes | Not stated | Unmeasured |
| BendRT (Bend 2) | No | Typed affine language | Task-level | Yes, GPU | Program must balance its forks |

- **Bookkeeping.** Correctness on all terms needs an oracle whose cost is either unknown (polynomial conjectured) or estimated at about 10× ([Asperti 2017](https://arxiv.org/pdf/1701.04240); [HVM2](https://raw.githubusercontent.com/HigherOrderCO/HVM/main/paper/HVM2.pdf)). Typing to avoid it restricts programs.
- **Eager vs lazy.** Eager reduction finds all parallelism but evaluates unneeded branches and diverges on infinite structures. A lazy mode needs uplinks so threads reduce only redexes reachable from the root, which HVM2 says would make the GPU scheduler "way more complex" ([HVM2 §13.2](https://raw.githubusercontent.com/HigherOrderCO/HVM/main/paper/HVM2.pdf)). Combining laziness and massive parallelism is also flagged as open in [[Graph Reduction and Combinator Compilation]] and [[Environment Machines]].
- **Interactions are small.** Every list cell, number operation and copy is several node allocations and atomic links. Sequential, allocation-free loops lose: "a single-core C program that adds numbers from 0 to a few billions will easily outperform an HVM2 one that uses thousands of threads" ([HVM2 §13.3](https://raw.githubusercontent.com/HigherOrderCO/HVM/main/paper/HVM2.pdf)).
- **Is sequential optimal reduction reasonable?** Whether its length is a reasonable cost model remains open ([[Cost Models for the Lambda Calculus]]); the 2021 machine results show that theory-derived machines can hide exponential overheads.
- **Read-back.** Getting a λ-term back out of a net is itself a nontrivial procedure; Salikhmetov's 2016 read-back "without leaving the formalism" is a conjecture without formal proof ([arXiv 1609.03644](https://arxiv.org/pdf/1609.03644)).
- **Does optimal sharing pay off?** HVM3 claims an exponential speedup on "some expressions" and HVM4 documents optimal lazy evaluation, but no published HVM3 or HVM4 measurements on ordinary programs were found in this run.

## ***Resources***

---

*Start with Asperti's survey for the theory and its honest scorecard, the HVM2 paper for the modern implementation, and the BendRT paper for why its authors moved on.*

- [Lamping, "An Algorithm for Optimal λ Calculus Reduction" (POPL 1990)](https://bibtex.github.io/POPL-1990-Lamping.html).
- [Lafont, "Interaction Combinators" (Information and Computation, 1997)](https://dcreager.net/papers/Lafont1997/) and the [Wikipedia overview of interaction nets](https://en.wikipedia.org/wiki/Interaction_nets).
- [Gonthier, Abadi and Lévy, "The geometry of optimal lambda reduction" (POPL 1992)](https://lclem.github.io/bibliographer/articles/10.1145/143165.143172).
- [Asperti, Giovannetti and Naletto, "The Bologna Optimal Higher-order Machine" (JFP 1996)](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/1F2763B0F931680F9B15BDC750BEB343/S0956796800001994a.pdf/bologna_optimal_higherorder_machine.pdf).
- [Asperti and Guerrini, *The Optimal Implementation of Functional Programming Languages* (1998)](https://mitpressbookstore.mit.edu/book/9780521621120).
- [Asperti, "About the Efficient Reduction of Lambda Terms"](https://arxiv.org/pdf/1701.04240): the best single survey of what optimal reduction does and does not buy.
- [Fernández and Mackie, "Closed Reductions in the λ-Calculus" (CSL 1999)](https://link.springer.com/doi/10.1007/3-540-48168-0_16) and [Mackie, "Efficient λ-Evaluation with Interaction Nets" (RTA 2004)](https://rd.springer.com/chapter/10.1007/978-3-540-25979-4_11).
- [Lambdascope Haskell implementation](https://hackage-content.haskell.org/package/graph-rewriting-lambdascope) and [PELCR, parallel optimal reduction on MPI](https://arxiv.org/pdf/cs/0407055).
- [Salikhmetov, token-passing optimal reduction](https://arxiv.org/pdf/1609.03644) and ["Optimal Reduction without Oracle?"](https://arxiv.org/pdf/1701.04691).
- [Accattoli, Dal Lago and Vanoni, "The (In)Efficiency of Interaction" (POPL 2021)](https://arxiv.org/pdf/2010.12988).
- [Taelin, "HVM2: A Parallel Evaluator for Interaction Combinators"](https://raw.githubusercontent.com/HigherOrderCO/HVM/main/paper/HVM2.pdf) and the [HVM2 README](https://raw.githubusercontent.com/HigherOrderCO/HVM/main/README.md).
- [HVM3 README](https://raw.githubusercontent.com/HigherOrderCO/HVM3/main/README.md), [HVM4 README](https://raw.githubusercontent.com/HigherOrderCO/HVM4/main/README.md) and [HVM4's Interaction Calculus document](https://raw.githubusercontent.com/HigherOrderCO/HVM4/main/docs/theory/interaction_calculus.md).
- [Bend 2 README](https://raw.githubusercontent.com/bendlang/bend/main/README.md) and [BendRT paper](https://raw.githubusercontent.com/bendlang/bend/main/paper/BendRT.pdf).
- [Vine](https://github.com/VineLang/vine) and [IVM docs](https://vine-dev.pages.dev/docs/ivy-ivm/ivm); [MLIR inet dialect slides (April 2025)](https://mlir.llvm.org/OpenMeetings/2025-04-10-Inet-Dialect.pdf); [Δ-Nets (2025)](https://arxiv.org/pdf/2505.20314).

## ***Related Notes***

---

*Where the sharing problem comes from, the other ways of implementing the λ-calculus, and the type and scheduling ideas that decide how practical interaction nets are.*

- [[Graph Reduction and Combinator Compilation]] — The older graph view of functional programs; full laziness as the compile-time answer to sharing inside λs.
- [[Lazy Evaluation and the STG Machine]] — Call-by-need shares thunks but not work in copied function bodies.
- [[Environment Machines]] — The KAM and friends, which interaction-based machines are measured against.
- [[Cost Models for the Lambda Calculus]] — Why family-step counts are not a reasonable cost model, and the (in)efficiency of interaction.
- [[Geometry of Interaction and Token Machines]] — The GoI theory behind Lamping's algorithm, and the token machines (IAM, JAM) that run a net without rewriting it.
- [[Linear and Uniqueness Types]] — Affine typing, which keeps HVM programs in the safe fragment and gives BendRT unique ownership.
- [[Explicit Substitutions and the Linear Substitution Calculus]] — Closed reduction comes from explicit substitutions (planned note).
- [[Intersection and Multi Types]] — Multi types measure the running time of interaction machines (planned note).
- [[Normalization by Evaluation]] — Another route to full normal forms, used in proof checkers.
- [[Intermediate Representations]] — MLIR dialects, including the 2025 inet prototype.
- [[GPU Kernel Compilers]] — Conventional ways of getting functional and array programs onto GPUs.
- [[GPU-Resident Task Schedulers]] — Scheduling irregular work on GPUs, the problem HVM2's redex bags and BendRT's cube solve.
- [[Work Stealing and Dynamic Load Balancing]] — The load-balancing approach BendRT deliberately avoids.
