---
tags:
  - compilers
  - runtimes
  - lazy-evaluation
  - call-by-need
  - stg
  - ghc
  - haskell
  - thunks
  - pointer-tagging
  - strictness-analysis
  - worker-wrapper
  - blackholing
status: complete
sources:
  - https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/spineless-jfp.pdf
  - https://hackage.haskell.org/package/stgi
  - https://www.microsoft.com/en-us/research/wp-content/uploads/2016/07/eval-apply.pdf
  - https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/ptr-tagging.pdf
  - https://hackage.haskell.org/package/ghc-9.12.3/src/GHC/Stg/InferTags.hs
  - https://downloads.haskell.org/ghc/9.4.1/docs/users_guide/9.4.1-notes.html
  - https://simonmar.github.io/bib/papers/multiproc.pdf
  - https://ilyasergey.net/assets/pdf/papers/demand-jfp-draft.pdf
  - https://downloads.haskell.org/ghc/latest/docs/users_guide/using-optimisation.html
  - https://www.cse.sc.edu/~mgv/csce590f20/haskell/historyOfHaskell2007.pdf
  - https://arxiv.org/pdf/1405.3099
  - https://homepages.inf.ed.ac.uk/wadler/topics/garbage-collection.html
  - https://mail.haskell.org/pipermail/glasgow-haskell-users/2004-August/007026.html
  - https://hackage.haskell.org/package/ghc-9.12.3/src/GHC/StgToJS.hs
  - https://www.haskell.org/ghc/blog/20251219-ghc-9.14.1-released.html
  - https://downloads.haskell.org/ghc/9.14.2-rc1/docs/users_guide/9.14.2-notes.html
  - https://mailman.haskell.org/archives/list/ghc-commits@haskell.org/thread/NG2GWCGPRM4ORAD6UP3J3PCDFIKH4ODT/
  - https://discourse.haskell.org/t/2026-06-09-informal-ghc-release-status-update-of-a-sort/14250
  - https://endoflife.date/ghc
  - https://webspace.science.uu.nl/~swier004/publications/2025-icfp.pdf
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Call-by-Name, Call-by-Value, Call-by-Need|Call-by-Name, Call-by-Value, Call-by-Need]]
    - [[#Thunks and Updates|Thunks and Updates]]
    - [[#Strictness|Strictness]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Where STG Sits in GHC|Where STG Sits in GHC]]
    - [[#The STG Language|The STG Language]]
    - [[#Closures and Entering|Closures and Entering]]
    - [[#Update Frames and Indirections|Update Frames and Indirections]]
    - [[#Blackholing|Blackholing]]
    - [[#Push-Enter vs Eval-Apply|Push-Enter vs Eval-Apply]]
    - [[#Pointer Tags as Evaluatedness|Pointer Tags as Evaluatedness]]
    - [[#Tag Inference and the Strict Field Invariant|Tag Inference and the Strict Field Invariant]]
    - [[#Strictness Analysis and Worker-Wrapper|Strictness Analysis and Worker-Wrapper]]
    - [[#Space Leaks and the Garbage Collector|Space Leaks and the Garbage Collector]]
    - [[#Side by Side|Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*Lazy evaluation delays every computation until its result is needed and then remembers the result. A compiler for a lazy language spends most of its effort making that promise cheap: deciding when a delayed computation (a thunk) is even needed, checking quickly whether one has already run, and evaluating eagerly whenever it can prove that is safe.*

- **Call-by-need = call-by-name + sharing.** An argument is turned into a *thunk*, a heap object holding code and free variables. The first time anyone needs it, it runs and is overwritten with its value, so every later reader gets the value for free.
- **The STG machine is GHC's answer.** Peyton Jones's Spineless Tagless G-machine (JFP 1992) gives a tiny language where "let" means allocate a closure and "case" means evaluate, and a uniform heap object whose first word is a code pointer. To evaluate anything, you jump to its code ([spineless-jfp](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/spineless-jfp.pdf)).
- **Three later corrections made it fast.** GHC switched from *push/enter* to *eval/apply* for unknown calls (2004, about 2 to 3% faster and much simpler), started putting "already evaluated, constructor k" into the low bits of pointers (2007, about 13 to 14% faster), and added *tag inference* plus a *strict field invariant* (GHC 9.4, 2022) so many evaluatedness checks vanish.
- **Strictness analysis removes laziness where nobody would notice.** If a function will certainly evaluate an argument, the caller may evaluate it first. GHC's demand analysis plus the *worker/wrapper* split turns those arguments into unboxed machine values; it cut allocation by 16.9% on average in the published measurements ([Sergey et al.](https://ilyasergey.net/assets/pdf/papers/demand-jfp-draft.pdf)).
- **Concurrency makes thunks shared mutable state.** GHC lets two threads occasionally evaluate the same thunk rather than lock every thunk, because locking cost 50% on average; *blackholing* keeps the duplicate work small ([Harris, Marlow and Peyton Jones, 2005](https://simonmar.github.io/bib/papers/multiproc.pdf)).
- **Late 2026:** GHC 9.14 is the long-term-support series (9.14.2, December 1, 2026), with several black-hole bugs in the multithreaded runtime fixed during 2025 and 2026. The STG design itself is stable; the work is in removing more evaluatedness checks and in back ends (JavaScript compiles straight from STG).

## ***The Problem***

---

*Laziness lets you write `take 5 (map f bigList)` and only pay for five elements. The price is that every variable might be an unfinished computation, so a naive compiler must check, allocate and update around every use.*

Consider:

```haskell
f :: Int -> Int -> Int
f x y = if x > 0 then x else y

main = print (f 1 (expensive 1000000))
```

Under call-by-value, `expensive 1000000` runs before `f` is called, even though `f` never looks at `y`. Under call-by-need it never runs. That is the whole appeal: you can define infinite lists, build big data structures and only pay for the parts you look at, and you can write your own control structures as ordinary functions.

The costs come in three kinds:

| Cost | Why it appears | What the compiler does about it |
|---|---|---|
| **Allocation** | Every non-trivial argument becomes a heap thunk | Strictness analysis passes values instead; let-no-escape and unboxing avoid boxes |
| **Checks** | Every `case` must first ask "is this already evaluated?" | Pointer tags answer without touching memory; tag inference removes the question |
| **Updates and space** | After a thunk runs it must be overwritten; an unevaluated thunk keeps everything it refers to alive | Update frames, indirections removed by the GC, blackholing; programmers add `seq` and strict fields |

The last row is the famous one. A lazy accumulator such as `foldl (+) 0 [1..n]` builds a chain of `n` nested `(+)` thunks before adding anything. The *History of Haskell* paper says "the prevalence of these space leaks led us to add some strict features to Haskell, such as seq and strict data types" ([Hudak et al., HOPL 2007](https://www.cse.sc.edu/~mgv/csce590f20/haskell/historyOfHaskell2007.pdf)).

## ***Foundations***

---

*Three ideas carry the whole subject: the evaluation strategy (when arguments run), the thunk (how delayed work is represented and shared), and strictness (when delaying makes no observable difference).*

### Call-by-Name, Call-by-Value, Call-by-Need

*All three give the same answer when every program terminates. They differ in which programs terminate and how much work is done.*

| Strategy | Argument is evaluated | How often | Terminates on `f 1 undefined` above |
|---|---|---|---|
| Call-by-value | Before the call | Exactly once | No |
| Call-by-name | Each time it is used | 0 to many times | Yes |
| Call-by-need (lazy) | The first time it is used | 0 or 1 times | Yes |

Call-by-need is call-by-name plus *sharing*. Launchbury's 1993 natural semantics made this precise with an explicit heap: "A heap is a partial function from variables to expressions", a `let` adds fresh bindings, and when a variable is evaluated its heap binding is replaced with the value, so it is evaluated only once ([Breitner's account of Launchbury's semantics](https://arxiv.org/pdf/1405.3099)). Breitner's machine check of Launchbury's own correctness proof found it to fail and gave two fixes, a reminder that the "obvious" semantics is subtle.

### Thunks and Updates

*A thunk is a closure with no arguments that computes a value. The "need" in call-by-need is implemented by overwriting the thunk with its result.*

A thunk for `expensive n` holds a code pointer and the free variable `n`. It moves through a small life cycle:

```mermaid
stateDiagram-v2
    [*] --> Thunk: let allocates it
    Thunk --> UnderEvaluation: first case/force enters it
    UnderEvaluation --> Indirection: update frame overwrites header
    Indirection --> Value: GC shortcuts the pointer
    UnderEvaluation --> UnderEvaluation: another thread blocks on it
    Value --> [*]
```

- **Unevaluated thunk.** Code plus free variables. Entering it runs the code.
- **Under evaluation.** In GHC this is a *black hole* once it has been marked, so a second reader can tell evaluation is already happening (see [[#Blackholing|Blackholing]]).
- **Indirection.** The thunk's header is overwritten so that entering it jumps to the value. If the value fits in the thunk's space it can be written in place; otherwise the thunk "becomes an indirection" ([STG paper](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/spineless-jfp.pdf)).
- **Value.** The [[Garbage Collection|garbage collector]] removes indirections by pointing straight at the value.

Not every closure needs updating. Functions, partial applications and constructors are already values, and a thunk that the compiler can prove is entered at most once can skip the update ([STG paper](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/spineless-jfp.pdf)).

### Strictness

*A function is strict in an argument if it diverges whenever that argument diverges. For a strict argument, evaluating early cannot change the meaning of the program.*

Writing $\bot$ ("bottom") for a diverging or erroring computation:

$$
f \text{ is strict} \iff f\ \bot = \bot
$$

*In words: if passing a broken value always breaks the function anyway, then the caller may as well compute the argument first, because the only programs that could notice are programs that were going to fail.*

For `f x y = if x > 0 then x else y`, `f` is strict in `x` (the `if` always looks at it) but not in `y`. A compiler that knows this can pass `x` as an evaluated, even unboxed, machine integer while `y` stays a thunk. This is the job of strictness analysis, which GHC generalises into *demand analysis* ([[#Strictness Analysis and Worker-Wrapper|below]]). It is an instance of [[Abstract Interpretation]]: the analysis runs the program over a small lattice of "how much will be evaluated" rather than over real values.

## ***How We Got Here***

---

*Lazy evaluation was invented three times in the 1970s; the 1980s turned it into compiled abstract machines; GHC's STG machine (1992) won, and the decades since refined how it checks, calls and avoids laziness.*

```mermaid
timeline
    title Lazy evaluation and the STG machine
    1971 : Wadsworth (cited as an origin of the idea)
    1976 : Henderson and Morris, "A lazy evaluator" (POPL)
         : Friedman and Wise, "CONS should not evaluate its arguments"
         : SASL becomes lazy
    1979 : Turner compiles lazy SASL to SK combinators
    1984 : Johnsson and Augustsson's G-machine (Lazy ML)
    1987 : Wadler's GC fix for selector space leaks
    1992 : Peyton Jones, the Spineless Tagless G-machine (JFP)
    1993 : Launchbury's natural semantics for lazy evaluation
    2004 : Marlow and Peyton Jones, "Making a fast curry"
    2005 : Lock-free thunk evaluation on multiprocessors
    2007 : Dynamic pointer tagging (ICFP)
    2022 : GHC 9.4 tag inference
    2025 : GHC 9.14 LTS
```

| Year | Step | Source |
|---|---|---|
| 1971 to 1976 | "Lazy evaluation appears to have been invented independently three times." Henderson and Morris cite Vuillemin (1974) and Wadsworth (1971) and "popularised the idea in POPL"; Friedman and Wise "took on lazy evaluation from a Lisp perspective" | [History of Haskell](https://www.cse.sc.edu/~mgv/csce590f20/haskell/historyOfHaskell2007.pdf) |
| 1976 to 1979 | SASL "was initially designed as a strict language in 1972 but became lazy in 1976"; Turner implemented it with [[Graph Reduction and Combinator Compilation|SK combinators]] | [History of Haskell](https://www.cse.sc.edu/~mgv/csce590f20/haskell/historyOfHaskell2007.pdf) |
| 1984 | The [[Graph Reduction and Combinator Compilation#The G-machine|G-machine]] "showed that one could compile lazy functional programs to rather efficient code" | [History of Haskell](https://www.cse.sc.edu/~mgv/csce590f20/haskell/historyOfHaskell2007.pdf) |
| 1992 | The STG machine: uniform closures, self-updating thunks, C as "a portable assembler" | [JFP 1992](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/spineless-jfp.pdf) |
| 2004 / 2006 | Eval/apply replaces push/enter in GHC | [Marlow and Peyton Jones](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/07/eval-apply.pdf) |
| 2005 | Lock-free, occasionally duplicated thunk evaluation for the parallel runtime | [ICFP 2005](https://simonmar.github.io/bib/papers/multiproc.pdf) |
| 2007 | Pointer tags record evaluatedness and the constructor | [ICFP 2007](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/ptr-tagging.pdf) |
| 2022 | GHC 9.4.1: "Tag inference has been implemented" | [9.4.1 notes](https://downloads.haskell.org/ghc/9.4.1/docs/users_guide/9.4.1-notes.html) |

The *History of Haskell* authors also give laziness credit beyond speed: "perhaps the biggest single benefit of laziness is not laziness per se, but rather that laziness kept us pure", which pushed Haskell toward monads ([HOPL 2007](https://www.cse.sc.edu/~mgv/csce590f20/haskell/historyOfHaskell2007.pdf); see [[Effect Types]]).

## ***How It Works***

---

*GHC lowers Haskell through a typed core language into STG, where every allocation and every evaluation is explicit, and then into a C-like language (Cmm). Almost every laziness-related cost and optimisation is visible at the STG level.*

### Where STG Sits in GHC

*STG is the last functional IR. After it, closures and stacks are just memory.*

```mermaid
flowchart LR
    hs["Haskell source"] --> core["Core<br/>(typed, optimised:<br/>inlining, demand analysis,<br/>worker/wrapper)"]
    core --> stg["STG<br/>(let = allocate,<br/>case = evaluate)"]
    stg --> passes["STG passes:<br/>late lambda lifting,<br/>tag inference"]
    passes --> cmm["Cmm<br/>(C--: explicit stack,<br/>heap, registers)"]
    cmm --> ncg["Native code generator"]
    cmm --> llvm["LLVM back end"]
    passes --> js["JavaScript back end<br/>(StgToJS)"]
```

Demand analysis and worker/wrapper run on Core; tag inference and late lambda lifting run on STG ([InferTags](https://hackage.haskell.org/package/ghc-9.12.3/src/GHC/Stg/InferTags.hs); `-fstg-lift-lams` "Enables the late lambda lifting optimisation on the STG intermediate language", [GHC 9.14.2 User's Guide](https://downloads.haskell.org/ghc/latest/docs/users_guide/using-optimisation.html); see [[Closure Conversion and Defunctionalization]]). The JavaScript back end translates STG directly ([StgToJS](https://hackage.haskell.org/package/ghc-9.12.3/src/GHC/StgToJS.hs)). See [[Compiler Pipeline]] and [[Intermediate Representations]] for where this fits in compilers generally.

### The STG Language

*STG is a very small functional language in which the operational meaning of each construct is fixed: the shape of the program tells you exactly what the machine will do.*

The 1992 paper maps each construct to one machine action ([STG paper](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/spineless-jfp.pdf)):

| STG construct | Machine action |
|---|---|
| `let x = closure in e` | Heap allocation |
| `case e of alts` | Evaluation (push a continuation, run `e`) |
| `f a b` | Tail call |
| `C a b` (constructor) | Return to the waiting continuation |

Two restrictions make the mapping work. "All function and constructor arguments are simple variables or constants", so every intermediate value is named, much like [[CPS and ANF|A-normal form]]. And constructors and primitive operations are always *saturated* (given all their arguments); a partial application gets wrapped in a lambda. Each closure lists its free variables and carries an *update flag*: `\u` closures are updated with their value after evaluation, `\n` closures are not.

Here is `map` written by hand in STG-like syntax (illustrative, not GHC's exact `-ddump-stg` output, which varies by version; untested):

```text
map = \n [f xs] ->
  case xs of {
    []      -> [];
    (:) y ys ->
      let { fy  = \u [f y]  -> f y;          -- thunk: f applied to y
            rest = \u [f ys] -> map f ys     -- thunk: the rest of the list
      } in (:) fy rest                       -- return a cons cell
  }
```

*In words: `map` evaluates its list argument (the `case`), and if it finds a cons cell it allocates two updatable thunks and returns a new cons cell pointing at them. Nothing else is computed until someone looks at the head or tail.* That single `case` and two `let`s are the entire cost of one step of a lazy `map`.

### Closures and Entering

*"Tagless" means the machine never inspects a type tag to decide what to do with a heap object; it just jumps to the object's own code.*

Every heap object has the same first word, a pointer to an *info table* and entry code, followed by its fields. In the paper's words, heap objects are "represented uniformly, by a code pointer together with zero or more fields", and to evaluate one "a distinguished register, the environment pointer, is made to point to the closure" and its code runs: "We call this operation entering a closure" ([STG paper](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/spineless-jfp.pdf)).

```text
  closure pointer
       │
       ▼
  ┌───────────────┬─────────┬─────────┐
  │ info pointer  │ field 1 │ field 2 │  ...
  └──────┬────────┴─────────┴─────────┘
         ▼
  info table: layout for the GC, closure type, constructor tag, ...
  entry code: THUNK → evaluate and update; CONSTR → return self; FUN → ...
```

This uniformity is why the design is *tagless*: thunks, functions and evaluated constructors all respond to "enter" correctly, so a `case` never has to ask what kind of object it holds. The STGi interpreter's documentation describes the other half of the name: the machine is "spineless because the graph is not represented as a single data structure in memory", unlike earlier graph-reduction machines that kept the whole expression graph, spine and all, as linked application nodes ([STGi](https://hackage.haskell.org/package/stgi)).

The catch, which the 2007 pointer-tagging paper later fixed, is that "entering" is an *indirect jump*, which branch predictors handle badly, even when the object turns out to be an already-evaluated constructor.

### Update Frames and Indirections

*Thunks update themselves. When a thunk is entered it pushes a note onto the stack saying "when a value comes back, overwrite me with it".*

The paper's model is *self-updating*: forcing a closure needs no status test, because the thunk's own code "arranges for an update to be performed when evaluation is complete". "When an updatable closure is entered, it pushes an update frame onto the update stack" ([STG paper](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/spineless-jfp.pdf)). The paper kept separate argument, return and update stacks; GHC later uses a single Haskell stack (the JavaScript back end, for instance, implements it as one "dynamically growing JavaScript array", [StgToJS](https://hackage.haskell.org/package/ghc-9.12.3/src/GHC/StgToJS.hs)), but the idea is the same. A hand-written trace of `case t of v -> ...` where `t` is an unevaluated thunk (pseudo-code, untested):

```text
caller:  push RET_k                ; continuation for the case
         R1 := t ; jump entry(t)   ; enter the thunk
thunk t: push UPDATE_FRAME(t)      ; remember who to overwrite
         ... compute value v ...
         R1 := v ; return          ; pops to the update frame
update:  t.info := IND ; t.ind := v ; return   ; pops to RET_k
RET_k:   continue with R1 = v
```

*In words: the continuation and the update are both just stack frames, so a value flowing back down the stack automatically updates every thunk that was waiting for it.* If several thunks are nested (a thunk whose value is another thunk), several update frames stack up and all get the same value.

Indirections cost a jump each time they are entered until the GC removes them. The 2007 tagging paper measured that indirections are common in practice: the indirection-to-case ratio rose from 10.43% with a 0.5 MB nursery to 18.04% with 32 MB, because a bigger nursery means fewer collections to clean them up ([ICFP 2007](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/ptr-tagging.pdf)).

### Blackholing

*While a thunk is being evaluated it is marked as a black hole. On one thread this catches infinite loops and stops space leaks; on many threads it is how one thread learns another is already doing the work.*

Overwriting a thunk with a "black hole" while it is evaluated has two single-threaded benefits: re-entering your own black hole means the value depends on itself, which the runtime can report instead of looping, and the thunk's free variables stop being reachable from it, so the GC can free them early.

With multiple OS threads, a thunk is shared mutable state. Harris, Marlow and Peyton Jones measured the obvious fix, two compare-and-swap operations per thunk evaluation (one on entry, one on update), and found it "increases execution time by an average 50% with a maximum of 300%" (+53.9% geometric mean in their figure) ([ICFP 2005](https://simonmar.github.io/bib/papers/multiproc.pdf)). Their alternative rests on purity: "semantically it doesn't matter if two threads evaluate the same thunk, because they will both return equivalent values." So GHC allows rare duplicate evaluation and bounds it:

| Mechanism | When it happens | What it does |
|---|---|---|
| **Lazy blackholing** | When a thread is descheduled (blocks, runs out of allocation area, or its time slice ends) | Walks the thread's update frames, claims each thunk with a CAS; if one is already claimed by another thread, the work above it is redundant and the stack is truncated |
| **Eager blackholing (grey-holing)** | On entry to a thunk | Writes a marker header without locking, shrinking the race window to about one instruction |
| **Blocking** | Another thread enters a black hole | It waits; in the 2005 design on a global black-hole queue checked at each GC and when a CPU is idle |

The lock-free scheme's overhead was "around 6% of runtime", and in the measured runs of GHC compiling Happy they "saw an average of 11 grey-hole entries" ([ICFP 2005](https://simonmar.github.io/bib/papers/multiproc.pdf)). Current GHC no longer relies on one global queue: the 2025 fix below speaks of "the contents of any existing blocking queue" belonging to a black hole. This is the same lazy-claiming idea used for blocking in [[Green Threads and Virtual Threads|green threads]], and it is still a source of subtle bugs (see [[#Where It Is Now|Where It Is Now]]).

### Push-Enter vs Eval-Apply

*In a curried language, `k x y` might call a one-argument function that returns another function, or a three-argument function that returns a partial application. Someone has to match argument count to arity at run time.*

When the function is *known*, the compiler sees its arity and emits a direct call (see [[Calling Conventions and ABIs]]). The hard case is an *unknown* call such as `k` in `zipWith k xs ys`. Marlow and Peyton Jones compared the two classic answers ([Making a fast curry](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/07/eval-apply.pdf)):

| | Push/enter (original STG) | Eval/apply (GHC since 2004) |
|---|---|---|
| Who matches arity | The callee: arguments are pushed, the function checks how many are there | The caller: evaluate the function, read its arity from its info table, call exactly |
| Too few arguments | Callee builds a partial application (PAP) | Caller builds a PAP |
| Too many | Extras stay on the stack for the result to consume | Caller pushes an "apply the rest" continuation |
| Cost to the runtime | Stack holds untyped pending arguments; the GC must tell them from return addresses; hard to express in C or C-- | Generic apply functions per argument pattern; ordinary stack frames |

GHC generates one generic apply function per *argument pattern* (p = pointer, n = 32-bit non-pointer, d = 64-bit non-pointer, v = void); "9 argument patterns is enough to cope with 99.99% of all situations". "Around 20% of calls are to unknown functions." Eval/apply came out "edging out push/enter by around 2-3% of runtime on average" (geometric mean −2.8%, code size +1.8%), and the paper's conclusion was blunt: "for a high-performance, compiled implementation of a higher order language," "use eval/apply!" The deciding argument was not speed but that "eval/apply makes it noticeably easier to manage the complexity of a compiler and runtime system" ([JFP 2006](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/07/eval-apply.pdf)).

### Pointer Tags as Evaluatedness

*Aligned pointers have zero low bits. GHC uses them to say "this already points at a value, and it is constructor number k", so a `case` can skip the jump into the heap object entirely.*

Dynamic pointer tagging (Marlow, Yakushev and Peyton Jones, ICFP 2007) uses the 2 low bits on 32-bit and 3 on 64-bit ([ICFP 2007](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/ptr-tagging.pdf)):

| Pointer low bits (64-bit) | Meaning |
|---|---|
| `000` | Unknown: might be a thunk, must enter (always safe) |
| `001` to `111` | Evaluated; for a type with at most 7 constructors, the constructor number plus one |
| `001` for bigger types | Evaluated, but read the info table for which constructor (GHC later refined this for big families; see [[Algebraic Data Type Representation]]) |

Zero is always a safe tag because it claims nothing; a non-zero tag must be accurate because generated code trusts it. A `case` on a list compiles roughly to (hand-written, untested):

```text
    R1 := xs
    if (R1 & 7) != 0 goto evaluated     ; tagged: already a value
    push RET_map ; jump entry(*R1)      ; untagged: enter it, come back tagged
evaluated:
    if (R1 & 7) == 1 goto nil_case      ; [] is constructor 0 → tag 1
    goto cons_case                      ; (:) is constructor 1 → tag 2
```

*In words: one AND and one compare replace an indirect jump, and the branch on the constructor reads the pointer rather than memory.* The measured gains were −13.7% runtime on a 64-bit Opteron and −12.8% on a 32-bit Intel, for about +2.5% code size; much of it came from "the elimination of mispredicted branch instructions" (misprediction penalties of 10 to 12 cycles on Opteron and 24 on Xeon in the paper) ([ICFP 2007](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/ptr-tagging.pdf)). The paper also proposed tagging evaluated *functions* with their arity, with a preliminary 1 to 2% gain, but did not adopt it in the main scheme; whether current GHC does so was not confirmed in this run.

This is the same low-bit trick that [[Dynamic Value Representation]] uses for small integers in V8 or OCaml, put to a different use: there the tag says what *type* a word is; here it says whether a pointer has been *evaluated*. The constructor-number half of the story, including GHC's later handling of families with more than seven constructors, is covered in [[Algebraic Data Type Representation]].

### Tag Inference and the Strict Field Invariant

*A pointer tag check is cheap, but a check the compiler can prove unnecessary is free. GHC 9.4 started tracking, per variable, whether a pointer is guaranteed to be evaluated and tagged.*

GHC's tag inference pass, written by Andreas Klebinger, "attach[es] to every binder a flag to indicate whether or not it is 'properly tagged'", meaning guaranteed "to point to a heap-allocated *value*" and "to have the tag of the value encoded in the pointer". Code generation then "uses this information to skip the thunk check when branching on values" ([GHC.Stg.InferTags](https://hackage.haskell.org/package/ghc-9.12.3/src/GHC/Stg/InferTags.hs)). Where it applies, the `if (R1 & 7) != 0` test above disappears; the branch on the constructor stays.

To give the pass something to work with, GHC adopted the **Strict Field Invariant**: "Pointers in strict fields must (a) point directly to the value, and (b) must be properly tagged. It will never point to a thunk, nor will it be tagged `000`." When GHC cannot prove that a value going into a strict field is tagged, it inserts an evaluation first. A hand-written example (untested):

```haskell
data P = P !Int !Int            -- strict fields

mk :: Int -> Int -> P
mk a b = P a b                  -- STG after tag inference, roughly:
                                --   case a of a' { __DEFAULT ->
                                --   case b of b' { __DEFAULT -> P a' b' }}
sumP :: P -> Int
sumP (P x y) = x + y            -- x, y known tagged: no thunk checks
```

The payoff lands on the reader side: anyone who pulls a field out of a `P` knows it is an evaluated, tagged value. The source note reports container benchmarks running at "89.30%", "74.23%" and "70.95%" of their previous time (intmap, set operations and lookupGE on Map), "with nofib being ~0.3% faster as well", and admits it "can cause regressions in rare edge cases" where the proof fails ([InferTags](https://hackage.haskell.org/package/ghc-9.12.3/src/GHC/Stg/InferTags.hs)). The GHC 9.14.2 release still carried a fix to "Eliminate redundant thunks introduced by tag inference" ([9.14.2 notes](https://downloads.haskell.org/ghc/9.14.2-rc1/docs/users_guide/9.14.2-notes.html)).

### Strictness Analysis and Worker-Wrapper

*Strictness analysis finds arguments that will certainly be evaluated; worker/wrapper then changes the function's calling convention so those arguments arrive evaluated and unboxed.*

GHC's demand analyser computes two things for each argument ([Sergey, Vytiniotis, Peyton Jones et al.](https://ilyasergey.net/assets/pdf/papers/demand-jfp-draft.pdf)):

- **Evaluation demand (strictness):** how much of the value will certainly be evaluated, used to "replace call-by-need with call-by-value".
- **Usage demand (absence):** which parts are used at all, so unused ones need not be passed.

Then the *worker/wrapper* split keeps a small wrapper with the original type and moves the body into a worker with a cheaper interface. The GHC 9.14.2 User's Guide describes `-fworker-wrapper` as exploiting "strictness and absence information by unboxing strict arguments and replacing absent fields by dummy values" ([User's Guide](https://downloads.haskell.org/ghc/latest/docs/users_guide/using-optimisation.html)). The classic leak becomes a tight loop (hand-written, simplified; untested):

```haskell
-- source
sumTo :: Int -> Int -> Int
sumTo acc 0 = acc
sumTo acc n = sumTo (acc + n) (n - 1)

-- after demand analysis: strict in both arguments, so roughly
sumTo (I# acc) (I# n) = $wsumTo acc n          -- wrapper: unbox once
$wsumTo :: Int# -> Int# -> Int                  -- worker: raw machine ints
$wsumTo acc 0# = I# acc
$wsumTo acc n  = $wsumTo (acc +# n) (n -# 1#)
```

*In words: because `sumTo` always inspects `n` and always eventually returns `acc`, both are strict, so the worker loops on unboxed integers and never allocates a thunk or a box until the final result.* The wrapper is small and gets inlined at call sites, so callers pass raw integers directly (see [[Inlining]]).

The published nofib measurements, relative to no worker/wrapper:

| Configuration | Allocation (geo. mean) | Run time (geo. mean) |
|---|---|---|
| Absence only | 0.0% | +0.1% |
| Strictness only | −12.3% | +0.4% |
| Strictness + absence | −16.9% | −3.3% |

The best single allocation reduction was −95.0%, and some programs got worse (`puzzle` allocated 16.5% more) ([demand analysis paper](https://ilyasergey.net/assets/pdf/papers/demand-jfp-draft.pdf)). Workers can also take arguments *call-by-value* without unboxing them; `-fworker-wrapper-cbv` controls whether a split happens "if the only benefit would be call-by-value for some arguments" ([User's Guide](https://downloads.haskell.org/ghc/latest/docs/users_guide/using-optimisation.html)), which ties worker/wrapper into tag inference. The `-fdmd-unbox-width` flag limits how aggressively returned records are unboxed, since unboxing something a caller then reboxes is a loss.

Analysis has to respect laziness corners: `seq` on a partial application can distinguish $\bot$ from `\x -> ⊥`, which is why `-fpedantic-bottoms` exists to "stop GHC eta-expanding through a case expression, which is good for performance, but bad if you are using `seq` on partial applications" ([User's Guide](https://downloads.haskell.org/ghc/latest/docs/users_guide/using-optimisation.html)). The same strictness subtlety is why GHC's coverage checker distinguishes *inaccessible* from *redundant* clauses ([[Coverage Checking with Guards and GADTs]]).

### Space Leaks and the Garbage Collector

*An unevaluated thunk keeps alive everything it might need. Some leaks can only be fixed by the collector itself.*

The classic case is a *selector thunk*: `let x = fst p` keeps the whole pair `p`, including a possibly huge second component, alive until `x` is forced. Wadler's 1987 paper proposed "a modification to the garbage collector" that solves this "in some cases" ([Wadler](https://homepages.inf.ed.ac.uk/wadler/topics/garbage-collection.html)): when the GC sees a selector thunk whose pair is already evaluated, it performs the selection itself. GHC implements this, but Peyton Jones warned that "the selector stuff is fragile to otherwise-valuable optimisations", because the optimiser may turn `let x = fst t` into a `case` so no selector thunk remains ([glasgow-haskell-users, 2004](https://mail.haskell.org/pipermail/glasgow-haskell-users/2004-August/007026.html)). Blackholing helps for the same reason: a thunk under evaluation no longer points at its free variables. See [[Garbage Collection]].

### Side by Side

*Each technique attacks one of the three costs from [[#The Problem|The Problem]].*

| Technique | Cost attacked | Where in GHC | Reported effect |
|---|---|---|---|
| Uniform closures + entering | Checks (none needed) | STG design (1992) | Simple, but each check is an indirect jump |
| Self-updating thunks, update frames | Updates | STG design, RTS | Update only when a thunk is entered |
| Eval/apply | Unknown calls | RTS, code generator (2004) | −2.8% runtime, much simpler RTS |
| Pointer tagging | Checks | Code generator (2007) | −13.7% runtime (64-bit) |
| Tag inference + strict field invariant | Checks | STG pass (GHC 9.4) | Up to ~30% faster on container benchmarks, nofib ~0.3% |
| Demand analysis + worker/wrapper | Allocation | Core (refined over decades) | −16.9% allocation, −3.3% runtime |
| Lock-free blackholing | Updates under concurrency | RTS (2005) | ~6% overhead vs ~50% for locking |
| GC selector evaluation, indirection removal | Space | Garbage collector | Fixes some leaks; fragile |

## ***Where It Is Now***

---

*As of December 2026, GHC is the only widely used compiler built on the STG machine, its design is stable, and current work is maintenance of the concurrent runtime and steady trimming of evaluatedness checks.*

- **Release status.** GHC 9.14.1 shipped on December 19, 2025, with "Greatly improved SSE/AVX2 support in the x86 native code generator backend" and nothing laziness-specific in the headline list ([GHC blog](https://www.haskell.org/ghc/blog/20251219-ghc-9.14.1-released.html)). 9.14 is the long-term-support series, with a plan to support it "at least until early 2028"; a 10.0 branch also exists, with a short support window expected ([Discourse, June 2026](https://discourse.haskell.org/t/2026-06-09-informal-ghc-release-status-update-of-a-sort/14250)). endoflife.date lists 9.14.2 as released on December 1, 2026 and lists no new series released in 2026 ([endoflife.date](https://endoflife.date/ghc)). Whether 10.0.1 has shipped was not confirmed in this run.
- **Black holes are still hard.** The June 2026 status post said the 9.14.2, 9.12.5 and 10.0.1 releases were held up partly by "RTS black hole bugs". The 9.14.2 notes (read at rc1) "Fix several black hole handling bugs that could lead to deadlocks or crashes in multithreaded programs", visible as hangs or "END_TSO_QUEUE object entered" errors ([9.14.2 notes](https://downloads.haskell.org/ghc/9.14.2-rc1/docs/users_guide/9.14.2-notes.html)). One root cause, fixed on master in September 2025 (#26324): "The lazy blackholing code in threadPaused could overwrite closures that were already eagerly blackholed", losing the queue of waiting threads ([ghc-commits](https://mailman.haskell.org/archives/list/ghc-commits@haskell.org/thread/NG2GWCGPRM4ORAD6UP3J3PCDFIKH4ODT/)). Twenty years after the 2005 design, the interaction between lazy and eager blackholing is still where the bugs live.
- **Tag inference and demand analysis keep getting fixed.** 9.14.2 also "Eliminate[s] redundant thunks introduced by tag inference" and fixes demand analysis "giving an absent demand to an argument that was still used by the function's stable unfolding" ([9.14.2 notes](https://downloads.haskell.org/ghc/9.14.2-rc1/docs/users_guide/9.14.2-notes.html)).
- **STG as a portable target.** The JavaScript back end compiles STG to JavaScript objects with an entry function and payload fields; "When a shared thunk is entered, it is overriden with a black hole", and since engines lack reliable tail calls, "translated code is tail call optimized through a trampoline" ([StgToJS](https://hackage.haskell.org/package/ghc-9.12.3/src/GHC/StgToJS.hs)). The same STG concepts (thunks, update frames, black holes) carry over unchanged to a host with no control over memory layout, which shows how little of the design depends on pointer tricks.
- **Elsewhere,** most newer functional languages (OCaml, Koka, Lean, Roc) are strict by default, with laziness opt-in where offered; laziness-by-default remains essentially a Haskell design choice. (This is a characterisation, not a measured survey.)
- **Opt-in laziness in strict languages is still being reinvented.** *First-Order Laziness* (Lorenzen, Leijen, Swierstra and Lindley, ICFP 2025) gives Koka lazy constructors that overwrite their own cell when forced, so they work with reference-counting reuse ([[Reference Counting and Reuse]]). On Okasaki's lazy queues and heaps, ordinary thunks cost an average overhead over strict versions of 150% in Koka, 110% in OCaml and 140% in Haskell; lazy constructors bring Koka's down to "just 43%" ([ICFP 2025](https://webspace.science.uu.nl/~swier004/publications/2025-icfp.pdf)). It is the update-in-place idea of an STG thunk, restricted to first-order data so a compiler can reason about it statically.

## ***Trade-offs & Open Problems***

---

*Laziness buys modularity and equational reasoning, and pays in allocation, unpredictable space use and runtime complexity. Most of the engineering above exists to claw back the cost without giving up the semantics.*

| Choice | Wins | Loses |
|---|---|---|
| Lazy by default (Haskell) | Infinite structures, user-defined control flow, freer equational reasoning; "kept us pure" | Thunk allocation, space leaks, hard-to-predict memory; needs strictness analysis to be fast |
| Strict by default with opt-in laziness (OCaml `lazy`, Rust iterators) | Predictable cost model; simple runtime | Laziness must be planned; fusion and short-circuiting are library-level |
| Push/enter | Natural fit for curried code | Untyped stack, harder GC and C/C-- mapping; ~3% slower |
| Eval/apply | Simpler RTS, ordinary frames | Generic apply functions per argument pattern |
| Locking thunks for parallelism | No duplicate work | ~50% slower on average |
| Lock-free blackholing | ~6% overhead | Occasional duplicate work; subtle RTS bugs as late as 2025–2026 |

Open problems:

- **Space behaviour is not compositional.** Whether a program leaks depends on what the optimiser did (the selector-thunk fix is "fragile to otherwise-valuable optimisations") and on GC timing. There is no widely used static guarantee of space safety for lazy programs; see [[Amortized Resource Analysis]] for the strict-language state of the art.
- **Strictness analysis is a heuristic contract.** Demand analysis improves most programs but makes some worse (`puzzle` +16.5% allocation), and bugs such as wrong absence demands still appear in 2026 point releases. Programmers keep adding bang patterns and `StrictData` by hand.
- **Evaluatedness is not in the type system.** Tag inference reconstructs "this is evaluated" by analysis; it can fail to prove it and then pay for extra evaluations.
- **Concurrency and thunks.** Duplicate evaluation is semantically harmless only for pure thunks; `unsafePerformIO` and lazy `ST` inside thunks break that assumption, and the RTS black-hole protocol remains one of its most delicate parts.
- **Cost model for programmers.** The same source can run in constant or linear space depending on demand analysis results; tooling that explains *why* a thunk was or wasn't eliminated is still mostly `-ddump-*` output.

## ***Resources***

---

*The STG paper and the three follow-ups (eval/apply, pointer tagging, multiprocessor thunks) are the core; the demand analysis paper covers the "avoid laziness" half.*

**The machine**
- [Peyton Jones, Implementing lazy functional languages on stock hardware: the Spineless Tagless G-machine (JFP 1992)](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/spineless-jfp.pdf).
- [Marlow and Peyton Jones, Making a fast curry: push/enter vs. eval/apply for higher-order languages (ICFP 2004, JFP 2006)](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/07/eval-apply.pdf).
- [Marlow, Yakushev and Peyton Jones, Faster laziness using dynamic pointer tagging (ICFP 2007)](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/ptr-tagging.pdf).
- [Harris, Marlow and Peyton Jones, Haskell on a shared-memory multiprocessor (Haskell Workshop 2005)](https://simonmar.github.io/bib/papers/multiproc.pdf).
- [STGi, an STG interpreter with explanations](https://hackage.haskell.org/package/stgi).

**Avoiding laziness**
- [Sergey, Vytiniotis, Peyton Jones et al., Theory and practice of demand analysis in Haskell (draft)](https://ilyasergey.net/assets/pdf/papers/demand-jfp-draft.pdf).
- [GHC source: GHC.Stg.InferTags, Notes on tag inference and the Strict Field Invariant (9.12.3)](https://hackage.haskell.org/package/ghc-9.12.3/src/GHC/Stg/InferTags.hs).
- [GHC 9.14.2 User's Guide, optimisation flags](https://downloads.haskell.org/ghc/latest/docs/users_guide/using-optimisation.html).

**Semantics and history**
- [Hudak, Hughes, Peyton Jones and Wadler, A History of Haskell: being lazy with class (HOPL 2007)](https://www.cse.sc.edu/~mgv/csce590f20/haskell/historyOfHaskell2007.pdf).
- [Breitner, The correctness of Launchbury's natural semantics for lazy evaluation](https://arxiv.org/pdf/1405.3099).
- [Wadler, Fixing some space leaks with a garbage collector (SP&E 1987)](https://homepages.inf.ed.ac.uk/wadler/topics/garbage-collection.html); [Peyton Jones on GHC's selector-thunk support](https://mail.haskell.org/pipermail/glasgow-haskell-users/2004-August/007026.html).

**Current state**
- [GHC 9.14.1 release announcement](https://www.haskell.org/ghc/blog/20251219-ghc-9.14.1-released.html), [9.14.2 release notes (rc1)](https://downloads.haskell.org/ghc/9.14.2-rc1/docs/users_guide/9.14.2-notes.html), [GHC release status, June 2026](https://discourse.haskell.org/t/2026-06-09-informal-ghc-release-status-update-of-a-sort/14250), [endoflife.date GHC](https://endoflife.date/ghc).
- [Black-hole lost-wakeup fix, #26324 (ghc-commits, Sept 2025)](https://mailman.haskell.org/archives/list/ghc-commits@haskell.org/thread/NG2GWCGPRM4ORAD6UP3J3PCDFIKH4ODT/).
- [GHC.StgToJS module documentation](https://hackage.haskell.org/package/ghc-9.12.3/src/GHC/StgToJS.hs).
- [Lorenzen, Leijen, Swierstra and Lindley, First-Order Laziness (ICFP 2025)](https://webspace.science.uu.nl/~swier004/publications/2025-icfp.pdf).

## ***Related Notes***

---

*Where call-by-need meets data layout, closures, garbage collection and analysis.*

- [[Algebraic Data Type Representation]] — Constructor tags in pointers and info tables, big families, unboxed sums.
- [[Dynamic Value Representation]] — The same low pointer bits used for type tags in V8, OCaml and CRuby.
- [[Closure Conversion and Defunctionalization]] — How closures are built; GHC's late lambda lifting on STG.
- [[Garbage Collection]] — Indirection removal, selector thunks, and why thunks hold memory alive.
- [[Pattern Matching Compilation]] — The `case` trees that pointer tags make cheap.
- [[Coverage Checking with Guards and GADTs]] — Why laziness makes some clauses inaccessible rather than redundant.
- [[CPS and ANF]] — The named-intermediate-value form STG arguments follow.
- [[Calling Conventions and ABIs]] — Known calls versus the generic apply path.
- [[Abstract Interpretation]] — The theory behind strictness and demand analysis.
- [[Inlining]] — Why worker/wrapper splits rely on the wrapper being inlined.
- [[Function Specialization]] — Another way GHC turns general code into cheaper code.
- [[Green Threads and Virtual Threads]] — GHC's lightweight threads, which block on black holes.
- [[Effect Types]] — Purity, which laziness pushed Haskell toward.
- [[Reference Counting and Reuse]] — How strict functional languages (Koka, Lean) manage memory without thunks.
- [[Amortized Resource Analysis]] — Static cost bounds, the strict-language counterpart to the space-safety problem.
- [[Stream Fusion and Deforestation]] — Removing intermediate lazy lists altogether (planned note).
- [[Supercompilation]] — Program specialization by driving lazy evaluation at compile time (planned note).
- [[Type Classes and Dictionary Passing]] — The other big source of indirection in GHC-compiled code (planned note).
- [[Graph Reduction and Combinator Compilation]] — The G-machine, TIM and SK combinators that STG grew out of.
- [[Demand Analysis and Worker-Wrapper]] — GHC's demand signatures, CPR and boxity in depth (planned note).
- [[Black Holes and Concurrent Thunk Evaluation]] — The multithreaded black-hole protocol and its recent bugs in depth (planned note).
- [[Environment Machines]] — Krivine's machine and Sestoft's lazy Krivine machine, whose update markers are STG's update frames; push-enter versus eval-apply in OCaml.
- [[Cost Models for the Lambda Calculus]] — Call-by-need's cost theory: sharing keeps lazy rewriting within a constant factor, while call-by-name β can change asymptotic cost.
- [[Interaction Nets and Optimal Reduction]] — Sharing beyond call-by-need: optimal reduction never repeats work inside a copied λ, which thunks cannot promise.
