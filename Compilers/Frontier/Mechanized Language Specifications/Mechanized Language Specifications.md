---
tags:
  - compilers
  - frontier
  - semantics
  - specification
  - formal-methods
  - mechanized-semantics
  - executable-semantics
  - rust
  - a-mir-formality
  - minirust
  - webassembly
  - spectec
  - k-framework
  - c-semantics
status: complete
sources:
  - https://goals.rust-lang.org/2026/a-mir-formality.html
  - https://goals.rust-lang.org/2026/executable-spec.html
  - https://goals.rust-lang.org/2026/stabilize-fls-releases.html
  - https://github.com/rust-lang/a-mir-formality
  - https://github.com/rust-lang/goals/issues/122
  - https://nadrieril.github.io/blog/2026/06/16/formal-spec-vision.html
  - https://www.ralfj.de/blog/2022/08/08/minirust.html
  - https://github.com/minirust/minirust
  - https://rustfoundation.org/media/ferrous-systems-donates-ferrocene-language-specification-to-rust-project/
  - https://rust-lang.github.io/fls/background.html
  - https://goals.rust-lang.org/spec/recent-updates.html
  - https://webassembly.org/news/2025-03-27-spectec/
  - https://webassembly.org/news/2025-09-17-wasm-3.0/
  - https://people.mpi-sws.org/~rossberg/papers/Youn, Shin, Lee, Ryu, Breitner, Gardner, Lindley, Pretnar, Xiaojia, Watt, Rossberg - Bringing the WebAssembly Standard up to Speed with SpecTec.pdf
  - https://www.cl.cam.ac.uk/~caw77/papers/mechanising-and-verifying-the-webassembly-specification.pdf
  - https://www.doc.ic.ac.uk/~pg/publications/Rao2025Designing.pdf
  - https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume15/issue06/25241/DagRep.15.6.51/DagRep.15.6.51.pdf
  - https://github.com/sgraf812/spectec-wp
  - https://arxiv.org/html/2608.00639
  - https://fsl.cs.illinois.edu/publications/ellison-2012-thesis.html
  - https://fsl.cs.illinois.edu/publications/hathhorn-ellison-rosu-2015-pldi.html
  - https://fsl.cs.illinois.edu/publications/hildenbrandt-saxena-zhu-rodrigues-daian-guth-moore-zhang-park-rosu-2018-csf.html
  - https://www.cl.cam.ac.uk/~pes20/cerberus/
  - https://github.com/es-meta/esmeta
  - https://www.github.com/tc39/ecma262/actions/workflows/esmeta-typecheck.yml
  - https://github.com/riscv/sail-riscv
  - https://www.w3.org/TR/wasm-core-2/
  - https://users.cs.northwestern.edu/~robby/lightweight-metatheory
  - https://www.cl.cam.ac.uk/~pes20/papers/topic.ott_abstracts.html
  - https://researchr.org/publication/LeeCH07%3A0
  - https://arxiv.org/html/2611.40606
created: 2026-11-28
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Ways to Say What a Program Means|Three Ways to Say What a Program Means]]
    - [[#Paper, Mechanized, Executable|Paper, Mechanized, Executable]]
    - [[#A Spec as an Oracle|A Spec as an Oracle]]
    - [[#Nondeterminism and Undefined Behavior|Nondeterminism and Undefined Behavior]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#One Source, Many Artifacts - SpecTec|One Source, Many Artifacts - SpecTec]]
    - [[#Proving the Spec Sound - WasmCert|Proving the Spec Sound - WasmCert]]
    - [[#Rust - Prose Spec, Runtime Model, Static Model|Rust - Prose Spec, Runtime Model, Static Model]]
    - [[#Rewriting-Logic Semantics - K, C and the EVM|Rewriting-Logic Semantics - K, C and the EVM]]
    - [[#Defining the Range of Allowed Behavior - Cerberus|Defining the Range of Allowed Behavior - Cerberus]]
    - [[#Mechanizing an Existing Prose Spec - ESMeta|Mechanizing an Existing Prose Spec - ESMeta]]
    - [[#Below the Compiler - ISA Specifications|Below the Compiler - ISA Specifications]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A mechanized language specification writes a language's rules as code or proof-assistant definitions instead of only English. Once the spec runs, it can check a compiler; once it is in a proof assistant, people can prove things about the language itself.*

- **What it is.** The syntax, typing rules and run-time behavior of a language, written in a form a machine can check: an interpreter, a set of inference rules in a DSL, or definitions in Rocq, Isabelle or Lean.
- **Why compilers care.** An executable spec is a **test oracle**: run a program on the spec and on the compiler and compare. It is also the ground truth that [[Verified Compilers]], [[Translation Validation]] and [[Verified Lifting]] need before they can say "correct".
- **Where it already works.** WebAssembly 3.0 is "the first version of the standard that has been produced with the new SpecTec tool chain", which turns one formal source into LaTeX, English prose, an interpreter and prover definitions ([WebAssembly CG, Sep 2025](https://webassembly.org/news/2025-09-17-wasm-3.0/)). The JavaScript standard runs an ESMeta type check on every pull request ([tc39/ecma262 Actions](https://www.github.com/tc39/ecma262/actions/workflows/esmeta-typecheck.yml)). P4 conditionally adopted P4-SpecTec in March 2026 ([arXiv 2608.00639](https://arxiv.org/html/2608.00639)).
- **Rust's version (late 2026).** Three layers: the prose FLS (donated by Ferrous Systems, released within six weeks of each stable Rust), **MiniRust** for run-time behavior, and **a-mir-formality** for types, traits and borrow checking. A 2026 goal is building the missing piece: desugaring surface Rust into those two models end to end ([executable-spec goal](https://goals.rust-lang.org/2026/executable-spec.html)).
- **The hard parts.** Nondeterminism and undefined behavior, keeping the spec readable, and keeping it in step with a language that changes every six weeks.

## ***The Problem***
---
*Most languages are defined by an English document plus "whatever the main compiler does". Neither can be run, tested or proved against, so disagreements surface as bugs years later.*

A language standard is a promise about what every program means. Written in English, that promise has three weaknesses:

| Weakness | What goes wrong | Example from the sources |
|---|---|---|
| **Ambiguity** | Two careful readers, or two compilers, reach different answers | ISO C leaves important questions open and "doesn't always match how real systems code behaves" ([Cerberus](https://www.cl.cam.ac.uk/~pes20/cerberus/)) |
| **Inconsistency** | Rules contradict each other, or the type system is unsound | The draft Wasm spec let a well-typed program get stuck; Watt's Isabelle proof found it ([CPP 2018](https://www.cl.cam.ac.uk/~caw77/papers/mechanising-and-verifying-the-webassembly-specification.pdf)) |
| **Not testable** | No program can ask the spec "what should this print?" | Rust's Reference "is written in English, so it is hard to make precise and cannot be tested directly against programs" ([executable-spec goal](https://goals.rust-lang.org/2026/executable-spec.html)) |

The fallback, "the reference implementation is the spec", is worse. It fixes every compiler bug as the language's meaning, and it gives no way to tell a bug from a feature.

Papers on semantics have the same problem. When the Racket team re-built the models of nine ICFP 2009 papers in PLT Redex, they found mistakes in **all nine** ([Klein et al., POPL 2012](https://users.cs.northwestern.edu/~robby/lightweight-metatheory)). If peer-reviewed rules for small calculi are wrong that often, a hand-written spec for a whole industrial language certainly is.

Compilers need a spec in three places:

- **Testing.** Differential testing needs an oracle. Without one, [[Compiler Testing and Fuzzing]] can only compare compilers with each other and must avoid programs with [[Undefined Behavior and Compiler Semantics|undefined behavior]].
- **Verification.** "This compiler is correct" means "it preserves the source semantics". A [[Verified Compilers|verified compiler]] needs that semantics as a formal object.
- **Language design.** New features ([[Flow-Sensitive Borrow Checking|Polonius]], [[View Types and Place-Based Lifetimes|view types]]) are easier to argue about when they can be added to a model and tested before rustc implements them.

## ***Foundations***
---
*Three styles of semantics, three levels of formality, and two ideas, oracles and undefined behavior, cover almost everything in this area.*

### Three Ways to Say What a Program Means

| Style | What it defines | Typical tool | Strength |
|---|---|---|---|
| **Operational** (small-step) | How a program steps, one reduction at a time | Wasm spec, MiniRust, K, Redex | Runs as an interpreter; easy to test |
| **Axiomatic / type rules** | Which programs are well-formed, via inference rules | Typing rules in SpecTec, a-mir-formality judgments | Directly gives a checker; supports soundness proofs |
| **Denotational** | A mathematical object for each program | Less common for full industrial languages | Compositional reasoning |

Most mechanized specs for real languages are **operational plus typing rules**. Type soundness ties the two together:

$$
\textbf{Progress: } \vdash e : \tau \implies e \text{ is a value, or } e \to e' \text{ for some } e'
\qquad
\textbf{Preservation: } \vdash e : \tau \;\wedge\; e \to e' \implies \vdash e' : \tau
$$

*In plain English: a well-typed program is never stuck, and taking a step never breaks its type.* Watt's Isabelle proof of exactly these two properties is what found Wasm's spec bugs ([CPP 2018](https://www.cl.cam.ac.uk/~caw77/papers/mechanising-and-verifying-the-webassembly-specification.pdf)).

A small worked example, Wasm's `select`. The typing rule says it takes two values of one type and an `i32` condition:

$$
\frac{}{C \vdash \texttt{select} : [t\ t\ \texttt{i32}] \to [t]}
$$

*In plain English: under any context, `select` pops a condition and two same-typed values and pushes one value of that type* (see the [W3C Core Specification](https://www.w3.org/TR/wasm-core-2/)). The reduction rule picks the first value when the condition is nonzero. In SpecTec's plain-ASCII source, from the PLDI 2024 paper's Figure 2 ([Youn et al.](https://people.mpi-sws.org/~rossberg/papers/Youn,%20Shin,%20Lee,%20Ryu,%20Breitner,%20Gardner,%20Lindley,%20Pretnar,%20Xiaojia,%20Watt,%20Rossberg%20-%20Bringing%20the%20WebAssembly%20Standard%20up%20to%20Speed%20with%20SpecTec.pdf)):

```
rule Step_pure/select-true:
  val_1 val_2 (CONST I32 c) (SELECT) ~> val_1  -- if c =/= 0
```

That one line is the formal rule, the typeset rule and the input from which SpecTec writes the English sentence in the spec.

### Paper, Mechanized, Executable

"Formal" covers several different things. The useful distinction is what a machine can do with the spec.

| Level | Machine can... | Example |
|---|---|---|
| **Prose** | Nothing; humans read it | Rust Reference, FLS, ISO C, ECMA-262 as written |
| **Paper formal** | Typeset it | Inference rules in a LaTeX paper |
| **Executable** | Run programs on it | MiniRust's interpreter, KCC, Cerberus, Redex models |
| **Mechanized** | Type-check the rules, prove theorems about them | WasmCert-Isabelle and WasmCert-Rocq, the Standard ML internal language in Twelf |
| **Both** | Run it and prove things about it, from one source | SpecTec (interpreter plus prover backends), Sail (emulator plus Isabelle, Rocq and Lean) |

The trend in 2024 to 2026 is the last row: one source of truth that is readable, executable and provable.

### A Spec as an Oracle

An executable spec answers one question per program: *what are the allowed results?* That is enough for differential testing:

```mermaid
flowchart LR
    P[Test program] --> S[Executable spec]
    P --> C[Production compiler]
    S --> A["Allowed results<br/>(or: undefined)"]
    C --> R[Observed result]
    A --> D{Observed in allowed set?}
    R --> D
    D -- yes --> OK[Pass]
    D -- no --> BUG["Bug in compiler<br/>or in spec"]
```

The last box matters. A mismatch is not automatically the compiler's fault. The Rust FLS says it outright: "Any difference between the FLS and the behavior of the Rust compiler is considered an error on our part" ([FLS background](https://rust-lang.github.io/fls/background.html)). A normative spec says the opposite. Deciding which way each spec points is a governance question, not a technical one.

### Nondeterminism and Undefined Behavior

Two things make "run it on the spec" harder than it sounds.

- **Nondeterminism.** A spec often allows several results: evaluation order, allocation addresses, relaxed-memory outcomes. MiniRust models this with an explicit choice operation, `pick<T>(impl Distribution<T>, fn(T) -> bool) -> Nondet<T>`, interpreted daemonically ([MiniRust README](https://github.com/minirust/minirust)). An interpreter samples one path; proving a compiler correct must cover all of them. For relaxed memory, the Dagstuhl 2025 report notes that exhaustive exploration is infeasible and random execution cannot capture all behaviors ([Dagstuhl 25241](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume15/issue06/25241/DagRep.15.6.51/DagRep.15.6.51.pdf)).
- **Undefined behavior.** A spec for C or unsafe Rust must say which programs have no meaning at all, because compilers optimize on that assumption. MiniRust checks "at each step whether the program has Undefined Behavior", so UB is part of the model ([Jung, 2022](https://www.ralfj.de/blog/2022/08/08/minirust.html)). Hathhorn, Ellison and Roșu's C11 semantics "does not just give meaning to correct programs, but also rejects undefined programs"; doing so nearly doubled its size ([PLDI 2015](https://fsl.cs.illinois.edu/publications/hathhorn-ellison-rosu-2015-pldi.html)). See [[Undefined Behavior and Compiler Semantics]] and [[Memory Models and Pointer Provenance]].

## ***How We Got Here***
---
*The ideas are old; what changed is tooling. First proofs about small calculi, then executable semantics of whole languages, then standards bodies adopting mechanized specs as the source of truth.*

```mermaid
timeline
    title Mechanized language specifications
    2007 : Standard ML internal language mechanized in Twelf (POPL)
         : Ott - one metalanguage, output to LaTeX, Coq, HOL
    2012 : Redex models of nine ICFP papers - all had errors
         : Ellison's complete executable C semantics in K
    2015 : C11 undefinedness semantics in K (PLDI)
    2018 : Watt mechanizes Wasm in Isabelle, finds spec bugs
         : KEVM - executable EVM semantics in K
    2019 : Cerberus pointer provenance models (POPL)
    2021 : Two mechanisations of Wasm 1.0 (FM)
    2022 : MiniRust announced
    2024 : SpecTec paper (PLDI)
    2025 : Wasm CG adopts SpecTec (March)
         : FLS donated to the Rust Project (March)
         : Wasm 3.0 produced with SpecTec (September)
    2026 : P4 conditionally adopts P4-SpecTec (March)
         : Rust executable-spec goal accepted
```

| Year | Milestone | Why it mattered |
|---|---|---|
| 2007 | Lee, Crary and Harper formalize an internal language with "equivalent expressive power to Standard ML" in LF and machine-check its type safety in Twelf ([POPL 2007](https://researchr.org/publication/LeeCH07%3A0)) | First mechanized safety proof at the scale of a real language |
| 2007, 2010 | **Ott** compiles one definition into Coq, HOL and Isabelle/HOL code, LaTeX and OCaml boilerplate ([Sewell et al., JFP 2010](https://www.cl.cam.ac.uk/~pes20/papers/topic.ott_abstracts.html)) | The "one source, many outputs" idea SpecTec later took to a standard |
| 2012 | Klein et al. rebuild nine ICFP 2009 papers in Redex and find mistakes in all of them ([POPL 2012](https://users.cs.northwestern.edu/~robby/lightweight-metatheory)) | Argued lightweight executable models cost about as much as typesetting in LaTeX |
| 2012 | Ellison's "first complete formal semantics of the C programming language" in K passes "99.2% of 776" GCC torture tests ([thesis](https://fsl.cs.illinois.edu/publications/ellison-2012-thesis.html)) | Showed a whole messy industrial language could be executable |
| 2015 | Extended to detect all 77 categories of C11 core-language undefinedness ([PLDI 2015](https://fsl.cs.illinois.edu/publications/hathhorn-ellison-rosu-2015-pldi.html)) | A semantics that rejects bad programs, not just runs good ones |
| 2018 | Watt's Isabelle mechanization of Wasm finds three soundness errors in the draft spec, all fixed ([CPP 2018](https://www.cl.cam.ac.uk/~caw77/papers/mechanising-and-verifying-the-webassembly-specification.pdf)) | Proof before standardization, not after |
| 2018 | KEVM: "an executable formal specification of the EVM's bytecode stack-based language", evaluated on the official Ethereum tests ([CSF 2018](https://fsl.cs.illinois.edu/publications/hildenbrandt-saxena-zhu-rodrigues-daian-guth-moore-zhang-park-rosu-2018-csf.html)) | Industrial use where bugs cost money |
| 2022 | Ralf Jung announces MiniRust, a reference interpreter for Rust's run-time semantics written in "pseudo Rust" ([blog](https://www.ralfj.de/blog/2022/08/08/minirust.html)) | A spec Rust programmers can read |
| 2024 | SpecTec (PLDI): a DSL for Wasm's rules with LaTeX, prose and interpreter backends ([Youn et al.](https://people.mpi-sws.org/~rossberg/papers/Youn,%20Shin,%20Lee,%20Ryu,%20Breitner,%20Gardner,%20Lindley,%20Pretnar,%20Xiaojia,%20Watt,%20Rossberg%20-%20Bringing%20the%20WebAssembly%20Standard%20up%20to%20Speed%20with%20SpecTec.pdf)) | Formal rules become the authoring format |
| 2025 | Wasm CG adopts SpecTec in March ([webassembly.org](https://webassembly.org/news/2025-03-27-spectec/)); Ferrous Systems donates the FLS to the Rust Project ([Rust Foundation](https://rustfoundation.org/media/ferrous-systems-donates-ferrocene-language-specification-to-rust-project/)) | Standards bodies take ownership |

## ***How It Works***
---
*Each project below shows one approach: generate everything from one formal source, prove the spec sound, layer an executable model under a prose spec, use a general semantic framework, or mechanize a prose spec after the fact.*

### One Source, Many Artifacts - SpecTec

SpecTec is "a domain-specific language for writing Wasm's syntax and semantics as a single source of truth", with rules written "almost as they occur in the spec, but in plain, readable ASCII" ([webassembly.org, Mar 2025](https://webassembly.org/news/2025-03-27-spectec/)). The post stresses: "SpecTec is *not* AI. Instead, it is a meticulously designed translation process."

```mermaid
flowchart LR
    SRC["SpecTec source<br/>(ASCII rules)"] --> EL["EL<br/>external language AST"]
    EL -- "type and dimension check,<br/>elaborate" --> IL["IL<br/>binders, types explicit"]
    IL -- "IL-to-IL passes" --> IL
    EL --> TEX["LaTeX formal spec"]
    IL --> AL["AL<br/>algorithmic pseudocode"]
    AL --> PROSE["English prose<br/>(Sphinx reST)"]
    AL --> INTERP["Meta-level interpreter<br/>runs the test suite"]
    IL --> PROVER["Prover definitions<br/>(Rocq; Lean, others in progress)"]
    IL --> TESTS["Test generation<br/>(WEST, .wast)"]
```

How each stage works, from the PLDI 2024 paper ([Youn et al.](https://people.mpi-sws.org/~rossberg/papers/Youn,%20Shin,%20Lee,%20Ryu,%20Breitner,%20Gardner,%20Lindley,%20Pretnar,%20Xiaojia,%20Watt,%20Rossberg%20-%20Bringing%20the%20WebAssembly%20Standard%20up%20to%20Speed%20with%20SpecTec.pdf)):

- **Frontend.** The source parses into the *External Language* (EL), which mirrors the surface syntax. Type and dimension checking then elaborates EL into the *Internal Language* (IL), where binders, types and subsumption are explicit.
- **Middle end.** IL-to-IL passes infer implicit side conditions and turn partial functions into options.
- **Backends.** LaTeX comes straight from EL. Prose and the interpreter go through the *Algorithmic Language* (AL), a pseudocode-like IR: the prose backend writes the numbered English steps the spec has always had for each instruction, and a meta-level AL interpreter runs Wasm programs.

What it bought them:

| Measure | Number |
|---|---|
| SpecTec encoding of Wasm 2.0 | 2,957 lines |
| Official reST spec it replaces | 5,526 lines |
| Wasm test suite on the meta-interpreter | 49,833 tests in 58 seconds, all applicable passing |
| Historical Wasm 2.0 errors it would have prevented | 3 type errors, 7 prose errors, 3 semantics errors, "numerous" editorial |
| Bugs found in proposals ready for Wasm 3.0 | 10: 2 type, 2 prose, 4 semantics, 2 editorial |

*Source: [Youn et al., PLDI 2024](https://people.mpi-sws.org/~rossberg/papers/Youn,%20Shin,%20Lee,%20Ryu,%20Breitner,%20Gardner,%20Lindley,%20Pretnar,%20Xiaojia,%20Watt,%20Rossberg%20-%20Bringing%20the%20WebAssembly%20Standard%20up%20to%20Speed%20with%20SpecTec.pdf).*

The prose backend is the clever part. Wasm's spec has always had both formal rules and an English algorithm for each instruction, written separately by hand. Generating the English from the rules means the two can no longer drift apart.

### Proving the Spec Sound - WasmCert

A spec can be executable and still wrong. Proving type soundness catches a different class of bug: rules that each look fine but together let a well-typed program crash.

Watt's 2018 Isabelle mechanization covered the core execution semantics and type system: about 700 lines of spec model in an 11,000-line project, with the paper's 46 reduction rules becoming 65 ([CPP 2018](https://www.cl.cam.ac.uk/~caw77/papers/mechanising-and-verifying-the-webassembly-specification.pdf)). Proving progress and preservation exposed three errors in the draft:

| Error | What was wrong | Fix |
|---|---|---|
| **Exception propagation** | A `Trap` could get stuck before reaching the top of the stack, violating progress | Adopted the proposed fix |
| **Return** | `Return` was typed as a "maximal" break, so it was well-typed outside any function | `Label` and `Local` track return arity; `Return` breaks straight out of the call |
| **Host functions** | The invariants hosts had to keep were too weak: "a host function could obey them yet still cause a well-typed program to crash" | That section of the spec was rewritten |

The same work produced *verified executable artifacts*: an interpreter proven sound against the reduction relation and extracted to OCaml, and a type checker proven equivalent to the typing relation, both passing the core conformance tests.

The line continued. *Two Mechanisations of WebAssembly 1.0* (Watt, Rao, Bodin, Pichon-Pharabod and Gardner, FM 2021) followed; Rao's 2025 thesis brought **WasmCert-Coq** (now WasmCert-Rocq) to Wasm 2.0 with "a fully conformant interpreter as its extracted artifact", using *progressful interpreters* (POPL 2025) to cut the number of proofs that break when the spec changes ([Rao, 2025](https://www.doc.ic.ac.uk/~pg/publications/Rao2025Designing.pdf)). Its extracted runtime "now passes the Wasm 2.0 core test suite fully" ([Dagstuhl 25241](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume15/issue06/25241/DagRep.15.6.51/DagRep.15.6.51.pdf)). This is the same kernel-and-extraction pattern described in [[Proof Assistant Kernels]].

### Rust - Prose Spec, Runtime Model, Static Model

Rust has no single spec. It has a layered plan in which prose and executable models each do what they are good at.

```mermaid
flowchart TB
    subgraph Prose["Prose specs (humans, assessors)"]
        REF["Rust Reference<br/>(only authoritative document today)"]
        FLS["FLS<br/>(toolchain qualification)"]
    end
    subgraph Exec["Executable models (machines)"]
        SURF["Surface Rust AST"] --> DES["Desugaring steps<br/>(2026 executable-spec goal)"]
        DES --> FORM["a-mir-formality<br/>types, traits, borrow check"]
        FORM --> MINI["MiniRust<br/>run-time semantics, UB"]
    end
    REF -. "linked, not merged" .- FORM
    MINI --> CMP{"Compare with rustc<br/>on a test suite"}
```

**The FLS (prose, for certification).** The Ferrocene Language Specification is "a document describing aspects of the Rust language for Rust toolchain qualification purposes", created by Ferrous Systems with AdaCore in July 2022 as part of Ferrocene, and donated to the Rust Project in April 2025 ([FLS background](https://rust-lang.github.io/fls/background.html)). It says of itself: "The FLS is not intended to be used as the normative specification of the Rust language." The plan at donation was that "both the FLS and the Rust Reference will be utilized to form the official Rust Specification" ([Rust Foundation, Mar 2025](https://rustfoundation.org/media/ferrous-systems-donates-ferrocene-language-specification-to-rust-project/)). The 2026 goal is cadence: "Predictable FLS releases within six weeks of each Rust stable release, so safety assessors have a current spec", covering FLS 1.93 through 1.101 ([goal](https://goals.rust-lang.org/2026/stabilize-fls-releases.html)).

**MiniRust (run-time).** Ralf Jung's "cornerstone of my vision for a normative specification of Rust semantics": an idealized, MIR-like core language whose spec "itself is code" in *specr lang*, a fully safe Rust-like pseudo-code. `specr-transpile` turns it into real Rust so the interpreter can be run and tested ([README](https://github.com/minirust/minirust)). It already explains validity invariants and byte representations, pointer provenance, int/pointer casts and padding; at announcement it lacked an aliasing model, unsized types and concurrency ([Jung, 2022](https://www.ralfj.de/blog/2022/08/08/minirust.html)). Its README still says "MiniRust is extremely incomplete!"

**a-mir-formality (static).** "An early-stage experimental project" that "aims to be a complete, authoritative formal model of the Rust MIR", written in Rust and run with `cargo test --all` ([README](https://github.com/rust-lang/a-mir-formality)). Three layers:

| Crate | Role |
|---|---|
| `formality-macros` | Procedural macros such as `#[term]` that generate parsing, pretty-printing and folding boilerplate |
| `formality-core` | Language-independent base: variable binding, the judgment/proof system, fixed points, collections |
| `formality-rust` | The Rust model: `grammar/` (AST), `check/` (entry point `check_all_crates`), `prove/` ([[Trait Solving|trait solving]] and normalization) |

Judgments are written as inference rules inside Rust code, so a typing rule is both readable and executable. An illustrative sketch of the idea, not the project's exact syntax:

```text
// illustrative only: a rule "a shared borrow of place p has type &'a T"
rule (borrow-shared)
  env |- p : T
  env |- 'a outlives-loans-of p
  -------------------------------
  env |- &'a p : &'a T
```

Progress reports on the tracking issue: it simulates NLL and Polonius alpha borrow checking; it has an initial codegen module that "converts a-mir-formality expressions to minirust"; a converter from formality programs back to real Rust "has uncovered a number of discrepancies with Rust"; and 2026 work added `&mut` support, a passing test for NLL Problem Case #3, and feature gates so the model can cover nightly features ([rust-lang/goals#122](https://github.com/rust-lang/goals/issues/122)). The Polonius goal wants a formal borrow-checker model here as an oracle for rustc; see [[Flow-Sensitive Borrow Checking]].

**The missing middle: surface Rust to the models.** The 2026 goal *End-to-End Executable Rust Specification* (contact Nadrieril, formality champion Niko Matsakis) fills the gap between surface syntax and the two models with "successive desugarings", delivered as an mdbook in literate Rust ([goal](https://goals.rust-lang.org/2026/executable-spec.html)):

1. AST and grammar, adapted from the Reference.
2. Desugaring steps, each with English explanation and before/after examples.
3. a-mir-formality runs its checks and maps into MiniRust.
4. MiniRust interprets the program.

Sections are marked *authoritative* or *non-authoritative*, and non-authoritative paths warn when exercised. The catch: method resolution and autoderef need type information, so desugaring and a-mir-formality must interleave rather than run as a clean pipeline. Nadrieril's June 2026 vision post goes further: type inference and trait solving would be *excluded* from the authoritative spec ("any valid choice is accepted"), borrow checking checked rather than computed, and the whole spec eventually consulted instead of the Reference ([blog, Jun 2026](https://nadrieril.github.io/blog/2026/06/16/formal-spec-vision.html)).

### Rewriting-Logic Semantics - K, C and the EVM

The **K framework** takes a different route: a general semantic engine. You write a language's configuration and rewrite rules once, and K derives an interpreter, debugger, model checker and other analysis tools from them. Ellison's C semantics generated interpreters, debuggers, model-checkers and checkers for "memory safety, races, deadlocks, and undefined behavior" ([thesis](https://fsl.cs.illinois.edu/publications/ellison-2012-thesis.html)). The C11 extension "is capable of detecting examples of all 77 categories of core language undefinedness", though "the amount of semantic infrastructure and effort required to achieve this was unexpectedly high" ([PLDI 2015](https://fsl.cs.illinois.edu/publications/hathhorn-ellison-rosu-2015-pldi.html)). That executable C semantics (KCC) is one of the UB oracles [[Compiler Testing and Fuzzing|Csmith-style test reduction]] relies on.

KEVM applied the same framework to Ethereum bytecode and used it to verify two ERC20 token implementations against the ERC20 specification ([CSF 2018](https://fsl.cs.illinois.edu/publications/hildenbrandt-saxena-zhu-rodrigues-daian-guth-moore-zhang-park-rosu-2018-csf.html)).

### Defining the Range of Allowed Behavior - Cerberus

Cambridge's **Cerberus** models a large part of C, aiming for a "clear, consistent, and unambiguous semantics for C" ([Cerberus](https://www.cl.cam.ac.uk/~pes20/cerberus/)). Two design choices make it a good oracle:

- **It defines a set, not one answer.** "Cerberus precisely defines the range of allowed behaviour, not just that of some specific implementation." Its web interface can explore small programs interactively, randomly or *exhaustively*.
- **It elaborates into a small Core language.** Thread-local semantics go through Core, and Core's dynamics can be linked with different memory object models. That is how one front end supported the PVI and PNVI provenance models discussed in [[Memory Models and Pointer Provenance]] and the WG14 drafts N2577 and N3005.

The front end is reused by verifiers: CN (separation-logic refinement types, POPL 2023) and RefinedC both build on it.

### Mechanizing an Existing Prose Spec - ESMeta

JavaScript went the other way: keep the prose, mechanize it automatically. ECMA-262 writes each algorithm as numbered English steps in a regular style. **ESMeta** "extracts a mechanized specification from a given version of ECMAScript/JavaScript specification (ECMA-262)", compiles it to an IR (IRES), and derives an interpreter that runs Test262, a type checker for the spec itself, a conformance-test synthesizer and a "double debugger" that steps through spec algorithms and JavaScript together ([ESMeta](https://github.com/es-meta/esmeta)).

The type checker is in production: tc39/ecma262 runs an `esmeta-typecheck` workflow on pull requests, with over a thousand runs and runs as recent as 22 November 2026 ([Actions](https://www.github.com/tc39/ecma262/actions/workflows/esmeta-typecheck.yml)). The spec editors never write formal rules; a spec change that breaks the types of an algorithm fails CI.

### Below the Compiler - ISA Specifications

The same idea one level down: the **Sail** RISC-V model is "a formal specification of the RISC-V architecture", covering instruction formats, encoders, decoders and semantics. It "has been adopted by RISC-V International", compiles to a C++ emulator that can boot Linux, FreeBSD and seL4, generates Isabelle, Rocq and Lean definitions, and emits documentation snippets ([sail-riscv](https://github.com/riscv/sail-riscv)). ISA specs like this are what verified instruction selectors and lifters check against; see [[Instruction Selection]] and [[Verified Lifting]]. Proofs about compiled programs rest on them too; see [[Verified Assembly and Machine-Code Proofs]].

x86-64 long lacked a comparable model. **sail-x86** (November 2026) covers 4,043 of the 4,218 instructions in Intel's manual, boots Linux, and was compared with real AMD and Intel chips in about 140,000 tests on each. It turned up an error in the manual's pseudocode for shifts by zero, which Intel has since corrected ([Ueyama & Shinagawa](https://arxiv.org/html/2611.40606)).

## ***Where It Is Now***
---
*As of 28 November 2026: WebAssembly is fully spec-generated, P4 is following, JavaScript type-checks its prose spec in CI, and Rust is assembling an executable spec from three separate projects that are not yet connected end to end.*

| Language | State (late 2026) | Source |
|---|---|---|
| **WebAssembly** | Wasm 3.0 is "the first version of the standard that has been produced with the new SpecTec tool chain" (CG, Sep 2025). Some sections (numeric primitives, text format) were still hand-written at adoption, to be converted after 3.0. A Rocq backend existed as a prototype in mid 2025; a Lean 4 backend on a fork now generates a Lean model "from every file of `specification/wasm-3.0`", used with an adequacy proof against the Talos interpreter on a fragment | [Wasm 3.0](https://webassembly.org/news/2025-09-17-wasm-3.0/); [SpecTec adopted](https://webassembly.org/news/2025-03-27-spectec/); [Dagstuhl 25241](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume15/issue06/25241/DagRep.15.6.51/DagRep.15.6.51.pdf); [spectec-wp](https://github.com/sgraf812/spectec-wp) |
| **P4** | P4-SpecTec mechanizes P4 v1.2.5 with "algorithmic inference rules" that run directly as a type checker and interpreter; found 24 bugs (9 spec patches, 15 confirmed p4c bugs). Conditionally adopted by the P4 Language Design Working Group as "the official P4 specification authoring toolchain" as of March 2026, pending docs, a tutorial, CI and a dual-maintenance transition | [arXiv 2608.00639](https://arxiv.org/html/2608.00639) |
| **JavaScript** | ESMeta type check runs on ecma262 pull requests (latest runs 19 to 22 Nov 2026, all passing) | [tc39/ecma262 Actions](https://www.github.com/tc39/ecma262/actions/workflows/esmeta-typecheck.yml) |
| **Rust: FLS** | 2026 goal accepted: FLS N within six weeks of Rust N, for 1.93 to 1.101. Two 2025H2 spec goals (keeping the FLS up to date, expanding the Reference) are marked "Will not complete" | [FLS cadence goal](https://goals.rust-lang.org/2026/stabilize-fls-releases.html); [spec updates](https://goals.rust-lang.org/spec/recent-updates.html) |
| **Rust: a-mir-formality** | 2026 goal: document status, find a path to completion, experiment with linking it into an experimental Reference, maybe form a types-team subteam. The Reference stays "user-friendly text"; merging the formal rules into the main Reference "is not expected" | [a-mir-formality goal](https://goals.rust-lang.org/2026/a-mir-formality.html) |
| **Rust: executable spec** | Goal accepted (tracking rust-lang/goals#749); first chapter and "baby desugarings" demoed; asks for one full-time contributor for a year, not yet funded. The goal page notes an LLM wrote part of the demo tooling and the temporary MiniRust mapping | [executable-spec goal](https://goals.rust-lang.org/2026/executable-spec.html) |
| **C** | Cerberus and K's C semantics remain research tools; Cerberus's front end underpins the CN and RefinedC verifiers | [Cerberus](https://www.cl.cam.ac.uk/~pes20/cerberus/) |
| **RISC-V** | Sail model adopted by RISC-V International; prover outputs for Isabelle, Rocq and Lean | [sail-riscv](https://github.com/riscv/sail-riscv) |
| **x86-64** | sail-x86, a research model with 96% of Intel's instruction list (Nov 2026); floating-point arithmetic and multiprocessor behavior are outside it | [arXiv 2611.40606](https://arxiv.org/html/2611.40606) |

Two patterns stand out:

1. **SpecTec is becoming a reusable tool, not a Wasm tool.** P4-SpecTec reuses its meta-language with redesigned backends, the second industrial language to do so.
2. **AI shows up at the edges.** The Wasm team insists SpecTec is not AI; Rust's executable-spec demo used an LLM for tooling only; the verified Polonius work in [[Flow-Sensitive Borrow Checking]] had proofs "generated by an agentic AI under human guidance". The spec text itself stays human-written in every case.

## ***Trade-offs & Open Problems***
---
*Formal specs cost effort, can be harder to read, and still have to be right. The open questions are nondeterminism, maintenance velocity and who wins when spec and compiler disagree.*

| Trade-off | One side | Other side |
|---|---|---|
| **Readability vs precision** | Prose is what users and safety assessors read | Rules can be tested and proved. Rust keeps both: the Reference stays "user-friendly text" and a-mir-formality holds "the more precise formalism" ([goal](https://goals.rust-lang.org/2026/a-mir-formality.html)). SpecTec avoids the choice by generating the prose |
| **Executable vs complete** | An interpreter must pick one path | A spec must allow all of them; random runs miss relaxed-memory outcomes ([Dagstuhl 25241](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume15/issue06/25241/DagRep.15.6.51/DagRep.15.6.51.pdf)) |
| **General framework vs custom DSL** | K gives many tools from one definition | Effort was "unexpectedly high" for C undefinedness ([PLDI 2015](https://fsl.cs.illinois.edu/publications/hathhorn-ellison-rosu-2015-pldi.html)); SpecTec stays close to how the standard already reads |
| **Normative vs descriptive** | A normative spec can call the compiler wrong | The FLS treats any difference from rustc as its own error ([FLS](https://rust-lang.github.io/fls/background.html)) |
| **Spec algorithms vs any valid answer** | Spelling out inference and trait search makes the spec runnable | Nadrieril proposes excluding them from the authoritative spec, with reference implementations only for executability ([blog](https://nadrieril.github.io/blog/2026/06/16/formal-spec-vision.html)) |

Open problems:

- **Keeping up.** Rust ships every six weeks. Both 2025H2 spec goals for keeping the FLS current and expanding the Reference ended "Will not complete", and the executable-spec goal is unfunded ([spec updates](https://goals.rust-lang.org/spec/recent-updates.html); [goal](https://goals.rust-lang.org/2026/executable-spec.html)). For Wasm, keeping backends current and extending SpecTec to threads "may be onerous" ([Dagstuhl 25241](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume15/issue06/25241/DagRep.15.6.51/DagRep.15.6.51.pdf)).
- **Concurrency and the outside world.** Wasm threads and shared functions, GC finalizers, and the JavaScript and WASI boundaries are all listed as open in the Dagstuhl report. MiniRust started without concurrency or an aliasing model. Most specs cover a single closed program: Nadrieril's vision explicitly defers std, crate dependencies and FFI.
- **Proofs that survive change.** Every spec edit breaks proofs. Progressful interpreters are one answer for WasmCert ([Rao, 2025](https://www.doc.ic.ac.uk/~pg/publications/Rao2025Designing.pdf)); generating prover definitions from the spec source is another, but SpecTec's prover backends were still in progress in 2025.
- **Spec bugs vs compiler bugs.** An oracle disagreement needs a human to decide which side is wrong. The formality-to-Rust converter that "uncovered a number of discrepancies with Rust" is useful precisely because the answer is not obvious ([goals#122](https://github.com/rust-lang/goals/issues/122)).
- **Who uses it.** A mechanized spec pays off only if compilers and verifiers consume it: as a fuzzing oracle, a [[Translation Validation]] target or the source semantics for a [[Verified Compilers|verified compiler]]. Outside Wasm and ISA models, that link is still thin.

## ***Resources***
---
*Primary sources first: the Rust goals and repos, the SpecTec paper and announcements, and the founding papers of each approach.*

**Rust**
- [a-mir-formality 2026 goal](https://goals.rust-lang.org/2026/a-mir-formality.html), [repository](https://github.com/rust-lang/a-mir-formality), [tracking issue #122](https://github.com/rust-lang/goals/issues/122).
- [End-to-End Executable Rust Specification (2026 goal)](https://goals.rust-lang.org/2026/executable-spec.html) and Nadrieril's [formal spec vision](https://nadrieril.github.io/blog/2026/06/16/formal-spec-vision.html), June 2026.
- [Announcing MiniRust](https://www.ralfj.de/blog/2022/08/08/minirust.html), Ralf Jung, 2022; [MiniRust repository](https://github.com/minirust/minirust).
- [FLS background](https://rust-lang.github.io/fls/background.html); [Rust Foundation on the FLS donation](https://rustfoundation.org/media/ferrous-systems-donates-ferrocene-language-specification-to-rust-project/), Mar 2025; [Stabilize FLS release cadence (2026 goal)](https://goals.rust-lang.org/2026/stabilize-fls-releases.html); [spec goal updates](https://goals.rust-lang.org/spec/recent-updates.html).

**WebAssembly**
- [Bringing the WebAssembly Standard up to Speed with SpecTec](https://people.mpi-sws.org/~rossberg/papers/Youn,%20Shin,%20Lee,%20Ryu,%20Breitner,%20Gardner,%20Lindley,%20Pretnar,%20Xiaojia,%20Watt,%20Rossberg%20-%20Bringing%20the%20WebAssembly%20Standard%20up%20to%20Speed%20with%20SpecTec.pdf), Youn et al., PLDI 2024.
- [SpecTec has been adopted](https://webassembly.org/news/2025-03-27-spectec/), Rossberg, Mar 2025; [Wasm 3.0 completed](https://webassembly.org/news/2025-09-17-wasm-3.0/), Sep 2025.
- [Mechanising and Verifying the WebAssembly Specification](https://www.cl.cam.ac.uk/~caw77/papers/mechanising-and-verifying-the-webassembly-specification.pdf), Watt, CPP 2018.
- [Designing and Maintaining an Efficient WebAssembly Mechanisation](https://www.doc.ic.ac.uk/~pg/publications/Rao2025Designing.pdf), Rao, PhD thesis, 2025.
- [Dagstuhl Seminar 25241: Utilising and Scaling the WebAssembly Semantics](https://drops.dagstuhl.de/storage/04dagstuhl-reports/volume15/issue06/25241/DagRep.15.6.51/DagRep.15.6.51.pdf), June 2025.
- [spectec-wp](https://github.com/sgraf812/spectec-wp): Lean model generated from the Wasm 3.0 SpecTec sources.

**Other languages and tools**
- [P4-SpecTec](https://arxiv.org/html/2608.00639), Lee et al., KAIST, 2026.
- [A Formal Semantics of C with Applications](https://fsl.cs.illinois.edu/publications/ellison-2012-thesis.html), Ellison, 2012; [Defining the Undefinedness of C](https://fsl.cs.illinois.edu/publications/hathhorn-ellison-rosu-2015-pldi.html), PLDI 2015; [KEVM](https://fsl.cs.illinois.edu/publications/hildenbrandt-saxena-zhu-rodrigues-daian-guth-moore-zhang-park-rosu-2018-csf.html), CSF 2018.
- [Cerberus](https://www.cl.cam.ac.uk/~pes20/cerberus/), Cambridge.
- [ESMeta](https://github.com/es-meta/esmeta) and its [ecma262 CI workflow](https://www.github.com/tc39/ecma262/actions/workflows/esmeta-typecheck.yml).
- [Sail RISC-V model](https://github.com/riscv/sail-riscv).

**Founding ideas**
- [Run Your Research: On the Effectiveness of Lightweight Mechanization](https://users.cs.northwestern.edu/~robby/lightweight-metatheory), Klein et al., POPL 2012.
- [Ott: Effective Tool Support for the Working Semanticist](https://www.cl.cam.ac.uk/~pes20/papers/topic.ott_abstracts.html), Sewell et al., ICFP 2007 and JFP 2010.
- [Towards a Mechanized Metatheory of Standard ML](https://researchr.org/publication/LeeCH07%3A0), Lee, Crary and Harper, POPL 2007.

## ***Related Notes***
---
*A mechanized spec is the reference point that verification, testing and language design all measure against, so it connects to most of the Frontier area.*

- [[Simulation Proofs for Compiler Correctness]] — What a compiler proof does with the two semantics.
- [[Verified Compilers]] — Need a formal source semantics to prove anything; CompCert and CakeML are the consumers.
- [[Translation Validation]] — Checks each compilation against the semantics instead of proving the compiler once.
- [[Proof Assistant Kernels]] — The trusted checkers that WasmCert, Sail's prover outputs and SpecTec's Rocq and Lean backends rely on.
- [[Flow-Sensitive Borrow Checking]] — Polonius's goal of a formal borrow-checker model in a-mir-formality, and the verified Polonius in Rocq.
- [[View Types and Place-Based Lifetimes]] — Features the Rust roadmap says "need modeling", the kind of design work a-mir-formality is for.
- [[Undefined Behavior and Compiler Semantics]] — Why a spec must say which programs have no meaning; MiniRust and K's C semantics make UB explicit.
- [[Memory Models and Pointer Provenance]] — Cerberus's provenance models and MiniRust's provenance; the hardest part of any C or Rust spec.
- [[Concurrency Memory Models]] — Relaxed memory is where executable specs stop being able to enumerate behaviors.
- [[WebAssembly]] — The language whose standard is now generated by SpecTec.
- [[Compiler Testing and Fuzzing]] — Executable specs as oracles; KCC as the UB filter in test-case reduction.
- [[Verified Lifting]] and [[Instruction Selection]] — Consumers of ISA specifications like Sail.
- [[Type Systems and Inference]] — Progress and preservation; why trait solving and inference may be left out of an authoritative spec.
- [[Lexing and Parsing]] — The grammar chapter every spec starts with, adapted in Rust's case from the Reference.
- [[Dependent and Refinement Types]] — Mechanized type theories such as McTT; the same proof techniques at smaller scale.
- [[Formal Methods in Practice]] — The distributed-systems side: TLA+ specs and conformance checking against implementations, the same "spec as oracle" idea for protocols.
- [[Binary Lifting and Decompilation]] — Lifters built from ISA specs such as Arm's ASL, and why instruction semantics are a lifter's trusted base.
- [[Verified Assembly and Machine-Code Proofs]] — What ISA models are for: theorems about the bytes a processor runs, and how the models are tested.
