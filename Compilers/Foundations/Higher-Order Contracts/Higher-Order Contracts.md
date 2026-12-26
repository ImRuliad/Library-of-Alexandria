---
tags:
  - compilers
  - foundations
  - contracts
  - blame
  - racket
  - runtime-checking
  - gradual-typing
  - proxies
status: complete
sources:
  - https://users.cs.northwestern.edu/~robby/pubs/papers/ho-contracts-techreport.pdf
  - https://users.cs.northwestern.edu/~robby/pubs/papers/behavioral-software-contracts.pdf
  - https://www.eiffel.org/doc/solutions/Design_by_Contract_and_Assertions
  - https://users.cs.northwestern.edu/~robby/pubs/papers/popl2011-dfff.pdf
  - https://docs.racket-lang.org/guide/contracts.html
  - https://docs.racket-lang.org/guide/contract-boundaries.html
  - https://docs.racket-lang.org/guide/contract-func.html
  - https://docs.racket-lang.org/guide/contracts-first.html
  - https://docs.racket-lang.org/reference/chaperones.html
  - https://users.cs.utah.edu/plt/publications/oopsla12-stff.pdf
  - https://users.cs.northwestern.edu/~stamourv/papers/collapsible-contracts.pdf
  - https://users.cs.northwestern.edu/~robby/publications/papers/oopsla2025-ydf.pdf
  - https://cs.pomona.edu/~michael/papers/popl2010_contracts.pdf
  - https://arxiv.org/abs/1410.2813
  - https://users.cs.northwestern.edu/~chrdimo/pubs/oopsla13-dff.pdf
  - https://cormacflanagan.com/papers/icfp11.pdf
  - https://ccs.neu.edu/~camoy/pub/trace-contract.pdf
  - https://www2.ccs.neu.edu/racket/pubs/ecoop2025-mjf.pdf
  - https://www2.ccs.neu.edu/racket/pubs/dissertation-moy.pdf
  - https://arxiv.org/abs/1307.6239
  - https://arxiv.org/abs/2007.12630
  - https://popl21.sigplan.org/details/POPL-2021-research-papers/53/Corpse-Reviver-Sound-and-Efficient-Gradual-Typing-via-Contract-Verification
  - https://users.cs.northwestern.edu/~chrdimo/pubs/icfp21-lgfd.pdf
  - https://clojure.org/guides/spec
  - https://clojure.github.io/spec.alpha/clojure.spec.alpha-api.html
  - https://beartype.readthedocs.io/en/stable/faq/
  - https://typeguard.readthedocs.io/en/stable/features.html
  - https://open-std.org/JTC1/SC22/WG21/docs/papers/2026/p3911r2.html
  - https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4043r0
  - https://herbsutter.com/2026/11/21/c26-is-done-again-trip-report-november-2026-iso-c-standards-meeting-buzios-brazil/
  - https://gcc.gnu.org/gcc-16/changes.html
  - https://blog.racket-lang.org/2026/08/racket-v9-3.html
  - https://docs.racket-lang.org/option-contract/index.html
created: 2026-12-19
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Flat Contracts and Function Contracts|Flat Contracts and Function Contracts]]
    - [[#Delay the Check: The Wrapper|Delay the Check: The Wrapper]]
    - [[#Blame and the Even-Odd Rule|Blame and the Even-Odd Rule]]
    - [[#Worked Example: Who Broke apply-twice?|Worked Example: Who Broke apply-twice?]]
    - [[#Dependent Contracts: Lax, Picky, Indy|Dependent Contracts: Lax, Picky, Indy]]
    - [[#Contracts and Types: Latent vs Manifest|Contracts and Types: Latent vs Manifest]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Racket: Boundaries, Combinators and Messages|Racket: Boundaries, Combinators and Messages]]
    - [[#Chaperones and Impersonators|Chaperones and Impersonators]]
    - [[#The Wrapper Pile-Up and Collapsible Contracts|The Wrapper Pile-Up and Collapsible Contracts]]
    - [[#Option Contracts: Letting the Client Decide|Option Contracts: Letting the Client Decide]]
    - [[#Beyond One Call: Temporal and Trace Contracts|Beyond One Call: Temporal and Trace Contracts]]
    - [[#Removing Contracts Statically|Removing Contracts Statically]]
    - [[#Clojure spec|Clojure spec]]
    - [[#Python Runtime Type Checkers|Python Runtime Type Checkers]]
    - [[#C++26 Contracts: The First-Order Mainstream|C++26 Contracts: The First-Order Mainstream]]
    - [[#Comparison|Comparison]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A contract is a run-time promise at an interface: "give me a positive integer and I'll give you back a sorted list". First-order promises are easy to check on the spot. Promises about functions and mutable objects can't be checked on the spot, so higher-order contracts wrap the value in a proxy that checks later and, when something fails, names the party that broke the promise.*

- **The core trick.** You can't decide whether a function "maps integers to integers" by looking at it. Findler and Felleisen's answer was to "postpone contract enforcement until some function receives a first-order value as an argument or produces a first-order value as a result" ([Contracts for Higher-Order Functions, ICFP 2002](https://users.cs.northwestern.edu/~robby/pubs/papers/ho-contracts-techreport.pdf)). A function contract returns a **wrapper** that checks each argument and result as calls happen.
- **Blame.** Every check carries two labels, the party that supplied the value and the party that received it. Argument checks swap the labels, so blame follows an **even-odd rule**: count how many arrows a check sits to the left of; even means the function's author is at fault, odd means its caller is. Getting blame right for dependent contracts took another decade: the *indy* semantics treats the contract itself as a third party that can be blamed ([Dimoulas, Findler, Flanagan & Felleisen, POPL 2011](https://users.cs.northwestern.edu/~robby/pubs/papers/popl2011-dfff.pdf)).
- **The runtime support.** Racket implements contracts as a library on two proxy primitives: **chaperones**, which may only check or re-wrap, and **impersonators**, which may substitute values but can't touch immutable data ([Strickland, Tobin-Hochstadt, Findler & Flatt, OOPSLA 2012](https://users.cs.utah.edu/plt/publications/oopsla12-stff.pdf)).
- **The cost.** Wrappers cost a factor of 5 to 10 per proxied call, and values that cross boundaries repeatedly pile up wrappers. **Collapsible contracts** merge them into a bounded tree, making one benchmark about 275x faster in its best configuration ([Feltey et al., OOPSLA 2018](https://users.cs.northwestern.edu/~stamourv/papers/collapsible-contracts.pdf)); static verification can delete most checks outright ([Corpse Reviver, POPL 2021](https://arxiv.org/abs/2007.12630)).
- **In December 2026.** Higher-order contracts are the enforcement layer of sound [[Gradual Typing]] in Typed Racket and an active research area (trace contracts, effect-handler contracts, mechanized space-efficiency proofs). Outside Racket, Clojure spec checks function arguments in development, Python checkers check annotations at run time with very different completeness, and C++26 keeps first-order `pre`/`post` contracts after a failed ISO ballot and a November 2026 re-vote.

---

## ***The Problem***

---

*Interfaces carry promises that types don't express: "non-empty", "sorted", "called at most once", "returns a value within 0.01 of the true square root". Checking them at run time is easy for numbers and hard for functions, because a function's behavior only shows up later, somewhere else, possibly in someone else's code.*

Design by contract, as Eiffel teaches it, puts a precondition (`require`), a postcondition (`ensure`) and a class invariant on each routine, and assigns fault mechanically: a broken precondition means "the bug is in the client", a broken postcondition means "the fault lies with the supplier" ([Eiffel documentation](https://www.eiffel.org/doc/solutions/Design_by_Contract_and_Assertions)). That works because every condition is a predicate on values available at the call or the return.

Higher-order and stateful values break the model:

| Value | Can you check it on entry? | Why not |
|---|---|---|
| An integer | Yes | `positive?` either holds or it doesn't. |
| A list of integers | Yes, in O(n) | Each element is first-order. |
| A function `int -> int` | No | Deciding what a function returns for all inputs is undecidable; Findler and Felleisen put it plainly: "there is no algorithm to statically determine whether proc matches its contract" ([ICFP 2002](https://users.cs.northwestern.edu/~robby/pubs/papers/ho-contracts-techreport.pdf)). |
| A callback stored for later | No | It may be called after the function that received it has returned. |
| A mutable vector | Only right now | Someone can write a string into it a second later. |

So a higher-order contract system has to answer three questions:

1. **When** is a promise about a function checked, if not at the boundary?
2. **Who** is at fault when a check fails far from where the value crossed the boundary? A wrong answer sends the programmer to debug the wrong module.
3. **What does it cost** to keep checking, in time per call and in space for the proxies?

---

## ***Foundations***

---

*The whole theory rests on one move (wrap functions instead of checking them) and one bookkeeping rule (swap the blame labels at every argument position). Dependent contracts, the link to types, and every later system are refinements of those two.*

### Flat Contracts and Function Contracts

Findler and Felleisen's calculus λCON has two kinds of contract ([ICFP 2002](https://users.cs.northwestern.edu/~robby/pubs/papers/ho-contracts-techreport.pdf)):

- **Flat contracts**: a predicate on a first-order value, checked immediately. Racket writes them as plain predicates (`integer?`, `positive?`) or combinations (`(and/c number? positive?)`).
- **Function contracts** $c_1 \mapsto c_2$: a domain contract and a range contract. Racket writes them `(-> dom ... rng)`, so `(-> integer? integer?)` is "takes an integer, returns an integer".

Function contracts nest: `(-> (-> integer? integer?) integer?)` takes a function as its argument, and `(-> integer? (-> integer? integer?))` returns one ([Racket Guide 7.2](https://docs.racket-lang.org/guide/contract-func.html)).

### Delay the Check: The Wrapper

A contract is attached by a *monitor* $\text{mon}^{p,n}(c, v)$: check value $v$ against $c$, blaming $p$ (the *positive* party, who supplied $v$) or $n$ (the *negative* party, who uses it). The two reduction rules are the whole idea:

$$
\text{mon}^{p,n}(\textit{flat}(P),\, v) \;\longrightarrow\; \begin{cases} v & \text{if } P(v) \\ \textbf{blame } p & \text{otherwise} \end{cases}
$$

$$
\text{mon}^{p,n}(c_1 \mapsto c_2,\, f) \;\longrightarrow\; \lambda x.\; \text{mon}^{p,n}\big(c_2,\; f\;(\text{mon}^{n,p}(c_1, x))\big)
$$

*In words:* a flat contract checks now. A function contract checks nothing now; it returns a new function. When that function is called, the argument is checked against the domain with the labels **swapped** ($n,p$), because the caller supplied it; then the result is checked against the range with the labels as they were, because the function supplied it. Nested arrows nest wrappers, so a function passed as an argument gets wrapped when it arrives and its own arguments get checked whenever anyone calls it.

### Blame and the Even-Odd Rule

Because each argument position swaps the labels, the party blamed for a check depends on how many arrows the check sits to the left of. Findler and Felleisen state it as an even-odd rule: for an even count "the function itself is responsible for establishing the contract"; for an odd count the caller is ([ICFP 2002](https://users.cs.northwestern.edu/~robby/pubs/papers/ho-contracts-techreport.pdf)). This is the same polarity that makes function types contravariant in their argument (see [[Subtype Checking]]).

| Check in `(-> (-> integer? integer?) integer? integer?)` | Arrows to its left | Blamed if it fails |
|---|---|---|
| outer result `integer?` | 0 | server (the function's author) |
| second argument `integer?` | 1 | client (the caller) |
| first argument is a procedure | 1 | client |
| result of the passed-in function | 1 | client (it wrote that function) |
| argument to the passed-in function | 2 | server (it called that function) |

### Worked Example: Who Broke apply-twice?

A server exports `apply-twice` with a higher-order contract; the client passes in a function.

```racket
#lang racket
(module server racket
  (provide (contract-out
            [apply-twice (-> (-> integer? integer?) integer? integer?)]))
  (define (apply-twice f x) (f (f x))))

(module+ main
  (require (submod ".." server))
  (apply-twice (λ (n) (* n 2)) 5)             ; => 20
  (apply-twice (λ (n) (number->string n)) 5)) ; f returns a string
```

On the second call, `f` returns `"5"`. That check is the range of the inner arrow, one arrow deep, so the **client** is blamed: it supplied a function that broke its promise. Now change the server to `(define (apply-twice f x) (f (number->string x)))` and call it with the good `f`: the check that fails is the domain of the inner arrow, two arrows deep, so the **server** is blamed, even though the error happens inside a lambda the client wrote. The client's code never ran wrongly; the server fed it a string.

```mermaid
sequenceDiagram
    participant C as client
    participant W as wrapper (apply-twice)
    participant S as server code
    participant F as wrapper (f)
    C->>W: apply-twice(f, 5)
    W->>W: check 5 : integer? (blame client)
    W->>W: wrap f with (-> integer? integer?), labels swapped
    W->>S: apply-twice(f', 5)
    S->>F: f'("5")
    F->>F: check "5" : integer? (blame server)
    F-->>C: contract violation, blaming server
```

These blame assignments were checked by running a small Python model of the two monitor rules above (not Racket itself; no Racket install was possible for this note): the good call returns 20, the bad client gets "blaming client: expected integer?, given '5'", and the bad server gets "blaming server". Racket's real message has six parts: the function and "contract violation", "expected:", "given:", "in:" (where in the contract), "contract from:" (the module that attached it) and "blaming:" with "(assuming the contract is correct)" ([Racket Guide 7.2.7](https://docs.racket-lang.org/guide/contract-func.html)).

### Dependent Contracts: Lax, Picky, Indy

A dependent contract lets the range mention the argument. Findler and Felleisen's example demands that `sqrt`'s result squared is within 0.01 of its argument ([ICFP 2002](https://users.cs.northwestern.edu/~robby/pubs/papers/ho-contracts-techreport.pdf)). The question is what happens when the range contract itself uses the argument in a way its domain contract forbids, for example calling an argument function with a bad value while computing the postcondition. Three answers exist ([Dimoulas et al., POPL 2011](https://users.cs.northwestern.edu/~robby/pubs/papers/popl2011-dfff.pdf)):

| Semantics | Origin | Inside the dependent check, the argument is... | On misuse |
|---|---|---|---|
| **Lax** | Findler & Felleisen | used unmonitored ("contracts as trusted code") | nothing is caught |
| **Picky** | Blume & McAllester | re-wrapped with the original labels | blames the server or client, possibly "the wrong party" |
| **Indy** | Dimoulas et al. 2011 | re-wrapped with the *contract* as the negative party | blames the contract |

The correctness criterion is that "a contract system should only blame a party if the party controls the flow or return of values" into the failed check. Lax and indy meet it; picky does not. Racket gained the indy combinator `->i` alongside the older lax `->d` ([POPL 2011](https://users.cs.northwestern.edu/~robby/pubs/papers/popl2011-dfff.pdf)). The Racket Guide's own dependent examples, such as its `argmax` walkthrough, use `->i` ([Racket Guide 7.4](https://docs.racket-lang.org/guide/contracts-first.html)).

### Contracts and Types: Latent vs Manifest

Greenberg, Pierce and Weirich compared two readings of the same idea ([Contracts Made Manifest, POPL 2010](https://cs.pomona.edu/~michael/papers/popl2010_contracts.pdf)):

- **Latent** contracts are separate from types: purely dynamic checks, as in Findler and Felleisen.
- **Manifest** contracts are refinement types $\{x : T \mid e\}$ with casts between them; "refinement types record the most recent check that has been applied to each value."

Without dependency the two are equivalent: translations each way preserve behavior. With dependency they split along the lax/picky "axis of blame", and in one direction the translations "sometimes yield terms that blame more". Manifest contracts are the dynamic half of [[Dependent and Refinement Types]]; casts with blame are the dynamic half of [[Gradual Typing]], whose blame calculus came out of the same group and proves that well-typed code can't be blamed.

---

## ***How We Got Here***

---

*Assertions and design by contract were first-order for decades. Higher-order contracts appeared in 2002 for Scheme, got correct blame and proxy support in Racket around 2011-2012, became the backbone of sound gradual typing, and then spent the 2010s and 2020s fighting their own cost and widening what they can say.*

```mermaid
timeline
    title Higher-order contracts
    2002 : Findler and Felleisen, Contracts for Higher-Order Functions (ICFP) : Findler's thesis Behavioral Software Contracts (Rice)
    2006 : Typed Scheme migration via contracts at module boundaries
    2010 : Contracts Made Manifest (POPL)
    2011 : Indy blame and ->i (POPL) : Temporal higher-order contracts (ICFP)
    2012 : Chaperones and impersonators in Racket (OOPSLA)
    2013 : Option contracts (OOPSLA)
    2014 : Soft contract verification (ICFP)
    2015 : Space-efficient manifest contracts (POPL)
    2018 : Collapsible contracts (OOPSLA)
    2021 : Corpse Reviver (POPL) : How to Evaluate Blame for Gradual Types (ICFP)
    2023 : Trace contracts (JFP)
    2025 : Domain-specific contract notations (ECOOP) : Contract metatheories in Agda (OOPSLA) : Moy thesis Contracts and Effects
    2026 : C++26 keeps first-order contracts after ballot failure and re-vote
```

- **Before 2002.** Findler's dissertation surveys run-time contract checkers for procedural and object-oriented languages: Rosenblum's case "for the use of assertions in C" and a list of Eiffel-style checkers for Java (iContract, jContractor, HandShake and others). It argues those tools "mis-assign, delay, or even miss" blame once behavioral subtyping enters, and that static verification of rich contracts is "intractably difficult", so it pursues run-time enforcement with a soundness theorem ([Behavioral Software Contracts, Rice 2002](https://users.cs.northwestern.edu/~robby/pubs/papers/behavioral-software-contracts.pdf)).
- **2002: higher-order.** The ICFP paper's examples come from DrScheme's own code: `add-panel` for preferences, `register-callback`, mixin contracts ([tech report](https://users.cs.northwestern.edu/~robby/pubs/papers/ho-contracts-techreport.pdf)).
- **2006 onward: types as contracts.** Tobin-Hochstadt and Felleisen's typed/untyped migration turned types at a module boundary into contracts with blame; that line became Typed Racket (history in [[Gradual Typing]]).
- **2011-2012: getting blame and the runtime right.** Indy fixed dependent blame ([POPL 2011](https://users.cs.northwestern.edu/~robby/pubs/papers/popl2011-dfff.pdf)); chaperones and impersonators gave contracts on mutable data and objects a principled runtime ([OOPSLA 2012](https://users.cs.utah.edu/plt/publications/oopsla12-stff.pdf)).
- **2016 onward: cost.** Once Typed Racket's boundary costs were measured, contract overhead became the central problem of sound gradual typing, which drove collapsible contracts and contract verification.
- **2020s: expressiveness.** Trace contracts, domain-specific notations and effect-handler contracts extend contracts from "one call" to "a sequence of calls" and to effects ([Moy, Contracts and Effects, Northeastern, Dec 2025](https://www2.ccs.neu.edu/racket/pubs/dissertation-moy.pdf)).

---

## ***How It Works***

---

*Racket is the reference implementation: contracts are an ordinary library built on proxy primitives in the runtime. The other systems below are useful mostly as contrasts: what they check, what they skip, and who gets blamed.*

### Racket: Boundaries, Combinators and Messages

A contract sits on a **boundary** between two parties ([Racket Guide 7.1](https://docs.racket-lang.org/guide/contract-boundaries.html)):

- **Module boundary.** `(provide (contract-out [amount positive?]))` puts the contract between a module and every client. A violation blames the module that broke its promise.
- **Nested boundary.** `(define/contract amount (and/c number? positive?) 150)` makes the definition one party and the rest of its module the other. The Guide warns this can have performance effects and assign blame in surprising ways.

The combinator family covers the shapes real interfaces have: `->` for plain functions, optional, rest and keyword arguments, `case-lambda`, `->i` for dependencies, structure contracts, `#:exists` abstract contracts, and parametric contracts (the Guide's "parametric (simple) stack" example) ([Racket Guide 7](https://docs.racket-lang.org/guide/contracts.html)). Its "thorough example" refines a contract for `argmax` from `(-> (-> any/c real?) (and/c pair? list?) any/c)` to an `->i` contract that checks the result really maximizes `f`, then to one that checks `f` isn't called more than necessary ([Racket Guide 7.4](https://docs.racket-lang.org/guide/contracts-first.html)). A contract with no name prints `???` in messages, which is why the Guide recommends `flat-named-contract` ([Racket Guide 7.2.6](https://docs.racket-lang.org/guide/contract-func.html)).

### Chaperones and Impersonators

A function wrapper is easy: return a new lambda. A vector, a structure, a hash table or an object is harder, because code all over the program holds the same reference and reads or writes it directly. Racket solves this with two runtime proxy kinds ([Strickland, Tobin-Hochstadt, Findler & Flatt, OOPSLA 2012](https://users.cs.utah.edu/plt/publications/oopsla12-stff.pdf); [Racket Reference 14.5](https://docs.racket-lang.org/reference/chaperones.html)):

| | Chaperone | Impersonator |
|---|---|---|
| What it may do on an intercepted operation | raise an error, or return the original value (possibly chaperoned) | return any value at all |
| Applies to | procedures, structures, vectors, boxes, hash tables, channels, prompt tags, including immutable ones | the same kinds, but "cannot be applied to an immutable value or refine the access to an immutable field" |
| `eq?` to the original | no | no |
| `equal?` to the original | yes | yes |
| Predicate | `chaperone-of?` | `impersonator-of?` (implied by `chaperone-of?`) |

Operations intercepted include procedure application (arguments and results), `vector-ref`/`vector-set!`, structure accessors and mutators, and hash lookup, update, removal and key enumeration. The `->` combinator builds a chaperone when its parts are chaperone contracts and an impersonator otherwise. The paper's formal model proves a **chaperone erasure** theorem: for programs whose chaperones don't mutate the program's data, removing all chaperones doesn't change the result. That is the "reasonable interposition" guarantee: a chaperoned value behaves like the original or raises an error, so compilers and programmers can keep reasoning about immutability ([OOPSLA 2012](https://users.cs.utah.edu/plt/publications/oopsla12-stff.pdf)).

Costs from the 2012 paper:

| Measurement | Direct | Proxied |
|---|---|---|
| 10 million procedure calls | 29 ms (123 ms indirect) | about 920 ms; 1,642 to 1,676 ms with results interposed |
| Bubble sort, vector access | 1,317 ms | 6,358 ms |
| Structure access | 902 ms | 5,835 ms |

So a proxied call costs a factor of 5 to 10, but in realistic programs the proxy machinery itself was at most 4% of run time; most overhead came from running the contract checks (8% to 96% depending on the program). Programs that don't use proxies pay almost nothing. Because each proxy changes an object's layout as seen by the runtime, a [[JIT Compilation|JIT]] can treat proxy chains like object shapes: Pycket does exactly that with [[Hidden Classes and Elements Kinds|hidden classes]] (details in [[Gradual Typing]]).

### The Wrapper Pile-Up and Collapsible Contracts

Each boundary crossing adds a wrapper, and nothing removes one. A value that bounces between typed and untyped code gathers a stack of them, and every access runs every check. Feltey, Greenman, Scholliers, Findler and St-Amour show this changes asymptotic complexity ([Collapsible Contracts, OOPSLA 2018](https://users.cs.northwestern.edu/~stamourv/papers/collapsible-contracts.pdf)):

- In a quicksort over 2D points, each `swap!` re-wraps the inner vectors. One small run made 6 calls to the comparison but 168 calls to `integer?`; on 1,000 random points the inner vectors averaged 21 wrappers and `integer?` ran about 134 million times.
- In a bubble-sort example adapted from Takikawa et al., the wrapper count roughly triples per loop iteration.

The Python model used for the worked example shows the basic effect: a one-argument function re-exported through 10 boundaries carries 10 wrappers, and one call runs 20 flat checks instead of 2.

Simply deleting duplicate wrappers is unsound, because which wrapper fails decides who is blamed. Collapsible contracts instead keep one **contract tree** per value (interior nodes for vector get/set positions, leaves for flat contracts) and **merge** each new contract into it, dropping a leaf only when a stronger one already present implies it (checked conservatively by `contract-stronger?`), in an order that keeps blame following the flow of values. In practice values keep ordinary wrappers until they have 10, then switch to merging, and merge results are cached with weak references. Racket needed a new "unsafe chaperone" primitive to allow it.

Results on 20 gradual typing benchmarks (6,851 typed/untyped configurations, Racket 6.12 fork):

| Effect | Numbers |
|---|---|
| Big wins | Fsm about 275x faster and Zombie about 35x faster in their best configurations; half of Fsm's configurations were over 580x slower than untyped before, all under 4x after |
| Distribution | about 45% of configurations change by under 2%, 45% speed up by at least 2%, 10% slow down by at least 2% |
| Worst regression | 14% (Tetris); only 3 configurations slow down by more than 10% |
| Still pathological | Dungeon, Forth, Fsmoo stay above 100x, because classes and objects still pile up wrappers |

The authors are explicit that "collapsible contracts do not solve all of the performance problems of sound gradual typing." The same merge idea appears as space-efficient **coercions** for gradual types (Herman, Tomb and Flanagan; Siek, Thiemann and Wadler; the Grift compiler) and for manifest contracts, where Greenberg's coercion calculus has "galactically bounded, sound space consumption" and is observationally equivalent to the naive semantics ([Space-Efficient Manifest Contracts, POPL 2015](https://arxiv.org/abs/1410.2813)). In 2025 You, Dimoulas and Findler mechanized in Agda that space-efficient contracts signal the same errors as Findler-Felleisen contracts, bound contract size (exponential in the height of the program's contracts, linear in the number of distinct flat contracts) and "do not introduce asymptotic slowdowns" ([Contract System Metatheories à la Carte, OOPSLA 2025](https://users.cs.northwestern.edu/~robby/publications/papers/oopsla2025-ydf.pdf)).

### Option Contracts: Letting the Client Decide

Some contracts are too expensive to keep on: checking that a vector is sorted on every call to binary search turns O(log n) into O(n). Developers then disable contracts in production or replace them with spot checks, and lose blame information exactly when a deployed program fails. Option contracts let the **server** mark a contract as optional and the **client** choose ([Dimoulas, Findler & Felleisen, OOPSLA 2013](https://users.cs.northwestern.edu/~chrdimo/pubs/oopsla13-dff.pdf)):

- `exercise-option` turns the full contract on, with normal blame on the server.
- `waive-option` drops the wrapper.
- `transfer/c` passes the value on unchecked and shares responsibility, so a later violation blames every party in the chain.
- `spotchecker/c` substitutes a cheap tester (for instance random checks) that can later be upgraded.

Their formal model proves *complete monitoring*: values can't slip past checks except through tracked transfers. Measured effects: a student board game's contract overhead fell from 62% to about 1% while the critical player/administrator contracts stayed on; DrRacket's lexer interface fell from 21% to about 1% for trusted lexers while untrusted ones still got a checked contract (14%) with blame on the lexer. Racket ships them as the [`option-contract`](https://docs.racket-lang.org/option-contract/index.html) library.

### Beyond One Call: Temporal and Trace Contracts

A function contract talks about one call. Many interface rules talk about sequences: don't use a file after closing it, don't call a callback after the function it was given to has returned, an iterator dies once its map is mutated.

- **Temporal higher-order contracts** model module behavior as traces of call and return events and enforce "any decidable, prefix-closed predicate on traces", with non-interference (contracts never change correct runs) and blame that can land on a module that is neither caller nor callee. A tic-tac-toe game with temporal contracts on untrusted players ran in 255 ms versus 247 ms without ([Disney, Flanagan & McCarthy, ICFP 2011](https://cormacflanagan.com/papers/icfp11.pdf)).
- **Trace contracts** are "a predicate over the sequence of values that flow through function calls and returns": collectors gather intercepted values and a predicate checks or folds them (into an automaton state, say). Examples include requiring a dataflow transfer function to be monotone across calls (see [[Dataflow Analysis]]) and detecting mutation of hash keys after insertion. Fixed overhead, excluding the user's predicates, was about 1% to 17% on nine benchmarks ([Moy & Felleisen, JFP 2023](https://ccs.neu.edu/~camoy/pub/trace-contract.pdf)).
- **Domain-specific contracts** abstract the contract system over notation, so a property can be written in past-time LTL, a regular expression over method names or a quantified event automaton and compiled to trace contracts ([Moy, Jung & Felleisen, ECOOP 2025](https://www2.ccs.neu.edu/racket/pubs/ecoop2025-mjf.pdf)).

These are the dynamic counterpart of protocols that [[Typestate and Session Types]] check statically, and Moy's thesis adds effect-handler contracts as the dynamic counterpart of [[Effect Types]] ([Contracts and Effects, 2025](https://www2.ccs.neu.edu/racket/pubs/dissertation-moy.pdf)).

### Removing Contracts Statically

If an analysis proves a check can never fail, the compiler can drop it, exactly as bounds-check elimination drops array checks.

- **Soft contract verification** runs the untyped program by higher-order symbolic execution, using contracts as the source of symbolic values and remembering what each check established, and proves "complete or partial contract correctness"; verified programs "can't be blamed" ([Nguyen, Tobin-Hochstadt & Van Horn, ICFP 2014](https://arxiv.org/abs/1307.6239)). It is the contract-world cousin of [[Control-Flow Analysis for Higher-Order Programs]] and [[Abstract Interpretation]].
- **Corpse Reviver** applies it to the untyped side of gradually typed programs and deletes boundary checks it proves safe. On a dozen programs with prohibitive overhead (median 3.5x, worst 73.6x), most lose all overhead and the worst case drops to 1.6x ([Moy, Nguyen, Tobin-Hochstadt & Van Horn, POPL 2021](https://arxiv.org/abs/2007.12630)).

### Clojure spec

Clojure spec attaches specs to functions with `s/fdef`: `:args` (usually a regex spec over the argument list), `:ret`, and `:fn` relating arguments to result ([Clojure spec guide](https://clojure.org/guides/spec)). Two tools use them differently:

- **`instrument`** wraps the function and checks only `:args`; `:ret` and `:fn` "are not checked with instrumentation". It is for development and testing: "It is not recommended to use instrumentation in production due to the overhead involved with checking args specs."
- **`check`** does generative testing with test.check: it generates arguments from `:args`, calls the function, and checks `:ret` and `:fn`.

Higher-order specs take a different road from Racket. An `fspec` does not wrap a function and wait; conforming a function to an fspec "validates it using generative testing", calling it on generated inputs `*fspec-iterations*` times, and the conformed value is the function itself ([spec.alpha API](https://clojure.github.io/spec.alpha/clojure.spec.alpha-api.html)). That gives an early, probabilistic check instead of a complete, deferred one, and there is no blame bookkeeping for later misbehavior.

### Python Runtime Type Checkers

Python annotations are erased by the language, and checkers like mypy and Pyright are optional static tools (see [[Gradual Typing]]). Run-time checkers turn annotations back into contracts at function boundaries, and they make opposite trade-offs:

| | typeguard 4.7 | beartype 0.23 |
|---|---|---|
| Containers | checks contents; "every call to that function checks every integer nested in that list" (beartype's description of it) | checks one randomly chosen item per nesting level per call, "O(1) non-amortized worst-case time" |
| Callables | "Argument count is checked but types are not (yet)" | not described in its FAQ |
| Generators | checks yielded, sent and returned values per the annotation | |
| Admitted weakness | not checked: class/instance/global variable assignments, `yield from`, `ParamSpec`, Protocol argument compatibility | "invites false negatives, because this approach only checks a vertical slice of the full container structure each call" |

Sources: [typeguard features](https://typeguard.readthedocs.io/en/stable/features.html), [beartype FAQ](https://beartype.readthedocs.io/en/stable/faq/). Neither wraps a passed-in function to check its later calls, so neither is a higher-order contract system in the Findler-Felleisen sense, and neither tracks blame beyond "this call's argument or return value was wrong".

### C++26 Contracts: The First-Order Mainstream

C++26 adds `pre` and `post` on function declarations and a `contract_assert` statement (P2900). Each assertion is evaluated under one of four semantics: **ignore** (continue), **observe** (call the violation handler, continue), **enforce** (call the handler, then terminate unless it throws) and **quick-enforce** (terminate immediately) ([P3911R2](https://open-std.org/JTC1/SC22/WG21/docs/papers/2026/p3911r2.html)). They are first-order: a precondition is an expression over the arguments, and nothing wraps a function pointer or `std::function` to check its later calls. The standard doesn't name a guilty party, but by convention the split is Eiffel's: a failed `pre` points at the caller, a failed `post` at the callee.

The fight in 2026 was over **who chooses the semantic**. Because the build picks it, a library author couldn't guarantee a check would run, which the Romanian national body's comment RO 2-056 objected to ([P3911R2](https://open-std.org/JTC1/SC22/WG21/docs/papers/2026/p3911r2.html)). One paper counted more than 20 national-body comments on contracts and asked whether to defer them to C++29 ([P4043R0, March 2026](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4043r0)). The first ISO draft ballot failed, with five national bodies disapproving over contracts; at Búzios in November 2026 the committee kept contracts, adopted P4451R2's always-enforced label, written for example `pre<std::contracts::controls::enforced>(x > 0)`, and voted 111 to 9 (8 abstaining) to send C++26 out again ([Sutter, Nov 2026](https://herbsutter.com/2026/11/21/c26-is-done-again-trip-report-november-2026-iso-c-standards-meeting-buzios-brazil/)). GCC 16 lists P2900R14 contracts among its implemented C++26 features ([GCC 16 changes](https://gcc.gnu.org/gcc-16/changes.html)). The full design (violation handler, ABI, implementations) is the subject of the planned note [[C++26 Contracts]]; how library hardening rides on this machinery, and vendor status, are in [[Hardened C++ Standard Libraries]]; why an unchecked precondition is UB the optimizer may exploit is in [[Undefined Behavior and Compiler Semantics]].

### Comparison

| System | Higher-order values | When checked | Blame | Turn-off story |
|---|---|---|---|---|
| Racket contracts | wrapped (chaperones/impersonators) | deferred, at each use | server/client/contract, indy for dependencies | option contracts; contracts stay on by default |
| Typed Racket Deep | types compiled to Racket contracts | deferred | typed side never blamed | Shallow or Optional modes ([[Gradual Typing]]) |
| Clojure spec | `fspec`: generative test on conform | early, sampled | none beyond the failing spec | instrumentation is dev-only |
| typeguard | arity only | at call and return | the call | opt-in per function or module |
| beartype | | at call and return, one sampled path | the call | decorator |
| Eiffel | | at call and return | client (`require`) or supplier (`ensure`, invariant) | EiffelStudio assertion level |
| C++26 | not covered | at call and return | caller (`pre`) or callee (`post`) | build-chosen semantic; `enforced` label forces checking |

---

## ***Where It Is Now***

---

*As of December 2026: Racket's contract system is mature and still evolving in small ways, research has moved from "make contracts correct" to "make them cheap and say more", and the mainstream has adopted the first-order half of the idea.*

- **Racket.** Racket 9.3 (August 2026) changed `prompt-tag/c` to skip `call/cc` checks unless `#:call/cc` is given and gave `impersonate-prompt-tag` an extra argument for checking results of composable continuations ([Racket v9.3](https://blog.racket-lang.org/2026/08/racket-v9-3.html)). The Racket Guide's contracts chapter, current for 9.3, is still the best introduction ([Racket Guide 7](https://docs.racket-lang.org/guide/contracts.html)).
- **Theory.** The 2025 transition-system framework proves blame consistency, complete monitoring, space efficiency and equivalence of space-efficient contracts modularly, mechanized in Agda ([OOPSLA 2025](https://users.cs.northwestern.edu/~robby/publications/papers/oopsla2025-ydf.pdf)).
- **Expressiveness.** Moy's December 2025 dissertation argues that "effectful contracts can be used as a principled foundation to build expressive high-level specification languages", covering effect-handler contracts, parameter, trace and attribute contracts, and a study of teaching trace contracts to first-year students ([Contracts and Effects](https://www2.ccs.neu.edu/racket/pubs/dissertation-moy.pdf)).
- **Does blame help?** An empirical study with a simulated "rational programmer" over 72,192 debugging scenarios found blame-guided debugging succeeded in about 85% to 90% of scenarios against under 80% for stack traces alone, but "blame is not critical in a majority of cases", and blame rarely shortened the search ([Lazarek, Greenman, Felleisen & Dimoulas, ICFP 2021](https://users.cs.northwestern.edu/~chrdimo/pubs/icfp21-lgfd.pdf)).
- **Mainstream.** C++26 keeps `pre`/`post`/`contract_assert` with an always-enforced label after the November 2026 re-vote, heading to a second ISO ballot with no publication date yet ([Sutter, Nov 2026](https://herbsutter.com/2026/11/21/c26-is-done-again-trip-report-november-2026-iso-c-standards-meeting-buzios-brazil/)). In Python, typeguard 4.7 and beartype 0.23 are the current run-time checkers ([typeguard](https://typeguard.readthedocs.io/en/stable/features.html), [beartype](https://beartype.readthedocs.io/en/stable/faq/)).

---

## ***Trade-offs & Open Problems***

---

*Every contract system picks a point on three axes: how much it checks, how much that costs, and how precise the blame is. None of the known points is free.*

- **Completeness vs cost.** Racket checks every use of a wrapped value, beartype samples one path per call, Clojure samples a function's behavior once with generated inputs, C++ checks only first-order conditions. Sampling and early checks are cheap but give false negatives and no blame for later misbehavior.
- **Identity.** Proxies are not `eq?` to the originals, which surprises code that compares by identity; the Racket Guide lists "Contracts and eq?" as its first gotcha ([Racket Guide 7.9](https://docs.racket-lang.org/guide/contracts.html)). Chaperones keep `equal?` and immutability; impersonators trade some guarantees for power.
- **Space and tail calls.** Naive wrapping breaks tail recursion and accumulates wrappers ([Greenberg, POPL 2015](https://arxiv.org/abs/1410.2813); [OOPSLA 2018](https://users.cs.northwestern.edu/~stamourv/papers/collapsible-contracts.pdf)). Collapsing works for functions and vectors; classes and objects remain pathological in Racket's benchmarks.
- **Who is blamed.** Picky contracts can scapegoat; indy fixes that by blaming the contract. Option contracts with transfers blame several parties. Empirically, blame helps less than theory suggests ([ICFP 2021](https://users.cs.northwestern.edu/~chrdimo/pubs/icfp21-lgfd.pdf)).
- **Contracts in production.** Turning contracts off in deployment loses the information you most need when a deployed program fails; turning them on costs time. Option contracts, verification (Corpse Reviver) and C++26's per-assertion `enforced` label are three different answers.
- **Contracts vs types.** Types are checked once, statically, and are free at run time; contracts say more (sortedness, protocols) but cost every time. Manifest contracts and refinement types try to have both: check what can be proved, cast the rest.
- **Who picks the semantic.** C++26's long argument was whether the library author or the build owner decides if a check runs; Racket answers "the server, unless it offers an option", and Clojure answers "whoever calls `instrument`".

---

## ***Resources***

---

*Primary papers first, then documentation for each system.*

**Papers**
- Robert Bruce Findler, Matthias Felleisen, [Contracts for Higher-Order Functions, ICFP 2002 (tech report version)](https://users.cs.northwestern.edu/~robby/pubs/papers/ho-contracts-techreport.pdf).
- Robert Bruce Findler, [Behavioral Software Contracts, PhD thesis, Rice University, 2002](https://users.cs.northwestern.edu/~robby/pubs/papers/behavioral-software-contracts.pdf).
- Christos Dimoulas, Robert Bruce Findler, Cormac Flanagan, Matthias Felleisen, [Correct Blame for Contracts: No More Scapegoating, POPL 2011](https://users.cs.northwestern.edu/~robby/pubs/papers/popl2011-dfff.pdf).
- Michael Greenberg, Benjamin C. Pierce, Stephanie Weirich, [Contracts Made Manifest, POPL 2010](https://cs.pomona.edu/~michael/papers/popl2010_contracts.pdf).
- T. Stephen Strickland, Sam Tobin-Hochstadt, Robert Bruce Findler, Matthew Flatt, [Chaperones and Impersonators: Run-time Support for Reasonable Interposition, OOPSLA 2012](https://users.cs.utah.edu/plt/publications/oopsla12-stff.pdf).
- Christos Dimoulas, Robert Bruce Findler, Matthias Felleisen, [Option Contracts, OOPSLA 2013](https://users.cs.northwestern.edu/~chrdimo/pubs/oopsla13-dff.pdf).
- Tim Disney, Cormac Flanagan, Jay McCarthy, [Temporal Higher-Order Contracts, ICFP 2011](https://cormacflanagan.com/papers/icfp11.pdf).
- Phúc C. Nguyen, Sam Tobin-Hochstadt, David Van Horn, [Soft Contract Verification, ICFP 2014](https://arxiv.org/abs/1307.6239).
- Michael Greenberg, [Space-Efficient Manifest Contracts, POPL 2015](https://arxiv.org/abs/1410.2813).
- Daniel Feltey, Ben Greenman, Christophe Scholliers, Robert Bruce Findler, Vincent St-Amour, [Collapsible Contracts: Fixing a Pathology of Gradual Typing, OOPSLA 2018](https://users.cs.northwestern.edu/~stamourv/papers/collapsible-contracts.pdf).
- Cameron Moy, Phúc C. Nguyen, Sam Tobin-Hochstadt, David Van Horn, [Corpse Reviver: Sound and Efficient Gradual Typing via Contract Verification, POPL 2021](https://arxiv.org/abs/2007.12630) ([POPL page](https://popl21.sigplan.org/details/POPL-2021-research-papers/53/Corpse-Reviver-Sound-and-Efficient-Gradual-Typing-via-Contract-Verification)).
- Lukas Lazarek, Ben Greenman, Matthias Felleisen, Christos Dimoulas, [How to Evaluate Blame for Gradual Types, ICFP 2021](https://users.cs.northwestern.edu/~chrdimo/pubs/icfp21-lgfd.pdf).
- Cameron Moy, Matthias Felleisen, [Trace Contracts, JFP 2023](https://ccs.neu.edu/~camoy/pub/trace-contract.pdf).
- Cameron Moy, Ryan Jung, Matthias Felleisen, [Contract Systems Need Domain-Specific Notations, ECOOP 2025](https://www2.ccs.neu.edu/racket/pubs/ecoop2025-mjf.pdf).
- Shu-Hung You, Christos Dimoulas, Robert Bruce Findler, [Contract System Metatheories à la Carte: A Transition-System View of Contracts, OOPSLA 2025](https://users.cs.northwestern.edu/~robby/publications/papers/oopsla2025-ydf.pdf).
- Cameron Moy, [Contracts and Effects, PhD thesis, Northeastern University, December 2025](https://www2.ccs.neu.edu/racket/pubs/dissertation-moy.pdf).

**Documentation**
- Racket: [Guide, chapter 7 Contracts](https://docs.racket-lang.org/guide/contracts.html); [Contracts and Boundaries](https://docs.racket-lang.org/guide/contract-boundaries.html); [Simple Contracts on Functions](https://docs.racket-lang.org/guide/contract-func.html); [A Thorough Example](https://docs.racket-lang.org/guide/contracts-first.html); [Reference: Impersonators and Chaperones](https://docs.racket-lang.org/reference/chaperones.html); [Racket v9.3 release notes](https://blog.racket-lang.org/2026/08/racket-v9-3.html).
- Eiffel: [Design by Contract and Assertions](https://www.eiffel.org/doc/solutions/Design_by_Contract_and_Assertions).
- Clojure: [spec guide](https://clojure.org/guides/spec); [clojure.spec.alpha API](https://clojure.github.io/spec.alpha/clojure.spec.alpha-api.html).
- Python: [typeguard features](https://typeguard.readthedocs.io/en/stable/features.html); [beartype FAQ](https://beartype.readthedocs.io/en/stable/faq/).
- C++: [P3911R2, Make Contracts Reliably Non-Ignorable](https://open-std.org/JTC1/SC22/WG21/docs/papers/2026/p3911r2.html); [P4043R0, Are C++ Contracts Ready to Ship in C++26?](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2026/p4043r0); [Herb Sutter, Búzios trip report, Nov 2026](https://herbsutter.com/2026/11/21/c26-is-done-again-trip-report-november-2026-iso-c-standards-meeting-buzios-brazil/); [GCC 16 changes](https://gcc.gnu.org/gcc-16/changes.html).

---

## ***Related Notes***

---

*Where higher-order contracts connect to the rest of the vault.*

- [[Gradual Typing]]: types at typed/untyped boundaries compiled to contracts; blame calculus, Typed Racket's Deep/Shallow/Optional modes and the cost measurements that motivated collapsible contracts.
- [[Type Systems and Inference]]: the static systems contracts complement.
- [[Dependent and Refinement Types]]: manifest contracts are refinement types with run-time casts.
- [[Subtype Checking]]: the contravariance that the even-odd blame rule mirrors.
- [[Set-Theoretic Types]]: Elixir's strong arrows use negation types to prove that no wrapper is needed at a boundary.
- [[Typestate and Session Types]]: static protocols; temporal and trace contracts check the same kind of rule at run time.
- [[Effect Types]]: the static side of effect-handler contracts.
- [[Control-Flow Analysis for Higher-Order Programs]] and [[Abstract Interpretation]]: the analysis family behind soft contract verification.
- [[Dataflow Analysis]]: a trace-contract example checks transfer-function monotonicity.
- [[JIT Compilation]] and [[Hidden Classes and Elements Kinds]]: how Pycket makes chaperone chains cheap.
- [[C++26 Contracts]] (planned): `pre`, `post`, `contract_assert`, evaluation semantics and the 2026 ballot in depth.
- [[Hardened C++ Standard Libraries]]: library hardening built on C++26 contract violations.
- [[Undefined Behavior and Compiler Semantics]]: narrow contracts, preconditions as UB, and what the optimizer may assume.
- [[Loop Invariants and Hoare Logic]]: the static, proof-based reading of preconditions and postconditions.
- [[Secure Compilation and Property Preservation]]: the same wrappers at a border, used against attackers.
