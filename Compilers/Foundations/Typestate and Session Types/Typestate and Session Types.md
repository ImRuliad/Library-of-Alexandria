---
tags:
  - compilers
  - foundations
  - type-systems
  - typestate
  - session-types
  - multiparty-session-types
  - protocols
  - linear-types
  - rust
  - scala
  - clang
  - java
  - concurrency
status: complete
sources:
  - https://research.ibm.com/publications/typestate-a-programming-language-concept-for-enhancing-software-reliability
  - https://link.springer.com/chapter/10.1007/3-540-57208-2_35
  - https://link.springer.com/doi/10.1007/BFb0053567
  - https://core.ac.uk/download/32330599.pdf
  - https://portal.mardi4nfdi.de/wiki/Publication:2576666
  - https://www.microsoft.com/en-us/research/?p=150228
  - https://www.microsoft.com/en-us/research/publication/typestates-for-objects/
  - https://researchr.org/publication/BierhoffA07
  - https://www.cs.cmu.edu/~aldrich/plaid/
  - https://mrg.cs.ox.ac.uk/publications/multiparty-asynchronous-session-types/
  - https://link.springer.com/chapter/10.1007/978-3-642-15375-4_16
  - https://www.cambridge.org/core/services/aop-cambridge-core/content/view/0985539E5D607AC00FB00FF900BA1C86/S095679681400001Xa.pdf/propositions_as_sessions.pdf
  - https://pcwalton.github.io/_posts/2012-12-26-typestate-is-dead.html
  - https://cliffle.com/blog/rust-typestate/
  - https://doc.rust-lang.org/stable/embedded-book/static-guarantees/typestate-programming.html
  - https://docs.rust-embedded.org/book/static-guarantees/design-contracts.html
  - https://raw.githubusercontent.com/llvm/llvm-project/main/clang/include/clang/Basic/AttrDocs.td
  - https://llvm.googlesource.com/llvm-project.git/+/refs/heads/main/clang/lib/Analysis/Consumed.cpp
  - https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20131021/091340.html
  - https://ppopp22.sigplan.org/details/PPoPP-2022-main-conference/6/Deadlock-Free-Asynchronous-Message-Reordering-in-Rust-with-Multiparty-Session-Types
  - https://github.com/jdmota/java-typestate-checker
  - https://arxiv.org/pdf/2205.06921
  - https://arxiv.org/abs/2112.12693
  - https://popl19.sigplan.org/details/POPL-2019-Research-Papers/77/Exceptional-Asynchronous-Session-Types-Session-Types-without-Tiers
  - https://arxiv.org/abs/2104.00480v1
  - https://github.com/nuscr/nuscr
  - https://arxiv.org/html/2510.08889v1
  - https://pldi26.sigplan.org/details/pldi-2026-papers/80/Typestate-via-Revocable-Capabilities
  - https://popl26.sigplan.org/details/POPL-2026-popl-research-papers/52/A-Synthetic-Reconstruction-of-Multiparty-Session-Types
  - https://arxiv.org/abs/2602.24054
  - https://arxiv.org/abs/2607.21489
  - https://arxiv.org/abs/2606.26386
  - https://goals.rust-lang.org/2026/move-trait.html
created: 2026-11-28
updated: 2026-11-28
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Typestate - The Type Changes as the Program Runs|Typestate - The Type Changes as the Program Runs]]
    - [[#Session Types - A Protocol for a Channel|Session Types - A Protocol for a Channel]]
    - [[#Duality|Duality]]
    - [[#Why Both Need Linearity|Why Both Need Linearity]]
    - [[#Binary Versus Multiparty|Binary Versus Multiparty]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Typestate as a Dataflow Analysis - Clang -Wconsumed|Typestate as a Dataflow Analysis - Clang -Wconsumed]]
    - [[#Typestate as Types - The Rust Pattern|Typestate as Types - The Rust Pattern]]
    - [[#Session Types in a Host Language|Session Types in a Host Language]]
    - [[#Multiparty Session Types - Global Type, Projection, Local Types|Multiparty Session Types - Global Type, Projection, Local Types]]
    - [[#Revocable Capabilities - Typestate on Scala's Capture Checker|Revocable Capabilities - Typestate on Scala's Capture Checker]]
    - [[#The Approaches Side by Side|The Approaches Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Ordinary types say what a value is. Typestate and session types also say what you may do with it next, so the compiler can reject "write after close" or "receive when the protocol says send" before the program runs. Both ideas are decades old; what changed is that affine ownership (Rust) and capability tracking (Scala) finally give mainstream compilers the aliasing control they need.*

- **Typestate** (Strom and Yemini, 1986) refines a type into states and tracks, at compile time, which operations are legal in each. The original paper aimed to catch execution sequences that are syntactically legal but semantically undefined, such as reading an uninitialised variable or using a pointer after its object is freed ([IBM Research](https://research.ibm.com/publications/typestate-a-programming-language-concept-for-enhancing-software-reliability)).
- **Session types** (Honda 1993; Honda, Vasconcelos and Kubo 1998) give a *communication channel* a type that is a whole protocol: send an int, then receive a string, then stop. Each endpoint has the **dual** type of the other, and a well-typed program "never reduces into an error" such as two incompatible endpoints ([Vasconcelos and Yoshida's revisit of the 1998 system](https://core.ac.uk/download/32330599.pdf)).
- **Both need control of aliasing.** If two names point at one file and one closes it, the other still thinks it is open. That is why typestate and session types lean on [[Linear and Uniqueness Types]]: a value whose type changes must not be duplicated.
- **Three ways compilers implement it today:** a flow-sensitive **dataflow analysis** over the CFG (Clang's `-Wconsumed`, the Java Typestate Checker), **types that change by consuming and returning values** (the Rust typestate pattern, Rust session-type libraries such as Ferrite and Rumpsteak), and **capabilities that can be revoked** (the PLDI 2026 extension of Scala's capture checker).
- **As of November 2026:** typestate via revocable capabilities appeared at PLDI 2026 ([PLDI 2026](https://pldi26.sigplan.org/details/pldi-2026-papers/80/Typestate-via-Revocable-Capabilities)); POPL 2026 checked processes directly against a global protocol without projection ([POPL 2026](https://popl26.sigplan.org/details/POPL-2026-popl-research-papers/52/A-Synthetic-Reconstruction-of-Multiparty-Session-Types)); Rust's accepted 2026-2027 goal for `!Forget` types would let a library insist that a value is used up rather than leaked ([Rust goals](https://goals.rust-lang.org/2026/move-trait.html)). Clang still documents its typestate attributes as "in development and are subject to change" ([AttrDocs.td](https://raw.githubusercontent.com/llvm/llvm-project/main/clang/include/clang/Basic/AttrDocs.td)).

## ***The Problem***
---
*Many APIs are state machines in disguise: a file is opened, written and closed; a socket connects before it sends; a server receives a request before it replies. Ordinary types cannot see the state, so misuse compiles and fails at run time, or in production, or never visibly at all.*

A `File` type tells the compiler which methods exist. It does not say which of them are legal *now*:

```text
f = open("log.txt")
f.write("a")
f.close()
f.write("b")      // well-typed, undefined or an exception at run time
```

The same gap shows up in every protocol a program speaks:

| Protocol | Misuse that type checks today | Usual run-time defence |
|---|---|---|
| File or socket lifecycle | write after close, double close, never close | flag in the object, exception, leak |
| Builder or configuration | use before required fields are set | `Option` fields and `unwrap`, validation at `build()` |
| Lock | release twice, access data without holding it | assertions, [[Sanitizers]] (TSan) |
| Hardware peripheral | write to a pin configured as input | silent wrong behaviour |
| Client and server | both sides wait to receive (deadlock), wrong message type, missing reply | timeouts, schema checks, tests |
| Many-party workflow (buyer, seller, shipper) | one party skips a step another depends on | integration tests, tracing, [[Formal Methods in Practice]] on a model |

The run-time defences cost a branch per call, and more importantly find the bug only on the path that hits it. A *static* answer has to solve two problems: tracking which state a value is in at each program point, and making sure nobody holds a stale alias that still believes the old state.

## ***Foundations***
---
*Five ideas carry the topic: typestate as a per-program-point refinement of a type, session types as protocols written as types, duality between the two ends of a channel, the reason both need linear or affine values, and the jump from two parties to many.*

### Typestate - The Type Changes as the Program Runs

*A typestate is a type plus a state. Operations have preconditions (which states they may be called in) and postconditions (which state they leave the value in), and the checker follows the state through the control-flow graph.*

Strom and Yemini defined typestate as a refinement of type that determines which of an object's operations are permitted in a given context, checked at compile time ([IBM Research abstract](https://research.ibm.com/publications/typestate-a-programming-language-concept-for-enhancing-software-reliability)). The abstract lists two payoffs beyond catching misuse: the compiler can insert finalisation at exception points and at program exit, and compiled modules get fully defined execution effects.

The simplest picture is a state machine over a type:

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : open()
    Open --> Open : write(s)
    Open --> Closed : close()
    Closed --> [*]
```

Checking is flow-sensitive. At a join point in the CFG the incoming states may disagree, so the checker needs a rule for merging them. Writing $\mathrm{In}(B)$ for the state of a variable at the start of block $B$:

$$
\mathrm{In}(B) \;=\; \bigsqcap_{P \,\in\, \mathrm{pred}(B)} \mathrm{Out}(P),
\qquad
s \sqcap s = s,\quad s \sqcap s' = \textsf{unknown}\ \text{if } s \ne s'
$$

**In plain English:** if every path into a block agrees on the state, keep it; if they disagree, the checker only knows "unknown", and calling a method that requires a specific state there is an error. This is exactly Clang's rule: `ConsumedStateMap::intersect` sets a variable to `CS_Unknown` when its incoming states differ ([Consumed.cpp](https://llvm.googlesource.com/llvm-project.git/+/refs/heads/main/clang/lib/Analysis/Consumed.cpp)). It is an ordinary forward [[Dataflow Analysis]] on a small lattice.

### Session Types - A Protocol for a Channel

*A session type is the remaining script of a conversation on one channel. Each action consumes the first step of the script, so the channel's type after a send is the rest of the protocol.*

The ESOP 1998 type grammar, as restated by Vasconcelos and Yoshida, has input and output, labelled choice, termination and recursion ([TR 2006](https://core.ac.uk/download/32330599.pdf)). In the now-common notation:

$$
S \;::=\; {!}T.S \;\mid\; {?}T.S \;\mid\; \oplus\{\ell_i : S_i\}_{i\in I} \;\mid\; \&\{\ell_i : S_i\}_{i\in I} \;\mid\; \mathsf{end} \;\mid\; \mu t.S \;\mid\; t
$$

**In plain English:** ${!}T.S$ means "send a value of type $T$, then continue as $S$"; ${?}T.S$ means "receive a $T$, then $S$"; $\oplus$ is *internal* choice (I pick a label and tell you); $\&$ is *external* choice (you pick, I offer every branch); $\mathsf{end}$ closes; $\mu t.S$ is a loop. The 1998 primitives match these one to one: `request`/`accept` to open a session, `k![e]` and `k?(x)` to send and receive, select and branch for choice, and `throw`/`catch` to delegate a whole channel to another process ([TR 2006](https://core.ac.uk/download/32330599.pdf)).

A small ATM-style protocol, from the client's side:

$$
\mathit{Client} = {!}\mathsf{Pin}.\;\&\{\mathsf{ok}: {!}\mathsf{Amount}.{?}\mathsf{Cash}.\mathsf{end},\;\; \mathsf{denied}: \mathsf{end}\}
$$

**In plain English:** send a PIN; then the bank decides between `ok` (send an amount, receive cash, stop) and `denied` (stop).

### Duality

*The two ends of a channel must have mirror-image types. Duality is the type-level statement that every send is matched by a receive and every choice is matched by an offer.*

$$
\overline{{!}T.S} = {?}T.\overline{S}
\qquad
\overline{{?}T.S} = {!}T.\overline{S}
\qquad
\overline{\oplus\{\ell_i:S_i\}} = \&\{\ell_i:\overline{S_i}\}
\qquad
\overline{\&\{\ell_i:S_i\}} = \oplus\{\ell_i:\overline{S_i}\}
\qquad
\overline{\mathsf{end}} = \mathsf{end}
$$

**In plain English:** flip every `!` to `?`, every $\oplus$ to $\&$, and leave the shape alone ([TR 2006](https://core.ac.uk/download/32330599.pdf), which defines the co-type the same way and adds $\overline{\mu t.S} = \mu t.\overline{S}$). If one end is typed $S$ and the other $\overline{S}$, no step can find the peer doing something incompatible. That is the content of the type safety theorem: an error is a channel whose two endpoints are incompatible, or one shared by three or more processes, and a typable program "never reduces into an error" (same source).

Gay and Hole added **subtyping** in 2005 ([Acta Informatica](https://portal.mardi4nfdi.de/wiki/Publication:2576666)): a process that offers more branches, or selects among fewer, can safely stand in for the one the protocol asks for. Subtyping is what lets real code evolve without breaking every peer.

### Why Both Need Linearity

*If a value's type changes, every copy of the value must change with it, which is impossible to track for arbitrary aliases. So the systems forbid copies: the old name dies when the new state is born.*

Consider two aliases `a` and `b` for one file, both typed `Open`. `a.close()` moves the object to `Closed`, but `b`'s type still says `Open`. Two fixes exist:

| Fix | Idea | Used by |
|---|---|---|
| **Linear or affine values** | A stateful value has one owner; a transition consumes it and returns a new value | Rust typestate pattern, Rust session-type crates, Linear Haskell, Idris 2 |
| **Alias tracking** | Allow aliases but track them, and invalidate all of them on a transition | Vault, Fugue, Plaid access permissions, JaTyC, Scala revocable capabilities |
| **Give up soundness** | Track one variable at a time and hope | Clang `-Wconsumed`, many linters |

For session types the link is deeper than an implementation trick. Caires and Pfenning showed in 2010 that session types correspond to propositions of intuitionistic linear logic ([CONCUR 2010](https://link.springer.com/chapter/10.1007/978-3-642-15375-4_16)), and Wadler gave a classical version in which "propositions of classical linear logic correspond to session types" and "Top-level cut elimination corresponds to lack of deadlock" ([Propositions as sessions, JFP 2014](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/0985539E5D607AC00FB00FF900BA1C86/S095679681400001Xa.pdf/propositions_as_sessions.pdf)). Wadler credits Caires and Pfenning with the key twist: "the channel's type changes as communication proceeds", which is typestate for channels.

### Binary Versus Multiparty

*Two-party protocols compose badly into many-party ones: three pairwise-correct conversations can still deadlock as a group. Multiparty session types start from one global description and derive each party's view.*

Honda, Yoshida and Carbone's POPL 2008 paper describes the interactions among all peers as one global scenario, "a shared agreement among communication peers" called a **global type**, and checks each peer by **projecting** it onto that peer, with guarantees of communication safety, progress and session fidelity ([Oxford MRG](https://mrg.cs.ox.ac.uk/publications/multiparty-asynchronous-session-types/)). The projected per-peer types are the **local types**; each is an ordinary session type, so the binary machinery checks each process.

```mermaid
flowchart TB
    G["Global type: Buyer to Seller Title, Seller to Buyer Quote, Buyer to Seller choice of ok or quit"]
    G -->|project onto Buyer| LB["Buyer: !Title. ?Quote. select one of ok, quit"]
    G -->|project onto Seller| LS["Seller: ?Title. !Quote. offer both ok, quit"]
    LB --> PB[Buyer process type-checked]
    LS --> PS[Seller process type-checked]
```

## ***How We Got Here***
---
*Typestate started as a compiler analysis in 1986, session types as a process-calculus type system in 1993, and the two met in the 2000s through linear types. Rust tried built-in typestate, dropped it, and rediscovered it as a library pattern; the 2020s turned session types into libraries and typestate into capability calculi.*

```mermaid
timeline
    title Typestate and session types
    1986 : Strom and Yemini, Typestate (IEEE TSE)
    1993 : Honda, Types for dyadic interaction (CONCUR)
    1998 : Honda, Vasconcelos, Kubo, session primitives and type discipline (ESOP)
    2001 : DeLine and Fähndrich, Vault (PLDI)
    2004 : Fugue, typestates for .NET objects (ECOOP)
    2005 : Gay and Hole, subtyping for session types
    2007 : Bierhoff and Aldrich, modular typestate for aliased objects (OOPSLA)
    2008 : Honda, Yoshida, Carbone, multiparty session types (POPL)
    2009 : Typestate-oriented programming, Plaid (Onward!)
    2010 : Caires and Pfenning, sessions as linear propositions (CONCUR)
    2012 : Rust drops built-in typestate in 0.4
    2013 : Clang consumed analysis
    2014 : Wadler, Propositions as sessions (JFP)
    2019 : Exceptional asynchronous session types in Links (POPL)
    2021 : Idris 2 session types via QTT (ECOOP)
         : Java Typestate Checker (COORDINATION)
    2022 : Ferrite (ECOOP), Rumpsteak (PPoPP)
    2026 : Typestate via revocable capabilities (PLDI)
         : Synthetic multiparty session types (POPL)
```

- **1986, typestate as a compiler analysis.** Strom and Yemini's paper showed how to embed typestate checking in a compiler and reported experience with a high-level language that used it ([IBM Research](https://research.ibm.com/publications/typestate-a-programming-language-concept-for-enhancing-software-reliability)).
- **1993-1998, session types from the π-calculus.** Honda's CONCUR'93 paper gave types to composable structures of two-party interaction, and even derived deadlock freedom for a regular subset ([Springer](https://link.springer.com/chapter/10.1007/3-540-57208-2_35)). The ESOP'98 paper added language-level primitives which, its abstract says, subsume earlier ones such as method invocation and rendezvous ([Springer](https://link.springer.com/doi/10.1007/BFb0053567)). A 2006 report by Vasconcelos and Yoshida later found that a natural generalisation of the delegation rule breaks subject reduction, and repaired the system with Gay and Hole's polarised channel ends ([TR 2006](https://core.ac.uk/download/32330599.pdf)).
- **2001-2007, typestate meets aliasing.** Vault let programmers state that operations "must be performed in a certain order" and enforced statically that "resources cannot be leaked", validated on Windows 2000 kernel-driver protocols ([Microsoft Research](https://www.microsoft.com/en-us/research/?p=150228)). Fugue moved the idea to .NET objects, handling subclassing and virtual dispatch by adapting Vault's linear types for aliasing ([Microsoft Research](https://www.microsoft.com/en-us/research/publication/typestates-for-objects/)). Bierhoff and Aldrich then checked typestate modularly for *aliased* objects ([OOPSLA 2007, pp. 301-320](https://researchr.org/publication/BierhoffA07)).
- **2009-2011, typestate as the object model.** Plaid made typestate the class itself: "the typestate of an object can change over time", tracked by a linear type system built on access permissions ([Plaid](https://www.cs.cmu.edu/~aldrich/plaid/)). The project is now inactive (same page).
- **2010-2014, the logical foundation.** Caires-Pfenning and Wadler tied session types to linear logic, which gave deadlock freedom by construction and a clean target for language design.
- **2012, Rust's U-turn.** Early Rust had typestate predicates attached to types (`File : is_open`), checked with `check`. It was dropped in Rust 0.4 because "in practice, it found little use", and mutating a value's type in place made method resolution depend on the state ([pcwalton, "Typestate is dead"](https://pcwalton.github.io/_posts/2012-12-26-typestate-is-dead.html)). The same post proposed the replacement: phantom-type "branding" plus move semantics, the pattern Rust uses today.
- **2013, typestate in a production compiler.** Chris Wailes added Clang's consumed annotations (`consumable`, `callable_when`, `set_typestate`, `param_typestate`, `return_typestate`) in October 2013, already noting the implementation was "in development" ([cfe-commits r193120](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20131021/091340.html)).
- **2019-2022, session types as libraries.** Links added exceptions to asynchronous session types, the first formal integration of the two ([POPL 2019](https://popl19.sigplan.org/details/POPL-2019-Research-Papers/77/Exceptional-Asynchronous-Session-Types-Session-Types-without-Tiers)); Idris 2 got session types from its quantitative type theory ([ECOOP 2021](https://arxiv.org/abs/2104.00480v1)); Rust got Ferrite and Rumpsteak (below).

## ***How It Works***
---
*Five working designs, from the oldest and least sound to the newest: a dataflow analysis in Clang, the Rust typestate pattern, session types embedded as a library, multiparty projection, and revocable capabilities in Scala. Every example below was compiled here (clang 18.1.3, rustc 1.97.0) and the error text is the compiler's own.*

### Typestate as a Dataflow Analysis - Clang -Wconsumed

*Clang ships an intra-procedural typestate checker driven by attributes on C++ classes. It has three states and is best understood as the dataflow analysis from the Foundations section, run on Clang's CFG.*

Clang describes its consumed attributes as checking "basic resource management properties, specifically for unique objects that have a single owning reference", and warns that "the implementation for these annotations is currently in development and are subject to change" ([AttrDocs.td](https://raw.githubusercontent.com/llvm/llvm-project/main/clang/include/clang/Basic/AttrDocs.td)). The states are fixed: `unconsumed`, `consumed`, `unknown`.

| Attribute | Meaning (from Clang's docs) |
|---|---|
| `consumable(s)` | Marks a class as tracked; `s` is the default state |
| `callable_when("...")` | States in which a method may be called |
| `set_typestate(s)` | Method moves the object to state `s` |
| `return_typestate(s)` | Returned value starts in `s`; on a parameter, its state after the call |
| `param_typestate(s)` | Argument must be in `s`; also the parameter's initial state in the body |
| `test_typestate(s)` | Method returns true if the object is in `s` |

```cpp
#define CONSUMABLE(s)       __attribute__((consumable(s)))
#define CALLABLE_WHEN(...)  __attribute__((callable_when(__VA_ARGS__)))
#define SET_TYPESTATE(s)    __attribute__((set_typestate(s)))
#define RETURN_TYPESTATE(s) __attribute__((return_typestate(s)))
#define PARAM_TYPESTATE(s)  __attribute__((param_typestate(s)))

class CONSUMABLE(unconsumed) File {
public:
  File() RETURN_TYPESTATE(unconsumed);
  void write(const char *s) CALLABLE_WHEN("unconsumed");
  void close() CALLABLE_WHEN("unconsumed") SET_TYPESTATE(consumed);
};

void ok(File &f PARAM_TYPESTATE(unconsumed)) { f.write("hi"); f.close(); }

void bad(bool early) {
  File f;
  if (early) f.close();
  f.write("hi");   // may be closed on one path
  f.close();
}

void worse() {
  File f;
  f.close();
  f.write("hi");   // definitely closed
}
```

`clang++ -std=c++17 -fsyntax-only -Wconsumed`:

```text
file.cpp:19:5: warning: invalid invocation of method 'write' on object 'f' while it is in the 'unknown' state [-Wconsumed]
file.cpp:20:5: warning: invalid invocation of method 'close' on object 'f' while it is in the 'unknown' state [-Wconsumed]
file.cpp:26:5: warning: invalid invocation of method 'write' on object 'f' while it is in the 'consumed' state [-Wconsumed]
```

Three things to read from this:

1. **The join rule is visible.** In `bad`, the `if` leaves `f` consumed on one edge and unconsumed on the other; the merge gives `unknown`, so even the second `close()` is flagged.
2. **Interfaces need annotations.** Without `PARAM_TYPESTATE(unconsumed)`, the same run flagged both calls in `ok` as being in the `unknown` state, because a reference parameter starts unknown. The analysis is intra-procedural, so contracts at function boundaries carry the state across calls ([Consumed.cpp](https://llvm.googlesource.com/llvm-project.git/+/refs/heads/main/clang/lib/Analysis/Consumed.cpp)).
3. **It is not sound under aliasing.** A second pointer to the same `File` is a separate variable with its own state. The analysis also refines states along `if` conditions that call `test_typestate` methods and checks that destructors are callable in the state the object dies in (same source).

The Java Typestate Checker (JaTyC) is the same design for Java with richer protocols: a `@Typestate` annotation attaches a protocol to a class, and the Checker Framework plugin verifies call order, that each object completes its protocol, absence of null-pointer exceptions, and that subclasses respect their superclass's protocol ([JaTyC](https://github.com/jdmota/java-typestate-checker)). Protocol *completion* is the part Clang cannot express: it is the "must close eventually" half that needs linearity rather than affinity.

### Typestate as Types - The Rust Pattern

*Rust has no typestate feature. It gets the effect by making each state a distinct type and each transition a function that consumes the old value and returns a new one. The move checker then does the alias control for free.*

Cliff Biffle's description: the pattern "encodes information about an object's run-time state in its compile-time type", and is "so easy in Rust that it's almost *obvious*", because a move "causes the previous owner to lose access to the value" ([Cliffle, 2019](https://cliffle.com/blog/rust-typestate/)). The usual shape uses a generic state parameter with zero-sized marker types:

```rust
use std::marker::PhantomData;

pub struct Closed;
pub struct Open;

pub struct File<S> { fd: i32, _s: PhantomData<S> }

impl File<Closed> {
    pub fn new() -> Self { File { fd: -1, _s: PhantomData } }
    pub fn open(self, path: &str) -> File<Open> {
        let _ = path;
        File { fd: 3, _s: PhantomData }
    }
}

impl File<Open> {
    pub fn write(&mut self, s: &str) { let _ = (self.fd, s); }
    pub fn close(self) -> File<Closed> { File { fd: -1, _s: PhantomData } }
}
```

Two different mistakes, two different errors (rustc 1.97.0):

```rust
let mut f = File::new().open("log.txt");
f.write("hello");
let closed = f.close();
f.write("again");          // use the old name
```

```text
error[E0382]: borrow of moved value: `f`
25 |     let closed = f.close();
   |                    ------- `f` moved due to this method call
26 |     f.write("again");
   |     ^ value borrowed here after move
```

```rust
let f = f.close();         // rebind the name to the closed file
f.write("again");
```

```text
error[E0599]: no method named `write` found for struct `File<Closed>` in the current scope
   |       ^^^^^ method not found in `File<Closed>`
```

The first error comes from the move checker ([[Linear and Uniqueness Types]]); the second from ordinary method lookup on `File<Closed>`. Together they are typestate. The state costs nothing at run time: `size_of::<File<Open>>()` printed `4`, the size of the `fd` field alone, since `PhantomData` is zero-sized. The Embedded Rust book uses the same idea for GPIO pins (`GpioConfig<ENABLED, DIRECTION, MODE>`, where `set_bit` exists only on an enabled output) and says that "Because we are enforcing our design constraints entirely at compile time, this incurs no runtime cost" ([Embedded Rust book](https://docs.rust-embedded.org/book/static-guarantees/design-contracts.html)).

What the pattern cannot do:

- **Dynamic state.** If which state you are in depends on run-time data (did `open` succeed?), the function must return an enum or `Result` of states, and you are back to matching. Phantom state types cannot be created at run time, so they cannot carry state that varies at run time ([Cliffle](https://cliffle.com/blog/rust-typestate/)).
- **Protocol completion.** Rust is affine: you may drop a `File<Open>` instead of closing it, or `mem::forget` it. Typestate can forbid *wrong* steps but not *missing* ones.
- **Unsafe code** can forge states, which is why the post suggests private fields and sealed state traits (same source).

### Session Types in a Host Language

*A session-typed channel is the typestate pattern applied to a channel endpoint, with duality computed by the type system. A minimal version fits in fifty lines of safe Rust.*

The encoding below follows the classic library design: `Send<T, S>`, `Recv<T, S>` and `End` are phantom types, a trait computes the dual, and each operation consumes `Chan<S>` and returns the channel at the rest of the protocol.

```rust
pub struct Send<T, S>(PhantomData<(T, S)>);
pub struct Recv<T, S>(PhantomData<(T, S)>);
pub struct End;

pub trait HasDual { type Dual; }
impl HasDual for End { type Dual = End; }
impl<T, S: HasDual> HasDual for Send<T, S> { type Dual = Recv<T, S::Dual>; }
impl<T, S: HasDual> HasDual for Recv<T, S> { type Dual = Send<T, S::Dual>; }

impl<T: std::marker::Send + 'static, S> Chan<Send<T, S>> {
    pub fn send(self, v: T) -> Chan<S> { /* push v onto the queue */ }
}
impl<T: 'static, S> Chan<Recv<T, S>> {
    pub fn recv(self) -> (T, Chan<S>) { /* pop and downcast */ }
}
impl Chan<End> { pub fn close(self) {} }

pub fn session<S: HasDual>() -> (Chan<S>, Chan<S::Dual>) { /* two mpsc queues */ }

type Client = Send<u32, Recv<String, End>>;

let (client, server) = session::<Client>();
thread::spawn(move || {
    let (n, server) = server.recv();      // server: Recv<u32, Send<String, End>>
    server.send(format!("got {n}")).close();
});
let (reply, client) = client.send(42).recv();
client.close();                           // prints "got 42"
```

The full file (about 60 lines including the `Chan` struct over two `std::sync::mpsc` queues of `Box<dyn Any>`) compiles and runs. Getting the order wrong is a type error:

```text
error[E0599]: no method named `recv` found for struct `Chan<Send<u32, Recv<String, End>>>` in the current scope
   = note: the method was found for `Chan<Recv<T, S>>`
```

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C: Send u32, Recv String, End
    Note over S: Recv u32, Send String, End
    C->>S: 42
    Note over C: now Recv String, End
    S->>C: got 42
    Note over C,S: both at End, both close
```

And the affine gap is just as visible. Replacing the last two client lines with `let client = client.send(42); drop(client);` **compiles**, and the server thread then panics at run time with `SendError` when it tries to reply. Nothing in Rust's type system says a session must reach `End`.

Production-grade libraries go much further:

- **Ferrite** (Chen and Toninho, ECOOP 2022) embeds the shared session calculus SILL<sub>S</sub> as a "judgmental embedding", where typing rules become functions and a well-typed Rust program is a typing derivation. It supports shared as well as linear sessions, and protocol adherence is "guaranteed statically by the Rust compiler" except for panics. Re-implementing Servo's canvas component in Ferrite exposed a real protocol violation (a match arm returned early without sending a response); most MotionMark benchmarks ran close to the original, with "Put/get image data" about 2x slower ([arXiv](https://arxiv.org/pdf/2205.06921)).
- **Rumpsteak** (Cutner, Yoshida, Vassor, [PPoPP 2022](https://ppopp22.sigplan.org/details/PPoPP-2022-main-conference/6/Deadlock-Free-Asynchronous-Message-Reordering-in-Rust-with-Multiparty-Session-Types)) brings *multiparty* session types to async Rust, and lets a participant **reorder** sends and receives to overlap computation with communication, checked locally by asynchronous subtyping and globally by k-multiparty compatibility. It reports being "around 1.7--8.6x more efficient" than three earlier Rust implementations ([arXiv](https://arxiv.org/abs/2112.12693)).
- **Links** extends asynchronous session types with exceptions, so a failed peer cancels the session cleanly rather than leaving the other side stuck ([POPL 2019](https://popl19.sigplan.org/details/POPL-2019-Research-Papers/77/Exceptional-Asynchronous-Session-Types-Session-Types-without-Tiers)). **Idris 2** gets session types from usage-tracking in its type theory, where "the state of a communication channel changes throughout program execution" ([ECOOP 2021](https://arxiv.org/abs/2104.00480v1)); see [[Dependent and Refinement Types]].

### Multiparty Session Types - Global Type, Projection, Local Types

*In the multiparty setting the protocol is written once, from a bird's-eye view, and a tool derives each party's local type. Each process is then checked against its local type like a binary session.*

The pipeline is compiler-shaped: a front end parses a global protocol, a "projection pass" lowers it to one local type per role, and a back end generates or checks code per role. Scribble-style toolchains do exactly this; **nuscr**, for example, defines global protocols, projects them to local protocols, converts those to communicating finite state machines, and generates OCaml code, though its README says it is not ready for production ([nuscr](https://github.com/nuscr/nuscr)).

Projection is partial. A global type like "Buyer tells Seller ok or quit; then *Shipper* must act differently in each branch" is not projectable if Shipper is never told which branch was taken. Much of the research since 2008 is about accepting more protocols:

| Approach | How a process is checked | Strength | Weakness |
|---|---|---|---|
| Top-down (projection) | Against its projected local type | Compositional, fast | Rejects some safe protocols |
| Bottom-up (model checking) | Compose local types and check the whole system | Accepts more protocols | Not compositional; state explosion |
| Synthetic (POPL 2026) | Directly against the global protocol as a transition system | Compositional and expressive | New; mechanised in Agda, prototype tooling |

The table follows the framing in Castro-Perez, Ferreira and Jongmans, who check each process directly against the global protocol, given as a labelled transition system, with no projection or local types, and ship a prototype VS Code extension ([POPL 2026](https://popl26.sigplan.org/details/POPL-2026-popl-research-papers/52/A-Synthetic-Reconstruction-of-Multiparty-Session-Types)). A July 2026 preprint by Pischke and Yoshida argues the top-down/bottom-up gap closes with precise enough subtyping: "the top-down strategy offers exactly the same typability as the bottom-up system" ([arXiv 2607.21489](https://arxiv.org/abs/2607.21489)).

### Revocable Capabilities - Typestate on Scala's Capture Checker

*The newest design keeps aliasing but makes every state a capability. A transition revokes the capability for the old state, which kills it in every alias at once, and returns a capability for the new one.*

Jia, Liu, He, Deng, Bao and Rompf (PLDI 2026) start from Scala 3's experimental capture checker ([[Capture Checking and Capabilities]]), which is flow-insensitive: capabilities live for a lexical scope. They decouple capability lifetimes from scopes so a function can **receive**, **revoke** and **return** capabilities ([arXiv](https://arxiv.org/html/2510.08889v1)):

| Arrow | Meaning |
|---|---|
| `?=>` | receive a capability implicitly (existing Scala) |
| `=!>` | revoke: the argument capability is killed, and aliases are invalidated through disjointness checks |
| `?<=` | return a capability implicitly, via a transient dependent pair and a type-directed ANF pass ([[CPS and ANF]]) |
| `?=!>?` | all three: a state transition |

```scala
def openImp(f: File): f.IsClosed^ ?=!> f.IsOpen^ = ...
def closeImp(f: File): f.IsOpen^ ?=!> f.IsClosed^ = ...
```

**In plain English:** `closeImp` needs the capability "`f` is open", destroys it, and hands back "`f` is closed". The state is tied to *this* file by the path-dependent type `f.IsOpen`, so closing one file does not touch another. The authors sum it up as "stealing is the flow-sensitive version of borrowing" (same source), echoing [[Flow-Sensitive Borrow Checking]]. Case studies cover files, hand-over-hand table locking (release the table before the row), DOM trees whose typestate is a context-free grammar, and binary session types with recursion. After the change the capture checker's 373-test suite still passed, which the authors read as evidence the extension is "non-invasive" (same source).

### The Approaches Side by Side

*The designs trade soundness, expressiveness and annotation burden differently. Read the columns as "what the compiler promises".*

| Design | Where the state lives | Aliasing | Wrong step caught | Missing step caught | Run-time cost |
|---|---|---|---|---|---|
| Strom-Yemini typestate | Per variable, per program point | Language avoids it | Yes | Finalisation inserted | None |
| Clang `-Wconsumed` | Per variable, CFG dataflow | Ignored (unsound) | Warning | No | None |
| JaTyC (Java) | Per object, protocol automaton | Tracked by the checker | Yes | Yes (protocol completion) | None |
| Rust typestate pattern | In the type parameter | Forbidden by moves | Compile error | No (affine) | None (zero-sized markers) |
| Session-type libraries (Ferrite, Rumpsteak) | In the channel's type | Forbidden by moves | Compile error | No in plain Rust (panics, drops) | Boxing, queues, some dynamic checks |
| Linear-logic sessions (CP/GV, Idris 2) | In the channel's type | Linear | Yes | Yes, plus deadlock freedom | Depends on runtime |
| Revocable capabilities (Scala, PLDI 2026) | In a capability, path-dependent | Allowed, revoked together | Yes | No (capabilities are not linear) | None |

```mermaid
quadrantChart
    title Protocol checking designs
    x-axis Few annotations --> Many annotations
    y-axis Weak guarantee --> Strong guarantee
    quadrant-1 Strong but heavy
    quadrant-2 Strong and light
    quadrant-3 Light and weak
    quadrant-4 Heavy and weak
    Clang Wconsumed: [0.35, 0.2]
    Rust typestate pattern: [0.45, 0.55]
    Rust session crates: [0.7, 0.6]
    JaTyC: [0.6, 0.7]
    Revocable capabilities: [0.5, 0.65]
    Linear logic sessions: [0.8, 0.9]
```

The quadrant positions are this note's judgement from the table above, not measurements.

## ***Where It Is Now***
---
*As of November 2026, typestate is everyday practice in Rust as a library pattern and in a few annotation checkers, session types are mature theory with research-grade libraries, and the frontier is making both work with aliasing, actors, failure and many parties.*

| Area | State (November 2026) | Source |
|---|---|---|
| **Scala** | Typestate via revocable capabilities, a prototype fork of the Scala 3 compiler, published at PLDI 2026 (DOI 10.1145/3808323); covers files, locks, DOM construction and session types | [PLDI 2026](https://pldi26.sigplan.org/details/pldi-2026-papers/80/Typestate-via-Revocable-Capabilities) |
| **Multiparty theory** | POPL 2026 "synthetic" MPST checks processes against a global protocol without projection, mechanised in Agda | [POPL 2026](https://popl26.sigplan.org/details/POPL-2026-popl-research-papers/52/A-Synthetic-Reconstruction-of-Multiparty-Session-Types) |
| **Multiparty theory** | July 2026 preprint: top-down and bottom-up liveness typing accept the same sessions given precise subtyping | [arXiv 2607.21489](https://arxiv.org/abs/2607.21489) |
| **Actors** | Maty (Fowler and Hu, Feb 2026 preprint): an actor language with multiparty session types, a flow-sensitive effect system, several sessions per actor, and Erlang-style supervision; implemented in Scala and evaluated on Savina benchmarks | [arXiv 2602.24054](https://arxiv.org/abs/2602.24054) |
| **New uses of typestate** | PurPL (June 2026 preprint) uses typestate to track which purposes sensitive data may be used for, with states as sets of allowed purposes | [arXiv 2606.26386](https://arxiv.org/abs/2606.26386) |
| **Rust** | Typestate remains a library pattern. The accepted 2026-2027 project goal adds `Move`, `Forget` and `Destruct` auto traits; its motivating case is a scoped-spawn handle whose destructor must run. A `!Forget` type would be the missing half of protocol completion, though the goal page itself does not mention typestate | [Rust goals](https://goals.rust-lang.org/2026/move-trait.html) |
| **C++ (Clang)** | `consumable`, `callable_when` and related attributes still documented as "in development and are subject to change" | [AttrDocs.td](https://raw.githubusercontent.com/llvm/llvm-project/main/clang/include/clang/Basic/AttrDocs.td) |
| **Java** | JaTyC, a Checker Framework plugin; latest listed paper on behavioural up/down casting at ECOOP 2024 | [JaTyC](https://github.com/jdmota/java-typestate-checker) |
| **Tooling** | nuscr projects Scribble-style protocols and generates OCaml, explicitly not production-ready | [nuscr](https://github.com/nuscr/nuscr) |

The pattern across the table: theory is ahead of deployment. No mainstream compiler ships session types as a language feature; the usable forms are libraries in languages with affine or linear values, and capability or annotation checkers bolted onto existing compilers.

## ***Trade-offs & Open Problems***
---
*Every design pays somewhere: in soundness under aliasing, in annotations, in protocol completion, or in run-time machinery. The open problems are the places where a compiler still cannot say "this protocol finishes and nobody deadlocks" about real code.*

- **Aliasing versus expressiveness.** Forbidding aliases (Rust, linear sessions) is sound but rules out shared resources; Ferrite needed a separate *shared* session discipline with acquire/release for that ([arXiv](https://arxiv.org/pdf/2205.06921)). Tracking aliases (Fugue, Plural, revocable capabilities) keeps sharing but adds annotation and analysis cost. Ignoring aliases (Clang) is cheap and unsound.
- **Affine is not linear.** Rust, Scala's capture checker and most host languages let a value be dropped, so "the session reaches `End`" or "the file is closed" is unchecked; the Rust example above compiles, then panics. The Scala paper lists as a limitation that its capabilities are not linear, so it does not restrict how many times or in what order a resource is used ([arXiv](https://arxiv.org/html/2510.08889v1)). Rust's `!Forget` work is one route to closing this ([Rust goals](https://goals.rust-lang.org/2026/move-trait.html)).
- **Failure.** Linear protocols assume the peer is still there. Real systems crash, time out and cancel; integrating exceptions needed a dedicated design in Links ([POPL 2019](https://popl19.sigplan.org/details/POPL-2019-Research-Papers/77/Exceptional-Asynchronous-Session-Types-Session-Types-without-Tiers)), and Maty adds supervision trees ([arXiv 2602.24054](https://arxiv.org/abs/2602.24054)).
- **Deadlock freedom costs expressiveness.** The logical systems get deadlock freedom from cut elimination, but Wadler notes that adding features such as general recursion may reintroduce races and deadlock ([JFP 2014](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/0985539E5D607AC00FB00FF900BA1C86/S095679681400001Xa.pdf/propositions_as_sessions.pdf)). Binary session types alone do not prevent deadlock across several sessions; that is a main reason for multiparty types.
- **Projectability.** Top-down MPST rejects some safe protocols; bottom-up checking scales poorly; both have new answers in 2026 but neither is in a mainstream toolchain yet.
- **Dynamic state and error messages.** When the next state depends on run-time data, every encoding falls back to sums of states, and the errors in library encodings are about phantom types, not protocols (`no method named recv found for struct Chan<Send<u32, ...>>`). Language-level support could report "the protocol expects a send here".
- **Encoding cost.** Library session types need type-level tricks (Ferrite uses type-level lists, lenses, prisms and defunctionalisation to stand in for missing higher-kinded and recursive types) and some run-time machinery; Ferrite's slow case was about 2x ([arXiv](https://arxiv.org/pdf/2205.06921)). Rumpsteak's reordering shows the opposite effect is also possible: types that know the protocol can license *faster* code ([arXiv](https://arxiv.org/abs/2112.12693)).
- **Adoption history is a warning.** Rust removed built-in typestate because "it found little use" ([pcwalton](https://pcwalton.github.io/_posts/2012-12-26-typestate-is-dead.html)), Plaid is inactive ([Plaid](https://www.cs.cmu.edu/~aldrich/plaid/)), and Clang's analysis has been "in development" since 2013 ([r193120](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20131021/091340.html)). The forms that stuck are the ones that reuse a feature the language already has for other reasons (moves, capabilities).

## ***Resources***
---
*Start with Cliffle's post and the Embedded Rust book for the practical pattern, Vasconcelos and Yoshida's report for the core session calculus, Wadler for the logic, Honda-Yoshida-Carbone for multiparty, then the 2026 papers for the frontier.*

- [Typestate: A Programming Language Concept for Enhancing Software Reliability](https://research.ibm.com/publications/typestate-a-programming-language-concept-for-enhancing-software-reliability): Strom and Yemini, IEEE TSE 1986 (DOI 10.1109/TSE.1986.6312929).
- [Types for dyadic interaction](https://link.springer.com/chapter/10.1007/3-540-57208-2_35): Honda, CONCUR'93, LNCS 715, pp. 509-523.
- [Language primitives and type discipline for structured communication-based programming](https://link.springer.com/doi/10.1007/BFb0053567): Honda, Vasconcelos, Kubo, ESOP 1998, LNCS 1381, pp. 122-138.
- [Language Primitives and Type Discipline ... Subject Reduction and Type Safety Theorems](https://core.ac.uk/download/32330599.pdf): Vasconcelos and Yoshida, DI-FCUL TR-06-9, 2006. The clearest statement of the 1998 system, duality and type safety.
- [Subtyping for session types in the pi calculus](https://portal.mardi4nfdi.de/wiki/Publication:2576666): Gay and Hole, Acta Informatica 2005.
- [Enforcing high-level protocols in low-level software](https://www.microsoft.com/en-us/research/?p=150228): DeLine and Fähndrich, PLDI 2001 (Vault).
- [Typestates for objects](https://www.microsoft.com/en-us/research/publication/typestates-for-objects/): DeLine and Fähndrich, ECOOP 2004 (Fugue).
- [Modular typestate checking of aliased objects](https://researchr.org/publication/BierhoffA07): Bierhoff and Aldrich, OOPSLA 2007 (citation page).
- [The Plaid Programming Language](https://www.cs.cmu.edu/~aldrich/plaid/): CMU; links to Typestate-Oriented Programming (Aldrich, Sunshine, Saini, Sparks, Onward! 2009).
- [Session Types as Intuitionistic Linear Propositions](https://link.springer.com/chapter/10.1007/978-3-642-15375-4_16): Caires and Pfenning, CONCUR 2010, LNCS 6269, pp. 222-236.
- [Propositions as sessions](https://www.cambridge.org/core/services/aop-cambridge-core/content/view/0985539E5D607AC00FB00FF900BA1C86/S095679681400001Xa.pdf/propositions_as_sessions.pdf): Wadler, JFP 24(2-3), 2014. CP and GV.
- [Multiparty asynchronous session types](https://mrg.cs.ox.ac.uk/publications/multiparty-asynchronous-session-types/): Honda, Yoshida, Carbone, POPL 2008, pp. 273-284.
- [Typestate is dead](https://pcwalton.github.io/_posts/2012-12-26-typestate-is-dead.html): Patrick Walton, December 2012. Why Rust removed typestate and what replaced it.
- [The Typestate Pattern in Rust](https://cliffle.com/blog/rust-typestate/): Cliff Biffle, June 2019.
- Embedded Rust book: [Typestate Programming](https://doc.rust-lang.org/stable/embedded-book/static-guarantees/typestate-programming.html) and [Design Contracts](https://docs.rust-embedded.org/book/static-guarantees/design-contracts.html) (GPIO pins as typestates).
- Clang: [consumed attribute docs in AttrDocs.td](https://raw.githubusercontent.com/llvm/llvm-project/main/clang/include/clang/Basic/AttrDocs.td) and [Consumed.cpp](https://llvm.googlesource.com/llvm-project.git/+/refs/heads/main/clang/lib/Analysis/Consumed.cpp).
- [Java Typestate Checker (JaTyC)](https://github.com/jdmota/java-typestate-checker): Mota, Giunti, Ravara and others; Checker Framework plugin.
- [Ferrite: A Judgmental Embedding of Session Types in Rust](https://arxiv.org/pdf/2205.06921): Chen and Toninho, ECOOP 2022.
- [Deadlock-free asynchronous message reordering in Rust with multiparty session types](https://arxiv.org/abs/2112.12693): Cutner, Yoshida, Vassor, PPoPP 2022 (Rumpsteak).
- [Exceptional Asynchronous Session Types: Session Types without Tiers](https://popl19.sigplan.org/details/POPL-2019-Research-Papers/77/Exceptional-Asynchronous-Session-Types-Session-Types-without-Tiers): Fowler, Lindley, Morris, Décova, POPL 2019 (Links).
- [Idris 2: Quantitative Type Theory in Practice](https://arxiv.org/abs/2104.00480v1): Brady, ECOOP 2021.
- [nuscr](https://github.com/nuscr/nuscr): Scribble-style multiparty protocol toolkit.
- [Typestate via Revocable Capabilities](https://arxiv.org/html/2510.08889v1): Jia, Liu, He, Deng, Bao, Rompf, PLDI 2026 ([conference page](https://pldi26.sigplan.org/details/pldi-2026-papers/80/Typestate-via-Revocable-Capabilities)).
- [A Synthetic Reconstruction of Multiparty Session Types](https://popl26.sigplan.org/details/POPL-2026-popl-research-papers/52/A-Synthetic-Reconstruction-of-Multiparty-Session-Types): Castro-Perez, Ferreira, Jongmans, POPL 2026.
- [Speak Now: Safe Actor Programming with Multiparty Session Types](https://arxiv.org/abs/2602.24054): Fowler and Hu, 2026 preprint (Maty).
- [Top-down = Bottom-up](https://arxiv.org/abs/2607.21489): Pischke and Yoshida, July 2026 preprint.
- [A Typestate Approach to Purpose-aware Programming](https://arxiv.org/abs/2606.26386): Montas, Dodson, Gollamudi, Cimini, June 2026 preprint (PurPL).
- [Rust project goal: Immobile types and guaranteed destructors](https://goals.rust-lang.org/2026/move-trait.html): 2026-2027.

## ***Related Notes***
---
*Typestate is a dataflow analysis, session types are a type system over channels, and both rest on controlling aliases, so this note touches the type-system, analysis and ownership notes.*

- [[Linear and Uniqueness Types]] — The alias control both ideas depend on; affine versus linear decides whether protocol completion can be checked.
- [[Capture Checking and Capabilities]] — The flow-insensitive base that revocable capabilities extend into typestate.
- [[Flow-Sensitive Borrow Checking]] — Rust's flow-sensitive loans; "stealing is the flow-sensitive version of borrowing".
- [[View Types and Place-Based Lifetimes]] — Strong updates that change a location's type, the same mechanism typestate needs.
- [[Effect Types]] — Maty enforces session types with a flow-sensitive effect system; revocation is a destructive effect.
- [[Dataflow Analysis]] — Clang's consumed analysis is a forward dataflow problem with a three-point lattice.
- [[Abstract Interpretation]] — Typestate states are an abstract domain over object states.
- [[Type Systems and Inference]] — The ordinary types that typestate refines.
- [[Dependent and Refinement Types]] — Idris 2 tracks channel state through quantities in a dependent type theory.
- [[Pointer and Alias Analysis]] — What an analysis-based typestate checker needs to be sound.
- [[Region-Based Memory Management]] — Scoped lifetimes, the flow-insensitive cousin of typestate for memory.
- [[Green Threads and Virtual Threads]] — The concurrency runtimes where session-typed channels and actors run.
- [[Effect Handlers and Delimited Continuations]] — Links built exceptional session types on effect-handler ideas.
- [[CPS and ANF]] — The type-directed ANF pass that returns capabilities in the Scala design.
- [[Sanitizers]] — Run-time detection of the use-after-close and lock misuse that typestate rules out statically.
- [[Mechanized Language Specifications]] — POPL 2026 MPST is mechanised in Agda.
- [[Capability-Safe Code for AI Agents]] — Capabilities, safe mode and information-flow labels as a sandbox for agent-written code.
- [[Formal Methods in Practice]] — Model checking a protocol's design, versus typing the code that implements it.
- [[Amortized Resource Analysis]] — Resource-aware session types, where potential travels with messages, and Nomos's gas bounds for contracts.
- [[Higher-Order Contracts]] — Temporal and trace contracts, which check call-order protocols at run time instead of in the types.
