---
tags:
  - compilers
  - toolchains
  - stack
  - static-analysis
  - embedded
  - safety-critical
  - abstract-interpretation
  - call-graph
  - gcc
  - llvm
  - rust
  - zig
  - linux-kernel
status: complete
sources:
  - https://gcc.gnu.org/onlinedocs/gcc/Developer-Options.html
  - https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html
  - https://gcc.gnu.org/gcc-4.6/changes.html
  - https://gcc.gnu.org/pipermail/gcc-patches/2008-February/233561.html
  - https://lists.llvm.org/pipermail/all-commits/Week-of-Mon-20210510/053090.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210412/904902.html
  - https://doc.rust-lang.org/unstable-book/compiler-flags/emit-stack-sizes.html
  - https://blog.japaric.io/stack-analysis/
  - https://github.com/dragazo/cargo-call-stack
  - https://docs.rs/crate/cargo-call-stack/latest
  - https://docs.rs/flip-link
  - https://doc.rust-lang.org/clippy/lint_configuration.html
  - https://internals.rust-lang.org/t/cap-functions-stack-usage/20340
  - https://lists.llvm.org/pipermail/llvm-dev/2017-October/118361.html
  - https://gh.hhj520.top/ziglang/zig/issues/1006
  - https://gh.hhj520.top/ziglang/zig/issues/1639
  - https://alastairreid.github.io/papers/EMSOFT_03
  - https://flint.cs.yale.edu/publications/veristack.html
  - https://www.cs.yale.edu/homes/qcar/data/veristack-paper.pdf
  - https://www.absint.com/stackanalyzer/slides/StackAnalyzer_slides.pdf
  - https://docs.adacore.com/live/wave/gnatstack/html/gnatstack_ug/The_GNATstack_Tool.html
  - https://en.wikipedia.org/wiki/The_Power_of_10:_Rules_for_Developing_Safety-Critical_Code
  - https://www.github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch13.md
  - https://lzz5235.gitbooks.io/elinux/content/zh/dev_portals/System_Size/Kernel_Small_Stacks/Kernel_Small_Stacks.html
  - https://lkml.iu.edu/hypermail/linux/kernel/1405.3/01936.html
  - https://lkml.indiana.edu/hypermail/linux/kernel/2211.3/01645.html
  - https://lwn.net/Articles/1069627/
  - https://lkml.iu.edu/2604.3/01645.html
  - https://docs.kernel.org/bpf/bpf_design_QA.html
  - https://lkml.iu.edu/hypermail/linux/kernel/2010.2/01884.html
  - https://lwn.net/Articles/1105661/
  - https://absint.com/mtu_fh.htm
  - https://docs.yoctoproject.org/pipermail/linux-yocto/2014-July/002869.html
  - https://gcc.gnu.org/onlinedocs/gcc-10.5.0/gcc/Developer-Options.html
created: 2026-12-11
updated: 2026-12-12
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#A Stack Bound Is a Longest Path|A Stack Bound Is a Longest Path]]
    - [[#What Breaks the Longest Path|What Breaks the Longest Path]]
    - [[#Bounds Versus High-Water Marks|Bounds Versus High-Water Marks]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Per-Function Numbers From the Compiler|Per-Function Numbers From the Compiler]]
    - [[#Two Warnings That Look Alike|Two Warnings That Look Alike]]
    - [[#From Frames to a Whole-Program Bound|From Frames to a Whole-Program Bound]]
    - [[#Checking the Bound Against a Painted Stack|Checking the Bound Against a Painted Stack]]
    - [[#Optimization Changes the Answer|Optimization Changes the Answer]]
    - [[#Interrupts and Several Stacks|Interrupts and Several Stacks]]
    - [[#Binary Analyzers - StackAnalyzer and GNATstack|Binary Analyzers - StackAnalyzer and GNATstack]]
    - [[#Verified Bounds - CompCert|Verified Bounds - CompCert]]
    - [[#Rust - Stack Sizes, cargo-call-stack and flip-link|Rust - Stack Sizes, cargo-call-stack and flip-link]]
    - [[#Zig - Making Recursion Explicit|Zig - Making Recursion Explicit]]
    - [[#Kernel Stack Budgets|Kernel Stack Budgets]]
    - [[#The eBPF Verifier - A Compiler That Must Bound the Stack|The eBPF Verifier - A Compiler That Must Bound the Stack]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Static stack usage analysis answers "how much stack can this thread ever need?" before the program runs. The compiler knows each function's frame size; a whole-program tool adds those sizes along the deepest path of the call graph. Everything hard about it comes from the places where that path stops being finite or known.*

- **What it is.** Two layers. The **compiler** reports each function's own frame: GCC's `-fstack-usage` (since GCC 4.6, 2011) and Clang's (since LLVM 13, 2021) write a `.su` file, LLVM's `-fstack-size-section` puts the numbers in an ELF section, rustc exposes that as `-Z emit-stack-sizes`. A **whole-program analyzer** then walks the call graph and sums frames along the worst path: GCC's `-fcallgraph-info`, AdaCore's GNATstack, AbsInt's StackAnalyzer on the binary, `cargo-call-stack` for Rust.
- **Why it matters.** Embedded systems give each task and interrupt a fixed stack, often a few hundred bytes to a few KiB, and an overflow silently overwrites whatever sits next to it. Safety standards (DO-178C, ISO 26262, IEC 61508) ask for evidence that it can't happen ([StackAnalyzer](https://www.absint.com/stackanalyzer/slides/StackAnalyzer_slides.pdf)). Kernels have the same problem with a 16 KiB stack per thread.
- **What breaks it.** Recursion (cycles in the call graph), indirect calls (edges you can't see), dynamically sized frames (`alloca`, VLAs; see [[Dynamic Stack Allocation and Stack Probes]]), interrupts that stack on top of whatever is running, and code with no frame information (assembly, libraries). Every tool either rejects these, asks the user to annotate them, or reports a lower bound.
- **What this note shows.** GCC and Clang disagree by 8 bytes per function on the same code because GCC counts the return address and Clang doesn't. A call graph with one indirect call gives a bound of 16 bytes until the call's targets are annotated, then 1,064. A painted stack measures 1,048 bytes on the worst input and only 280 on a typical one, which is why testing alone isn't enough.
- **Late 2026:** the per-function tooling is mature and unchanged for years; the whole-program layer is still either commercial (StackAnalyzer, GNATstack), unofficial (`cargo-call-stack`, last released October 2024 and pinned to a 2022 nightly), or built into one system's verifier (eBPF, where a November 2026 series replaces the per-chain stack walk with a call-graph computation). Zig's accepted proposal to make recursion explicit and compute stack bounds remains unimplemented as far as this note could confirm.

---

## ***The Problem***

---

*A thread's stack is a fixed-size buffer that the compiler fills implicitly, one frame per call. Nobody writes "allocate 1 KiB here", so nobody checks it adds up, until it doesn't.*

On a desktop OS the main thread gets 8 MiB and a guard page, so overflow is rare and, with [[Dynamic Stack Allocation and Stack Probes|stack probes]], ends in a clean crash. Three environments don't have that luxury:

| Environment | Typical stack | What overflow does |
|---|---|---|
| Microcontroller with an RTOS | One stack per task, sized by hand; interrupts use the current or a shared stack | Overwrites another task's stack or static data. On Cortex-M the default layout grows the stack toward `.bss`/`.data`, so an overflow corrupts globals silently ([flip-link](https://docs.rs/flip-link)) |
| OS kernel | Linux x86-64: 16 KiB per thread since 2014 | Before guard-paged stacks, random memory corruption; Minchan Kim's 2014 crash had a 51-frame reclaim chain using 7,696 of 8,192 bytes ([LKML](https://lkml.iu.edu/hypermail/linux/kernel/1405.3/01936.html)) |
| Sandboxed code (eBPF) | 512 bytes, or 2 KiB combined over a call chain on x86-64 and arm64 JITs ([BPF Q&A](https://docs.kernel.org/bpf/bpf_design_QA.html)) | Rejected at load time: the verifier must prove the bound first |

What makes this hard isn't any single frame. A function's frame is a fixed number the compiler picks after register allocation. The difficulty is that the *peak* depends on which chain of calls is live at once, and that depends on control flow, function pointers, recursion depth and interrupt timing. Testing finds the peak of the runs you tried. The demo in [[#Checking the Bound Against a Painted Stack|Checking the Bound]] shows a typical input using a quarter of the worst case.

---

## ***Foundations***

---

*Three ideas carry the rest: the bound is a longest path in a weighted call graph, five things turn that graph into something you can't compute, and a measured peak is a lower bound, never an upper one.*

### A Stack Bound Is a Longest Path

*Give every function a weight (its frame) and every call an edge; the worst-case stack of an entry point is the heaviest path out of it.*

Let $F(f)$ be function $f$'s own frame in bytes and $\text{callees}(f)$ the functions it may call. For an acyclic call graph:

$$S(f) = F(f) + \max_{g \,\in\, \text{callees}(f)} S(g), \qquad S(f) = F(f) \text{ if } f \text{ calls nothing.}$$

*In plain English: a function needs its own frame plus whatever its hungriest callee needs, because only one callee is active at a time.* The max (not a sum) is why sequential calls don't add up: `a(); b();` needs $\max(S(a), S(b))$ on top of the caller's frame. Computing $S$ for every function is one pass in reverse topological order, linear in the size of the graph. Building the graph itself is the subject of [[Call Graph Construction]].

```mermaid
flowchart LR
    subgraph compile["Per translation unit (compiler)"]
        C1["source"] --> C2["optimize, register-allocate"]
        C2 --> C3["frame size F(f)<br/>.su file / .stack_sizes"]
        C2 --> C4["direct call edges<br/>.ci file / IR"]
    end
    subgraph whole["Whole program (analyzer)"]
        W1["merge graphs, add library and<br/>assembly frames"] --> W2["user annotations:<br/>indirect targets, recursion depth,<br/>dynamic frame bounds"]
        W2 --> W3["longest path per entry point<br/>(tasks, ISRs, threads)"]
        W3 --> W4["combine stacks that share memory<br/>(ISRs on task stacks)"]
    end
    C3 --> W1
    C4 --> W1
```

### What Breaks the Longest Path

*Each of these either removes edges you need, adds a cycle, or makes a weight unknown. Every tool handles the same five.*

| Problem | Why it breaks the formula | What tools do |
|---|---|---|
| **Recursion** | A cycle has no longest path; depth depends on input | Reject it (Power of Ten rule 1 bans "direct or indirect recursion", [Holzmann 2006](https://en.wikipedia.org/wiki/The_Power_of_10:_Rules_for_Developing_Safety-Critical_Code)); ask for a depth bound (StackAnalyzer, GNATstack); bound it only if the cycle uses no stack (`cargo-call-stack`) |
| **Indirect calls** | Targets of function pointers, vtables and trait objects aren't edges in the IR | Ask the user for targets (StackAnalyzer, GNATstack); guess from the type signature (`cargo-call-stack`, which then over- and under-connects) |
| **Dynamic frames** | `alloca` and VLAs make $F(f)$ depend on input | GCC marks them `dynamic`, or `dynamic,bounded` if it can bound them; tools ask for a user bound |
| **Interrupts** | A handler's frames land on top of whatever was running | Add the worst handler (or nesting chain) to every task, modulo when interrupts are disabled ([Regehr et al. 2003](https://alastairreid.github.io/papers/EMSOFT_03)) |
| **Unknown code** | Assembly, precompiled libraries and runtime helpers have no `.su` data | Analyze machine code (StackAnalyzer, `cargo-call-stack` on Cortex-M), or take a user-supplied number |

Andrew Kelley's 2017 request to LLVM for a stack-bound builtin listed the same preconditions: no external library calls, no `alloca`, no indirect calls, no non-tail recursion, and no inline assembly that moves the stack pointer ([llvm-dev](https://lists.llvm.org/pipermail/llvm-dev/2017-October/118361.html)).

### Bounds Versus High-Water Marks

*Measuring how deep a stack went is easy and always optimistic; computing how deep it could go is hard and, done right, always pessimistic. Safety arguments need the second.*

The dynamic technique is **stack painting**: fill the stack with a known byte, run, and find the lowest overwritten address. FreeRTOS does this per task: `uxTaskGetStackHighWaterMark()` returns "the minimum amount of remaining stack space that has been available since the task started executing", and overflow-check method 2 fills each new stack with a pattern and checks that the last 20 bytes are untouched at every context switch ([FreeRTOS book, ch. 13](https://www.github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch13.md)). Linux's `CONFIG_DEBUG_STACK_USAGE` zeroes new kernel stacks and logs each new low-water mark ([eLinux](https://lzz5235.gitbooks.io/elinux/content/zh/dev_portals/System_Size/Kernel_Small_Stacks/Kernel_Small_Stacks.html)).

$$\underbrace{\text{measured peak}}_{\text{runs you tried}} \;\le\; \text{true worst case} \;\le\; \underbrace{\text{static bound}}_{\text{sound analysis}}$$

*In plain English: a measurement can only miss paths, and a sound analysis can only include paths that never happen. The gap between them is either untested code or analysis pessimism, and you can't tell which without looking.* `cargo-call-stack`'s author reported a bound of 1,152 bytes against a measured 560 for an embedded CoAP server ([japaric](https://blog.japaric.io/stack-analysis/)); the verified CompCert bounds came out exactly 4 bytes above measurement ([Carbonneaux et al. 2014](https://www.cs.yale.edu/homes/qcar/data/veristack-paper.pdf)).

---

## ***How We Got Here***

---

*The idea came from embedded and safety-critical work, where it was a certification requirement; the compiler support came from Ada vendors; general-purpose compilers picked it up as a warning and a report; Rust and Zig revived it as a language question.*

```mermaid
timeline
    title Static stack usage analysis
    2003 : Regehr, Reid and Webb bound AVR stacks with interrupts by abstract interpretation of machine code
    2006 : Holzmann's Power of Ten bans recursion in NASA/JPL flight code
    2008 : GCC 4.4 adds -Wframe-larger-than (Linux uses it as CONFIG_FRAME_WARN)
    2011 : GCC 4.6 adds -fstack-usage for all languages (.su files)
    2014 : CompCert-based verified stack bounds (PLDI) · Linux x86-64 kernel stacks go from 8 to 16 KiB
    2017 : LLVM adds the .stack_sizes section · Kelley asks LLVM for a stack-bound builtin for Zig
    2018 : rustc -Z emit-stack-sizes (tracking issue #54192) · Zig proposal #1006 (explicit recursion with @stackSize)
    2019 : cargo-call-stack: whole-program stack analysis for embedded Rust
    2020 : GCC 10's manual documents -fcallgraph-info (VCG call graphs with stack sizes)
    2021 : Clang 13 adds -fstack-usage
    2024 : Rust internals thread asks for a per-function stack cap · Dynamic kernel stacks RFC
    2026 : Dynamic kernel stacks v2 for x86-64 (April) · BPF series computes call-chain stack depth on the call graph (November)
```

The two GCC options were built for Ada first: GNAT's user guide described static stack usage analysis from GCC 4.3, and GCC 4.6's release notes announce `-fstack-usage` as a new switch for every language ([GCC 4.6 changes](https://gcc.gnu.org/gcc-4.6/changes.html)). `-fcallgraph-info` is the other half GNATstack needs: per-file call graphs, decorated with the same stack numbers when given `su` ([GCC Developer Options](https://gcc.gnu.org/onlinedocs/gcc/Developer-Options.html)). GCC 10's manual is the earliest checked here that documents `-fcallgraph-info` ([GCC 10.5](https://gcc.gnu.org/onlinedocs/gcc-10.5.0/gcc/Developer-Options.html)); whether it first shipped in that release is not confirmed.

---

## ***How It Works***

---

*Demos run December 11, 2026 on Linux 6.18 x86-64 with GCC 13.3.0, Clang 18.1.3 and rustc 1.102.0-nightly. Each step builds one piece of the pipeline above, then the tool sections show who does the whole thing in practice.*

### Per-Function Numbers From the Compiler

*The compiler is the only party that knows the final frame size, because it is decided after inlining, register allocation and spilling. So it writes the number down.*

GCC's format has four tab-separated fields: location and name, mangled name (C prints none), bytes, and qualifiers. `static` means "a fixed number of bytes are allocated for the frame on function entry and released on function exit"; `dynamic` means "stack adjustments are made in the body of the function"; `bounded` means those adjustments have a compile-time upper bound, and then the number is that bound ([GCC docs](https://gcc.gnu.org/onlinedocs/gcc/Developer-Options.html)).

```c
__attribute__((noinline)) int checksum(const unsigned char *p, int n);   /* loop, no locals */
__attribute__((noinline)) int parse_header(const char *in) {
    char buf[256]; /* ... */ return checksum(...);
}
__attribute__((noinline)) int parse_body(const char *in, int n) {
    char tmp[n];   /* VLA */  /* ... */ return checksum(...);
}
int fib(int n) { return n < 2 ? n : fib(n-1) + fib(n-2); }
```

`gcc -O2 -fstack-usage -c app.c` writes `app.su`:

```text
app.c:5:31:checksum      8    static
app.c:8:31:parse_header  288  static
app.c:13:31:parse_body   48   dynamic
app.c:18:31:handle       32   static
app.c:22:5:fib           160  static
app.c:23:5:main          32   static
```

Reading it: `parse_header` is the return address (8), a saved `rbx` (8) and a 272-byte local area holding the 256-byte buffer, the [[Stack Protector and Canaries|stack-protector canary]] and alignment (its prologue is `push %rbx; sub $0x110,%rsp`). `parse_body`'s 48 is only the fixed part; the VLA comes on top, unbounded, so the flag says `dynamic` without `bounded`. `fib`'s 160 bytes is GCC 13 at `-O2` inlining `fib` into itself, which needs six saved registers and 104 bytes of spills; the number still says nothing about how deep the recursion goes.

**GCC and Clang count differently.** On the same file (`app2.c`, below) with `-fno-stack-protector`:

| Function | GCC 13 `.su` | Clang 18 `.su` | Clang `.stack_sizes` |
|---|---|---|---|
| `checksum` | 8 | 0 | 0x0 |
| `parse_header` | 272 | 264 | 0x108 = 264 |
| `parse_trailer` | 1040 | 1032 | 0x408 = 1032 |
| `dispatch` | 8 | 0 | 0x0 |

GCC includes the 8-byte return address the caller's `call` pushed; Clang reports only what the function itself allocates (its `parse_header` prologue is `push %rbx; sub $0x100,%rsp`, which is 264). Clang's commit says its format follows GCC's, "<source_file>:<line_number>:<function_name> <size_in_byte> <static/dynamic>", without the `bounded` qualifier ([LLVM c9b36a0, May 2021](https://lists.llvm.org/pipermail/all-commits/Week-of-Mon-20210510/053090.html)). An analyzer that mixes `.su` files from both compilers, or sums Clang numbers without adding return addresses, gets the wrong answer.

LLVM's other channel, `-fstack-size-section`, writes `.stack_sizes`: "an array of pairs of function symbol values (pointer size) and stack sizes (unsigned LEB128)", ELF only, and discarded by linkers unless a script keeps it ([Rust unstable book](https://doc.rust-lang.org/unstable-book/compiler-flags/emit-stack-sizes.html)). `llvm-readobj --stack-sizes` prints it, as in the last column above.

### Two Warnings That Look Alike

*`-Wframe-larger-than` catches big frames cheaply but can miss; `-Wstack-usage` is conservative and counts dynamic allocation. Neither looks at callees.*

| | `-Wframe-larger-than=N` | `-Wstack-usage=N` |
|---|---|---|
| Since | GCC 4.4 (approved February 2008, [gcc-patches](https://gcc.gnu.org/pipermail/gcc-patches/2008-February/233561.html)) | After `-fstack-usage` (release not confirmed here) |
| Precision | "approximate and not conservative"; real use "may be somewhat greater" | "conservative" |
| `alloca` and VLAs | Not included | Included; unbounded ones warn "might be unbounded" |
| Callees | Not counted | Not counted |

Quotes from [GCC Warning Options](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html). On the demo file, `-Wstack-usage=200` prints `stack usage is 288 bytes` for `parse_header` and `stack usage might be unbounded` for `parse_body`. The Linux kernel's `CONFIG_FRAME_WARN` passes the first one: 2048 bytes on 64-bit, 1024 on 32-bit, with exceptions such as 1280 for 32-bit KASAN builds ([Kconfig.debug patch, 2022](https://lkml.indiana.edu/hypermail/linux/kernel/2211.3/01645.html)). Rust's Clippy has a similar per-function lint, `large_stack_frames`, with a default `stack-size-threshold` of 512,000 bytes ([Clippy config](https://doc.rust-lang.org/clippy/lint_configuration.html)); it inspects unoptimized code, so it can only over-estimate ([Rust internals, 2024](https://internals.rust-lang.org/t/cap-functions-stack-usage/20340)).

### From Frames to a Whole-Program Bound

*Adding up the frames is a short script; knowing which frames to add is the whole difficulty. One indirect call is enough to make a naive answer wrong by a factor of 66.*

```c
typedef int (*handler_t)(const char *);
int parse_header(const char *in);   /* 256-byte buffer */
int parse_trailer(const char *in);  /* 1 KiB buffer */
handler_t table[2] = { parse_header, parse_trailer };
__attribute__((noinline)) int dispatch(const char *in) {
    return table[in[0] & 1](in);    /* target depends on input */
}
int main(int argc, char **argv) { return dispatch(argc > 1 ? argv[1] : "hi"); }
```

`gcc -O2 -fcallgraph-info=su` writes a VCG graph whose nodes carry the `.su` numbers. The indirect call appears as an edge to a placeholder:

```text
edge: { sourcename: "dispatch" targetname: "__indirect_call" label: "app2.c:18:12" }
edge: { sourcename: "parse_trailer" targetname: "checksum" label: "app2.c:14:12" }
```

A 40-line script implementing the longest-path formula over that file gives:

```text
main: 16 bytes via main -> dispatch
  caveat: indirect call
```

With one annotation, `dispatch=parse_header|parse_trailer`:

```text
main: 1064 bytes via main -> dispatch -> parse_trailer -> checksum
  caveat: unknown: strlen
  caveat: unknown: strncpy
```

That is the whole shape of every real tool's interface. GNATstack lists "the number of indirect calls" per subprogram and takes "potential targets for indirect calls" in a text file, along with bounds for unbounded frames and stack needs for external calls ([GNATstack UG](https://docs.adacore.com/live/wave/gnatstack/html/gnatstack_ug/The_GNATstack_Tool.html)). StackAnalyzer takes the same kinds of annotation for function pointers and recursion depth ([slides](https://www.absint.com/stackanalyzer/slides/StackAnalyzer_slides.pdf)). The remaining caveats are the libc string functions, which have no `.su` file; a real tool needs their numbers from the library vendor or from machine-code analysis. The first time `.su` input runs into `-flto`, there is another surprise: "When compiling with `-flto`, no callgraph information is output" ([GCC](https://gcc.gnu.org/onlinedocs/gcc/Developer-Options.html)), so LTO builds need a binary-level tool. See [[Linking and LTO]].

### Checking the Bound Against a Painted Stack

*The bound should sit just above the worst measurement, and well above a typical one.*

A harness fills 16 KiB below `main`'s stack pointer with `0xAA`, calls `dispatch`, then finds the deepest overwritten byte:

```text
arg=hi   deepest write 280 bytes below main's rsp
arg=ix   deepest write 1048 bytes below main's rsp
```

`"ix"` has an odd first byte, so it reaches `parse_trailer`. The bound below `main`'s frame is $8 + 1040 + 8 = 1056$ bytes (`dispatch`, `parse_trailer`, `checksum`). The measured 1,048 is 8 lower because GCC compiled `dispatch`'s call as a tail jump:

```text
<dispatch>:
  movzbl (%rdi),%eax
  lea    table(%rip),%rdx
  and    $0x1,%eax
  jmp    *(%rdx,%rax,8)      ; no new return address
```

so `dispatch`'s return address and `parse_trailer`'s are the same 8 bytes, which the sum counts twice. A sound analysis can be this pessimistic and still be right; a tool that understood tail calls would close the gap. The `"hi"` run used about a quarter of the worst case, which is the argument for static analysis in one line: a test suite that never sends an odd first byte would never see the deep path.

### Optimization Changes the Answer

*Frame sizes are only known after optimization, and optimization moves stack between functions. Inlining can shrink the total, grow it, or leave it alone, and compilers now guard against the bad case.*

Two helpers with 1 KiB buffers, called one after the other:

```c
static void a(void) { char x[1024]; use(x); }
static void b(void) { char y[1024]; use(y); }
void caller(void) { a(); b(); }
```

| Build | `caller`'s frame | Worst case through `caller` |
|---|---|---|
| Clang 18 `-O0` or `-O2 -fno-inline` | 0 (+1032 in `a` or `b`) | 1032 + return addresses |
| Clang 18 `-O2` (inlines both) | 1032 | 1032: the two buffers share one slot |
| GCC 13 `-O2` | 16 (+1040 in `a` or `b`) | GCC declined to inline: `--param large-stack-frame-growth limit reached` (from `-fdump-ipa-inline`) |
| GCC 13 `-O2`, `always_inline` | 1040 | Slots shared |
| GCC 13 `always_inline -fstack-reuse=none` | 2064 | The sum, since slots may not be reused |

So inlining two sequential calls is harmless only because the compiler [[Stack Frame Layout and Slot Coloring|reuses stack slots]] whose lifetimes don't overlap. Inlining into a loop or a recursive function is different: the callee's frame becomes permanent in every iteration or recursion level. GCC's inliner refuses inlines that would grow a frame past `large-stack-frame` (256 bytes) by more than `large-stack-frame-growth` (1000%), which is exactly what happened above. On the Rust internals forum, CAD97 put the risk the other way: inlining can turn "a maximum of two calls' stack usage into their sum" ([internals, 2024](https://internals.rust-lang.org/t/cap-functions-stack-usage/20340)).

Regehr, Reid and Webb turned this around: their tool used **stack-driven inlining**, choosing what to inline to *minimize* the bound, and cut stack requirements to about 40% of an un-inlined build and 68% of an aggressively inlined one on AVR systems ([EMSOFT 2003](https://alastairreid.github.io/papers/EMSOFT_03)). See [[Inlining]] and [[Register Allocation]] for where frame sizes come from.

### Interrupts and Several Stacks

*On a microcontroller the worst case for a task is its own deepest path plus the deepest interrupt that can arrive at that moment. Getting "at that moment" right is what makes the analysis precise.*

The naive formula adds the worst interrupt handler to every task:

$$S_{\text{task}} = S(\text{entry}) + \sum_{\text{nesting levels } \ell} \max_{h \in \ell} S(h)$$

*In plain English: the task's own worst case plus, for each level of interrupt nesting the hardware allows, the hungriest handler at that level.* That's sound but crude, because code often disables interrupts exactly in its deepest sections. Regehr et al.'s analysis ran context-sensitive [[Abstract Interpretation]] over AVR machine code to track the interrupt-enable bit along each path, which they call "essential" for accurate bounds; it handled programs of up to 30,000 lines of C in a few seconds ([EMSOFT 2003](https://alastairreid.github.io/papers/EMSOFT_03)).

StackAnalyzer goes one step further for RTOS systems: it reports each task and ISR separately, then lets the user combine them "using mathematical expressions over the analysis IDs" for preemption, shared stacks and ISRs ([slides](https://www.absint.com/stackanalyzer/slides/StackAnalyzer_slides.pdf)). `cargo-call-stack` draws exception handlers such as `SysTick` as separate roots and declines to compute a whole-program maximum when exceptions are present ([README](https://github.com/dragazo/cargo-call-stack)).

### Binary Analyzers - StackAnalyzer and GNATstack

*Production tools for certification take one of two inputs: the final binary, which needs no compiler cooperation, or compiler-emitted call graphs, which are cheaper and more precise about source-level structure.*

| | AbsInt StackAnalyzer | AdaCore GNATstack |
|---|---|---|
| Input | Linked executable (ELF, COFF); no debug info needed | Compiler output (`.su` and call graphs from GNAT/GCC) |
| Covers | Inline assembly, library functions, function pointers, recursion | Ada and C via GCC; dispatching calls counted as indirect |
| Needs from the user | Entry points, stack pointer info; targets for function pointers, recursion bounds | Indirect-call targets, unbounded frames, external call costs |
| Output | Bytes per task and ISR, annotated call graph, worst path | Worst case per entry point "together with the paths that lead to these stack needs", VCG call tree |
| Certification | DO-178B/C (used at Level A), ISO 26262, EN 50128, IEC 61508; qualification kits | Ada high-integrity users |

Sources: [StackAnalyzer slides](https://www.absint.com/stackanalyzer/slides/StackAnalyzer_slides.pdf), [GNATstack UG](https://docs.adacore.com/live/wave/gnatstack/html/gnatstack_ug/The_GNATstack_Tool.html). GNATstack's own guide says its results are most accurate with "no indirect calls, no variable-sized locals, no recursion, and full access to the environment", conditions "hard to meet fully with the Ada run-time libraries". Working from the binary is also what makes StackAnalyzer compiler-independent: the frame sizes are whatever the code actually subtracts from `sp`. It is used alongside CompCert in [[Verified Compilers|qualified toolchains]]: MTU reported that switching to CompCert cut worst-case stack use by about 40% versus the non-optimizing compiler it replaced ([AbsInt](https://absint.com/mtu_fh.htm)).

### Verified Bounds - CompCert

*The strongest result in the area: a stack bound proved at the C level that provably holds for the generated x86 assembly.*

Carbonneaux, Hoffmann, Ramananandro and Shao (PLDI 2014) modified CompCert so that the assembly semantics has one finite stack block instead of a separate block per frame, making overflow a possible failure ([paper](https://www.cs.yale.edu/homes/qcar/data/veristack-paper.pdf)). Then:

- **Cost metric.** Each call costs $M(f) = SF(f) + 4$: the Mach-level frame size plus 4 bytes of return address on x86-32. External functions cost 0.
- **Quantitative Hoare logic.** Assertions map states to numbers instead of booleans. $\{P\}\,S\,\{Q\}$ means $P$ bytes of stack cover running $S$ and $Q$ are left after; the call rule adds $M(f)$ on both sides. *In plain English: it's an accounting proof in the style of [[Amortized Resource Analysis|amortized analysis]], with stack bytes as the currency.*
- **Automatic analyzer.** For non-recursive code a verified tool derives the bound and emits the proof. Recursive functions need hand proofs with auxiliary state, such as a logarithmic bound for binary search.
- **Results.** Bounds for CertiKOS kernel functions (e.g. `sched_init` 232 bytes, `pmap_init` 176) and MiBench programs (`fft_float` 160, `MD5Transform` 128), each exactly 4 bytes above the measured use ([FLINT](https://flint.cs.yale.edu/publications/veristack.html)).

This is the same trace-preservation idea as CompCert's main theorem, extended to a quantity. See [[Verified Compilers]] and [[Loop Invariants and Hoare Logic]].

### Rust - Stack Sizes, cargo-call-stack and flip-link

*Embedded Rust built the open-source version of this pipeline in 2018–2019 on unstable flags, and it still runs on them.*

- **`-Z emit-stack-sizes`** (nightly, tracking issue #54192) is LLVM's `.stack_sizes`. A 4 KiB array function on rustc 1.102.0-nightly:

  ```text
  Functions: [foo::big]     Size: 0x1008
  Functions: [foo::small]   Size: 0x0
  ```

  Stable rustc 1.97 rejects the flag ("only accepted on the nightly compiler").
- **`cargo-call-stack`** builds with fat LTO, reads the optimized LLVM IR for the call graph and `.stack_sizes` for frames, and emits a Graphviz graph with local and maximum stack per function ([README](https://github.com/dragazo/cargo-call-stack)). Function pointers are matched by LLVM signature, plus trait and method names for trait objects ([japaric](https://blog.japaric.io/stack-analysis/)). Its limits are the general ones made concrete: LLVM erases `u32` vs `i32` and, with opaque pointers, most pointee types, so signature matching adds false edges; `core::fmt`'s type-erased function pointers and panic paths make programs that use `std` hard to analyze; inline assembly falls back to a Cortex-M-only machine-code pass. Why IR rather than MIR: optimized IR is "structurally close to the final binary", while MIR still has calls that LLVM will inline away. Latest release 0.1.16 (October 28, 2024; [docs.rs](https://docs.rs/crate/cargo-call-stack/latest)); last tested nightly 2022-09-20.
- **`flip-link`** is the cheap complement: a linker wrapper that puts the Cortex-M stack *below* `.bss` and `.data`, so an overflow runs off the end of RAM into a hardware fault instead of into statics ([docs.rs, 0.1.12, Nov 2025](https://docs.rs/flip-link)). It detects overflow, it doesn't prevent it, and it is the embedded cousin of the guard page in [[Dynamic Stack Allocation and Stack Probes]].
- **A language-level cap** was asked for in February 2024 ("assign a stack size to a function and check whether it fits"); the thread closed without an RFC ([internals](https://internals.rust-lang.org/t/cap-functions-stack-usage/20340)).

Rust's `async` changes the question rather than answering it: state held across `.await` points lives in the future object, whose size is a compile-time constant, so part of the "stack" becomes a typed value. See [[Async Functions Through Trait Objects]] and [[Green Threads and Virtual Threads]].

### Zig - Making Recursion Explicit

*Zig's design is the one language proposal that makes the call graph's cycles visible in the syntax, so the compiler can bound everything else.*

- **#157**: a builtin that tells you the maximum stack size of a function, so threads can be created with exactly the stack they need. Kelley asked llvm-dev in October 2017 for a post-optimization bound and for LLVM to report non-tail recursion so the front end could reject it ([llvm-dev](https://lists.llvm.org/pipermail/llvm-dev/2017-October/118361.html)). Manuel Jacob's reply suggested computing it from `MachineFrameInfo` and attaching bounds to function pointers.
- **#1006** (accepted): every call stays normal except the one edge that enters a cycle, which must be `@recursiveCall` and take a newly allocated stack of `@stackSize(function)` bytes; or `@limitedRecursiveCall`, which caps depth so the bound is the cycle's frame times the limit ([proposal](https://gh.hhj520.top/ziglang/zig/issues/1006)). The compiler errors if a normal call closes a cycle.
- **#1639** proposes the mechanics: a "post-comptime" value for `@stackSize`, `@declareStackUsage` for extern functions, and call-graph errors on recursion ([proposal](https://gh.hhj520.top/ziglang/zig/issues/1639)).

Status, as far as this note could check: #1006 is marked accepted, none of the three has shipped, and Zig's issue tracker now lives on Codeberg, where this run found no newer discussion. Treat the exact status as unconfirmed.

### Kernel Stack Budgets

*Linux has no whole-kernel stack bound; it uses per-frame warnings, a script, run-time high-water marks, a large fixed stack, and a guard page.*

| Tool | What it does |
|---|---|
| `CONFIG_FRAME_WARN` | Passes `-Wframe-larger-than=2048` (64-bit) or 1024 (32-bit) to every file |
| `scripts/checkstack.pl` | `objdump -d vmlinux \| scripts/checkstack.pl [arch]`: per-function frame sizes from the disassembly ([eLinux](https://lzz5235.gitbooks.io/elinux/content/zh/dev_portals/System_Size/Kernel_Small_Stacks/Kernel_Small_Stacks.html)) |
| `CONFIG_DEBUG_STACK_USAGE` | Zeroes stacks at creation; logs each new low-water mark |
| ftrace stack tracer | Records the deepest kernel stack seen and the call chain that produced it |
| `VMAP_STACK` | Guard pages around kernel stacks, so overflow faults instead of corrupting ([[Kernel Security Hardening]]) |

The budget itself has only grown. x86 had optional 4 KiB stacks until 2.6.37 (2010); x86-64 went from 8 to 16 KiB in 2014 ([backport, Jul 2014](https://docs.yoctoproject.org/pipermail/linux-yocto/2014-July/002869.html)) after a storage-reclaim chain overflowed 8 KiB, with Minchan Kim noting that 64-bit "stack usage ... was doubled compared to 32bit" and that arm64 was already at 16 KiB ([LKML](https://lkml.iu.edu/hypermail/linux/kernel/1405.3/01936.html)). Deep chains through file systems, memory reclaim and block I/O are why: there is no single entry point whose call graph is small, so the kernel can't do what an RTOS does.

The 2024–2026 **dynamic kernel stacks** work goes the other direction: populate stack pages on demand and fault in more. David Stevens' April 2026 v2 targets x86-64, motivated by Android, where 2,000–3,000 threads per system process put kernel stacks at 1–2% of a 4 GB device's memory, and estimates a 65–70% saving ([LWN](https://lwn.net/Articles/1069627/)). Dave Hansen called allowing kernel stack faults "fundamentally untenable"; Pasha Tatashin argued "99.999..%" of threads never exceed 4 KiB ([LKML, Apr 2026](https://lkml.iu.edu/2604.3/01645.html)). Both sides are arguing about the gap between measured peaks and the static worst case.

### The eBPF Verifier - A Compiler That Must Bound the Stack

*eBPF is the one mainstream system where a sound stack bound is a load-time requirement, so it shows the analysis at production scale.*

The verifier "computes the actual amount of stack used", and programs must fit 512 bytes, or 2 KiB "combined over its call chain" when JIT-compiled on x86-64 and arm64 ([BPF Design Q&A](https://docs.kernel.org/bpf/bpf_design_QA.html)). It can, because the eBPF call graph is known at load time: BPF-to-BPF calls are direct and there is "a limit to the number of nested bpf-to-bpf calls". Tail calls complicate it the same way interrupts do on microcontrollers, by stacking one program on another; since 2020 a caller that tail-calls may use at most 256 bytes, so "32 which is tailcall limit * 256 = 8k" is the worst case ([LKML, 2020](https://lkml.iu.edu/hypermail/linux/kernel/2010.2/01884.html)).

In November 2026 Alexei Starovoitov posted a series that replaces the verifier's walk over every call chain, whose count grows exponentially with the number of subprograms, with a computation over the call graph, the $S(f)$ recurrence above; in his test 28 such functions load in 0.7 ms instead of 24 seconds, and the frame limit rises from 16 to 32 ([LWN](https://lwn.net/Articles/1105661/)). Whether it has been merged is not confirmed here. See [[eBPF]] for the verifier.

---

## ***Where It Is Now***

---

*As of December 2026: per-function reporting is everywhere and stable; whole-program bounds are commercial, unofficial, or built into one system; the languages that want it built in haven't shipped it.*

- **GCC.** `-fstack-usage`, `-Wstack-usage=`, `-Wframe-larger-than=` and `-fcallgraph-info=su,da` are documented unchanged in the current manual; `-fcallgraph-info` still produces nothing under `-flto` ([GCC](https://gcc.gnu.org/onlinedocs/gcc/Developer-Options.html)).
- **Clang/LLVM.** `-fstack-usage` (no `bounded` qualifier, no return address) and `-fstack-size-section` (ELF only). No whole-program stack tool in the LLVM tree.
- **Rust.** `-Z emit-stack-sizes` is still nightly-only (rustc 1.102.0-nightly, December 11, 2026). `cargo-call-stack` 0.1.16 (October 2024) is the open-source whole-program tool; `flip-link` 0.1.12 (November 2025) is the common runtime safety net. Clippy's `large_stack_frames` is the stable per-function check.
- **Zig.** Accepted proposals #157, #1006 and #1639 describe compiler-computed bounds with explicit recursion; none confirmed shipped.
- **Certification tools.** StackAnalyzer and GNATstack remain the qualified options for DO-178C and ISO 26262 work.
- **Linux.** 16 KiB x86-64 kernel stacks; dynamic kernel stacks v2 under RFC since April 2026 with strong objections; a November 2026 BPF series computes call-chain stack depth on the call graph instead of walking every chain.

---

## ***Trade-offs & Open Problems***

---

*The analysis is simple where programs are simple. Every open problem is a way real programs aren't.*

- **Soundness versus usefulness.** A tool that assumes unknown calls use no stack gives a lower bound that looks like an answer (`cargo-call-stack` says so for blobs and inline assembly). A tool that refuses gives no answer. Certification tools take the middle: refuse, then accept user annotations, which moves the soundness burden to the annotator.
- **Indirect calls.** Signature matching is cheap and wrong both ways in LLVM IR, which has lost signedness and, since opaque pointers, pointee types. Better call graphs come from [[Pointer and Alias Analysis]] or from source-level types; see [[Call Graph Construction]] and [[Virtual and Interface Dispatch]].
- **Recursion.** Bounding it needs a ranking argument (depth as a function of input), which is a termination-and-resource proof, not a graph walk; CompCert's logic can, automatic tools mostly can't. The language-level answer is Zig's: make the cycle edge explicit. Tail calls remove some cycles ([[Tail Recursion Modulo Cons]]), but only if the compiler guarantees them.
- **Where the number comes from.** Frames are known only after optimization, so a source-level tool must re-run the compiler's decisions or read the output. Binary analysis is precise about frames but loses source structure; compiler output loses LTO and assembly. Mixing compilers mixes conventions (return address included or not).
- **Optimization can make the bound worse.** Inlining into loops, aggressive stack-slot layout, [[Sanitizers|ASan]]'s redzones (up to 3× stack) and [[Stack Protector and Canaries|stack protectors]] all add bytes. GCC's `large-stack-frame-growth` limit is a heuristic guard, not a guarantee.
- **Interrupts, threads and async.** Precise bounds need to know when interrupts are enabled; preemptive RTOS systems need to know which tasks can preempt which. Async runtimes move part of the stack into heap futures whose size is known, which is easier to bound but harder to see.
- **Kernels.** No entry point has a small call graph, so the practical tools are warnings, measurements and larger stacks. Whether demand-faulted stacks can be made safe is the live 2026 argument.

---

## ***Resources***

---

*Primary documents first, then tools and their documentation, then the demo environment.*

**Papers**

- John Regehr, Alastair Reid, Kirk Webb, [Eliminating Stack Overflow by Abstract Interpretation (EMSOFT 2003; TECS 2005)](https://alastairreid.github.io/papers/EMSOFT_03).
- Quentin Carbonneaux, Jan Hoffmann, Tahina Ramananandro, Zhong Shao, [End-to-End Verification of Stack-Space Bounds for C Programs (PLDI 2014)](https://www.cs.yale.edu/homes/qcar/data/veristack-paper.pdf); [FLINT project page](https://flint.cs.yale.edu/publications/veristack.html).
- Gerard Holzmann, [The Power of 10: Rules for Developing Safety-Critical Code (2006)](https://en.wikipedia.org/wiki/The_Power_of_10:_Rules_for_Developing_Safety-Critical_Code).

**Compilers**

- GCC, [Developer Options: -fstack-usage, -fcallgraph-info](https://gcc.gnu.org/onlinedocs/gcc/Developer-Options.html); [Warning Options: -Wframe-larger-than, -Wstack-usage](https://gcc.gnu.org/onlinedocs/gcc/Warning-Options.html); [GCC 4.6 changes](https://gcc.gnu.org/gcc-4.6/changes.html); [-Wframe-larger-than review (2008)](https://gcc.gnu.org/pipermail/gcc-patches/2008-February/233561.html).
- LLVM, [Clang -fstack-usage commit c9b36a0 (May 2021)](https://lists.llvm.org/pipermail/all-commits/Week-of-Mon-20210510/053090.html) and [review D100509](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20210412/904902.html).
- Rust, [-Z emit-stack-sizes](https://doc.rust-lang.org/unstable-book/compiler-flags/emit-stack-sizes.html); [Clippy lint configuration](https://doc.rust-lang.org/clippy/lint_configuration.html); [Cap function's stack usage (internals, 2024)](https://internals.rust-lang.org/t/cap-functions-stack-usage/20340).
- Zig, [Kelley's llvm-dev request (Oct 2017)](https://lists.llvm.org/pipermail/llvm-dev/2017-October/118361.html); proposals [#1006](https://gh.hhj520.top/ziglang/zig/issues/1006) and [#1639](https://gh.hhj520.top/ziglang/zig/issues/1639).

**Tools**

- AbsInt, [StackAnalyzer slides](https://www.absint.com/stackanalyzer/slides/StackAnalyzer_slides.pdf).
- AdaCore, [GNATstack User's Guide](https://docs.adacore.com/live/wave/gnatstack/html/gnatstack_ug/The_GNATstack_Tool.html).
- Jorge Aparicio, [Implementing a static stack usage analysis tool (2019)](https://blog.japaric.io/stack-analysis/); [cargo-call-stack README](https://github.com/dragazo/cargo-call-stack); [docs.rs release](https://docs.rs/crate/cargo-call-stack/latest).
- Knurling, [flip-link](https://docs.rs/flip-link).
- FreeRTOS, [Mastering the FreeRTOS Kernel, ch. 13 (stack checks)](https://www.github.com/FreeRTOS/FreeRTOS-Kernel-Book/blob/main/ch13.md).

**Linux**

- [eLinux, Kernel Small Stacks](https://lzz5235.gitbooks.io/elinux/content/zh/dev_portals/System_Size/Kernel_Small_Stacks/Kernel_Small_Stacks.html); Minchan Kim, [x86_64: expand kernel stack to 16K (May 2014)](https://lkml.iu.edu/hypermail/linux/kernel/1405.3/01936.html); [FRAME_WARN KASAN patch (2022)](https://lkml.indiana.edu/hypermail/linux/kernel/2211.3/01645.html).
- [Dynamic Kernel Stacks v2 (LWN, Apr 2026)](https://lwn.net/Articles/1069627/); [review thread](https://lkml.iu.edu/2604.3/01645.html).
- [BPF Design Q&A](https://docs.kernel.org/bpf/bpf_design_QA.html); [tail-call stack limit (2020)](https://lkml.iu.edu/hypermail/linux/kernel/2010.2/01884.html); [call-graph stack depth series (LWN, Nov 2026)](https://lwn.net/Articles/1105661/).

**Demos in this note** were run December 11, 2026 on Linux 6.18 x86-64 (4 vCPUs) with GCC 13.3.0 (Ubuntu 24.04), Clang 18.1.3 and rustc 1.97.0 / 1.102.0-nightly (2026-12-11). The bound script is a 40-line Python reading GCC's `.ci` output; it isn't a published tool. The GCC `-fstack-usage` patch thread on sourceware refused the fetch, so the feature's origin is taken from the GCC and GNAT manuals.

---

## ***Related Notes***

---

*The pieces this analysis rests on, the stack mechanisms it protects, and the systems that need it.*

- [[Loop Bound Analysis]]: the timing-side twin of recursion-depth bounds, from SWEET to KoAT and RAML.
- [[Call Graph Construction]]: the graph whose longest path is the bound, and why indirect calls are hard.
- [[Abstract Interpretation]]: the framework behind StackAnalyzer and Regehr's interrupt-aware analysis.
- [[Dynamic Stack Allocation and Stack Probes]]: `alloca`, VLAs and guard pages, the run-time side of the same problem.
- [[Calling Conventions and ABIs]]: what goes in a frame and who owns the return address.
- [[Inlining]] and [[Register Allocation]]: where frame sizes are decided.
- [[Linking and LTO]]: why per-file call graphs vanish under LTO.
- [[Verified Compilers]] and [[Loop Invariants and Hoare Logic]]: CompCert's stack-bound proofs.
- [[Pointer and Alias Analysis]] and [[Virtual and Interface Dispatch]]: resolving indirect call targets.
- [[Tail Recursion Modulo Cons]]: removing cycles that only look recursive.
- [[Green Threads and Virtual Threads]] and [[Async Functions Through Trait Objects]]: stacks sized at run time, and state moved into futures.
- [[Sanitizers]]: why instrumented builds need bigger stacks.
- [[Stack Protector and Canaries]]: the canary slot and alignment padding in every protected frame.
- [[Stack Unwinding and Exception Tables]]: frame layout recorded for a different consumer.
- [[eBPF]], [[Kernel Security Hardening]] and [[PREEMPT_RT and Real-Time Linux]]: kernel stacks, verifiers and real-time budgets.
- [[Worst-Case Execution Time Analysis]]: the timing twin, bounding cycles instead of bytes with the same longest-path idea and the same vendor's aiT.
- [[Amortized Resource Analysis]]: the type-based potential method for heap, time and gas bounds, from the same group as the verified CompCert stack bounds above.
- [[Stack Frame Layout and Slot Coloring]]: how compilers decide frame sizes in the first place, including the slot sharing that keeps inlined frames small.
