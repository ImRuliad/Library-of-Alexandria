---
tags:
  - compilers
  - tail-recursion-modulo-cons
  - tail-calls
  - destination-passing-style
  - functional-programming
  - ocaml
  - koka
  - compiler-optimization
status: complete
sources:
  - https://ocaml.org/manual/tail_mod_cons.html
  - https://www.lix.polytechnique.fr/Labo/Gabriel.Scherer/doc/tmc-jfla-2021.pdf
  - https://arxiv.org/abs/2411.19397
  - https://export.arxiv.org/pdf/2411.19397
  - https://raw.githubusercontent.com/ocaml/ocaml/trunk/stdlib/list.ml
  - https://ocaml.org/changelog/2023-09-14-ocaml-510
  - https://ocaml.org/changelog/2026-06-19-ocaml-550
  - https://www.microsoft.com/en-us/research/uploads/prod/2023/07/trmc-popl23.pdf
  - https://microsoft.com/en-us/research/uploads/prod/2024/05/trmc-jfp-664eb3438fc91.pdf
  - https://www.cambridge.org/core/product/CCFFA4B8583A4924F002B0C377394303/core-reader
  - https://homepages.inf.ed.ac.uk/slindley/papers/fiptree.pdf
  - https://webspace.science.uu.nl/~swier004/publications/2025-icfp.pdf
  - https://raw.githubusercontent.com/koka-lang/koka/dev/support/vscode/koka.language-koka/whatsnew.md
  - https://raw.githubusercontent.com/koka-lang/koka/dev/readme.md
  - https://user.it.uu.se/%7Etorer/publ/remrec.html
  - https://sv.c.titech.ac.jp/minamide/papers/hole.popl98.pdf
  - https://people.csail.mit.edu/jaffer/r5rs/Proper-tail-recursion.html
  - https://bibtex.github.io/PLDI-1998-Clinger.html
  - https://jamesrwilcox.com/tail-mod-cons.html
  - https://wiki.haskell.org/Tail_recursion
  - https://arxiv.org/abs/2503.07489
  - https://arxiv.org/abs/2601.08529v1
  - https://gcc.gnu.org/gcc-15/changes.html
  - https://goals.rust-lang.org/2026/tail-call-loop-match.html
  - https://llvm.org/docs/Passes.html
created: 2026-11-29
updated: 2026-11-29
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Tail Calls and Proper Tail Recursion|Tail Calls and Proper Tail Recursion]]
    - [[#What "Modulo Cons" Means|What "Modulo Cons" Means]]
    - [[#Destinations and Holes|Destinations and Holes]]
    - [[#Contexts and Their Two Laws|Contexts and Their Two Laws]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#A Worked Example in OCaml|A Worked Example in OCaml]]
    - [[#What the Heap Looks Like|What the Heap Looks Like]]
    - [[#The Rules OCaml Enforces|The Rules OCaml Enforces]]
    - [[#Koka and First-Class Constructor Contexts|Koka and First-Class Constructor Contexts]]
    - [[#Beyond Cons: Other Contexts|Beyond Cons: Other Contexts]]
    - [[#Doing It by Hand, and the Lazy Alternative|Doing It by Hand, and the Lazy Alternative]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Tail recursion modulo cons (TRMC, OCaml calls it TMC) turns a recursive function whose last step is "wrap the recursive result in a constructor" into a loop that uses constant stack. It does this by allocating the constructor first with a hole in it, and passing the hole down so the callee writes its result straight into place.*

- **The target.** Functions like `let rec map f = function [] -> [] | x :: xs -> f x :: map f xs`. The recursive call is not a tail call, because a `::` cell still has to be built after it returns, so naive `map` needs one stack frame per list element ([OCaml manual](https://ocaml.org/manual/tail_mod_cons.html)).
- **The trick.** Build the `::` cell *before* the call with an empty tail field, then call a *destination-passing* version of `map` that fills that field and recurses in true tail position. Each partial cell "is mutated exactly once, and in the end the whole result is returned as an immutable list" ([Allain et al., POPL 2025](https://arxiv.org/abs/2411.19397)).
- **Old idea, recent compilers.** Described for Lisp by Risch (1973) and Friedman and Wise (1975); shipped in Koka in v2.0.3 (Aug 2020) and in OCaml in 4.14 (2022), where it is opt-in via `[@tail_mod_cons]` ([Leijen and Lorenzen, POPL 2023](https://www.microsoft.com/en-us/research/uploads/prod/2023/07/trmc-popl23.pdf); [OCaml manual](https://ocaml.org/manual/tail_mod_cons.html)).
- **Generalized to contexts.** Leijen and Lorenzen show cons is one instance of "tail recursion modulo *context*": any context with composition and application laws works, including monoids, CPS evaluation contexts and defunctionalized contexts ([POPL 2023](https://www.microsoft.com/en-us/research/uploads/prod/2023/07/trmc-popl23.pdf)).
- **Now a language feature.** Koka exposes *first-class constructor contexts* (`ctx Cons(x, hole)`), which let purely functional top-down binary search trees outperform plain C for move-to-root, splay and zip trees, and stay within about 15% of C given the same allocator ([Lorenzen et al., PLDI 2024](https://homepages.inf.ed.ac.uk/slindley/papers/fiptree.pdf)).
- **Proved correct.** The OCaml transformation was verified for an idealized calculus in Coq with Iris and Simuliris ([POPL 2025](https://arxiv.org/abs/2411.19397)).

## ***The Problem***
---
*Building a list or tree recursively is the most natural code in a functional language, and it is exactly the code that overflows the stack on big inputs. Every standard workaround costs speed, allocation or clarity.*

Take `map`. There are four common ways to write it, and each pays somewhere:

| Version | Stack | Extra heap | Cost reported |
|---|---|---|---|
| Naive `f x :: map f xs` | one frame per element | none | fastest on small lists; overflows or slows on large ones |
| Accumulator, then `List.rev` | constant | a second full list | "35% slower on lists of size 10" than the direct version ([Bour, Clément and Scherer](https://www.lix.polytechnique.fr/Labo/Gabriel.Scherer/doc/tmc-jfla-2021.pdf)) |
| [[CPS and ANF\|CPS]] (pass a continuation) | constant | one closure per element | a toy CPS version was "100% slower" with "130% more allocations" than non-tail recursion (same paper) |
| Hand-tuned hybrids (Base, Containers) | bounded | some | 55 to 78 lines of code vs 5 for the naive version ([POPL 2025, §3.4](https://export.arxiv.org/pdf/2411.19397)) |

The libraries' hybrids switch from the naive version to an accumulator version past some depth, unroll loops, and so on. They are fast, but they are long and each library reinvented them. TRMC asks the compiler to produce the fast, stack-safe version from the five-line source.

How much this matters depends on the runtime. In OCaml 4, native code runs on the OS stack, so a deep `map` hits the OS limit. In OCaml 5, native code "doesn't use the system stack for OCaml calls" and the default limit is at least 512 MiB, so the manual calls TMC "less important on OCaml 5", though it still helps speed in some cases ([OCaml manual](https://ocaml.org/manual/tail_mod_cons.html)).

## ***Foundations***
---
*Three ideas combine here: tail calls that reuse the caller's frame, data structures with a hole that someone will fill later, and an algebra of contexts that says when it is legal to move work from after a call to before it.*

### Tail Calls and Proper Tail Recursion

A call is a **tail call** when the caller has nothing left to do after it returns, so the callee can reuse the caller's stack frame and jump instead of call. Scheme made this a language guarantee: "A Scheme implementation is properly tail-recursive if it supports an unbounded number of active tail calls", where a call "is *active* if the called procedure may still return" ([R5RS](https://people.csail.mit.edu/jaffer/r5rs/Proper-tail-recursion.html)). Clinger later gave the guarantee a precise space-complexity meaning ([Clinger, PLDI 1998](https://bibtex.github.io/PLDI-1998-Clinger.html)).

In C and LLVM it is an optimization, not a promise. LLVM's `tailcallelim` "transforms calls of the current function (self recursion) followed by a return instruction" into a branch ([LLVM Passes](https://llvm.org/docs/Passes.html)); see [[Classic Optimizations]]. In [[CPS and ANF|CPS]] every call is a tail call, which is why CPS is one escape hatch for deep recursion.

### What "Modulo Cons" Means

A call is in **tail position modulo cons** when the only thing between it and the function's return is a constructor application whose *other* fields are already known. James Wilcox puts it as: "the only thing standing between the recursive call and the final result is a call to `cons` with a known value" ([Wilcox 2014](https://jamesrwilcox.com/tail-mod-cons.html)).

| Expression | Tail modulo cons? | Why |
|---|---|---|
| `f x :: map f xs` | yes | only `::` after the call, and `f x` can be computed first |
| `Node (l, v, insert x r)` | yes | constructor with one recursive argument |
| `1 + length xs` | no | `+` is not a constructor; OCaml warns that the attribute is never used ([manual](https://ocaml.org/manual/tail_mod_cons.html)) |
| `Node (map f l, v, map f r)` | only one of the two calls | a constructor has one hole to fill at a time |

### Destinations and Holes

A **destination** is a memory location the callee must write its result into, instead of returning it. The caller allocates the cell, and the callee fills it. Three older ideas feed in:

- **Prolog.** Unification variables and difference lists already work like this: `append` builds the output list top-down by binding an unbound tail variable ([Bour, Clément and Scherer, §1.4](https://www.lix.polytechnique.fr/Labo/Gabriel.Scherer/doc/tmc-jfla-2021.pdf)).
- **Minamide's holes.** Minamide gave a typed functional interface to "data structures with a hole", using a linear (affine) type system so a hole can be filled exactly once, safely in place ([Minamide, POPL 1998](https://sv.c.titech.ac.jp/minamide/papers/hole.popl98.pdf)). With that discipline, composition and application "can now directly update the hole in-place and are constant time" ([PLDI 2024, §3.2](https://homepages.inf.ed.ac.uk/slindley/papers/fiptree.pdf)). This is the uniqueness idea from [[Linear and Uniqueness Types]].
- **Uniqueness at run time.** Without a linear type system, a runtime can still check that a context is unshared before writing into it, which is what Koka does with [[Reference Counting and Reuse|Perceus reference counts]] ([POPL 2023, §5.2](https://www.microsoft.com/en-us/research/uploads/prod/2023/07/trmc-popl23.pdf)).

### Contexts and Their Two Laws

Leijen and Lorenzen treat the "work left over after the call" as a value of an abstract type $\mathsf{ctx}\;\tau$ with three operations: build a context from an expression with a hole, compose two contexts ($\bullet$), and apply a context to a value ($\mathsf{app}$). Any implementation works as long as two laws hold ([POPL 2023, §3.1](https://www.microsoft.com/en-us/research/uploads/prod/2023/07/trmc-popl23.pdf)):

$$\mathsf{app}(\mathsf{ctx}\;E,\; e) = E[e] \qquad\qquad \mathsf{app}(k_1 \bullet k_2,\; e) = \mathsf{app}(k_1,\; \mathsf{app}(k_2,\; e))$$

**In plain English:** applying a context means plugging a value into its hole, and applying two composed contexts means plugging into the inner one and then the outer one.

From these laws they *calculate* the transformation instead of stating it. A function body of the form $E[f\,e']$, where $E$ is an allowed context, becomes a tail call that carries the accumulated context, and a base case $e$ becomes $\mathsf{app}(k, e)$:

$$f(x) = E[f(e')] \;\;\Longrightarrow\;\; f'(x, k) = f'(e',\; k \bullet \mathsf{ctx}\,E)$$

So `map` becomes `map'(xx, f, k • ctx Cons(y, □))`, with `app k Nil` at the end of the list (the POPL paper's §3.3 output, in its pseudo-ML). The interesting choice is how to represent `ctx`, which is what the next sections are about.

## ***How We Got Here***
---
*The idea is about fifty years old in Lisp and Prolog, but mainstream compilers adopted it only after 2020, once uniqueness checks and destination-passing IRs made the in-place write safe to generate automatically.*

```mermaid
timeline
    title Tail recursion modulo cons
    1973 : Risch, REMREC removes recursion from Lisp functions
    1975 : Friedman and Wise describe the modulo-cons fragment
    1998 : Minamide's typed data structures with a hole
         : Clinger defines proper tail recursion precisely
    2016 : Bour adds initializing writes to OCaml's Lambda IR
    2020 : Koka v2.0.3 ships TRMC
    2021 : OCaml TMC merged (released in 4.14, 2022)
    2023 : POPL, tail recursion modulo context
         : OCaml 5.1 makes 14 stdlib functions TMC
         : Koka v2.6.0 adds first-class constructor contexts
    2024 : PLDI, functional binary search trees via contexts
    2025 : POPL, OCaml TMC verified in Coq and Iris
         : Koka v3.2.0 switches holes to the hole keyword
         : JFP extended version, Destination Calculus at OOPSLA
```

- **Lisp, 1973 to 1975.** Tore Risch's REMREC converted "certain classes of recursive Lisp functions into equivalent non-recursive ones without introducing stacks" ([Risch 1973](https://user.it.uu.se/%7Etorer/publ/remrec.html)). Friedman and Wise described the modulo-cons fragment in prose in 1975 ([Leijen and Lorenzen, §1](https://microsoft.com/en-us/research/uploads/prod/2024/05/trmc-jfp-664eb3438fc91.pdf)).
- **Types for holes, 1998.** Minamide's calculus made hole-filling safe in a typed functional language ([Minamide 1998](https://sv.c.titech.ac.jp/minamide/papers/hole.popl98.pdf)).
- **OCaml, 2016 to 2023.** "In 2016, in preparation for our TMC work, Frédéric Bour extended the Lambda intermediate representation" with an explicit initializing write ([Bour, Clément and Scherer, §5.1](https://www.lix.polytechnique.fr/Labo/Gabriel.Scherer/doc/tmc-jfla-2021.pdf)). The transformation was merged in November 2021 ([POPL 2025](https://arxiv.org/abs/2411.19397)) and released in OCaml 4.14 ([manual](https://ocaml.org/manual/tail_mod_cons.html)). OCaml 5.1 (September 2023) used it to make "14 standard library functions" tail-recursive, including `List.map`, `List.append` and `List.concat_map` ([OCaml 5.1 changelog](https://ocaml.org/changelog/2023-09-14-ocaml-510)).
- **Koka, 2020 to 2025.** "The Koka compiler has a full implementation [of] the TRMC algorithm... for constructor contexts" since v2.0.3 (Aug 2020) ([POPL 2023, §8](https://www.microsoft.com/en-us/research/uploads/prod/2023/07/trmc-popl23.pdf)). v2.6.0 (Dec 2023) started "Using the new first-class constructor contexts to improve efficiency of various `std/core` functions", and v3.2.0 (July 2025) requires "the hole in a constructor context... with the `hole` keyword" ([Koka whatsnew](https://raw.githubusercontent.com/koka-lang/koka/dev/support/vscode/koka.language-koka/whatsnew.md)).
- **Theory, 2023 to 2025.** The POPL 2023 paper generalized cons to contexts; its extended version appeared in the Journal of Functional Programming, vol. 35, e22, in October 2025 ([JFP](https://www.cambridge.org/core/product/CCFFA4B8583A4924F002B0C377394303/core-reader)).

## ***How It Works***
---
*The compiler makes two versions of the function: the normal one, and a destination-passing one that writes into a hole. The normal one allocates the first cell and calls the destination-passing one once; from then on every recursive call is a real tail call that writes one cell and moves on.*

### A Worked Example in OCaml

Source, with the opt-in attribute ([OCaml manual](https://ocaml.org/manual/tail_mod_cons.html)):

```ocaml
let[@tail_mod_cons] rec map f l =
  match l with
  | [] -> []
  | x :: xs -> f x :: map f xs
```

The compiler generates a direct-style `map` and a destination-passing `map_dps`. The sketch below follows the manual's description; it is illustrative pseudo-OCaml, not compilable source, because `Hole`, the mutable cons and `dst.idx <- v` only exist in the compiler's Lambda IR:

```ocaml
(* illustrative: what the TMC pass produces, written as pseudo-OCaml *)
let rec map f l =
  match l with
  | [] -> []
  | x :: xs ->
      let y = f x in                        (* evaluate the known field first *)
      let dst = y ::{mutable} Hole in        (* allocate the cell with a hole  *)
      map_dps dst 1 f xs;                    (* not a tail call, but only once *)
      dst

and map_dps dst idx f l =
  match l with
  | [] -> dst.idx <- []                      (* fill the last hole            *)
  | x :: xs ->
      let y = f x in
      let dst' = y ::{mutable} Hole in
      dst.idx <- dst';                       (* link the previous cell        *)
      map_dps dst' 1 f xs                    (* a true tail call              *)
```

The manual's description, step by step: `y :: map f xs` "becomes allocation of a mutable block `y ::{mutable} Hole`", which is passed to `map_dps` with a destination and field index; `map_dps` writes each new cell into `dst.idx` and recurses in tail position; and the initial call from `map` to `map_dps` "is not a tail call, but it happens only once" ([OCaml manual](https://ocaml.org/manual/tail_mod_cons.html)). The transformation runs on the untyped Lambda IR, because OCaml's type system "cannot express partially initialized cells" ([POPL 2025, §1.2](https://export.arxiv.org/pdf/2411.19397)).

### What the Heap Looks Like

Mapping `f` over `[a; b; c]`. Each step allocates a cell whose tail is a hole, writes the previous hole to point at it, and passes the new hole down:

```mermaid
flowchart LR
    subgraph S1["after map: first cell"]
        A1["f a :: □"]
    end
    subgraph S2["after map_dps step 1"]
        B1["f a :: •"] --> B2["f b :: □"]
    end
    subgraph S3["after map_dps step 3"]
        C1["f a :: •"] --> C2["f b :: •"] --> C3["f c :: •"] --> C4["[]"]
    end
    S1 --> S2 --> S3
```

The stack holds one frame for `map` and one for the current `map_dps` at all times. The list is built front to back, so no reversal is needed, and the result is an ordinary immutable list once the last hole is filled.

### The Rules OCaml Enforces

OCaml's design makes TMC "an explicit program transformation, not an implicit optimization" ([manual](https://ocaml.org/manual/tail_mod_cons.html)), and the compiler "does not make choices on the user's behalf" in ambiguous cases ([Bour, Clément and Scherer, §2](https://www.lix.polytechnique.fr/Labo/Gabriel.Scherer/doc/tmc-jfla-2021.pdf)):

- **One call per constructor.** "The transformation can only turn one of these calls into a tail call." With two recursive arguments, as in a tree map, the compiler reports an ambiguity and asks you to mark one with `[@tailcall]` ([manual](https://ocaml.org/manual/tail_mod_cons.html)).
- **Purely syntactic.** Eligibility is "purely syntactic": hoisting the call into a `let` before the constructor takes it out of TMC position (same).
- **Evaluation order changes.** "The constructor argument that is transformed into tail-position will always be evaluated last" (same). The authors argue this is "perfectly valid for the source program", since OCaml leaves constructor-argument order unspecified ([JFLA paper, §5.3](https://www.lix.polytechnique.fr/Labo/Gabriel.Scherer/doc/tmc-jfla-2021.pdf)).
- **First-order and local.** Calls through function parameters, to unannotated functions, across modules, or indirect calls stay non-tail; warnings 71, 72 and 51 flag them. The manual recommends `[@tailcall]` "on all callsites that should not consume any stack space" ([manual](https://ocaml.org/manual/tail_mod_cons.html)).
- **Nested constructors are compressed.** For `x :: x :: dup xs`, the pass keeps a stack of pending constructors and only reifies it at the recursive call, so no intermediate destination is written ([POPL 2025, §3.3](https://export.arxiv.org/pdf/2411.19397)).

The stdlib's own `List.map` shows the pattern combined with two-at-a-time unrolling ([stdlib list.ml](https://raw.githubusercontent.com/ocaml/ocaml/trunk/stdlib/list.ml)):

```ocaml
let[@tail_mod_cons] rec map f = function
    [] -> []
  | [a1] ->
      let r1 = f a1 in
      [r1]
  | a1::a2::l ->
      let r1 = f a1 in
      let r2 = f a2 in
      r1::r2::map f l
```

Unrolling matters because TMC alone was slower than the naive version on small lists: in the POPL 2025 benchmarks (OCaml 5.1), the non-tail version beat `tmc` up to about $10^4$ elements, while `tmc-unrolled` matched the hand-tuned libraries on small lists and plain `tmc` on large ones ([POPL 2025, §3.4](https://export.arxiv.org/pdf/2411.19397)).

### Koka and First-Class Constructor Contexts

Koka represents a constructor context as a Minamide-style pair: a `res` field "pointing to the final result object" and a `hole` field that "points directly at the field containing the hole". Applying it is `Ctx(res,hole) -> { hole := x; res }` ([JFP version, §2.2](https://microsoft.com/en-us/research/uploads/prod/2024/05/trmc-jfp-664eb3438fc91.pdf)). When the context is unique, "the hole inside a unique context is updated in-place in constant time" (§6.2.6). When it is shared, for example because a multi-shot [[Effect Handlers and Delimited Continuations|effect handler]] resumed twice, Koka copies instead: "we can actually traverse the context at runtime and create a fresh copy" ([POPL 2023, §6.1](https://www.microsoft.com/en-us/research/uploads/prod/2023/07/trmc-popl23.pdf)).

Koka also lets you write contexts yourself. "A constructor context [is] a sequence of constructor applications that ends in a single hole"; `c1 ++ c2` composes and `c ++. v` fills ([PLDI 2024, §2.3](https://homepages.inf.ed.ac.uk/slindley/papers/fiptree.pdf)). A top-down `map`, illustrative and not compiled here, written with the `hole` keyword that v3.2.0 introduced (the papers use the older `_`):

```koka
// illustrative Koka (v3.2+ syntax)
fun map-td( xs : list<a>, f : a -> e b, acc : ctx<list<b>> ) : e list<b>
  match xs
    Cons(x, xx) -> map-td( xx, f, acc ++ ctx Cons(f(x), hole) )
    Nil         -> acc ++. Nil
```

The PLDI 2024 paper uses the same move for trees: top-down move-to-root insertion carries a left and right context and ends with `Node( accl ++. l, x, accr ++. r )`. Its measured result: "our purely functional fip derived versions always outperform C for move-to-root, splay, and zip-trees!" Against an "equalized" C that uses the same allocator (mimalloc), the top-down versions were "at most 15% slower for top-down move-to-root trees, and only 6% slower for top-down zip-trees", and red-black trees were slower still, about 25% for top-down and almost 50% for bottom-up ([PLDI 2024, §7](https://homepages.inf.ed.ac.uk/slindley/papers/fiptree.pdf)).

### Beyond Cons: Other Contexts

The context laws accept other representations, and each gives a known transformation ([POPL 2023, §4](https://www.microsoft.com/en-us/research/uploads/prod/2023/07/trmc-popl23.pdf)):

| Context | Representation of `ctx` | What you get |
|---|---|---|
| Constructor | result pointer + hole pointer | TRMC with in-place hole filling |
| Monoid or associative operator | the accumulated value | the accumulator transformation: `1 + length xs` becomes `length_acc xs (acc + 1)` |
| Exponent, semiring | a small tuple of numbers | accumulators for e.g. `a * f(x) + b` patterns |
| Evaluation context | a closure | [[CPS and ANF\|CPS]] |
| Defunctionalized evaluation context | a data structure | a zipper; see [[Closure Conversion and Defunctionalization]] |

The paper's claim for linear control: "the TRMc transformed functions are always as fast or faster than using manual alternatives" ([POPL 2023, abstract](https://www.microsoft.com/en-us/research/uploads/prod/2023/07/trmc-popl23.pdf)).

### Doing It by Hand, and the Lazy Alternative

Without compiler support you can write the destination-passing version yourself with mutable pairs. Wilcox's Racket version allocates a pair with its `car` filled and lets the recursive helper `set-mcdr!` the tail, reporting roughly 15% faster than the reverse-based version ([Wilcox 2014](https://jamesrwilcox.com/tail-mod-cons.html)).

Lazy languages mostly sidestep the problem. Haskell's *guarded recursion*, "where any recursive calls occur within a data constructor", lets "the result of the function... be consumed lazily", so producing a list this way is usually more of a productivity question than a stack question ([Haskell wiki](https://wiki.haskell.org/Tail_recursion)).

## ***Where It Is Now***
---
*As of late 2026, TRMC is a stable, opt-in feature in OCaml and a built-in plus a first-class language feature in Koka. Research has moved on to typing destinations in pure languages, while systems languages are still working on plain guaranteed tail calls.*

- **OCaml (Nov 2026).** OCaml 5.5.0 shipped in June 2026 with no TMC changes in its changelog ([OCaml 5.5.0](https://ocaml.org/changelog/2026-06-19-ocaml-550)); the feature is still the explicit `[@tail_mod_cons]` transformation. The trunk stdlib annotates `init`, `map`, `mapi`, `map2`, `filter_map`, `concat_map`, `of_seq` and more ([list.ml](https://raw.githubusercontent.com/ocaml/ocaml/trunk/stdlib/list.ml)).
- **Koka (Nov 2026).** The readme lists v3.2.9 (17 September 2026) as the latest release ([Koka readme](https://raw.githubusercontent.com/koka-lang/koka/dev/readme.md)). Constructor contexts are used inside `std/core`, and holes are written `hole` since v3.2.0 ([whatsnew](https://raw.githubusercontent.com/koka-lang/koka/dev/support/vscode/koka.language-koka/whatsnew.md)).
- **Verification.** Allain, Bour, Clément, Pottier and Scherer (POPL 2025) proved a "termination-preserving behavioral refinement" for an idealized untyped calculus in Coq with Iris, and describe it as the first use of Simuliris to prove a compiler transformation; the proof does not cover all of OCaml ([POPL 2025](https://arxiv.org/abs/2411.19397)). See [[Verified Compilers]].
- **Destinations in pure languages.** Bagrel and Spiwack's *Destination Calculus* gives a linear λ-calculus for "purely functional memory writes", with a modal type system for linearity and scopes and a Coq proof of type safety ([arXiv 2503.07489](https://arxiv.org/abs/2503.07489)); Bagrel's January 2026 thesis adapts it to Haskell and reports encouraging results for mapping large lists and trees ([arXiv 2601.08529](https://arxiv.org/abs/2601.08529v1)).
- **Spreading to new constructs.** *First-Order Laziness* (ICFP 2025) derives its constant-stack evaluator of lazy constructors by the same equational TRMC-style reasoning ([Lorenzen et al. 2025](https://webspace.science.uu.nl/~swier004/publications/2025-icfp.pdf)).
- **Plain guaranteed tail calls in systems languages.** GCC 15 (2025) added "A `musttail` statement attribute... to enforce tail calls" ([GCC 15](https://gcc.gnu.org/gcc-15/changes.html)), matching Clang's `[[clang::musttail]]`. Rust's `become` is still unstable: the 2026 project goal says it and `loop_match` "still require substantial work", with an experimental `extern "tail"` ABI planned ([Rust goal](https://goals.rust-lang.org/2026/tail-call-loop-match.html)). [[WebAssembly]] 3.0 standardized `return_call`. None of these do the modulo-cons part; they are the floor TRMC builds on.

## ***Trade-offs & Open Problems***
---
*TRMC is close to free for linear code, but it quietly mutates immutable data, reorders evaluation, doubles the function's code, and depends on the call being in exactly the right syntactic spot.*

- **Mutating "immutable" blocks.** The DPS version writes into a cell after allocating it. That is safe because each hole is owned by one writer, but it interacts with the GC: filling a hole in a cell that was already promoted triggers the write barrier, a "GC effect" the JFLA authors saw in micro-benchmarks and worked around ([JFLA paper, App. A.2](https://www.lix.polytechnique.fr/Labo/Gabriel.Scherer/doc/tmc-jfla-2021.pdf)). See [[Garbage Collection]].
- **Non-linear control breaks the ownership argument.** `call/cc` or multi-shot continuations can resume the same destination twice, so OCaml's authors note TMC may need disabling for such users ([JFLA paper, §5.2](https://www.lix.polytechnique.fr/Labo/Gabriel.Scherer/doc/tmc-jfla-2021.pdf)); Koka instead copies shared contexts, at a cost linear in the context path ([PLDI 2024, §3.2](https://homepages.inf.ed.ac.uk/slindley/papers/fiptree.pdf)).
- **One hole at a time.** Only one recursive argument per constructor can become a tail call, so tree maps still use stack proportional to the depth of the other branch.
- **Syntactic fragility.** A harmless-looking refactor (binding the recursive result with `let`) silently drops the optimization, which is why OCaml made the feature explicit and added warnings.
- **Code size and small inputs.** Each annotated function compiles to two versions, and the DPS path can be slower than plain recursion on short lists unless unrolled ([POPL 2025, §3.4](https://export.arxiv.org/pdf/2411.19397)).
- **Open: typing holes in the source language.** Minamide needed affine types; Koka uses run-time uniqueness checks; Destination Calculus uses modes. Which of these a mainstream typed language will adopt is still open ([Destination Calculus](https://arxiv.org/abs/2503.07489)).
- **Open: full-language proofs.** The Coq proof covers an idealized calculus without higher-order calls or module boundaries ([POPL 2025](https://export.arxiv.org/pdf/2411.19397)).

## ***Resources***
---
*Papers first, then the implementation documentation, then explainers.*

**Papers**
- [REMREC: a program for automatic recursion removal in Lisp](https://user.it.uu.se/%7Etorer/publ/remrec.html): Risch, Uppsala, 1973.
- [A Functional Representation of Data Structures with a Hole](https://sv.c.titech.ac.jp/minamide/papers/hole.popl98.pdf): Minamide, POPL 1998.
- [Proper Tail Recursion and Space Efficiency](https://bibtex.github.io/PLDI-1998-Clinger.html): Clinger, PLDI 1998.
- [Tail Modulo Cons](https://www.lix.polytechnique.fr/Labo/Gabriel.Scherer/doc/tmc-jfla-2021.pdf): Bour, Clément and Scherer, JFLA 2021. The OCaml design and first benchmarks.
- [Tail Recursion Modulo Context: An Equational Approach](https://www.microsoft.com/en-us/research/uploads/prod/2023/07/trmc-popl23.pdf): Leijen and Lorenzen, POPL 2023; [extended version](https://microsoft.com/en-us/research/uploads/prod/2024/05/trmc-jfp-664eb3438fc91.pdf), [JFP 35 e22, 2025](https://www.cambridge.org/core/product/CCFFA4B8583A4924F002B0C377394303/core-reader).
- [The Functional Essence of Imperative Binary Search Trees](https://homepages.inf.ed.ac.uk/slindley/papers/fiptree.pdf): Lorenzen, Leijen, Swierstra and Lindley, PLDI 2024.
- [Tail Modulo Cons, OCaml, and Relational Separation Logic](https://arxiv.org/abs/2411.19397): Allain, Bour, Clément, Pottier and Scherer, POPL 2025.
- [Destination Calculus](https://arxiv.org/abs/2503.07489): Bagrel and Spiwack, 2025; [Bagrel's thesis](https://arxiv.org/abs/2601.08529v1), 2026.
- [First-Order Laziness](https://webspace.science.uu.nl/~swier004/publications/2025-icfp.pdf): Lorenzen, Leijen, Swierstra and Lindley, ICFP 2025.

**Implementations**
- [OCaml manual: The "Tail Modulo Constructor" program transformation](https://ocaml.org/manual/tail_mod_cons.html).
- [OCaml stdlib list.ml](https://raw.githubusercontent.com/ocaml/ocaml/trunk/stdlib/list.ml) and the [OCaml 5.1 changelog](https://ocaml.org/changelog/2023-09-14-ocaml-510).
- [Koka whatsnew](https://raw.githubusercontent.com/koka-lang/koka/dev/support/vscode/koka.language-koka/whatsnew.md) and [readme](https://raw.githubusercontent.com/koka-lang/koka/dev/readme.md).
- [GCC 15 changes](https://gcc.gnu.org/gcc-15/changes.html) (`musttail`); [Rust 2026 goal: tail calls and loop_match](https://goals.rust-lang.org/2026/tail-call-loop-match.html).

**Explainers**
- [Tail Recursion Modulo Cons](https://jamesrwilcox.com/tail-mod-cons.html): Wilcox, 2014. The hand-written Racket version.
- [R5RS: Proper tail recursion](https://people.csail.mit.edu/jaffer/r5rs/Proper-tail-recursion.html).
- [Haskell wiki: Tail recursion](https://wiki.haskell.org/Tail_recursion). Guarded recursion under laziness.

## ***Related Notes***
---
*The neighbours: other ways to remove stack use, the uniqueness machinery that makes in-place writes safe, and the runtimes that care.*

- [[Classic Optimizations]] — Plain tail call elimination, the baseline TRMC extends.
- [[CPS and ANF]] — CPS is the general fallback context, and the reason every call can be a tail call.
- [[Closure Conversion and Defunctionalization]] — Defunctionalizing the continuation gives the zipper instance of the context laws.
- [[Linear and Uniqueness Types]] — Minamide's affine holes and the uniqueness discipline destinations need.
- [[Reference Counting and Reuse]] — Perceus uniqueness checks that let Koka fill holes in place; FBIP and `fip` code built on contexts.
- [[Effect Handlers and Delimited Continuations]] — Multi-shot resumption is why shared contexts must be copied.
- [[Region-Based Memory Management]] — Another place where tail calls and memory lifetimes collide (`[@nontail]` in OxCaml).
- [[Garbage Collection]] — Write barriers and promotion when a hole in an old cell is filled.
- [[Verified Compilers]] — The Coq, Iris and Simuliris proof of OCaml's TMC pass.
- [[Intermediate Representations]] — OCaml's Lambda IR, where partially initialized blocks are legal.
- [[WebAssembly]] — Wasm 3.0 `return_call`, guaranteed tail calls as a compilation target.
- [[Calling Conventions and ABIs]] — Planned: why guaranteed tail calls need matching signatures or a special ABI like LLVM `tailcc`.
