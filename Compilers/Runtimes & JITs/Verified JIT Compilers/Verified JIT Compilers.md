---
tags:
  - compilers
  - jit
  - formal-methods
  - proof-assistants
  - ebpf
  - deoptimization
  - security
status: complete
sources:
  - https://arxiv.org/pdf/2611.28436
  - https://microsoft.github.io/SafeJIT/
  - https://files.usenix.org/s3fs-public/cdn/osdi20-nelson.pdf
  - https://6826.csail.mit.edu/2020/papers/serval.pdf
  - https://lore.kernel.org/lkml/20200408181229.10909-1-luke.r.nels@gmail.com/T/
  - https://vm-web.pdos.csail.mit.edu/papers/jitk:osdi14.pdf
  - https://aurele-barriere.github.io/papers/corejit.pdf
  - https://aurele-barriere.github.io/papers/fmjit.pdf
  - https://arxiv.org/pdf/1711.03050
  - https://www.cs.utexas.edu/~hovav/dist/icarus.pdf
  - https://www.cs.utexas.edu/~hovav/dist/vera.pdf
  - https://link.springer.com/chapter/10.1007/978-3-031-65627-9_16
  - https://trust2proj.github.io/doc/OOPSLA25.pdf
  - https://2026.splashcon.org/details/oopsla-2026/75/Formalizing-the-Linux-eBPF-Core-ISA-A-Mechanized-Operational-Semantics-and-Its-Real-
  - https://arxiv.org/pdf/2606.24213
  - https://arxiv.org/pdf/2609.26254
  - https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7363179/
  - https://www.cl.cam.ac.uk/~mom22/jit/jit.pdf
  - https://www.cl.cam.ac.uk/~mom22/itp11.pdf
  - https://research.chalmers.se/publication/536303/file/536303_Fulltext.pdf
  - https://www.cs.yale.edu/flint/certikos/publications/smc.pdf
  - https://docs.kernel.org/7.3/arch/riscv/cmodx.html
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Every Output, Not One Output|Every Output, Not One Output]]
    - [[#Safe Is Not the Same as Correct|Safe Is Not the Same as Correct]]
    - [[#Four Things to Prove|Four Things to Prove]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Obligation 1 - The Generator|Obligation 1 - The Generator]]
    - [[#Obligation 2 - Data Becomes Code|Obligation 2 - Data Becomes Code]]
    - [[#Obligation 3 - Guards and Exits|Obligation 3 - Guards and Exits]]
    - [[#Obligation 4 - A Program That Changes While It Runs|Obligation 4 - A Program That Changes While It Runs]]
    - [[#Who Proved What|Who Proved What]]
- [[#Worked Example: One Shift and Three Guards|Worked Example: One Shift and Three Guards]]
- [[#SafeJIT Up Close|SafeJIT Up Close]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A JIT writes machine code while the program runs, and often from input an attacker chose. Proving one right means proving everything it could ever write.*

- **What's different from an ordinary compiler:** the compiler is part of the running program. A proof has to cover the generator, the moment its bytes become executable, and the jump back out when a guess was wrong.
- **Two kinds of theorem.** *Correct* means the JIT computes what the source says. *Safe* means it never crashes or runs wild. They need very different amounts of work, and papers prove one or the other.
- **Kernels came first.** eBPF JITs are small and translate one instruction at a time. Jitterbug checked Linux's and found [16 new bugs in five of them](https://files.usenix.org/s3fs-public/cdn/osdi20-nelson.pdf).
- **Speculation came next.** CoreJIT (2021) [proved in Coq](https://aurele-barriere.github.io/papers/corejit.pdf) that guards and deoptimization keep a program's meaning, whatever the profiler suggests.
- **The new high mark is SafeJIT** (November 2026). It is a small JavaScript engine from Microsoft Research, [proved safe down to the shipped bytes](https://arxiv.org/pdf/2611.28436) on RISC-V and x86-64, including the code it generates.
- **No production JavaScript JIT is verified as a whole.** Slices of Firefox's have been. V8's optimizer has been [[Translation Validation|validated]] one rewrite at a time.

---

## ***The Problem***

---

*A miscompile in an ordinary compiler is a bug in one program. In a browser or a kernel, a JIT bug is a way in.*

[[JIT Compilation]] puts a compiler inside a process that handles untrusted input. Of 19 browser bugs exploited in the wild in 2023, [9 were in JavaScript engines](https://www.cs.utexas.edu/~hovav/dist/icarus.pdf). SafeJIT's author puts the reason [in one sentence](https://arxiv.org/pdf/2611.28436):

> "Their input is chosen by an attacker and their output runs at full native privilege, outside any type system."

A typical browser exploit goes like this. The JIT assumes that a value is an array, and leaves out a check. The attacker passes something else. Now the code reads memory at an address the attacker picked.

The usual defenses don't remove the bug:

| Defense | What it does | What it leaves |
|---|---|---|
| [[Compiler Testing and Fuzzing\|Fuzzing]] | Finds bugs, very well | The ones it didn't find |
| [[JIT Code Memory Protection]] | Stops attackers from writing code pages | Wrong code that the JIT wrote itself |
| [[Software Fault Isolation\|Sandboxing]] | Limits the damage | The bug |

So why not simply reuse a [[Verified Compilers|verified compiler]]? Because those proofs assume two things that a JIT breaks: the program is fixed before it runs, and the compiler is finished by then.

---

## ***Foundations***

---

*Three ideas carry the whole note: quantify over every output, know which theorem you're reading, and split the work into four parts.*

### Every Output, Not One Output

---

*Checking the code a JIT produced today says nothing about the code it will produce tomorrow.*

[[Translation Validation]] checks one input against one output. That works for a build, where a failed check stops the release. A JIT would have to run the check on the user's machine, on every compile, in microseconds.

A verified JIT moves the check to development time. The statement gets a stronger quantifier:

$$
\forall\, i,\; \forall\, s:\quad \mathrm{run}(\mathrm{emit}(i),\, s) \approx \mathrm{step}(i,\, s)
$$

*In words: for every source instruction `i` and every machine state `s`, running the emitted code has the same effect as the instruction itself.*

The first "for every" is the hard one. `emit` is a program with branches, and each combination of operands can take a different path through it.

### Safe Is Not the Same as Correct

---

*Read the theorem before you read the headline.*

| | **Correct** | **Safe** |
|---|---|---|
| Says | The JIT computes what the source program means | The process never does anything illegal: no wild access, no jump into garbage |
| Needs | A formal definition of the source language | Only a model of the machine and the operating system |
| Misses | Whatever the source language's definition got wrong | Wrong answers. `2 + 2 = 5` is perfectly safe |
| Examples | Jitk, Jitterbug, CoreJIT, FM-JIT | SafeJIT, Icarus |

Safety is the weaker statement. It is also the one [an attacker has to break](https://arxiv.org/pdf/2611.28436), and it doesn't need a formal definition of all of JavaScript.

### Four Things to Prove

---

*Each arrow is a place where a JIT can go wrong. Most projects cover one or two.*

```mermaid
flowchart LR
    bc["Bytecode and profile"] -- "1: generator" --> buf["Bytes in a buffer"]
    buf -- "2: becomes code" --> run["Running native code"]
    run -- "3: guard fails" --> interp["Interpreter"]
    interp -- "4: program changes, then re-enter" --> run
```

1. **The generator** emits the right instructions for every input.
2. **Data becomes code.** The bytes are executable, no longer writable, and visible to the processor's instruction fetch.
3. **Exits.** When a guess fails, the interpreter resumes in a state it could have reached by itself.
4. **A moving target.** New code appears while old code is still on the stack.

---

## ***How We Got Here***

---

*First came proofs that code may be data at all. Then kernels, then speculation, and only now a whole engine.*

```mermaid
timeline
    title From self-modifying code to a whole engine
    2007 : Certified self-modifying code
    2010 : Myreen's verified JIT on x86
    2011 : Jitawa, a verified Lisp runtime with a JIT
    2014 : Jitk, packet filters via CompCert
    2018 : sourir, a formal model of deoptimization
    2020 : Jitterbug and JitSynth for eBPF, VeRA for Firefox
    2021 : CoreJIT proves speculation in Coq
    2023 : FM-JIT adds native code, CakeML adds Eval
    2024 : An eBPF JIT for microcontrollers, Icarus for inline caches
    2026 : SafeJIT, a whole engine at the byte level
```

- **2007.** Program logics of the time treated code as fixed. Cai, Shao and Vaynberg proposed to treat it ["uniformly as regular data structure"](https://www.cs.yale.edu/flint/certikos/publications/smc.pdf). They proved a boot loader and programs that generate programs.
- **2010.** Magnus Myreen verified [a JIT for a tiny stack language](https://www.cl.cam.ac.uk/~mom22/jit/jit.pdf) down to 32-bit x86. His model already had an instruction cache that could be out of date. The proof took 4,488 new lines.
- **2011.** Myreen and Jared Davis built [Jitawa](https://www.cl.cam.ac.uk/~mom22/itp11.pdf), 7,500 lines of verified x86 that run a Lisp-based theorem prover. It compiles each function before running it and never speculates.
- **2014.** [Jitk](https://vm-web.pdos.csail.mit.edu/papers/jitk:osdi14.pdf) translated packet filters into one of CompCert's intermediate languages and let CompCert do the rest.
- **2018 to 2023.** A line of work on speculation. [Sourir](https://arxiv.org/pdf/1711.03050) said what a deoptimization point *means*. CoreJIT proved it in Coq. [FM-JIT](https://aurele-barriere.github.io/papers/fmjit.pdf) connected it to real native code.
- **2020.** [Jitterbug](https://files.usenix.org/s3fs-public/cdn/osdi20-nelson.pdf) went to the Linux kernel and stayed: a new JIT, bug fixes and optimizations all went upstream.

---

## ***How It Works***

---

*One section per obligation, each with the project that shows it best.*

### Obligation 1 - The Generator

---

*Kernel JITs translate one instruction at a time. That makes an automatic proof possible.*

[[eBPF]] is the friendly case. The JIT turns each instruction into a short, fixed pattern. There's no profile, no guessing and no deoptimization.

**Jitterbug** uses that. It splits the big theorem into [small ones](https://files.usenix.org/s3fs-public/cdn/osdi20-nelson.pdf):

- the prologue sets things up properly
- each instruction is translated correctly
- the epilogue cleans up

A proof in Lean, done once, says that these pieces together give a correct JIT. Each piece then goes to an [[Bit-Vector Solving and Bit-Blasting|SMT solver]], which searches for a counterexample over all operands and all register values. A typical RV32 instruction takes about a minute. The slowest one, on 64-bit RISC-V, took over two hours.

What it found is a lesson in how these bugs look. Before writing the tool, the authors read six years of fixes: [82 correctness bugs](https://files.usenix.org/s3fs-public/cdn/osdi20-nelson.pdf) in the kernel's five main JITs. Examples:

| Bug | Cause |
|---|---|
| Arm32: shift right by 0 | A zero in that field [means 32](https://lore.kernel.org/lkml/20200408181229.10909-1-luke.r.nels@gmail.com/T/) on Arm |
| RV64: far calls | The offset is split over two instructions, and both parts are signed. That shifts the reachable range, and the check didn't know |
| x86-32: a load | The JIT wrote only 3 bytes of a 6-byte instruction, so the processor swallowed part of the next one |

None of these is a deep mistake. Each one sits in a corner of a processor manual.

**Three other ways to get there:**

- **Reuse a proved compiler.** Jitk and FM-JIT hand their code to [[Verified Compilers|CompCert]]. The proof comes almost free, and so do CompCert's limits. Jitk had [no x86-64](https://vm-web.pdos.csail.mit.edu/papers/jitk:osdi14.pdf) for that reason.
- **Let a solver write the JIT.** [JitSynth](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7363179/) takes an interpreter for each language and searches for the translation, one instruction at a time. The result was 1.82 times slower than Linux's own JIT, and avoided its known bugs. This is close to [[Superoptimization]].
- **Prove a pattern, not a compiler.** For Firefox's [[Inline Caches and Code Patching|inline caches]], **Icarus** merges every stub a generator could emit into [one big program](https://www.cs.utexas.edu/~hovav/dist/icarus.pdf), then checks that. It covered 21 generators and caught six known security bugs, each in under 30 seconds.

### Obligation 2 - Data Becomes Code

---

*At some instant, a buffer of numbers turns into instructions. Three things have to be true at that instant.*

1. The page is **executable**.
2. The page is **not writable** any more (W^X), so nothing can change the code later.
3. The processor **sees the new bytes**, and not old ones from its instruction cache.

The third is the one people forget. Many processors keep instructions in a separate cache that doesn't notice ordinary writes. On RISC-V, Linux even [forbids](https://docs.kernel.org/7.3/arch/riscv/cmodx.html) user programs to use the flush instruction by default. It works only on the current core, and the scheduler may move the program to another. So a JIT has to ask the kernel.

How do proofs treat this?

| Project | Instruction cache | Page permissions |
|---|---|---|
| [Myreen 2010](https://www.cl.cam.ac.uk/~mom22/jit/jit.pdf) | Modeled. Certain jumps refresh it | Fixed |
| [Jitterbug](https://files.usenix.org/s3fs-public/cdn/osdi20-nelson.pdf) | Not modeled, the kernel is trusted to flush | Not modeled |
| [CakeML's Eval](https://research.chalmers.se/publication/536303/file/536303_Fulltext.pdf) | Flushed by unverified C code | Not modeled. The buffer is writable *and* executable |
| [FM-JIT](https://aurele-barriere.github.io/papers/fmjit.pdf) | Part of a trusted C library | Same |
| [SafeJIT](https://arxiv.org/pdf/2611.28436) | Modeled on RISC-V. Left out on x86-64, where one thread always sees its own writes | Modeled per page |

SafeJIT's model is simple enough to explain in full. Every write marks its bytes **dirty**. Fetching a dirty byte is an illegal step, just like reading unmapped memory. Only a flush that *succeeds* cleans them.

The proof then follows ownership, in the style of [[Loop Invariants and Hoare Logic|separation logic]]:

```mermaid
stateDiagram-v2
    [*] --> Writable: mmap
    Writable --> Writable: store marks bytes dirty
    Writable --> ReadExec: mprotect gives up the right to write
    ReadExec --> Clean: flush returned 0
    Clean --> Running: may be fetched
```

After `mprotect`, the right to write is gone for good. So "these bytes are this code" becomes a permanent fact that any number of callers can share. That's a neat trade: because the engine never patches code, the proof [never has to reason about self-modifying code](https://arxiv.org/pdf/2611.28436).

### Obligation 3 - Guards and Exits

---

*An optimizing JIT is wrong on purpose, some of the time. The proof has to show that it always notices.*

[[Deoptimization and Speculation]] explains the mechanism. What a proof has to add is the reason why leaving is harmless.

**CoreJIT's trick is an instruction that acts at random.** It is called [`Anchor`](https://aurele-barriere.github.io/papers/corejit.pdf). When execution reaches it, the program may continue in the fast version *or* drop to the slow one. Nobody says which. The proof shows that both choices give the same visible result.

That splits a hard question in two:

1. **Insert an anchor.** Prove once that jumping out here is always harmless.
2. **Insert a guard behind it.** Now the guard needs no new argument. Whenever it leaves, it does something the anchor was allowed to do anyway.

At the end, the anchors are deleted. They cost nothing at run time.

```text
before                 with anchor              with guard
                       Anchor -> slow@5         Assume x == 3 -> slow@5
y = x * 7              y = x * 7                y = 21
return y               return y                 return 21
```

**The profile isn't trusted.** Feedback can be wrong, or shaped by an attacker, and the theorem still holds. A bad guess costs speed and nothing else. CoreJIT's theorem holds [for any heuristic](https://aurele-barriere.github.io/papers/corejit.pdf), and SafeJIT's [for any claim](https://arxiv.org/pdf/2611.28436) about types in a loop.

**One rule does the damage when it is broken:** nothing visible may happen between the anchor and its guard. Otherwise leaving repeats it. The [[#Worked Example: One Shift and Three Guards|worked example]] shows that.

A safety proof asks for less. SafeJIT shows only that the interpreter [can carry on](https://arxiv.org/pdf/2611.28436) from the state it's given. Whether it is the *right* state is left to tests.

### Obligation 4 - A Program That Changes While It Runs

---

*A compiler proof compares two programs. A JIT keeps changing one of them, with half-finished calls on the stack.*

Proofs like CompCert's step through source and target side by side and show that they stay in matching states. This is a **simulation**. In a JIT, the target is replaced halfway.

CoreJIT answers with **[nested simulations](https://aurele-barriere.github.io/papers/corejit.pdf)**:

- The **outer** one relates the running JIT to the source program. When the JIT optimizes, the source program just waits.
- The **inner** one relates the current version of the code to the original. Each optimization has to supply a new one.

The matching relation must hold at *every* point where the JIT can stop to compile, not only at the start. And it needs a case for a function that was optimized while an old copy of it was still on the stack.

**FM-JIT** adds the next difficulty. Installing code and calling it are side effects, and the language of a proof assistant has none. So the JIT is written [with holes](https://aurele-barriere.github.io/papers/fmjit.pdf) for a few primitives, like "install this code" or "push this value". Each hole gets a specification, and C code fills it at run time. The proof covers everything except the C.

### Who Proved What

---

*Look at the last column first. It says where the proof stops.*

| Project | JIT for | Theorem | Speculation | Ends at |
|---|---|---|---|---|
| [**Myreen**](https://www.cl.cam.ac.uk/~mom22/jit/jit.pdf) | Toy bytecode | Correct | No | x86 machine code |
| [**Jitawa**](https://www.cl.cam.ac.uk/~mom22/itp11.pdf) | Lisp | Correct, or an error message | No | x86-64 machine code |
| [**Jitk**](https://vm-web.pdos.csail.mit.edu/papers/jitk:osdi14.pdf) | Classic BPF | Correct, terminates, bounded stack | No | Assembly text |
| [**Jitterbug**](https://files.usenix.org/s3fs-public/cdn/osdi20-nelson.pdf) | eBPF, in Linux | Correct per instruction | No | A model of the JIT, not its C code |
| [**CertrBPF's JIT**](https://link.springer.com/chapter/10.1007/978-3-031-65627-9_16) | eBPF arithmetic, on Arm microcontrollers | Correct | No | Arm binary, plus C code with one step checked by hand |
| [**CoreJIT**](https://aurele-barriere.github.io/papers/corejit.pdf) | Small IR, Lua subset | Correct | Yes | Its own IR. LLVM is trusted |
| [**FM-JIT**](https://aurele-barriere.github.io/papers/fmjit.pdf) | Same IR | Correct | Guards yes, inserting them no | x86 assembly |
| [**Icarus**](https://www.cs.utexas.edu/~hovav/dist/icarus.pdf) | Firefox inline caches | Safe | Type guards | The macro assembler |
| [**SafeJIT**](https://arxiv.org/pdf/2611.28436) | JavaScript subset | Safe | Yes | The binary itself |

A tenth system belongs beside the table. [CakeML's `Eval`](https://research.chalmers.se/publication/536303/file/536303_Fulltext.pdf) compiles new source at run time with the full verified compiler. It is proved correct and does no profiling, so it's run-time compilation without the guessing.

---

## ***Worked Example: One Shift and Three Guards***

---

*A 56-line Python toy of my own. It tries every input instead of proving anything, which works only because the numbers are small.*

**Part 1: the Arm32 shift bug.** A 32-bit machine shifts a 64-bit value right by `k` in three steps:

```text
t  = lo >> k
lo = t | (hi << (32 - k))
hi = hi >> k
```

It looks right for every `k` below 32. But on Arm, a shift field of 0 [means 32](https://lore.kernel.org/lkml/20200408181229.10909-1-luke.r.nels@gmail.com/T/). I built that rule into the toy machine and tried everything:

| Machine | Cases | Wrong shift amounts |
|---|---|---|
| 8-bit words, all inputs | 1,048,576 | Only `k = 0`, for 65,535 of 65,536 values |
| Same, with the fix | 1,048,576 | None |
| 32-bit words, `k` from 1 to 63, 126,000 random values | 126,000 | None, bug not seen |

For `k = 0` on the 32-bit machine, `0x1122334455667788` becomes `0x11223344`. The real fix was to emit nothing at all when `k` is 0.

The last row is the point. Test every amount *except* zero and the JIT looks perfect. You have to think of the zero, and "for every `i`" does that for you.

**Part 2: where may a guard send you?** The slow program has four steps: read `x`, print `x`, compute `y = x * 7`, return `y`. The fast one assumes `x == 3` and returns 21. I tried 16 values of `x`:

| Guard sits | Resumes at | Wrong for |
|---|---|---|
| Before the print | Step 2, the print | 0 of 16 |
| After the print | Step 2, the print | **15 of 16**, prints twice |
| After the print | Step 3 | 0 of 16 |

The guard tests the right thing in all three. Only the *pair* of guard and resume point can be right or wrong. That's why CoreJIT ties each guard to an anchor, and forbids side effects between them.

---

## ***SafeJIT Up Close***

---

*The first proof of this kind for an engine that speculates. Worth knowing for what it covers, and for how the last two bugs were found.*

**The engine** is about 6,800 lines of C for [two processors](https://arxiv.org/pdf/2611.28436): a parser, an interpreter, a garbage collector and a baseline JIT. The language has numbers, strings, arrays, objects and top-level functions. It has no closures, no exceptions and no `eval`. It uses type feedback, inline caches, deoptimization and [[On-Stack Replacement]].

**The theorem,** in words: start the binary with any command line and any files. Then no reachable state is stuck. A crash is a stuck state, so there are no crashes. The statement is about the file that ships, run on a [[Verified Assembly and Machine-Code Proofs|formal model of the processor]]. The C compiler isn't trusted.

**How the generated code fits in.** You can't prove those bytes in advance, because they don't exist yet. So the proof has [two halves](https://arxiv.org/pdf/2611.28436):

1. A model of the JIT, written in Lean. *Everything* it can emit is safe to enter, for any bytecode and any feedback.
2. The machine code of `jit_compile` writes exactly what the model says.

**The price** is [about 502,000 lines of Lean](https://arxiv.org/pdf/2611.28436) in the paper's table (the abstract says 485,000), or 74 lines per line of C. AI agents wrote the engine and the proofs in about four weeks. One researcher set the direction with around 180 prompts.

**The last two bugs were in the assumptions.** The proof had already gone through when an agent built on a different AI model was asked how strong the claim really was. It found [two gaps](https://arxiv.org/pdf/2611.28436):

- **The flush could fail.** The C code used `__builtin___clear_cache`, which throws away the result of the system call. The first model of the machine had no instruction cache at all. Once it did, the proof of the existing code broke, and the code was fixed.
- **Addresses could be too high.** The engine packs pointers into 47 bits (see [[Dynamic Value Representation]]). The model had assumed that all memory lies low enough.

A proof is silent about what its model leaves out. The paper's own conclusion: "The trusted base deserves as much review as the code."

**Is it fast?** On x86-64 the JIT beats its own interpreter by [2.8 to 11.2 times](https://arxiv.org/pdf/2611.28436) on four small programs. That's a baseline JIT, with no optimizing tier.

---

## ***Where It Is Now***

---

*As of December 26, 2026. Kernels use verified pieces. Browsers don't, yet.*

| Area | State |
|---|---|
| **Linux eBPF** | The verified RV32 JIT and Jitterbug's fixes [are upstream](https://files.usenix.org/s3fs-public/cdn/osdi20-nelson.pdf). I found no sign that the kernel re-proves its JITs as they change |
| **eBPF semantics** | A Rocq model of [all 153 sequential instructions](https://2026.splashcon.org/details/oopsla-2026/75/Formalizing-the-Linux-eBPF-Core-ISA-A-Mechanized-Operational-Semantics-and-Its-Real-) appeared at OOPSLA in October 2026, tested against the kernel's own suite. A JIT proof can build on that |
| **Extending the kernel's JIT** | [Kops](https://arxiv.org/pdf/2606.24213) (June 2026) adds instructions like *rotate* in pairs: a plain eBPF version for the verifier, and a native one. Lean proves that the two agree |
| **Solana** | A 2025 paper proves [the arithmetic part](https://trust2proj.github.io/doc/OOPSLA25.pdf) of its x86-64 JIT and leaves the rest open |
| **Browsers** | Icarus and [VeRA](https://www.cs.utexas.edu/~hovav/dist/vera.pdf) each proved a slice of Firefox. VeRA found a six-year-old bug in the range of `Math.ceil`. Neither covers the optimizer as a whole |
| **Whole engines** | [SafeJIT](https://arxiv.org/pdf/2611.28436), published in November as an open-source research prototype. Version 2 of the paper is from December 8 |

**The bugs haven't stopped.** A September 2026 study counted JIT problems as [6.8% of 2,234 eBPF bug records](https://arxiv.org/pdf/2609.26254) from 2016 to 2025. One, from 2025, came from a mix-up on LoongArch: eBPF's result register and the native one are not the same. A per-instruction proof is made for that.

---

## ***Trade-offs & Open Problems***

---

*The gap between what is proved and what is shipped is mostly the optimizer.*

- **Nobody has proved a fast one.** Verified JITs are baseline JITs or toys. A production optimizer has dozens of passes, [[Sea of Nodes|graph IRs]] and [[Bounds Check Elimination|bounds check elimination]]. SafeJIT keeps every bounds check, and lists removing them [first among its future work](https://arxiv.org/pdf/2611.28436).
- **Safe or correct.** A safe engine may give wrong answers. A correct one needs a formal definition of the language, and for JavaScript that is [[Mechanized Language Specifications|a project of its own]].
- **One thread.** SafeJIT compiles and collects garbage on [a single thread](https://arxiv.org/pdf/2611.28436). Real engines compile in the background, where one core writes code that another will run.
- **Patching.** SafeJIT avoids it. Production engines rewrite [[Inline Caches and Code Patching|inline caches]] and jumps in place, and [[Code Cache Management|throw old code away]]. Both break the "this code never changes" shortcut.
- **Proofs age.** A JIT changes every week. Jitterbug's answer is automation: change the code, run the solver again. SafeJIT's bet is that AI agents repair the proof.
- **Side channels are out of scope.** None of these theorems covers [[Spectre Mitigations in Compilers|speculative execution attacks]] or timing. Jitk's authors also say that they [don't prevent JIT spraying](https://vm-web.pdos.csail.mit.edu/papers/jitk:osdi14.pdf).
- **The check before the JIT matters too.** An eBPF JIT trusts that the kernel's verifier let only good programs through. That verifier is [[Formally Verified OS Components|only partly verified]].

---

## ***Resources***

---

*Start with the CoreJIT paper for the ideas and the SafeJIT paper for the state of the art. The Jitterbug paper has the best collection of real bugs.*

**Whole engines and speculation**
- Ebner, [SafeJIT: A Speculating JIT Engine Verified Down to the Machine Code](https://arxiv.org/pdf/2611.28436), November 2026, and its [browsable proofs](https://microsoft.github.io/SafeJIT/).
- Barrière et al., [Formally Verified Speculation and Deoptimization in a JIT Compiler](https://aurele-barriere.github.io/papers/corejit.pdf), POPL 2021 (CoreJIT).
- Barrière, Blazy and Pichardie, [Formally Verified Native Code Generation in an Effectful JIT](https://aurele-barriere.github.io/papers/fmjit.pdf), POPL 2023 (FM-JIT).
- Flückiger et al., [Correctness of Speculative Optimizations with Dynamic Deoptimization](https://arxiv.org/pdf/1711.03050), POPL 2018 (sourir).

**Kernels and eBPF**
- Nelson et al., [Specification and Verification in the Field](https://files.usenix.org/s3fs-public/cdn/osdi20-nelson.pdf), OSDI 2020 (Jitterbug). Its forerunner [Serval](https://6826.csail.mit.edu/2020/papers/serval.pdf), SOSP 2019, found 15 bugs in the RISC-V and x86-32 JITs.
- Luke Nelson's [fix for the Arm32 shift](https://lore.kernel.org/lkml/20200408181229.10909-1-luke.r.nels@gmail.com/T/), April 2020.
- Wang et al., [Jitk](https://vm-web.pdos.csail.mit.edu/papers/jitk:osdi14.pdf), OSDI 2014.
- Van Geffen et al., [Synthesizing JIT Compilers for In-Kernel DSLs](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC7363179/), CAV 2020 (JitSynth).
- Yuan, Besson and Talpin, [End-to-End Mechanized Proof of a JIT-Accelerated eBPF Virtual Machine for IoT](https://link.springer.com/chapter/10.1007/978-3-031-65627-9_16), CAV 2024.
- Yuan et al., [A Complete Formal Semantics of eBPF for Solana](https://trust2proj.github.io/doc/OOPSLA25.pdf), OOPSLA 2025, and [Formalizing the Linux eBPF Core ISA](https://2026.splashcon.org/details/oopsla-2026/75/Formalizing-the-Linux-eBPF-Core-ISA-A-Mechanized-Operational-Semantics-and-Its-Real-), OOPSLA 2026 (only the abstract page was readable).
- [Kops](https://arxiv.org/pdf/2606.24213), June 2026, and [eBPF Security in the Wild](https://arxiv.org/pdf/2609.26254), September 2026.

**Browsers**
- Smith et al., [Icarus](https://www.cs.utexas.edu/~hovav/dist/icarus.pdf), SOSP 2024.
- Brown et al., [VeRA: Towards a Verified Range Analysis for JavaScript JITs](https://www.cs.utexas.edu/~hovav/dist/vera.pdf), PLDI 2020.

**Code as data**
- Cai, Shao and Vaynberg, [Certified Self-Modifying Code](https://www.cs.yale.edu/flint/certikos/publications/smc.pdf), PLDI 2007.
- Myreen, [Verified Just-In-Time Compiler on x86](https://www.cl.cam.ac.uk/~mom22/jit/jit.pdf), POPL 2010.
- Myreen and Davis, [A Verified Runtime for a Verified Theorem Prover](https://www.cl.cam.ac.uk/~mom22/itp11.pdf), ITP 2011 (Jitawa).
- Sewell et al., [Cakes That Bake Cakes](https://research.chalmers.se/publication/536303/file/536303_Fulltext.pdf), PLDI 2023.
- Linux kernel documentation, [Concurrent Modification and Execution of Instructions for RISC-V](https://docs.kernel.org/7.3/arch/riscv/cmodx.html).

---

## ***Related Notes***

---

*Read JIT Compilation and Deoptimization and Speculation first. Verified Compilers covers the proof techniques that this note bends.*

- [[Simulation Proofs for Compiler Correctness]]: the proof method that these JIT proofs extend.
- [[JIT Compilation]]: how the engines work.
- [[Deoptimization and Speculation]]: guards, frame states and exits in production engines.
- [[JIT Code Memory Protection]]: W^X in practice, and attacks on it.
- [[On-Stack Replacement]] and [[Type Feedback and Value Profiling]]: two parts that SafeJIT includes in its proof.
- [[Inline Caches and Code Patching]]: what Icarus checks, and why patching is hard to prove.
- [[Verified Compilers]]: CompCert and CakeML, which several of these JITs build on.
- [[Verified Assembly and Machine-Code Proofs]]: proving bytes, the method behind SafeJIT.
- [[Translation Validation]]: the check-each-run alternative, with TurboTV for V8.
- [[Compiler Testing and Fuzzing]]: what production JITs rely on today.
- [[Relational Verification and Hyperproperties]]: comparing two programs, the general theory.
- [[Superoptimization]]: search plus proof, as in JitSynth.
- [[Software Fault Isolation]]: living with JIT bugs instead of removing them.
- [[Dynamic Value Representation]]: the pointer packing behind one of SafeJIT's late bugs.
- [[eBPF]] and [[Formally Verified OS Components]]: the kernel side.
