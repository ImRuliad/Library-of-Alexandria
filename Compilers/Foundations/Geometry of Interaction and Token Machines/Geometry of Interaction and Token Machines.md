---
tags:
  - compilers
  - foundations
  - lambda-calculus
  - geometry-of-interaction
  - linear-logic
  - token-machines
  - abstract-machines
  - game-semantics
  - space-complexity
  - hardware-synthesis
status: complete
sources:
  - https://en.wikipedia.org/wiki/Geometry_of_interaction
  - https://lclem.github.io/bibliographer/articles/10.1016/s0049-237x(08)70271-4
  - https://www.doi.org/10.1007/978-3-642-79361-5_4
  - https://lclem.github.io/bibliographer/articles/10.1145/143165.143172
  - https://bibtex.github.io/POPL-1995-Mackie.html
  - https://spiral.imperial.ac.uk/entities/publication/1c41194f-cfcb-4edf-9e7a-c604cf7602d9
  - https://rd.springer.com/content/pdf/10.1007/3-540-61055-3_37.pdf
  - https://www.pure.ed.ac.uk/ws/files/16874549/Reversible_irreversible_and_optimal_machines.pdf
  - https://lics.siglog.org/1996/DanosHerbelinRegnie-Gamesemanticsandabs.html
  - https://www.site.uottawa.ca/~phil/papers/Hagh.Scott.Cat.GoI.pdf
  - https://research.birmingham.ac.uk/en/publications/geometry-of-synthesis-a-structured-approach-to-vlsi-design/
  - https://www.microsoft.com/en-us/research/wp-content/uploads/2011/09/Compiling-Affine-Recursion-into-Static-Hardware.pdf
  - https://link.springer.com/content/pdf/10.1007/978-3-642-11957-6_12.pdf
  - https://arxiv.org/pdf/1410.4980
  - https://bibtex.github.io/LICS-CSL-2014-HoshinoMH.html
  - https://arxiv.org/pdf/1610.09629
  - https://arxiv.org/pdf/1703.10027
  - https://arxiv.org/pdf/1803.00427
  - https://arxiv.org/pdf/2002.05649
  - https://arxiv.org/pdf/2010.12988
  - https://arxiv.org/pdf/2104.13795
  - https://lics.siglog.org/archive/2021/AccattoliLagoVanoni-TheSpaceofInteracti.html
  - https://lmcs.episciences.org/14823
  - https://arxiv.org/pdf/2207.08795
  - https://ceur-ws.org/Vol-4269/paper77.pdf
created: 2026-12-13
updated: 2026-12-13
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Proofs as Wiring|Proofs as Wiring]]
    - [[#Paths and the Execution Formula|Paths and the Execution Formula]]
    - [[#Tokens, Questions and Answers|Tokens, Questions and Answers]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Interaction Abstract Machine|The Interaction Abstract Machine]]
    - [[#A Token Run by Hand|A Token Run by Hand]]
    - [[#Why Token Passing Can Be Exponentially Slow|Why Token Passing Can Be Exponentially Slow]]
    - [[#The Jumping and Pointer Machines|The Jumping and Pointer Machines]]
    - [[#Space: The Promise and the Catch|Space: The Promise and the Catch]]
    - [[#Compiling Through Interaction|Compiling Through Interaction]]
    - [[#Adding Rewriting Back: The Dynamic GoI Machine|Adding Rewriting Back: The Dynamic GoI Machine]]
    - [[#Side by Side|Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Geometry of interaction (GoI) runs a program without rewriting it: a small token walks over the fixed program text, and the path it takes is the computation. That gives machines with no environment, no heap of closures and no garbage, and a way to compile higher-order code into first-order message-passing code or even circuits. The price is time, sometimes exponentially so.*

- **What it is.** Girard introduced GoI "shortly after his work on linear logic" ([Wikipedia](https://en.wikipedia.org/wiki/Geometry_of_interaction)); the first paper is *Geometry of Interaction 1: Interpretation of System F* ([Logic Colloquium '88, 1989](https://lclem.github.io/bibliographer/articles/10.1016/s0049-237x(08)70271-4)). It reads cut elimination (the logical counterpart of β-reduction) as paths through a proof net, summed up by an *execution formula*.
- **Token machines.** Mackie's *Geometry of Interaction Machine* ([POPL 1995](https://bibtex.github.io/POPL-1995-Mackie.html)) and Danos and Regnier's *Interaction Abstract Machine* (IAM) ([TCS 1999](https://www.pure.ed.ac.uk/ws/files/16874549/Reversible_irreversible_and_optimal_machines.pdf)) turn those paths into a machine: a token with two stacks (a *log* and a *tape*) moves step by step over the term's syntax tree. The code never changes.
- **The good part.** The IAM is reversible and needs "no external garbage collection", unlike the Krivine machine, whose environments are "inflationary" ([Danos and Regnier 1999](https://www.pure.ed.ac.uk/ws/files/16874549/Reversible_irreversible_and_optimal_machines.pdf)). Bounded versions of the same idea compile higher-order programs into static hardware ([Geometry of Synthesis, POPL 2007](https://research.birmingham.ac.uk/en/publications/geometry-of-synthesis-a-structured-approach-to-vlsi-design/)) and into logarithmic-space programs ([IntML, ESOP 2010](https://link.springer.com/content/pdf/10.1007/978-3-642-11957-6_12.pdf)).
- **The bad part.** Because nothing is saved, the IAM recomputes. On the family $t_1 = I,\ t_{n+1} = t_n\,I$ it takes exponential time where the Krivine machine takes linear time; the *jumping* variant (JAM) is at most quadratically slower ([POPL 2021](https://arxiv.org/pdf/2010.12988)). And the long-held conjecture that the IAM's space is a reasonable cost model turned out false ([JFP, ICFP 2022 extended](https://arxiv.org/pdf/2207.08795)).
- **Late 2026:** the theory of *what* these machines cost is close to complete. An MFCS 2026 paper interpolates between the IAM and JAM with a backtracking-depth parameter $k$: every finite $k$ is polynomial, only the unbounded IAM is exponential ([ICTCS/MFCS 2026](https://ceur-ws.org/Vol-4269/paper77.pdf)). No production compiler uses a pure token machine; the ideas live on in hardware synthesis research, space-bounded languages and type-based cost analysis.

---

## ***The Problem***

---

*Every implementation of functions has to remember what each variable stands for. Environment machines and graph reducers remember by storing things, which costs memory and garbage collection. GoI asks what happens if you remember nothing and instead re-find the answer every time.*

Consider `(λx. x + x) (expensive ())`. A conventional implementation has three choices for `x`:

| Approach | What it stores | Cost when `x` is used twice |
|---|---|---|
| Substitution ([[Graph Reduction and Combinator Compilation]]) | A copy or shared pointer to the argument graph | Graph rewriting, sharing, GC |
| Environment ([[Environment Machines]]) | A closure in an environment | Environment allocation, GC; the KAM's space grows with its run |
| Interaction (this note) | Nothing; the code is fixed | Walk back to where `x` was bound and find its argument again, each time |

The third row is strange but has real attractions for a compiler writer:

- **No dynamic memory for bindings.** The state is a token, not a heap. Environment machines use space "linear in their time usage, which is the worst possible use of space" ([The Space of Interaction](https://arxiv.org/pdf/2104.13795)).
- **A fixed, finite circuit.** If the program text never changes, it can be laid out once, in silicon if you like, and the token becomes a signal moving through it ([Geometry of Synthesis IV, ICFP 2011](https://www.microsoft.com/en-us/research/wp-content/uploads/2011/09/Compiling-Affine-Recursion-into-Static-Hardware.pdf)).
- **A semantics-first implementation.** Mackie's thesis motto was to "implement the theory directly, rather than to find a theory that fits the practice" ([The Geometry of Implementation, 1994](https://spiral.imperial.ac.uk/entities/publication/1c41194f-cfcb-4edf-9e7a-c604cf7602d9)).

The problem this note follows is the cost of that bargain: when is re-finding cheap, when is it catastrophic, and what can a compiler take from it.

---

## ***Foundations***

---

*Three ideas carry the whole subject: a program as a wiring diagram (from linear logic), computation as the paths through that diagram, and a token that walks those paths carrying a little state. You do not need the operator algebra to follow the machines.*

### Proofs as Wiring

In linear logic, "proofs can be viewed as networks", unlike the tree shape of sequent-calculus proofs ([Wikipedia](https://en.wikipedia.org/wiki/Geometry_of_interaction)). A λ-term translates into such a *proof net*: an application becomes a node joining function and argument, a λ becomes a node joining its binder to its body, and the *exponential* boxes mark the parts that may be used more than once (the `!` of linear logic, exactly the parts that [[Linear and Uniqueness Types]] keep track of). Mackie's thesis does this translation in its third chapter, from λ-calculus into linear-logic proof structures ([thesis summary](https://spiral.imperial.ac.uk/entities/publication/1c41194f-cfcb-4edf-9e7a-c604cf7602d9)).

Normalizing a proof (cut elimination) corresponds to running the program (β-reduction). Ordinary implementations rewrite the net, which is what [[Interaction Nets and Optimal Reduction]] does. GoI does not rewrite it.

### Paths and the Execution Formula

Girard used "trips" through a net to tell real proof nets from arbitrary graphs, then read a trip as an operator on the proof and gave an "execution formula" that "encodes cut elimination at the level of operators" ([Wikipedia](https://en.wikipedia.org/wiki/Geometry_of_interaction)). In categorical form, a proof is a morphism $\pi$ and the cuts are a wiring $\sigma$; the result is a *trace* (a feedback loop) ([Haghverdi and Scott, TCS 2006](https://www.site.uottawa.ca/~phil/papers/Hagh.Scott.Cat.GoI.pdf)):

$$
\mathrm{EX}(\pi,\sigma) \;=\; \mathrm{Tr}\big((1 \otimes \sigma)\,\pi\big) \;=\; \pi_{11} + \sum_{n \ge 0} \pi_{12}\,(\pi_{22})^{n}\,\pi_{21}
$$

In plain English: to get from an outside port to an outside port, either go straight there ($\pi_{11}$), or enter the inside ($\pi_{21}$), bounce around the internal cuts any number of times ($\pi_{22}^n$), and leave ($\pi_{12}$). The result of the program is the sum of all paths that start and end outside; the internal bouncing is the computation. Joyal, Street and Verity's *Int construction*, a "free compact closure" of a traced monoidal category, builds exactly this kind of model, and its composition "is closely related to Girard's Execution Formula" ([Haghverdi and Scott](https://www.site.uottawa.ca/~phil/papers/Hagh.Scott.Cat.GoI.pdf)). Abramsky introduced a general GoI construction equivalent to Int, completed in later work with Haghverdi and Scott (same source).

### Tokens, Questions and Answers

A path can be followed one edge at a time by a *token*. The token has to carry enough state to choose the right edge at each fork, for example which copy of a duplicated argument it is in. That state is the token's stacks. The same picture appears in game semantics: a run of the machine is a dialogue of questions ("what is your value?") and answers. Danos, Herbelin and Regnier showed that Abramsky-Jagadeesan-Malacaria (AJM) games correspond to Girard's interaction abstract machine, while Hyland-Ong games correspond to the Krivine machine, and embedded the former in the latter ([LICS 1996](https://lics.siglog.org/1996/DanosHerbelinRegnie-Gamesemanticsandabs.html)).

```mermaid
sequenceDiagram
    participant C as Context
    participant F as Function body
    participant A as Argument
    C->>F: question: what is your result?
    F->>A: question: what is your value?
    A-->>F: answer: v
    F-->>C: answer: f(v)
```

That dialogue is all a token machine does. Who stores `v` between the two answers is the whole cost question: a token machine stores nothing more than the stacks it is carrying.

---

## ***How We Got Here***

---

*GoI started as pure proof theory in 1988 to 1989, became an explanation of optimal reduction in 1992, an implementation technique in 1994 to 1999, a hardware and space-bounded compilation method in 2007 to 2014, and finally, from 2020, a subject of exact cost analysis.*

```mermaid
timeline
    title Geometry of interaction, from logic to cost models
    1989 : Girard, GoI 1 (Logic Colloquium '88)
    1992 : Gonthier, Abadi and Lévy explain Lamping's optimal reduction through GoI
    1994 : Mackie's thesis, The Geometry of Implementation
    1995 : Mackie's GoI Machine (POPL)
    1996 : Danos, Herbelin and Regnier link AJM games to the IAM
    1999 : Danos and Regnier, IAM, JAM, PAM and KAM compared (TCS)
    2007 : Ghica, Geometry of Synthesis (POPL)
    2010 : Dal Lago and Schöpp, IntML captures LOGSPACE (ESOP)
    2011 : Geometry of Synthesis IV, affine recursion in hardware (ICFP)
    2014 : Memoryful GoI for effects; Schöpp links GoI to CPS plus defunctionalization
    2017 : Dynamic GoI Machine, token-guided rewriting
    2020 : IAM correctness on plain λ-terms
    2021 : The (In)Efficiency of Interaction (POPL); The Space of Interaction (LICS)
    2022 : Multi types and reasonable space (ICFP): IAM space is not reasonable
    2026 : Parametric jumping machine (MFCS)
```

- **1989, the logic.** Girard's *Geometry of Interaction 1: Interpretation of System F* ([Logic Colloquium '88, Elsevier 1989, pp. 221-260](https://lclem.github.io/bibliographer/articles/10.1016/s0049-237x(08)70271-4)); later versions used flows (GoI III, 1995) and von Neumann algebras (GoI V, 2011) ([Wikipedia](https://en.wikipedia.org/wiki/Geometry_of_interaction)). An overview, *On Geometry of Interaction*, appeared in 1995 ([Springer](https://www.doi.org/10.1007/978-3-642-79361-5_4)).
- **1992, optimal reduction.** Gonthier, Abadi and Lévy showed that Lamping's sharing graphs compute Girard's execution formula ([POPL 1992](https://lclem.github.io/bibliographer/articles/10.1145/143165.143172)), one of GoI's "first significant applications" ([Wikipedia](https://en.wikipedia.org/wiki/Geometry_of_interaction)). See [[Interaction Nets and Optimal Reduction]].
- **1994 to 1995, implementation.** Mackie's PhD (Imperial, advisor Samson Abramsky) built interaction-net and "data-flow" implementations, including "a GoI coding in assembly language on a von Neumann architecture" ([thesis record](https://spiral.imperial.ac.uk/entities/publication/1c41194f-cfcb-4edf-9e7a-c604cf7602d9)). His *Geometry of Interaction Machine* followed at POPL 1995, pp. 198-208 ([DBLP-style record](https://bibtex.github.io/POPL-1995-Mackie.html)). Jensen and Mackie then used the machine as a basis for program analysis: since it is a transition system, abstract interpretation applies, giving strictness, closure and usage analyses for a PCF-like language ([Flow Analysis in the Geometry of Interaction](https://rd.springer.com/content/pdf/10.1007/3-540-61055-3_37.pdf)). Its state there is three stacks: multiplicative, exponential and data.
- **1996 to 1999, the machine zoo.** Danos and Regnier compared the IAM (reversible, GoI-based), the KAM, a pointer machine (PAM) and a jumping machine (JAM), all for head linear reduction, and suggested that adding memoization to the JAM would give a Lévy-optimal machine, leaving its efficiency open ([TCS 227, 1999](https://www.pure.ed.ac.uk/ws/files/16874549/Reversible_irreversible_and_optimal_machines.pdf)).
- **2007 to 2011, hardware.** Ghica's *Geometry of Synthesis* (see [[High-Level Synthesis from Functional Languages]] for the other routes to hardware) compiled a higher-order language with imperative features, typed by Reynolds's Syntactic Control of Interference, directly into digital circuits ([POPL 2007](https://research.birmingham.ac.uk/en/publications/geometry-of-synthesis-a-structured-approach-to-vlsi-design/)). Part IV, with Alex Smith and Satnam Singh, added affine recursion ([ICFP 2011](https://www.microsoft.com/en-us/research/wp-content/uploads/2011/09/Compiling-Affine-Recursion-into-Static-Hardware.pdf)).
- **2010 to 2014, space and effects.** IntML, a language whose type system "captures LOGSPACE" ([Dal Lago and Schöpp, ESOP 2010](https://link.springer.com/content/pdf/10.1007/978-3-642-11957-6_12.pdf)). Memoryful GoI added state to the components so that algebraic effects can be modelled ([Hoshino, Muroya and Hasuo, CSL-LICS 2014](https://bibtex.github.io/LICS-CSL-2014-HoshinoMH.html)). Schöpp related interaction semantics to CPS plus defunctionalization ([arXiv 1410.4980](https://arxiv.org/pdf/1410.4980)). Dal Lago, Faggian, Valiron and Yoshimizu built a multi-token GoI model for higher-order quantum programs ([arXiv 1610.09629](https://arxiv.org/pdf/1610.09629)).
- **2017 to 2019, rewriting returns.** Muroya and Ghica's Dynamic GoI Machine interleaves token passing with graph rewriting to avoid repeated token moves ([arXiv 1703.10027](https://arxiv.org/pdf/1703.10027); [arXiv 1803.00427](https://arxiv.org/pdf/1803.00427)).
- **2020 to 2022, cost.** Accattoli, Dal Lago and Vanoni re-proved the IAM correct directly on λ-terms ([The Abstract Machinery of Interaction](https://arxiv.org/pdf/2002.05649)), measured its time ([POPL 2021](https://arxiv.org/pdf/2010.12988)) and space ([LICS 2021](https://arxiv.org/pdf/2104.13795)), and showed its space is not a reasonable cost model ([Multi Types and Reasonable Space](https://arxiv.org/pdf/2207.08795)).

---

## ***How It Works***

---

*The IAM is a pointer into fixed code plus two stacks. Applications push, abstractions pop, variables send the token back to look for their argument. The jumping machine saves where it found things; the IAM finds them again. Compilation schemes built on this replace closures with first-order jumps.*

### The Interaction Abstract Machine

Following the λ-calculus presentation of [The Abstract Machinery of Interaction](https://arxiv.org/pdf/2002.05649), the λIAM evaluates a closed term $t$ under call-by-name, weak head strategy. Its state is:

| Component | What it is | Plain-English role |
|---|---|---|
| Position $(u, C)$ with $C\langle u\rangle = t$ | A subterm and its context | A pointer into code that never changes |
| Direction | Down or up | Searching into a term, or returning out of it |
| Log | A stack of *logged positions* | Breadcrumbs: where the token came from when it left a variable |
| Tape | A stack of $\bullet$ marks and logged positions | The token's question: how many arguments deep it is looking |

The key rules, in words ([arXiv 2002.05649](https://arxiv.org/pdf/2002.05649)):

- **Application, going down:** push $\bullet$ on the tape and move into the function. The argument is not stored anywhere.
- **Abstraction, going down with $\bullet$ on top:** pop it and move into the body. Applications push and abstractions pop, so the machine "searches up to β-redexes" without performing them.
- **Variable:** walk *up* to its binder, then out to the argument of the β-redex that binder belongs to, recording a logged position so the machine can come back.
- **Argument not found in the current context:** backtrack to the logged occurrence and continue the search from there.

Three structural facts make it unusual. Each state has at most one predecessor, so runs can be reversed by flipping the direction (Prop. 4.4 there). The log's length always equals the context level of the current position (Lemma 4.2). And no reachable state blocks (Cor. 7.7). The IAM was proved to implement linear head evaluation by Danos, Herbelin and Regnier through game semantics; Accattoli, Dal Lago and Vanoni's proof is independent of games and uses "a variant of Sands's improvements" ([arXiv 2002.05649](https://arxiv.org/pdf/2002.05649)).

### A Token Run by Hand

A simplified trace of $(\lambda x.\,x)\,(\lambda z.\,z)$, giving positions and tape only (the formal machine also manipulates the log):

```text
step  position              dir   tape   what happens
1     (λx.x)(λz.z)          down  []     application: push •, go to function
2     λx.x                  down  [•]    abstraction meets •: pop, go to body
3     x                     down  []     variable: go up to its binder λx
4     λx.x                  up    [L]    binder found: go out to the redex's argument (L = logged position of x)
5     λz.z                  down  [L]    continue the search in the argument
6     λz.z                  ---          abstraction with no • left: head normal form reached
```

Nothing was substituted and nothing was allocated except the logged position. The answer is a *position*: the machine reports that the result is the subterm $\lambda z.\,z$ of the original code, which is what "the code never changes" buys.

### Why Token Passing Can Be Exponentially Slow

The IAM does not remember what it found. If the argument of a variable is itself a variable whose argument must be found, the token searches again, and searches compose. Accattoli, Dal Lago and Vanoni's example ([POPL 2021](https://arxiv.org/pdf/2010.12988)):

$$
t_1 = I, \qquad t_{n+1} = t_n\, I \qquad (I = \lambda x.\,x)
$$

In plain English: $t_n$ is the identity applied to itself $n-1$ times, left-nested. An environment machine such as the KAM evaluates it in linear time. The IAM takes exponential time, because each level's head variable sends the token back through all the levels below it, and it "backtracks through long sequences of transitions to recover the arguments of substituted variables" (same source). The paper's own summary: "Interacting takes time, and is exhausting."

They also show the cost is predictable. Non-idempotent intersection types (multi types) "are able to precisely reflect the time performances of the interactive abstract machine", with the IAM's cost depending on the size of the types, which are exponential for the $t_n$ family. See [[Intersection and Multi Types]].

### The Jumping and Pointer Machines

The *jumping* abstract machine replaces the backtracking with a single jump to a saved logged position. Its logged positions are global, so logs are shared (only a pointer is duplicated in practice) ([POPL 2021](https://arxiv.org/pdf/2010.12988)). The hierarchy they prove, writing $|\pi_M|$ for the length of machine $M$'s run:

$$
|\pi_{\mathrm{KAM}}| \;\le\; |\pi_{\mathrm{JAM}}| \;=\; O\big(|\pi_{\mathrm{KAM}}|^{2}\cdot|t|\big), \qquad |\pi_{\mathrm{JAM}}| \;\le\; |\pi_{\mathrm{IAM}}|
$$

In plain English: the KAM is never slower than the JAM, the JAM is never slower than the IAM, and the JAM is at most quadratically slower than the KAM (times the code size). Its total cost is $O(n^4 \cdot |t|)$ in the number $n$ of weak head β-steps, so it is *polynomially reasonable*, while the IAM is not. The JAM is strongly bisimilar to the PAM, the pointer machine behind Hyland-Ong games (same source). Danos and Regnier had already shown the JAM, specialized to the λ-calculus, is isomorphic to the KAM under one embedding ([TCS 1999](https://www.pure.ed.ac.uk/ws/files/16874549/Reversible_irreversible_and_optimal_machines.pdf)). The lesson for [[Cost Models for the Lambda Calculus]]: once you save where you found things, you have reinvented an environment machine.

```mermaid
flowchart LR
    IAM["IAM<br/>local, reversible<br/>re-finds arguments"] -->|"save logged positions, jump"| JAM["JAM ≅ PAM<br/>non-local<br/>≤ quadratic vs KAM"]
    JAM -->|"specialize to λ-calculus"| KAM["KAM<br/>environments<br/>linear time"]
    IAM -.->|"exponential gap on t_n"| KAM
```

### Space: The Promise and the Catch

The folklore was that the IAM is "bad for time and good for space", and that its space might be a reasonable space cost model ([The Space of Interaction, LICS 2021](https://arxiv.org/pdf/2104.13795)). Its space is the size of the log plus the tape, maximized over the run, with each logged position costing a pointer into the code. Findings:

- **Exponential time in linear space.** There is a family of terms that "reduces in Closed CbN to normal form in time exponential in i" but needs only space linear in $i$ on the IAM (same source).
- **But not reasonable.** "The IAM performs poorly when evaluating fixed-point operators" (same source), and the authors later used multi-type space bounds for "Mackie's and Danos & Regnier's interaction abstract machine" to show that its use of space, "conjectured to be reasonable", "is in fact unreasonable" ([Multi Types and Reasonable Space, ICFP 2022, extended in JFP](https://arxiv.org/pdf/2207.08795)).
- **The working answer is an environment machine.** The reasonable model that handles logarithmic space is the *Space KAM*, a Krivine-machine variant ([LMCS 2024](https://lmcs.episciences.org/14823)), whose reasonability depends on environment unchaining and eager garbage collection ([JFP version](https://arxiv.org/pdf/2207.08795)). Details in [[Cost Models for the Lambda Calculus]].
- **Space between machines is irregular.** For some terms the IAM uses more space than the JAM, and space comparisons between these machines are "subtler and less uniform" than time ones ([POPL 2021](https://arxiv.org/pdf/2010.12988)).

To measure IAM space exactly, the LICS 2021 paper turns the multisets of multi types into *trees*: tree intersection types measure space the way multiset ones measure time ([arXiv 2104.13795](https://arxiv.org/pdf/2104.13795)).

### Compiling Through Interaction

The compiler-relevant idea is that an interaction model turns a higher-order program into a finite set of first-order *ports* exchanging messages. Schöpp makes this precise: interpreting linear λ-calculus in such a model "can be described as a call-by-name CPS-translation" followed by "a defunctionalization procedure that takes into account control-flow information", and for natural-number programs the interaction code "jumps to the same labels in the same order" as the defunctionalized program ([arXiv 1410.4980](https://arxiv.org/pdf/1410.4980)). A sketch for `inc = λx. 1 + x` in that style (simplified, not Schöpp's exact output):

```text
// Interaction-style first-order code for inc = λx. 1 + x  (sketch)
inc_result_q():        // the context asks inc for its value
    jump x_value_q()   //   inc asks its argument for its value
inc_x_answer(v):       // the argument answers with v
    jump inc_result_a(v + 1)   //   inc answers the context
```

No closure for `inc` exists at run time; the function is two labels, and calling it is a pair of jumps. This is the same target that [[Closure Conversion and Defunctionalization]] and [[CPS and ANF]] reach by other routes, which is why Schöpp calls the interaction interpretation "a new optimisation of defunctionalization for CPS-style code" (same source).

Two compilation schemes push this to an extreme:

- **Hardware (Geometry of Synthesis).** Each type becomes a circuit interface of ports with widths and polarities; control ports carry events, "represented as the value of the port being held high for one clock cycle" ([GoS IV, ICFP 2011](https://www.microsoft.com/en-us/research/wp-content/uploads/2011/09/Compiling-Affine-Recursion-into-Static-Hardware.pdf)). The key step is that the GoI interpretation "can be given a finitary representation, for both internal state and tokens". The type system restricts contraction, which "helps manage how physical circuits are shared" ([GoS, POPL 2007](https://research.birmingham.ac.uk/en/publications/geometry-of-synthesis-a-structured-approach-to-vlsi-design/)). Recursion of known depth is unfolded in space; run-time recursion is unfolded *in time*, with registers replaced by indexed memories and an up-down counter selecting the active instance: "no global stack is used in the implementation", and the fixed-point operator takes an overflow handler. A program was compiled to VHDL and synthesized for an Altera Stratix III FPGA, running Fibonacci at about 137 MHz in about 2% of the device, slower in wall-clock time than a 2.4 GHz CPU (50 s versus 35.5 s); the authors call these results preliminary.
- **Logarithmic space (IntML).** An offline Turing machine (read-only input, write-only output) is itself a two-way dialogue, and the Int construction over partial functions models it. IntML's *working class* is a first-order language over finite types; its *upper class* is a linear type system inspired by Dual Light Affine Logic, compiled to message-passing circuits implemented by working-class terms. Soundness and completeness theorems make it capture exactly LOGSPACE ([ESOP 2010](https://link.springer.com/content/pdf/10.1007/978-3-642-11957-6_12.pdf)).

### Adding Rewriting Back: The Dynamic GoI Machine

Pure token machines "handle duplicated computation by repeating the same moves of a token on the fixed graph", and adapting them to other strategies "can be at the expense of significant time costs" ([Muroya and Ghica, arXiv 1703.10027](https://arxiv.org/pdf/1703.10027)). The Dynamic GoI Machine (DGoIM) lets the token trigger graph rewrites on the parts it visits, so results are cached and shared: "Through graph rewriting, the DGoIM reduces sub-graphs visited by the token, avoiding repeated token actions and improving time efficiency" (same source). Its rewrites-first strategy implements call-by-need and both left-to-right and right-to-left call-by-value, each proved sound and complete, in time $O(|t|\cdot|\mathrm{Eval}|_\beta)$, which makes it *efficient* in Accattoli's taxonomy; the authors also find rewriting has asymptotically better space than a jumping alternative ([arXiv 1803.00427](https://arxiv.org/pdf/1803.00427)). This is GoI meeting [[Graph Reduction and Combinator Compilation]] and [[Lazy Evaluation and the STG Machine]] halfway.

### Side by Side

| Machine | State | Time vs KAM | Space | Reversible | Source |
|---|---|---|---|---|---|
| KAM | Closures, environments, stack | Baseline (linear in β-steps) | Grows with the run; the Space KAM variant is reasonable | No | [[Environment Machines]] |
| IAM | Position, direction, log, tape | Exponentially slower on some families | Often small; not a reasonable cost model | Yes | [POPL 2021](https://arxiv.org/pdf/2010.12988), [JFP](https://arxiv.org/pdf/2207.08795) |
| JAM / PAM | IAM state plus saved jump targets | At most quadratic (times $\lvert t\rvert$) | Sometimes less than the IAM | No | [POPL 2021](https://arxiv.org/pdf/2010.12988) |
| PaJAM($k$) | JAM with backtracking depth $k$ | Polynomial for every finite $k$ | Not covered in the extended abstract | Not stated | [MFCS 2026](https://ceur-ws.org/Vol-4269/paper77.pdf) |
| DGoIM | Token plus a rewritable graph | Efficient: $O(\lvert t\rvert \cdot \beta)$ | Graph grows as results are cached | No | [arXiv 1803.00427](https://arxiv.org/pdf/1803.00427) |
| Geometry of Synthesis | Finite circuit, events on ports | Fixed by the circuit | Static circuit; no global stack | n/a | [ICFP 2011](https://www.microsoft.com/en-us/research/wp-content/uploads/2011/09/Compiling-Affine-Recursion-into-Static-Hardware.pdf) |

---

## ***Where It Is Now***

---

*As of December 2026, the question "what does a token machine cost?" has sharp answers, and the newest work maps the ground between the exponential IAM and the polynomial JAM. GoI-based compilation remains a research technique; this run found no production compiler built on a token machine.*

- **The IAM-to-JAM spectrum (2026).** Catozi, Dal Lago and Vanoni's *On jumps, interactions, and intersection types* (extended abstract at ICTCS 2026, Udine, September 2026; full version at MFCS 2026) defines the Parametric Jumping Abstract Machine, PaJAM($k$): $k = 0$ is the JAM/PAM, unbounded $k$ is the IAM. For every finite $k$ it simulates β-reduction with polynomial overhead; only the unbounded case can be exponential. Step counts are read off multi-type derivations by weighting base-type occurrences up to depth $k$. They argue the JAM/PAM is "much closer to the KAM than to the IAM" ([CEUR Vol-4269](https://ceur-ws.org/Vol-4269/paper77.pdf)).
- **Space, settled negatively for the IAM.** *Multi Types and Reasonable Space* is now a JFP article (DOI 10.46298/jfp.17809, extended from ICFP 2022), restating that the IAM's space is unreasonable and that the Space KAM is reasonable for both time and space ([arXiv 2207.08795](https://arxiv.org/pdf/2207.08795); see [[Cost Models for the Lambda Calculus]] for its date).
- **Logarithmic space via a Krivine machine.** The LMCS 2024 paper (vol. 20, issue 4, published November 20, 2024) is the current reference for a reasonable space model able to "accommodate logarithmic space" ([LMCS](https://lmcs.episciences.org/14823)).
- **Where the ideas live in compilers.** The live influence is indirect: the defunctionalization view ([Schöpp](https://arxiv.org/pdf/1410.4980)), hardware synthesis research from Birmingham (compared with Clash, Bluespec and recursion-to-stack compilers in [[High-Level Synthesis from Functional Languages]]) ([GoS IV](https://www.microsoft.com/en-us/research/wp-content/uploads/2011/09/Compiling-Affine-Recursion-into-Static-Hardware.pdf)), and the interaction-net runtimes in [[Interaction Nets and Optimal Reduction]], which rewrite rather than pass tokens. This run did not find a maintained GoI-based compiler or a 2025-2026 Geometry of Synthesis release; treat that as "not found", not as "does not exist".

---

## ***Trade-offs & Open Problems***

---

*Token machines trade time for state, locality and reversibility. Every known way to get the time back (jumps, memoization, rewriting) gives up some of what made them attractive.*

| Gain | Cost |
|---|---|
| No environments, no closures, no GC for bindings ([Danos and Regnier](https://www.pure.ed.ac.uk/ws/files/16874549/Reversible_irreversible_and_optimal_machines.pdf)) | Recomputation: exponential slowdown on simple families ([POPL 2021](https://arxiv.org/pdf/2010.12988)) |
| Local, reversible steps | Jumps that fix the time make the machine non-local and irreversible ([MFCS 2026](https://ceur-ws.org/Vol-4269/paper77.pdf)) |
| Fixed code, so programs can become fixed circuits ([GoS](https://research.birmingham.ac.uk/en/publications/geometry-of-synthesis-a-structured-approach-to-vlsi-design/)) | Needs affine or bounded types; nested recursion and concurrency inside recursion are restricted ([GoS IV](https://www.microsoft.com/en-us/research/wp-content/uploads/2011/09/Compiling-Affine-Recursion-into-Static-Hardware.pdf)) |
| Small token state on many programs | Not a reasonable space model in general; fixed points hurt ([LICS 2021](https://arxiv.org/pdf/2104.13795), [JFP](https://arxiv.org/pdf/2207.08795)) |
| Implementation follows the semantics, so correctness is clean | Performance needs extra machinery (DGoIM rewriting, jumps) that the semantics did not ask for |

Open questions:

- **Danos and Regnier's memoized JAM.** They suggested memoization would make the JAM Lévy-optimal and left its efficiency open ([TCS 1999](https://www.pure.ed.ac.uk/ws/files/16874549/Reversible_irreversible_and_optimal_machines.pdf)); the POPL 2021 time results for optimal reduction ([[Interaction Nets and Optimal Reduction]]) suggest the bookkeeping cost is the crux.
- **A good middle point.** PaJAM($k$) shows polynomial cost for each fixed $k$; which $k$, if any, keeps useful space savings while staying fast is not answered by the extended abstract ([CEUR](https://ceur-ws.org/Vol-4269/paper77.pdf)).
- **Effects and parallelism.** Memoryful GoI and multi-token machines model effects and quantum computation ([CSL-LICS 2014](https://bibtex.github.io/LICS-CSL-2014-HoshinoMH.html); [arXiv 1610.09629](https://arxiv.org/pdf/1610.09629)); their cost has not had the exact treatment the IAM got.
- **Practical hardware compilation.** The GoS IV numbers are preliminary and slower than a CPU per instance; the case rests on fitting many instances on one device (same source).

---

## ***Resources***

---

*Start with The Abstract Machinery of Interaction (2020) for the machine on plain λ-terms, then POPL 2021 for time, then Ghica's POPL 2007 paper and Schöpp's 2014 paper for the compiler angle.*

- [Girard, "Geometry of Interaction 1: Interpretation of System F" (Logic Colloquium '88, 1989)](https://lclem.github.io/bibliographer/articles/10.1016/s0049-237x(08)70271-4) and ["On Geometry of Interaction" (1995)](https://www.doi.org/10.1007/978-3-642-79361-5_4).
- [Wikipedia, Geometry of interaction](https://en.wikipedia.org/wiki/Geometry_of_interaction), a short map of the variants and applications.
- [Gonthier, Abadi and Lévy, "The geometry of optimal lambda reduction" (POPL 1992)](https://lclem.github.io/bibliographer/articles/10.1145/143165.143172).
- [Mackie, "The Geometry of Implementation" (PhD thesis, Imperial, 1994)](https://spiral.imperial.ac.uk/entities/publication/1c41194f-cfcb-4edf-9e7a-c604cf7602d9) and ["The Geometry of Interaction Machine" (POPL 1995)](https://bibtex.github.io/POPL-1995-Mackie.html).
- [Jensen and Mackie, "Flow Analysis in the Geometry of Interaction"](https://rd.springer.com/content/pdf/10.1007/3-540-61055-3_37.pdf).
- [Danos and Regnier, "Reversible, irreversible and optimal λ-machines" (TCS 227, 1999)](https://www.pure.ed.ac.uk/ws/files/16874549/Reversible_irreversible_and_optimal_machines.pdf).
- [Danos, Herbelin and Regnier, "Game semantics and abstract machines" (LICS 1996)](https://lics.siglog.org/1996/DanosHerbelinRegnie-Gamesemanticsandabs.html).
- [Haghverdi and Scott, "A categorical model for the geometry of interaction" (TCS 350, 2006)](https://www.site.uottawa.ca/~phil/papers/Hagh.Scott.Cat.GoI.pdf).
- [Ghica, "Geometry of Synthesis: A structured approach to VLSI design" (POPL 2007)](https://research.birmingham.ac.uk/en/publications/geometry-of-synthesis-a-structured-approach-to-vlsi-design/) and [Ghica, Smith and Singh, "Geometry of Synthesis IV" (ICFP 2011)](https://www.microsoft.com/en-us/research/wp-content/uploads/2011/09/Compiling-Affine-Recursion-into-Static-Hardware.pdf).
- [Dal Lago and Schöpp, "Functional Programming in Sublinear Space" (ESOP 2010)](https://link.springer.com/content/pdf/10.1007/978-3-642-11957-6_12.pdf).
- [Schöpp, "On the Relation of Interaction Semantics to Continuations and Defunctionalization" (arXiv 1410.4980)](https://arxiv.org/pdf/1410.4980).
- [Hoshino, Muroya and Hasuo, "Memoryful geometry of interaction" (CSL-LICS 2014)](https://bibtex.github.io/LICS-CSL-2014-HoshinoMH.html).
- [Dal Lago, Faggian, Valiron and Yoshimizu, "The Geometry of Parallelism" (arXiv 1610.09629)](https://arxiv.org/pdf/1610.09629).
- [Muroya and Ghica, Dynamic GoI Machine (arXiv 1703.10027)](https://arxiv.org/pdf/1703.10027) and [token-guided graph rewriter (arXiv 1803.00427)](https://arxiv.org/pdf/1803.00427).
- [Accattoli, Dal Lago and Vanoni, "The Abstract Machinery of Interaction" (arXiv 2002.05649)](https://arxiv.org/pdf/2002.05649), ["The (In)Efficiency of Interaction" (POPL 2021)](https://arxiv.org/pdf/2010.12988), ["The Space of Interaction" (LICS 2021)](https://arxiv.org/pdf/2104.13795) ([LICS archive entry](https://lics.siglog.org/archive/2021/AccattoliLagoVanoni-TheSpaceofInteracti.html)), ["Reasonable Space for the λ-Calculus, Logarithmically" (LMCS 2024)](https://lmcs.episciences.org/14823) and ["Multi Types and Reasonable Space" (JFP, from ICFP 2022)](https://arxiv.org/pdf/2207.08795).
- [Catozi, Dal Lago and Vanoni, "On jumps, interactions, and intersection types" (ICTCS 2026; MFCS 2026)](https://ceur-ws.org/Vol-4269/paper77.pdf).

---

## ***Related Notes***

---

*The machines GoI is measured against, the rewriting approach it explains, and the compilation steps it turns out to resemble.*

- [[Interaction Nets and Optimal Reduction]] — Rewriting proof nets instead of walking them; GoI explained Lamping's algorithm.
- [[Environment Machines]] — The KAM, which the JAM collapses into and the IAM loses to.
- [[Cost Models for the Lambda Calculus]] — Reasonable time and space, the Space KAM, and where the IAM fits.
- [[Intersection and Multi Types]] — The type systems that measure IAM time and, as trees, IAM space (planned note).
- [[Explicit Substitutions and the Linear Substitution Calculus]] — The calculus Accattoli's machine results are stated in (planned note).
- [[Closure Conversion and Defunctionalization]] — Interaction compilation as flow-directed defunctionalization.
- [[CPS and ANF]] — The call-by-name CPS step in Schöpp's account.
- [[Linear and Uniqueness Types]] — Linear logic's resource discipline, and the affine typing Geometry of Synthesis needs.
- [[Graph Reduction and Combinator Compilation]] — The rewriting side the DGoIM borrows from.
- [[Lazy Evaluation and the STG Machine]] — Call-by-need, one of the DGoIM's strategies.
- [[Abstract Interpretation]] — Jensen and Mackie analyse programs by abstracting the GoI machine.
- [[High-Level Synthesis from Functional Languages]] — Geometry of Synthesis beside Clash, Bluespec, Chisel, C-to-RTL HLS and recursion compiled to stack RAMs.
