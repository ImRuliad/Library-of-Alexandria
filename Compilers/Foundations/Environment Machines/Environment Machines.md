---
tags:
  - compilers
  - foundations
  - abstract-machines
  - environment-machines
  - lambda-calculus
  - secd
  - cek
  - krivine-machine
  - zam
  - cam
  - ocaml
  - functional-correspondence
status: complete
sources:
  - https://jhc.sjtu.edu.cn/~yutingwang/files/fp/landin-1964.pdf
  - https://en.wikipedia.org/wiki/CEK_Machine
  - https://core.ac.uk/download/47120752.pdf
  - https://bibtex.github.io/FPCA-1985-CousineauCM85.html
  - https://www.cambridge.org/core/services/aop-cambridge-core/content/view/B9C0B6276C7F560A638902270459CA58/S0956796800000253a.pdf/categorical_understanding_of_environment_machines.pdf
  - https://xavierleroy.org/publi/ZINC.pdf
  - https://xavierleroy.org/bibrefs/Leroy-ZINC.html
  - https://xavierleroy.org/talks/zam-kazam05.pdf
  - https://www.cambridge.org/core/services/aop-cambridge-core/content/view/A1CF974BD4A92A2A9B47287F55B68DB6/S0956796897002712a.pdf/deriving-a-lazy-abstract-machine.pdf
  - https://www.cs.tufts.edu/~nr/cs257/archive/olivier-danvy/functional-correspondence.pdf
  - https://arxiv.org/abs/0811.3231
  - https://arxiv.org/pdf/2405.12586
  - https://arxiv.org/pdf/1701.00649
  - https://arxiv.org/pdf/2507.15843
  - https://researchportal.ip-paris.fr/en/publications/closure-conversion-flat-environments-and-the-complexity-of-abstra/
  - https://link.springer.com/chapter/10.1007/978-981-95-3585-9_6
  - https://xavierleroy.org/publi/strong-reduction.pdf
  - https://ocaml.org/p/rocq-runtime/9.1.1/src/rocq-runtime.kernel/vmbytecodes.ml.html
  - https://ocaml.org/changelog/2026-06-19-ocaml-550
  - https://ocaml.org/about
  - https://users.cs.northwestern.edu/~robby/pubs/papers/olivierfest2025-ff.pdf
created: 2026-12-12
updated: 2026-12-13
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Closures and Environments|Closures and Environments]]
    - [[#Abstract Machine versus Virtual Machine|Abstract Machine versus Virtual Machine]]
    - [[#Push-Enter and Eval-Apply|Push-Enter and Eval-Apply]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The SECD Machine|The SECD Machine]]
    - [[#The CEK Machine|The CEK Machine]]
    - [[#The Krivine Machine|The Krivine Machine]]
    - [[#The Categorical Abstract Machine|The Categorical Abstract Machine]]
    - [[#The ZINC Abstract Machine|The ZINC Abstract Machine]]
    - [[#Lazy Krivine Machines|Lazy Krivine Machines]]
    - [[#Deriving Machines from Evaluators|Deriving Machines from Evaluators]]
    - [[#Side by Side|Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*An environment machine runs a functional program by carrying a table of variable bindings (the environment) instead of substituting values into the program text. A handful of these machines, SECD, CEK, Krivine's, the CAM and the ZAM, are the ancestors of most bytecode interpreters for functional languages, and they can all be derived mechanically from a plain recursive interpreter.*

- **Substitution is too expensive to do literally.** β-reduction copies the argument into the function body. An environment machine postpones that copy: it pairs code with an environment of bindings, and looks a variable up only when it is reached. The pair is a *closure*, a word Landin coined for the SECD machine ([Landin 1964](https://jhc.sjtu.edu.cn/~yutingwang/files/fp/landin-1964.pdf)).
- **The classic machines differ in strategy and bookkeeping.** SECD (Landin, 1964) and CEK (Felleisen and Friedman, 1986) are call-by-value; Krivine's machine is call-by-name; the CAM (Cousineau, Curien and Mauny, 1985) compiles to categorical combinators; Leroy's ZAM (1990) is "a Krivine's machine with marks specialized to call-by-value only, and extended to handle constants" ([ZINC report](https://xavierleroy.org/publi/ZINC.pdf)).
- **They are not invented, they are derived.** Ager, Biernacki, Danvy and Midtgaard (2003) showed that closure conversion, a [[CPS and ANF|CPS transformation]] and defunctionalization of the continuations turn an ordinary evaluator into the CEK machine (call-by-value) or Krivine's machine (call-by-name) ([BRICS RS-03-13](https://www.cs.tufts.edu/~nr/cs257/archive/olivier-danvy/functional-correspondence.pdf)).
- **Late 2026:** the ZAM still runs every OCaml bytecode program; Leroy describes its successor ZAM2 as the machine "used by the bytecode interpreter of Objective Caml" ([Leroy, 2005 talk](https://xavierleroy.org/talks/zam-kazam05.pdf)), and OCaml 5.5.0 (June 19, 2026) still ships that interpreter. Rocq's `vm_compute` runs a ZAM extended for strong reduction. Research focuses on the *cost* of these machines: a PPDP 2025 paper proves closure conversion leaves their overall complexity unchanged, and an APLAS 2025 paper fixes a quadratic slowdown in a sharing machine.

## ***The Problem***

---

*The λ-calculus defines computation by substitution, which copies terms and is costly to implement directly. Every practical implementation replaces substitution with environments, and has to decide how to represent them, when to evaluate arguments and how to return from a call.*

The textbook rule is β-reduction: $(\lambda x.\,M)\,N \to M[x := N]$, "replace every free $x$ in $M$ by $N$". Done literally, an interpreter must walk $M$, copy it, and rename bound variables to avoid capture, at every single call. Worse, the copy can blow up: a term can grow exponentially under substitution, so counting β-steps no longer measures the work done (see [[Cost Models for the Lambda Calculus]]). Accattoli's survey of machine complexity puts it bluntly: "substitution is the crucial aspect for the complexity of abstract machines" ([Accattoli, WPTE 2016](https://arxiv.org/pdf/1701.00649)).

An environment machine replaces the copy with a promise. Instead of $M[x := N]$, it continues with the pair $(M,\ \{x \mapsto N'\})$, where $N'$ is the value of $N$ (call-by-value) or $N$ together with *its* environment (call-by-name). When the machine later reaches $x$ inside $M$, it looks it up. No term is ever rewritten.

That one move raises four design questions, and the classic machines answer them differently:

| Question | Choices |
|---|---|
| When are arguments evaluated? | Before the call (call-by-value: SECD, CEK, CAM, ZAM); at each use (call-by-name: Krivine); at first use, then shared (call-by-need: lazy Krivine machines, [[Lazy Evaluation and the STG Machine\|STG]]) |
| How is "what to do next" stored? | A control list plus a dump of saved states (SECD); one continuation structure (CEK); a stack of pending arguments (Krivine, ZAM) |
| How is the environment represented? | Name-to-value pairs (SECD); nested pairs reached by `fst`/`snd` (CAM); lists indexed by de Bruijn number (Krivine, ZAM); flat records of only the free variables ([[Closure Conversion and Defunctionalization\|closure conversion]]) |
| How are multi-argument calls handled? | One closure per argument (curried); or push all arguments and let the callee take what it needs (push-enter); or let the caller check the arity (eval-apply) |

The alternative to all of this is to remove variables before running, as Turner's combinator machines did ([[Graph Reduction and Combinator Compilation]]). Turner measured his combinator machine against SECD in 1979. In the long run environment-based designs won: strict ML implementations use them, and GHC's STG machine is built from closures with environments of free variables.

## ***Foundations***

---

*Three ideas carry the subject: a closure pairs code with an environment; an abstract machine is a transition system on states, as opposed to a virtual machine with an instruction set; and a machine either pushes arguments and enters the function or evaluates the function and applies it.*

### Closures and Environments

*An environment maps the variables in scope to their values; a closure is a function's code plus the environment it was created in. Every machine here is built from these two.*

Landin's definition still stands: a λ-expression's value is "a bundle of information called a 'closure,' comprising the λ-expression and the environment relative to which it was evaluated" ([Landin 1964](https://jhc.sjtu.edu.cn/~yutingwang/files/fp/landin-1964.pdf), quoted in [[Closure Conversion and Defunctionalization]]). Two representation choices recur:

- **Named versus indexed.** SECD keeps "a list-structure made up of name/value pairs". Krivine's machine and the ZAM use *de Bruijn indices*: variable `n` means "the n-th enclosing binder", so the environment is a list and lookup is "drop n, take the head". No names, no capture, no renaming.
- **Linked versus flat.** A *linked* environment points at its parent's environment, so building a closure is O(1) but lookup walks a chain, and a closure keeps alive everything its ancestors bound. A *flat* environment copies just the free variables a function needs, so lookup is O(1) and nothing extra is retained, but creating the closure costs work proportional to its free variables. Sestoft's lazy machine shows the space side: his environment-based Mark 2 "introduces a space leak" until environments are *trimmed* to free variables ([Sestoft, JFP 1997](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/A1CF974BD4A92A2A9B47287F55B68DB6/S0956796897002712a.pdf/deriving-a-lazy-abstract-machine.pdf)). Flatt and Findler's 2025 paper on safe-for-space linked environments is a recent take on the same tension ([Olivierfest 2025](https://users.cs.northwestern.edu/~robby/pubs/papers/olivierfest2025-ff.pdf)).

### Abstract Machine versus Virtual Machine

*An abstract machine rewrites states built from source terms; a virtual machine runs compiled instructions. The distinction tells you whether you are looking at a specification or an implementation.*

Danvy's group draws the line crisply: "A virtual machine has an instruction set whereas an abstract machine does not" ([Ager et al. 2003](https://www.cs.tufts.edu/~nr/cs257/archive/olivier-danvy/functional-correspondence.pdf)). CEK and Krivine's machine operate directly on λ-terms, so they are abstract machines in this sense. The CAM and the ZAM have instruction sets (`cur`, `app`; `Grab`, `Apply`), so they are virtual machines, and the 2003 paper derives an abstract machine that sits behind the CAM. In practice the two shade into each other: compile an abstract machine's term-directed transitions into code, and you have a virtual machine. That is exactly how the [[Graph Reduction and Combinator Compilation|G-machine]] related to template instantiation.

### Push-Enter and Eval-Apply

*When a function is called with several arguments, someone has to check that the count matches its arity. Push-enter makes the callee check; eval-apply makes the caller check.*

Leroy's summary ([2005 talk](https://xavierleroy.org/talks/zam-kazam05.pdf)):

| Model | Who checks the arity | Machines |
|---|---|---|
| Push-enter | Callee: the caller pushes all arguments and jumps in; the function takes what it needs (and builds a partial application if too few) | Krivine's machine, ZAM, TIM, STG as published in 1992 |
| Eval-apply | Caller: it evaluates the function, inspects its arity, and calls it with exactly the right number, building a partial application or making a second call otherwise | SECD, CAM, OCaml and GHC native code |

The same talk argues that "eval-apply turns out to be more efficient and easier to implement than push-enter" for optimizing native code, because about 80% of applications target statically known functions and direct calls with arguments in registers beat stack-based conventions; GHC reached the same conclusion (see [[Lazy Evaluation and the STG Machine]]). For a bytecode interpreter, where everything is on a stack anyway, push-enter's lack of arity tests is attractive, which is why the ZAM survives in OCaml's bytecode.

## ***How We Got Here***

---

*Sixty years of machines, each fixing a cost the previous one paid: Landin's general machine, Krivine's minimal one, the CAM's categorical one, Leroy's frugal one, then a decade of showing they all come from the same interpreter.*

```mermaid
timeline
    title Environment machines
    1964 : Landin's SECD machine and the word "closure"
    1972 : Reynolds's definitional interpreters
    1985 : Categorical Abstract Machine (FPCA), basis of the first Caml
         : Krivine's call-by-name machine in use by the mid-1980s (published 2007)
    1986 : Felleisen and Friedman's CEK machine
    1990 : Leroy's ZINC report and the ZAM; Caml Light
    1992 : Asperti relates CAM and Krivine categorically
    1997 : Sestoft derives a lazy Krivine machine from Launchbury's semantics
    2002 : Gregoire and Leroy extend the ZAM for strong reduction in Coq
    2003 : Functional correspondence (Ager, Biernacki, Danvy, Midtgaard)
    2010 : Abstracting Abstract Machines turns CESK into static analyses
    2016 : Complexity of abstract machines (Accattoli)
    2025 : Closure conversion complexity (PPDP); positive sharing machines (APLAS)
```

- **1964, SECD.** Landin gave "applicative expressions" a mechanical evaluation. His machine has four registers, Stack, Environment, Control and Dump, and a `Transform` function that advances one state per step ([Landin 1964](https://jhc.sjtu.edu.cn/~yutingwang/files/fp/landin-1964.pdf)). A lazy variant is the "lazy SECD" that Turner later measured his combinator machine against (see [[Graph Reduction and Combinator Compilation]]).
- **1972, definitional interpreters.** Reynolds showed how to write an interpreter whose continuations and closures are explicit data. The CEK machine "is derived from Reynolds' extended interpreter IV" ([Wikipedia, citing Felleisen and Friedman](https://en.wikipedia.org/wiki/CEK_Machine)).
- **1985, the CAM.** Cousineau, Curien and Mauny presented "The Categorical Abstract Machine" at FPCA 1985 (LNCS 201, pp. 50 to 64) ([entry](https://bibtex.github.io/FPCA-1985-CousineauCM85.html)). It compiles λ-terms into categorical combinators, and the first Caml (1987) was built on it ([ocaml.org](https://ocaml.org/about) dates the first Caml to 1987).
- **Mid-1980s, Krivine's machine.** Krivine says he "introduced" it "more than twenty years ago" when he finally published it in 2007 ([Krivine, HOSC 2007](https://core.ac.uk/download/47120752.pdf)). It is the smallest of the classic machines: three rules, no return addresses.
- **1986, CEK.** Felleisen and Friedman's "Control Operators, the SECD Machine, and the λ-Calculus" ([Wikipedia](https://en.wikipedia.org/wiki/CEK_Machine)) merged SECD's stack and dump into one continuation, which made control operators like `call/cc` a matter of copying one register. Adding a store gives the CESK machine for mutable state.
- **1990, the ZAM.** Leroy found that existing machines did not meet ZINC's goals ("it was necessary to develop a new machine for ZINC") and designed one that avoids building intermediate closures for curried calls ([ZINC, INRIA TR 117, 1990](https://xavierleroy.org/bibrefs/Leroy-ZINC.html)). ZINC became Caml Light (1990), whose bytecode interpreter carried into OCaml ([ocaml.org](https://ocaml.org/about)).
- **1997, lazy Krivine.** Sestoft derived a call-by-need machine from Launchbury's natural semantics in three steps (Mark 1 to Mark 3), ending at a "Four Instruction Machine" related to TIM ([JFP 1997](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/A1CF974BD4A92A2A9B47287F55B68DB6/S0956796897002712a.pdf/deriving-a-lazy-abstract-machine.pdf)).
- **2003 onward, derivation.** Danvy and colleagues showed the machines are *defunctionalized interpreters* and rederived SECD, CEK, Krivine, the CAM and more ([Ager et al.](https://www.cs.tufts.edu/~nr/cs257/archive/olivier-danvy/functional-correspondence.pdf); [Danvy and Millikin, LMCS 2008](https://arxiv.org/abs/0811.3231)). In 2010 Van Horn and Might turned the same machines into static analyses (see [[Control-Flow Analysis for Higher-Order Programs#k-CFA as an Abstract Machine|k-CFA as an abstract machine]]).
- **2010s to now, cost.** Accattoli and coauthors ask how much overhead each machine adds per β-step, which decides whether "number of β-steps" is a fair time measure (see [[Cost Models for the Lambda Calculus]]).

## ***How It Works***

---

*Each machine is a small set of transition rules on a tuple of registers. Read the rules side by side and the differences are a few lines each: where arguments go, when they are evaluated, and how the machine knows where to return.*

Notation: $\langle \ldots \rangle$ is a machine state; $e$ an environment; $e[x \mapsto v]$ extends it; $(M, e)$ is a closure; $c :: s$ pushes $c$ onto $s$.

### The SECD Machine

*Four registers: a Stack of intermediate values, the Environment, the Control list of things still to do, and the Dump, a saved copy of the caller's whole state.*

In modern notation (Landin's own rules are prose over list structures; this follows his `Transform` cases, [Landin 1964](https://jhc.sjtu.edu.cn/~yutingwang/files/fp/landin-1964.pdf)):

| Head of C | Transition |
|---|---|
| empty | Pop the saved state from D, push the result (top of S) onto its stack, continue |
| variable $x$ | Push $e(x)$ onto S |
| $\lambda x.\,M$ | Push the closure $((\lambda x.M), e)$ onto S |
| application $M\,N$ | Replace it by $N$, then $M$, then the marker `ap` |
| `ap` | Pop closure $(\lambda x.M, e')$ and argument $v$; save $(S, e, C)$ on D; start fresh with S empty, environment $e'[x \mapsto v]$, C = $M$ |

The dump is the call stack: each call saves the entire caller state. Danvy and Millikin note the dump "is managed in a callee-save way" and show the separate C and D registers come from a *control delimiter* in the corresponding evaluator; removing it "gives rise to an abstract machine with a single stack component for control", which is essentially CEK ([LMCS 2008](https://arxiv.org/abs/0811.3231); [Ager et al.](https://www.cs.tufts.edu/~nr/cs257/archive/olivier-danvy/functional-correspondence.pdf)). In the evaluator view, SECD evaluates operands right to left.

### The CEK Machine

*Control (the term being evaluated), Environment, and K, a continuation that is a linked list of frames saying what to do with the value. One register replaces SECD's stack and dump.*

Rules for the pure λ-calculus, call-by-value, left to right ([Wikipedia, after Felleisen and Friedman](https://en.wikipedia.org/wiki/CEK_Machine)):

$$
\begin{aligned}
\langle x,\ e,\ k \rangle &\to \langle \lambda y.M,\ e',\ k \rangle && \text{where } e(x) = (\lambda y.M,\ e') \\
\langle M\,N,\ e,\ k \rangle &\to \langle M,\ e,\ \mathsf{ar}(N, e, k) \rangle \\
\langle \lambda x.M,\ e,\ \mathsf{ar}(N, e', k) \rangle &\to \langle N,\ e',\ \mathsf{fn}(\lambda x.M, e, k) \rangle \\
\langle v,\ e,\ \mathsf{fn}(\lambda x.M, e', k) \rangle &\to \langle M,\ e'[x \mapsto (v, e)],\ k \rangle
\end{aligned}
$$

In words: to evaluate an application, remember the argument (`ar` frame) and evaluate the function; once the function is a λ, swap to evaluating the argument and remember the function (`fn` frame); once the argument is a value, enter the body with the parameter bound. `ar` and `fn` frames are exactly the two "holes" of a call-by-value evaluation context $E ::= [\,] \mid E\,N \mid V\,E$.

A worked trace for $(\lambda x.\,x)\ (\lambda y.\,y)$ (hand-written):

```text
⟨ (λx.x)(λy.y),  {},           halt ⟩
→ ⟨ λx.x,         {},           ar(λy.y, {}, halt) ⟩
→ ⟨ λy.y,         {},           fn(λx.x, {}, halt) ⟩
→ ⟨ x,            {x ↦ (λy.y, {})}, halt ⟩
→ ⟨ λy.y,         {},           halt ⟩          -- value with empty continuation: done
```

Because K is first-class data, `call/cc` is "copy K into a value" and invoking a continuation is "replace K". That is why CEK is the standard model for control operators and [[Effect Handlers and Delimited Continuations|effect handlers]]. Adding a store $\sigma$ (environments map variables to addresses) gives CESK, which handles assignment, and which Van Horn and Might made into the base of [[Control-Flow Analysis for Higher-Order Programs|abstracting abstract machines]].

### The Krivine Machine

*Term, Environment, and a Stack of argument closures. Arguments are pushed unevaluated; a λ pops one; a variable jumps to the closure it names. Nothing is ever "returned".*

With de Bruijn indices (indices count binders outward from 0; this is the common textbook presentation; Krivine's paper uses multi-binder $\lambda^n$ and two-level indices $\langle \nu, k \rangle$ to the same effect, [Krivine 2007](https://core.ac.uk/download/47120752.pdf)):

$$
\begin{aligned}
\langle M\,N,\ e,\ s \rangle &\to \langle M,\ e,\ (N, e) :: s \rangle \\
\langle \lambda M,\ e,\ c :: s \rangle &\to \langle M,\ c :: e,\ s \rangle \\
\langle 0,\ (M, e') :: e,\ s \rangle &\to \langle M,\ e',\ s \rangle \\
\langle n{+}1,\ c :: e,\ s \rangle &\to \langle n,\ e,\ s \rangle
\end{aligned}
$$

In words: an application pushes its argument, *with the current environment*, and goes on with the function. A λ moves the top of the stack into the environment. A variable *enters* the closure it is bound to, discarding the current environment. The machine stops when it reaches a λ with an empty stack, a weak head normal form; Krivine's own wording is that "computation stops if there is no redex at the head of the λ-term".

Trace for $(\lambda x.\lambda y.\,x)\ A\ B$, i.e. $(\lambda\lambda 1)\,A\,B$, with $A$ and $B$ closed (hand-written):

```text
⟨ ((λλ1) A) B, [],                 []                  ⟩
→ ⟨ (λλ1) A,   [],                 [(B,[])]            ⟩
→ ⟨ λλ1,       [],                 [(A,[]), (B,[])]    ⟩
→ ⟨ λ1,        [(A,[])],           [(B,[])]            ⟩
→ ⟨ 1,         [(B,[]), (A,[])],   []                  ⟩
→ ⟨ 0,         [(A,[])],           []                  ⟩
→ ⟨ A,         [],                 []                  ⟩   -- B was never touched
```

Note how the stack *is* the multi-argument call: `λλ1` takes two arguments by popping twice, with no intermediate closure and no arity check. That is push-enter in its purest form. Krivine's paper adds a `cc` instruction whose continuation is simply a saved stack.

### The Categorical Abstract Machine

*The CAM compiles λ-terms to a few combinators from cartesian closed categories. The environment is a nested pair, a variable is a path of `fst` and `snd`, and a closure is an environment paired with `cur(code)`.*

The core instructions, with their rewriting rules as Asperti gives them ([JFP 1992](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/B9C0B6276C7F560A638902270459CA58/S0956796800000253a.pdf/categorical_understanding_of_environment_machines.pdf)):

| Instruction | Effect |
|---|---|
| `fst`, `snd` | Project from the environment pair: $\langle\alpha,\beta\rangle$; `fst` gives $\alpha$ |
| `push`, `swap`, `cons` | Save the environment, evaluate two parts, pair the results |
| `cur(C)` | Build a closure: "the structure (ε;cur(C₁)) corresponds to what is usually called a closure" |
| `app` | $\langle \varepsilon;\mathsf{cur}(C_1),\ \alpha\rangle$; `app`; $C_2 \Rightarrow \langle \varepsilon, \alpha \rangle$; $C_1; C_2$ |

A de Bruijn index $n$ compiles to $n$ `fst`s followed by one `snd`, because each binder adds one pair layer. The CAM was attractive because its correctness follows from the categorical semantics of the λ-calculus, and the first Caml implementation was built on it. Its cost is in curried calls: Leroy counts that "the strict CAM" builds $k-1$ intermediate closures for a call with $k$ arguments, and a lazy CAM builds $2k-1$ ([ZINC](https://xavierleroy.org/publi/ZINC.pdf)).

### The ZINC Abstract Machine

*The ZAM is Krivine's machine made call-by-value: arguments are evaluated and pushed, a mark separates one call's arguments from the next, and `Grab` takes arguments one at a time until it hits a mark. Full applications of curried functions allocate no closures.*

Leroy's ZAM ([ZINC report, 1990](https://xavierleroy.org/publi/ZINC.pdf)) has a code pointer, an environment, an *accumulator* (because constants and primitive results need a home), an *argument stack* and a *return stack*. Its key instructions:

| Instruction | Meaning |
|---|---|
| `Access(n)` | Load the n-th environment value into the accumulator |
| `Push` | Push the accumulator onto the argument stack |
| `Pushmark` | Push a mark: start a new argument group for a non-tail call |
| `Apply` | Non-tail call: save a return closure on the return stack, jump to the function |
| `Appterm` | Tail call: no mark, reuse the current frame |
| `Grab` | If the argument stack top is an argument, move it into the environment; if it is a mark, the function was under-applied, so build a closure and return it |
| `Return` | If a mark is on top, pop it and return; otherwise the result is a function with arguments still waiting, so apply it to them |

A hand-compiled example, simplified and **untested**, for `let add x y = x + y in add 1 2` (the shape follows Leroy's scheme; real `ocamlc -dinstr` output differs in naming and stack details):

```text
add:    Grab            ; take x (or return a closure if called with no args)
        Grab            ; take y (or return a partial application closure)
        Access 0        ; accu ← y
        Push
        Access 1        ; accu ← x
        Prim  add       ; accu ← x + y (second operand from the stack)
        Return          ; mark on top: pop it and return; else apply accu to leftovers

main:   Pushmark        ; begin argument group for this call
        Const 2  Push   ; arguments are pushed last-first
        Const 1  Push
        GetGlobal add
        Apply           ; enter add with both arguments on the stack: no closure built
```

`add 1` on its own would hit the mark at the second `Grab` and come back as a closure, and `(add 1 2) 3` (if `add` returned a function) would leave `3` on the stack for `Return` to apply. Leroy's own summary of the payoff: with marks, "strict multiple applications evaluate without allocating any regular closures", and his benchmarks showed "dramatic savings of heap space (several orders of magnitude)" over SECD and the CAM while "raw execution times remain very close" (GC excluded).

ZAM2, the version in OCaml's bytecode interpreter, merges the return stack into the argument stack, splits the environment into stack and heap parts at compile time and builds minimal closures, with instructions such as `PUSHRETADDR`, `GRAB(n)`, `RETURN(n)` and `RESTART` ([Leroy 2005](https://xavierleroy.org/talks/zam-kazam05.pdf)). The same talk reports that Caml Light's environment representation cut heap allocation and GC time by about a factor of 4, and sums up bytecode interpreters as "1/4 of the performance of optimizing native-code compilers, at 1/20 of the implementation cost".

### Lazy Krivine Machines

*Add a heap and an update marker to Krivine's machine and you get call-by-need: the first time a variable's closure is evaluated, its value overwrites the closure, so every later use shares it.*

Sestoft's Mark 1 state is $(\Gamma, e, S)$: a heap $\Gamma$ of pointers to expressions, the control expression, and a stack of argument pointers $p$ and *update markers* $\#p$ ([JFP 1997](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/A1CF974BD4A92A2A9B47287F55B68DB6/S0956796897002712a.pdf/deriving-a-lazy-abstract-machine.pdf)):

| Rule | What happens |
|---|---|
| app1 | Application: push the argument pointer, evaluate the function |
| app2 | λ with a pointer on the stack: substitute the pointer for the parameter, enter the body |
| var1 | Variable $p$: push the update marker $\#p$, enter the expression stored at $p$ |
| var2 | λ with $\#p$ on top: write the λ back to the heap at $p$, so later uses share it |
| let | Allocate fresh heap cells for the bindings and enter the body |

Mark 2 replaces substitution by environments (the heap holds closures and the state becomes $(\Gamma, e, E, S)$); Mark 3 switches to de Bruijn indices, giving the "Four Instruction Machine" (Push, Take, Enter, Let), close cousin of TIM. The update marker is the thunk update of [[Lazy Evaluation and the STG Machine|the STG machine]], and the `Take`/`Push`/`Enter` vocabulary is TIM's (see [[Graph Reduction and Combinator Compilation#TIM and Going Spineless|TIM]]). Lazy evaluation built on graphs and lazy evaluation built on environments meet here.

### Deriving Machines from Evaluators

*Start from a recursive evaluator that uses host-language closures and the host's call stack. Make closures explicit, make the stack explicit, then turn the stack into data. What comes out is a known abstract machine.*

```mermaid
flowchart LR
    A["Compositional evaluator<br/>(host closures, host stack)"] -->|"closure conversion"| B["Evaluator with explicit<br/>closures (code, env)"]
    B -->|"CPS transformation"| C["Tail-recursive evaluator<br/>with continuation functions"]
    C -->|"defunctionalize the continuations"| D["Abstract machine<br/>(continuations are a stack of frames)"]
    D -.->|"refunctionalize, direct style<br/>(inverse steps)"| A
```

This is the *functional correspondence* of Ager, Biernacki, Danvy and Midtgaard, built from "closure conversion, transformation into continuation-passing style (CPS), and defunctionalization of continuations" ([BRICS RS-03-13](https://www.cs.tufts.edu/~nr/cs257/archive/olivier-danvy/functional-correspondence.pdf)). Each step is a standard program transformation ([[Closure Conversion and Defunctionalization]], [[CPS and ANF]]), so the machine is correct by construction if the evaluator is. Their results:

| Evaluator | Machine obtained |
|---|---|
| Call-by-value, left to right | CEK; the paper calls CEK "a defunctionalized, CPS-transformed, and closure-converted version" of the standard evaluator |
| Call-by-name, same direct style | Krivine's machine; push-enter appears when the `apply` function is inlined during the derivation |
| Call-by-value threading a value stack, callee-save, right to left | SECD (its dump comes from a control delimiter) |
| Call-by-value with a stack of environments, caller-save | Hannan and Miller's CLS machine |
| The CAM's evaluator | An abstract machine behind the CAM's instruction set |

The derivation runs both ways: change the evaluator (call-by-need, strong reduction) and you get a new machine; take an old machine, refunctionalize, and you learn what evaluator it implements. The same paper notes the CEK and Krivine machines are "two sides of the same coin", the call-by-value and call-by-name readings of one evaluator. Later work automated the derivations: Drab's 2023 thesis on strong reduction machines credits Buszka and Biernacki's tool with having "significantly" lowered the cost of new derivations ([Drab, arXiv 2405.12586](https://arxiv.org/pdf/2405.12586)).

### Side by Side

*Each machine trades generality for a cost it cares about: SECD for simplicity, CEK for control, Krivine for minimality, the CAM for a proof of correctness, the ZAM for allocation.*

| Machine | Strategy | Registers | Calls | Closures built for a k-argument curried call | Lives on in |
|---|---|---|---|---|---|
| SECD (1964) | Call-by-value | Stack, Env, Control, Dump | Eval-apply | One per partial application | Teaching; early Lisp and ML |
| CEK (1986) | Call-by-value | Control, Env, Kont | Eval-apply | One per partial application | Semantics, PLT Redex models, AAM static analysis |
| Krivine (1980s) | Call-by-name | Term, Env, Stack | Push-enter | $k$ (one per argument closure) | Realizability; base of the ZAM and lazy machines |
| CAM (1985) | Call-by-value (lazy variant exists) | Env, Code, Stack | Eval-apply | $k-1$ strict, $2k-1$ lazy | First Caml (1987) |
| ZAM (1990) | Call-by-value | Code, Env, Accu, Arg stack, Return stack | Push-enter with marks | None for a full application | OCaml bytecode (ZAM2), Rocq `vm_compute` |
| Sestoft Mark 3 (1997) | Call-by-need | Heap, Code, Env, Stack | Push-enter | $k$ argument pointers, shared | Theory of STG and TIM |

Closure counts are Leroy's ([ZINC](https://xavierleroy.org/publi/ZINC.pdf)).

## ***Where It Is Now***

---

*As of December 2026, environment machines are live in two places: as the execution engine of OCaml bytecode and Rocq's fast reducer, and as the formal tool for cost models, static analyses and derivations. Native-code compilers have left them behind.*

- **OCaml bytecode.** Leroy describes ZAM2 as "used by the bytecode interpreter of Objective Caml" ([2005 talk](https://xavierleroy.org/talks/zam-kazam05.pdf)). OCaml 5.5.0, released June 19, 2026, still ships `ocamlrun` and `ocamlc`; its release work on bytecode was about deployment, not the machine: "runtime IDs" so different `ocamlrun` builds coexist, a relocatable compiler, and new `ocamlc` options `-launch-method` and `-runtime-search` for finding the interpreter, plus "a fix" for an unhandled-effects bug in bytecode ([release notes](https://ocaml.org/changelog/2026-06-19-ocaml-550)). The native compiler `ocamlopt` uses eval-apply instead. No newer OCaml major release was found in this run.
- **Rocq's `vm_compute`.** Grégoire and Leroy (ICFP 2002) extended the ZAM with *accumulators*, "run-time representations of non-closed, non-reducible terms", so the machine can evaluate under binders and read values back as normal forms, the [[Normalization by Evaluation]] pattern. They reported it "10 to 100 times faster than Coq's lazy call-by-name interpreter" on synthetic tests and 33 to 45 times faster on the four-colour theorem ([paper](https://xavierleroy.org/publi/strong-reduction.pdf)). The current kernel still has ZAM-shaped instructions such as `Kgrab`, `Krestart`, `Kappterm` and `Kpush_retaddr` ([rocq-runtime 9.1.1 source](https://ocaml.org/p/rocq-runtime/9.1.1/src/rocq-runtime.kernel/vmbytecodes.ml.html)); see [[Proof Assistant Kernels]].
- **Cost of machines.** Accattoli's programme (in depth in [[Cost Models for the Lambda Calculus]]) measures each machine's overhead against two numbers, the size of the input and the number of β-steps; a machine is "efficient if it is linear in both" ([WPTE 2016](https://arxiv.org/pdf/1701.00649)). Results in that line:
    - Krivine's machine with environments as arrays has overhead $O(|t_0|^2 \cdot (|\rho|_\beta^2 + 1))$, "worse than" the Milner Abstract Machine; with list environments that share tails it matches it (same paper).
    - *Closure Conversion, Flat Environments, and the Complexity of Abstract Machines* (Accattoli, Belo Lourenço, Ghica, Guerrieri and Sacerdoti Coen, PPDP 2025, September 2025) proves that flat closure conversion "decreases various dynamic costs while increasing the size of the initial code", and that "the overall complexity of the machines before and after closure conversion turns out to be the same" ([arXiv 2507.15843](https://arxiv.org/pdf/2507.15843); [venue](https://researchportal.ip-paris.fr/en/publications/closure-conversion-flat-environments-and-the-complexity-of-abstra/)).
    - *Positive Sharing and Abstract Machines* (Accattoli, Sacerdoti Coen and Wu, APLAS 2025, published October 31, 2025) shows the natural machine for a call-by-value calculus with sharing still has a quadratic slowdown, and removes it with a "slicing" technique dual to ordinary environments ([Springer](https://link.springer.com/chapter/10.1007/978-981-95-3585-9_6)).
- **Space.** Flatt and Findler's "Safe-for-Space Linked Environments" (Olivierfest, October 2025) revisits whether linked environments can be made safe for space, using a Reynolds-style interpreter with a semispace collector as the model ([paper](https://users.cs.northwestern.edu/~robby/pubs/papers/olivierfest2025-ff.pdf)).
- **Derivations.** The functional-correspondence programme continues, now with strong (normalizing) machines: Drab's KNV for strong call-by-value was "systematically interderived" from Crégut's call-by-name KN machine through the correspondence ([Drab](https://arxiv.org/pdf/2405.12586)). Olivierfest 2025, a workshop dedicated to Danvy, is where the Flatt and Findler paper above appeared.
- **Static analysis.** CESK machines are the standard starting point for analyses of higher-order programs via abstracting abstract machines (see [[Control-Flow Analysis for Higher-Order Programs]] and [[Abstract Interpretation]]).

## ***Trade-offs & Open Problems***

---

*The machines trade speed for clarity and uniformity. The open questions are mostly about cost: what each representation of environments costs in time and space, and whether those costs survive the step to real hardware.*

| Choice | Gains | Costs |
|---|---|---|
| Environments instead of substitution | No term copying; β-step counts become a meaningful time measure | Lookup cost; closures can retain dead bindings |
| Linked environments | O(1) closure creation; easy to derive | Lookup walks chains; not safe for space without care |
| Flat environments (closure conversion) | O(1) lookup; only live variables retained | Copying at closure creation; larger code (PPDP 2025) |
| One continuation register (CEK) | First-class control is trivial | Continuations are heap data unless optimized back into a stack |
| Push-enter (Krivine, ZAM) | No arity tests; curried calls allocate nothing | Callee needs dynamic arity handling; awkward with register-based calling conventions |
| Eval-apply (SECD, CAM, native code) | Direct, known calls; works with hardware calling conventions | Caller-side arity checks and partial-application stubs |
| Bytecode machine | Portable, small, fast to compile | About a quarter of native speed (Leroy's estimate) |

Open questions:

- **Is the abstract machine the right intermediate step?** Leroy's own verdict on the Caml lineage: "In retrospect, the journey could have been shorter by not going through abstract machines at all" ([2005 talk](https://xavierleroy.org/talks/zam-kazam05.pdf)). Native compilers today go from a typed IR through [[Closure Conversion and Defunctionalization|closure conversion]] to [[SSA Form|SSA]] without a machine in between. Machines remain the usual way to *specify* evaluation precisely, and the usual design for a portable interpreter.
- **Reasonable cost for strong and lazy evaluation.** Which machines keep overhead bilinear in input size and β-steps, for which strategies, is still being worked out case by case (the 2025 papers above each close one gap).
- **Space safety.** Time complexity is well studied; safe-for-space guarantees for linked environments and for closure conversion are less settled, as the 2025 Flatt and Findler paper shows.
- **Lazy machines and parallelism.** Environment machines are sequential by construction. Graph rewriting models such as interaction nets get parallelism by dropping laziness (see [[Interaction Nets and Optimal Reduction]]); combining the two remains open.

## ***Resources***

---

*Read Landin and Krivine for the machines themselves, Leroy's ZINC report for how a real implementation picks one, and the Ager et al. report to see that they are all one idea.*

- [Landin, "The Mechanical Evaluation of Expressions" (1964)](https://jhc.sjtu.edu.cn/~yutingwang/files/fp/landin-1964.pdf): the SECD machine and closures.
- [Krivine, "A Call-by-Name Lambda-Calculus Machine" (HOSC 2007)](https://core.ac.uk/download/47120752.pdf): the machine, its correctness and the `cc` extension.
- [CEK machine (Wikipedia)](https://en.wikipedia.org/wiki/CEK_Machine): rules, plus pointers to Felleisen and Friedman's 1986 paper and Reynolds's interpreters.
- [Cousineau, Curien and Mauny, "The Categorical Abstract Machine" (FPCA 1985)](https://bibtex.github.io/FPCA-1985-CousineauCM85.html) and [Asperti, "A Categorical Understanding of Environment Machines" (JFP 1992)](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/B9C0B6276C7F560A638902270459CA58/S0956796800000253a.pdf/categorical_understanding_of_environment_machines.pdf).
- [Leroy, *The ZINC Experiment* (INRIA TR 117, 1990)](https://xavierleroy.org/publi/ZINC.pdf): the ZAM, with closure counts and benchmarks.
- [Leroy, "From Krivine's Machine to the Caml Implementations" (2005 talk)](https://xavierleroy.org/talks/zam-kazam05.pdf): ZAM to ZAM2 to native code, push-enter versus eval-apply.
- [Sestoft, "Deriving a Lazy Abstract Machine" (JFP 1997)](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/A1CF974BD4A92A2A9B47287F55B68DB6/S0956796897002712a.pdf/deriving-a-lazy-abstract-machine.pdf): call-by-need from Launchbury's semantics.
- [Ager, Biernacki, Danvy and Midtgaard, "A Functional Correspondence between Evaluators and Abstract Machines" (BRICS RS-03-13, 2003; PPDP 2003)](https://www.cs.tufts.edu/~nr/cs257/archive/olivier-danvy/functional-correspondence.pdf).
- [Danvy and Millikin, "A Rational Deconstruction of Landin's SECD Machine with the J Operator" (LMCS 2008)](https://arxiv.org/abs/0811.3231).
- [Grégoire and Leroy, "A Compiled Implementation of Strong Reduction" (ICFP 2002)](https://xavierleroy.org/publi/strong-reduction.pdf).
- [Accattoli, "The Complexity of Abstract Machines" (WPTE 2016)](https://arxiv.org/pdf/1701.00649).
- [Accattoli et al., "Closure Conversion, Flat Environments, and the Complexity of Abstract Machines" (PPDP 2025)](https://arxiv.org/pdf/2507.15843).
- [Accattoli, Sacerdoti Coen and Wu, "Positive Sharing and Abstract Machines" (APLAS 2025)](https://link.springer.com/chapter/10.1007/978-981-95-3585-9_6).
- [Flatt and Findler, "Safe-for-Space Linked Environments" (Olivierfest 2025)](https://users.cs.northwestern.edu/~robby/pubs/papers/olivierfest2025-ff.pdf).
- [Drab, *Reduction Strategies in the Lambda Calculus and Their Implementation through Derivable Abstract Machines* (introduction)](https://arxiv.org/pdf/2405.12586).

## ***Related Notes***

---

*The transformations that produce these machines, the lazy and graph-based alternatives, and where the machines are used today.*

- [[Closure Conversion and Defunctionalization]] — The two transformations that turn an evaluator into a machine, and flat versus linked closures in compilers.
- [[CPS and ANF]] — The middle step of the functional correspondence; CPS continuations become the machine's stack.
- [[Graph Reduction and Combinator Compilation]] — The variable-free alternative: Turner's combinators measured against SECD, then the G-machine and TIM.
- [[Lazy Evaluation and the STG Machine]] — Call-by-need in practice: update frames as Sestoft's update markers, and GHC's move from push-enter to eval-apply.
- [[Normalization by Evaluation]] — Evaluating under binders; the ZAM with accumulators is a compiled NbE.
- [[Proof Assistant Kernels]] — Rocq's `vm_compute` and other kernels' reduction machines.
- [[Effect Handlers and Delimited Continuations]] — Control operators, which are naturally stated on a CEK machine by copying or replacing the continuation.
- [[Control-Flow Analysis for Higher-Order Programs]] — Abstracting abstract machines: CESK made finite becomes k-CFA.
- [[Abstract Interpretation]] — The theory behind turning a machine into an analysis.
- [[Partial Evaluation and Self-Specializing Interpreters]] — Another way to get from an interpreter to compiled code.
- [[Quickening and Interpreter Specialization]] — How bytecode interpreters like `ocamlrun` are made fast.
- [[Calling Conventions and ABIs]] — Why eval-apply fits register-based calling conventions and push-enter does not.
- [[Garbage Collection]] — Environments and closures are heap objects; what they retain decides space safety.
- [[Operational Semantics]] — Small-step semantics and evaluation contexts, of which these machines are refinements (planned note).
- [[Interaction Nets and Optimal Reduction]] — Graph rewriting that is parallel but eager in HVM2, and optimal (no repeated work inside λs) in Lamping's algorithm.
- [[Cost Models for the Lambda Calculus]] — Size explosion, the invariance thesis, and which machines are reasonable or efficient.
- [[Geometry of Interaction and Token Machines]] — Machines with no environment at all: the IAM re-finds arguments by walking the code, and its jumping variant collapses into the KAM.
