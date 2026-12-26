---
tags:
  - compilers
  - foundations
  - type-systems
  - modules
  - abstract-types
  - existential-types
  - ocaml
  - standard-ml
  - functors
status: complete
sources:
  - https://www.cs.tufts.edu/~nr/cs257/archive/dave-macqueen/history-of-ml.pdf
  - https://homepages.inf.ed.ac.uk/gdp/publications/Abstract_existential.pdf
  - https://www.cs.cmu.edu/~crary/819-f09/HarperEtal89.pdf
  - https://www.cs.cmu.edu/~rwh/papers/sharing/popl94.pdf
  - https://xavierleroy.org/publi/applicative-functors.pdf
  - https://people.mpi-sws.org/~rossberg/f-ing/
  - https://people.mpi-sws.org/~rossberg/f-ing/f-ing-jfp-draft.pdf
  - https://research.google/pubs/1ml-core-and-modules-united-f-ing-first-class-modules/
  - https://people.mpi-sws.org/~rossberg/1ml/
  - https://ocaml.org/manual/moduleexamples.html
  - https://ocaml.org/manual/generativefunctors.html
  - https://ocaml.org/manual/5.3/firstclassmodules.html
  - https://ocaml.org/manual/5.5/firstclassmodules.html
  - https://ocaml.org/changelog/2026-06-19-ocaml-550
  - https://lwn.net/Articles/1080599/
  - https://ocaml.org/manual/flambda.html
  - https://dev.realworldocaml.org/compiler-backend.html
  - https://homepages.inf.ed.ac.uk/wadler/realworld/mlton.html
  - https://mlton.sourceforge.io/Defunctorize
  - https://arxiv.org/abs/1512.01895
  - https://plv.mpi-sws.org/backpack/
  - https://www.haskell.org/ghc/blog/20170723-ghc-8.2.11-released.html
  - https://iris-project.org/pdfs/2026-icfp-modecrossing.pdf
created: 2026-12-12
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Structures, Signatures, Functors|Structures, Signatures, Functors]]
    - [[#Abstract Types Are Existential Types|Abstract Types Are Existential Types]]
    - [[#Why Plain Existentials Are Not Enough|Why Plain Existentials Are Not Enough]]
    - [[#Translucency - Hiding Some Types and Showing Others|Translucency - Hiding Some Types and Showing Others]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Sealing in OCaml and Standard ML|Sealing in OCaml and Standard ML]]
    - [[#Functors and with type|Functors and with type]]
    - [[#Applicative versus Generative Functors|Applicative versus Generative Functors]]
    - [[#F-ing Modules - Elaborating Everything into System F-omega|F-ing Modules - Elaborating Everything into System F-omega]]
    - [[#First-Class Modules and Modular Explicits|First-Class Modules and Modular Explicits]]
    - [[#1ML - One Language Instead of Two|1ML - One Language Instead of Two]]
    - [[#What the Compiler Emits|What the Compiler Emits]]
    - [[#Modules Elsewhere - Haskell, Rust, Swift|Modules Elsewhere - Haskell, Rust, Swift]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*An ML module system lets you package types and code together, write an interface (signature) that hides some of the types, and write functions from modules to modules (functors). Hiding a type behind a signature is an existential type with a name, and that is the same idea Rust's `impl Trait` aliases and Swift's `some P` revisit today.*

- **Three pieces.** A *structure* bundles type and value definitions. A *signature* is its interface. A *functor* is a module parameterised by another module, like `Set.Make(Int)` ([OCaml manual, ch. 2](https://ocaml.org/manual/moduleexamples.html)). MacQueen proposed this design for Standard ML in 1984 to 1985 ([MacQueen, Harper, Reppy, HOPL IV 2020](https://www.cs.tufts.edu/~nr/cs257/archive/dave-macqueen/history-of-ml.pdf)).
- **Sealing makes a type abstract.** Ascribing a signature that says `type t` without a definition hides the representation. Outside code can pass `t` values around but can't see they are `int`s, so the module's invariants can't be broken from outside.
- **The theory.** An abstract type is a value of existential type, $\exists t.\,\tau(t)$ ([Mitchell and Plotkin, 1988](https://homepages.inf.ed.ac.uk/gdp/publications/Abstract_existential.pdf)). ML modules add *names* for the hidden types (`Counter.t`) and *equations* for the types you choose to reveal (`with type elt = int`), which Harper and Lillibridge called translucent sums and Leroy called manifest types (both POPL 1994).
- **Applicative versus generative.** Does `F(A).t = F(A).t` for two separate applications? Standard ML says no (each application makes new types); OCaml says yes for functors applied to the same path ([Leroy, POPL 1995](https://xavierleroy.org/publi/applicative-functors.pdf)) and added explicit generative functors `F ()` in 4.02.
- **One unifying account.** *F-ing modules* (Rossberg, Russo, Dreyer; TLDI 2010, JFP 2014) shows the whole module language translates into plain System Fω: signatures become $\exists$ types, sealing is packing, functors are polymorphic functions ([F-ing modules](https://people.mpi-sws.org/~rossberg/f-ing/)). *1ML* (Rossberg, ICFP 2015, JFP 2018) uses that to merge modules and the core language into one.
- **Compilation.** Types are erased. A structure becomes a record of its values and a functor becomes a function from records to records, so a functor call costs indirect field loads unless the compiler inlines it (OCaml flambda) or removes functors before optimizing (MLton).
- **December 2026.** OCaml 5.5 (June 2026) added *modular explicits*, functions that take a module argument with a dependent result type ([OCaml 5.5 release](https://ocaml.org/changelog/2026-06-19-ocaml-550)). OxCaml puts thread-safety kinds on abstract types ([Mode Crossing, ICFP 2026](https://iris-project.org/pdfs/2026-icfp-modecrossing.pdf)).

---

## ***The Problem***

---

*Large programs need boundaries: a way to say "this is the interface, the rest is mine to change". The hard part is doing that for types, so the boundary hides representations without forcing every use to go through a box or a runtime check.*

Take a counter whose value must only ever increase. If its type is just `int`, any code can write `c - 5`. To protect the invariant you want a type `t` that outside code can hold, store and pass to your functions, but can't take apart.

You also want to *reuse* code over interfaces. A balanced-tree set works for any element type with a comparison function. You could make it generic over the element type and pass `compare` to every call, but then two sets built with different comparisons have the same type and can be mixed by mistake. You want "a set ordered by *this* comparison" to be its own type.

And you want all this **statically**: no runtime tags, no casts, and type checking that terminates. Object systems solve part of this with classes and private fields, but they hide *values* (fields), not *types*, and they tie the interface to one value at run time.

ML modules answer all three, and the questions they raised (when are two abstract types equal, how much can a signature reveal, can modules be values) are the same ones [[Naming Opaque Types]] and [[Opaque Result Types and Type Erasure]] face in Rust and Swift.

---

## ***Foundations***

---

*Four ideas carry the rest of the note: the three kinds of module, the reading of abstract types as existentials, why ML needed more than plain existentials, and translucency.*

### Structures, Signatures, Functors

*These are the three things a module system lets you write. Most of the theory is about what happens to types when they cross a signature or a functor.*

The HOPL history puts it in one sentence: "The main elements of the design were signatures (interface specifications), modules (implementations of interfaces), and parametric modules, called functors" ([HOPL IV 2020](https://www.cs.tufts.edu/~nr/cs257/archive/dave-macqueen/history-of-ml.pdf)).

| Thing | What it is | Analogy | OCaml syntax |
|---|---|---|---|
| Structure | A bundle of type, value, exception and module definitions | A record that can contain types | `struct type t = int let zero = 0 end` |
| Signature | The interface of a structure; may leave types abstract | The record's type | `sig type t val zero : t end` |
| Functor | A function from a structure to a structure | A generic module | `functor (X : S) -> struct ... end` |
| Ascription (sealing) | Restricting a structure to a signature | Casting to an interface, checked statically | `module M : S = struct ... end` |

### Abstract Types Are Existential Types

*Mitchell and Plotkin's result is the semantic anchor: hiding a type is existential quantification, and using an abstract type is opening the package.*

A module that exports an abstract counter type has, in type-theory terms, this type:

$$\textsf{Counter} : \exists t.\ \{\ \textit{zero} : t,\ \ \textit{incr} : t \to t,\ \ \textit{get} : t \to \textsf{int}\ \}$$

**In plain English:** "there is some type $t$, and here are a starting value, a step function and a reader for it." The implementer *packs* a concrete choice ($t = \textsf{int}$) with the operations; the client *unpacks* it and can only use $t$ abstractly ([Mitchell and Plotkin, TOPLAS 1988](https://homepages.inf.ed.ac.uk/gdp/publications/Abstract_existential.pdf)).

The client can't learn $t = \textsf{int}$, so the implementer can switch to another representation without breaking any client. That property, *representation independence*, is what sealing buys.

### Why Plain Existentials Are Not Enough

*With a plain existential, each "open" of the package invents a fresh type, and you can't say which types you want to reveal. ML modules fix both by naming the hidden types and attaching equations to them.*

Two problems show up as soon as programs get big:

- **Identity across uses.** If two parts of a program each unpack `Counter`, a pure existential gives them two unrelated type variables, so a value made by one can't be passed to the other. ML instead gives the hidden type a stable *path*, `Counter.t`, and every mention of that path means the same type. F-ing modules gets this by unpacking once, at the module binding: "When we want to use a module of this signature, we must first unpack it (think: monadic bind)" ([F-ing modules, JFP draft](https://people.mpi-sws.org/~rossberg/f-ing/f-ing-jfp-draft.pdf)).
- **Partial revelation.** Real interfaces often hide one type but reveal another, for example a set type that is abstract but whose element type is known to be `int`. A plain existential hides everything it binds.

Earlier accounts used *strong* sums (dependent pairs, where you can project the type out of the module). Harper and Lillibridge argued that these "fail to capture sharing specifications and generativity", and proposed a middle ground ([POPL 1994](https://www.cs.cmu.edu/~rwh/papers/sharing/popl94.pdf)).

### Translucency - Hiding Some Types and Showing Others

*A signature can state equations: `type t = int` reveals, `type t` hides. Choosing per type how much to reveal is what makes ML modules practical, and it is also where type checking gets hard.*

Harper and Lillibridge's *translucent sums* are labeled sums whose type fields can be opaque or come with a definition, so an interface can say `t = int` or `u = t -> t`. They note that "weak sums (existentials) are degenerate forms of translucent sums", the case where nothing is revealed ([POPL 1994](https://www.cs.cmu.edu/~rwh/papers/sharing/popl94.pdf)). Leroy's *manifest types* (POPL 1994) are the same idea, and SML/NJ implemented these "definitional (or translucent) type specifications" in 1993 ([HOPL IV](https://www.cs.tufts.edu/~nr/cs257/archive/dave-macqueen/history-of-ml.pdf)).

There is a price. Harper and Lillibridge prove that in their full system "the subtyping problem ... and hence the type checking problem, is undecidable", by adapting Pierce's undecidability result for F-sub. The problem comes from the rule that lets a signature *forget* an equation. Practical ML type checkers avoid it by restricting the language (second-class modules, paths only), and F-ing modules later recovered decidability for a full-featured language.

---

## ***How We Got Here***

---

*Modules were designed for Standard ML in the mid-1980s; the 1990s worked out their type theory and split into SML's generative and OCaml's applicative traditions; the 2010s showed it all reduces to System Fω; the 2020s are about making modules lighter to use.*

```mermaid
timeline
    title ML module systems
    1984 to 1985 : MacQueen's module system for Standard ML (LFP 1984, May 1985 design meeting)
    1988 : Mitchell and Plotkin, abstract types have existential type
    1990 : The Definition of Standard ML
         : Harper, Mitchell, Moggi, higher-order modules and the phase distinction
    1993 to 1994 : Translucent sums (Harper, Lillibridge) and manifest types (Leroy)
    1995 : Leroy, applicative functors
    1997 : SML 97 revision adds opaque ascription
    2010 to 2014 : OCaml 3.12 first-class modules, 4.02 generative functors, F-ing modules (TLDI 2010, JFP 2014)
    2015 to 2018 : 1ML (ICFP 2015, JFP 2018), modular implicits proposal
    2017 : Backpack in GHC 8.2
    2026 : OCaml 5.5 modular explicits, OxCaml mode crossing (ICFP 2026)
```

- **1984 to 1985: the design.** MacQueen's module paper appeared at the 1984 Lisp and Functional Programming conference; at the May 1985 design meeting he proposed signatures, structures and functors, based partly on his earlier HOPE work ([HOPL IV](https://www.cs.tufts.edu/~nr/cs257/archive/dave-macqueen/history-of-ml.pdf)).
- **1988: the semantics of abstraction.** Mitchell and Plotkin's TOPLAS paper (POPL 1985 version) tied abstract types to existential quantification.
- **1990: the Definition and the phase distinction.** *The Definition of Standard ML* was published. Harper, Mitchell and Moggi showed that each structure and functor splits into a compile-time part (types) and a run-time part (values), so type equality can be decided "by reducing the compile-time parts alone", even with higher-order functors ([paper](https://www.cs.cmu.edu/~crary/819-f09/HarperEtal89.pdf)). This is the theoretical reason compilers can erase modules' types.
- **1994: translucency.** Harper and Lillibridge and Leroy, both at POPL 1994, gave type-theoretic accounts of signatures with type equations.
- **1995: applicative functors.** Leroy made functors "map equal structure path arguments to equal abstract types", which OCaml adopted ([POPL 1995](https://xavierleroy.org/publi/applicative-functors.pdf)). Standard ML kept generative functors, and the ML2000 discussions recorded "competing views" between the SML/NJ approach (MacQueen and Tofte 1994) and OCaml's ([HOPL IV](https://www.cs.tufts.edu/~nr/cs257/archive/dave-macqueen/history-of-ml.pdf)).
- **1997: SML '97.** The revision weakened structure sharing to "implied type sharing" and added "opaque signature matching (using the delimiter ':>')" ([HOPL IV](https://www.cs.tufts.edu/~nr/cs257/archive/dave-macqueen/history-of-ml.pdf)).
- **2010s: first-class modules and a unified theory.** OCaml 3.12 made modules values ("first-class modules"), 4.00 added package type inference, and 4.02 added generative functors ([OCaml manual](https://ocaml.org/manual/5.3/firstclassmodules.html)). F-ing modules showed that "ML modules are merely a particular mode of use of System Fω" ([F-ing modules](https://people.mpi-sws.org/~rossberg/f-ing/)). 1ML built a language on that.
- **2026: lighter modules.** OCaml 5.5 lets ordinary functions take modules as arguments; OxCaml extends abstract types with kinds that describe thread safety.

---

## ***How It Works***

---

*The code below is OCaml unless marked SML. It was written for this note and not compiled in this run, because no OCaml toolchain was available; the behaviors it shows are the ones the cited manuals and papers describe.*

### Sealing in OCaml and Standard ML

*Ascribing a signature with an abstract `type t` hides the representation. Standard ML separates transparent ascription (`:`), which keeps type equations, from opaque ascription (`:>`), which hides them.*

```ocaml
module type COUNTER = sig
  type t                   (* abstract: no definition given *)
  val zero : t
  val incr : t -> t
  val get  : t -> int
end

module Counter : COUNTER = struct
  type t = int
  let zero = 0
  let incr n = n + 1
  let get n = n
end

let c  = Counter.incr Counter.zero   (* fine: uses only the interface *)
let n  = Counter.get c               (* fine: 1 *)
let bad = Counter.zero + 1           (* rejected: Counter.t is not int *)
```

This is the same move as the OCaml manual's FIFO queue, whose signature declares `type 'a queue (* now an abstract type *)`, which "ensures that users of the Fifo module cannot violate data structure invariants that operations rely on" ([OCaml manual, ch. 2](https://ocaml.org/manual/moduleexamples.html)).

In Standard ML the choice is made at the ascription:

```sml
structure C1 :  COUNTER = struct type t = int  (* ... *) end  (* transparent: C1.t = int stays visible *)
structure C2 :> COUNTER = struct type t = int  (* ... *) end  (* opaque: C2.t is abstract *)
```

OCaml's `:` behaves like SML's `:>` for types the signature leaves abstract, and like SML's `:` for types the signature defines. In the F-ing reading, sealing is the step that *introduces* the existential: the sealing rule uses the hidden type "to introduce an existential type" ([F-ing modules, JFP draft](https://people.mpi-sws.org/~rossberg/f-ing/f-ing-jfp-draft.pdf)).

A historical example of the same pattern: LCF-style theorem provers make `thm` an abstract type so only the inference rules can build theorems ([[Proof Assistant Kernels]]). The soundness of the whole prover rests on sealing.

### Functors and with type

*A functor turns one module into another. The `with type` constraint is how a functor's result signature reveals that its element type is the argument's type, while still hiding the container type.*

```ocaml
module type ORDERED = sig
  type t
  val compare : t -> t -> int
end

module MakeSet (Elt : ORDERED) : sig
  type elt = Elt.t          (* revealed: an equation, so callers can pass Elt.t values *)
  type t                    (* hidden: the representation of sets *)
  val empty : t
  val add : elt -> t -> t
  val mem : elt -> t -> bool
end = struct
  type elt = Elt.t
  type t = elt list         (* sorted-list sets; could become a tree later *)
  let empty = []
  let rec add x = function
    | [] -> [x]
    | y :: ys as s ->
        let c = Elt.compare x y in
        if c = 0 then s else if c < 0 then x :: s else y :: add x ys
  let rec mem x = function
    | [] -> false
    | y :: ys -> let c = Elt.compare x y in c = 0 || (c > 0 && mem x ys)
end
```

The signature is *translucent*: `elt` is revealed, `t` is not. The OCaml manual shows what goes wrong without the equation. If the result signature just says `type element` abstractly, then `WrongStringSet.element` is not `string` and you can't add strings to the set; "OCaml provides a with type construct over signatures that allows enriching a signature with extra type equalities", which is the standard fix, written `SET with type element = Elt.t` ([OCaml manual](https://ocaml.org/manual/moduleexamples.html)).

### Applicative versus Generative Functors

*If you apply the same functor twice to the same argument, do you get the same abstract type? OCaml says yes by default (applicative), Standard ML says no (generative). Each answer is right for different functors.*

**Applicative (OCaml's default).**

```ocaml
module IntOrd = struct type t = int let compare = Int.compare end
module S1 = MakeSet (IntOrd)
module S2 = MakeSet (IntOrd)

let s = S1.add 3 S2.empty     (* accepted: S1.t = S2.t = MakeSet(IntOrd).t *)
```

Leroy's paper uses exactly this case, `IntSet1 = Set(IntOrder)` and `IntSet2 = Set(IntOrder)`, and derives `IntSet1.set = IntSet2.set` because both have the type `Set(IntOrder).set` ([POPL 1995](https://xavierleroy.org/publi/applicative-functors.pdf)). This is what lets two libraries that each build `Set.Make(String)` exchange sets.

The equality is *syntactic on paths*. Types may mention `p ::= x | p.x | p1(p2)`, and an arbitrary module expression is not a path: "(IntOrder: ORD) is not a path", so applying the functor to a sealed copy of the argument gives a distinct type.

**Generative (SML's only kind; OCaml since 4.02 with `()`).**

```ocaml
module Fresh () : sig
  type id
  val make  : unit -> id
  val equal : id -> id -> bool
end = struct
  type id = int
  let counter = ref 0
  let make () = incr counter; !counter
  let equal = Int.equal
end

module A = Fresh ()
module B = Fresh ()
let _ = A.equal (A.make ()) (B.make ())   (* rejected: B.id is not A.id *)
```

Here sameness would be a bug: `A` and `B` each have their own counter, so `A`'s id 1 and `B`'s id 1 are different things. The OCaml manual says that for a functor taking `()`, "all type components in the result of the functor behave in a generative way", and that this equals taking a `sig end` argument and always passing `struct end` ([OCaml manual: generative functors](https://ocaml.org/manual/generativefunctors.html)).

**Why both exist.** Leroy showed that "the applicative semantics for functors is actually unsound" in a language with side effects and first-class modules: a functor whose body reads a mutable cell or unpacks a run-time value could return different representations for the same type path. OCaml's response is a restriction: `(val e : S)`, unpacking a first-class module, "cannot be used in the body of a functor" unless the functor is generative or the package type declares no nominal types ([OCaml manual: first-class modules](https://ocaml.org/manual/5.3/firstclassmodules.html), [generative functors](https://ocaml.org/manual/generativefunctors.html)). F-ing modules turns the choice into a rule: a functor is applicative if its body is pure and generative if it is not.

| | Applicative | Generative |
|---|---|---|
| `F(A).t = F(A).t`? | Yes, for the same path `A` | No, each application is fresh |
| Languages | OCaml default | Standard ML; OCaml `F ()`; 1ML for impure functors |
| Good for | Pure data structures (sets, maps) shared across libraries | Functors with state, fresh name supplies, unpacked run-time values |
| Risk | Unsound with effects unless restricted | Duplicated, incompatible types when sharing was intended |

### F-ing Modules - Elaborating Everything into System F-omega

*Rossberg, Russo and Dreyer showed that a full ML module language can be type-checked by translating it into System Fω, the polymorphic lambda calculus with type functions. This turns decades of special-purpose module theory into ordinary type theory.*

The idea is an *elaboration*: each module expression becomes an Fω term, and each signature becomes an Fω type. The paper claims "a very simple elaboration semantics for a full-featured, higher-order ML-like module language", proves it sound and its type checking decidable, and checks the proof in Coq ([F-ing modules](https://people.mpi-sws.org/~rossberg/f-ing/)).

| Module construct | Fω meaning | Notation in the paper |
|---|---|---|
| Signature with abstract types | An existential over all its abstract types | $\exists \alpha.\,\Sigma$ |
| Sealing `M :> S` | Packing: choose the hidden types | introduce $\exists$ |
| Using a module | Unpacking, once, at its binding | "think: monadic bind" |
| Generative functor | Polymorphic function returning an existential | $\forall \alpha_1.\,\Sigma_1 \to_{\mathrm{I}} \exists \alpha_2.\,\Sigma_2$ |
| Applicative functor | An existential *type function* outside the arrow | $\exists \alpha'_2.\,\forall \alpha_1.\,\Sigma_1 \to_{\mathrm{P}} \Sigma_2[\alpha'_2\,\alpha_1/\alpha_2]$ |

For `MakeSet` the two readings are (the paper's own example has this shape):

$$\text{generative:}\quad \forall \alpha.\ \{t : [=\alpha],\ \ldots\} \to \exists \beta.\ \{\textit{elt} : [=\alpha],\ t : [=\beta],\ \ldots\}$$

$$\text{applicative:}\quad \exists \beta{:}(\Omega \to \Omega).\ \forall \alpha.\ \{t : [=\alpha],\ \ldots\} \to \{\textit{elt} : [=\alpha],\ t : [=\beta\,\alpha],\ \ldots\}$$

**In plain English:** a generative functor hides a fresh type *each time it is called*, because the $\exists$ sits after the arrow. An applicative functor hides one *type function* $\beta$ once, outside the arrow, and the set type for element type $\alpha$ is always $\beta\,\alpha$. Same argument type, same set type. That is Leroy's applicative behavior, rebuilt from plain quantifiers, with $\Omega$ meaning "the kind of ordinary types" ([JFP draft](https://people.mpi-sws.org/~rossberg/f-ing/f-ing-jfp-draft.pdf)).

The paper's main limit is "cross-module recursion", which it leaves out. OCaml's recursive modules have their own extra rules, and OCaml 5.5 was still fixing how it approximates their signatures ([OCaml 5.5 release](https://ocaml.org/changelog/2026-06-19-ocaml-550)).

### First-Class Modules and Modular Explicits

*First-class modules let a module travel as an ordinary value, chosen at run time. OCaml 5.5's modular explicits go one step further: a plain function can take a module argument and mention that module's types in its result.*

**First-class modules (OCaml 3.12).** `(module M : S)` turns a module into a value of type `(module S)`, and `(val e : S)` turns it back. The manual's example picks a drawing back end from a command-line flag:

```ocaml
let devices : (string, (module DEVICE)) Hashtbl.t = Hashtbl.create 17
let () = Hashtbl.add devices "SVG" (module SVG : DEVICE)

let draw_with name picture =
  let module Device = (val (Hashtbl.find devices name) : DEVICE) in
  Device.draw picture
```

This is an existential you can store in a table, the same role `dyn Trait` and `any P` play ([[Opaque Result Types and Type Erasure]]). Package types are restricted: they are named module types with constraints of the form `type t = τ`, and "only non-parametrized types can be specified" ([OCaml manual](https://ocaml.org/manual/5.3/firstclassmodules.html)).

**Modular explicits (OCaml 5.5, June 2026).** Before 5.5, a function over a module needed a locally abstract type to tie the element type to the argument. 5.5 adds a dependent arrow `(module M : S) -> t[M]`:

```ocaml
let sort (module MSet : Set.S) li =
  MSet.elements (List.fold_right MSet.add li MSet.empty)
(* val sort : (module MSet : Set.S) -> MSet.elt list -> MSet.elt list *)

let r = sort (module ISetIncr) [3; 1; 2]   (* [1; 2; 3] *)
```

The manual's rule: when the result type mentions the module, the function "is only allowed to take static module arguments of the form (module M : S), rather than arbitrary expressions of type (module S)", otherwise "The module MSet would escape its scope" ([OCaml 5.5 manual](https://ocaml.org/manual/5.5/firstclassmodules.html)). In the OCaml community's discussion of the release, one contributor noted that "Modular explicit does not add any expressiveness to the language", since the same program could be written with a functor packed as a first-class module; the gain is convenience ([OCaml Weekly News, June 30, 2026](https://lwn.net/Articles/1080599/)).

### 1ML - One Language Instead of Two

*ML has two languages, a core language of values and functions and a module language of structures and functors. 1ML merges them, using F-ing modules to keep the type system in plain Fω.*

The 1ML abstract opens with "ML is two languages in one" and proposes "a redesign of ML in which modules are truly first-class values", where "functions, functors, and even type constructors are one and the same construct" ([1ML](https://research.google/pubs/1ml-core-and-modules-united-f-ing-first-class-modules/)). Its claim is that this "does not require dependent types": the type structure "is expressible in terms of plain System Fω".

The cost is type inference. For 1ML with implicit polymorphism, "Type inference for this language is not complete", which Rossberg argues is "not substantially worse than for Standard ML". 1ML exists as a prototype interpreter (version 0.1, built with OCaml 4.02), not a production compiler ([1ML page](https://people.mpi-sws.org/~rossberg/1ml/)). Its ideas show up in OCaml's gradual loosening of first-class module restrictions, of which modular explicits are the latest.

### What the Compiler Emits

*Types disappear after type checking. What is left is records and functions, and the optimization question is whether functor calls get specialized away.*

```mermaid
flowchart LR
    subgraph Static["Compile time (erased)"]
        SIG["Signatures, abstract types, type equations"]
    end
    subgraph Dynamic["Run time"]
        STR["Structure = record (block) of its values"]
        FUN["Functor = function from record to record"]
        APP["Top-level functor application = run once at module initialization"]
    end
    SIG -. "phase distinction: checked, then erased" .-> STR
    FUN --> APP
    APP --> STR
```

- **Erasure.** The phase distinction says the type part of a module never needs run-time evaluation. In OCaml's lambda IR, "There are no mentions of modules or types any more"; a compilation unit's values end up in a block (`makeblock`) stored as a global with `setglobal` ([Real World OCaml, compiler backend](https://dev.realworldocaml.org/compiler-backend.html)). Abstract types therefore cost nothing at run time: `Counter.t` is just an `int`.
- **Functors are functions.** A functor compiles like a function whose parameter is the argument structure's record. Inside `MakeSet`, a call to `Elt.compare` loads a field from that record and makes an indirect call. Applying `MakeSet(IntOrd)` at top level runs the functor body once, when the program initializes, and builds the result record.
- **Specialization by inlining.** OCaml's flambda manual says "There is nothing particular about functors that inhibits inlining compared to normal functions", that "Applications of functors at toplevel are biased in favour of inlining", and that `[@@inline]` and `[@@specialise]` work on functor declarations ([flambda manual](https://ocaml.org/manual/flambda.html)). Inlined, `Elt.compare` becomes `Int.compare` and the indirect call disappears. See [[Inlining]] and [[Function Specialization]].
- **Removing functors outright.** MLton compiles the whole program at once and lists "defunctorization, monomorphisation" among its transformations, which "reduce or eliminate the runtime penalty that arises with separate compilation of SML features such as functors" ([MLton overview](https://homepages.inf.ed.ac.uk/wadler/realworld/mlton.html)); its Defunctorize pass translates the CoreML IR to XML ([MLton docs](https://mlton.sourceforge.io/Defunctorize)). See [[Monomorphization]].
- **First-class modules.** A packed module is just its record, so `(module SVG : DEVICE)` is a pointer and `Device.draw` is an indirect call, the same cost as a vtable call. Recovering the concrete module is the job of [[Existential Specialization]].

### Modules Elsewhere - Haskell, Rust, Swift

*Other languages split the jobs ML modules do across several features: namespaces, type classes or traits, and opaque types.*

| Language | Namespacing | Parameterizing over an implementation | Hiding a type |
|---|---|---|---|
| Standard ML | structures | functors, applied explicitly (generative) | opaque ascription `:>` |
| OCaml | structures, compilation units | functors (applicative and generative), first-class modules, modular explicits | signature ascription, `.mli` files |
| Haskell | modules (namespaces) | type classes, resolved implicitly; Backpack for packages | export lists, newtypes |
| Rust | modules and crates (namespaces) | traits, resolved implicitly ([[Trait Solving]]) | private fields, `impl Trait`, TAIT ([[Naming Opaque Types]]) |
| Swift | modules (namespaces) | protocols ([[Swift Witness Tables and Resilience]]) | `some P` ([[Opaque Result Types and Type Erasure]]) |

- **Implicit versus explicit.** A functor is applied by hand: you write `MakeSet(IntOrd)`. A type class or trait instance is found by the compiler. *Modular implicits* (White, Bour, Yallop; ML workshop 2014, EPTCS 2015) proposed "type-directed implicit module parameters" for OCaml, "inspired by Scala implicits and modular type classes" ([arXiv:1512.01895](https://arxiv.org/abs/1512.01895)). The trade is coherence: with implicit resolution there must be at most one instance per type, which is why Rust needs orphan rules and ML modules don't ([[Type Classes and Dictionary Passing]]).
- **Backpack.** Haskell's answer to missing module interfaces works at the package level: "separately-typecheckable packages" with explicit interfaces and mixin linking, inspired by Rossberg and Dreyer's MixML ([Backpack, POPL 2014](https://plv.mpi-sws.org/backpack/)). It shipped as "The long-awaited Backpack module system" in GHC 8.2.1 (July 2017) ([GHC 8.2.1 announcement](https://www.haskell.org/ghc/blog/20170723-ghc-8.2.11-released.html)).
- **Rust's named opaque types.** A TAIT is an ML abstract type whose representation the compiler infers rather than the programmer writing it, with the "defining scope" playing the role of the structure being sealed ([[Naming Opaque Types]]). Rust's `Send` and `Sync` see through it ([[Auto Trait Leakage]]); an ML signature, by contrast, reveals only what it states.
- **C++ modules** are a separate-compilation and namespacing mechanism with no abstract types or parameterization ([[C++ Modules]]).

---

## ***Where It Is Now***

---

*As of December 12, 2026: OCaml remains the main production home of ML modules and is making them lighter to use; OxCaml extends abstract types with kinds; the theory is settled around F-ing modules; other mainstream languages keep reaching the same ideas under other names.*

- **OCaml 5.5 (released June 19, 2026)** is the newest feature release I found. It adds modular explicits ("Modules can now be used as function arguments in a form of lightweight functors"), generalizes `let module`, `let exception` and `let open` to "most other structure items", and removes a special type-checking rule that discriminated abstract types defined in the current module. It also drops `let rec (module M : S) = e1 in e2` ([OCaml 5.5 release](https://ocaml.org/changelog/2026-06-19-ocaml-550)). The OCaml changelog's newest compiler entry in December 2026 is 4.14.5 (November 6, 2026), a security and bug-fix release on the old branch; I found no 5.6 release.
- **Modular implicits** are not in OCaml 5.5's release notes. The design from 2014 to 2015 remains a proposal; modular explicits are a step toward it, since they supply the explicit form that implicits would fill in automatically.
- **OxCaml.** Jane Street's OCaml branch lets an abstract type in a signature carry a kind such as `value mod portable`, so a signature can promise thread-safety without revealing the representation; the formal account is *Mode Crossing* (ICFP 2026) ([PDF](https://iris-project.org/pdfs/2026-icfp-modecrossing.pdf)). This is the explicit counterpart to Rust's leaked auto traits ([[Auto Trait Leakage]], [[Mode Crossing and Modal Kinds]]).
- **Standard ML.** SML '97 remains the standard. MLton still removes functors by whole-program compilation (its docs list defunctorization among its transformations).
- **Theory.** F-ing modules (JFP 24(5), 2014) is the standard reference semantics; 1ML (JFP 28, 2018) is the main design that pushes it to first-class modules. Both remain research systems.
- **Other languages.** Rust's TAIT is still unstable on nightly in December 2026, waiting on the next-generation trait solver ([[Naming Opaque Types]], [[Trait Solving]]). Haskell's Backpack has been in GHC since 8.2.

---

## ***Trade-offs & Open Problems***

---

*Every design choice here trades expressiveness against decidability, convenience or soundness. The open questions are about first-class modules, recursion and implicit resolution.*

- **Applicative versus generative.** Applicative functors let independent libraries share `Set.Make(String).t`, but are unsound with effects unless the language restricts what functor bodies can do. Generative functors are always safe but force sharing to be stated by hand. OCaml offers both; SML offers only generative; F-ing ties the choice to purity.
- **Path-based equality is brittle.** Applicative equality holds only for syntactically equal *paths*. Sealing an argument or writing a module expression inline breaks it, which surprises users ([Leroy 1995](https://xavierleroy.org/publi/applicative-functors.pdf)).
- **Decidability.** Translucent sums with first-class modules make type checking undecidable in general ([Harper and Lillibridge 1994](https://www.cs.cmu.edu/~rwh/papers/sharing/popl94.pdf)). Real languages restrict package types (OCaml's "only non-parametrized types can be specified") or give up complete inference (1ML).
- **Recursive modules.** F-ing modules leaves out cross-module recursion. OCaml supports recursive modules with extra checks that were still being fixed in 5.5.
- **Explicit versus implicit.** Writing functor applications by hand is verbose but has no coherence problem: two different orderings on `int` are simply two modules. Type classes and traits are concise but need global uniqueness rules. Modular implicits would combine the two; it has not landed.
- **Separate compilation versus speed.** A functor compiled once and called through records is cheap to compile but costs indirect calls; specializing it needs inlining across compilation units or whole-program compilation ([[Linking and LTO]], [[Library Evolution and Resilient ABIs]]).
- **Abstraction versus derived facts.** A sealed type hides everything not written in the signature, including facts like "this type is thread-safe". Rust reads those facts from the hidden type and pays in semver hazards; OxCaml writes them into the signature as kinds and pays in annotations.

---

## ***Resources***

---

*History first, then the papers that defined the semantics, then the OCaml documentation for the language as shipped in 2026.*

**History**
- MacQueen, Harper, Reppy, [The History of Standard ML](https://www.cs.tufts.edu/~nr/cs257/archive/dave-macqueen/history-of-ml.pdf), Proc. ACM Program. Lang. 4 (HOPL), June 2020: the module design, SML '90 and '97, translucency, and the applicative-versus-generative debate.

**Semantics**
- Mitchell, Plotkin, [Abstract Types Have Existential Type](https://homepages.inf.ed.ac.uk/gdp/publications/Abstract_existential.pdf), TOPLAS 1988.
- Harper, Mitchell, Moggi, [Higher-Order Modules and the Phase Distinction](https://www.cs.cmu.edu/~crary/819-f09/HarperEtal89.pdf), POPL 1990.
- Harper, Lillibridge, [A Type-Theoretic Approach to Higher-Order Modules with Sharing](https://www.cs.cmu.edu/~rwh/papers/sharing/popl94.pdf), POPL 1994: translucent sums, and the undecidability proof.
- Leroy, [Applicative Functors and Fully Transparent Higher-Order Modules](https://xavierleroy.org/publi/applicative-functors.pdf), POPL 1995.
- Rossberg, Russo, Dreyer, [F-ing Modules](https://people.mpi-sws.org/~rossberg/f-ing/) (TLDI 2010; JFP 24(5), 2014; [JFP draft PDF](https://people.mpi-sws.org/~rossberg/f-ing/f-ing-jfp-draft.pdf)).
- Rossberg, [1ML: Core and Modules United](https://research.google/pubs/1ml-core-and-modules-united-f-ing-first-class-modules/) (ICFP 2015; JFP 28, 2018) and the [1ML page](https://people.mpi-sws.org/~rossberg/1ml/) with the prototype interpreter.
- White, Bour, Yallop, [Modular Implicits](https://arxiv.org/abs/1512.01895) (EPTCS 198, 2015).
- Kilpatrick, Dreyer, Peyton Jones, Marlow, [Backpack: Retrofitting Haskell with Interfaces](https://plv.mpi-sws.org/backpack/), POPL 2014.
- Peters et al., [Mode Crossing](https://iris-project.org/pdfs/2026-icfp-modecrossing.pdf), ICFP 2026: kinds on abstract types in OxCaml.

**Language documentation and compilers**
- OCaml manual: [the module system](https://ocaml.org/manual/moduleexamples.html), [generative functors](https://ocaml.org/manual/generativefunctors.html), [first-class modules (5.3)](https://ocaml.org/manual/5.3/firstclassmodules.html), [first-class modules and module-dependent functions (5.5)](https://ocaml.org/manual/5.5/firstclassmodules.html), [flambda](https://ocaml.org/manual/flambda.html).
- [OCaml 5.5.0 release notes](https://ocaml.org/changelog/2026-06-19-ocaml-550) (June 19, 2026) and [OCaml Weekly News, June 30, 2026](https://lwn.net/Articles/1080599/).
- [Real World OCaml: the compiler backend](https://dev.realworldocaml.org/compiler-backend.html): what modules become in the lambda IR.
- MLton: [overview](https://homepages.inf.ed.ac.uk/wadler/realworld/mlton.html) and [Defunctorize](https://mlton.sourceforge.io/Defunctorize).
- [GHC 8.2.1 announcement](https://www.haskell.org/ghc/blog/20170723-ghc-8.2.11-released.html): Backpack ships.

---

## ***Related Notes***

---

*The opaque-type notes that revisit these ideas in Rust and Swift, the resolution-based alternative, and the compiler passes that make functors cheap.*

- [[Naming Opaque Types]]: Rust TAIT and ATPIT, named existentials whose representation is inferred.
- [[Opaque Result Types and Type Erasure]]: `some`/`any`, `impl Trait`/`dyn`, the existential types of Swift and Rust.
- [[Auto Trait Leakage]]: what Rust reveals through an opaque type that an ML signature wouldn't.
- [[Mode Crossing and Modal Kinds]]: OxCaml's kinds on abstract types.
- [[Trait Solving]] and [[Type Classes and Dictionary Passing]]: implementations found by the compiler instead of applied by hand.
- [[Type Systems and Inference]]: Hindley-Milner, the core language ML modules sit on.
- [[Proof Assistant Kernels]]: the LCF `thm` abstract type, the oldest use of sealing for soundness.
- [[Existential Specialization]]: recovering the concrete type behind a packed module or `dyn`.
- [[Inlining]], [[Function Specialization]] and [[Monomorphization]]: how flambda and MLton remove functor overhead.
- [[Swift Witness Tables and Resilience]] and [[Library Evolution and Resilient ABIs]]: hiding representations across separately compiled libraries.
- [[Linking and LTO]], [[C++ Modules]], [[Dependent and Refinement Types]].
- [[Secure Compilation and Property Preservation]]: whether hiding survives when a client is written in assembly.
