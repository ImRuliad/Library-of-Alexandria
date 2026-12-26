---
tags:
  - compilers
  - formal-methods
  - machine-code
  - assembly
  - isa-semantics
  - cryptography
  - proof-assistants
status: complete
sources:
  - https://www.amazon.science/blog/trusting-the-bytes-automated-formal-verification-at-the-machine-code-level
  - https://github.com/awslabs/s2n-bignum/blob/main/SOUNDNESS.md
  - https://github.com/awslabs/s2n-bignum
  - https://arxiv.org/pdf/2505.14348
  - https://www.amazon.science/blog/formal-verification-makes-rsa-faster-and-faster-to-deploy
  - https://www.amazon.science/blog/formally-verified-aes-xts-the-first-aes-algorithm-to-join-s2n-bignum
  - https://www.amazon.science/blog/verifying-and-optimizing-post-quantum-cryptography-at-amazon
  - https://github.com/pq-code-package/mlkem-native/blob/main/SOUNDNESS.md
  - https://github.com/pq-code-package/mldsa-native
  - https://arxiv.org/abs/2612.26424
  - https://google-deepmind.github.io/code-verification/
  - https://arxiv.org/html/2611.40606
  - https://arxiv.org/html/2611.28436v1
  - https://arxiv.org/pdf/2609.04043
  - https://arxiv.org/html/2603.14628
  - https://arxiv.org/pdf/2511.11292
  - https://eprint.iacr.org/2024/843
  - https://eprint.iacr.org/2026/2815
  - https://formosa-crypto.org/news/2026-09-30/jasmin-2026.09.0
  - https://www.usenix.org/conference/usenixsecurity17/technical-sessions/presentation/bond
  - https://microsoft.com/en-us/research/uploads/prod/2018/12/popl19-vale.pdf
  - https://cs.adelaide.edu.au/~yval/pdfs/KuepperEGCSTWCCGWY23.pdf
  - https://troll.iis.sinica.edu.tw/by-publ/recent/verify-assembly.pdf
  - https://eprint.iacr.org/2022/1303
  - https://www.cl.cam.ac.uk/~jp622/islaris.pdf
  - https://www.cl.cam.ac.uk/~pes20/sail/sail-popl2019.pdf
  - https://alastairreid.github.io/papers/fmcad2016-trustworthy.pdf
  - https://fsl.cs.illinois.edu/publications/dasgupta-park-kasampalis-adve-rosu-2019-pldi.pdf
  - https://www.cl.cam.ac.uk/~mom22/arm-hoare-logic.pdf
  - https://www.cs.utexas.edu/~hunt/FMCAD/FMCAD12/016.pdf
  - https://www.cs.utexas.edu/~moore/publications/bm96.pdf
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
    - [[#A Bug That a Billion Tests Miss|A Bug That a Billion Tests Miss]]
- [[#Foundations|Foundations]]
    - [[#A Processor as a Function on States|A Processor as a Function on States]]
    - [[#What a Theorem About Bytes Says|What a Theorem About Bytes Says]]
    - [[#When the Manual Says Undefined|When the Manual Says Undefined]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Five Routes to Proved Machine Code|Five Routes to Proved Machine Code]]
    - [[#Route 1 - Prove the Bytes|Route 1 - Prove the Bytes]]
    - [[#Route 2 - Write in a Language Made for Proofs|Route 2 - Write in a Language Made for Proofs]]
    - [[#Route 3 - Check One Program Against Another|Route 3 - Check One Program Against Another]]
    - [[#Route 4 - Split Ranges From Algebra|Route 4 - Split Ranges From Algebra]]
    - [[#Route 5 - Start From the Vendor's Own Model|Route 5 - Start From the Vendor's Own Model]]
    - [[#Two More Properties - Secrets and Memory|Two More Properties - Secrets and Memory]]
- [[#Worked Example: One Schedule Right, One Wrong|Worked Example: One Schedule Right, One Wrong]]
- [[#Who Checks the Model|Who Checks the Model]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Instead of proving that a compiler is right, prove that the bytes it produced are right. Then the compiler and the assembler no longer matter, and the model of the processor matters a great deal.*

- **The idea:** write down what every instruction does, as mathematics. Then a program is just bytes that move a machine from one state to another, and you can prove where it ends up.
- **Why bother:** the fastest cryptography is hand-written or machine-scheduled assembly. No compiler proof covers it, and its bugs are too rare for tests.
- **The workhorse:** AWS's s2n-bignum. By 2025 it held [615 proved routines and 860,000 lines of proof](https://arxiv.org/pdf/2505.14348). Its proofs start from the object file, not from the source.
- **The trick for tuned code:** don't prove it from scratch. Prove a readable version once, then prove that the scheduled version [does the same thing](https://arxiv.org/pdf/2505.14348).
- **What you still trust:** the model of the CPU, the statement of the theorem, and a small proof checker. Timing on real hardware, speculation and faults stay outside.
- **2026 changed the price.** AI agents now write these proofs. Whole compiled programs were done in days, and in December [Signal's library](https://arxiv.org/abs/2612.26424) followed. The bottleneck has moved from writing proofs to reading theorems.

---

## ***The Problem***

---

*A proof about source code stops where the compiler starts. Hand-written assembly never had a source-level proof to begin with.*

Three gaps, all below the source:

| Gap | Example |
|---|---|
| **The compiler is wrong** | Miscompilation. See [[Verified Compilers]] |
| **The compiler is right, but not about what you care about** | An early Kyber implementation avoided branching on secrets. A compiler optimizing for size on x86-64 [put the branch back](https://www.amazon.science/blog/trusting-the-bytes-automated-formal-verification-at-the-machine-code-level). The result was still correct, and no longer secret |
| **There is no compiler** | Multiplication for RSA and elliptic curves is [[Multiword Arithmetic and Montgomery Multiplication\|written in assembly]], because compilers lose the carry flag |

[[Verified Compilers]] close the first gap by proving the compiler. [[Translation Validation]] closes it by comparing input and output on every run. This note is about the third way: **take the final bytes and prove things about them directly**.

### A Bug That a Billion Tests Miss

---

*Why testing isn't enough for this kind of code, in five lines.*

Here is a 256-bit addition with a common mistake:

```c
u64 c = 0;
for (int i = 0; i < 4; i++) {
    u64 s = a[i] + b[i] + c;
    c = s < a[i];            // did it wrap around?
    r[i] = s;
}
```

It looks fine. If the sum wrapped, it is smaller than `a[i]`. But suppose `b[i]` is all ones and `c` is 1. Then `b[i] + c` wraps to zero, `s` equals `a[i]`, and the carry is lost.

I compared it with a correct version (GCC 13, own test):

| Test | Result |
|---|---|
| One billion random inputs | **0 failures** |
| One chosen input: `a = {1, 5}`, `b = {all ones, all ones}` | Wrong. The third limb should be 1 and is 0 |

For one limb the chance is about 1 in $2^{65}$. A billion random tests are $2^{30}$. An attacker who picks the inputs doesn't have to be lucky.

A proof doesn't sample. It covers all $2^{512}$ inputs at once.

---

## ***Foundations***

---

*You need three things: a model of the machine, a way to say "this code does that", and an honest treatment of what the manual leaves open.*

### A Processor as a Function on States

---

*The model is an interpreter for machine code, written in logic.*

A **state** holds everything the program can see: registers, flags, memory and the instruction pointer. A **step** reads the bytes at the instruction pointer, decodes them, and changes the state.

A sketch for one x86 instruction, `adc rax, rbx`:

```text
sum   = rax + rbx + CF          (as plain integers)
rax'  = sum mod 2^64
CF'   = 1 if sum >= 2^64, else 0
rip'  = rip + 3                 (the instruction is 3 bytes long)
... and ZF, SF, OF, PF, AF
```

Everything else stays the same. That last sentence is part of the definition, and it matters.

Do this for every instruction and you have an **ISA model**. How large that gets depends on the ambition:

| Model | Size | Scope |
|---|---|---|
| [Arm v8.5-A in Sail](https://www.cl.cam.ac.uk/~jp622/islaris.pdf) | 113,000 lines | Translated from Arm's own specification |
| [RISC-V in Sail](https://www.cl.cam.ac.uk/~jp622/islaris.pdf) | 14,000 lines | The official one |
| [sail-x86](https://arxiv.org/html/2611.40606) | 28,000 lines | 4,043 of Intel's 4,218 instructions |

**Sail** is a language made for writing such models. From one text it generates [emulators and definitions for proof assistants](https://www.cl.cam.ac.uk/~pes20/sail/sail-popl2019.pdf). See [[Mechanized Language Specifications]] for the same idea applied to programming languages.

### What a Theorem About Bytes Says

---

*Before, after, and what stays untouched. It is Hoare logic, with a processor where the programming language used to be.*

The statement has three parts, as in [[Loop Invariants and Hoare Logic]], plus one:

- **Before (P):** these bytes are in memory at address `pc`, the instruction pointer is `pc`, and the registers point to the inputs.
- **After (Q):** the instruction pointer is at the end, and memory holds the right answer.
- **Frame (F):** only *these* registers and *these* bytes may have changed.

s2n-bignum [defines](https://arxiv.org/pdf/2505.14348) it like this:

$$
\mathrm{ensures}(P, Q, F) \iff \forall s.\; s \in P \Rightarrow s \in \mathrm{eventually}\,\{\, s' \mid s' \in Q \wedge (s, s') \in F \,\}
$$

*In words: from every state that satisfies P, execution always reaches a state that satisfies Q and differs from the start only where F allows.*

And *eventually* has two rules:

1. If $s$ is in $Q$, then $s$ is in $\mathrm{eventually}\,Q$.
2. If $s$ can take a step, and *every* possible next state is in $\mathrm{eventually}\,Q$, then so is $s$.

Two things hide in rule 2. "Can take a step" means the program doesn't get stuck on bytes that aren't an instruction. And because the rules must be applied finitely often, the program has to *arrive*: termination is included.

**The frame is what makes proofs combine.** If a routine promises to touch only its output buffer, the caller knows that everything else survived. Without it, each proof would have to start over from the whole machine.

### When the Manual Says Undefined

---

*Some instructions leave some flags undefined. A sound model says "any value", not the value your chip happens to give.*

Intel leaves the zero flag undefined after `imul`. On my Xeon, `0 × (−1)` gave zero with the zero flag *off*. A program that relied on that would be right on this chip and perhaps wrong on the next one.

That is why rule 2 says **every** next state. The model allows both values, and the proof must work for both. s2n-bignum puts it [this way](https://github.com/awslabs/s2n-bignum/blob/main/SOUNDNESS.md): "proofs are valid regardless of which behavior the hardware exhibits."

This is not a corner case. Of 996 x86-64 mnemonics, [322 leave something undefined](https://fsl.cs.illinois.edu/publications/dasgupta-park-kasampalis-adve-rosu-2019-pldi.pdf). It is the hardware version of [[Undefined Behavior and Compiler Semantics|undefined behavior]], only milder: one value is unknown, but the program stays on the rails.

---

## ***How We Got Here***

---

*Proving machine code is older than most compilers in use. What changed is the quality of the models, then the size of the programs, and last the price.*

```mermaid
timeline
    title From one chip to whole programs
    1990s : Boyer and Yu verify gcc output for the MC68020
    2007 : Myreen and Gordon, Hoare logic on a detailed Arm model
    2012 : Decompilation into logic, used on seL4's binary
    2016 : Arm's specification becomes executable
    2017 : Vale, a proof language for assembly
    2019 : Sail models of Arm and RISC-V boot Linux
    2022 : Islaris reasons directly on vendor models
    2023 : CryptOpt checks searched assembly in Coq
    2024 : Proved RSA assembly in AWS-LC
    2025 : Proved equivalence for scheduled code, constant time
    2026 : AI agents verify xv6, compiled ML-KEM and Signal
```

- **1990s.** Yuan Yu formalized 80% of the user-mode instructions of the Motorola 68020. He then proved the code gcc produced for [21 of the 22 programs](https://www.cs.utexas.edu/~moore/publications/bm96.pdf) in the Berkeley string library.
- **2007 to 2012.** Magnus Myreen and Mike Gordon put a [Hoare logic on a detailed Arm model](https://www.cl.cam.ac.uk/~mom22/arm-hoare-logic.pdf). Then came **decompilation into logic**: a tool turns machine code into a recursive function and proves, for each case, that the two agree. It handled [about 12,000 lines of Arm code](https://www.cs.utexas.edu/~hunt/FMCAD/FMCAD12/016.pdf) from seL4. [[Translation Validation]] tells the rest of that story.
- **2016.** Until then every project wrote its own model from a PDF. After five years of work, Arm's specification could be *run*, on [2.5 billion instructions of Arm's own tests](https://alastairreid.github.io/papers/fmcad2016-trustworthy.pdf). Bugs turned up in the specification, the simulators and the tests.
- **2017 to 2019.** Microsoft's [Vale](https://www.usenix.org/conference/usenixsecurity17/technical-sessions/presentation/bond) made proofs about assembly mostly automatic. Its second version gave [the first correctness proof](https://microsoft.com/en-us/research/uploads/prod/2018/12/popl19-vale.pdf) of an optimized AES-GCM.
- **2024.** AWS shipped proved assembly for RSA that was also [33 to 94% faster](https://www.amazon.science/blog/formal-verification-makes-rsa-faster-and-faster-to-deploy). It broke the assumption that proofs cost speed.

---

## ***How It Works***

---

*Every project answers one question differently: where does the human write, and what connects that to the bytes?*

### Five Routes to Proved Machine Code

---

*The arrows are proofs. What they don't touch, you trust.*

```mermaid
flowchart TB
    spec["Mathematical spec"]
    src["Jasmin or Vale source"]
    ref["Readable or proved version"]
    bytes["Machine-code bytes"]
    model["Model of the CPU"]
    cpu["Real CPU"]
    bytes -- "1: symbolic execution (s2n-bignum)" --> spec
    src -- "2: source proof" --> spec
    bytes -- "2: proved compiler (Jasmin)" --> src
    bytes -- "3: equivalence (CryptOpt, SLOTHY output)" --> ref
    ref --> spec
    bytes -. "runs on" .-> model
    model -. "tested, not proved" .-> cpu
```

| Project | You write | Proof system | What you trust besides the CPU model |
|---|---|---|---|
| [**s2n-bignum**](https://github.com/awslabs/s2n-bignum/blob/main/SOUNDNESS.md) | Assembly and a proof | HOL Light | Its small kernel, OCaml, a reader for object files |
| [**Vale**](https://microsoft.com/en-us/research/uploads/prod/2018/12/popl19-vale.pdf) | Annotated assembly | F\* with Z3 | F\*, Z3, the printer, the layer that connects to C |
| [**Jasmin**](https://arxiv.org/pdf/2511.11292) | A small language close to assembly | EasyCrypt for the program, Rocq for the compiler | Both, plus the printer |
| [**CryptOpt**](https://cs.adelaide.edu.au/~yval/pdfs/KuepperEGCSTWCCGWY23.pdf) | Nothing: it searches | Coq (now Rocq) | Coq and the meaning of the input language |
| [**CryptoLine**](https://troll.iis.sinica.edu.tw/by-publ/recent/verify-assembly.pdf) | Bounds and equations | SMT solver and computer algebra | Both, and a translation script |
| [**Islaris**](https://www.cl.cam.ac.uk/~jp622/islaris.pdf) | A separation-logic spec | Coq with Iris | Isla and an SMT solver |

Whatever prints text is followed by an assembler, which then has to be trusted too. Only routes that start from the object file avoid that.

### Route 1 - Prove the Bytes

---

*Run the program on symbols instead of numbers, then do the mathematics on what comes out.*

Take 128-bit addition. The proof runs the two instructions with letters for the inputs:

| Instruction | What the model gives |
|---|---|
| `add rax, [rcx]` | $s_0 + 2^{64} c_0 = a_0 + b_0$ |
| `adc rdx, [rcx+8]` | $s_1 + 2^{64} c_1 = a_1 + b_1 + c_0$ |

Multiply the second line by $2^{64}$ and add the first. The inner carry $c_0$ appears on both sides and cancels:

$$
(s_0 + 2^{64} s_1) + 2^{128} c_1 = (a_0 + 2^{64} a_1) + (b_0 + 2^{64} b_1)
$$

*In words: the result, plus the final carry, is exactly a + b.*

That is the whole pattern. **Symbolic execution** turns code into equations. Then the person, or an AI, solves them with a proof assistant's help. A long multiplication gives hundreds of such equations instead of two. Loops need an invariant, as always.

Details that make it work in practice:

- **It starts from the bytes.** The proof script contains the machine code as numbers. The framework [checks that they match](https://github.com/awslabs/s2n-bignum) the object file from the build. So neither the assembler nor any text is trusted.
- **Proofs run in continuous integration.** A change can't be merged unless its proof [still passes](https://www.amazon.science/blog/formally-verified-aes-xts-the-first-aes-algorithm-to-join-s2n-bignum).
- **It isn't cheap.** Inverting a number for Curve25519 takes 1,033 instructions and [2,303 lines of proof](https://arxiv.org/pdf/2505.14348). Copying a buffer takes 16 instructions and 180 lines.

Why not hand it all to a solver? Because the hard part is wide multiplication, where solvers do badly. See [[Bit-Vector Solving and Bit-Blasting]].

### Route 2 - Write in a Language Made for Proofs

---

*Give the programmer control over registers and instructions, but keep structured loops and functions, which are far easier to reason about.*

**Jasmin** looks like assembly with `while` loops and named variables. Two proofs meet in the middle:

1. In **EasyCrypt**: the source is correct, and for ML-KEM also [secure](https://eprint.iacr.org/2024/843) as a cryptographic scheme.
2. In **Rocq**: the compiler [preserves meaning](https://arxiv.org/pdf/2511.11292). Since a 2025 result this includes programs that use randomness, so the security proof carries over to the assembly with *the same* bound.

This is a [[Verified Compilers|verified compiler]], but a deliberately modest one. The programmer already chose the instructions, so the compiler can stay simple. Its [September 2026 release](https://formosa-crypto.org/news/2026-09-30/jasmin-2026.09.0) added 64-bit Arm. How it also preserves secrecy is in [[Constant-Time Code Generation]].

**Vale** goes the other way. You write real instructions and add conditions, and a tool generates questions for Z3. The first version drowned the solver in bookkeeping about which register was overwritten when. The fix is worth remembering: a [proved generator](https://microsoft.com/en-us/research/uploads/prod/2018/12/popl19-vale.pdf) executes the state changes itself, so Z3 only sees facts like `x3 == x1 + x2`. Procedures that took more than ten seconds dropped below it.

### Route 3 - Check One Program Against Another

---

*Fast code is unreadable. So prove the readable version, and prove that the fast one is the same.*

Tuned code is reordered so that each instruction starts just when its inputs are ready. Tools now do that: [SLOTHY](https://eprint.iacr.org/2022/1303) takes clean assembly and a model of the chip's pipeline, and a constraint solver finds the order and the registers. See [[Instruction Scheduling]] and [[Superoptimization]].

The output is fast and hopeless to read. AWS had SLOTHY-tuned RSA [in 2024](https://www.amazon.science/blog/formal-verification-makes-rsa-faster-and-faster-to-deploy), and it was up to 120% faster. They held it back, because "verifying the automated scheduling proved to be challenging."

The answer came in 2025, a [Hoare logic for *two* programs](https://arxiv.org/pdf/2505.14348):

- Start both programs in matching states.
- Step through both, using a map that says which instruction went where.
- Show that they end in matching states.
- A transfer theorem then hands the correctness proof of the first program to the second.

They used it on 15 pairs, for up to 38% more speed on field operations. The scheduler itself never has to be trusted.

A second style avoids even that. In mlkem-native the proofs are written so that they [don't depend](https://www.amazon.science/blog/verifying-and-optimizing-post-quantum-cryptography-at-amazon) on instruction order or register names. Re-tune for a new chip, run the same proof again.

**CryptOpt** checks equivalence for code found by random search. It runs both programs symbolically into one shared graph, in which equal expressions get the same node. If the outputs land on the same nodes, the programs agree. It is an [[E-Graphs and Equality Saturation|e-graph]] with most of the machinery removed, because this domain doesn't need it. For P-256 the check takes [about a second](https://cs.adelaide.edu.au/~yval/pdfs/KuepperEGCSTWCCGWY23.pdf). For a 434-bit prime, five minutes.

### Route 4 - Split Ranges From Algebra

---

*Two kinds of question, two kinds of solver.*

Modular arithmetic mixes two worlds. "Does this overflow?" is about bits. "Is the result $a \cdot b$ modulo $p$?" is about polynomials. Solvers for one are bad at the other.

[CryptoLine](https://troll.iis.sinica.edu.tw/by-publ/recent/verify-assembly.pdf) splits them:

- **Ranges** go to a bit-vector solver. This shows that nothing overflows.
- **Equations** go to a computer algebra system. If nothing overflows, each instruction is a plain equation over the integers. The question becomes whether one polynomial follows from the others (*ideal membership*).

The split is fast and mostly automatic. The weak spot was at the entrance: the 2018 version took an execution trace from a debugger and translated it with a script nobody had proved. It also covers only the path that was traced. A [2025 paper](https://eprint.iacr.org/2026/2815) brings the method into Jasmin's proofs, with most of the complicated translation steps certified.

### Route 5 - Start From the Vendor's Own Model

---

*Why write a small model by hand when Arm publishes a complete one? Because complete is enormous.*

In Arm's own model, `add sp, sp, 64` [covers 146 lines in nine functions](https://www.cl.cam.ac.uk/~jp622/islaris.pdf). It has to consider flags, subtraction, and which of several stack pointers is meant. A byte load involves over 2,000 lines.

**Islaris** cuts that down in two moves:

1. **Isla** executes the instruction symbolically and asks an SMT solver which paths are possible here. For that `add`, about a dozen events remain: read the stack pointer, add 64, write it back, move on.
2. A **separation logic** in Coq takes over from there.

The price is that Isla and the solver join the trusted base. For RISC-V the authors could also prove that the short traces match the full model. For Arm the model was too large.

It pays where the odd corners matter: exception handlers, system registers, relocation. One of their examples is the exception handler of Google's pKVM hypervisor, with 49 system registers.

### Two More Properties - Secrets and Memory

---

*A correct answer isn't enough. The code must not leak on the way, and must not read what isn't its own.*

**Secrets.** Add an *event list* to the state. Each load, store and branch [writes an entry](https://arxiv.org/pdf/2505.14348). Then prove:

> Two runs with the same public inputs and different secrets produce the same list.

This compares two runs of one program, so it uses the same logic as Route 3 (more on it in [[Relational Verification and Hyperproperties]]). It adds little when done together with correctness: for the copy routine, [277 lines in place of 180](https://arxiv.org/pdf/2505.14348). What the property does and doesn't promise is in [[Constant-Time Code Generation]].

**Memory.** This one surprises people. s2n-bignum's model is ["a flat byte-addressed array with no notion of 'valid' or 'allocated' addresses"](https://github.com/awslabs/s2n-bignum/blob/main/SOUNDNESS.md). So a correctness proof says that nothing outside the frame was *written*. It says nothing about stray *reads*. A routine that reads past the end of a buffer and ignores the result would pass, and crash on real hardware. That needs its own proof.

Both proofs [now exist](https://github.com/awslabs/s2n-bignum/blob/main/SOUNDNESS.md) for the s2n-bignum functions that AWS-LC uses, on Arm and x86. One sampling routine is the exception: it works on public data, so its timing may vary, and its memory proof is still missing.

---

## ***Worked Example: One Schedule Right, One Wrong***

---

*A 73-line checker of my own in the style of Route 3. It is a toy: it handles five instructions and proves nothing about itself.*

The original adds two 128-bit numbers and moves a pointer:

```asm
mov  rax, [rsi]
mov  rdx, [rsi+8]
add  rax, [rcx]
adc  rdx, [rcx+8]
mov  [rdi], rax
mov  [rdi+8], rdx
add  rsi, 16
```

Two candidates move the pointer update up, between `add` and `adc`:

| | Version B | Version C |
|---|---|---|
| Moved instruction | `lea rsi, [rsi+16]` | `add rsi, 16` |
| Effect on `rsi` | Same | Same |
| Effect on the carry flag | None | **Overwrites it** |

The checker assembles each version, disassembles the object file, and runs it on symbols. Equal expressions share a number, so comparing results is comparing numbers.

```text
B  memory equal: True    rsi equal: True
C  memory equal: False   rsi equal: True    differs at [rdi+8]

original:  sum([rsi+8], [rcx+8], carry([rsi+0], [rcx+0]))
C:         sum([rsi+8], [rcx+8], carry(rsi, 16))
```

It doesn't just say *no*. It shows why: the upper half now adds the carry of the *pointer* addition.

Running both confirms it. With inputs `{all ones, 5}` and `{1, 7}`, the original gives an upper half of 13. Version C gives 12. With random inputs this one fails half the time, so tests would find it. Combine it with the rare carry from [[#A Bug That a Billion Tests Miss|above]] and they wouldn't.

**What the toy skips** is where the real work lies: a proof that the checker is right, overlapping buffers (it assumes that `rdi`, `rsi` and `rcx` don't overlap), loops, and a decoder that nobody had to trust.

---

## ***Who Checks the Model***

---

*The proof is only as good as the description of the chip. That description can't be proved, only tested. And the manual isn't always right.*

**Test it against silicon.** Pick a random instruction and a random state. Run it in the model and on a real processor, then compare. s2n-bignum does this [in continuous integration](https://github.com/awslabs/s2n-bignum/blob/main/SOUNDNESS.md) and calls it "inherently incomplete". [sail-x86](https://arxiv.org/html/2611.40606) ran about 140,000 such tests on an AMD and on an Intel chip. It also boots Linux and Windows 95.

**This finds errors in the manual.** According to Intel's pseudocode, a shift by zero writes no result. The authors of sail-x86 found that real chips still clear the upper half of the register. I could reproduce it:

| Instruction, with `rax = aaaaaaaa55555555` | Result on my Xeon |
|---|---|
| `shl eax, cl` with `cl = 0` | `00000000`55555555 |
| `bsf eax, ecx` with `ecx = 0` | aaaaaaaa55555555, unchanged |

Intel corrected the first in the manual's June 2026 edition. The second is officially undefined, but AMD documents it and [Linux depends on it](https://arxiv.org/html/2611.40606).

**Compare it with another model.** Two teams that read the same manual rarely make the same mistake. Setting s2n-bignum's models against Sail's [turned up differences](https://www.amazon.science/blog/trusting-the-bytes-automated-formal-verification-at-the-machine-code-level) in an Arm load and an x86 shift. No existing proof depended on them.

**What no model here contains:** caches, speculation, interrupts, or the exact time an instruction takes. s2n-bignum [lists them](https://github.com/awslabs/s2n-bignum/blob/main/SOUNDNESS.md) one by one, along with deliberate faults. For speculation see [[Spectre Mitigations in Compilers]]. For cores that run at the same time, see [[Concurrency Memory Models]].

---

## ***Where It Is Now***

---

*As of December 26, 2026. This was a craft for a few dozen specialists. In about nine months it became something AI agents do in days, for programs nobody wrote with proofs in mind.*

| When | What was proved | Size and time |
|---|---|---|
| **March** | [AES-XTS on Arm](https://www.amazon.science/blog/formally-verified-aes-xts-the-first-aes-algorithm-to-join-s2n-bignum), the largest s2n-bignum proof at that point | By specialists |
| **September** | [The xv6 kernel](https://arxiv.org/pdf/2609.04043), from its binary, on the Sail RISC-V model | 8,725 instructions, 1.6 million lines of proof, 102 days |
| **November** | [SafeJIT](https://arxiv.org/html/2611.28436v1), a small JavaScript engine *and the code it generates*, never gets stuck | 485,000 lines, four weeks |
| **December** | [11 compiled binaries](https://www.amazon.science/blog/trusting-the-bytes-automated-formal-verification-at-the-machine-code-level) of ML-KEM and ML-DSA, built with GCC and Clang | At most three days each |
| **December** | [libsignal](https://arxiv.org/abs/2612.26424), compiled by the ordinary Rust compiler | 4 million lines or more |

**The AWS result** is the one that touches compilers most. They took C code, compiled it at several optimization levels, and had an AI agent (Claude) prove each binary. The earlier proofs for one of the two libraries had taken over a year by hand. Then the agent wrote all of ML-KEM as *one* assembly program and proved that too. It runs 1.2 to 1.6 times as fast as the tuned baseline, partly because it ignores function boundaries. Should everyone now verify binaries? Their own answer is "Not yet."

**The Signal result** aims higher. The theorem isn't "this function computes X" but "an attacker who controls the network can't read the messages", about unmodified library code. Read the small print, though:

- The proof is about a command-line program that the authors built around the library, not about the app on your phone.
- The adversary is classical, not quantum. I found nothing about timing leaks in the [project page](https://google-deepmind.github.io/code-verification/).
- To test the *specification*, they put 31 bugs into the code and proved each broken version wrong. That is a good habit: it shows that the theorem isn't empty.
- The figures differ by version. The arXiv abstract of December 16 says 4.0 million lines of proof and 15,000 lines each of specification and Arm model. The project page as I read it says about 6.0 million, 20,000 and 8,000.

**Elsewhere**

- **mlkem-native** has [all its Arm and x86-64 assembly proved](https://github.com/pq-code-package/mlkem-native/blob/main/SOUNDNESS.md): correct, safe in memory, and (except for sampling from public data) with timing that doesn't depend on secrets in the model. The project can also record every proof step and replay it, so that nobody has to trust the proof scripts. [mldsa-native](https://github.com/pq-code-package/mldsa-native) reports the same for its assembly.
- **How good are models without help?** In March, one tried [2,284 goals from s2n-bignum](https://arxiv.org/html/2603.14628) with a single attempt each. It solved 5.3%, and none of the full correctness theorems. The successes above come from agents that can try, fail and look things up for days.

---

## ***Trade-offs & Open Problems***

---

*Proofs got cheap. Deciding what to prove, and checking that you did, did not.*

- **Verify the compiler or the binary?** A compiler proof is paid once and covers every program. A binary proof covers one build, and a new compiler version means a new one. But it works with any compiler and any flag. If a proof costs a day of machine time, that trade looks different than it did in 2009.
- **The theorem is the new weak point.** A wrong statement can have a perfect proof. s2n-bignum's multiplication spec is one line. SHA-3's is ["more complex, program-like"](https://github.com/awslabs/s2n-bignum/blob/main/SOUNDNESS.md), so harder to be sure about. For Signal it is thousands of lines. Defenses: test vectors, a second independent specification, bugs planted on purpose.
- **Don't trust the script either.** A proof script is a program, and an agent might find a shortcut in it. Hence the recorded steps and a [second checker](https://www.amazon.science/blog/trusting-the-bytes-automated-formal-verification-at-the-machine-code-level). See [[Proof Assistant Kernels]].
- **The seams are still manual.** In mlkem-native, the C code is checked by one tool and the assembly by another. A person [copies the contract](https://github.com/pq-code-package/mlkem-native/blob/main/SOUNDNESS.md) from one to the other. And someone who reassembles the source with another assembler may get different bytes. The project has an option that compares them.
- **Safe, correct or secure?** Read which one was proved. SafeJIT never crashes, and may still compute the wrong answer (more in [[Verified JIT Compilers]]). xv6's proof says nothing about whether the system ever answers, or about leaks between processes.
- **Hardware promises little.** A proof of constant time holds in the model. Whether a multiply really takes the same time every time is for the chip maker to say. Arm and Intel offer a mode for it. AMD [has no equivalent](https://github.com/awslabs/s2n-bignum/blob/main/SOUNDNESS.md).
- **Beyond arithmetic.** Cryptography suits this method: short, few pointers, a clear specification. Files, threads and system calls are the next step, and [the AWS team says](https://www.amazon.science/blog/trusting-the-bytes-automated-formal-verification-at-the-machine-code-level) it isn't clear how far the approach carries.

---

## ***Resources***

---

*Start with the Amazon post for the overview, then s2n-bignum's SOUNDNESS page. It is the most honest list of assumptions I know of in this field.*

**Read first**

- Becker, Harrison, Kocaogullar Sener, [Trusting the bytes](https://www.amazon.science/blog/trusting-the-bytes-automated-formal-verification-at-the-machine-code-level), December 2026.
- s2n-bignum, [SOUNDNESS](https://github.com/awslabs/s2n-bignum/blob/main/SOUNDNESS.md) (read in a copy of December 12) and [repository](https://github.com/awslabs/s2n-bignum).
- [Formal verification makes RSA faster](https://www.amazon.science/blog/formal-verification-makes-rsa-faster-and-faster-to-deploy), 2024.

**Methods**

- Mazzucato et al., [Relational Hoare Logic for Realistically Modelled Machine Code](https://arxiv.org/pdf/2505.14348), CAV 2025: equivalence and constant time.
- Kuepper et al., [CryptOpt](https://cs.adelaide.edu.au/~yval/pdfs/KuepperEGCSTWCCGWY23.pdf), PLDI 2023.
- Abdulrahman et al., [SLOTHY: Fast and Clean](https://eprint.iacr.org/2022/1303), TCHES 2024 (abstract read).
- Bond et al., [Vale](https://www.usenix.org/conference/usenixsecurity17/technical-sessions/presentation/bond), USENIX Security 2017 (abstract read), and its [second version](https://microsoft.com/en-us/research/uploads/prod/2018/12/popl19-vale.pdf), POPL 2019.
- Jasmin: [the compiler and security proofs](https://arxiv.org/pdf/2511.11292), [ML-KEM in EasyCrypt](https://eprint.iacr.org/2024/843), [CryptoLine inside Jasmin](https://eprint.iacr.org/2026/2815) (last two: abstracts read).
- Polyakov et al., [Verifying Arithmetic Assembly Programs](https://troll.iis.sinica.edu.tw/by-publ/recent/verify-assembly.pdf), CONCUR 2018: CryptoLine.
- Myreen, Gordon, Slind, [Decompilation into Logic, Improved](https://www.cs.utexas.edu/~hunt/FMCAD/FMCAD12/016.pdf), FMCAD 2012.

**Models of processors**

- Armstrong et al., [ISA Semantics for ARMv8-A, RISC-V, and CHERI-MIPS](https://www.cl.cam.ac.uk/~pes20/sail/sail-popl2019.pdf), POPL 2019: Sail.
- Reid, [Trustworthy Specifications](https://alastairreid.github.io/papers/fmcad2016-trustworthy.pdf), FMCAD 2016.
- Sammler et al., [Islaris](https://www.cl.cam.ac.uk/~jp622/islaris.pdf), PLDI 2022.
- Ueyama and Shinagawa, [sail-x86](https://arxiv.org/html/2611.40606), November 2026.
- Dasgupta et al., [A Complete Formal Semantics of x86-64](https://fsl.cs.illinois.edu/publications/dasgupta-park-kasampalis-adve-rosu-2019-pldi.pdf), PLDI 2019.

**Whole programs, 2026**

- Kaashoek and Zeldovich, [xv6 on RISC-V](https://arxiv.org/pdf/2609.04043), September.
- Ebner, [SafeJIT](https://arxiv.org/html/2611.28436v1), November.
- Chaudhuri et al., [Signal at the machine-code level](https://arxiv.org/abs/2612.26424) (abstract read) and the [project page](https://google-deepmind.github.io/code-verification/), December.

---

## ***Related Notes***

---

*Verified Compilers is the sister note: same goal, opposite end of the pipeline.*

- [[Simulation Proofs for Compiler Correctness]]: how compiler proofs carry a result down to assembly instead.
- [[Verified Compilers]]: prove the compiler instead.
- [[Verified JIT Compilers]]: when the bytes don't exist until the program runs.
- [[Translation Validation]]: check each compilation, seL4's binary included.
- [[Multiword Arithmetic and Montgomery Multiplication]]: the code these proofs are mostly about.
- [[Constant-Time Code Generation]] and [[Spectre Mitigations in Compilers]]: what "doesn't leak" means, and where the model ends.
- [[Superoptimization]] and [[Instruction Scheduling]]: where unreadable fast code comes from.
- [[Mechanized Language Specifications]]: Sail's relatives for programming languages.
- [[Binary Lifting and Decompilation]]: reading machine code without the proof.
- [[Verified Lifting]]: from low-level code up to a specification.
- [[Loop Invariants and Hoare Logic]]: the logic behind before and after.
- [[Bit-Vector Solving and Bit-Blasting]] and [[Nonlinear Arithmetic in SMT Solvers]]: why solvers alone don't manage.
- [[E-Graphs and Equality Saturation]]: the graph inside CryptOpt's checker.
- [[Proof Assistant Kernels]] and [[Kernel-Checked SMT Proofs in Proof Assistants]]: who checks the checker.
- [[Undefined Behavior and Compiler Semantics]]: the source-level cousin of undefined flags.
- [[Formally Verified OS Components]]: xv6, seL4 and pieces of Linux.
- [[Formal Methods in Practice]]: the wider picture.
- [[Relational Verification and Hyperproperties]]: the logic for two programs in general, and how tools find the alignment.
- [[Secure Compilation and Property Preservation]]: proofs about known code linked with *unknown* machine code.
