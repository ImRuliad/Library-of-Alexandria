---
tags:
  - compilers
  - foundations
  - memory-management
  - regions
  - arenas
  - type-and-effect
  - mlkit
  - standard-ml
  - cyclone
  - rust
  - lifetimes
  - borrow-checking
  - oxcaml
  - stack-allocation
status: complete
sources:
  - https://scispace.com/pdf/region-based-memory-management-1eqb1hevbb.pdf
  - https://elsman.com/mlkit/pdf/retro.pdf
  - https://hjemmesider.diku.dk/~henglein/space/space2001/papers/TofteHallenberg.pdf
  - https://www.cambridge.org/core/journals/journal-of-functional-programming/article/integrating-region-memory-management-and-tagfree-generational-garbage-collection/782D317A9B811CD99FA0E924A35B6A58
  - https://elsman.com/pdf/popl24-final.pdf
  - https://elsman.com/mlkit/pdf/willen-thesis-2026.pdf
  - https://github.com/melsman/mlkit
  - https://www.cs.umd.edu/~mwh/papers/GrossmanMJHWC02.html
  - https://www.cs.tufts.edu/comp/150BUGS/cyclone-2002.pdf
  - https://www.cs.cornell.edu/courses/cs612/2000SP/papers/gay-regions.pdf
  - https://people.cs.umass.edu/~emery/pubs/berger-oopsla2002.pdf
  - https://en.wikipedia.org/wiki/Region-based_memory_management
  - https://gist.github.com/nikomatsakis/1339627
  - https://rust-lang.github.io/rfcs/2094-nll.html
  - https://arxiv.org/pdf/1903.00982
  - https://blog.rust-lang.org/2026/08/04/enabling-polonius-alpha-on-nightly
  - https://goals.rust-lang.org/2026/polonius.html
  - https://blog.janestreet.com/oxidizing-ocaml-locality/
  - https://oxcaml.org/documentation/stack-allocation/reference/
  - https://antonlorenzen.de/oxidizing-ocaml-modal-memory-management.pdf
  - https://forums.swift.org/t/pitch-3-compile-time-lifetime-dependency-annotations/84968
  - https://github.com/golang/go/issues/70257
  - https://arxiv.org/pdf/2309.02983
created: 2026-11-28
updated: 2026-11-28
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Regions, Arenas and Pools|Regions, Arenas and Pools]]
    - [[#The Tofte-Talpin Calculus|The Tofte-Talpin Calculus]]
    - [[#Effects Make Deallocation Safe|Effects Make Deallocation Safe]]
    - [[#Outlives - The Ordering Every Region System Needs|Outlives - The Ordering Every Region System Needs]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Worked Example - Factorial and Polymorphic Recursion|Worked Example - Factorial and Polymorphic Recursion]]
    - [[#Inside the MLKit Pipeline|Inside the MLKit Pipeline]]
    - [[#Cyclone - Explicit Regions in a Safe C|Cyclone - Explicit Regions in a Safe C]]
    - [[#Rust - Regions That Free Nothing|Rust - Regions That Free Nothing]]
    - [[#OxCaml - Locality as a Mode|OxCaml - Locality as a Mode]]
    - [[#Five Systems Side by Side|Five Systems Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A region is a block of memory whose objects all die together, so freeing it is one operation however many objects it holds. Region systems differ in who decides which region each object goes into and how they prove nothing points into a region after it is gone: the compiler (Tofte-Talpin region inference), the programmer with a checker (Cyclone, ReML), or a type system that only checks references and never frees anything itself (Rust lifetimes, OxCaml's `local` mode).*

- **The idea is old and the speed is real.** Ross's AED "zones" (1967) and Hanson's C arenas (1989) already freed many objects at once ([Wikipedia](https://en.wikipedia.org/wiki/Region-based_memory_management)). In a 2002 survey of custom allocators, five of eight were region-based, and regions were the only kind that consistently beat a good general-purpose allocator, by up to 44% ([Berger, Zorn, McKinley, OOPSLA 2002](https://people.cs.umass.edu/~emery/pubs/berger-oopsla2002.pdf)).
- **Tofte and Talpin made it safe and automatic.** Their POPL 1994 calculus annotates every allocation `e at ρ` and wraps code in `letregion ρ in e end`, so regions form a stack; a type-and-effect system proves no dangling access, and *region inference* adds the annotations to ordinary Standard ML ([Tofte and Talpin 1997](https://scispace.com/pdf/region-based-memory-management-1eqb1hevbb.pdf); [Retrospective, 2004](https://elsman.com/mlkit/pdf/retro.pdf)).
- **Practice humbled the theory.** Programs had to be written "region friendly"; space leaks needed a region profiler; the ML Kit finally added garbage collection as a fallback in 1999 ([Retrospective](https://elsman.com/mlkit/pdf/retro.pdf)). Its best result was that 90% or more of allocations often went to *finite* regions that could live on the stack.
- **The lineage split three ways.** Cyclone (PLDI 2002) put region names in C pointer types with an outlives order ([Grossman et al.](https://www.cs.tufts.edu/comp/150BUGS/cyclone-2002.pdf)); Rust kept region *types* to check borrows but leaves freeing to ownership, and its NLL design defines a lifetime as a set of CFG points ([RFC 2094](https://rust-lang.github.io/rfcs/2094-nll.html)); OxCaml turned stack regions into a *mode*, `local`, so values that cannot escape a function go on a separate locals stack ([OxCaml docs](https://oxcaml.org/documentation/stack-allocation/reference/)).
- **As of November 2026:** Rust's flow-sensitive Polonius alpha checker has been on by default in nightly since 4 August 2026, aiming to stabilize before year end ([Rust blog](https://blog.rust-lang.org/2026/08/04/enabling-polonius-alpha-on-nightly)); MLKit is still maintained, with explicit-region ReML (POPL 2024) and a June 2026 thesis on programmer-directed region resets with GC turned off ([Willén 2026](https://elsman.com/mlkit/pdf/willen-thesis-2026.pdf)); Go's arena experiment is on indefinite hold behind an open "memory regions" proposal ([golang/go#70257](https://github.com/golang/go/issues/70257)).

## ***The Problem***
---
*Garbage collection finds dead objects by tracing live ones, and malloc/free makes the programmer find them one at a time. Both pay per object. Many programs have phases (a request, a compiler pass, a frame) after which a whole batch of objects is dead at once, and a region lets them say so.*

Three costs push language designers toward regions:

| Cost | With GC | With malloc/free | With a region |
|---|---|---|---|
| Allocating | bump pointer, then periodic tracing work proportional to live data | free-list search, size classes | bump pointer in the region's pages |
| Freeing *n* objects | done by the collector at a time it chooses | *n* calls to `free` | one call: give the pages back |
| Knowing when it is safe | collector decides, always safe | programmer decides, unchecked | compiler, programmer or checker decides; safe only if something proves no pointer survives |

The last row is the whole subject. An unsafe region (a C arena, an Apache pool) is fast and easy until someone keeps a pointer past `arena_free`. A safe region system needs a static or dynamic argument that the region is unreachable when it is freed. That argument is where the type theory comes in, and it is the same argument [[Escape Analysis]] makes for stack allocation, made at a different granularity.

The other side of the ledger is *space*. A region holds everything until all of it is dead, so one long-lived object pins the rest. Berger et al. measured region peak footprints 6% to 63% above freeing each object promptly, averaging 23% ([OOPSLA 2002](https://people.cs.umass.edu/~emery/pubs/berger-oopsla2002.pdf)). Regions trade memory for time, and the systems below mostly differ in how well they keep that trade favourable.

## ***Foundations***
---
*Four ideas carry the rest of the note: what a region is, the two constructs of the Tofte-Talpin calculus, how effects prove a region is dead, and the outlives order that lets pointers flow from long-lived regions into short-lived ones but never back.*

### Regions, Arenas and Pools

The same mechanism goes by several names:

- **Arena** (Hanson, Zig, many C++ codebases) and **pool** (Apache) usually mean a programmer-managed region with no safety checks; [[Arena and Bump Allocators]] covers how they are built and where compilers use them.
- **Obstack** (GCC) is a region with stack-like partial freeing; Berger et al. count it as a region variant ([OOPSLA 2002](https://people.cs.umass.edu/~emery/pubs/berger-oopsla2002.pdf)).
- **Region** in the PL literature means a region with a static or dynamic safety argument. In Rust and the NLL RFC, "region" is also the compiler's name for what users call a lifetime ([RFC 2094](https://rust-lang.github.io/rfcs/2094-nll.html)), and that region never frees anything.
- **Region-based GC** (G1, .NET regions, Immix) is unrelated: it divides the heap into fixed blocks that a tracing collector evacuates. See [[Garbage Collection]].

### The Tofte-Talpin Calculus

Tofte and Talpin add two constructs to the call-by-value lambda calculus ([Tofte and Hallenberg 2001](https://hjemmesider.diku.dk/~henglein/space/space2001/papers/TofteHallenberg.pdf)):

- `e at ρ` evaluates `e` and stores the resulting value (a pair, a closure, a boxed number) in region ρ.
- `letregion ρ in e end` creates a fresh region at run time, evaluates `e`, then deallocates the region. It is "the only way of introducing and eliminating regions", so regions are pushed and popped like stack frames.

Functions can be **region-polymorphic**: a type scheme quantifies over region variables, and those become extra run-time parameters, so a caller says where the callee should put its result. With **polymorphic recursion** each recursive call can pass a different region, which is what lets intermediate results die per call rather than pile up ([Retrospective](https://elsman.com/mlkit/pdf/retro.pdf)).

### Effects Make Deallocation Safe

The calculus types each expression with both a type and an *effect*: the set of regions it may read (`get(ρ)`) or write (`put(ρ)`). Function arrows carry a *latent* effect, the regions touched when the function is called, which is the [[Effect Types]] idea that Talpin and Jouvelot introduced in 1992 and Tofte and Talpin extended to all allocation ([Retrospective](https://elsman.com/mlkit/pdf/retro.pdf)). The `letregion` rule, in the style of Tofte and Talpin 1997, is:

$$\frac{TE \vdash e : \mu,\ \varphi \qquad \rho \notin \mathrm{frv}(TE, \mu)}{TE \vdash \texttt{letregion}\ \rho\ \texttt{in}\ e\ \texttt{end} : \mu,\ \varphi \setminus \{\mathbf{get}(\rho), \mathbf{put}(\rho)\}}$$

In plain English: you may create and destroy region ρ around `e` only if ρ appears neither in the environment `e` was given nor in the type of the value `e` returns. Then nothing outside can hold a pointer into ρ, and the effects on ρ can be hidden from the outside ("effect masking"). Because closures record their latent effects, a function that would read ρ after it is gone has ρ in its type, so it cannot leave the `letregion` either. Soundness of this rule is what made region inference "provably correct" ([Tofte and Talpin 1997](https://scispace.com/pdf/region-based-memory-management-1eqb1hevbb.pdf)).

### Outlives - The Ordering Every Region System Needs

With LIFO regions, an outer region always lives at least as long as an inner one. Writing $\rho_1 \succeq \rho_2$ for "ρ₁ outlives ρ₂":

$$\rho_1 \succeq \rho_2 \implies \tau{*}\rho_1 \ <:\ \tau{*}\rho_2$$

A pointer into a longer-lived region can be used wherever a pointer into a shorter-lived one is expected, because it will stay valid at least that long. Cyclone made this its central subtyping rule ([Grossman et al. 2002](https://www.cs.tufts.edu/comp/150BUGS/cyclone-2002.pdf)); Rust's `'a: 'b` bound is the same relation, and OxCaml's `global < local` submoding is the two-point version of it ([ICFP 2024](https://antonlorenzen.de/oxidizing-ocaml-modal-memory-management.pdf)). The reverse direction, a long-lived object pointing into a short-lived region, is what every system forbids.

## ***How We Got Here***
---
*Arenas were a systems trick for decades; Tofte and Talpin turned them into a type theory in 1994; the ML Kit spent ten years learning what that theory cost in practice; and the ideas reached mainstream languages as checking (Cyclone, Rust) and as stack allocation (OxCaml) rather than as full region inference.*

```mermaid
timeline
    title Region-based memory management
    1967 : Ross's AED zones
    1989 : Hanson's arenas in C
    1992 : Talpin and Jouvelot type and effect discipline
    1994 : Tofte and Talpin, POPL, stack of regions
    1996 : Multiplicity inference and finite regions
    1997 : ML Kit 2 and the Information and Computation paper
    1998 : Gay and Aiken, safe explicit regions with RC
    1999 : Regions plus GC in the ML Kit
    2002 : Cyclone at PLDI
         : Berger et al. reconsider custom allocators
    2011 : Matsakis proposes pointer regions for Rust
    2017 : Rust NLL RFC, lifetimes as sets of CFG points
    2021 : MLKit regions with generational GC, JFP
    2023 : Jane Street locality in OCaml
    2024 : ReML at POPL
         : Modal memory management at ICFP
    2026 : Polonius alpha on Rust nightly
```

| Year | Work | What it added | Source |
|---|---|---|---|
| 1967 | Ross, AED free storage package | Hierarchy of zones, each freed at once | [Wikipedia](https://en.wikipedia.org/wiki/Region-based_memory_management) |
| 1989 | Hanson, "Fast allocation and deallocation of memory based on object lifetimes" | Arenas beat the fastest heap allocators on time per byte | [Wikipedia](https://en.wikipedia.org/wiki/Region-based_memory_management) |
| 1994 | Tofte and Talpin, POPL | "Implementation of the typed call-by-value λ-calculus using a stack of regions": the calculus, region inference, soundness | [Wikipedia](https://en.wikipedia.org/wiki/Region-based_memory_management); [Retrospective](https://elsman.com/mlkit/pdf/retro.pdf) |
| 1995 to 1996 | Hallenberg's region profiler; multiplicity inference (POPL 1996) | Finding leaks; most regions hold one value and can live on the stack | [Retrospective](https://elsman.com/mlkit/pdf/retro.pdf) |
| 1997 | ML Kit version 2; Tofte and Talpin, *Information and Computation* | First usable release; the journal version of the theory | [Retrospective](https://elsman.com/mlkit/pdf/retro.pdf); [paper](https://scispace.com/pdf/region-based-memory-management-1eqb1hevbb.pdf) |
| 1998 | Gay and Aiken, PLDI | Safe *explicit* regions in C (C@ / RC): `deleteregion` fails if a reference count says something still points in | [paper](https://www.cs.cornell.edu/courses/cs612/2000SP/papers/gay-regions.pdf) |
| 1999 to 2002 | Hallenberg's thesis; PLDI 2002 | Tracing GC *of* regions as a fallback for code that is not region friendly | [Retrospective](https://elsman.com/mlkit/pdf/retro.pdf) |
| 2002 | Cyclone, PLDI | Region names in pointer types; outlives subtyping; heap, stack and dynamic regions in one system | [Grossman et al.](https://www.cs.tufts.edu/comp/150BUGS/cyclone-2002.pdf) |
| 2011 | Matsakis, "Rust with Pointer Lifetimes" | "Pointer regions" for Rust, per function, loop body and `alt` arm, inferred within a function body | [gist](https://gist.github.com/nikomatsakis/1339627) |
| 2017 to 2018 | Rust NLL (RFC 2094) | A lifetime is a set of CFG points, solved from liveness and outlives constraints | [RFC 2094](https://rust-lang.github.io/rfcs/2094-nll.html) |
| 2021 | Elsman and Hallenberg, JFP | Regions with tag-free *generational* GC in MLKit's native x64 backend | [JFP](https://www.cambridge.org/core/journals/journal-of-functional-programming/article/integrating-region-memory-management-and-tagfree-generational-garbage-collection/782D317A9B811CD99FA0E924A35B6A58) |
| 2023 | Jane Street, "Oxidizing OCaml: Locality" | `local` values on a separate stack, inferred, in production | [Jane Street blog](https://blog.janestreet.com/oxidizing-ocaml-locality/) |
| 2024 | Elsman, ReML (POPL); Lorenzen et al. (ICFP) | Explicit region and effect annotations with disjointness constraints; locality as one of OxCaml's modes | [ReML](https://elsman.com/pdf/popl24-final.pdf); [ICFP 2024](https://antonlorenzen.de/oxidizing-ocaml-modal-memory-management.pdf) |

The arc in one sentence: full region inference proved that a compiler *can* manage memory without GC for a higher-order language, but the people who built it concluded that programmers had to understand the inference to avoid leaks, and the techniques that spread were the ones that ask the programmer for a little more (an annotation, a `stack_`, a lifetime) and promise a lot less (checking, not freeing).

## ***How It Works***
---
*Five concrete systems, each with a small example: the ML Kit's inference, Cyclone's explicit regions, Rust's borrow-checking regions and OxCaml's local mode, then a table comparing them.*

### Worked Example - Factorial and Polymorphic Recursion

Tofte and Hallenberg use a boxed factorial to show why region polymorphism matters ([SPACE 2001](https://hjemmesider.diku.dk/~henglein/space/space2001/papers/TofteHallenberg.pdf)):

```sml
letrec fa(n) = if n=0 then 1 else n*fa(n-1)
in fa 100
```

Without polymorphic recursion, every recursive call must use the caller's result region, so all 100 intermediate products land in `r0` and stay there until the outer `letregion` ends:

```
letrec fa[r1](n) = if n=0 then 1 at r1
                   else (n*fa[r1](n-1)) at r1
in fa[r0] 100
```

With polymorphic recursion, each call allocates its callee's result in a fresh local region `r2`, reads it, and frees it on return:

```
letrec fa[r1](n) = if n=0 then 1 at r1
                   else letregion r2
                        in (n*fa[r2](n-1)) at r1
                        end
in fa[r0] 100
```

The second version uses constant space for results (one live intermediate per frame). This was the lesson of the first prototype, whose results were "terrible" until region parameters and polymorphic recursion were added ([Retrospective](https://elsman.com/mlkit/pdf/retro.pdf)). Region inference has to discover the second program on its own; when it cannot, the result is a space leak that only a region profiler reveals.

ReML (POPL 2024) lets the programmer write the same thing directly and have the compiler check it ([Elsman](https://elsman.com/pdf/popl24-final.pdf)):

```sml
fun f () : int = let with r
                     val x = (3, 5)`r
                 in #1 x
                 end
```

The pair is placed explicitly in local region `r`, which is freed once its first component has been read. Unannotated Standard ML is still valid ReML; annotations are checked against the region-inference typing rules, and mismatches are errors.

### Inside the MLKit Pipeline

```mermaid
flowchart LR
    A[Standard ML source] --> B[Elaboration and<br/>static interpretation of modules]
    B --> C[Region inference<br/>letregion, at, region params]
    C --> D[Multiplicity inference<br/>finite vs infinite regions]
    D --> E[Storage mode analysis<br/>reset regions before reuse]
    E --> F[Code generation<br/>x64, Arm64, JavaScript]
    F --> G[Runtime<br/>region pages, stack regions,<br/>optional generational GC]
```

The stages that mattered most in practice, from the ML Kit's retrospective ([Tofte et al. 2004](https://elsman.com/mlkit/pdf/retro.pdf)):

- **Multiplicity inference** decides whether a region can ever hold more than one value. *Finite* regions get a fixed size and live in the function's stack frame; the authors call this "very powerful". In many programs 90% or more of allocations went to finite regions, and in one 1,000-line program over 99% were on the stack. Finite regions alone improved running time by roughly 3x.
- **Infinite regions** are lists of fixed-size pages. They are where fragmentation and leaks live, and the retrospective calls them unresolved.
- **Storage mode analysis** handles tail recursion. A loop that rebuilds a value in the same region would otherwise keep every old version; the analysis inserts *resets* that empty a region before the next allocation when nothing else is live in it. The authors call it complicated and fragile.
- **Garbage collection** of region pages, added in 1999, rescues programs that are not region friendly. The 2021 version is generational and partly tag-free, because region types tell the collector what a page holds; it often beats non-generational collection despite wasting more memory to fragmentation ([JFP 2021](https://www.cambridge.org/core/journals/journal-of-functional-programming/article/integrating-region-memory-management-and-tagfree-generational-garbage-collection/782D317A9B811CD99FA0E924A35B6A58)).

Numbers from the 1990s give the shape of the trade: against SML/NJ 0.93, optimized region programs ran from 10x faster to 4x slower, and used from 8% to over 3,000% of its memory. Adding GC made region-optimized programs use up to 4x more space but made unoptimized ones far smaller ([Retrospective](https://elsman.com/mlkit/pdf/retro.pdf)). The variance is the point: region inference is excellent on code shaped for it and poor on code that is not.

### Cyclone - Explicit Regions in a Safe C

Cyclone puts a region name in every pointer type ([Grossman et al., PLDI 2002](https://www.cs.tufts.edu/comp/150BUGS/cyclone-2002.pdf)):

| Region kind | Created by | Freed when | Allocate with |
|---|---|---|---|
| Heap `` `H `` | program start | never (optionally Boehm GC) | `malloc`, `new` |
| Stack | each block and each function's parameters | block exits | local declarations |
| Dynamic | `region r { s }` | control leaves `s`, including by `return`, `goto` or exception | `rnew(r)`, `rmalloc(r, ...)` |

A sketch in the paper's notation:

```c
int *`H saved;
void f() {
  region r {
    int *`r p = rnew(r) 42;   // lives in dynamic region r
    saved = p;                // rejected: `r does not outlive `H
  }                           // all of r freed here, in O(1)
}
```

Three design choices kept the annotation burden low enough to port C. *Defaults*: argument pointers get fresh region variables, and return types, globals and type definitions default to the heap. *Default effects*: a function's effect is computed from its prototype alone, so files still compile separately. *`regions_of(τ)`* stands in for effect variables, and existential types (closures, objects) carry an outlives bound like $\exists\alpha \succeq \rho$ instead of a latent effect. The result: porting about 18,000 lines of C changed about 8% of the code, and only about 6% of those changes (about 124 edits) were region annotations. I/O-bound programs ran at essentially C speed; compute-bound ones were slower, mainly because of fat pointers for bounds checks, not regions.

Gay and Aiken's earlier RC/C@ took the dynamic route instead: each region keeps a reference count of pointers into it from outside, and `deleteregion` fails if the count is non-zero ([PLDI 1998](https://www.cs.cornell.edu/courses/cs612/2000SP/papers/gay-regions.pdf)). Safe regions ran from 5% slower to 9% faster than the fastest allocator tested; the checks cost between almost nothing and 17%. This is the same move [[Reference Counting and Reuse]] makes for single objects, applied once per region.

### Rust - Regions That Free Nothing

Rust's lifetimes descend from region types: Matsakis's 2011 proposal called them "pointer regions", tied to function activations and loop bodies and inferred by unification inside a function body ([gist](https://gist.github.com/nikomatsakis/1339627)). The crucial difference is that a Rust region allocates and frees nothing. Ownership and `Drop` free memory; regions only *check* that every reference is used while what it borrows is alive. Weiss et al. make the distinction explicit, describing Rust's regions as "collections of these loans" and their lifetimes as "an approximation of the provenances of references", and noting that this is how Rust's regions differ from the region-based memory management literature ([Oxide](https://arxiv.org/pdf/1903.00982)).

The NLL design (RFC 2094) defines a lifetime as "a set of points in the control-flow graph" and solves two kinds of constraint ([RFC 2094](https://rust-lang.github.io/rfcs/2094-nll.html)):

- **Liveness:** if a variable whose type mentions `'a` is live at point P, then P ∈ `'a`.
- **Outlives:** `('a: 'b) @ P` means `'a` must include every point of `'b` reachable from P.

Its "problem case 3" is still the textbook example of where a flow-insensitive solution fails:

```rust
fn get_default<'r, K: Hash + Eq + Copy, V: Default>(
    map: &'r mut HashMap<K, V>, key: K,
) -> &'r mut V {
    match map.get_mut(&key) {
        Some(value) => value,                 // borrow must last until 'r
        None => {
            map.insert(key, V::default());    // NLL: error, map still borrowed
            map.get_mut(&key).unwrap()
        }
    }
}
```

Because the returned reference must live for `'r`, NLL keeps the first borrow alive across the whole function, including the `None` arm where no reference from it exists. [[Flow-Sensitive Borrow Checking|Polonius alpha]] accepts this because it checks outlives relationships flow-sensitively ([Rust blog, Aug 2026](https://blog.rust-lang.org/2026/08/04/enabling-polonius-alpha-on-nightly)). In region terms, Polonius lets a region be a *different* set of loans at different program points, which the Tofte-Talpin stack discipline never needed because its regions were lexical.

### OxCaml - Locality as a Mode

OxCaml (Jane Street's OCaml branch) brings back lexical stack regions without region variables. A *region* is a function body, a loop body, a `lazy` or a module-level binding; values at mode `local` cannot escape their region, so the compiler may put them on a separate **locals stack** that has the minor heap's layout and is reset when the region exits ([OxCaml docs](https://oxcaml.org/documentation/stack-allocation/reference/); [Jane Street blog](https://blog.janestreet.com/oxidizing-ocaml-locality/)):

```ocaml
let abc = stack_ (42, 24) in ...          (* force this tuple onto the locals stack *)
let l @ local = if n > 0 then n :: x else x in ...   (* weaken to local: may not escape *)
let make () = exclave_ ref 0               (* end my region early; allocate in caller's *)
(* sketch: *) val iter : ('a -> unit) @ local -> 'a list -> unit   (* callee promises not to keep f *)
```

- **Inference does most of it.** An allocation that provably does not escape goes on the locals stack without any annotation; `stack_` turns a would-be escape into a compile error instead of a silent heap allocation.
- **The rules are Cyclone's outlives rule with two points.** Local values may point to global (heap) ones, never the reverse; mutable fields and array elements must hold global values, so nothing can smuggle a local out through a mutation; a closure that captures a local is itself local.
- **`exclave_` is region polymorphism in one keyword.** It ends the callee's region before evaluating the result, so the result lands in the caller's region with no copying, which is what a Tofte-Talpin function does by taking its result region as a parameter.
- **Tail calls end the region.** Locals cannot be passed to a tail call unless it is marked `[@nontail]`, because the region is gone by the time the callee runs.

The ICFP 2024 paper formalizes locality alongside uniqueness and linearity as modes, gives locality a semantics with a stack-frame counter, and reports the design enabled by default and used by "hundreds of developers" in production ([Lorenzen et al.](https://antonlorenzen.de/oxidizing-ocaml-modal-memory-management.pdf)). The key engineering choice is that locality never needs a region *name*: there is one region per lexical scope and the mode says only "inside" or "outside", which is why it adds no lifetime parameters to OCaml types.

### Five Systems Side by Side

| | Tofte-Talpin / MLKit | Cyclone | Rust | OxCaml `local` | C arena |
|---|---|---|---|---|---|
| Who picks the region | compiler (inference); ReML lets programmer annotate | programmer, with defaults | n/a: regions check borrows, ownership frees | compiler infers; `stack_` / `@ local` to insist | programmer |
| Region shape | LIFO stack of regions; finite ones in frames | heap, per-block stack, dynamic LIFO | sets of CFG points (NLL) or loans per point (Polonius) | one per function, loop, lazy, module binding | arbitrary |
| Safety argument | type-and-effect system, effect masking | region types, outlives subtyping, live-region tracking | borrow checker over lifetimes | mode checking, `global < local` | none |
| Frees memory | yes, at `letregion` exit (plus GC fallback) | yes, at block / `region` exit | no (Drop does) | yes, locals stack reset at region exit | yes, at `arena_free` |
| Higher-order functions | region-polymorphic, latent effects on arrows | existentials with outlives bounds | lifetime parameters, `for<'a>` | `@ local` on arguments and results | n/a |
| Main failure mode | space leaks in infinite regions | annotation and fat-pointer cost | rejected valid programs (NLL case 3) | locals can't reach tail calls, mutable fields or exceptions | use-after-free |

## ***Where It Is Now***
---
*As of November 2026, full region inference survives in one maintained compiler (MLKit), region-style checking is about to get more precise in Rust, locality is OxCaml's everyday stack allocation, and Swift and Go are each adding their own scoped-lifetime features.*

| System | State, November 2026 | Source |
|---|---|---|
| **MLKit** | Maintained by Elsman; native x64 Linux and Arm64 macOS backends (published v4.7.23 Arm64 binaries require macOS 26 or newer) plus SMLtoJs; region inference "may be augmented with reference-tracing garbage collection"; ReML's explicit regions support parallel threads but not yet tracing GC | [GitHub](https://github.com/melsman/mlkit) |
| **ReML research** | Willén's thesis (revised 5 June 2026) adds explicit region resets and region pointers through the FFI, and runs a long-lived chat service with GC *disabled*, choosing when to reclaim by measured region usage; reports bounded memory and run time comparable to MLKit's GC | [Willén 2026](https://elsman.com/mlkit/pdf/willen-thesis-2026.pdf) |
| **Rust** | Polonius alpha enabled on nightly from 4 August 2026, stabilization aimed "before the end of the year"; opt out with `-Zpolonius=off`; not a superset of the older Datalog Polonius; does at least as much work as NLL, worst observed 2-3x outside the top 10,000 crates | [Rust blog](https://blog.rust-lang.org/2026/08/04/enabling-polonius-alpha-on-nightly); [2026 goal](https://goals.rust-lang.org/2026/polonius.html) |
| **OxCaml** | Stack allocation via `local`, `stack_` and `exclave_` documented as standard; regions per function, loop, lazy and module binding; Jane Street's `handled_effect` reuses `local` to track effect handlers (see [[Effect Types]]) | [OxCaml docs](https://oxcaml.org/documentation/stack-allocation/reference/) |
| **Swift** | Pitch #3 (25 February 2026) for a `@lifetime` attribute on functions returning `~Escapable` values such as `Span`, available as `@_lifetime` under the experimental `Lifetimes` feature; still a pitch | [Swift forums](https://forums.swift.org/t/pitch-3-compile-time-lifetime-dependency-annotations/84968) |
| **Go** | `region.Do(f)` proposal (golang/go#70257): memory that does not escape `f` is freed when it returns, escaping memory is handed to the GC; still an open draft with no prototype; the older arena package is "on indefinite hold" because arenas compose poorly with the language | [golang/go#70257](https://github.com/golang/go/issues/70257) |
| **Verona** | Regions as isolated units each with its own strategy (arena, reference counting or tracing GC), entered one at a time through a unique bridge reference | [Arvidsson et al. 2023](https://arxiv.org/pdf/2309.02983) |

Two currents are visible. The first is *checking* becoming more precise and more widespread: Polonius in Rust, `~Escapable` in Swift, modes in OxCaml, all of them static region systems that never free anything themselves. The second is *regions as GC escape hatches* in collected languages: Go's `region.Do`, Verona's per-region strategies and ReML's GC-off resets all keep a collector for the general case and give programmers a scoped way to free in bulk. Neither current is trying to make whole-program region inference the default again.

## ***Trade-offs & Open Problems***
---
*Regions buy speed and predictability with memory and programmer attention. The open problems are about keeping that bargain without asking programmers to understand the analysis.*

- **Space leaks are the price of bulk freeing.** One live object pins a region; Berger et al. found region footprints 23% above immediate freeing on average and lcc using about 3x what it needed over time ([OOPSLA 2002](https://people.cs.umass.edu/~emery/pubs/berger-oopsla2002.pdf)). *Reaps* (regions that also allow freeing single objects) ran within 0-8% of region speed while fixing producer-consumer patterns.
- **Inference is a black box.** The ML Kit's authors found that writing region-friendly code was time-consuming, needed expert understanding, and that annotated code was "verbose and fragile under source changes" ([Retrospective](https://elsman.com/mlkit/pdf/retro.pdf)). Their conclusion, "If practice objects, the reason could be that the theory is too complicated", is the best explanation of why OxCaml chose a two-point mode instead of named regions.
- **Fragmentation in infinite regions.** Page-list regions waste the unused tail of each page; MLKit's GC version reported region waste of up to 23% in some cases ([Retrospective](https://elsman.com/mlkit/pdf/retro.pdf)).
- **Tail calls and loops fight LIFO.** Storage mode analysis in the ML Kit and `[@nontail]` in OxCaml are two answers to the same problem: a region that must end before a tail call cannot hold the arguments to that call.
- **Mutation and regions.** Every system bans pointers from long-lived mutable state into short-lived regions: Cyclone by types, OxCaml by making mutable fields global, RC by counting. That ban is also why region systems struggle with caches and other long-lived mutable structures.
- **Precision of checkers.** NLL rejects valid programs; Polonius alpha accepts more but is "not a superset" of legacy Polonius and can cost 2-3x in the worst observed case ([Rust blog](https://blog.rust-lang.org/2026/08/04/enabling-polonius-alpha-on-nightly)). How far flow-sensitive region checking can go before checking time hurts is still being measured.
- **Regions plus concurrency.** ReML uses effect constraints so parallel branches have disjoint `put` effects ([POPL 2024](https://elsman.com/pdf/popl24-final.pdf)); its parallel mode does not yet support tracing GC ([GitHub](https://github.com/melsman/mlkit)). Verona avoids the question by letting one thread into a region at a time ([Arvidsson et al.](https://arxiv.org/pdf/2309.02983)).
- **Composition in GC'd languages.** Go set arenas aside because they compose poorly with the language ([golang/go#70257](https://github.com/golang/go/issues/70257)); whether a "free what didn't escape" scope can be added to a collected language without new type annotations is the open question `region.Do` is asking.

## ***Resources***
---
*Read the Tofte-Hallenberg talk for the shortest introduction, the 2004 retrospective for what actually happened, Cyclone's PLDI paper for explicit regions, RFC 2094 for Rust, and the OxCaml reference for the modern stack-allocation version.*

- [Region-Based Memory Management in Perspective](https://hjemmesider.diku.dk/~henglein/space/space2001/papers/TofteHallenberg.pdf): Tofte and Hallenberg, SPACE 2001 invited talk. The factorial example and a compact overview.
- [A Retrospective on Region-Based Memory Management](https://elsman.com/mlkit/pdf/retro.pdf): Tofte, Birkedal, Elsman, Hallenberg, *Higher-Order and Symbolic Computation* 17, 2004. Timeline, numbers and lessons.
- [Region-Based Memory Management](https://scispace.com/pdf/region-based-memory-management-1eqb1hevbb.pdf): Tofte and Talpin, *Information and Computation*, 1997. The calculus and soundness proof.
- [Integrating region memory management and tag-free generational garbage collection](https://www.cambridge.org/core/journals/journal-of-functional-programming/article/integrating-region-memory-management-and-tagfree-generational-garbage-collection/782D317A9B811CD99FA0E924A35B6A58): Elsman and Hallenberg, JFP 2021.
- [Explicit Effects and Effect Constraints in ReML](https://elsman.com/pdf/popl24-final.pdf): Elsman, POPL 2024.
- [Programmer-Directed Region Management in ReML](https://elsman.com/mlkit/pdf/willen-thesis-2026.pdf): Willén, thesis, June 2026.
- [MLKit on GitHub](https://github.com/melsman/mlkit): the compiler, backends and ReML.
- [Region-Based Memory Management in Cyclone](https://www.cs.tufts.edu/comp/150BUGS/cyclone-2002.pdf): Grossman, Morrisett, Jim, Hicks, Wang, Cheney, PLDI 2002 ([abstract](https://www.cs.umd.edu/~mwh/papers/GrossmanMJHWC02.html)).
- [Memory Management with Explicit Regions](https://www.cs.cornell.edu/courses/cs612/2000SP/papers/gay-regions.pdf): Gay and Aiken, PLDI 1998.
- [Reconsidering Custom Memory Allocation](https://people.cs.umass.edu/~emery/pubs/berger-oopsla2002.pdf): Berger, Zorn, McKinley, OOPSLA 2002. Regions measured against general-purpose allocators; reaps.
- [Rust with Pointer Lifetimes: A Proposal](https://gist.github.com/nikomatsakis/1339627): Matsakis, November 2011.
- [RFC 2094: Non-lexical lifetimes](https://rust-lang.github.io/rfcs/2094-nll.html): lifetimes as sets of CFG points; the three problem cases.
- [Oxide: The Essence of Rust](https://arxiv.org/pdf/1903.00982): Weiss, Gierczak, Patterson, Matsakis, Ahmed, 2019. Regions as approximate provenances.
- [Enabling the next iteration of the borrow checker on nightly](https://blog.rust-lang.org/2026/08/04/enabling-polonius-alpha-on-nightly): Rust blog, 4 August 2026; [Polonius 2026 project goal](https://goals.rust-lang.org/2026/polonius.html).
- [Oxidizing OCaml: Locality](https://blog.janestreet.com/oxidizing-ocaml-locality/): Slater, Jane Street, May 2023.
- [OxCaml stack allocation reference](https://oxcaml.org/documentation/stack-allocation/reference/): current syntax and rules.
- [Oxidizing OCaml with Modal Memory Management](https://antonlorenzen.de/oxidizing-ocaml-modal-memory-management.pdf): Lorenzen, White, Dolan, Eisenberg, Lindley, ICFP 2024.
- [Pitch #3: Compile-time lifetime dependency annotations](https://forums.swift.org/t/pitch-3-compile-time-lifetime-dependency-annotations/84968): Swift forums, February 2026.
- [Go proposal: memory regions](https://github.com/golang/go/issues/70257): `region.Do` and the arena hold.
- [Reference Capabilities for Flexible Memory Management](https://arxiv.org/pdf/2309.02983): Arvidsson et al., 2023. Verona's per-region strategies.
- [Region-based memory management (Wikipedia)](https://en.wikipedia.org/wiki/Region-based_memory_management): history and pre-1994 arena work.

## ***Related Notes***
---
*Regions sit between garbage collection and manual freeing, share their safety argument with escape analysis and effect types, and became Rust's borrow checking and OxCaml's stack allocation.*

- [[Effect Types]] — Talpin and Jouvelot's type-and-effect discipline, which regions extend; OxCaml reuses `local` to track handlers.
- [[Escape Analysis]] — The automatic, analysis-only route to the same stack allocation that `local` and finite regions give.
- [[Garbage Collection]] — What regions avoid, what MLKit falls back to, and the unrelated "region-based" collectors.
- [[Reference Counting and Reuse]] — Per-object freeing; Gay and Aiken's per-region counts apply the same idea to whole regions.
- [[Type Systems and Inference]] — Hindley-Milner, polymorphic recursion and the inference region inference is built on.
- [[Pointer and Alias Analysis]] — Region and lifetime facts are alias facts: disjoint regions cannot alias.
- [[Closure Conversion and Defunctionalization]] — Closures are allocations too; latent effects and OxCaml's local closures decide where they live.
- [[Value Types and Flattening]] — The other way to keep values off the heap: don't box them at all.
- [[Safepoints and Stack Maps]] — What a collector must know about frames, including frames that hold region or local-stack pointers.
- [[Software Fault Isolation]] — Memory isolation enforced at run time rather than by types.
- [[Linear and Uniqueness Types]] — Ownership and uniqueness, the half of Rust and OxCaml that actually frees memory.
- [[Flow-Sensitive Borrow Checking]] — Rust's lifetimes in depth: NLL point sets, Polonius loan sets and the 2026 alpha.
- [[View Types and Place-Based Lifetimes]] — Lifetimes that name places (`'self.text`) instead of regions, and why that enables internal references.
- [[Capture Checking and Capabilities]] — Scala's capture sets, another type-level answer to "what can this value reach after it escapes?"
- [[Arena and Bump Allocators]] — The unchecked engineering side: bump pointers, obstacks, pools, LLVM and rustc arenas, Go's arena hold.
