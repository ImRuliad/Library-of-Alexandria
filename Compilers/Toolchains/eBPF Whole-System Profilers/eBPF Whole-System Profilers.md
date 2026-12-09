---
tags:
  - compilers
  - toolchains
  - profiling
  - ebpf
  - continuous-profiling
  - stack-unwinding
  - jit
  - interpreters
  - hotspot
  - cpython
  - v8
  - dotnet
  - opentelemetry
  - symbolization
status: complete
sources:
  - https://github.com/open-telemetry/opentelemetry-ebpf-profiler
  - https://beta.pkg.go.dev/github.com/elastic/otel-profiling-agent
  - https://github.com/open-telemetry/opentelemetry-ebpf-profiler/blob/main/interpreter/hotspot/hotspot.go
  - https://github.com/open-telemetry/opentelemetry-ebpf-profiler/blob/main/interpreter/python/python.go
  - https://www.elastic.co/blog/universal-profiling-frame-pointers-symbols-ebpf
  - https://www.elastic.co/observability-labs/blog/elastic-donation-proposal-to-contribute-profiling-agent-to-opentelemetry
  - https://www.elastic.co/about/press/elastic-and-optimyze-join-forces-to-deliver-continuous-profiling-of-infrastructure-applications-and-services
  - https://opentelemetry.io/blog/2024/elastic-contributes-continuous-profiling-agent/
  - https://opentelemetry.io/blog/2026/profiles-alpha
  - https://www.elastic.co/observability-labs/blog/otel-profiling-alpha
  - https://opentelemetry.io/docs/specs/otel/profiles/data-format/
  - https://www.datadoghq.com/blog/engineering/ebpf-profiling-application-context
  - https://www.polarsignals.com/blog/posts/2023/10/04/profiling-python-and-ruby-with-ebpf
  - https://polarsignals.com/blog/posts/2022/11/29/profiling-without-frame-pointers/
  - https://www.polarsignals.com/blog/posts/2026/06/18/profiling-internals-javascript-on-v8
  - https://grafana.com/blog/deep-dive-into-how-the-opentelemetry-ebpf-profiler-symbolizes-go
  - https://grafana.com/docs/alloy/latest/reference/components/pyroscope/pyroscope.ebpf/
  - https://github.com/parca-dev/parca-agent
  - https://www.dash0.com/docs/dash0/telemetry/profiling/symbolize-profiles
  - https://overtone-aql.pages.dev/performance/otel-ebpf-profiler-deep-dive
  - https://engineering.fb.com/2025/01/21/production-engineering/strobelight-a-profiling-service-built-on-open-source-technology/
  - https://www.brendangregg.com/blog/2016-10-21/linux-efficient-profiler.html
  - https://jvns.ca/blog/2018/09/08/an-awesome-new-python-profiler--py-spy-/
  - https://www.linuxplumbersconf.org/event/16/contributions/1361/contribution.pdf
  - https://source.dot.net/Microsoft.Diagnostics.DataContractReader.Contracts/Contracts/ExecutionManager/ExecutionManagerCore.cs.html
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Sampling Inside the Kernel|Sampling Inside the Kernel]]
    - [[#Three Kinds of Frames|Three Kinds of Frames]]
    - [[#What a BPF Program May Not Do|What a BPF Program May Not Do]]
    - [[#Capture Now, Name Later|Capture Now, Name Later]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Pipeline|The Pipeline]]
    - [[#Native Frames - Stack Deltas From eh_frame|Native Frames - Stack Deltas From eh_frame]]
    - [[#Switching Unwinders - Tail Calls and Interpreter Ranges|Switching Unwinders - Tail Calls and Interpreter Ranges]]
    - [[#HotSpot - Reading the VM's Own Introspection Tables|HotSpot - Reading the VM's Own Introspection Tables]]
    - [[#CPython - Thread State, Interpreter Frames and Code Objects|CPython - Thread State, Interpreter Frames and Code Objects]]
    - [[#V8 - Frame Markers and v8dbg Symbols|V8 - Frame Markers and v8dbg Symbols]]
    - [[#NET - From a Code Address to a MethodDesc|.NET - From a Code Address to a MethodDesc]]
    - [[#Symbolization - On the Host, Off the Host|Symbolization - On the Host, Off the Host]]
    - [[#Trace Identity, the OTLP Profiles Format and Context|Trace Identity, the OTLP Profiles Format and Context]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A whole-system profiler samples every process on a Linux host from the kernel, with no agent inside any process, and still names Java, Python, JavaScript and .NET functions correctly. It does that by teaching small [[eBPF]] programs to read each runtime's private data structures, and by moving everything expensive, above all turning addresses into names, out of the kernel and often off the machine.*

- **What it is.** An [[eBPF]] program runs on every timer sample on every CPU, walks the interrupted thread's stack through kernel, native and runtime frames, and hands a compact trace to a user-space agent. The OpenTelemetry eBPF profiler (donated by Elastic in 2024) is the reference implementation; it promises "no need to load agents or libraries into the processes" and no restarts ([repo](https://github.com/open-telemetry/opentelemetry-ebpf-profiler)).
- **Native frames without frame pointers.** The agent converts each binary's `.eh_frame` unwind tables into compact "stack delta" tables and loads them into BPF maps, so the kernel can walk optimized C, C++, Rust and Go code that has no frame pointers ([Elastic](https://www.elastic.co/blog/universal-profiling-frame-pointers-symbols-ebpf)). See [[Stack Unwinding and Exception Tables]].
- **Runtime frames by reading internals.** When the walk reaches an interpreter or JIT code region, it tail-calls a runtime-specific BPF unwinder that follows HotSpot's `Method*`/`nmethod*`, CPython's `_PyInterpreterFrame` chain, V8's tagged frame slots, and so on, using struct offsets learned from each runtime's own introspection data ([HotSpot unwinder](https://github.com/open-telemetry/opentelemetry-ebpf-profiler/blob/main/interpreter/hotspot/hotspot.go); [Python unwinder](https://github.com/open-telemetry/opentelemetry-ebpf-profiler/blob/main/interpreter/python/python.go)).
- **Names later, elsewhere.** BPF records only pointers and offsets. Script and JIT frames are named on the host by reading the target's memory; native frames are sent as file ID plus address and named in the backend from debug info matched by build ID, because production binaries are usually stripped ([README](https://beta.pkg.go.dev/github.com/elastic/otel-profiling-agent)).
- **As of December 2026.** OpenTelemetry Profiles has been in public alpha since March 26, 2026, with the eBPF profiler shipping as a Collector receiver and new .NET 9/10, Node.js-on-ARM64 and BEAM support ([OTel](https://opentelemetry.io/blog/2026/profiles-alpha)). Two OTEPs that let applications publish service and trace context for the profiler to read were accepted by December 2026 ([Datadog](https://www.datadoghq.com/blog/engineering/ebpf-profiling-application-context)).

## ***The Problem***
---
*A fleet runs C++, Java, Python and Node.js side by side. Classic profilers either see only native code, or see one language at a time and need to be loaded into each process. Neither answers "what is this machine spending its CPU on?"*

Take one Python web worker that calls into a C extension, on a distribution binary built without frame pointers. Profile it with `perf record -g`:

```text
# What a frame-pointer-only native profiler typically shows (illustrative)
[unknown]
_PyEval_EvalFrameDefault        <- every Python function looks like this
_PyEval_EvalFrameDefault
PyObject_Vectorcall
[unknown]                        <- libcrypto without frame pointers: walk ends early
```

Three separate things went wrong:

1. **Native frames without frame pointers.** Once the walk reaches a library compiled with `-fomit-frame-pointer`, the `rbp` chain is garbage and the stack is cut short (the frame-pointer story is in [[Stack Unwinding and Exception Tables]]).
2. **Interpreted frames.** Every Python function is "the interpreter loop" to a native profiler, because the real call stack lives in the interpreter's heap data, not on the machine stack.
3. **JIT frames.** Java and JavaScript methods compiled at run time sit in anonymous memory with no ELF symbols. The runtime can publish names through perf maps or jitdump, but only if someone turned that on in advance (see [[Sampling Profilers and Safepoint Bias]]).

Language-specific profilers (async-profiler for Java, py-spy for Python) fix 2 and 3 for one runtime each, but they are per-process tools. What a fleet operator wants is a single daemon per host that produces this, for every process, with no restarts:

```text
# The same sample from a whole-system eBPF profiler (illustrative)
kernel: entry_SYSCALL_64 > ... > copy_user_generic
libcrypto.so.3+0x1a2f40          (named later from debug info)
_ssl.cpython-312.so: _ssl__SSLSocket_read
python: app/handlers.py:88 read_body
python: app/handlers.py:41 handle_request
python: gunicorn/workers/sync.py:135 handle
```

That is the job: kernel, native and runtime frames in one stack, from outside the process, at about 1% CPU (the stated upper bound in Elastic's testing, [README](https://github.com/open-telemetry/opentelemetry-ebpf-profiler)).

## ***Foundations***
---
*Four ideas carry the topic: sampling and aggregating inside the kernel, the three kinds of frames a stack mixes, the hard limits of code running as a BPF program, and the split between capturing raw identities and naming them later.*

### Sampling Inside the Kernel

*Linux 4.9 let a BPF program run on each perf timer sample, so a profiler can walk and count stacks in the kernel instead of copying every sample to a file.*

Before 2016, `perf record` wrote every sample to `perf.data` and post-processed it in user space, which "could take up to several seconds of CPU time" on busy many-CPU systems. Linux 4.9 let BPF attach to perf events, so "timed samples can now run BPF programs," and with stack walking already in BPF since 4.6, "the entire stack trace is used as a key in an in-kernel hash, so that only the summary is emitted to user space" ([Gregg, 2016](https://www.brendangregg.com/blog/2016-10-21/linux-efficient-profiler.html)).

Whole-system profilers sample at low, fixed rates: 20 per second per core for Elastic's agent ([Elastic](https://www.elastic.co/blog/universal-profiling-frame-pointers-symbols-ebpf)), 19 for Parca Agent and Grafana's `pyroscope.ebpf` ([Parca](https://github.com/parca-dev/parca-agent); [Alloy](https://grafana.com/docs/alloy/latest/reference/components/pyroscope/pyroscope.ebpf/)). The statistics are the same as any sampler (see [[Sampling Profilers and Safepoint Bias]]): a function with true share $f$ of CPU time, after $n$ samples, is estimated with standard error

$$
\mathrm{SE}(\hat f) \approx \sqrt{\frac{f(1-f)}{n}}
$$

In plain English: low per-host rates are fine because the samples add up across time and machines. One 64-core host at 20 Hz yields $20 \times 64 \times 3600 \approx 4.6$ million samples an hour, enough to estimate a 1% function to within about $\pm 0.005$ percentage points. A rate that is not a multiple of common timer frequencies (19 or 99 rather than 100) avoids sampling in lock-step with periodic work.

### Three Kinds of Frames

*One stack sample crosses three worlds, each with its own way of finding the caller.*

| Frame kind | Where the call chain lives | How the profiler steps to the caller |
|---|---|---|
| Kernel | Kernel stack | The kernel's own unwinder (ORC or frame pointers), exposed to BPF as a stack helper (see [[Kernel Observability and Tracing]]) |
| Native user code (C, C++, Rust, Go) | Machine stack | Frame pointers if present, otherwise per-pc unwind rules from `.eh_frame` or Go's `.gopclntab` |
| Interpreted code (Python, Ruby, PHP, Perl, Ignition bytecode) | Interpreter's heap or stack data: frame objects linked by "previous" pointers | Follow the runtime's own frame links |
| JIT-compiled code (HotSpot C1/C2, V8 Sparkplug/Maglev/TurboFan, .NET RyuJIT) | Machine stack, in code with no ELF symbols | Look up the code region in the runtime's code cache, then use its frame size or frame pointer |

The interpreted case is the subtle one. The interpreter loop is itself a native function, so a Python call stack looks like many native frames of `_PyEval_EvalFrameDefault`, each driving one or more Python frames held in heap memory. A good profiler replaces each interpreter-loop frame with the Python frames it was running. Parca's 2023 Python unwinder did not yet do this splice and simply appended the interpreted stack after the native one, because finding the exact insertion point "might not be 100% correct all the time" ([Polar Signals, 2023](https://www.polarsignals.com/blog/posts/2023/10/04/profiling-python-and-ruby-with-ebpf)).

### What a BPF Program May Not Do

*The unwinder runs inside the kernel's verifier sandbox, in interrupt context. Every design decision below follows from that.*

- **Bounded work.** The agent's design notes cite "4096 instructions per program and 32 tail calls," and advise pushing work to user space wherever possible ([README](https://beta.pkg.go.dev/github.com/elastic/otel-profiling-agent)). Loops must be provably finite, so a frame walk unrolls a fixed number of frames per program and tail-calls itself to continue.
- **No page faults.** User memory is read with probe-read helpers that fail instead of faulting. A page that is swapped out gives a failed read, not a stall. The same constraint drove the kernel's deferred user-unwinding work ([[Stack Unwinding and Exception Tables]]).
- **No parsing.** DWARF is a bytecode for describing frames, and evaluating it in BPF is impractical. Parca chose to "start by hardcoding the 2 expressions that happen more than 50% of the time in most binaries" ([Polar Signals, 2022](https://polarsignals.com/blog/posts/2022/11/29/profiling-without-frame-pointers/)). Line-number tables, likewise, need unbounded loops, which "can't run in eBPF" ([HotSpot unwinder](https://github.com/open-telemetry/opentelemetry-ebpf-profiler/blob/main/interpreter/hotspot/hotspot.go)).
- **No dynamic memory.** Tables must be precomputed in user space and loaded into fixed-shape BPF maps.

### Capture Now, Name Later

*The BPF side records raw identities (a pointer, an offset, a file ID). Names are resolved later, where it is safe and cheap, and that delay creates a staleness problem the design must check for.*

This is the same split JFR's cooperative sampling makes inside the JVM (record the pc now, walk the stack later; see [[Sampling Profilers and Safepoint Bias]]), but across a process boundary. A Python code object or a HotSpot `nmethod` recorded in a sample may be freed and its memory reused before the agent reads it. The OpenTelemetry profiler therefore records a small *cookie* or checksum with each pointer:

- HotSpot frames carry a cookie "used to check that the data at that pointer still describes the same method" ([HotSpot unwinder](https://github.com/open-telemetry/opentelemetry-ebpf-profiler/blob/main/interpreter/hotspot/hotspot.go)).
- Python frames carry a hash of the code object's `argcount`, `kwonlyargcount`, `flags` and `firstlineno`, which user space recomputes after reading the object to "detect stale objects" ([Python unwinder](https://github.com/open-telemetry/opentelemetry-ebpf-profiler/blob/main/interpreter/python/python.go)).

## ***How We Got Here***
---
*Whole-system profiling went from Google's in-house fleet profiler, through out-of-process language samplers, to BPF unwinders that read every runtime at once, and finally into an open standard.*

```mermaid
timeline
    title Toward agentless, whole-system profiling
    2010 : Google-Wide Profiling - fleet-wide sampling at low overhead
    2016 : Linux 4.9 - BPF programs on perf events, in-kernel stack counting
    2018 : py-spy and rbspy - read another process's interpreter state with process_vm_readv
    2021 : Prodfiler beta (Aug) - eh_frame unwinding in BPF : Elastic announces it is acquiring optimyze (Oct)
    2022 : Parca's DWARF-based unwinding in BPF (Nov) : LPC talk on polyglot eBPF profilers
    2023 : Parca Python and Ruby unwinders in BPF
    2024 : Elastic proposes donating its agent (Mar) : OpenTelemetry accepts it (Jun)
    2025 : Meta describes Strobelight, 42 profilers often built on eBPF
    2026 : OTel Profiles public alpha (Mar) : V8 internals write-up (Jun) : context OTEPs accepted (Dec)
```

- **Fleet profiling as an idea.** Google showed in 2010 that always-on sampling across a data center is cheap enough to leave running (covered in [[Kernel Observability and Tracing]]). The missing piece was stacks that made sense for every language.
- **Reading a runtime from outside.** py-spy (2018) and rbspy profile a running interpreter by reading its memory with `process_vm_readv`, with no code in the target. Julia Evans noted the trade-off early: rbspy "depends on unstable internal Ruby interfaces" (42 binding files), while py-spy needed far fewer ([Evans, 2018](https://jvns.ca/blog/2018/09/08/an-awesome-new-python-profiler--py-spy-/)). Version-specific struct layouts remain the central maintenance cost today.
- **Moving the reader into the kernel.** Prodfiler (from optimyze) unwound native code in the kernel from `.eh_frame` tables; by the time of its 2024 donation the same agent also carried BPF unwinders for HotSpot, Python, Ruby, PHP, Node.js/V8 and Perl. It ran on "10k+ cores" by February 2021, opened a public beta in August 2021, and its team joined Elastic in November 2021, becoming Elastic Universal Profiling ([Elastic](https://www.elastic.co/blog/universal-profiling-frame-pointers-symbols-ebpf)). Elastic's October 14, 2021 acquisition announcement quoted CEO Thomas Dullien on "zero instrumentation, no code changes, and little performance overhead" ([press release](https://www.elastic.co/about/press/elastic-and-optimyze-join-forces-to-deliver-continuous-profiling-of-infrastructure-applications-and-services)).
- **Open-source parallels.** Polar Signals built DWARF-table unwinding into Parca Agent in late 2022 ([Polar Signals](https://polarsignals.com/blog/posts/2022/11/29/profiling-without-frame-pointers/)) and presented runtime-specific unwinding for Ruby and the JVM at Linux Plumbers 2022 ([LPC](https://www.linuxplumbersconf.org/event/16/contributions/1361/contribution.pdf)). Its Python and Ruby BPF unwinders became default in Parca Agent v0.28.0 ([2023](https://www.polarsignals.com/blog/posts/2023/10/04/profiling-python-and-ruby-with-ebpf)).
- **Standardization.** Elastic proposed donating its agent in March 2024, describing it as "a whole-system, always-on, continuous profiling solution that eliminates the need for run-time/bytecode instrumentation" ([Elastic](https://www.elastic.co/observability-labs/blog/elastic-donation-proposal-to-contribute-profiling-agent-to-opentelemetry)). OpenTelemetry accepted it on June 7, 2024, with maintainers from Elastic, Grafana Labs, Datadog and Red Hat ([OTel](https://opentelemetry.io/blog/2024/elastic-contributes-continuous-profiling-agent/)). Grafana's `pyroscope.ebpf` is now "a fork of open-telemetry/opentelemetry-ebpf-profiler" ([Alloy](https://grafana.com/docs/alloy/latest/reference/components/pyroscope/pyroscope.ebpf/)), and Polar Signals helps maintain the upstream V8 unwinder ([Polar Signals, 2026](https://www.polarsignals.com/blog/posts/2026/06/18/profiling-internals-javascript-on-v8)).
- **The hyperscaler path.** Meta took a different route: its Strobelight service runs 42 profilers, "often, but not exclusively, built using eBPF," and relies on frame pointers being compiled into all of Meta's user-space binaries instead of table-driven unwinding ([Meta, 2025](https://engineering.fb.com/2025/01/21/production-engineering/strobelight-a-profiling-service-built-on-open-source-technology/)).

## ***How It Works***
---
*The OpenTelemetry eBPF profiler is the reference design, so this section follows it: one entry program per sample, a chain of per-runtime unwinders joined by tail calls, a user-space process manager that feeds them tables, and symbolization split between host and backend.*

### The Pipeline

*The kernel side only walks and hashes; the user-space agent watches processes, prepares tables, names runtime frames and ships the result.*

```mermaid
flowchart TB
    subgraph K["Kernel (BPF)"]
        PE["perf timer event<br/>~20 Hz per CPU"] --> ENTRY["entry program<br/>reads pc, sp from interrupted thread"]
        ENTRY --> SEL{"which unwinder<br/>owns this pc?"}
        SEL -->|native| NAT["native unwinder<br/>stack deltas"]
        SEL -->|libjvm / JIT code| HS["HotSpot unwinder"]
        SEL -->|libpython| PY["Python unwinder"]
        SEL -->|V8 code| V8["V8 unwinder"]
        NAT <-->|tail call| HS
        NAT <-->|tail call| PY
        NAT <-->|tail call| V8
        NAT --> STOP["unwind_stop<br/>hash trace, emit"]
        HS --> STOP
        PY --> STOP
        V8 --> STOP
    end
    subgraph U["User space agent (host)"]
        PM["process manager<br/>/proc maps, ELF, build IDs"] -->|stack deltas, offsets| K
        STOP -->|perf buffer| TH["trace handler<br/>dedup, aggregate"]
        TH --> SYM["symbolize runtime frames<br/>read target memory"]
        SYM --> OTLP["OTLP Profiles export"]
    end
    OTLP --> BE["backend<br/>native symbolization from debug info"]
```

Per the design notes, unwinding starts in `native_tracer_entry`, which sets up a per-CPU record that survives tail calls, "consults a BPF map" maintained by user space to pick the unwinder for the current pc, and tail-calls it. "Each interpreter unwinder has their own BPF program." The walk ends with a tail call to `unwind_stop`, which sends the finished trace to user space. Traces are capped at 128 entries ([README](https://beta.pkg.go.dev/github.com/elastic/otel-profiling-agent)).

### Native Frames - Stack Deltas From eh_frame

*Compilers already emit per-pc unwind rules for C++ exceptions. The agent compiles those rules into a tiny table the BPF program can binary-search.*

When BPF meets an executable without frame pointers, it tells the agent; the agent "reads `.eh_frame`, converts the data into a much more manageable (and faster-to-access) data structure," and loads it into BPF maps, after which the kernel "will have all the information it needs to walk the stack" ([Elastic](https://www.elastic.co/blog/universal-profiling-frame-pointers-symbols-ebpf)). Go binaries use `.gopclntab` instead ([README](https://beta.pkg.go.dev/github.com/elastic/otel-profiling-agent)). Each *stack delta* says, for a pc range, how to find the caller: usually "a base register plus an offset."

The arithmetic on x86-64, where the canonical frame address (CFA) is the caller's stack pointer before the call:

$$
\mathrm{CFA} = R_{\text{base}} + c, \qquad \mathrm{ra} = \mathrm{mem}[\mathrm{CFA} - 8], \qquad \mathrm{sp}_{\text{caller}} = \mathrm{CFA}
$$

In plain English: look up the row for the current pc, add its offset to the named register (usually `rsp`, sometimes `rbp`) to get the top of the caller's frame, read the return address just below it, and repeat with the caller's pc. A small illustrative function and the rows the agent would derive from its CFI:

```asm
f:                       ; pc offset   CFA rule      rbp rule
  push  rbx              ; +0          rsp + 8       (unchanged)
  sub   rsp, 32          ; +1          rsp + 16      (unchanged)
  ...                    ; +5          rsp + 48      (unchanged)
  add   rsp, 32          ; +N          rsp + 48
  pop   rbx              ; +N+4        rsp + 16
  ret                    ; +N+5        rsp + 8
```

Three rows of real information, regardless of function length. Parca's equivalent row is a `u64` pc plus small `cfa_type`, `rbp_type`, `cfa_offset` and `rbp_offset` fields, sorted by pc "to be able to binary search over the table in the BPF program" ([Polar Signals, 2022](https://polarsignals.com/blog/posts/2022/11/29/profiling-without-frame-pointers/)).

Storage matters because every binary on the host needs its table resident. One practitioner write-up of the OpenTelemetry code describes 4-byte delta records (the low 16 bits of an address within a 64 KB page, plus an index into a shared table of distinct unwind rules), found through three lookups: process and page to file ID (an LPM trie), page to delta range, and file ID to a size-bucketed array of deltas ([Overtone, 2026](https://overtone-aql.pages.dev/performance/otel-ebpf-profiler-deep-dive)). The point of the indirection is that the same few unwind rules repeat across millions of pcs, so rules are stored once and pcs are stored compactly. The kernel-side alternative, SFrame tables read by the kernel itself, is still landing ([[Stack Unwinding and Exception Tables]]).

### Switching Unwinders - Tail Calls and Interpreter Ranges

*Each unwinder walks a few frames, then decides whether the next pc belongs to it, to another runtime, or is the end.*

Each pass of the native unwinder handles a handful of frames, then tail-calls itself, a runtime unwinder, or the stop program. Before switching, it checks whether the pc falls inside a known interpreter's main-loop range, held in an `interpreter_offsets` map keyed by pc range. That lets it hand over to the JVM or Python walker "without cooperation from the target process." Near the 32-call limit the trace is truncated ([Overtone, 2026](https://overtone-aql.pages.dev/performance/otel-ebpf-profiler-deep-dive)). The ranges come from the process manager, which recognizes runtimes when they are mapped (the HotSpot loader exists "to recognize and hook the HotSpot libjvm"), reads their version and layout, and "place[s] needed data into BPF maps" ([README](https://beta.pkg.go.dev/github.com/elastic/otel-profiling-agent)).

### HotSpot - Reading the VM's Own Introspection Tables

*HotSpot ships a machine-readable description of its own data structures for debuggers. The profiler reads it once per JVM build and configures the BPF walker from it.*

HotSpot's `libjvm.so` exports introspection tables (the VMStructs data that the Java Serviceability Agent and `jstack`-style debuggers use) listing the offsets of fields in its C++ classes. The OpenTelemetry unwinder reads "the introspection data tables once for each JVM file" and uses them to configure field offsets for the BPF side. Its design is a standalone copy of the Serviceability Agent's logic, also drawing on DTrace's `libjvm_db` helper and async-profiler's unwinding code ([HotSpot unwinder](https://github.com/open-telemetry/opentelemetry-ebpf-profiler/blob/main/interpreter/hotspot/hotspot.go)).

What BPF records per Java frame is four values:

| Field | Interpreted frame | JIT frame |
|---|---|---|
| Subtype | interpreted | compiled (or stub) |
| Pointer | `Method*` | `nmethod*` |
| Delta | bytecode pointer offset (bcp) | pc offset into the compiled code |
| Cookie | Checks the pointer still names the same method | Same |

User space then reads the `Method`, its constant method, symbols and line-number table out of the target process, caching to save system calls. Supported: JDK 7 through JDK 26, all marked tested; "Ahead-Of-Time compilation (AOT) is NOT SUPPORTED" ([HotSpot unwinder](https://github.com/open-telemetry/opentelemetry-ebpf-profiler/blob/main/interpreter/hotspot/hotspot.go)). That gap matters as AOT caches spread (see [[Tiering Policies and Warm-up]]).

Compared with in-VM samplers ([[Sampling Profilers and Safepoint Bias]]), this walker has no safepoint bias at all (it samples from a timer at any instruction) but also no help from the VM: no `DebugNonSafepoints` switch to flip, and no VM-side recovery if the walk lands mid-prologue. Whether its line attribution for non-safepoint pcs and inlined frames matches async-profiler's has not been measured publicly, as far as this run found.

### CPython - Thread State, Interpreter Frames and Code Objects

*Python's call stack is a linked list of interpreter frames hanging off the thread state. Finding the thread state is the hard part.*

The walk, as in Parca's implementation, follows the `previous` pointers from the thread's current frame and reads each code object's filename, name and first line ([Polar Signals, 2023](https://www.polarsignals.com/blog/posts/2023/10/04/profiling-python-and-ruby-with-ebpf)):

```c
// Shape of a Python frame walk in BPF (simplified, offsets come from a per-version table)
void *frame = read_ptr(tstate + off.tstate_frame);
for (int i = 0; i < FRAMES_PER_PROG && frame; i++) {      // bounded for the verifier
    void *code = read_ptr(frame + off.frame_code);       // PyCodeObject*
    u32  lasti = read_u32(frame + off.frame_lasti);     // where in the bytecode
    emit_frame(code, lasti, hash_of(code));              // names resolved later
    frame = read_ptr(frame + off.frame_previous);
}
```

How the OpenTelemetry unwinder handles each step across versions ([Python unwinder](https://github.com/open-telemetry/opentelemetry-ebpf-profiler/blob/main/interpreter/python/python.go)):

| Step | How | Version notes |
|---|---|---|
| Find the runtime | `_PyRuntime` symbol | Required from 3.7 |
| Find this thread's state | Disassemble `PyGILState_GetThisThreadState` to recover the TLS key it passes to `PyThread_tss_get` | Up to 3.14; 3.15 uses a thread-local `_Py_tss_gilstate` instead |
| Frame layout | `_PyInterpreterFrame` replaced frame objects as the live frame | 3.11 ("we no longer can extract needed information from PyFrameObject"); 3.12 adds a shim entry frame; in 3.13 a top-level frame's code may be `None` |
| Per-frame record | Code object pointer, plus `lasti` and a checksum packed in one word | Instruction index counted in code units from 3.11 |
| Name and line | Read `co_qualname` (3.11+) or `co_name`; map `lasti` through `co_linetable` (3.10+) or `co_lnotab` | Three line-table decoders for different eras |

Supported versions run from 3.6 through 3.15, detected from the library name or the `Py_Version` symbol. Parca took a different route to offsets: it precomputes struct layouts for every supported version with Rust bindgen in its `runtime-data` project rather than parsing DWARF at run time, because "there is no guarantee that the binaries will have DWARF information" ([Polar Signals, 2023](https://polarsignals.com/blog/posts/2023/10/04/profiling-python-and-ruby-with-ebpf)). Python's own perf trampolines, the opt-in alternative, are covered in [[Sampling Profilers and Safepoint Bias]]; how [[Free-Threaded CPython]] changes thread state is a further source of drift.

### V8 - Frame Markers and v8dbg Symbols

*V8 frames are on the machine stack, so the walk is frame-pointer based; the trick is telling a JavaScript frame from an internal one and finding the function object.*

Per Brennan Vincent's June 2026 description of the unwinder Parca shares with OpenTelemetry ([Polar Signals, 2026](https://www.polarsignals.com/blog/posts/2026/06/18/profiling-internals-javascript-on-v8)):

- **Detection.** A V8 process is recognized "by a regex against the binary name"; anonymous executable mappings are treated as JavaScript code.
- **Frame kinds.** Frames are "standard" (JavaScript, any tier) or "typed" (internal). A typed frame holds a frame-type marker at a fixed offset from the frame pointer; a JavaScript frame holds a context pointer in the same slot. V8 tags pointers and small integers differently, so the tag tells the unwinder which one it is looking at.
- **Function and tier.** A standard frame leads to a `JSFunction`; its `SharedFunctionInfo` and `Code` objects say whether the frame is Ignition bytecode, Sparkplug baseline code or optimized code (Maglev, TurboFan), and the `Code` object's bounds give the pc offset. User space then walks V8's tables to map offsets to function names and source lines.
- **Offsets.** V8 exports `v8dbg_` constants as dynamic symbols, "so that they aren't removed even if the binary is stripped." They are incomplete ("not every possible internal field offset was ever included"), so the agent carries about 200 lines of version-gated fallbacks and, for fast-changing constants, analyzes V8's machine code to infer field offsets.

The tiers are the same ones described in [[JIT Compilation]] and [[Tiering Policies and Warm-up]]; [[Code Cache Management]] explains why code addresses are only meaningful for a while.

### .NET - From a Code Address to a MethodDesc

*CoreCLR keeps a map from code ranges to the "JIT manager" that owns them; a profiler reproduces the lookup the runtime's own debugger support uses.*

The OpenTelemetry profiler supports .NET, with .NET 9 and 10 added for the alpha ([OTel](https://opentelemetry.io/blog/2026/profiles-alpha)). This run could not read its .NET unwinder's source (the fetch service was rate-limited), so the mechanism below is the runtime's own published lookup, not a confirmed description of the profiler. CoreCLR's diagnostic data-contract reader resolves a code address in three steps ([ExecutionManagerCore](https://source.dot.net/Microsoft.Diagnostics.DataContractReader.Contracts/Contracts/ExecutionManager/ExecutionManagerCore.cs.html)):

1. Find the *range section* containing the address in a multi-level range-section map.
2. Pick the JIT manager from the section's flags: interpreter, ReadyToRun (precompiled) module, or JIT code heap.
3. Ask that manager for the code block: start address, `MethodDesc` address and offset within the method.

Any out-of-process .NET unwinder has to replicate some form of this walk, plus each method's frame layout, for every runtime version.

### Symbolization - On the Host, Off the Host

*Where a frame gets its name depends on what kind of frame it is and on what the production binary still carries.*

| Frame | Named where | From what |
|---|---|---|
| Interpreted and JIT (Java, Python, Node.js, .NET, Ruby, PHP) | On the host, by the agent | The runtime's own memory: "The profiler reads their frames from the runtime" ([Dash0](https://www.dash0.com/docs/dash0/telemetry/profiling/symbolize-profiles)) |
| Go | On the host | `.gopclntab`, which "is always present, even in stripped binaries" ([Grafana, Mar 2026](https://grafana.com/blog/deep-dive-into-how-the-opentelemetry-ebpf-profiler-symbolizes-go)) |
| C, C++, Rust, Zig | In the backend | Sent as file ID and offset; named from debug info matched by build ID, uploaded from the same build that was deployed ([README](https://beta.pkg.go.dev/github.com/elastic/otel-profiling-agent); [Dash0](https://www.dash0.com/docs/dash0/telemetry/profiling/symbolize-profiles)) |
| Minified or bundled JavaScript | In the backend | Source maps ([Dash0](https://www.dash0.com/docs/dash0/telemetry/profiling/symbolize-profiles)) |

Off-host symbolization exists because, in Elastic's words, "debug symbols can be hundreds of megabytes (or even gigabytes) and clumsy to manage in production systems" ([Elastic](https://www.elastic.co/blog/universal-profiling-frame-pointers-symbols-ebpf)). Meta goes further: Strobelight "delays symbolization until after profiling and stores raw data to disk," and a central service resolves addresses using preprocessed DWARF, gsym and blazesym ([Meta](https://engineering.fb.com/2025/01/21/production-engineering/strobelight-a-profiling-service-built-on-open-source-technology/)). Grafana moved the other way: its `pyroscope.ebpf` fork now symbolizes profiles locally and no longer uploads debug information ([Alloy](https://grafana.com/docs/alloy/latest/reference/components/pyroscope/pyroscope.ebpf/)). The OpenTelemetry project is still discussing "standardizing the API, the storage format and publishing a reference implementation" for symbolization ([OTel](https://opentelemetry.io/blog/2026/profiles-alpha)). The build ID itself comes from the link step ([[Linking and LTO]], [[Reproducible Builds]]).

### Trace Identity, the OTLP Profiles Format and Context

*Millions of samples collapse into a few thousand distinct stacks; the wire format stores each stack once, and new conventions let applications say which service and request a sample belongs to.*

- **Two hashes.** BPF hashes each trace to 64 bits from the kernel stack ID, user frames and PID; user space computes a 128-bit hash over the full frame list and caches the mapping. "Multiple 64 bit hashes can end up being mapped to the same 128 bit hash, but not vice-versa" ([README](https://beta.pkg.go.dev/github.com/elastic/otel-profiling-agent)).
- **OTLP Profiles.** Based on pprof, with shared dictionary tables (strings, functions, locations, mappings, stacks) referenced by index; "each unique callstack is stored only once," and pprof converts both ways "with no loss of information" ([data format](https://opentelemetry.io/docs/specs/otel/profiles/data-format/); [OTel](https://opentelemetry.io/blog/2026/profiles-alpha)). Samples can link to a trace span.
- **Context from outside.** An agentless profiler sees "process IDs, thread IDs, instruction pointers, stack frames" but not the service or request. The two accepted OTEPs fix that by convention: process context (OTEP 4719) is a protobuf payload in a memory mapping named `OTEL_CTX`, found by scanning `/proc/<pid>/maps`; thread context (OTEP 4947) is a small record behind an exported ELF TLS symbol `otel_thread_ctx_v1`, which SDKs update at about 91 ns per update in Datadog's Java measurement ([Datadog, Dec 2026](https://www.datadoghq.com/blog/engineering/ebpf-profiling-application-context)). This is the runtime cooperating with an external reader on purpose, rather than the profiler reverse-engineering its layout.

## ***Where It Is Now***
---
*As of December 2026: the reference agent is shared by Elastic, Grafana, Datadog, Polar Signals and others; the OpenTelemetry signal is alpha; the hard work is runtime coverage and symbolization standards.*

- **Signal status.** OpenTelemetry Profiles entered public alpha on March 26, 2026, and "should not be used for critical production workloads"; "production-ready backends have not yet emerged." The profiler runs as a Collector receiver (Collector v0.148.0+), with .NET 9/10, Node.js V8 on ARM64, initial BEAM support, and automatic on-target symbolization of Go ([OTel](https://opentelemetry.io/blog/2026/profiles-alpha); [Elastic](https://www.elastic.co/observability-labs/blog/otel-profiling-alpha)).
- **Runtime coverage.** Hotspot JVM, Python, Ruby, PHP, Node.js/V8, Perl, Erlang and .NET, plus native code, with ARM64 support for all unwinders ([repo](https://github.com/open-telemetry/opentelemetry-ebpf-profiler)). HotSpot JDK 7–26 and CPython 3.6–3.15 are in the current source.
- **Kernel floor rising.** The project tracks the oldest kernel in maintained distributions; after a pinned commit, "subsequent changes may require a minimal Linux kernel version of 5.10 or greater" ([repo](https://github.com/open-telemetry/opentelemetry-ebpf-profiler)).
- **Forks and products.** Grafana Alloy's GA `pyroscope.ebpf` (v1.22 docs, reviewed October 2026) is a fork with local symbolization ([Alloy](https://grafana.com/docs/alloy/latest/reference/components/pyroscope/pyroscope.ebpf/)); Parca Agent lists .NET, Deno, Erlang, Java, Julia, Node.js, Wasmtime, PHP 8+, Ruby and Python ([Parca](https://github.com/parca-dev/parca-agent)).
- **Context sharing.** Process and thread context OTEPs accepted, with SDK implementations under way ([Datadog, Dec 2026](https://www.datadoghq.com/blog/engineering/ebpf-profiling-application-context)).
- **Native stacks.** Kernel-side SFrame unwinding was still an unmerged patch series in the latest reports the vault records (May and August 2026), so table-driven native unwinding in user-loaded BPF maps remains the practical path for binaries without frame pointers (see [[Stack Unwinding and Exception Tables]]).

## ***Trade-offs & Open Problems***
---
*Reading another program's private memory buys zero setup and costs a permanent race against that program's release schedule.*

| Approach | Setup | Sees | Main cost |
|---|---|---|---|
| In-process profiler (async-profiler, JFR) | Agent or flag per process | One runtime, rich VM metadata | Per-app rollout; one language |
| Runtime publishes names (perf map, jitdump, Python trampolines) | Flag per process | Native profilers can name JIT frames | Must be enabled in advance; disk files |
| Frame pointers everywhere (Meta) | Rebuild everything | Native frames cheaply | 1–2% typical runtime cost; still blind to interpreted frames |
| eBPF whole-system with runtime unwinders | One daemon per host | All processes, mixed stacks | Version-tracking; privileged agent |

- **Layout drift.** Every runtime release can move a field. The HotSpot, Python and V8 unwinders survive on introspection data, version tables and, in V8's case, machine-code pattern matching. A runtime update can silently degrade stacks until the profiler catches up. The context OTEPs show the alternative: runtimes publishing a stable interface on purpose.
- **Unsupported code shapes.** HotSpot AOT code is not supported; inlined JIT frames and non-safepoint line attribution are less studied than for in-VM profilers ([[Sampling Profilers and Safepoint Bias]]).
- **Staleness and races.** Names are read after the sample. Cookies and checksums detect reuse, but a freed-and-reused method can still drop or misattribute a frame. JIT code that is moved or freed ([[Code Cache Management]], [[Deoptimization and Speculation]]) makes this worse.
- **Truncation and loss.** Traces cap at 128 frames and roughly 29 tail calls; deep stacks (recursive interpreters, large frameworks) are cut. The first sample from a newly seen process is discarded while tables load ([Overtone](https://overtone-aql.pages.dev/performance/otel-ebpf-profiler-deep-dive)).
- **Privilege.** The agent needs root or broad capabilities and reads every process's memory (Alloy requires running as root in the host PID namespace). That is a large trust grant for an observability tool ([Alloy](https://grafana.com/docs/alloy/latest/reference/components/pyroscope/pyroscope.ebpf/)).
- **Symbolization logistics.** Off-host naming needs debug info uploaded from the exact build that shipped; a rebuilt binary gets a new build ID and the profile goes unnamed. Local naming avoids that but costs host memory.
- **Low resolution per host.** 19–20 Hz is fine fleet-wide but thin for one short-lived process; it is a different tool from per-process, high-rate profiling, and inherits sampling skid on out-of-order cores ([[Precise Hardware Sampling]], [[Microarchitectural Performance Models]]).
- **Compiler side.** Frame-pointer and unwind-table choices made in the compiler ([[Calling Conventions and ABIs]], [[Stack Unwinding and Exception Tables]]) decide how hard the profiler's job is; the profiles in turn feed [[Profile-Guided Optimization]] and [[Code Layout]].

## ***Resources***
---
*Primary sources first, then the practitioner write-ups used for implementation details.*

- [opentelemetry-ebpf-profiler repository](https://github.com/open-telemetry/opentelemetry-ebpf-profiler) — README, supported runtimes, kernel requirements, overhead bound.
- [otel-profiling-agent README (Elastic, original design notes)](https://beta.pkg.go.dev/github.com/elastic/otel-profiling-agent) — tracer, tail calls, trace hashing, symbolization split.
- [HotSpot unwinder source](https://github.com/open-telemetry/opentelemetry-ebpf-profiler/blob/main/interpreter/hotspot/hotspot.go) and [Python unwinder source](https://github.com/open-telemetry/opentelemetry-ebpf-profiler/blob/main/interpreter/python/python.go) — design comments.
- [How Universal Profiling unwinds stacks without frame pointers and symbols](https://www.elastic.co/blog/universal-profiling-frame-pointers-symbols-ebpf) — Elastic, `.eh_frame` to BPF maps, history; [Elastic and optimyze press release](https://www.elastic.co/about/press/elastic-and-optimyze-join-forces-to-deliver-continuous-profiling-of-infrastructure-applications-and-services) (Oct 2021).
- [Elastic donation proposal](https://www.elastic.co/observability-labs/blog/elastic-donation-proposal-to-contribute-profiling-agent-to-opentelemetry) (Mar 2024) and [OpenTelemetry acceptance](https://opentelemetry.io/blog/2024/elastic-contributes-continuous-profiling-agent/) (Jun 2024).
- [OpenTelemetry Profiles enters public alpha](https://opentelemetry.io/blog/2026/profiles-alpha) (Mar 2026); [Elastic on the alpha](https://www.elastic.co/observability-labs/blog/otel-profiling-alpha); [Profiles data format](https://opentelemetry.io/docs/specs/otel/profiles/data-format/).
- [eBPF profiling with application context](https://www.datadoghq.com/blog/engineering/ebpf-profiling-application-context) — Datadog, Dec 2026, process and thread context OTEPs.
- Polar Signals: [DWARF-based stack walking using eBPF](https://polarsignals.com/blog/posts/2022/11/29/profiling-without-frame-pointers/) (2022), [Profiling Python and Ruby using eBPF](https://www.polarsignals.com/blog/posts/2023/10/04/profiling-python-and-ruby-with-ebpf) (2023), [Profiling Internals: JavaScript on V8](https://www.polarsignals.com/blog/posts/2026/06/18/profiling-internals-javascript-on-v8) (2026); [LPC 2022 talk](https://www.linuxplumbersconf.org/event/16/contributions/1361/contribution.pdf).
- [How the OpenTelemetry eBPF profiler symbolizes Go](https://grafana.com/blog/deep-dive-into-how-the-opentelemetry-ebpf-profiler-symbolizes-go) — Grafana, Mar 2026.
- [Alloy pyroscope.ebpf reference](https://grafana.com/docs/alloy/latest/reference/components/pyroscope/pyroscope.ebpf/); [Parca Agent](https://github.com/parca-dev/parca-agent); [Dash0 symbolization docs](https://www.dash0.com/docs/dash0/telemetry/profiling/symbolize-profiles).
- [No Frame Pointers, No Problem](https://overtone-aql.pages.dev/performance/otel-ebpf-profiler-deep-dive) — Overtone, Feb 2026, code walk-through of stack-delta maps (practitioner source; details not independently checked).
- [Strobelight](https://engineering.fb.com/2025/01/21/production-engineering/strobelight-a-profiling-service-built-on-open-source-technology/) — Meta, Jan 2025.
- [Linux 4.9's efficient BPF-based profiler](https://www.brendangregg.com/blog/2016-10-21/linux-efficient-profiler.html) — Gregg, 2016.
- [py-spy write-up](https://jvns.ca/blog/2018/09/08/an-awesome-new-python-profiler--py-spy-/) — Evans, 2018.
- [CoreCLR ExecutionManager data contract](https://source.dot.net/Microsoft.Diagnostics.DataContractReader.Contracts/Contracts/ExecutionManager/ExecutionManagerCore.cs.html) — code address to `MethodDesc`.

## ***Related Notes***
---
*The unwinding, JIT and kernel machinery this profiler reads from the outside, and the notes that cover the in-process alternatives.*

- [[Sampling Profilers and Safepoint Bias]] — In-VM samplers, perf maps, jitdump and Python trampolines: the cooperative alternatives.
- [[Stack Unwinding and Exception Tables]] — `.eh_frame`, frame pointers, SFrame: the native unwinding this profiler builds on.
- [[Precise Hardware Sampling]] — Skid, PEBS, IBS and SPE: what a sampled pc means on the hardware side.
- [[eBPF]] — The in-kernel VM, verifier and maps the profiler runs on.
- [[Kernel Observability and Tracing]] — perf events, kernel stacks and fleet-wide profiling cost.
- [[JIT Compilation]] — The tiers whose code the HotSpot and V8 unwinders recognize.
- [[Tiering Policies and Warm-up]] — Why the same function shows up as different code over time, and AOT caches the HotSpot unwinder can't read.
- [[Code Cache Management]] — Freed and reused JIT code is why frames carry cookies.
- [[Deoptimization and Speculation]] — Frames that change shape under the profiler.
- [[Free-Threaded CPython]] — Thread-state changes the Python unwinder must track.
- [[Linking and LTO]] — Build IDs and unwind tables are produced at link time.
- [[Reproducible Builds]] — Matching uploaded debug info to the deployed binary.
- [[Calling Conventions and ABIs]] — Frame layout and frame-pointer conventions.
- [[Profile-Guided Optimization]] — Fleet profiles feed AutoFDO and BOLT.
- [[Code Layout]] — A consumer of sampled hot paths.
- [[Microarchitectural Performance Models]] — Why sampled pcs are approximate on out-of-order cores.
- [[Compiler Benchmarking Methodology]] — Statistics for interpreting profile differences.
