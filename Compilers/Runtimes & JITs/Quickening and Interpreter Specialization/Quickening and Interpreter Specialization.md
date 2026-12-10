---
tags:
  - compilers
  - runtimes
  - interpreters
  - quickening
  - superinstructions
  - threaded-code
  - dispatch
  - inline-caches
  - cpython
  - spidermonkey
  - hotspot
  - webassembly
status: complete
sources:
  - https://peps.python.org/pep-0659/
  - https://raw.githubusercontent.com/python/cpython/main/InternalDocs/interpreter.md
  - https://raw.githubusercontent.com/python/cpython/main/Include/internal/pycore_backoff.h
  - https://raw.githubusercontent.com/python/cpython/main/Include/internal/pycore_code.h
  - https://raw.githubusercontent.com/python/cpython/3.15/Python/bytecodes.c
  - https://raw.githubusercontent.com/python/cpython/3.11/Doc/whatsnew/3.11.rst
  - https://raw.githubusercontent.com/python/cpython/3.14/Doc/whatsnew/3.14.rst
  - https://raw.githubusercontent.com/python/cpython/3.15/Doc/whatsnew/3.15.rst
  - https://www.unibw.de/ucsrl/pubs/ecoop10.pdf
  - https://www.unibw.de/ucsrl/pubs/dls10.pdf
  - https://www.eecg.utoronto.ca/~steffan/carg/readings/optimizing-indirect-branch-prediction.pdf
  - https://researchr.org/publication/RohouSS15
  - https://mail.python.org/pipermail/python-dev/2015-August/141172.html
  - https://blog.reverberate.org/2021/04/21/musttail-efficient-interpreters.html
  - https://www2.cs.arizona.edu/~collberg/Teaching/553/2011/Resources/superops.pdf
  - https://cacmb4.acm.org/magazines/1973/6/11872-threaded-code
  - https://web.mit.edu/java_v1.0.2/www/vmspec/vmspec-31.html
  - https://cfallin.org/blog/2023/10/11/spidermonkey-pbl/
  - https://blog.nelhage.com/post/cpython-tail-call/
  - https://fidget-spinner.github.io/posts/no-longer-sorry.html
  - https://www.phoronix.com/news/Python-3.15-Released
  - https://arxiv.org/abs/2205.01183
  - https://www.mattkeeter.com/blog/2026-04-05-tailcall/
  - https://arxiv.org/abs/2609.34263
  - https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/interpreter/bytecodes.hpp
  - https://mail.openjdk.org:443/pipermail/hotspot-runtime-dev/2015-March/014292.html
  - https://bugs.openjdk.org/browse/JDK-8008243
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Where an Interpreter's Time Goes|Where an Interpreter's Time Goes]]
    - [[#Dispatch - Switch, Threaded Code and Tail Calls|Dispatch - Switch, Threaded Code and Tail Calls]]
    - [[#Quickening - Rewriting the Bytecode, Not the Machine Code|Quickening - Rewriting the Bytecode, Not the Machine Code]]
    - [[#Superinstructions|Superinstructions]]
    - [[#Inline Caches Without a JIT|Inline Caches Without a JIT]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#CPython - Watching One Function Specialize|CPython - Watching One Function Specialize]]
    - [[#CPython - Families, Counters and De-specialization|CPython - Families, Counters and De-specialization]]
    - [[#CPython - The Interpreter Is Generated|CPython - The Interpreter Is Generated]]
    - [[#When Is a Specialization Worth It|When Is a Specialization Worth It]]
    - [[#Dispatch on a Modern CPU - A Small Measurement|Dispatch on a Modern CPU - A Small Measurement]]
    - [[#SpiderMonkey PBL - Interpreting the Inline Caches|SpiderMonkey PBL - Interpreting the Inline Caches]]
    - [[#The JVM - Quick Bytecodes and the Rewriter|The JVM - Quick Bytecodes and the Rewriter]]
    - [[#Wasm - Interpreting In Place|Wasm - Interpreting In Place]]
    - [[#One Idea Across Engines|One Idea Across Engines]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A bytecode interpreter can get much faster without ever generating machine code: it watches what each instruction actually sees and rewrites that instruction, in the bytecode array, into a narrower and cheaper version. Add cheaper dispatch between instructions and fused instruction pairs, and you get most of a baseline JIT's benefit on platforms where a JIT is not allowed.*

- **Quickening** replaces a slow, general instruction with a faster variant once the interpreter knows more, by overwriting the opcode in place. PEP 659 puts it in one line: "Quickening is the process of replacing slow instructions with faster variants" ([PEP 659](https://peps.python.org/pep-0659/)). The JVM did this in 1996 with `_quick` instructions after constant-pool resolution; Brunthaler (2010) made it type-driven for Python.
- **Specialization** is quickening driven by run-time types: `BINARY_OP` becomes `BINARY_OP_ADD_INT` after it has seen two small ints. A guard checks the assumption each time; on enough misses the instruction reverts and tries again. This is an [[Inline Caches and Code Patching|inline cache]] whose "code" is an opcode number.
- **Superinstructions** fuse common instruction sequences (`LOAD_FAST` + `LOAD_FAST`) into one, saving a dispatch and letting the C compiler optimize across the pair.
- **Dispatch** (how the interpreter jumps from one instruction to the next) moved from `switch`, to computed-goto "threaded code", to one C function per instruction joined by guaranteed tail calls. On modern branch predictors, the big win of threaded code has shrunk; the tail-call style wins mainly because it gives the C compiler small functions it can optimize well.
- **Where it is in late 2026.** CPython 3.11 to 3.15 ship a specializing interpreter (19 instruction families in 3.15), specialization works in the free-threaded build since 3.14, and the tail-calling interpreter is the default in the official Windows x64 binaries of 3.15 (15 to 20% faster there than the `switch` build). SpiderMonkey's Portable Baseline Interpreter runs inline caches with no JIT for WebAssembly hosts.

---

## ***The Problem***

---

*An interpreter is the tier that runs everything first, and on iOS, in WebAssembly sandboxes and in many embedded hosts it is the only tier allowed. Generic bytecode pays for dynamic typing on every single instruction, so the interpreter needs a way to learn and cheapen the common case without generating machine code.*

Take Python's `total = total + p.x * i`. The bytecode compiler cannot know what `p.x` or `+` mean: `p` might be any object, `x` might be a slot, a property or a dictionary entry, and `+` might be integer addition, float addition, string concatenation or a user's `__add__`. So the compiler emits generic instructions (`LOAD_ATTR`, `BINARY_OP`) whose implementations do the full lookup every time.

Run that loop a million times and each iteration repeats work whose answer never changes: "`p`'s class keeps its attributes in the instance's values array, slot 0", "both operands are small ints". Three costs stack up:

1. **Generic semantics.** Each generic instruction walks a type's method table, checks for overrides and boxes results.
2. **Dispatch.** Every instruction ends by fetching the next opcode and making an indirect jump to its handler. For instructions that do little work, the dispatch can cost as much as the work.
3. **Lost optimization.** The C compiler sees one giant function with hundreds of cases and cannot keep values in registers across instructions or inline helpers well.

A JIT fixes all three by compiling specialized machine code (see [[JIT Compilation]]). But a JIT costs memory, warm-up time and engineering, and some platforms forbid writable-then-executable memory entirely (Apple's iOS for most apps; WebAssembly, which cannot create code at run time; see [[WebAssembly]] and [[JIT Code Memory Protection]]). Quickening and its relatives are the answer for the interpreter tier: specialize the *data* the interpreter runs (the bytecode), not the machine code.

---

## ***Foundations***

---

*Four ideas carry the whole topic: what dispatch costs, rewriting opcodes in place (quickening), fusing opcodes (superinstructions), and keeping inline-cache data in the bytecode. Each one is old; what changed is how they are combined and generated.*

### Where an Interpreter's Time Goes

A classic bytecode interpreter is a loop:

```c
for (;;) {
    uint8_t op = *pc++;          // fetch
    switch (op) {                // decode + dispatch
    case LOAD_FAST:  ...; break; // execute
    case BINARY_OP:  ...; break;
    ...
    }
}
```

Each instruction pays a **fetch** (load the opcode), a **dispatch** (bounds check plus an indirect jump through a table), and its **execute** body. For a "fat" instruction like a dictionary lookup the body dominates. For "thin" instructions like pushing a local, dispatch dominates. Ertl and Gregg found that efficient interpreters "can spend more than half of the execution time in indirect branch mispredictions" on the CPUs of the early 2000s ([PLDI 2003](https://www.eecg.utoronto.ca/~steffan/carg/readings/optimizing-indirect-branch-prediction.pdf)).

So there are two levers: make each instruction's body cheaper (specialization), and make or have fewer dispatches (better dispatch, superinstructions).

### Dispatch - Switch, Threaded Code and Tail Calls

| Style | How the next handler is reached | What it buys | What it costs |
|---|---|---|---|
| **`switch` loop** | Jump back to one shared `switch`, one indirect jump | Portable C | One shared indirect branch for all opcodes; older predictors guessed it badly |
| **Direct threaded code** (computed goto, `goto *table[op]`) | Each handler ends with its own copy of the indirect jump | Each copy gets its own prediction history; no bounds check | GCC/Clang extension ("labels as values"); still one giant function |
| **Tail-call threading** (`musttail`) | Each handler is a separate C function that tail-calls the next handler | Small functions the compiler optimizes well; hot state stays in argument registers | Needs guaranteed tail calls (Clang `musttail`, GCC 15, MSVC 18) and a cheap calling convention such as `preserve_none` |
| **Subroutine / context threading** | Calls to handlers from generated native code | Uses the return-address predictor | Needs code generation, so it is really a tiny JIT |

"Threaded code" here is Bell's 1973 term for code made of handler addresses rather than opcodes, "interpretive code not needing an interpreter" in the paper's words ([CACM 1973](https://cacmb4.acm.org/magazines/1973/6/11872-threaded-code)); it has nothing to do with threads, and nothing to do with [[Jump Threading]], the CFG optimization. Under the BTB-style predictors of 2003, Ertl and Gregg measured that switch dispatch mispredicted "81%–98% of the indirect branches" while threaded code still missed about 57 to 63% ([PLDI 2003](https://www.eecg.utoronto.ca/~steffan/carg/readings/optimizing-indirect-branch-prediction.pdf)). Rohou, Swamy and Seznec revisited this in 2015 under the title "Branch prediction and the performance of interpreters: don't trust folklore" ([CGO 2015](https://researchr.org/publication/RohouSS15)). As summarized on python-dev, a `switch`-dispatch CPython 3.3 averaged 12.8 indirect mispredictions per thousand instructions on Nehalem, 3.5 on Sandy Bridge and 1.4 on Haswell, and simulated TAGE/ITTAGE predictors brought interpreters under 0.5 ([python-dev, Aug 2015](https://mail.python.org/pipermail/python-dev/2015-August/141172.html)). Newer predictors use the history of recent branches, so one shared dispatch branch no longer means one shared guess; a small measurement below agrees.

Tail-call dispatch matters for a different reason. The CPython developer who built it concluded that the main benefit is that "tail calling resets compiler heuristics to sane levels, so that compilers can do their jobs": the computed-goto loop is a single function of about 12,000 lines, which blocks inlining of small helpers, while the per-opcode functions let the compiler inline them ([Ken Jin, Dec 2025](https://fidget-spinner.github.io/posts/no-longer-sorry.html)). The calling-convention side (`preserve_none`, which saves no callee-saved registers) is covered in [[Calling Conventions and ABIs]], and the language side (`musttail`, Rust `become`) in the planned [[Guaranteed Tail Calls]].

### Quickening - Rewriting the Bytecode, Not the Machine Code

Quickening means overwriting an instruction in the bytecode with a variant that relies on something learned at run time. Two flavors:

- **One-shot (resolution) quickening.** The first execution does expensive, never-changing work (resolve a symbolic field reference to an offset, look up a class) and rewrites itself to a variant that skips it. The JVM's `_quick` instructions are this kind: the instruction resolves its constant-pool item and then "turns itself into the `_quick` version", which assumes resolution already succeeded ([JVM spec 1.0.2, appendix "An Optimization"](https://web.mit.edu/java_v1.0.2/www/vmspec/vmspec-31.html)).
- **Adaptive (type) quickening.** The instruction specializes on *types or values seen so far*, which can change. So the fast variant needs a guard and a way back. Brunthaler stressed this difference: classic quickening specializes "towards an operand value" once, while his scheme specializes on the result of type-dependent lookup and must re-quicken when the cache becomes invalid ([ECOOP 2010](https://www.unibw.de/ucsrl/pubs/ecoop10.pdf)). CPython's PEP 659 is this kind.

Why rewrite bytecode instead of machine code? Bytecode is ordinary data. Writing an opcode is one store into a heap array: no instruction-cache flush, no W^X permission flip, no cross-core synchronization of instruction fetch (the hard parts in [[Inline Caches and Code Patching]]). In a multi-threaded runtime it still needs care: CPython's free-threaded build gives each thread its own copy of bytecode to specialize (see [[Free-Threaded CPython]]).

### Superinstructions

A superinstruction executes a common sequence of instructions as one. It removes dispatches and, more importantly, lets the C compiler optimize the combined body: values flow in registers instead of through the interpreter's stack.

- **Static superinstructions** are chosen ahead of time from profiles of typical programs and built into the interpreter. Proebsting's "superoperators" were inferred automatically from how a C interpreter's simple operators are used, and could "double or triple the speed of interpreted programs" ([POPL 1995](https://www2.cs.arizona.edu/~collberg/Teaching/553/2011/Resources/superops.pdf)).
- **Dynamic superinstructions** are formed at load or run time by copying handler code together, which needs code generation (a tiny JIT).
- **Replication** gives one opcode several identical handler copies so each copy has its own dispatch branch and prediction history. Combining replication and superinstructions, Ertl and Gregg reported "speedups by a factor of up to 3.17 over efficient threaded-code interpreters" ([PLDI 2003](https://www.eecg.utoronto.ca/~steffan/carg/readings/optimizing-indirect-branch-prediction.pdf)).

CPython uses only static ones, such as `LOAD_FAST_LOAD_FAST` (push two locals). They are now emitted by the bytecode compiler with both local indices packed into one argument; the worked example below shows how this moved between versions.

### Inline Caches Without a JIT

A specialized instruction needs somewhere to keep what it learned: the class version it guards on, the slot index it loads, a call target. In a JIT these live in patched machine code or in stubs. In an interpreter they live as **data next to the instruction**. PEP 659: "a number of 16 bit entries immediately following the instruction are used to store this data", which it calls "a form of inline cache" ([PEP 659](https://peps.python.org/pep-0659/)). Brunthaler's earlier design gave each instruction an adjacent word pointing to its cache ([ECOOP 2010](https://www.unibw.de/ucsrl/pubs/ecoop10.pdf)).

Combine the three ideas and an interpreter can do what a baseline JIT does with inline caches, just with one dispatch per instruction left over. That is exactly the gap a JIT tier closes later; see [[Tiering Policies and Warm-up]].

---

## ***How We Got Here***

---

*The pieces arrived separately: threaded code in the 1970s, superoperators and quick instructions in the 1990s, careful measurement of dispatch in the 2000s, type-driven quickening for Python in 2010, and production use in CPython from 2022. The 2020s added guaranteed tail calls and generated interpreters.*

```mermaid
timeline
    title Quickening and interpreter specialization
    1973 : Bell - threaded code
    1995 : Proebsting - superoperators for a C interpreter
    1996 : JVM spec - quick instructions after resolution
    2003 : Ertl and Gregg - replication and superinstructions vs mispredictions
    2010 : Brunthaler - quickening plus inline caching in CPython 3.1
    2015 : Rohou, Swamy, Seznec - dispatch folklore revisited
    2021 : Haberman - musttail tail-call dispatch for protobuf parsing
    2022 : CPython 3.11 ships PEP 659 specializing interpreter
    2023 : SpiderMonkey PBL interprets CacheIR with no JIT
    2025 : CPython 3.14 tail-calling interpreter, specialization in free-threaded build
    2026 : CPython 3.15 tail-calling interpreter in official Windows builds
```

- **Threaded code (1973).** Bell described code as a sequence of routine addresses, each routine ending by jumping to the next ([CACM 1973](https://cacmb4.acm.org/magazines/1973/6/11872-threaded-code)). Forth systems made it famous.
- **Superoperators (1995).** Proebsting showed that a C interpreter could be sped up two to three times by adding compound operators inferred automatically from usage patterns ([POPL 1995](https://www2.cs.arizona.edu/~collberg/Teaching/553/2011/Resources/superops.pdf)).
- **Java's quick instructions (1996).** An appendix of the JVM specification described `_quick` versions of constant-pool instructions, stressing that they "are not part of the virtual machine specification or instruction set" but "have proven to be an effective optimization" inside an implementation ([JVM spec 1.0.2](https://web.mit.edu/java_v1.0.2/www/vmspec/vmspec-31.html)). HotSpot keeps the idea as its bytecode *rewriter*, which produces internal "fast" bytecodes and can be switched off with the `RewriteBytecodes` flag ([JDK-8074345 review](https://mail.openjdk.org:443/pipermail/hotspot-runtime-dev/2015-March/014292.html), [JDK-8008243](https://bugs.openjdk.org/browse/JDK-8008243)).
- **Measuring dispatch (2003).** Ertl and Gregg quantified indirect-branch mispredictions and the gains from replication and superinstructions ([PLDI 2003](https://www.eecg.utoronto.ca/~steffan/carg/readings/optimizing-indirect-branch-prediction.pdf)).
- **Type-driven quickening for Python (2010).** Brunthaler combined inline caching and quickening in CPython 3.1 without a JIT: 77 generated arithmetic derivatives (such as `INCA_LONG_ADD`), 15 `FOR_ITER` derivatives and hand-written call variants, switched on after 500 activations of a code object. He reported "a speedup of up to a factor of 1.71", and up to 1.92 together with threaded code ([ECOOP 2010](https://www.unibw.de/ucsrl/pubs/ecoop10.pdf)). A companion paper added more uses of quickening: fixed-argument variants (a `BUILD_TUPLE` for three items), variants that skip redundant reference-count updates, and constants inlined into the instruction word, for up to 2.18x with threaded code ([DLS 2010](https://www.unibw.de/ucsrl/pubs/dls10.pdf)).
- **Folklore revisited (2015).** Rohou, Swamy and Seznec measured switch and threaded dispatch on newer cores ([CGO 2015](https://researchr.org/publication/RohouSS15)).
- **Tail-call dispatch (2021).** Josh Haberman used Clang's `musttail` to write upb's protobuf parser as small functions that tail-call each other, reaching "over 2GB/s, more than double the previous state of the art" (with other techniques too). His argument: "We have full control of the register allocation at every block boundary", and slow paths stay out of the fast paths ([Haberman, Apr 2021](https://blog.reverberate.org/2021/04/21/musttail-efficient-interpreters.html)); CPython later credited him among the sources of its tail-calling interpreter ([3.14 What's New](https://raw.githubusercontent.com/python/cpython/3.14/Doc/whatsnew/3.14.rst)).
- **CPython 3.11 (2022).** Mark Shannon's PEP 659 (written "with ideas inspired by Stefan Brunthaler") shipped. 3.11 was "between 10-60% faster than Python 3.10", 1.25x on average on the standard benchmark suite ([3.11 What's New](https://raw.githubusercontent.com/python/cpython/3.11/Doc/whatsnew/3.11.rst)).
- **SpiderMonkey PBL (2023).** Chris Fallin made SpiderMonkey's baseline interpreter portable C++ that interprets its CacheIR inline caches, for Wasm hosts ([Fallin, 2023](https://cfallin.org/blog/2023/10/11/spidermonkey-pbl/)).
- **CPython 3.14 (Oct 2025).** A new interpreter "uses tail calls between small C functions that implement individual Python opcodes", 3 to 5% faster on pyperformance with Clang 19 ([3.14 What's New](https://raw.githubusercontent.com/python/cpython/3.14/Doc/whatsnew/3.14.rst)). Nelson Elhage then showed that much of the first headline gain came from working around an LLVM 19 regression that had merged computed-goto dispatch jumps (332 indirect jumps in the eval function with Clang 18 against 3 with Clang 19); the corrected gain was "1-5% or so" ([Elhage, Mar 2025](https://blog.nelhage.com/post/cpython-tail-call/)).

---

## ***How It Works***

---

*CPython is the clearest production example, so most of this section follows one Python function through three CPython versions, then looks at the counters that decide when to specialize, the generator that builds the interpreter, and the dispatch question on real hardware. The rest shows the same idea in SpiderMonkey, the JVM and WebAssembly.*

### CPython - Watching One Function Specialize

Real output, run for this note on Linux x86-64 with CPython 3.11.18, 3.12.3 and 3.13.18. `dis.dis(f, adaptive=True)` shows the bytecode as the interpreter currently holds it, including quickened instructions.

```python
class P:
    def __init__(self, x): self.x = x

def f(p, n):
    total = 0
    for i in range(n):
        total = total + p.x * i
    return total

for _ in range(20): f(P(3), 100)
```

The loop body, before the first call and after 20 calls:

| CPython 3.11, before | 3.11, after 20 calls | 3.13, before | 3.13, after 20 calls |
|---|---|---|---|
| `RESUME` | `RESUME_QUICK` | `RESUME` | `RESUME_CHECK` |
| `LOAD_GLOBAL (range)` | `LOAD_GLOBAL_BUILTIN` | `LOAD_GLOBAL (range)` | `LOAD_GLOBAL_BUILTIN` |
| `FOR_ITER` | `FOR_ITER` | `FOR_ITER` | `FOR_ITER_RANGE` |
| `STORE_FAST (i)` | `STORE_FAST__LOAD_FAST` | `STORE_FAST (i)` | `STORE_FAST (i)` |
| `LOAD_FAST (total)` | `LOAD_FAST__LOAD_FAST` | `LOAD_FAST_LOAD_FAST (total, p)` | `LOAD_FAST_LOAD_FAST (total, p)` |
| `LOAD_ATTR (x)` | `LOAD_ATTR_INSTANCE_VALUE` | `LOAD_ATTR (x)` | `LOAD_ATTR_INSTANCE_VALUE` |
| `BINARY_OP (*)` | `BINARY_OP_MULTIPLY_INT` | `BINARY_OP (*)` | `BINARY_OP_MULTIPLY_INT` |
| `BINARY_OP (+)` | `BINARY_OP_ADD_INT` | `BINARY_OP (+)` | `BINARY_OP_ADD_INT` |
| `JUMP_BACKWARD` | `JUMP_BACKWARD_QUICK` | `JUMP_BACKWARD` | `JUMP_BACKWARD` |

What this shows:

- **Specialization is per site.** `p.x` became `LOAD_ATTR_INSTANCE_VALUE` (read the attribute straight from the object's inline values, guarded on the type's version); `*` and `+` became the compact-int versions; `range` became a builtin-global load with a cached dictionary version.
- **The 3.11 names show Java's heritage.** `RESUME_QUICK` and `JUMP_BACKWARD_QUICK` are one-shot quickened forms, alongside the type-specialized ones.
- **Superinstructions moved into the compiler.** In 3.11 `STORE_FAST__LOAD_FAST` and `LOAD_FAST__LOAD_FAST` (double underscore) appear only after quickening. In 3.12 the same double-underscore forms were already present before the first call. In 3.13 the bytecode compiler emits `LOAD_FAST_LOAD_FAST` directly as a real instruction, with both locals packed into one argument (`32` = local 2 in the high four bits, local 0 in the low four), and the 3.13 compiler did not fuse `STORE_FAST` + `LOAD_FAST` in this loop.
- **The bytecode array has holes.** In 3.11 `LOAD_ATTR` at offset 44 is followed by `LOAD_FAST` at 54: the 8 bytes between are four 16-bit inline cache entries.

### CPython - Families, Counters and De-specialization

CPython's internals docs define a **family**: one adaptive instruction (what the compiler emits) plus the specialized forms it can turn into. Every member has the same number of inline cache entries, and "the first entry is always the counter" ([InternalDocs](https://raw.githubusercontent.com/python/cpython/main/InternalDocs/interpreter.md)). In the 3.15 source there are 19 families; `BINARY_OP` alone has 16 specialized forms, from `BINARY_OP_ADD_INT` to `BINARY_OP_SUBSCR_DICT` and `BINARY_OP_EXTEND` ([bytecodes.c, 3.15](https://raw.githubusercontent.com/python/cpython/3.15/Python/bytecodes.c)).

The life of one instruction:

```mermaid
stateDiagram-v2
    [*] --> Adaptive: compiler emits BINARY_OP
    Adaptive --> Adaptive: counter not zero, run generic code, count down
    Adaptive --> Specialized: counter hits zero, specializer finds a form
    Adaptive --> Adaptive: specialization fails, back off longer
    Specialized --> Specialized: guard passes, fast path
    Specialized --> Specialized: guard fails, run generic code, count a miss
    Specialized --> Adaptive: enough misses, re-specialize
```

The counter is 16 bits: a 13-bit value and a 3-bit backoff exponent. Each failure to specialize restarts the countdown at a larger value, "near to 2**(2*b+1)" and one less than a prime (1, 6, 30, 126, 508, 2052, then 8190) ([pycore_backoff.h](https://raw.githubusercontent.com/python/cpython/main/Include/internal/pycore_backoff.h)). The tuning constants in `pycore_code.h`:

- **Warm-up of 1**: "we attempt to specialize the *second* time each instruction is executed", because executing twice is a good sign of hotness and "most types stabilize by the second execution".
- **Cool-down of 52**: "we attempt to re-specialize after 53 misses (a prime number, useful for avoiding artifacts if every nth value is a different type)" ([pycore_code.h](https://raw.githubusercontent.com/python/cpython/main/Include/internal/pycore_code.h)).

Checked directly on CPython 3.13.18:

```python
def add(a, b): return a + b
# 10 int calls, then float calls; the BINARY_OP site reads:
# fresh                    BINARY_OP
# after 10 int calls       BINARY_OP_ADD_INT
# after 1 float call       BINARY_OP_ADD_INT      (guard miss, generic add)
# after 52 float calls     BINARY_OP_ADD_INT
# after 53 float calls     BINARY_OP_ADD_FLOAT    (re-specialized)
```

Exactly 53 misses, as the comment says. During those 52 misses each call took the generic path, so a site whose type flips often pays for the guard *and* the generic code. The same backoff counters drive the experimental JIT: a backward jump must count down from 4000 before the trace JIT considers the loop, a value chosen to be "larger than ADAPTIVE_COOLDOWN_VALUE" so that bytecode re-specializes before a new trace is built ([pycore_backoff.h](https://raw.githubusercontent.com/python/cpython/main/Include/internal/pycore_backoff.h)). The specialized bytecode is the JIT's profile, the same role IC feedback plays in [[Deoptimization and Speculation]].

### CPython - The Interpreter Is Generated

Since 3.12, CPython's instructions are written once in a small DSL in `Python/bytecodes.c`, and a generator produces the `switch`/computed-goto interpreter, the tail-calling interpreter and the JIT's micro-ops from it ([InternalDocs](https://raw.githubusercontent.com/python/cpython/main/InternalDocs/interpreter.md)). A specialized instruction is a *macro* of small ops, real source from 3.15:

```c
macro(BINARY_OP_ADD_INT) =
    _GUARD_TOS_INT + _GUARD_NOS_INT + unused/5 + _BINARY_OP_ADD_INT + _POP_TOP_INT + _POP_TOP_INT;

op(_GUARD_NOS_INT, (left, unused -- left, unused)) {
    PyObject *left_o = PyStackRef_AsPyObjectBorrow(left);
    EXIT_IF(!_PyLong_CheckExactAndCompact(left_o));
}
```

Read it as: check the top two stack values are compact ints (`EXIT_IF` leaves the fast path on failure), skip the five cache entries this form does not use, add with `_PyCompactLong_Add`, release the operands. The adaptive form starts with a `specializing op` that tests the counter and calls `_Py_Specialize_BinaryOp` when it fires ([bytecodes.c, 3.15](https://raw.githubusercontent.com/python/cpython/3.15/Python/bytecodes.c)). Writing guards as separate ops is what lets the JIT later delete redundant ones, a small cousin of the generated tiers in [[Partial Evaluation and Self-Specializing Interpreters]] (Deegen).

### When Is a Specialization Worth It

CPython's docs give the test. With $T_\text{base}$ the mean time of the generic instruction, $T_i$ and $N_i$ the time and count of each specialized form, and $T_\text{miss}$, $N_\text{miss}$ for misses (including the generic work):

$$
T_\text{adaptive} = \frac{\sum_i T_i N_i + T_\text{miss} N_\text{miss}}{\sum_i N_i + N_\text{miss}}, \qquad \text{benefit} = \frac{T_\text{base}}{T_\text{adaptive}}
$$

In words: the average cost per execution is the weighted mix of fast hits and slow misses, and a family pays off when that mix beats the generic instruction. `LOAD_GLOBAL` is "near ideal" because misses almost never happen; `LOAD_ATTR` and calls are harder because they need many forms to keep misses low, while each extra branch inside a form raises $T_i$ ([InternalDocs](https://raw.githubusercontent.com/python/cpython/main/InternalDocs/interpreter.md)). The docs also ask that caches stay small "to reduce pressure on the CPU's data cache".

### Dispatch on a Modern CPU - A Small Measurement

To see whether dispatch style still matters on its own, this note ran a four-opcode toy VM (`acc += i; i -= 1; loop while i != 0`, 900 million instructions) in the three styles, compiled with Clang 18 `-O2` on an Intel Xeon at 2.1 GHz. The `musttail` handler compiles to almost nothing:

```asm
h_add:                         ; acc += i, then dispatch
  add    %rcx,%rdx             ; acc lives in a register argument
  movzbl 0x2(%rdi),%eax        ; next opcode
  add    $0x2,%rdi             ; pc++
  lea    tbl(%rip),%r8
  jmp    *(%r8,%rax,8)         ; tail call = indirect jump
```

Three runs each: switch 0.76 to 0.83 ns per instruction, computed goto 0.79 to 0.84, tail calls 0.81 to 0.86. All three are within run-to-run noise, even though the `switch` build had one shared indirect jump and the computed-goto build had one per handler. This matches the 2015 "don't trust folklore" finding that misprediction in `switch` interpreters fell steeply from Nehalem to Haswell ([CGO 2015](https://researchr.org/publication/RohouSS15), [python-dev summary](https://mail.python.org/pipermail/python-dev/2015-August/141172.html)), and it supports Ken Jin's reading that CPython's tail-call gains come from compiler optimization of small handlers, not from the jump itself. Caveat: a four-opcode loop is far more predictable than real bytecode and has no helpers to inline, so this shows only that dispatch *alone* is no longer the bottleneck on this core.

### SpiderMonkey PBL - Interpreting the Inline Caches

SpiderMonkey's normal baseline interpreter is machine code generated at startup and its inline caches are compiled stubs, so neither exists where code generation is forbidden. The Portable Baseline Interpreter (2023) is a hand-written C++ interpreter loop that "does not require any runtime code generation", plus a C++ interpreter for **CacheIR**, the small IR that SpiderMonkey's IC stubs are written in ([Fallin, 2023](https://cfallin.org/blog/2023/10/11/spidermonkey-pbl/)). So an IC is a short CacheIR program attached to a site, and PBL interprets it: inline caching with an extra level of interpretation.

Two lessons from the post:

- **Interpreted ICs are not free.** Profiling showed ICs made some operators such as `Add` about twice as slow, so PBL uses ICs only for property accesses and calls to built-ins and runs other opcodes generically: "use ICs only where they help!" This is CPython's $T_\text{miss}$ argument in another form.
- **Numbers.** 1.26x on Octane (the post does not name the baseline; the generic interpreter is implied), wall-clock CPU time cut by 42% and 17% in two real Wasm applications, and 1.58x (up to about 2.4x) once the interpreter is specialized ahead of time with weval ([Fallin, 2023](https://cfallin.org/blog/2023/10/11/spidermonkey-pbl/); weval is covered in [[Partial Evaluation and Self-Specializing Interpreters]]).

### The JVM - Quick Bytecodes and the Rewriter

Java bytecode is statically typed, so it has little to specialize on types; what it has is **resolution**. `getfield #12` names a field symbolically through the constant pool. The first execution resolves it to an offset and checks access; after that the work is pure overhead. The 1996 JVM specification's appendix described rewriting such instructions to `_quick` forms that use the resolved information directly, as an implementation technique rather than part of the instruction set ([JVM spec 1.0.2](https://web.mit.edu/java_v1.0.2/www/vmspec/vmspec-31.html)). HotSpot's template interpreter keeps this as the *rewriter*, producing internal bytecodes such as `_fast_igetfield`, `_fast_aload_0` and `_fast_iaccess_0` ([bytecodes.hpp](https://raw.githubusercontent.com/openjdk/jdk/master/src/hotspot/share/interpreter/bytecodes.hpp)); the `RewriteBytecodes` flag controls it, and a 2015 change turned rewriting back on for classes in the class data sharing archive ([JDK-8074345](https://mail.openjdk.org:443/pipermail/hotspot-runtime-dev/2015-March/014292.html), [JDK-8008243](https://bugs.openjdk.org/browse/JDK-8008243)). For type-driven dispatch the JVM relies on its JITs instead; see [[Virtual and Interface Dispatch]].

### Wasm - Interpreting In Place

WebAssembly is the opposite case: bytecode that must not be rewritten. Titzer's Wizard engine interprets Wasm bytecode *in place*, without translating it to an internal format first ([OOPSLA 2022, arXiv 2205.01183](https://arxiv.org/abs/2205.01183)). Wasm branches name their target by nesting depth, so the validator builds a per-function side-table as it checks the code; each entry gives the jump distance, the next side-table position and how many values to keep and pop, and functions without branches need no table. The side-table costs about 30% of the bytecode's size, where rewriting interpreters use 2 to 4 times the original size, and building it is about ten times cheaper than the cheapest rewriting. Speed is the price: the rewriting interpreter wasm3 was the fastest interpreter measured, and Wizard roughly matched the faster WAMR mode only on short benchmarks ([arXiv 2205.01183](https://arxiv.org/pdf/2205.01183)). So rewriting a whole module up front is itself a one-shot quickening, and it still pays at steady state.

### One Idea Across Engines

| Engine | What gets rewritten | Driven by | Where cached data lives | Dispatch |
|---|---|---|---|---|
| **CPython 3.11+** | Opcode in the bytecode array | Types and values seen, with backoff counters | 16-bit cache entries after the instruction | Switch, computed goto, or tail calls (3.14+) |
| **Brunthaler 2010** | Opcode | Types seen | Pointer word next to each instruction | Switch or threaded |
| **HotSpot** | Opcode, once | Constant-pool resolution | Resolved constant-pool cache | Template interpreter (generated assembly) |
| **SpiderMonkey PBL** | IC chain at the site | Types and shapes seen | CacheIR stubs, interpreted | C++ loop |
| **Truffle Bytecode DSL** | Opcode ("quickening, on by default") | Types seen | Node and bytecode fields | Generated Java interpreter, tail-call threading since GraalVM 25.1 |
| **Deegen (LuaJIT Remake)** | Opcode, optional | Types seen | Inline caches in the generated interpreter | Register-pinned tail calls |
| **Wizard (Wasm)** | Nothing | n/a | Side-table for branches | In-place |

Truffle and Deegen details are in [[Partial Evaluation and Self-Specializing Interpreters]].

---

## ***Where It Is Now***

---

*As of December 2026, CPython is the reference production specializing interpreter and has made the tail-calling build its official Windows build; the specialized bytecode is now also the profile for CPython's JIT. Outside Python, the no-JIT interpreter is a growing target because of WebAssembly and iOS, and languages are adding guaranteed tail calls so interpreters can be written in the tail-call style.*

- **CPython 3.15 (released 9 Oct 2026).** The 3.15 source has 19 specializable families. The official Windows x64 binaries now use the tail-calling interpreter, built with MSVC 18: 15 to 20% geometric-mean speedup on pyperformance over the `switch` interpreter on a Ryzen 7 5800X, 14% for large pure-Python libraries and up to 40% for long-running small scripts ([3.15 What's New](https://raw.githubusercontent.com/python/cpython/3.15/Doc/whatsnew/3.15.rst)). The experimental JIT, which builds on specialized bytecode, is 7 to 8% faster than the fully optimized interpreter on x86-64 Linux and 11 to 12% faster than the tail-calling interpreter on AArch64 macOS, with a new tracing frontend that records actual execution paths ([3.15 What's New](https://raw.githubusercontent.com/python/cpython/3.15/Doc/whatsnew/3.15.rst), [Phoronix, Oct 2026](https://www.phoronix.com/news/Python-3.15-Released)). The new sampling profiler can show "which bytecode instructions are executing, including specializations from the adaptive interpreter" ([3.15 What's New](https://raw.githubusercontent.com/python/cpython/3.15/Doc/whatsnew/3.15.rst)).
- **Free-threaded CPython.** Since 3.14 "the specializing adaptive interpreter (PEP 659) is now enabled in free-threaded mode", helping bring the single-thread penalty to "roughly 5-10%" ([3.14 What's New](https://raw.githubusercontent.com/python/cpython/3.14/Doc/whatsnew/3.14.rst)); see [[Free-Threaded CPython]] for thread-local bytecode.
- **Tail-call dispatch spreads.** Besides Clang's `musttail`, the CPython docs list MSVC 14.50 (x64) and 14.52 (ARM64) as minimums for the tail-calling interpreter, and require compilers to prove no local's address escapes into the tail call ([InternalDocs](https://raw.githubusercontent.com/python/cpython/main/InternalDocs/interpreter.md)). GraalVM 25.1 Truffle added tail-call threading between bytecode handlers ([[Partial Evaluation and Self-Specializing Interpreters]]). Rust's `become` is still a nightly feature. Matt Keeter's tail-call interpreter for the Uxn virtual CPU, in safe Rust with `become` and an `extern "rust-preserve-none"` convention, ran Mandelbrot in 76 ms on an M1 against 125 ms for his `match`-based interpreter and 87 ms for his hand-written assembly; on x86-64 it was 175 ms against 264 and 168. Compiled to WebAssembly it was much slower than the `match` version (905 against 244 ms in Chrome), since Wasm engines handle that style poorly ([Keeter, Apr 2026](https://www.mattkeeter.com/blog/2026-04-05-tailcall/)). See [[Guaranteed Tail Calls]].
- **Branch prediction for interpreters, again.** Zheng and Sasaki report that CPython server workloads still show high indirect-branch misprediction, and propose a small hardware lookahead unit fed by about 50 lines of CPython changes: with about 1.3 KB of storage it cut bytecode-dispatch mispredictions by 73.7% against a 16 KB ITTAGE predictor and raised IPC by 3.2% on average (up to 7.8%), evaluated on CPython 3.13 in simulation ([arXiv 2609.34263](https://arxiv.org/abs/2609.34263)).
- **No-JIT JavaScript.** PBL is the path for SpiderMonkey on Wasm hosts, with weval as an ahead-of-time specializer on top ([Fallin, 2023](https://cfallin.org/blog/2023/10/11/spidermonkey-pbl/)).
- **Generated interpreters.** Deegen (OOPSLA 2026) generates an interpreter with quickening and inline caches that beat LuaJIT's hand-written interpreter by 1.31x on average; see [[Partial Evaluation and Self-Specializing Interpreters]].

---

## ***Trade-offs & Open Problems***

---

*Specializing an interpreter is cheap insurance when types are stable and a tax when they are not. The open questions are about where the miss costs hide, how much the dispatch style still matters, and how the interpreter's choices bind the JIT that comes after it.*

| Trade-off | Why it bites |
|---|---|
| **Polymorphic sites** | A site that alternates types pays the guard *and* the generic path, and with CPython's 53-miss cool-down it may stay specialized to the wrong type for a while |
| **Code size and caches** | Every specialized form adds handler code; Brunthaler warned that quickening grows the dispatch loop and may hurt CPUs with small instruction caches ([ECOOP 2010](https://www.unibw.de/ucsrl/pubs/ecoop10.pdf)). Inline cache entries make bytecode larger and use data cache |
| **Mutable bytecode** | Rewritten bytecode cannot simply live in read-only or shared memory: HotSpot had to reconcile its rewriter with class data sharing, and CPython keeps cache entries zeroed in serialized code because the `marshal` format "must be independent of the machine byte order" ([InternalDocs](https://raw.githubusercontent.com/python/cpython/main/InternalDocs/interpreter.md)) |
| **Threads** | Two threads rewriting the same instruction can see torn state; CPython's free-threaded build specializes per-thread copies, which costs memory ([[Free-Threaded CPython]], [[Concurrent JIT Compilation]]) |
| **Toolchain dependence** | Dispatch performance hinges on the C compiler: an LLVM 19 change silently undid computed-goto dispatch for CPython until fixed, and tail-call builds need specific compiler versions ([Elhage, 2025](https://blog.nelhage.com/post/cpython-tail-call/)) |
| **Debuggers and profilers** | Tools that read bytecode must understand specialized forms; CPython exposes them with `dis --specialized` (3.14) and the 3.15 profiler's opcode mode |

Open problems:

- **How much does dispatch still matter?** Older studies gave large gains to threaded code and replication; newer predictors shrink them, and recent gains come from compiler optimization of small handlers. A clean, multi-CPU study of switch vs goto vs tail calls on real interpreters would settle what is left. A 2026 hardware proposal argues the opposite direction: that dispatch misprediction is still large enough on server workloads to justify interpreter-aware predictor hardware ([arXiv 2609.34263](https://arxiv.org/abs/2609.34263)).
- **Choosing families.** CPython adds specializations by judgment and measurement ("requiring judgement and experimentation", per the internals docs). Profile-driven or automatic selection of forms, as Proebsting did for superoperators, is not used in production.
- **One profile for two tiers.** When the interpreter's specialized bytecode is also the JIT's profile, a poor interpreter choice (for example a site specialized to its first, unrepresentative type) misleads the JIT too. How [[Tiering Policies and Warm-up]] should account for that is open.
- **No-JIT ceilings.** PBL found interpreted ICs slower than generic code for some operators. How close an interpreter with interpreted ICs and ahead-of-time partial evaluation can get to a baseline JIT, on Wasm and iOS, is an active question.

---

## ***Resources***

---

*Primary sources first, then CPython's own documentation and source, then engineering posts.*

**Papers**
- [Threaded Code](https://cacmb4.acm.org/magazines/1973/6/11872-threaded-code): James R. Bell, CACM 16(6), 1973.
- [Optimizing an ANSI C Interpreter with Superoperators](https://www2.cs.arizona.edu/~collberg/Teaching/553/2011/Resources/superops.pdf): Todd Proebsting, POPL 1995.
- [Optimizing Indirect Branch Prediction Accuracy in Virtual Machine Interpreters](https://www.eecg.utoronto.ca/~steffan/carg/readings/optimizing-indirect-branch-prediction.pdf): M. Anton Ertl and David Gregg, PLDI 2003.
- [Inline Caching Meets Quickening](https://www.unibw.de/ucsrl/pubs/ecoop10.pdf): Stefan Brunthaler, ECOOP 2010.
- [Efficient Interpretation Using Quickening](https://www.unibw.de/ucsrl/pubs/dls10.pdf): Stefan Brunthaler, DLS 2010.
- [Branch Prediction and the Performance of Interpreters: Don't Trust Folklore](https://researchr.org/publication/RohouSS15): Erven Rohou, Bharath Narasimha Swamy, André Seznec, CGO 2015.
- [A Fast In-Place Interpreter for WebAssembly](https://arxiv.org/abs/2205.01183): Ben L. Titzer, OOPSLA 2022.
- [Improving Indirect Branch Prediction in Interpreters via Hardware/Software Co-Design](https://arxiv.org/abs/2609.34263): Zheng and Sasaki, arXiv 2026.
- [Rohou et al. results as summarized on python-dev](https://mail.python.org/pipermail/python-dev/2015-August/141172.html): Aug 2015.

**Specifications and official docs**
- [PEP 659: Specializing Adaptive Interpreter](https://peps.python.org/pep-0659/): Mark Shannon, 2021.
- [CPython InternalDocs: The bytecode interpreter](https://raw.githubusercontent.com/python/cpython/main/InternalDocs/interpreter.md).
- CPython source: [bytecodes.c (3.15)](https://raw.githubusercontent.com/python/cpython/3.15/Python/bytecodes.c), [pycore_backoff.h](https://raw.githubusercontent.com/python/cpython/main/Include/internal/pycore_backoff.h), [pycore_code.h](https://raw.githubusercontent.com/python/cpython/main/Include/internal/pycore_code.h).
- What's New: [3.11](https://raw.githubusercontent.com/python/cpython/3.11/Doc/whatsnew/3.11.rst), [3.14](https://raw.githubusercontent.com/python/cpython/3.14/Doc/whatsnew/3.14.rst), [3.15](https://raw.githubusercontent.com/python/cpython/3.15/Doc/whatsnew/3.15.rst).
- [The Java Virtual Machine Specification 1.0.2, "An Optimization"](https://web.mit.edu/java_v1.0.2/www/vmspec/vmspec-31.html): Sun, 1996.

**Engineering posts**
- [SpiderMonkey's Portable Baseline Interpreter](https://cfallin.org/blog/2023/10/11/spidermonkey-pbl/): Chris Fallin, 2023.
- [Performance of the Python 3.14 tail-call interpreter](https://blog.nelhage.com/post/cpython-tail-call/): Nelson Elhage, Mar 2025.
- [Tail-calling interpreter, no longer sorry](https://fidget-spinner.github.io/posts/no-longer-sorry.html): Ken Jin, Dec 2025.
- [Parsing Protobuf at 2+GB/s: How I Learned to Love Tail Calls in C](https://blog.reverberate.org/2021/04/21/musttail-efficient-interpreters.html): Josh Haberman, Apr 2021 (with a 2025 update on `preserve_most` and `preserve_none`).
- [A tail-call interpreter in (nightly) Rust](https://www.mattkeeter.com/blog/2026-04-05-tailcall/): Matt Keeter, Apr 2026.
- [Python 3.15 Released With Experimental JIT Compiler Running Faster](https://www.phoronix.com/news/Python-3.15-Released): Phoronix, Oct 2026.
- HotSpot rewriter threads: [JDK-8074345 review](https://mail.openjdk.org:443/pipermail/hotspot-runtime-dev/2015-March/014292.html), [JDK-8008243](https://bugs.openjdk.org/browse/JDK-8008243).

**Talks**
- Brandt Bucher, "Inside CPython 3.11's new specializing, adaptive interpreter", PyCon US 2023 (linked from the CPython internals docs).

---

## ***Related Notes***

---

*Where the interpreter's specializations come from and where they lead.*

- [[Inline Caches and Code Patching]] — The same caching idea in compiled code, where the cache lives in patched machine code or shared stubs.
- [[Partial Evaluation and Self-Specializing Interpreters]] — Self-specializing interpreters taken to their limit: Truffle node rewriting, PyPy, weval and Deegen.
- [[JIT Compilation]] — The tier that turns specialized bytecode into machine code; copy-and-patch and CPython's JIT.
- [[Copy-and-Patch Compilation]] — How CPython's JIT turned each micro-op into a compiled stencil.
- [[Tiering Policies and Warm-up]] — When to stay in the interpreter and when to tier up, and why counters use backoff.
- [[Deoptimization and Speculation]] — Guards and fallbacks in compiled code, the big cousin of `EXIT_IF` and de-specialization.
- [[Free-Threaded CPython]] — Thread-local bytecode so specialization stays safe without the GIL.
- [[Calling Conventions and ABIs]] — `preserve_none` and `musttail`, the conventions under tail-call dispatch.
- [[Guaranteed Tail Calls]] — (planned) Language and compiler support for the tail-call interpreter style.
- [[WebAssembly]] — A target with no runtime code generation, where interpreters and in-place execution matter most.
- [[JIT Code Memory Protection]] — (planned) Why rewriting machine code is hard, and why rewriting bytecode avoids it.
- [[Virtual and Interface Dispatch]] — (planned) How statically typed VMs make calls cheap without interpreter specialization.
- [[Mixed-Mode AOT Binaries]] — (planned) Interpreters placed back inside AOT executables, where these techniques set the speed of cold code.
- [[Multi-Stage Programming]] — (planned) Staging as the programmer-controlled way to specialize code.
- [[Concurrent JIT Compilation]] — (planned) Safe installation of code and cache updates across threads.
- [[Jump Threading]] — (planned) A CFG optimization whose name sounds alike but is unrelated to threaded code.
- [[Code Layout]] — Instruction-cache pressure from many specialized handlers.
- [[Microarchitectural Performance Models]] — Branch prediction and why dispatch costs changed.
- [[Profile-Guided Optimization]] — Specialized bytecode is a profile; PGO builds of the interpreter itself matter for every dispatch style.
- [[Compiler Benchmarking Methodology]] — Why the tail-call interpreter's first numbers needed correcting.
