---
tags:
  - compilers
  - type-theory
  - normalization
  - lambda-calculus
  - proof-assistants
  - partial-evaluation
  - dependent-types
status: complete
sources:
  - https://lics.siglog.org/1991/BergerSchwichtenber-Aninverseoftheevalu.html
  - https://www.cse.chalmers.se/~abela/habil.pdf
  - https://www.cse.chalmers.se/~abela/lics07.pdf
  - https://www.brics.dk/RS/96/15/
  - https://en.wikipedia.org/wiki/Normalisation_by_evaluation
  - https://xavierleroy.org/bibrefs/Gregoire-Leroy-02.html
  - https://core.ac.uk/download/49937575.pdf
  - https://www.proof.cit.tum.de/~nipkow/pubs/jfp12.html
  - https://arxiv.org/pdf/1612.02462v3
  - https://www.danielgratzer.com/papers/2019-implementing-modal-dependent-type-theory.pdf
  - https://arxiv.org/pdf/2209.09729
  - https://github.com/AndrasKovacs/smalltt
  - https://github.com/AndrasKovacs/elaboration-zoo/
  - https://ammkrn.github.io/type_checking_in_lean4/print.html
  - https://hustmphrrr.github.io/asset/papers/icfp25-mctt.pdf
  - https://arxiv.org/html/2509.13489v1
  - https://zenodo.org/records/20574920
  - https://arxiv.org/abs/2610.21131
  - https://rocq-prover.org/changelog/2026-03-30-rocq-9.2.0
created: 2026-11-29
updated: 2026-12-12
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Normal Forms, Neutral Terms and Eta-Long Forms|Normal Forms, Neutral Terms and Eta-Long Forms]]
    - [[#Reduction-Based vs Reduction-Free Normalization|Reduction-Based vs Reduction-Free Normalization]]
    - [[#Reflect and Reify|Reflect and Reify]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Worked Example: Untyped NbE with Closures|Worked Example: Untyped NbE with Closures]]
    - [[#Typed vs Untyped NbE|Typed vs Untyped NbE]]
    - [[#NbE Inside a Dependent Type Checker|NbE Inside a Dependent Type Checker]]
    - [[#Compiling the Evaluator: vm_compute, native_compute and Isabelle|Compiling the Evaluator: vm_compute, native_compute and Isabelle]]
    - [[#NbE as a Compiler Technique: TDPE and Staging|NbE as a Compiler Technique: TDPE and Staging]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Normalization by evaluation (NbE) simplifies a program by running it, with unknowns allowed, and then turning the resulting runtime value back into code. It is how most modern dependent type checkers decide whether two types are equal, and it is the same trick behind type-directed partial evaluation and compiled reduction in proof assistants.*

- **The idea in one line.** smalltt's README puts it plainly: NbE "means normalizing terms by first evaluating then quoting them" ([smalltt](https://github.com/AndrasKovacs/smalltt)). Evaluation uses an ordinary interpreter (or compiled code) with environments and closures; *quoting* (also called *reading back* or *reifying*) walks the value and rebuilds syntax, inventing fresh variables to look inside functions.
- **Unknowns are first-class values.** The evaluator runs in a *residualizing model*: "a computational structure that has extra base values which are unknowns or computations blocked by unknowns" ([Abel 2013](https://www.cse.chalmers.se/~abela/habil.pdf)). A stuck application like `f 3`, where `f` is a free variable, is just another value, called a *neutral* or an *accumulator*.
- **Why compiler people care.** It replaces step-by-step rewriting with substitution by the fast machinery of an interpreter, so it is the engine behind conversion checking in [[Dependent and Refinement Types|dependent type checkers]] and behind Rocq's `vm_compute` and `native_compute` (see [[Proof Assistant Kernels]]). The same algorithm, read the other way round, is Danvy's type-directed [[Partial Evaluation and Self-Specializing Interpreters|partial evaluation]].
- **Lineage.** Martin-Löf used the idea for his type theory in the 1970s; Berger and Schwichtenberg published it for the simply typed λ-calculus at LICS 1991 ([Abel 2013](https://www.cse.chalmers.se/~abela/habil.pdf), [LICS 1991](https://lics.siglog.org/1991/BergerSchwichtenber-Aninverseoftheevalu.html)); Abel, Coquand and Dybjer extended it to Martin-Löf type theory with η in 2007.
- **As of November 2026**, NbE is the default design in research and teaching checkers (smalltt, elaboration-zoo, Gratzer et al.'s modal type theory prototype), the McTT kernel proves an NbE checker correct in Rocq and extracts it to OCaml ([ICFP 2025](https://hustmphrrr.github.io/asset/papers/icfp25-mctt.pdf)), Rocq 9.2 re-enabled `native_compute` on OCaml 5 ([Rocq 9.2.0](https://rocq-prover.org/changelog/2026-03-30-rocq-9.2.0)), and 2026 work is still refining how to derive and prove it ([Yang, June 2026](https://zenodo.org/records/20574920); [Hu, October 2026](https://arxiv.org/abs/2610.21131)). Lean's production kernel is the notable holdout: it is substitution-based ([*Type Checking in Lean 4*](https://ammkrn.github.io/type_checking_in_lean4/print.html)).

## ***The Problem***
---
*A type checker for a language where types can compute has to decide whether two expressions mean the same thing. Doing that by repeatedly rewriting syntax is correct but slow and fiddly; NbE answers the question by using an interpreter instead.*

In a dependently typed language a type can contain arbitrary computation, so the checker needs a *conversion* or *definitional equality* test: is `Vec A (2 + 2)` the same type as `Vec A 4`? Is `λx. f x` the same as `f`? The textbook answer is: reduce both sides to normal form and compare. [[Proof Assistant Kernels]] covers why this check sits in the trusted kernel; this note is about *how* to reduce.

The obvious way, rewriting the syntax tree one β-step at a time, has three problems:

| Problem | Why it hurts | What NbE does instead |
|---|---|---|
| Substitution is expensive | Each β-step copies the function body and shifts de Bruijn indices or renames variables | Binds arguments in an environment, like any interpreter; no copying |
| Choosing redexes | Normal-order rewriting re-finds the next redex by walking the tree | The evaluator's control flow is the strategy |
| Going under binders | Real interpreters stop at `λ`; normalization must not | Quote applies the closure to a fresh variable and keeps going |
| η-equality | `λx. f x ≡ f` is not a reduction rule in the usual direction | Typed reify η-expands on the way back, so both sides meet in η-long form |

Abel's framing is that dependent type theory uses extensional equality for functions: "Two functions are extensionally equal if their applications to a fresh variable are already extensionally equal" ([Abel 2013](https://www.cse.chalmers.se/~abela/habil.pdf)). Applying a closure to a fresh variable is exactly what NbE's read-back does.

## ***Foundations***
---
*Three ideas make NbE make sense: what a normal form is, the difference between normalizing by rewriting and normalizing by evaluating, and the pair of type-indexed functions (reflect and reify) that move between syntax and values.*

### Normal Forms, Neutral Terms and Eta-Long Forms
*Normal forms are terms with no work left to do; neutral terms are the stuck ones, a variable with a pile of eliminations on top.*

Altenkirch and Kaposi give the standard definitions: "Neutral terms are either variables or an eliminator applied to a neutral term", and "We define η-long β-normal forms mutually with neutral terms" ([Altenkirch & Kaposi](https://arxiv.org/pdf/1612.02462v3)). In grammar form, for the λ-calculus with functions:

$$
\begin{aligned}
\textit{ne} &::= x \mid \textit{ne}\ \textit{nf} \\
\textit{nf} &::= \lambda x.\ \textit{nf} \mid \textit{ne}
\end{aligned}
$$

*Plain English: a stuck term is a variable applied to finished arguments; a finished term is either a function whose body is finished, or a stuck term.* The η-long version additionally requires that anything of function type be written as a `λ`, so `f : A → B` normalizes to `λx. f x`. Once both sides of an equation are in this form, deciding equality is just comparing trees up to renaming of bound variables, which de Bruijn indices make literal syntactic equality.

### Reduction-Based vs Reduction-Free Normalization
*Rewriting finds and fires redexes in the syntax; NbE never builds an intermediate term, it runs a model and reads the answer off.*

| | Reduction-based (rewriting) | Reduction-free (NbE) |
|---|---|---|
| Unit of work | One β-step on syntax, with substitution | One step of an [[Environment Machines\|environment machine]] |
| Representation of functions | `λ`-terms | Closures (environment plus code) or host-language functions |
| Under binders | Rewrite inside the body | Apply to a fresh variable, then read back |
| Correctness argument | Confluence and a normalization proof for the rewrite system | Soundness and completeness of a model (logical relations, PERs) |
| Typical users | Lean kernel's `whnf` with lazy δ, textbook interpreters | smalltt, research checkers such as Gratzer et al. 2019, McTT, Rocq `vm_compute`/`native_compute` |

Gratzer, Sterling and Birkedal call it "a more streamlined reduction-free technique for deciding definitional equality" and note that "One robust approach to deciding equality in dependent type theory is normalization by evaluation" ([ICFP 2019](https://www.danielgratzer.com/papers/2019-implementing-modal-dependent-type-theory.pdf)).

### Reflect and Reify
*Two functions, indexed by type, glue syntax to semantics: reflect turns a stuck term into a value, reify turns a value back into a normal form.*

In the classic typed presentation the semantic domain has functions, pairs, and an escape hatch for stuck syntax ([Wikipedia, after Danvy](https://en.wikipedia.org/wiki/Normalisation_by_evaluation)):

$$
S, T ::= \mathsf{LAM}(\lambda x.\ S\,x) \mid \mathsf{PAIR}(S, T) \mid \mathsf{SYN}\ t
$$

and the two functions are defined by recursion on the type:

$$
\begin{aligned}
\uparrow_{A \to B} t &= \mathsf{LAM}\big(\lambda S.\ \uparrow_B (t\ (\downarrow_A S))\big) &
\downarrow_{A \to B} (\mathsf{LAM}\ f) &= \lambda x.\ \downarrow_B \big(f\ (\uparrow_A x)\big)\quad (x\ \text{fresh})\\
\uparrow_{\alpha}\ t &= \mathsf{SYN}\ t &
\downarrow_{\alpha} (\mathsf{SYN}\ t) &= t
\end{aligned}
$$

*Plain English: to reflect a stuck term of function type, wrap it in a semantic function that, when called, applies the stuck term to the (reified) argument. To reify a semantic function, invent a fresh variable, reflect it, feed it in, and reify the result under a new `λ`.* Normalization is then `nbe A t = reify A (eval t)`, and reifying at type `A` yields "the β-normal η-long form" ([Wikipedia](https://en.wikipedia.org/wiki/Normalisation_by_evaluation)). Abel states the same thing abstractly: reification functions "map semantic objects in ⟦T⟧ to normal forms of type T" (the thesis writes the semantic type in double brackets) ([Abel 2013](https://www.cse.chalmers.se/~abela/habil.pdf)). Altenkirch and Kaposi note that the quote function "is defined by induction on types as a natural transformation" ([arXiv 1612.02462](https://arxiv.org/pdf/1612.02462v3)).

```mermaid
flowchart LR
    T["term t (syntax)"] -->|"eval in env"| V["value: closures + neutrals"]
    V -->|"quote / reify<br/>(fresh vars under λ)"| N["normal form"]
    X["free variable x"] -->|"reflect"| V
    N -->|"compare (α = syntactic<br/>with de Bruijn)"| EQ{"t ≡ u ?"}
```

## ***How We Got Here***
---
*NbE was found twice, once as a proof technique for type theory and once as an efficient normalizer for typed λ-terms, then reinterpreted as partial evaluation, compiled for proof assistants, and finally made the standard engine for dependent type checkers.*

```mermaid
timeline
    title Normalization by evaluation
    1975 : Martin-Löf uses the idea to prove normalization of his type theory
    1991 : Berger and Schwichtenberg, inverse of the evaluation functional
    1996 : Danvy, type-directed partial evaluation
    2002 : Grégoire and Leroy, compiled strong reduction in Coq
    2007 : Abel, Coquand, Dybjer, NbE for MLTT with typed eta
    2011 : native_compute, untyped NbE through OCaml
    2012 : Aehlig, Haftmann, Nipkow, compiled NbE in Isabelle
    2019 : NbE for modal dependent type theory, OCaml prototype
    2022 : Staging by evaluation for two-level type theory
    2025 : McTT verified NbE kernel
    2026 : Rocq 9.2 restores native_compute on OCaml 5
```

| Year | Event | Why it mattered |
|---|---|---|
| 1975 | Martin-Löf uses NbE "to prove normalization and decidability of type checking for his predicative intuitionistic type theory" ([Abel 2013](https://www.cse.chalmers.se/~abela/habil.pdf)) | The idea starts as metatheory, not as an algorithm |
| 1991 | Berger and Schwichtenberg define "A functional p→e (procedure→expression) that inverts the evaluation functional for typed λ-terms", giving an efficient normalizer and "a strong completeness theorem for βη-reduction" ([LICS 1991](https://lics.siglog.org/1991/BergerSchwichtenber-Aninverseoftheevalu.html)); Abel notes they found it independently of Martin-Löf | The name and the algorithm |
| 1994 | "Coquand [1994] derives NbE from Kripke semantics" ([Abel 2013](https://www.cse.chalmers.se/~abela/habil.pdf)) | Explains *why* it works: the model is a Kripke model over contexts |
| 1996 | Danvy shows type-directed partial evaluation's algorithm "coincides with Berger and Schwichtenberg's normalization algorithm" ([BRICS RS-96-15](https://www.brics.dk/RS/96/15/)) | Links NbE to [[Partial Evaluation and Self-Specializing Interpreters]] |
| 2002 | Grégoire and Leroy compile Coq terms to "the bytecode of an abstract machine performing weak reductions on non-closed terms", plus a "read back" procedure ([ICFP 2002](https://xavierleroy.org/bibrefs/Gregoire-Leroy-02.html)) | First compiled NbE inside a kernel (`vm_compute`) |
| 2007 | Abel, Coquand and Dybjer prove decidability of equality for Martin-Löf type theory with a universe à la Russell and "typed beta-eta-equality judgements"; "The decision procedure uses normalization by evaluation" ([LICS 2007](https://www.cse.chalmers.se/~abela/lics07.pdf)) | NbE becomes the reference algorithm for dependent types with η |
| 2011 | Boespflug, Dénès and Grégoire: native compilation through OCaml "is in fact an instance of untyped normalization by evaluation" ([CPP 2011](https://core.ac.uk/download/49937575.pdf)) | `native_compute`; speed by reusing a production compiler |
| 2012 | Aehlig, Haftmann and Nipkow: "a novel compiled approach to Normalisation by Evaluation (NBE) for ML-like languages", verified in Isabelle and exposed as a proof rule ([JFP 2012](https://www.proof.cit.tum.de/~nipkow/pubs/jfp12.html)) | NbE in an LCF-style prover, with rewrite rules |
| 2019 | Gratzer, Sterling and Birkedal decide equality for a modal dependent type theory by NbE and implement it as OCaml functions ([ICFP 2019](https://www.danielgratzer.com/papers/2019-implementing-modal-dependent-type-theory.pdf)) | NbE scales to exotic type theories |
| 2021 | smalltt benchmarks NbE elaboration against Agda, Coq, Lean and Idris 2 ([smalltt](https://github.com/AndrasKovacs/smalltt)) | Shows how fast a careful NbE checker can be |
| 2022 | Kovács: staging is "given by the evaluation of 2LTT syntax in a semantic domain", "staging-by-evaluation" ([ICFP 2022](https://arxiv.org/pdf/2209.09729)) | NbE as a compilation strategy, not only a checker |
| 2025 | McTT proves an NbE checker correct in Rocq and extracts it ([ICFP 2025](https://hustmphrrr.github.io/asset/papers/icfp25-mctt.pdf)) | Verified NbE kernel |

## ***How It Works***
---
*An NbE implementation is an interpreter with two extra value forms (closures and neutrals) and a quote function. The interesting choices are whether types guide read-back, how variables are numbered, and whether the evaluator is interpreted or compiled.*

### Worked Example: Untyped NbE with Closures
*About 30 lines of Python normalize the untyped λ-calculus. Values are closures or neutrals; quote goes under binders by applying closures to fresh variables.*

This is the "closures + de Bruijn" style used by smalltt and elaboration-zoo's `01-eval-closures-debruijn` stage ([elaboration-zoo](https://github.com/AndrasKovacs/elaboration-zoo/)). Terms use de Bruijn **indices** (count binders outward from the use site); fresh variables in values use de Bruijn **levels** (count binders inward from the root), so a value never needs shifting when it is moved under another binder. Quote converts levels back to indices. This code was run for this note on Python 3.13.

```python
from dataclasses import dataclass

@dataclass(frozen=True)
class Var: ix: int                  # de Bruijn index
@dataclass(frozen=True)
class Lam: body: object
@dataclass(frozen=True)
class App: fn: object; arg: object

@dataclass
class VLam: env: list; body: object  # closure = environment + code
@dataclass
class VNeu: lvl: int; spine: list    # variable (by level) applied to values

def eval_(env, t):
    if isinstance(t, Var): return env[-1 - t.ix]
    if isinstance(t, Lam): return VLam(env, t.body)
    return apply(eval_(env, t.fn), eval_(env, t.arg))

def apply(f, a):
    if isinstance(f, VLam): return eval_(f.env + [a], f.body)  # β
    return VNeu(f.lvl, f.spine + [a])                           # stuck: grow spine

def quote(depth, v):
    if isinstance(v, VLam):                    # go under λ with a fresh variable
        return Lam(quote(depth + 1, apply(v, VNeu(depth, []))))
    t = Var(depth - 1 - v.lvl)                 # level -> index
    for a in v.spine: t = App(t, quote(depth, a))
    return t

def nf(t): return quote(0, eval_([], t))
```

Output, with a small pretty-printer and Church numerals added:

```text
λx. (λy. y) x            ⇒ λx. x
λf. (λg. λy. g (g y)) f  ⇒ λx. λy. x (x y)
add 2 2                  ⇒ λx. λy. x (x (x (x y)))
same as 4?                 True
```

What to notice:

- **No substitution anywhere.** `apply` extends an environment; the body is never copied or renamed. This is why NbE is fast: it is an ordinary interpreter in the style of [[Closure Conversion and Defunctionalization|closure-converted]] code.
- **Neutrals are the only new idea.** `VNeu` is Boespflug et al.'s *accumulator*: "a new kind of value to represent free variables and terms whose evaluation is" stuck; when applied, it simply accumulates the argument ([CPP 2011](https://core.ac.uk/download/49937575.pdf)).
- **Read-back under binders.** For a function value, "readback applies the function to a fresh symbolic variable and normalizes the result" ([CPP 2011](https://core.ac.uk/download/49937575.pdf)), exactly `quote`'s first case.
- **Conversion checking is `nf(t) == nf(u)`.** With de Bruijn indices, α-equivalence is structural equality, which is the `True` above. Real checkers don't fully normalize both sides; they quote and compare lazily, stopping at the first mismatch.
- **It loops on terms with no normal form**, like `(λx. x x)(λx. x x)`. Type checkers rely on the type theory being normalizing; the evaluator itself does not check.

### Typed vs Untyped NbE
*Untyped NbE ignores types during read-back and gets β plus function η by a syntactic trick; typed NbE passes types to read-back so it can η-expand pairs, unit and records.*

| | Untyped (syntax-directed) | Typed (type-directed) |
|---|---|---|
| Read-back input | Value only | Value and its type |
| η for functions | By a rule in conversion: compare `λx. t` with `u` as `t` vs `u x` | By η-expanding at function type |
| η for pairs, unit, records | Needs extra special cases; unit-η is not expressible syntactically | Natural: reify at `Unit` returns `tt` |
| Used by | Rocq VM and native, smalltt, McTT's domain evaluation | Abel-Coquand-Dybjer, Altenkirch-Kaposi, McTT's read-back (type-directed η) |
| Cost | Cheaper; fits glued evaluation | Must normalize types too |

McTT shows the mixture common in practice: evaluation into an *untyped* domain, then three mutually defined read-back functions (normal forms, types, neutrals) that η-expand guided by domain types, converting de Bruijn levels to indices ([ICFP 2025](https://hustmphrrr.github.io/asset/papers/icfp25-mctt.pdf)). Gould and Bowman measured the cost difference in a modified smalltt: the type-directed version was on average about 3.4 times slower, ran out of memory on `stlc100k`, and the authors conjecture the gap comes from losing glued evaluation, since type-directed checking fully normalizes types ([extended abstract, 2025](https://arxiv.org/html/2509.13489v1)).

### NbE Inside a Dependent Type Checker
*In a dependent checker the evaluator is called constantly: to compute types, to check conversion, and to solve metavariables during elaboration. Performance tricks focus on not unfolding definitions unless forced.*

A [[Bidirectional Type Checking|bidirectional checker]] for dependent types (see [[Type Systems and Inference]] and [[Dependent and Refinement Types]]) keeps the context as a list of *values*, not terms. Checking `t : A` evaluates `A` once; when it needs to compare an inferred type with an expected one, it runs a conversion check directly on the two values, quoting only as far as needed. Elaborators add *metavariables* (unknowns to be solved by unification), and solving `?m x y = t` requires quoting `t`'s value back to syntax.

That creates a tension. For conversion you want definitions unfolded so equal things meet; for metavariable solutions and error messages you want definitions *folded* so terms stay small. smalltt's answer is **glued evaluation**: "the evaluator lazily computes two different values on each unfolding choice", so quotation can produce small terms that don't unfold top-level definitions, while conversion checking stays fast ([smalltt](https://github.com/AndrasKovacs/smalltt)).

The payoff on smalltt's 2021 benchmarks (seconds; author's own machine and versions, Agda 2.6.2, Coq 8.13.2, a 2021 Lean 4 nightly, Idris 2):

| Benchmark | smalltt | Agda | Coq | Lean | Idris 2 |
|---|---|---|---|---|---|
| Elaboration, `stlc10k` | 0.306 | 16.160 | N/A | 12.982 | 129.635 |
| Elaboration, `stlcSmall10k` | 0.072 | 22.8 | 1.388 | 5.244 | 13.496 |
| Conversion, `TreeConv20` | 0.408 | 1.7 | 0.618 | 0.001 | 16.65 |
| Evaluation, `ForceTree20` | 0.487 | 1.8 | 0.076 (`vm_compute`) | 6.8 (`reduce`) | 17.8 |

Two caveats from the README itself: Lean "can shortcut *all* tree conversion tasks", hence the near-zero time, and Coq's compiled VM is "extremely strong in ForceTree" ([smalltt](https://github.com/AndrasKovacs/smalltt)). These are years-old versions; treat the table as showing that NbE elaboration can be very fast, not as a current ranking.

**The Lean contrast.** Lean 4's kernel takes the other road: "a substitution-based strategy like locally nameless", weak-head reduction by instantiating bound variables, and "lazy delta reduction" that unfolds the side with the greater definition height first, with cached congruence failures ([*Type Checking in Lean 4*](https://ammkrn.github.io/type_checking_in_lean4/print.html)). Both designs work; the substitution approach keeps the kernel's data structure the same as the elaborator's, while NbE needs a second representation (values) and a quote function, which is more code to trust.

### Compiling the Evaluator: vm_compute, native_compute and Isabelle
*Because NbE's evaluation step is an ordinary interpreter, it can be replaced by compiled code. Every production compiled-reduction scheme in a proof assistant is NbE underneath.*

The observation is simple: if normalization is "evaluate, then read back", the evaluate step can use the fastest evaluator you have. The only requirement is that the runtime can represent stuck terms.

| System | Evaluator | Representation of neutrals | Notes |
|---|---|---|---|
| Rocq `vm_compute` (2002) | Bytecode for a [[Environment Machines#The ZINC Abstract Machine\|ZAM]]-derived abstract machine "performing weak reductions on non-closed terms" | Accumulator values in the VM | Read-back is a separate recursive procedure ([Grégoire & Leroy](https://xavierleroy.org/bibrefs/Gregoire-Leroy-02.html)) |
| Rocq `native_compute` (2011) | Terms translated to OCaml and compiled by the stock native compiler | "an accumulator is a function expecting one argument, accumulating this argument", block tag 0 reserved for accumulators | "a speed-up factor ranging from 2 to 5" over bytecode; "more than fivefold" on the four colour theorem's total check; the compiler's "entire code enters the trusted base" ([Boespflug et al.](https://core.ac.uk/download/49937575.pdf)) |
| Isabelle NbE (2008/2012) | Terms compiled to ML through the code generator | Open terms and rewrite rules supported | Has a formal model and verification in Isabelle; NbE becomes a proof rule ([Aehlig, Haftmann & Nipkow](https://www.proof.cit.tum.de/~nipkow/pubs/jfp12.html)) |

The tagless `native_compute` encoding is a neat compiler trick: an accumulator is itself an OCaml closure, so applying an unknown function needs no runtime type test in the common case; the generated code just calls it, and the accumulator records the argument. The cost is trust: the bytecode VM, or the whole OCaml native compiler, joins the kernel's trusted base. [[Proof Assistant Kernels]] covers that trade in detail, and [[Verified Compilers]] covers the way out (a certified compiler for the target language, which Boespflug et al. themselves suggest).

### NbE as a Compiler Technique: TDPE and Staging
*Read in reverse, NbE is a partial evaluator: run the static parts, residualize the dynamic parts as code. This connects it to partial evaluation and multi-stage programming.*

Danvy's *type-directed partial evaluation* (TDPE) takes a compiled, higher-order value plus its type and reifies it back into residual code, specializing away everything static. His abstract says the technique "stems from the residualization of static values in dynamic contexts", and its algorithm "coincides with Berger and Schwichtenberg's normalization algorithm" for the simply typed λ-calculus ([BRICS RS-96-15](https://www.brics.dk/RS/96/15/)). In [[Partial Evaluation and Self-Specializing Interpreters]] terms, `reflect` marks an input as dynamic and `reify` generates the residual program. Extending NbE to sums needed control operators: the standard presentation uses Danvy and Filinski's shift/reset ([Wikipedia](https://en.wikipedia.org/wiki/Normalisation_by_evaluation); see [[Effect Handlers and Delimited Continuations]]).

Kovács applied the same idea to [[Multi-Stage Programming]]. In two-level type theory a program has a compile-time (meta) stage and a runtime (object) stage, and staging, which runs the meta parts and leaves a splice-free object program, is done by "staging-by-evaluation": "staging is given by the evaluation of 2LTT syntax in a semantic domain" ([ICFP 2022](https://arxiv.org/pdf/2209.09729)). The meta stage is evaluated; object-level code is the "neutral" residue that gets quoted out.

## ***Where It Is Now***
---
*As of November 2026, NbE is the standard way to build a dependent type checker outside Lean's kernel, the subject of verified-kernel work, and still an active topic for derivations and proofs.*

- **Verified NbE kernels (2025).** McTT is "a verified implementation of a kernel for a core Martin-Löf type theory (MLTT)" in Rocq, with Π types, naturals, explicit substitutions and a "full cumulative universe hierarchy". Its NbE algorithm evaluates into an untyped domain with defunctionalized closures, reads back with type-directed η, and is proved complete with a PER model and sound with a Kripke gluing model following Abel. The theoretical part is "only 12K LoC"; "the extracted code does not contain any proof witnesses", and "Every step in the compilation pipeline is verified except for the lexer and pretty-printer". It reports no benchmarks, only "several small-scale examples" ([ICFP 2025](https://hustmphrrr.github.io/asset/papers/icfp25-mctt.pdf)). See [[Mechanized Language Specifications]] for the wider push to mechanize language definitions.
- **Rocq's compiled reduction (March 2026).** Rocq 9.2.0 (30 March 2026) says: "Reenable support for `native_compute` when compiled with OCaml 5", noting that "only some x86 setups are supported for now" ([Rocq 9.2.0](https://rocq-prover.org/changelog/2026-03-30-rocq-9.2.0)). So the OCaml 5 migration had left `native_compute` off for a while; `vm_compute` remains the portable option.
- **Measuring typed vs untyped (2025).** Gould and Bowman's smalltt experiment put a number on the expressivity cost of type-directed η: about 3.4x slower on average, worst on type-heavy benchmarks ([extended abstract](https://arxiv.org/html/2509.13489v1)). This is a first measurement on one implementation, not a settled result.
- **Deriving NbE (June 2026).** Zhixuan Yang's preprint refines a basic applicative-order normalizer for the untyped λ-calculus, step by step, into efficient NbE normalizers using "lazy tagging", and uses the derivation to clarify how NbE relates to substitution-based normalization ([Zenodo, 6 June 2026](https://zenodo.org/records/20574920)).
- **Substitutions in the proofs (October 2026).** Jason Z. S. Hu's report (15 October 2026) revisits NbE proofs over an untyped domain: earlier work used *explicit* substitutions mainly for technical convenience; defining substitutions as *operations* simplifies the syntactic and soundness proofs but complicates completeness ([arXiv 2610.21131](https://arxiv.org/abs/2610.21131)). Hu is also a McTT author, so this feeds straight into verified-kernel work.
- **Teaching and prototypes.** elaboration-zoo's stages (`01-eval-closures-debruijn` through `06-first-class-poly`) remain the common reference for building an NbE-based elaborator ([elaboration-zoo](https://github.com/AndrasKovacs/elaboration-zoo/)).
- **Lean.** The official kernel is substitution-based ([*Type Checking in Lean 4*](https://ammkrn.github.io/type_checking_in_lean4/print.html)). The October 2026 announcement of Lean's extra verified kernels doesn't say how they reduce terms, so whether any of them uses NbE is unconfirmed here.

## ***Trade-offs & Open Problems***
---
*NbE trades a simple, fast evaluator for a second data representation and a harder correctness proof. The open questions are about η, sharing, and how much compiled machinery a kernel should trust.*

| Choice | Gain | Cost |
|---|---|---|
| NbE vs substitution | Fast β, no index shifting, clean η story | Two representations (terms and values) plus quote; more trusted code |
| Untyped vs typed read-back | Speed, glued evaluation | Loses unit-η and record-η unless special-cased (about 3.4x in one measurement) |
| Closures vs host-language functions (HOAS) | Closures can be inspected, serialized, compared and defunctionalized | HOAS is shorter and reuses the host's evaluator, but is opaque |
| Interpreted vs compiled evaluator | 2 to 5x and more from native code | The VM or the whole native compiler enters the trusted base |
| Full normalization vs lazy comparison | Simple: `nf t == nf u` | Can blow up exponentially; real checkers compare lazily and keep definitions folded |

Open problems:

- **Sharing and size explosion.** Normal forms can be exponentially larger than the terms that produce them (size explosion; see [[Cost Models for the Lambda Calculus]] for how useful sharing keeps strong reduction reasonable). Glued evaluation and lazy conversion avoid much of this, but there is no general bound, and quoted metavariable solutions can still grow.
- **η beyond functions.** Unit, records and strict propositions make conversion type-directed, which fights with the fast untyped path. Gould and Bowman's numbers are the first direct measurement.
- **Proof burden.** NbE correctness needs a semantic model (Kripke logical relations, PERs, gluing). McTT kept its theory to 12K lines of Rocq, but extending such proofs to the full feature set of Rocq or Lean (inductive families, universe polymorphism, sized or cubical features) is still research.
- **Trusting compiled reduction.** `native_compute` is fast precisely because it trusts OCaml's compiler. A verified compiled-NbE pipeline, in the spirit of [[Verified Compilers]], remains the suggested fix rather than a shipped one.
- **Non-termination.** NbE assumes a normalizing theory. Languages with general recursion or type-in-type (smalltt deliberately uses type-in-type) can make the checker loop, so they need fuel or careful unfolding policies.

## ***Resources***
---
*Start with the Wikipedia page or Abel's habilitation for the idea, the smalltt README and elaboration-zoo for building one, Boespflug et al. for compiled NbE, and McTT for the verified state of the art.*

**Origins and theory**
- [An inverse of the evaluation functional for typed λ-calculus](https://lics.siglog.org/1991/BergerSchwichtenber-Aninverseoftheevalu.html): Berger and Schwichtenberg, LICS 1991.
- [Normalization by Evaluation: Dependent Types and Impredicativity](https://www.cse.chalmers.se/~abela/habil.pdf): Abel, habilitation thesis. The best long-form account.
- [Normalization by Evaluation for Martin-Löf Type Theory with Typed Equality Judgements](https://www.cse.chalmers.se/~abela/lics07.pdf): Abel, Coquand and Dybjer, LICS 2007.
- [Normalisation by Evaluation for Type Theory, in Type Theory](https://arxiv.org/pdf/1612.02462v3): Altenkirch and Kaposi, 2016 to 2017.
- [Normalisation by evaluation](https://en.wikipedia.org/wiki/Normalisation_by_evaluation): Wikipedia, with SML code for reflect and reify.

**Partial evaluation and staging**
- [Pragmatic Aspects of Type-Directed Partial Evaluation](https://www.brics.dk/RS/96/15/): Danvy, BRICS RS-96-15.
- [Staged Compilation with Two-Level Type Theory](https://arxiv.org/pdf/2209.09729): Kovács, ICFP 2022.

**Compiled NbE**
- [A Compiled Implementation of Strong Reduction](https://xavierleroy.org/bibrefs/Gregoire-Leroy-02.html): Grégoire and Leroy, ICFP 2002.
- [Full Reduction at Full Throttle](https://core.ac.uk/download/49937575.pdf): Boespflug, Dénès and Grégoire, CPP 2011.
- [A Compiled Implementation of Normalization by Evaluation](https://www.proof.cit.tum.de/~nipkow/pubs/jfp12.html): Aehlig, Haftmann and Nipkow, JFP 2012.

**Building checkers**
- [smalltt](https://github.com/AndrasKovacs/smalltt): Kovács. High-performance elaboration, glued evaluation, benchmarks.
- [elaboration-zoo](https://github.com/AndrasKovacs/elaboration-zoo/): Kovács. Staged Haskell implementations from evaluation to first-class polymorphism.
- [Implementing a Modal Dependent Type Theory](https://www.danielgratzer.com/papers/2019-implementing-modal-dependent-type-theory.pdf): Gratzer, Sterling and Birkedal, ICFP 2019.
- [Type Checking in Lean 4](https://ammkrn.github.io/type_checking_in_lean4/print.html): the substitution-based alternative, for contrast.

**2025 to 2026**
- [McTT: A Verified Kernel for a Proof Assistant](https://hustmphrrr.github.io/asset/papers/icfp25-mctt.pdf): Jang et al., ICFP 2025.
- [Towards a Performance Comparison of Syntax and Type-Directed NbE](https://arxiv.org/html/2509.13489v1): Gould and Bowman, 2025.
- [An algorithmic reconstruction of normalisation by evaluation](https://zenodo.org/records/20574920): Yang, June 2026 preprint.
- [Normalization by Evaluation with Substitutions as Operations](https://arxiv.org/abs/2610.21131): Hu, October 2026.
- [Rocq 9.2.0 release](https://rocq-prover.org/changelog/2026-03-30-rocq-9.2.0): `native_compute` back on OCaml 5.

## ***Related Notes***
---
*The vault notes nearest to Normalization by Evaluation: the ideas it builds on and the ones that build on it.*

- [[Proof Assistant Kernels]] — Where conversion checking lives, and the trust cost of `vm_compute` and `native_compute`.
- [[Dependent and Refinement Types]] — The type theories whose definitional equality NbE decides.
- [[Type Systems and Inference]] — Bidirectional checking and unification, which call the evaluator constantly.
- [[Partial Evaluation and Self-Specializing Interpreters]] — Type-directed partial evaluation is NbE read as a specializer.
- [[Multi-Stage Programming]] — Staging-by-evaluation for two-level type theory.
- [[Closure Conversion and Defunctionalization]] — Closures as environment plus code, and McTT's defunctionalized closures.
- [[Effect Handlers and Delimited Continuations]] — shift/reset, used to extend NbE to sum types.
- [[Verified Compilers]] — The proposed fix for trusting the compiler under `native_compute`.
- [[Mechanized Language Specifications]] — Mechanized type theories and verified checkers like McTT.
- [[Operational Semantics]] — Abstract machines and environment-based evaluators that NbE builds on.
- [[CPS and ANF]] — Danvy's other line of work on deriving evaluators and compilers by program transformation.
- [[Environment Machines]] — SECD, CEK, Krivine's machine and the ZAM that `vm_compute` extends with accumulators.
- [[Cost Models for the Lambda Calculus]] — Whether strong reduction's step count is an honest time measure; a strong call-by-value machine derived from an NbE interpreter.
