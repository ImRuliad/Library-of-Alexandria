---
tags:
  - compilers
  - frontier
  - rust
  - borrow-checking
  - lifetimes
  - nll
  - polonius
  - datalog
  - dataflow
  - mir
  - a-mir-formality
  - ownership
status: complete
sources:
  - https://rust-lang.github.io/rfcs/2094-nll.html
  - https://rustc-dev-guide.rust-lang.org/borrow-check.html
  - https://rustc-dev-guide.rust-lang.org/borrow-check/region-inference.html
  - https://rustc-dev-guide.rust-lang.org/borrow-check/two-phase-borrows.html
  - https://smallcultfollowing.com/babysteps/blog/2018/04/27/an-alias-based-formulation-of-the-borrow-checker/
  - https://rust-lang.github.io/polonius/print.html
  - https://rust-lang.github.io/polonius/rules/relations.html
  - https://rust-lang.github.io/polonius/rules/loans.html
  - https://rust-lang.github.io/polonius/see_also.html
  - https://blog.rust-lang.org/inside-rust/2023/10/06/polonius-update/
  - https://goals.rust-lang.org/2025h1/Polonius.html
  - https://goals.rust-lang.org/2026/polonius.html
  - https://goals.rust-lang.org/2026/a-mir-formality.html
  - https://goals.rust-lang.org/2026/roadmap-borrow-checker-within.html
  - https://github.com/rust-lang/goals/issues/118
  - https://blog.rust-lang.org/2026/08/04/enabling-polonius-alpha-on-nightly/
  - https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_borrowck/polonius/mod.rs.html
  - https://doc.rust-lang.org/beta/nightly-rustc/rustc_session/config/enum.Polonius.html
  - https://github.com/rust-lang/rust/issues/92985
  - https://www.infoworld.com/article/4240528/four-major-changes-coming-to-rust.html
  - https://arxiv.org/abs/1903.00982
  - https://arxiv.org/html/2611.06319
  - https://clang.llvm.org/docs/LifetimeSafety.html
  - https://mojolang.org/docs/manual/values/lifetimes/
  - https://blog.rust-lang.org/2018/12/06/Rust-1.31-and-rust-2018/
  - https://blog.rust-lang.org/2019/11/01/nll-hard-errors/
  - https://patchwork.sourceware.org/project/gcc/patch/20240801145809.366388-119-arthur.cohen@embecosm.com/
created: 2026-11-28
updated: 2026-11-28
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Places, Loans and the Five Rules|Places, Loans and the Five Rules]]
    - [[#Liveness|Liveness]]
    - [[#Outlives as Subset|Outlives as Subset]]
    - [[#Two Readings of a Lifetime|Two Readings of a Lifetime]]
    - [[#Flow-Sensitive, Location-Sensitive, Neither|Flow-Sensitive, Location-Sensitive, Neither]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The MIR Borrow Checker Pipeline|The MIR Borrow Checker Pipeline]]
    - [[#NLL - Lifetimes as Sets of Points|NLL - Lifetimes as Sets of Points]]
    - [[#Problem Case 3 - Where NLL Gives Up|Problem Case 3 - Where NLL Gives Up]]
    - [[#Datalog Polonius - Origins as Sets of Loans|Datalog Polonius - Origins as Sets of Loans]]
    - [[#Polonius Alpha - Reachability in a Localized Graph|Polonius Alpha - Reachability in a Localized Graph]]
    - [[#What Each Checker Accepts|What Each Checker Accepts]]
    - [[#Two-Phase Borrows|Two-Phase Borrows]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A borrow checker proves that no reference is used after something it borrows from has been mutated, moved or freed. Rust's has gone from lexical scopes (until 2018), to NLL's "a lifetime is a set of CFG points" (2018 to now), to Polonius's "an origin is a set of loans", which can hold different loans at different program points. That last step, flow-sensitivity, is what the 2026 Polonius alpha finally ships on nightly.*

- **The job.** On Rust's MIR, the borrow checker enforces initialization before use, no double moves, no move while borrowed, no access to a place while it is mutably borrowed (except through that reference), and no mutation while it is shared-borrowed ([rustc dev guide](https://rustc-dev-guide.rust-lang.org/borrow-check.html)). It is a [[Dataflow Analysis]] over the control-flow graph plus a constraint solve, in the same family as [[Type Systems and Inference]].
- **NLL (RFC 2094, 2017; default in the 2018 edition).** A lifetime is "a set of points in the control-flow graph", grown to a fixed point from liveness and outlives constraints; a borrow conflicts only while its lifetime contains the point of the access ([RFC 2094](https://rust-lang.github.io/rfcs/2094-nll.html)). It fixed three of the RFC's four problem cases.
- **Problem case 3 survived.** When a borrow is *returned* from one branch, NLL keeps it alive in every branch, so the classic "look up, or insert if missing" on a `HashMap` is rejected. The Rust team describes NLL's analysis as flow-insensitive ([Rust blog, Aug 2026](https://blog.rust-lang.org/2026/08/04/enabling-polonius-alpha-on-nightly/)).
- **Polonius (2018).** Matsakis reformulated a lifetime as a set of *loans* and wrote the checker in Datalog; it accepted problem case 3 but "did not scale and had no path to stabilization" ([2026 goal](https://goals.rust-lang.org/2026/polonius.html)).
- **Polonius alpha (2023 design, nightly default since 4 August 2026).** A "location-sensitive version of the borrow checker that uses reachability within a combined subset + CFG graph to determine loan liveness", built inside the NLL implementation; it accepts everything NLL does plus problem case 3 and filtering lending iterators ([2026 goal](https://goals.rust-lang.org/2026/polonius.html)).
- **As of 28 November 2026:** still nightly-only; the team aimed to stabilize "prior to the end of the year" ([Rust blog](https://blog.rust-lang.org/2026/08/04/enabling-polonius-alpha-on-nightly/)), and no stabilization had been announced when InfoWorld covered it on 18 November ([InfoWorld](https://www.infoworld.com/article/4240528/four-major-changes-coming-to-rust.html)). A formal model in a-mir-formality is the other half of the 2026 goal, and a Rocq-verified Polonius appeared on arXiv this month ([Wu, Chen, Wang](https://arxiv.org/html/2611.06319)).

## ***The Problem***
---
*Rust promises memory safety without a garbage collector by checking, at compile time, that references never outlive or alias badly with what they point to. Every checker that is sound must reject some correct programs; the history here is the work of shrinking that set without making compiles slow.*

The checker has to answer one question at every MIR statement: *is any borrow that this statement conflicts with still going to be used later?* If yes, it is an error. If the checker over-estimates how long borrows live, it rejects correct code. The RFC that introduced NLL opened with four such over-estimates in the old, scope-based checker ([RFC 2094](https://rust-lang.github.io/rfcs/2094-nll.html)):

| Case | Pattern | Old checker's mistake | Fixed by |
|---|---|---|---|
| 1 | `let slice = &mut data[..]; capitalize(slice); data.push('d');` | borrow lasted to the end of `slice`'s *scope* | NLL |
| 2 | `match map.get_mut(&key) { Some(v) => ..., None => { map.insert(..); } }` | borrow covered the whole `match` | NLL |
| 3 | same lookup, but the `Some` arm *returns* the reference to the caller | borrow had to live as long as the caller's lifetime `'r`, in every arm | **Polonius** |
| 4 | `result.push(&mut list.value); list = n;` in a loop over a list | overwriting any prefix of a borrowed path was forbidden, even through `&mut` | NLL (assignment kills the loan) |

Case 3 is the stubborn one because the length of the borrow is decided by the *function signature*, not by the code: once a reference flows into the return value its lifetime is `'r`, and `'r` means "until some point in the caller". A checker that gives each lifetime one value for the whole function has to assume that every point of the body is inside `'r`, including the `None` arm where the reference never escapes.

The workarounds are real costs. For case 3 you either do the lookup twice (`if map.contains_key(..) { return map.get_mut(..).unwrap() }`), use the `entry` API, or reach for `unsafe`. For lending iterators, the RFC-era limitation blocks a safe `filter` adapter entirely, because `next` can only be called once per item, so the double-lookup trick does not apply ([rust#92985](https://github.com/rust-lang/rust/issues/92985)).

## ***Foundations***
---
*Five ideas carry the rest: what a loan is, liveness, outlives read as subset, the two ways to read a lifetime (points or loans), and what "flow-sensitive" means precisely here.*

### Places, Loans and the Five Rules

A **place** is an lvalue path: a local, a field of a place, or a dereference of a place (`x`, `x.f`, `*x.f`). A **loan** is created by a borrow expression; NLL describes it as a tuple of a lifetime, a kind (shared, unique or mutable) and the borrowed place ([RFC 2094](https://rust-lang.github.io/rfcs/2094-nll.html)). An **access** is any read, write, move or storage-dead of a place; the RFC classifies each as shallow or deep and read or write, and an access is illegal if it conflicts with a relevant loan that is still in scope. A shallow write to `a` is fine while `*a` is borrowed (the old reference value is replaced, not the target); a deep access follows the place's *supporting prefixes*, stopping at a dereference of a shared reference.

The rules being enforced are the five listed in the TL;DR. The rest of this note is about one sub-question: for each loan, at which points is it still *live*, meaning some later use could observe it?

### Liveness

A variable is **live** at point P if its current value may be used later on some path from P. Liveness is the textbook backward [[Dataflow Analysis]]:

$$\mathrm{LiveIn}(n) = \mathrm{Use}(n) \cup \big(\mathrm{LiveOut}(n) \setminus \mathrm{Def}(n)\big), \qquad \mathrm{LiveOut}(n) = \bigcup_{s \in \mathrm{succ}(n)} \mathrm{LiveIn}(s)$$

*In words: a variable is live entering a statement if the statement reads it, or if it is live afterwards and the statement does not overwrite it.* A lifetime (or origin) is live at P if it appears in the type of a variable that is live at P ([RFC 2094](https://rust-lang.github.io/rfcs/2094-nll.html)). Everything below starts from these facts; rustc's Polonius alpha even computes some of them lazily because computing liveness for more locals than NLL needs "can be expensive" ([rustc source](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_borrowck/polonius/mod.rs.html)).

### Outlives as Subset

Copying `&'a T` into a variable of type `&'b T` requires `'a: 'b` ("`'a` outlives `'b`"). Matsakis's 2018 insight was to read that same constraint as *subset* once lifetimes are sets of loans: "`'a` instead corresponds to a set of loans", and a reference of type `&'a i32` is invalidated if any loan in `'a` is violated ([alias-based formulation](https://smallcultfollowing.com/babysteps/blog/2018/04/27/an-alias-based-formulation-of-the-borrow-checker/)). The two readings point in opposite directions, which is a common source of confusion:

| Reading | `'a: 'b` means | To approximate a reference safely you... |
|---|---|---|
| Lifetime as a set of points (NLL) | `'a` ⊇ `'b`: `'a` lasts at least as long | *shorten* its lifetime |
| Origin as a set of loans (Polonius) | `'a` ⊆ `'b`: every loan `'a` might come from, `'b` might come from too | *enlarge* its set of possible loans |

Polonius calls the loan-set version an **origin**: "the set of loans from which a reference may have been created" ([Polonius book](https://rust-lang.github.io/polonius/print.html)). Clang's 2026 lifetime-safety analysis and Mojo use the same word ([Clang docs](https://clang.llvm.org/docs/LifetimeSafety.html); [Mojo manual](https://mojolang.org/docs/manual/values/lifetimes/)).

### Two Readings of a Lifetime

Take `let r = &x; use(r);`. NLL asks *where* `r`'s lifetime must hold: at every point from the borrow to the last use. Polonius asks *what* `r` might point at: the loan `L0` created by `&x`. An error is an access to `x` that invalidates `L0` while some live variable's origin still contains `L0`. Both give the same answer on straight-line code. They differ when control flow merges or splits, because a set of loans can be *different at different points* while NLL's set of points is one value for the whole function.

### Flow-Sensitive, Location-Sensitive, Neither

The vocabulary is used loosely, so it helps to pin it down:

- **Liveness-based** (NLL's step beyond scopes): a borrow ends where its reference stops being live, not at a closing brace.
- **Flow-insensitive outlives** (NLL as implemented): once `'a: 'b` is required, it is treated as true for the whole body. The Rust team's own description is that "NLL's analysis is *flow-insensitive*" ([Rust blog, Aug 2026](https://blog.rust-lang.org/2026/08/04/enabling-polonius-alpha-on-nightly/)), even though the RFC sketched location-aware constraints written `('a: 'b) @ P` ([RFC 2094](https://rust-lang.github.io/rfcs/2094-nll.html)).
- **Location-sensitive / flow-sensitive outlives** (Polonius): a subset fact holds *at a point* and is carried forward along CFG edges only while both origins stay live. The blog calls the alpha's addition "flow-sensitive borrow checking of lifetime outlives relationships".

## ***How We Got Here***
---
*Ten years from RFC to (almost) stable: the ideas arrived in 2017 and 2018, and the rest of the time went into making them fast enough to run on every crate.*

```mermaid
timeline
    title Rust borrow checking
    2012 to 2017 : AST borrow checker, lifetimes tied to lexical scopes
    2017 : RFC 2094 non-lexical lifetimes on MIR
    2018 : Polonius, alias-based Datalog formulation (Apr)
         : NLL default in the 2018 edition, Rust 1.31 (Dec)
    2019 : NLL errors become hard errors, migrate mode remains
    2022 : Migrate mode removed, NLL is the only checker
    2023 : New location-sensitive formulation inside NLL (Oct update)
    2025 : Localized constraint graph lands behind -Zpolonius=next
    2026 : Polonius alpha default on nightly (4 Aug)
         : Stabilization targeted for end of year
```

| When | What | Why it mattered | Source |
|---|---|---|---|
| 2017 | RFC 2094 | Lifetimes as CFG point sets; liveness and outlives constraints solved to a fixed point; borrow errors from a "loans in scope" dataflow | [RFC 2094](https://rust-lang.github.io/rfcs/2094-nll.html) |
| Apr 2018 | "An alias-based formulation of the borrow checker" | Lifetimes as loan sets, outlives as subset, rules in Datalog run on differential dataflow; passed the NLL test suite and accepted cases NLL rejected, but "slower than existing analysis" | [Matsakis](https://smallcultfollowing.com/babysteps/blog/2018/04/27/an-alias-based-formulation-of-the-borrow-checker/) |
| Dec 2018 | Rust 1.31 / 2018 edition | NLL on by default for the new edition | [Rust blog](https://blog.rust-lang.org/2018/12/06/Rust-1.31-and-rust-2018/) |
| Nov 2019 | NLL hard errors | Old AST checker phased out except for a "migrate mode" used for error reporting | [Rust blog](https://blog.rust-lang.org/2019/11/01/nll-hard-errors/) |
| 2018 to 2022 | `polonius-engine` crate on datafrog | Naive, DatafrogOpt, LocationInsensitive and Hybrid variants; usable through `-Zpolonius` but "not really ready for widespread use" | [Polonius book](https://rust-lang.github.io/polonius/print.html) |
| 2019 to 2021 | Oxide | A formal Rust core treating lifetimes as "an approximation of the provenances of references", with a type-safety proof | [Weiss et al.](https://arxiv.org/abs/1903.00982) |
| Aug 2022 | Migrate mode removed | NLL is the only borrow checker | [Rust blog, Aug 2026](https://blog.rust-lang.org/2026/08/04/enabling-polonius-alpha-on-nightly/) |
| Oct 2023 | Polonius update | A new formulation that "required minimal rearchitecture of the existing NLL implementation" | [Polonius update](https://blog.rust-lang.org/inside-rust/2023/10/06/polonius-update/); [Rust blog, Aug 2026](https://blog.rust-lang.org/2026/08/04/enabling-polonius-alpha-on-nightly/) |
| 2025 | `-Zpolonius=next` | "Location-dependent outlives constraints" in a new constraint graph from typeck and liveness; goal to pass problem case 3 and accept lending iterators | [2025h1 goal](https://goals.rust-lang.org/2025h1/Polonius.html) |
| Feb 2026 | Lazy localized constraints (rust#150551) | "feels stabilizable" | [goal issue #118](https://github.com/rust-lang/goals/issues/118) |
| 4 Aug 2026 | Alpha on by default in nightly | Opt out with `-Zpolonius=off` | [Rust blog](https://blog.rust-lang.org/2026/08/04/enabling-polonius-alpha-on-nightly/) |

The pattern is the usual one for compiler analyses: the precise formulation came first, as declarative rules that were easy to state and check, and the production version had to be re-derived as an incremental change to the existing fast analysis. The same story played out in [[Pointer and Alias Analysis]], where Datalog-based Doop was the research vehicle and production compilers kept their own solvers.

## ***How It Works***
---
*First the pipeline, then a walk through NLL on a small example, then why problem case 3 defeats it, then the two Polonius formulations that fix it: the Datalog rules and the alpha's reachability graph.*

### The MIR Borrow Checker Pipeline

rustc borrow-checks MIR, not source, because MIR makes every borrow, move and drop an explicit statement on a CFG (see [[Intermediate Representations]] and [[Compiler Pipeline]]). The dev guide lists the phases in order ([rustc dev guide](https://rustc-dev-guide.rust-lang.org/borrow-check.html)):

```mermaid
flowchart TD
    A[MIR copy] --> B[Renumber regions:<br/>fresh inference variable per lifetime]
    B --> C[Move and initialization<br/>dataflow]
    C --> D[MIR type check:<br/>collect outlives constraints]
    D --> E[Region inference:<br/>points each lifetime must contain]
    E --> F[Borrows in scope:<br/>forward dataflow]
    F --> G[Final walk:<br/>report conflicting accesses]
    D -. Polonius alpha .-> P[Localized constraint graph<br/>loan liveness by reachability]
    P -. live loans .-> F
```

In NLL, region inference produces, for every region variable, a set of CFG points plus `end('a)` elements for each universal (named, caller-chosen) region it must outlive ([region inference](https://rustc-dev-guide.rust-lang.org/borrow-check/region-inference.html)). The alpha keeps the pipeline and changes which loans the borrows-in-scope step considers live.

### NLL - Lifetimes as Sets of Points

Problem case 1, in RFC-style MIR points:

```rust
let mut data = vec!['a', 'b', 'c'];
let slice = &mut data[..];   // P1: loan L0 of data, slice: &'s mut [char]
capitalize(slice);           // P2: last use of slice
data.push('d');              // P3: mutable access to data
```

1. **Liveness constraints.** `slice` is live at P2, so `'s` must contain P1 and P2. It is dead at P3, so nothing forces P3 into `'s`.
2. **Outlives constraints.** The borrow `&'b mut data[..]` flows into `slice`, giving `'b: 's`, so `'b` ⊇ {P1, P2}.
3. **Solve.** Start every region empty and grow to the least fixed point: `'b = 's = {P1, P2}` ([RFC 2094](https://rust-lang.github.io/rfcs/2094-nll.html)).
4. **Loans in scope.** A forward dataflow where a borrow generates its loan, an assignment to a prefix of the borrowed path kills it, and "any loans whose region does not include P are killed":

$$\mathrm{InScope}_{out}(P) = \big(\mathrm{InScope}_{in}(P) \setminus \mathrm{Kill}(P)\big) \cup \mathrm{Gen}(P), \qquad \mathrm{InScope}_{in}(P) = \bigcup_{Q \in \mathrm{pred}(P)} \mathrm{InScope}_{out}(Q)$$

*In words: a loan is in scope after a statement if it was in scope before and the statement neither overwrote its path nor left its region, or if the statement created it.* At P3, `L0`'s region does not include P3, so `L0` is out of scope and `data.push` is accepted. The old scope-based checker would have kept `L0` alive until `slice`'s closing brace.

### Problem Case 3 - Where NLL Gives Up

```rust
fn get_default<'r, K: Hash + Eq + Copy, V: Default>(
    map: &'r mut HashMap<K, V>, key: K,
) -> &'r mut V {
    match map.get_mut(&key) {          // loan L0 of *map, result: Option<&'v mut V>
        Some(value) => value,          // 'v flows into the return type: 'v: 'r
        None => {
            map.insert(key, V::default());  // mutable access to *map
            map.get_mut(&key).unwrap()
        }
    }
}
```

Lowered to a sketch of MIR:

```text
bb0:  _3 = &'1 mut (*map)                 // loan L0, origin '1
      _4 = get_mut(move _3, &key)         // _4: Option<&'2 mut V>, so '1: '2
      switchInt(discr(_4)) -> [Some: bb1, None: bb2]
bb1:  _0 = move ((_4 as Some).0)          // '2: 'r
      return
bb2:  _5 = &'3 mut (*map)                 // conflicts with L0 if L0 is live
      insert(move _5, key, ...)
      ...
```

`'r` is a universal region: the caller chooses it, so inside the body it must be treated as covering every point plus `end('r)`. NLL's outlives constraints are not tied to bb1, so `'1: '2: 'r` makes `'1` cover bb2 too, `L0` is still in scope at bb2, and the `insert` is an error. The RFC planned to handle this with named-lifetime "Layer 4", which it reported as only partially implemented in its prototype ([RFC 2094](https://rust-lang.github.io/rfcs/2094-nll.html)); NLL as shipped still rejects this function.

### Datalog Polonius - Origins as Sets of Loans

Polonius takes **input facts** generated from MIR and derives errors with a handful of rules. The inputs ([Polonius book](https://rust-lang.github.io/polonius/rules/relations.html)):

| Relation | Meaning |
|---|---|
| `cfg_edge(P, Q)` | control can flow from point P to Q |
| `loan_issued_at(O, L, P)` | loan L created at P, producing a reference with origin O |
| `loan_killed_at(L, P)` | a prefix of L's borrowed path is overwritten at P |
| `loan_invalidated_at(P, L)` | an action at P would violate L (writes, moves, conflicting borrows) |
| `subset_base(O1, O2, P)` | O1 flows into O2 at P (from type checking) |
| `origin_live_at(O, P)` | O appears in the type of a variable live at P |
| `placeholder(O, L)` | O is a named lifetime from outside the function, with a stand-in loan L |
| `known_placeholder_subset(O1, O2)` | declared or implied bounds between named lifetimes |

The core rules, from the Naive variant ([loan analysis rules](https://rust-lang.github.io/polonius/rules/loans.html)):

```prolog
subset(O1, O2, P) :- subset_base(O1, O2, P).
subset(O1, O3, P) :- subset(O1, O2, P), subset(O2, O3, P).
subset(O1, O2, Q) :- subset(O1, O2, P), cfg_edge(P, Q),
                     (origin_live_on_entry(O1, Q); placeholder(O1, _)),
                     (origin_live_on_entry(O2, Q); placeholder(O2, _)).

origin_contains_loan_on_entry(O, L, P)  :- loan_issued_at(O, L, P).
origin_contains_loan_on_entry(O2, L, P) :- origin_contains_loan_on_entry(O1, L, P),
                                           subset(O1, O2, P).
origin_contains_loan_on_entry(O, L, Q)  :- origin_contains_loan_on_entry(O, L, P),
                                           !loan_killed_at(L, P), cfg_edge(P, Q),
                                           (origin_live_on_entry(O, Q); placeholder(O, _)).

loan_live_at(L, P) :- origin_contains_loan_on_entry(O, L, P),
                      (origin_live_on_entry(O, P); placeholder(O, _)).

errors(L, P) :- loan_invalidated_at(L, P), loan_live_at(L, P).
```

Read in plain English:

- A subset fact is *local to a point*. It chains transitively at that point, and it moves to the next point only if both origins are still live there.
- A loan sits in the origin that created it, spreads to origins it is a subset of *at the same point*, and moves forward along the CFG while its origin stays live and the loan is not killed.
- A loan is live where some live origin holds it, and an error is an invalidation of a live loan.

Apply this to `get_default`. `L0` enters `'1` at bb0, spreads to `'2` at the call, and reaches `'r` only at bb1, because `subset('2, 'r)` is created there. Along the edge into bb2, `_4` is dead (the `None` arm never reads it), so neither `'1` nor `'2` is live and nothing carries `L0` into bb2. `'r` is a placeholder and always live, but it never contains `L0` on the bb2 path. So `loan_live_at(L0, bb2)` is false and the `insert` is accepted. The same liveness refinement accepts Matsakis's original motivating example, a loop that reassigns `temp = temp.maybe_next()`, which NLL rejected because the borrow seemed to stay live around the loop ([alias-based formulation](https://smallcultfollowing.com/babysteps/blog/2018/04/27/an-alias-based-formulation-of-the-borrow-checker/)).

**Why it did not ship.** The rules materialize `subset` and `origin_contains_loan_on_entry` *per point*, which is the transitive closure of the subset relation at every point of the function. The book itself warns that "naively implementing the polonius rules can be quite slow" and offers cheaper variants ([Polonius book](https://rust-lang.github.io/polonius/print.html)):

| Variant | Idea | Precision |
|---|---|---|
| Naive | the rules above, whole closure | reference semantics |
| DatafrogOpt | same results, closure only where it can matter (skips short-lived origins and ones that never reach errors) | same as Naive |
| LocationInsensitive | ignore where subsets happen | may report spurious errors; if it reports none, Naive reports none |
| Hybrid | LocationInsensitive first, then DatafrogOpt only on its candidate errors | same as Naive |

Even so, the project concluded that this implementation "has no path to stabilization due to scalability issues" ([2025h1 goal](https://goals.rust-lang.org/2025h1/Polonius.html)). It is still in rustc as `-Zpolonius=legacy`, documented as "Legacy version, using datalog and the `polonius-engine` crate" ([rustc docs](https://doc.rust-lang.org/beta/nightly-rustc/rustc_session/config/enum.Polonius.html)), and other projects have reused the engine: gccrs's 2024 patch series includes a Polonius fact collector and FFI to it ([gcc-patches](https://patchwork.sourceware.org/project/gcc/patch/20240801145809.366388-119-arthur.cohen@embecosm.com/)).

### Polonius Alpha - Reachability in a Localized Graph

The alpha keeps NLL's machinery and adds one thing: a graph whose nodes are *(origin, point)* pairs. The module documentation in rustc describes it ([rustc source](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_borrowck/polonius/mod.rs.html)):

- "Loan propagation is seen as a reachability problem (with some subtleties) between where the loan is introduced and a given point."
- **Type-checking edges** let loans flow from region to region *at the same CFG point* (NLL's outlives constraints, now localized to where they arise).
- **Liveness edges** let loans flow from point to point *between live regions* at those points. Their direction comes from variance: covariant gives `O at P1 -> O at P2`, contravariant the reverse, invariant both ways, so "loans can flow 'back in time'".
- "When incorporating kills in the traversal, the loans reaching a given point are considered live." Those live loans then go into NLL's usual loans-in-scope dataflow.

For `get_default` the reachable part of the graph looks like this:

```mermaid
flowchart LR
    L0((loan L0)) --> A["'1 @ bb0"]
    A -->|typeck at call| B["'2 @ bb0"]
    B -->|liveness| C["'2 @ bb1"]
    C -->|typeck at return| D["'r @ bb1"]
    D -->|liveness| E["'r @ return"]
    R["'r @ bb2"]
    X["'1, '2 @ bb2: dead, no node"]
```

`'r @ bb2` exists (placeholders are live everywhere) but is unreachable from `L0`, so `L0` is not live at bb2. NLL, by contrast, has a single node per region, `'r` covers bb2, and `L0` reaches it.

The 2026 goal summarizes the design as "a location-sensitive version of the borrow checker that uses reachability within a combined subset + CFG graph to determine loan liveness" ([2026 goal](https://goals.rust-lang.org/2026/polonius.html)). The graph is built lazily: liveness is computed "on-demand when traversing the outlives graph", which avoids "computing liveness eagerly on many more locals than NLLs" ([rustc source](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_borrowck/polonius/mod.rs.html)). The source is candid that the traversal is "an approximation of liveness", with known subtleties around back-in-time edges and kills.

A different 2026 reading of the same analysis comes from Wu, Chen and Wang: if borrow errors are reported *lazily* (mark regions invalid at the conflicting action, report only when a later use touches an invalid region), Polonius becomes a forward-only [[Abstract Interpretation]] whose domain tracks region equality with union-find and maps regions to loan sets ([arXiv 2611.06319](https://arxiv.org/html/2611.06319)).

### What Each Checker Accepts

Two examples from the August 2026 announcement show the boundaries ([Rust blog](https://blog.rust-lang.org/2026/08/04/enabling-polonius-alpha-on-nightly/)).

Accepted by the alpha, rejected by NLL:

```rust
fn reborrow(a: &mut u8) -> &mut u8 {
    let b = &mut *a;
    if true { b } else { a }   // in the else arm, b is dead, so the reborrow is not live
}
```

Accepted by legacy Polonius, rejected by both NLL and the alpha:

```rust
struct X { next: Option<Box<X>> }

fn conditional() {
    let mut b = Some(Box::new(X { next: None }));
    let mut p = &mut b;
    while let Some(now) = p {
        if true {
            p = &mut now.next;   // conditional reborrow around a loop
        }
    }
}
```

| Program | Old AST | NLL | Polonius alpha | Datalog Polonius |
|---|---|---|---|---|
| Problem cases 1, 2, 4 | ✗ | ✓ | ✓ | ✓ |
| Problem case 3, `reborrow` | ✗ | ✗ | ✓ | ✓ |
| Filtering lending iterator (rust#92985) | ✗ | ✗ | ✓ | ✓ |
| Conditional linked-list reborrow in a loop | ✗ | ✗ | ✗ | ✓ |

The blog adds that the alpha is not a strict subset of legacy Polonius either ("it's not really a full subset"), so the table is the common cases, not a complete ordering. The roadmap files the linked-list case under "Full Polonius (Future)" ([Borrow Checker Within](https://goals.rust-lang.org/2026/roadmap-borrow-checker-within.html)).

### Two-Phase Borrows

One more refinement every Rust borrow checker carries: in `v.push(v.len())`, the `&mut v` for `push` is created before `v.len()` runs. A naive checker would reject the shared borrow inside the arguments. Two-phase borrows split the mutable borrow into a **reservation** (where the temporary is assigned) and an **activation** (the call); "between the reservation and the activation point, the two-phase borrow acts as a shared borrow", and the compiler uses MIR dominators to decide which phase a point is in ([rustc dev guide](https://rustc-dev-guide.rust-lang.org/borrow-check/two-phase-borrows.html)). Only implicit borrows qualify: method autoref, mutable reborrows in arguments, and overloaded compound assignment. Explicit `&mut` never does.

## ***Where It Is Now***
---
*As of 28 November 2026: the alpha is the nightly default and stabilization is the stated goal for this year but had not been announced; the formal model is behind; and the loan/origin vocabulary has spread to C++ and Mojo.*

| Item | State, November 2026 | Source |
|---|---|---|
| **rustc nightly** | Polonius alpha default since 4 August 2026; opt out with `-Zpolonius=off`; three modes exist: `off`, `legacy` (Datalog) and `next` (the alpha) | [Rust blog](https://blog.rust-lang.org/2026/08/04/enabling-polonius-alpha-on-nightly/); [rustc docs](https://doc.rust-lang.org/beta/nightly-rustc/rustc_session/config/enum.Polonius.html) |
| **Stabilization** | Target "prior to the end of the year"; after that the team plans no further feature work for now. InfoWorld (18 Nov) still described it as nightly-only and "far from production-ready". No stabilization PR or FCP found | [Rust blog](https://blog.rust-lang.org/2026/08/04/enabling-polonius-alpha-on-nightly/); [InfoWorld](https://www.infoworld.com/article/4240528/four-major-changes-coming-to-rust.html) |
| **Performance** | "strictly equal or more work compared to NLL". July update: average +1.4% on the 20,000 most popular crates, 75% under 2%, worst outliers 2.5x on huge functions; the August post saw 2-3x at worst outside the top 10,000. The goal accepts 10-20% | [goal issue #118](https://github.com/rust-lang/goals/issues/118); [Rust blog](https://blog.rust-lang.org/2026/08/04/enabling-polonius-alpha-on-nightly/); [2026 goal](https://goals.rust-lang.org/2026/polonius.html) |
| **Soundness** | One known issue, "related to dead regions outlived by opaque types"; a fix (rust#156027) was under review in July; CI runs the alpha on every PR | [2026 goal](https://goals.rust-lang.org/2026/polonius.html); [goal issue #118](https://github.com/rust-lang/goals/issues/118) |
| **a-mir-formality** | Goal: "Build a formal model and specification of the borrow checking analysis in a-mir-formality" as an oracle for rustc, upstreamed into the Rust reference. As of July, test harness and feature flags done, but "changing the existing rules to independently model the handful of versions of borrowck we need hasn't started yet" | [2026 goal](https://goals.rust-lang.org/2026/polonius.html); [a-mir-formality goal](https://goals.rust-lang.org/2026/a-mir-formality.html); [goal issue #118](https://github.com/rust-lang/goals/issues/118) |
| **Verified Polonius** | Polonius formalized on a core MIR subset (references, `Box`, structs, enums, calls; no traits, closures or raw pointers) in Rocq on CompCert's abstract-interpretation framework, with soundness against a borrow-aware semantics; proofs "generated by an agentic AI under human guidance" from about 100 pages of paper proofs | [arXiv 2611.06319](https://arxiv.org/html/2611.06319) |
| **Next on the roadmap** | [[View Types and Place-Based Lifetimes|View types]] experiment in 2026 (borrow some fields while using others); future: full Polonius, place-based lifetimes such as `'self.text`, internal (self-) references | [Borrow Checker Within](https://goals.rust-lang.org/2026/roadmap-borrow-checker-within.html) |
| **Clang** | `-Wlifetime-safety` (Clang 23): an intraprocedural dangling-pointer analysis "inspired by Polonius", without Rust's exclusivity rule; `-Wlifetime-safety-permissive` recommended for adoption | [Clang docs](https://clang.llvm.org/docs/LifetimeSafety.html) |
| **Mojo** | Calls its compile-time reference provenance an *origin*; the lifetime checker uses dataflow to end lifetimes and insert destructor calls, and origin unions extend every member's lifetime | [Mojo manual](https://mojolang.org/docs/manual/values/lifetimes/) |

The direction is clear even without a stable release: the checker is becoming more precise in small, separately shippable layers, and each layer is meant to get a formal model alongside it rather than after it. That pairing of a production analysis with a mechanized reference is the same move [[Verified Compilers]] and [[Translation Validation]] made for code generation.

## ***Trade-offs & Open Problems***
---
*Precision costs compile time, every precision step changes which programs are legal (so it can never be taken back), and the precise rules are still not fully written down anywhere normative.*

- **Precision vs compile time.** NLL is cheap because it solves one region value per variable; the alpha adds per-point reachability and "currently does strictly equal or more work". The team accepts 10-20% and has seen 2.5x on huge functions ([2026 goal](https://goals.rust-lang.org/2026/polonius.html); [goal issue #118](https://github.com/rust-lang/goals/issues/118)). Full Polonius would cost more.
- **Accepting more is forever.** Once a program compiles on stable, rejecting it later is a breaking change. That is why the alpha is deliberately a "narrower subset" of what legacy Polonius accepts ([2026 goal](https://goals.rust-lang.org/2026/polonius.html)), and why soundness issues in edge cases like opaque types block stabilization.
- **Approximate liveness.** The alpha's traversal is "an approximation of liveness", with a FIXME about its soundness argument in the source ([rustc source](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_borrowck/polonius/mod.rs.html)). A formal model is supposed to settle this, but that work had not started on the rules themselves as of July 2026.
- **Errors are harder to explain.** A loan-set checker can say *which loan* is live, but the reason is now a path through a graph of (origin, point) nodes rather than a single span. NLL's three-point "borrow, invalidation, later use" narrative ([RFC 2094](https://rust-lang.github.io/rfcs/2094-nll.html)) has to be reconstructed from that path.
- **Intraprocedural only.** All of this is per function; signatures summarize the rest. Problem case 3 is fundamentally about how a signature's `'r` constrains the body, and place-based lifetimes and view types are attempts to let signatures say more precise things (see [[View Types and Place-Based Lifetimes]]) ([Borrow Checker Within](https://goals.rust-lang.org/2026/roadmap-borrow-checker-within.html)).
- **Flow-sensitivity vs scope-based systems.** Scala's capture checking and separation checking reason about scopes, not points (see [[Capture Checking and Capabilities]]); OxCaml's `local` mode and Swift's `~Escapable` are also scope-shaped (see [[Region-Based Memory Management]]). They are simpler to explain and check, and they reject exactly the kinds of conditional-return programs Polonius was built to accept.
- **The unsafe side is separate.** The borrow checker only covers safe code. What `unsafe` code may do with references is Stacked Borrows or Tree Borrows territory and is still not normative (see [[Pointer and Alias Analysis]] and [[Memory Models and Pointer Provenance]]).

## ***Resources***
---
*Read RFC 2094 for the problem cases and the NLL model, Matsakis's 2018 post and the Polonius book for loans and origins, then the August 2026 announcement and the 2026 goal for where it stands.*

- [RFC 2094: Non-lexical lifetimes](https://rust-lang.github.io/rfcs/2094-nll.html): the four problem cases, lifetimes as point sets, loans-in-scope dataflow.
- [rustc dev guide: MIR borrow check](https://rustc-dev-guide.rust-lang.org/borrow-check.html), [region inference](https://rustc-dev-guide.rust-lang.org/borrow-check/region-inference.html) and [two-phase borrows](https://rustc-dev-guide.rust-lang.org/borrow-check/two-phase-borrows.html).
- [An alias-based formulation of the borrow checker](https://smallcultfollowing.com/babysteps/blog/2018/04/27/an-alias-based-formulation-of-the-borrow-checker/): Niko Matsakis, 27 April 2018, the original Polonius idea.
- [The Polonius book](https://rust-lang.github.io/polonius/print.html), its [input relations](https://rust-lang.github.io/polonius/rules/relations.html), [loan rules](https://rust-lang.github.io/polonius/rules/loans.html) and [reading list](https://rust-lang.github.io/polonius/see_also.html) (incl. Matsakis's Rust Belt Rust 2019 talk).
- [Polonius update](https://blog.rust-lang.org/inside-rust/2023/10/06/polonius-update/): Inside Rust, October 2023, the new formulation inside NLL.
- [Enabling the next iteration of the borrow checker on nightly](https://blog.rust-lang.org/2026/08/04/enabling-polonius-alpha-on-nightly/): Rust blog, 4 August 2026.
- [2026 Polonius goal](https://goals.rust-lang.org/2026/polonius.html), [2025h1 goal](https://goals.rust-lang.org/2025h1/Polonius.html), [tracking issue #118](https://github.com/rust-lang/goals/issues/118) and [The Borrow Checker Within roadmap](https://goals.rust-lang.org/2026/roadmap-borrow-checker-within.html).
- [a-mir-formality 2026 goal](https://goals.rust-lang.org/2026/a-mir-formality.html): the formal model of Rust's type system that borrow checking is being added to.
- [rustc_borrowck/polonius source](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_borrowck/polonius/mod.rs.html): the localized constraint graph, documented in code.
- [rust#92985](https://github.com/rust-lang/rust/issues/92985): the filtering lending iterator that needs Polonius.
- [Oxide: The Essence of Rust](https://arxiv.org/abs/1903.00982): Weiss, Gierczak, Patterson, Ahmed; lifetimes as approximate provenances.
- [Verified Implementation of the Next-gen Borrow Checking Algorithm for Rust via Abstract Interpretation](https://arxiv.org/html/2611.06319): Wu, Chen, Wang, November 2026.
- [Clang Lifetime Safety](https://clang.llvm.org/docs/LifetimeSafety.html): the Polonius-inspired C++ analysis.

## ***Related Notes***
---
*Borrow checking is dataflow analysis plus constraint solving over a mid-level IR, and its regions are the check-only descendants of region-based memory management.*

- [[Region-Based Memory Management]] — Where Rust's "regions" come from, and why Rust's regions free nothing.
- [[Dataflow Analysis]] — Liveness and loans-in-scope are classic gen/kill problems; Clang lifetime safety and rustc's dataflow framework.
- [[Type Systems and Inference]] — Region inference is constraint solving; the next-gen trait solver ships alongside Polonius.
- [[Capture Checking and Capabilities]] — Scala's scope-based alternative: capture sets and separation checking.
- [[Effect Types]] — Region effects in Tofte-Talpin, the type-theoretic ancestor of lifetime checking.
- [[Pointer and Alias Analysis]] — Borrow checking guarantees what LLVM's `noalias` assumes; Stacked and Tree Borrows for unsafe code.
- [[Memory Models and Pointer Provenance]] — Provenance at run time, which origins approximate at compile time.
- [[Escape Analysis]] — The other static argument that a reference cannot outlive its target.
- [[Abstract Interpretation]] — The 2026 verified Polonius recasts it as a forward abstract interpreter.
- [[Intermediate Representations]] — Why rustc borrow-checks MIR rather than the AST or LLVM IR.
- [[Compiler Pipeline]] — Where borrow checking sits in rustc's AST → HIR → THIR → MIR flow.
- [[Verified Compilers]] — Mechanized semantics as an oracle for a production pass.
- [[Linear and Uniqueness Types]] — Ownership and uniqueness, the half of Rust's discipline this note takes as given.
- [[Incremental Datalog and Differential Dataflow]] — The engine family Polonius was first written on, and how it maintains Datalog results after an edit.
- [[View Types and Place-Based Lifetimes]] — The next steps on the same roadmap: field sets and places in signatures, and internal references.
- [[Mechanized Language Specifications]] — a-mir-formality, MiniRust and the 2026 executable Rust spec, where the formal borrow-checker model is meant to live.
- [[Typestate and Session Types]] — Moves as state transitions: the Rust typestate pattern relies on the move checker, and revocable capabilities call stealing the flow-sensitive version of borrowing.
