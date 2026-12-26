---
tags:
  - compilers
  - security
  - formal-methods
  - secure-compilation
  - full-abstraction
  - hyperproperties
  - cheri
  - trustzone
status: complete
sources:
  - https://people.mpi-sws.org/~dg/papers/csf2019.pdf
  - https://arxiv.org/pdf/1807.04603
  - https://people.mpi-sws.org/~marcopat/marcopat/Publications_files/main-full.pdf
  - https://link.springer.com/chapter/10.1007/BFb0055109
  - https://www.microsoft.com/en-us/research/publication/securing-the-net-programming-model/
  - https://www.microsoft.com/en-us/research/wp-content/uploads/2007/01/appsem-tcs.pdf
  - https://openjdk.org/jeps/181
  - https://arxiv.org/abs/1703.09988v4
  - https://theory.stanford.edu/~mp/mp/Publications_files/2015-12-popl.pdf
  - https://arxiv.org/pdf/1802.00588
  - https://arxiv.org/abs/1907.05320
  - https://arxiv.org/abs/2110.01439
  - https://arxiv.org/html/2401.16277v7
  - https://arxiv.org/pdf/2307.08681
  - https://arxiv.org/pdf/1910.08634
  - https://iris-project.org/pdfs/2026-popl-robustdimsum.pdf
  - https://armael.deuxfleurs.page/publis/cerise-journal.pdf
  - https://arxiv.org/html/2609.01110
  - https://arxiv.org/abs/2610.26054
  - https://arxiv.org/abs/2602.19973
  - https://eprint.iacr.org/2026/2510
  - https://eprint.iacr.org/2026/1696
  - https://arxiv.org/html/2511.11292
  - https://www.nebelwelt.net/files/15LangSec.pdf
  - https://www.plai.ifi.lmu.de/publications/usenixsecurity20-wasm.pdf
  - https://arxiv.org/abs/2208.13583
  - https://www.tenable.com/cve/CVE-2024-0151
  - https://arm-software.github.io/acle/cmse/cmse.html
  - https://lists.llvm.org/pipermail/all-commits/Week-of-Mon-20240617/165604.html
  - https://www.mail-archive.com/openembedded-core@lists.openembedded.org/msg194706.html
  - https://github.com/renesas/fsp/issues/354
  - https://doc.rust-lang.org/reference/behavior-considered-undefined.html
  - https://popl27.sigplan.org/home/prisc-2027
  - https://catalin-hritcu.github.io/publications.html
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Attacker Is a Linked Program|The Attacker Is a Linked Program]]
    - [[#Promises the Target Doesn't Know|Promises the Target Doesn't Know]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#First Answer - Full Abstraction|First Answer - Full Abstraction]]
    - [[#Worked Example - Six Ways to Treat a Bad Value|Worked Example - Six Ways to Treat a Bad Value]]
    - [[#The Ladder of Promises|The Ladder of Promises]]
    - [[#Proving It - Back-Translation|Proving It - Back-Translation]]
    - [[#When the Source Is Unsafe Too|When the Source Is Unsafe Too]]
    - [[#Who Does the Guarding|Who Does the Guarding]]
    - [[#Seen in a Shipping Compiler - Arm TrustZone|Seen in a Shipping Compiler - Arm TrustZone]]
    - [[#What the Attacker Can Measure|What the Attacker Can Measure]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A correct compiler keeps its promise as long as everybody plays by the rules of the source language. Secure compilation asks what is left of the promise when the code on the other side of the call was written in assembly by an attacker.*

- **The gap:** a source language makes promises such as "a `bool` is true or false" or "nobody else can read this private field". Machine code doesn't know them. Whoever links against your compiled code can break them.
- **It is real.** [[#The Problem|Below]], a one-line function returns a secret when called with a `bool` of 2. GCC, Clang and safe Rust all do it. In 2024 the same mistake was a [CVE](https://www.tenable.com/cve/CVE-2024-0151) in the compilers for Arm's TrustZone.
- **The goal:** whatever an attacker can do to the compiled code, some attacker written in the *source* language could already do to the source code. Then it is enough to think about source-level attackers.
- **There are many versions of the goal.** They differ in what must survive: good behavior on each run, secrets, or even the secrecy of the code itself. More protection costs more.
- **The classic version, full abstraction, is not the strongest.** A compiler can satisfy it and still [[#Worked Example - Six Ways to Treat a Bad Value|hand out the secret]].
- **As of December 2026:** there are machine-checked proofs for small languages, for a large part of a real C compiler, and for the call gate of a real chip design. No theorem yet runs from ordinary C down to real hardware.

## ***The Problem***
---
*Every compiler assumes that callers obey the type system. Across a trust boundary nobody makes them.*

A table with two entries. A secret happens to sit behind it:

```c
struct { int table[2]; int secret; } g = { {10, 20}, 1234567 };

int pick(bool b) { return g.table[b]; }
```

In C this is safe. A `bool` is 0 or 1, so the index is always in range. The compiler knows that too and adds no check. GCC 13.3 with `-O2` gives:

```asm
pick:
    movzbl %dil, %edi          ; take the low 8 bits of b
    lea    g(%rip), %rax
    mov    (%rax,%rdi,4), %eax ; load g.table[b]
    ret
```

Now call it from three lines of assembly that pass a 2:

```text
pick(false) = 10    pick(true) = 20    assembly caller, b = 2:  1234567
```

I got the same from Clang 18. And from Rust 1.100, although this is *safe* Rust, where array accesses are checked:

```rust
pub extern "C" fn pick(b: bool) -> i32 { G.table[b as usize] }
```

The compiler removed the check, because a `bool` can't be 2. With a `usize` argument it keeps the check. In all three, the machine code uses *more* bits than the two values need. Clang's and Rust's version even uses 32.

**Who is to blame?** Formally, the caller. Rust says that a `bool` [must be 0 or 1](https://doc.rust-lang.org/reference/behavior-considered-undefined.html) and that undefined behavior in one language spoils the other as well. The compiler's correctness is untouched.

That answer is fine if the caller is a colleague. It is useless if the caller is an attacker. Then the question isn't who broke the rule, but what happens next.

**The same bug, three times:**

| When | Where | What happened |
|---|---|---|
| **2006** | .NET | IL code can pass the byte 2 as a `bool`. C# code that must be unreachable [gets reached](https://www.microsoft.com/en-us/research/wp-content/uploads/2007/01/appsem-tcs.pdf) |
| **2019** | Theory | A compiler that treats `x > 2` strangely is the [standard counterexample](https://people.mpi-sws.org/~dg/papers/csf2019.pdf) in the paper that reordered this field |
| **2024** | Arm TrustZone | Too-wide arguments from the insecure half of the chip [weren't cut down](https://www.tenable.com/cve/CVE-2024-0151). Arm's own compiler, GCC, LLVM and IAR [were all affected](https://github.com/renesas/fsp/issues/354) |

## ***Foundations***
---
*Two things to pin down: who the attacker is, and which promises of the source language get lost on the way.*

### The Attacker Is a Linked Program

*Forget exploits for a moment. The attacker is simply the rest of the program, and may be any code at all.*

Your code is a **partial program** $P$: some functions, no `main`. Everything it is linked with is the **context** $C$. The linked whole is written $C[P]$.

- A **source context** is written in the source language. It has to follow its rules: types, scopes, private fields.
- A **target context** is written in machine code, or whatever the target is. It can do everything the machine can do.

The compiled program is $P{\downarrow}$. So the two situations to compare are $C_S[P]$ and $C_T[P{\downarrow}]$.

An ordinary [[Verified Compilers|correctness proof]] speaks about whole programs, or about contexts that were compiled from decent source code. The assembly snippet above wasn't. No source context can pass a 2, so the theorem has nothing to say about it.

A property holds **robustly** if it holds in *every* context. That is the word you'll meet in all the names below. "`pick` never returns the secret" holds robustly in C. It doesn't hold robustly in assembly.

### Promises the Target Doesn't Know

*Each source feature that restricts what others may do is a promise. Each needs somebody at run time to keep it, or it's gone.*

| Source promise | What a target attacker does | Studied in |
|---|---|---|
| A type has only certain values | Passes another one | [.NET](https://www.microsoft.com/en-us/research/wp-content/uploads/2007/01/appsem-tcs.pdf) |
| This field is private | Reads it with [pointer arithmetic](https://people.mpi-sws.org/~marcopat/marcopat/Publications_files/main-full.pdf) | Survey example, Java to C |
| An overridden method can't be reached from outside | Calls it [directly](https://www.microsoft.com/en-us/research/wp-content/uploads/2007/01/appsem-tcs.pdf), skipping the validation in the override | .NET |
| My local variables are mine during a callback | [Changes them](https://people.mpi-sws.org/~marcopat/marcopat/Publications_files/main-full.pdf) on the shared stack | Survey example |
| A call returns to its caller | Returns somewhere else, [skipping a frame](https://people.mpi-sws.org/~marcopat/marcopat/Publications_files/main-full.pdf) | Survey example |
| An object I never handed out is out of reach | [Computes its address](https://people.mpi-sws.org/~marcopat/marcopat/Publications_files/main-full.pdf) from the order of allocation | Survey example |
| A dead variable is gone | Reads the leftover from a register or the stack | [Optimizers](https://www.nebelwelt.net/files/15LangSec.pdf) |

**Sometimes the compiler does the damage itself.** Java allows a nested class to use private members of the class around it. The JVM didn't. So `javac` quietly added package-visible bridge methods. The JDK developers' own judgment is that these bridges "[subvert encapsulation](https://openjdk.org/jeps/181)". Java 11 (2018) taught the JVM about nested classes, and the bridges went away.

**And sometimes an optimization does it.** Clearing a key before returning is a dead store: nobody reads it again. So it is [removed](https://www.nebelwelt.net/files/15LangSec.pdf), quite correctly. The same paper points out that inlining keeps a function's leftovers alive for longer, because its stack frame merges with the caller's. See [[Classic Optimizations]].

## ***How We Got Here***
---
*Two decades around one definition, then the discovery that it is one of many, and since then the climb toward real languages.*

```mermaid
timeline
    title What should a compiler promise against hostile code
    1998 : Abadi, protection as full abstraction
    2006 : Kennedy, six holes in .NET
    2016 : Back-translation for a target that can do more
    2018 : Compartments that may be hacked halfway
    2019 : A whole map of criteria
    2024 : SECOMP, most of CompCert
         : CVE in the TrustZone compilers
    2026 : Unsafe source code saved by the compiler
         : The strongest criterion proved for F-star
         : CHERIoT's call gate proved
```

- **1998.** Martín Abadi looks at [Java and at cryptographic protocols](https://link.springer.com/chapter/10.1007/BFb0055109) as translations, and asks whether the protection survives. He borrows a term from semantics for it: full abstraction.
- **2006.** Andrew Kennedy does the same for C# and .NET and finds [six failures](https://www.microsoft.com/en-us/research/publication/securing-the-net-programming-model/). The worst ones were fixed in version 2.0 of the runtime. The `bool` problem [wasn't fully solved](https://www.microsoft.com/en-us/research/wp-content/uploads/2007/01/appsem-tcs.pdf) there.
- **2016 to 2017.** Devriese and others prove full abstraction for a typed language compiled to an untyped one, checked completely in Coq. By [their account](https://arxiv.org/abs/1703.09988v4) it was the first proof of this kind to be so.
- **2018.** For C-like languages the question itself has to change: any component [might be compromised](https://arxiv.org/pdf/1802.00588), but not from the start.
- **2019.** Abate and others draw the [map of criteria](https://people.mpi-sws.org/~dg/papers/csf2019.pdf) that this note follows.

## ***How It Works***
---
*First the classic criterion and where it falls short, then the ladder that replaced it, how such things are proved, and what keeps the promise at run time.*

### First Answer - Full Abstraction

*Two programs that nobody can tell apart in the source must not become distinguishable in the target.*

$$
P_1 \approx_S P_2 \;\iff\; P_1{\downarrow} \approx_T P_2{\downarrow}
$$

*In words: no source context can tell $P_1$ from $P_2$, exactly if no target context can tell their compiled versions apart.*

The direction from left to right is the security part. The other one [usually follows from correctness](https://people.mpi-sws.org/~marcopat/marcopat/Publications_files/main-full.pdf).

Why should this capture secrecy? Take two versions of a class that differ only in the value of a private field that is never shown. In the source nobody can tell them apart. If someone can do so after compilation, the field has leaked.

It is an elegant definition, and it doesn't need you to name what is secret. It has two problems:

1. **It only compares.** If all compiled programs misbehave *in the same way*, no comparison notices.
2. **It asks for too much.** Any observable difference between equivalent programs breaks it. With timing in the picture, that is [hopeless](https://people.mpi-sws.org/~dg/papers/csf2019.pdf), as Abate and others say: two equivalent programs hardly ever take the same time.

### Worked Example - Six Ways to Treat a Bad Value

*A small model in which every caller and every program can be tried. It shows what each definition catches.*

The model is `pick` once more. A program has a public input `b`, a secret bit and a result between 0 and 2. The secret arrives at run time. I also give each program a "code size" of 0 or 1, which has no effect on what it computes. That makes 162 programs.

Source callers can pass 0 or 1, or not call at all. Target callers can also pass 2 or 3. Six compilers agree on 0 and 1, so **all six are correct**. They differ in what they do with a 2 or 3. A 20-line Python script tried everything:

| On a bad value, the compiled code... | Fully abstract? | Every single run is possible in the source? | Secret kept? |
|---|---|---|---|
| reads past the table | yes | **no** | **no** |
| answers 42 | yes | **no** | yes |
| uses *the secret* as `b` | yes | yes | **no** |
| uses *its own code size* as `b` | **no** | yes | yes |
| treats it as `true` | yes | yes | yes |
| stops | yes | yes | yes |

"Secret kept" means: a source program whose result doesn't depend on the secret still has that property afterwards, for all callers.

**Rows 1 and 2: full abstraction misses them.** Every program does the same silly thing, so no two programs become distinguishable. Yet `pick` now returns something that it never could. If "never output 42" was your safety rule, it is broken. Row 2 is a simplified form of the [paper's counterexample](https://people.mpi-sws.org/~dg/papers/csf2019.pdf).

**Row 3 is the nasty one.** Each run on its own looks innocent. The result is always one that a normal caller could have got. Only by comparing two runs do you see that the *choice* follows the secret. This is why looking at runs one by one is not enough for secrecy. [[Relational Verification and Hyperproperties]] is about that kind of statement.

**Row 4 leaks the code.** No secret data gets out and nothing illegal happens. But two programs that do the same can now be told apart. That matters if the program itself is the secret, and otherwise hardly at all.

**What the model leaves out:** one call, no memory, no timing. Also, full abstraction does better in row 3 if the secret is written *into the program* instead of arriving at run time, because then two secrets are two programs.

### The Ladder of Promises

*All useful criteria have the same shape: for every target attacker there is a source attacker who achieves the same. They differ in what the source attacker is allowed to know.*

$$
\forall P\;\; \forall C_T\;\; \forall t.\quad C_T[P{\downarrow}] \rightsquigarrow t \;\Longrightarrow\; \exists\, C_S.\;\; C_S[P] \rightsquigarrow t
$$

*In words: if some target attacker can make the compiled program do $t$, then some source attacker can make the source program do $t$.* This is the lowest rung for all properties of single runs, called **robust trace property preservation**.

The trick is in the position of "$\exists\, C_S$". It stands at the end. So the source attacker may be picked with full knowledge of the program and of this one run. Move it to the left, and it knows less:

| The source attacker is chosen knowing... | What is preserved against all attackers | Rows of my table that pass |
|---|---|---|
| target attacker, program, and the single run | Properties of single runs: "never happens", "eventually happens" | 3, 4, 5, 6 |
| target attacker and program | Properties of all runs together: secrecy too | 4, 5, 6 |
| target attacker only | Relations between programs: even the code stays hidden | 5, 6 |

The [formulas](https://people.mpi-sws.org/~dg/papers/csf2019.pdf) are the paper's. The last column is from my script, which checks the same three formulas. You can follow it by hand:

- **Row 3:** to imitate a caller who passes 2, the source caller has to pass *the secret*. It can only do so if it is chosen after the secret is known, that is, per run.
- **Row 4:** the source caller has to pass the code size. So it must be chosen per program.
- **Row 5:** the source caller passes `true`. That works for every program and every secret.

**Between the rungs there are cheaper ones.** The full second rung forbids the compiler to [remove any choice](https://people.mpi-sws.org/~dg/papers/csf2019.pdf). It couldn't even fix the order of two threads. Refinement, the daily bread of optimizers, would be out. So one restricts it to *hypersafety*, which includes the usual definition of secrecy and does allow refinement. [[Relational Verification and Hyperproperties#Why a Correct Compiler Can Still Break It|Why removing choices can leak]] is explained there.

**What to pick?** The authors' own advice is pragmatic:

| You need | Then the compiler must protect |
|---|---|
| Only safety: "no payment without a PIN" | Integrity. The attacker [may even read](https://people.mpi-sws.org/~dg/papers/csf2019.pdf) your memory |
| Secrets | Integrity, and the *data*: leftovers in registers and on the stack too |
| Everything | Also the *code*: sizes, code pointers, layout |

One surprise from this line of work: cryptographers have a gold standard for protocols, *universal composability*. A [2019 paper](https://arxiv.org/pdf/1910.08634) argues that this is the second rung under another name.

### Proving It - Back-Translation

*To show that every attack already existed, take an arbitrary target attacker and build the source attacker that does the same.*

A normal compiler proof goes down: source program in, target program out. The hard part of a security proof goes **up**. Given any target context, you must construct a source context. This is called **back-translation**.

```mermaid
flowchart LR
    CT["Any target attacker C_T"] -->|"back-translate"| CS["A source attacker C_S"]
    P["Your program P"] -->|"compile"| PT["Compiled P"]
    CT --- PT
    CS --- P
    PT -.->|"same behavior"| P
```

For row 5 it is one line: whatever `x` the target caller passes, the source caller passes `x != 0`. For real languages there are three styles.

**Translate the attacker's code.** Problem: the target can do things that the source can't even write down. The usual way out is one big source type that can hold any target value, and to run the attacker on that. The 2019 paper does it with numbers, for a very small language. If the source has no recursive types, the big type can't be built exactly. Devriese and others noticed that an [approximation](https://arxiv.org/abs/1703.09988v4) is enough: imitate the attacker for $n$ steps, for every $n$.

The compiled code meets this attacker with [wrappers](https://theory.stanford.edu/~mp/mp/Publications_files/2015-12-popl.pdf) at the border. For a `bool`:

```text
if y then true else false
```

That looks like a no-op. In an untyped target it is the whole defense: whatever comes in, a real `bool` comes out. These are the same wrappers that [[Gradual Typing]] and [[Higher-Order Contracts]] use, put to another purpose.

**Translate what the attacker did.** Machine code has no structure to translate. But one attack is a finite list of events: call `f` with 3, get 7 back, call `g`. A source attacker that plays such a [list](https://people.mpi-sws.org/~dg/papers/csf2019.pdf) is easy to write. For attacks that show up in one finite run, this is enough. The weak spot is shared memory, because the list doesn't say where the attacker had hidden a pointer. [SecurePtrs](https://arxiv.org/abs/2110.01439) records the data flow as well.

**Don't translate at all.** Describe directly what *any* code can do at worst. On a capability machine there is a [theorem about unknown code](https://armael.deuxfleurs.page/publis/cerise-journal.pdf): it can never gain more authority than it was handed. A proof for `P` can then use this instead of a source attacker. A [2026 paper](https://iris-project.org/pdfs/2026-popl-robustdimsum.pdf) builds a "semantic back-translation" from this.

After that, the pieces have to be put together again: the source attacker from one part of the proof, your program from another. This step is called recomposition. It uses [[Simulation Proofs for Compiler Correctness|simulations]] in which now one side leads and now the other.

### When the Source Is Unsafe Too

*In C, your own code may have the bug. Then "act like the source" is an empty promise, because the source allows anything.*

So far the source language was safe. In C, one buffer overflow means [[Undefined Behavior and Compiler Semantics|undefined behavior]], and all guarantees are off for the *whole* program. Every program with a possible bug would be written off from the beginning.

The way out has two parts:

1. **Split the program into compartments** with declared interfaces: who may call whom.
2. **Count a compartment as good until it does something undefined.** From that moment it belongs to the attacker, with the privileges that it had. The others stay protected.

This is [dynamic compromise](https://arxiv.org/pdf/1802.00588). The promise is then about source code again: "even if the parser is taken over, it can only make the calls that its interface allows." You can check that without knowing where the bug is.

[SECOMP](https://arxiv.org/html/2401.16277v7) (2024) did this for CompCert:

- All 19 passes were adapted, down to a RISC-V assembly language that knows compartments. Around 43,000 lines were added, not counting the unverified part.
- **What is assumed:** the back ends below that level, including one for capabilities, are not verified. The proofs of the individual steps and the top theorem are complete but not connected in one development. One fact about the back-translated code is tested, not proved.
- **What is not allowed:** compartments can exchange numbers, not pointers.

**The other route is to let the compiler repair the source.** Here is a password check that calls foreign code to read the user's input ([the paper's example](https://iris-project.org/pdfs/2026-popl-robustdimsum.pdf), slightly shortened):

```c
bool password_check() {
  int pwd = 0; int usr = 0;
  read_hash_from_db(&pwd);
  adv_io(&usr);                    // foreign code fills in usr
  return hash(usr) == pwd;
}

// the attacker's version
void adv_io(int *usr) { *usr = 0; *(usr + 1) = hash(0); }
```

The attacker writes one slot too far and hits `pwd`. Now the "stored" hash is the hash of 0, the input is 0, and the check says yes. The authors report that this works with GCC 15.1 and default options.

In C that write is undefined behavior, committed by the *other* side, and all bets are off. But compile the program for a machine on which each pointer carries its bounds, and the write is stopped. The program is unsafe in its own language and safe after compilation.

A proof about the source alone can't express this, since there the source semantics says "anything may happen". So the 2026 paper gives a logic for the source whose rules are only sound *for this compiler*. Its title says it well: "Endangered by the Language But Saved by the Compiler".

### Who Does the Guarding

*The promise needs an enforcer at run time. The choices differ in what they can see and what they cost.*

| Enforcer | What it can protect | What it can't |
|---|---|---|
| **Checks at the border** | Values and types that cross the boundary | Anything the attacker does without calling you, such as reading your memory |
| **Clearing registers and stack** | Leftovers | Values that you pass on purpose |
| **[[Software Fault Isolation]]** | One region against another | Objects inside a region |
| **[[WebAssembly]]** | The host, the return addresses, the types of indirect calls | C objects *inside* the module's memory |
| **[[Hardware Memory Safety\|CHERI]] capabilities** | Each object, by its pointer | Leftovers, unless somebody clears them |
| **[[Confidential Computing\|Enclaves and secure worlds]]** | One module against the rest of the system, even the OS | Bad values that come through the front door |

**Wasm deserves a second look,** because "compiled to Wasm" sounds safe. It protects others from your module. Inside the module, C programs lose protections that they had on a normal system. [Lehmann and others](https://www.plai.ifi.lmu.de/publications/usenixsecurity20-wasm.pdf) found that constants can be overwritten, since there is no read-only memory. There were no stack canaries, no guard pages between stack and heap, and fixed addresses. About a third of the functions that they studied keep data on that unprotected stack. (Their study is from 2020. I didn't check which of these gaps toolchains have closed since.) [MSWasm](https://arxiv.org/abs/2208.13583) adds safe pointers to Wasm, with a proof that a model of its C compiler produces memory-safe code. In software it costs between 22% and 198%, depending on how much is checked.

### Seen in a Shipping Compiler - Arm TrustZone

*Small Arm chips have a secure and a non-secure half. The compiler generates the gate between them, so here secure compilation is part of the product.*

You mark a function as an entry from the non-secure world, and the compiler has to do the rest. Arm's rules are [written down](https://arm-software.github.io/acle/cmse/cmse.html) as numbered requirements for toolchains. This is `pick` as such an entry, compiled with Clang 18.1.3 (`-mcmse -O2`):

```asm
pick:
    movw  r1, :lower16:table
    mov   r2, lr                  ; overwrite r2, so nothing is left in it
    movt  r1, :upper16:table
    mov   r3, lr                  ; the same for r3
    ldr.w r0, [r1, r0, lsl #2]    ; load table[r0]   <-- r0 comes straight from the attacker
    mov   r1, lr                  ; and for r1
    mov   r12, lr
    msr   apsr_nzcvq, lr          ; even the flags
    bxns  lr                      ; back to the non-secure world
```

**The way out is guarded perfectly.** Every scratch register and even the condition flags are overwritten, so that no secret slips through.

**The way in is wide open.** The register `r0` holds 32 bits of the attacker's choice. The compiler trusts them, because by the ordinary [[Calling Conventions and ABIs|calling convention]] the *caller* cleans up small arguments. So this harmless function returns any aligned word of memory that the secure half can read. (I read this off the code. I didn't run it on a chip.)

That is CVE-2024-0151. Arm's answer was a new rule in [version 1.4](https://arm-software.github.io/acle/cmse/cmse.html) of the requirements, June 2024:

> An Entry function must not assume that callers follow this rule.

[LLVM](https://lists.llvm.org/pipermail/all-commits/Week-of-Mon-20240617/165604.html) and [GCC](https://www.mail-archive.com/openembedded-core@lists.openembedded.org/msg194706.html) changed accordingly, for arguments coming in and for results coming back. To see the difference, I compiled a function that just returns its argument, with Clang 18 and with LLVM 23 (through rustc 1.100):

| Entry function | Clang 18.1.3 | LLVM 23.1 |
|---|---|---|
| takes a `bool` | uses `r0` as it is | `and r0, r0, #1` |
| takes a `u8` | uses `r0` as it is | `uxtb r0, r0` |
| the same, but not an entry function | | uses `r0` as it is |

One instruction. In the terms of my small model, the compiler moved from row 1 to the top rung: the source caller who passes `x & 1` does the same, for every program and every secret. The last line shows that LLVM pays for it only at the trust boundary.

**The rule covers only the width.** An `enum` with five values still arrives as any number of its underlying type. Arm [recommends](https://arm-software.github.io/acle/cmse/cmse.html) not to use small integers or such `enum`s as parameters at all. Pointers have to be checked by hand.

### What the Attacker Can Measure

*Timing is one more thing that the target shows and the source doesn't mention. The strongest criteria give up here. A specialized one works.*

If the attacker has a clock, the top rungs are out of reach, as said above. What remains possible is a smaller promise: *secrets* don't influence what can be measured. That needs a **leakage model**, a list of what the attacker sees, such as branches and addresses. Then the compiler has to preserve this:

> If two runs of the source leak the same, the two runs of the target leak the same.

[[Constant-Time Code Generation]] has the practice, [[Spectre Mitigations in Compilers]] the version for speculative execution. In general terms, [trace-relating correctness](https://arxiv.org/abs/1907.05320) lets source and target have different kinds of events and works out which property you get.

**Masking** goes one step further. A secret bit $s$ is split into random shares, for example $s = s_1 \oplus s_2$. An attacker who measures *one* wire learns nothing. Now the compiler puts $s_2$ into the register that just held $s_1$. The power consumption depends on which bits flip, that is, on $s_1 \oplus s_2$, and this is the secret. The program is still correct, still constant-time, and broken.

The statement to preserve is about probabilities, which would be awful to carry through every pass. A [paper from October 2026](https://eprint.iacr.org/2026/2510) avoids that. It finds a condition on leakage *without* probabilities that implies the probabilistic one. Each pass then needs only an ordinary simulation. The authors prove it for a model of the core of the Jasmin compiler, in Rocq. The register reuse from my example is treated separately there, with annotations in the source.

## ***Where It Is Now***
---
*As of December 26, 2026. The definitions have settled. The work is now in unsafe languages, real isolation hardware and side channels.*

| When | What | Result | Limits |
|---|---|---|---|
| **January 2026** | [Endangered by the Language But Saved by the Compiler](https://iris-project.org/pdfs/2026-popl-robustdimsum.pdf) (POPL) | Unsafe source, foreign code gets pointers, proof holds after compiling to a capability machine | Idealized language and machine, sequential |
| **August 2026** | [Misquoted No More](https://arxiv.org/abs/2602.19973) (ICFP) | Running verified F* programs against unverified code. **The top rung**, machine-checked | The target is a small typed calculus with input and output |
| **September 2026** | [Griotte](https://arxiv.org/html/2609.01110) | The 150 lines of assembly that switch compartments on CHERIoT keep them apart, proved for any code in the compartments | Idealized chip without interrupts. Assembly, no compiler |
| **October 2026** | [Blame-aware recomposition](https://arxiv.org/abs/2610.26054) (draft, [accepted for CSF 2027](https://catalin-hritcu.github.io/publications.html)) | Proofs that reach a concrete low-level mechanism, where compartments can see each other's code. Shown for tagged memory | One mechanism |
| **October 2026** | [Masking through compilation](https://eprint.iacr.org/2026/2510) (S&P 2027) | See above. Comes with a library of masked building blocks for Arm and RISC-V | A model of the compiler |

**The proof about Jasmin's ML-KEM** ([November 2025](https://arxiv.org/html/2511.11292), since revised) shows how far "property preservation" reaches. A security proof about the source of a key exchange now also holds for its machine code. Correctness alone didn't give this: the old theorem covered only programs that end and make no random choices, and this algorithm retries until it is lucky. Side channels are explicitly not covered.

**Not everybody waits for proofs.** [Another group](https://eprint.iacr.org/2026/1696) (August 2026) has added a pass to Jasmin that *searches* for leaks in masked code and tested it on 60 snippets.

**The gap in the middle.** Put the pieces side by side: SECOMP goes from C to an assembly language with built-in compartments. Griotte proves a real switch, but starts at assembly. The 2026 POPL authors name [CHERIoT as a natural next target](https://iris-project.org/pdfs/2026-popl-robustdimsum.pdf). Nobody has joined them yet.

**In mainstream compilers** I found no such theorem claimed for C, C++ or Rust. What exists are rules for special boundaries, as for TrustZone, written after something went wrong.

**Next:** the [PriSC workshop](https://popl27.sigplan.org/home/prisc-2027) meets for the eleventh time on January 11, 2027, in Mexico City. Its tentative program leans toward side channels: Spectre, Jasmin, and "Towards Secure Compilation With Side Channels".

## ***Trade-offs & Open Problems***
---
*Protection costs run time, proof effort, or freedom for the optimizer. Usually all three, and more on each rung.*

- **More rungs, more cost.** Safety needs checks at the border. Secrets also need clearing. Hiding the code can mean [padding it](https://people.mpi-sws.org/~dg/papers/csf2019.pdf) to a fixed size. For most software the middle is the sensible place.
- **Passes don't simply add up.** Chain two passes, and only what *both* preserve [is preserved](https://arxiv.org/pdf/2307.08681). And order matters. If one pass adds speculation barriers and a later one adds bounds checks, the new branches have no barriers.
- **The optimizer wants the promises.** Dropping the check in `pick` was a good optimization. A secure compiler has to know where the trust boundary is. Most languages have no way to say so. `extern "C"` means "foreign", not "hostile".
- **Until then, do it by hand.** At a boundary with code that you don't trust, take plain integers, check them, and convert them yourself. In Rust, `fn f(b: u8)` with `b != 0` compiles to a real test. `fn f(b: bool)` compiles to trust.
- **Sharing memory is the hard case.** Passing numbers is easy to prove and useless for many programs. Passing pointers made earlier proofs [much larger](https://arxiv.org/html/2401.16277v7).
- **Threads are missing.** Nearly all the results above are for sequential programs.
- **The model decides.** Every theorem lists what the attacker sees. What isn't on the list isn't covered: another cache, power, a debug port. The Arm flaw shows it in small: the requirements were followed, and the requirements were wrong.
- **Can it be tested?** The definition begins with "for every attacker", so no test can prove it. But a search for one bad caller is cheap. Try all odd values at each entry point, as I did above. I know of no standard tool for that. [[Compiler Testing and Fuzzing]] looks for wrong results, not for missing guards.

## ***Resources***
---
*Read "Journey Beyond Full Abstraction" for the ideas. Kennedy's paper is the most entertaining, and needs no theory.*

**Read first**
- Abate, Blanco, Garg, Hriţcu, Patrignani, Thibault, [Journey Beyond Full Abstraction](https://people.mpi-sws.org/~dg/papers/csf2019.pdf), CSF 2019. [Long version](https://arxiv.org/pdf/1807.04603) with the proofs.
- Kennedy, [Securing the .NET Programming Model](https://www.microsoft.com/en-us/research/wp-content/uploads/2007/01/appsem-tcs.pdf), 2006: six holes, with code.
- Patrignani, Ahmed, Clarke, [Formal Approaches to Secure Compilation](https://people.mpi-sws.org/~marcopat/marcopat/Publications_files/main-full.pdf), ACM Computing Surveys 2019: the survey.

**History and proofs**
- Abadi, [Protection in Programming-Language Translations](https://link.springer.com/chapter/10.1007/BFb0055109), 1998 (abstract read).
- Devriese, Patrignani, Piessens, Keuchel, [Approximate Back-Translation](https://arxiv.org/abs/1703.09988v4), 2017 (abstract and [slides](https://theory.stanford.edu/~mp/mp/Publications_files/2015-12-popl.pdf) read).
- Abate et al., [Trace-Relating Compiler Correctness and Secure Compilation](https://arxiv.org/abs/1907.05320), ESOP 2020 (abstract read).
- El-Korashy et al., [SecurePtrs](https://arxiv.org/abs/2110.01439), CSF 2022 (abstract read).
- Kruse, Backes, Patrignani, [Secure Composition of Robust and Optimising Compilers](https://arxiv.org/pdf/2307.08681).
- Patrignani et al., [Universal Composability Is Secure Compilation](https://arxiv.org/pdf/1910.08634).

**Unsafe languages and hardware**
- Abate et al., [When Good Components Go Bad](https://arxiv.org/pdf/1802.00588), CCS 2018.
- Thibault et al., [SECOMP](https://arxiv.org/html/2401.16277v7), CCS 2024.
- [Endangered by the Language But Saved by the Compiler](https://iris-project.org/pdfs/2026-popl-robustdimsum.pdf), POPL 2026.
- [Cerise](https://armael.deuxfleurs.page/publis/cerise-journal.pdf) and [Griotte](https://arxiv.org/html/2609.01110): proofs about unknown code on capability machines.
- Schlosser, Thibault, Hriţcu, [Blame-Aware Recomposition](https://arxiv.org/abs/2610.26054), 2026 (abstract read).
- Andrici et al., [Misquoted No More](https://arxiv.org/abs/2602.19973), ICFP 2026 (abstract read).
- Michael et al., [MSWasm](https://arxiv.org/abs/2208.13583) (abstract read). Lehmann, Kinder, Pradel, [Everything Old Is New Again](https://www.plai.ifi.lmu.de/publications/usenixsecurity20-wasm.pdf), USENIX Security 2020.

**Practice and side channels**
- Arm, [Armv8-M Security Extensions: Requirements on Development Tools](https://arm-software.github.io/acle/cmse/cmse.html), and [CVE-2024-0151](https://www.tenable.com/cve/CVE-2024-0151). Affected versions in [Renesas' notice](https://github.com/renesas/fsp/issues/354).
- D'Silva, Payer, Song, [The Correctness-Security Gap in Compiler Optimization](https://www.nebelwelt.net/files/15LangSec.pdf), 2015.
- Barthe et al., [Secure Compilation of Probabilistic Side-Channel Countermeasures](https://eprint.iacr.org/2026/2510), 2026 (abstract read). [KEM-IND-CCA-Preserving Compilation of Jasmin's ML-KEM](https://arxiv.org/html/2511.11292).

The machine tests are mine: GCC 13.3, Clang 18.1.3 and rustc 1.100.1 (LLVM 23.1.5) on x86-64, and the last two as cross-compilers for Armv8-M.

## ***Related Notes***
---
*Verified Compilers is the friendly half of the story. Relational Verification explains the statements about several runs.*

- [[Verified Compilers]]: what correctness promises when nobody is hostile.
- [[Relational Verification and Hyperproperties]]: secrecy as a statement about two runs.
- [[Simulation Proofs for Compiler Correctness]]: the squares and cubes inside these proofs, and linking with *friendly* unknown code.
- [[Undefined Behavior and Compiler Semantics]]: why C needs a definition of its own here.
- [[Constant-Time Code Generation]] and [[Spectre Mitigations in Compilers]]: preserving secrecy against a clock.
- [[Software Fault Isolation]] and [[WebAssembly]]: isolation by compiling.
- [[Hardware Memory Safety]] and [[Confidential Computing]]: isolation by hardware.
- [[Code-Pointer Integrity and SafeStack]], [[Pointer Authentication]] and [[Stack Protector and Canaries]]: defenses for when the attacker is already inside.
- [[Calling Conventions and ABIs]]: who is trusted to clean up small arguments.
- [[Higher-Order Contracts]] and [[Gradual Typing]]: the same wrappers, to find mistakes and not attackers.
- [[ML Module Systems and Abstract Types]]: hiding as a language feature.
- [[Capability-Safe Code for AI Agents]] and [[Capture Checking and Capabilities]]: limiting untrusted code before it is compiled.
- [[Bounds Check Elimination]]: the optimization behind the first example.
- [[Verified Assembly and Machine-Code Proofs]]: proofs that start where the compiler ends.
