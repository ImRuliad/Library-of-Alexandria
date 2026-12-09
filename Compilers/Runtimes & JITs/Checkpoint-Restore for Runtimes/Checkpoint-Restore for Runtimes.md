---
tags:
  - compilers
  - runtimes
  - jit
  - warm-up
  - checkpoint-restore
  - crac
  - criu
  - snapstart
  - serverless
  - v8
  - startup-snapshot
  - nodejs
status: complete
sources:
  - https://openjdk.org/projects/crac
  - https://docs.azul.com/crac/usage/guidelines
  - https://docs.azul.com/crac/usage/cpu-features
  - https://mail.openjdk.org/pipermail/crac-dev/2025-October/002866.html
  - https://mail.openjdk.org/pipermail/crac-dev/2026-February/003101.html
  - https://criu.org/Checkpoint/Restore
  - https://www.criu.org/
  - https://criu.org/Download/criu/4.x
  - https://docs.spring.io/spring-framework/reference/7.1/integration/checkpoint-restore.html
  - https://docs.spring.io/spring-boot/reference/packaging/checkpoint-restore.html
  - https://eclipse.dev/openj9/docs/criusupport/
  - https://javapro.io/2026/07/30/beyond-cold-starts-operating-restored-java-services-with-openj9-criu-support/
  - https://docs.aws.amazon.com/lambda/latest/dg/snapstart-uniqueness.html
  - https://docs.aws.amazon.com/lambda/latest/dg/snapstart-runtime-hooks-java.html
  - https://aws.amazon.com/blogs/compute/under-the-hood-how-aws-lambda-snapstart-optimizes-function-startup-latency
  - https://aws.amazon.com/blogs/aws/aws-lambda-snapstart-for-python-and-net-functions-is-now-generally-available
  - https://arxiv.org/abs/2102.12892
  - https://v8.dev/blog/custom-startup-snapshots
  - https://v8.dev/blog/embedded-builtins
  - https://docs.google.com/document/d/1YEIBdH7ocJfm6PWISKw03szNAgnstA2B3e8PZr_-Gp4/mobilebasic
  - https://docs.deno.com/api/node/v8/~/startupSnapshot
  - https://www.gnu.org/software/emacs/manual/html_node/elisp/Building-Emacs.html
  - https://koji-kojiro.github.io/sb-docs/build/html/sb-ext/function/SAVE-LISP-AND-DIE.html
  - https://www.kubernetes.io/blog/2026/01/21/introducing-checkpoint-restore-wg/
  - https://www.kubernetes.dev/resources/keps/5823/
  - https://kubernetes.io/docs/reference/node/kubelet-checkpoint-api
  - https://virtuslab.com/blog/software-development/jep-544-project-leyden-takes-the-next-step/
  - https://docs.azul.com/crac/usage/frameworks
  - https://openliberty.io/docs/latest/instanton.html
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Sizes of Snapshot|Three Sizes of Snapshot]]
    - [[#What a Warm Process Holds|What a Warm Process Holds]]
    - [[#The Coordination Contract|The Coordination Contract]]
    - [[#A Snapshot Is a Fork in Time|A Snapshot Is a Fork in Time]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#CRIU - Dumping a Process From the Outside|CRIU - Dumping a Process From the Outside]]
    - [[#CRaC - Making the JVM Cooperate|CRaC - Making the JVM Cooperate]]
    - [[#JIT Code and Machine Shape|JIT Code and Machine Shape]]
    - [[#Lambda SnapStart - Snapshotting the Whole MicroVM|Lambda SnapStart - Snapshotting the Whole MicroVM]]
    - [[#V8 and Node.js Startup Snapshots|V8 and Node.js Startup Snapshots]]
    - [[#What Must Be Re-seeded on Restore|What Must Be Re-seeded on Restore]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Instead of making startup cheaper, checkpoint/restore skips it: run the program until it is warm, freeze the whole thing to disk, and start every later instance from that frozen copy. The hard part is not saving memory; it is everything in the image that was only true at one moment, on one machine, for one process.*

- **The idea.** A warmed-up process already holds loaded classes, initialized frameworks, profiles and [[JIT Compilation|JIT-compiled]] code. Save that state once, then restore it instead of booting. This is the third answer to slow warm-up, beside [[AOT Caches and Training Runs|AOT caches]] and [[Closed-World AOT Compilation|closed-world AOT]].
- **Three sizes.** A *heap snapshot* saves only the language heap (V8 startup snapshots, Emacs's portable dumper, SBCL cores). A *process snapshot* saves one Linux process tree (CRIU, and CRaC on top of it for Java). A *VM snapshot* saves a whole microVM (AWS Lambda SnapStart on Firecracker).
- **Restore is a fork in time.** Every instance restored from one image starts with the same random-number state, the same IDs, the same clock readings and the same (now dead) sockets. Runtimes give programs hooks to run before the checkpoint and after the restore, and the program must use them.
- **JIT code ties the image to a CPU.** Code compiled on the checkpoint machine may use instructions the restore machine lacks. CRaC records the CPU features in use and refuses to restore where they are missing, unless the image was made with a smaller feature set ([Azul docs](https://docs.azul.com/crac/usage/cpu-features)).
- **It is fast.** In VirtusLab's October 2026 measurements, CRaC cut startup by 61% to 85%, more than Project Leyden's AOT cache, at the price of an image tied to the machine shape it was taken on ([VirtusLab](https://virtuslab.com/blog/software-development/jep-544-project-leyden-takes-the-next-step/)).

## ***The Problem***
---
*A managed runtime spends its first seconds or minutes doing work that is identical on every start. Short-lived and autoscaled processes may never get past that work, so most of their life is spent being slow.*

When a JVM, a Node.js process or a Python function starts, it loads and verifies code, runs framework initialization, reads configuration, opens connection pools and then runs in the interpreter until [[Tiering Policies and Warm-up|tiering]] has compiled the hot methods. For a server that lives for weeks, this is a rounding error. For a function that handles one request and is torn down, it is the whole bill. AWS describes Lambda cold starts for Java and .NET where just-in-time compilation alone takes "up to several seconds", and Python functions whose model loading takes "tens of seconds" ([AWS News Blog, Nov 2024](https://aws.amazon.com/blogs/aws/aws-lambda-snapstart-for-python-and-net-functions-is-now-generally-available)).

There are three ways out:

| Approach | What it saves across runs | What stays dynamic |
|---|---|---|
| [[AOT Caches and Training Runs\|AOT cache]] | Selected artifacts: class metadata, profiles, some compiled code | Everything else is rebuilt each start |
| [[Closed-World AOT Compilation\|Closed-world AOT]] | A compiled binary plus a pre-built heap | No JIT; reflection and loading declared up front |
| Checkpoint/restore | The entire state of a running process | Nothing is rebuilt unless a hook rebuilds it |

Checkpoint/restore is the bluntest tool: it saves everything, including things that should never have been saved.

## ***Foundations***
---
*Four ideas carry the topic: how much of the world a snapshot captures, what a warm process actually holds, the before/after hook contract every system converges on, and why a restore behaves like a fork that happens at an unknown later time.*

### Three Sizes of Snapshot

*The bigger the snapshot, the less the program has to cooperate, and the more state it drags along that the program never knew it had.*

| Size | Captures | Rebuilt on restore | Examples |
|---|---|---|---|
| Heap snapshot | Objects in the language heap, sometimes compiled code | Threads, OS resources, native state; the runtime boots normally around the heap | V8/Node.js startup snapshots, Emacs `emacs.pdmp`, SBCL core images |
| Process snapshot | Memory, registers, threads, file descriptors, sockets, namespaces of a process tree | Only what hooks rebuild | CRIU; CRaC and OpenJ9 CRIU support for Java |
| VM snapshot | Guest RAM plus virtual device state of a whole microVM | Only what the guest or its hooks rebuild | Lambda SnapStart, Firecracker snapshots (see [[MicroVMs and Sandboxing]]) |

A heap snapshot is the oldest and most portable kind, because it records objects, not addresses. SBCL's `save-lisp-and-die` saves "enough information to restart a Lisp process later in the same state", but only global state: the stack is unwound, only one thread may still be running, and open streams cannot survive because "the OS won't let us preserve a stream across save and load" ([SBCL docs](https://koji-kojiro.github.io/sb-docs/build/html/sb-ext/function/SAVE-LISP-AND-DIE.html)). Process and VM snapshots go further: they capture the threads and kernel objects too, so the program wakes up mid-thought.

### What a Warm Process Holds

*Sort a running process's state by what happens to it across a restore. Most of it is fine; a small, predictable part is wrong; a smaller part cannot be carried at all.*

| State | Across restore | Why |
|---|---|---|
| Loaded, linked classes; parsed modules | Fine | Pure function of the code |
| Initialized framework objects (dependency-injection graphs, caches of config) | Fine if the config is unchanged | Built from inputs that may differ in production |
| Profiles and JIT-compiled code | Fine on a compatible CPU | Machine code assumes CPU features ([[#JIT Code and Machine Shape\|below]]) |
| PRNG state, UUIDs, nonces, session keys | **Wrong**: duplicated in every clone | Meant to be unique per process |
| Clock readings, deadlines, cache expiry times | **Wrong**: time jumped | Wall-clock time passed while frozen |
| CPU count, memory limits, hostname, IP address | **Wrong** if the restore host differs | Read once at startup and cached |
| Open TCP connections, TLS sessions | **Dead** | The peer has moved on |
| Open files, configuration read from disk | Stale or invalid | The files may have changed |
| Secrets read during init | **Leaked** into the image | Any value the process saw is in the snapshot |

The last row is easy to forget. Spring's documentation tells users to assume "that any value 'seen' by the JVM, such as configuration properties coming from the environment, will be stored in those CRaC files" ([Spring Framework docs](https://docs.spring.io/spring-framework/reference/7.1/integration/checkpoint-restore.html)).

### The Coordination Contract

*Every system that snapshots a runtime ends up with the same two callbacks: one that runs just before the checkpoint to put away what cannot be saved, and one that runs just after the restore to rebuild it.*

| System | Before checkpoint | After restore |
|---|---|---|
| CRaC (Java) | `Resource.beforeCheckpoint()` | `Resource.afterRestore()` |
| Lambda SnapStart, Java | Same `org.crac` API | Same `org.crac` API |
| Lambda SnapStart, Python | `@register_before_snapshot` | `@register_after_restore` |
| Lambda SnapStart, .NET | `RegisterBeforeSnapshot()` | `RegisterAfterRestore()` |
| Node.js user-land snapshot | `v8.startupSnapshot.addSerializeCallback` | `addDeserializeCallback`, `setDeserializeMainFunction` |
| Spring Framework | `Lifecycle.stop()` on running beans | `Lifecycle.start()` |
| SBCL | `*save-hooks*` | `*init-hooks*` |
| Emacs | (dumping is a build step) | `after-pdump-load-hook` |

Sources: [Azul](https://docs.azul.com/crac/usage/guidelines), [AWS Java hooks](https://docs.aws.amazon.com/lambda/latest/dg/snapstart-runtime-hooks-java.html), [AWS News Blog](https://aws.amazon.com/blogs/aws/aws-lambda-snapstart-for-python-and-net-functions-is-now-generally-available), [Node.js API](https://docs.deno.com/api/node/v8/~/startupSnapshot), [Spring](https://docs.spring.io/spring-framework/reference/7.1/integration/checkpoint-restore.html), [SBCL](https://koji-kojiro.github.io/sb-docs/build/html/sb-ext/function/SAVE-LISP-AND-DIE.html), [Emacs manual](https://www.gnu.org/software/emacs/manual/html_node/elisp/Building-Emacs.html).

The contract is the same one a program makes with `fork()`: code that holds per-process state must be told when a copy is made. The difference is that a checkpoint may be restored hours later, on another machine, thousands of times.

```mermaid
stateDiagram-v2
    [*] --> Starting
    Starting --> Warm: init, training requests, JIT
    Warm --> BeforeCheckpoint: checkpoint requested
    BeforeCheckpoint --> Frozen: close sockets and files, stop threads
    Frozen --> Image: dump memory and state
    Image --> AfterRestore: restore (many times)
    AfterRestore --> Warm: reopen, reseed, re-read config
    BeforeCheckpoint --> Warm: CheckpointException
```

### A Snapshot Is a Fork in Time

*Restoring one image N times is N forks of the same process, each happening at an unknown later moment. Anything deterministic in the image repeats N times; anything that measured time is off by however long the image sat on disk.*

A pseudo-random generator is a function applied to its own state:

$$x_{k+1} = f(x_k), \qquad \text{output}_k = g(x_k)$$

*In plain words: the next number depends only on the current state. If two restored instances start with the same state $x_0$, they produce exactly the same sequence forever.*

That is harmless for a shuffle and catastrophic for a nonce, a session key or a version-4 UUID. Brooker and colleagues at AWS call cloning without changing identity "an unintentional Sybil attack", and note that the fix needs "a mechanism which can deterministically reseed userspace PRNGs with new entropy at restore time" ([Brooker et al., 2021](https://arxiv.org/abs/2102.12892)). The kernel can reseed its own generator; it cannot reach into a library's private PRNG state, or into random bytes a program already generated and buffered. The AWS SnapStart docs say exactly this: the internal state of every random number generator "is preserved exactly as it was at snapshot time, along with any random bytes that your application or its dependencies have already generated and stored in memory buffers" ([AWS docs](https://docs.aws.amazon.com/lambda/latest/dg/snapstart-uniqueness.html)).

Time has the same shape. A cache entry set to expire "in 5 minutes" at checkpoint time is long expired at restore. A scheduler that runs a task at a fixed rate will try to catch up on every run it missed: Spring warns that with `@Scheduled(fixedRate = 5000)`, "all missed executions between checkpoint and restore will be performed" on restore ([Spring Framework docs](https://docs.spring.io/spring-framework/reference/7.1/integration/checkpoint-restore.html)). For containers, Linux time namespaces let a restored process's monotonic clock carry on from where it stopped instead of jumping to the new host's uptime (see [[Timekeeping and Timers]]).

## ***How We Got Here***
---
*Saving a warm image is as old as Lisp; what changed is the size of the thing being saved. The line runs from language heaps, to Linux processes, to whole virtual machines, with the uniqueness problem arriving once images were restored many times instead of once.*

```mermaid
timeline
    title Snapshotting a warm runtime
    Lisp and Emacs era : Lisp core images (SBCL save-lisp-and-die) : Emacs dumps preloaded Lisp at build time
    2015 : V8 custom startup snapshots for embedders
    2017 : Proposal to snapshot Node.js bootstrap
    2018 : V8 embedded builtins in .text
    2020 : Emacs 27 portable dumper
    2021 : Restoring Uniqueness in MicroVM Snapshots
    2022 : Lambda SnapStart for Java : Kubernetes forensic container checkpointing (alpha)
    2023 : Spring Boot 3.2 CRaC support : Open Liberty InstantOn on OpenJ9 CRIU support
    2024 : CRIU 4.0 with CUDA plugin : SnapStart for Python and .NET : kubelet checkpoint API beta (v1.30)
    2026 : Kubernetes Checkpoint/Restore WG : KEP-5823 pod-level checkpoint (alpha)
```

- **Heap images.** Lisp systems have long saved a core image of the heap and restarted from it ([SBCL docs](https://koji-kojiro.github.io/sb-docs/build/html/sb-ext/function/SAVE-LISP-AND-DIE.html)). Emacs builds `temacs`, loads its Lisp libraries, then dumps the result; the portable dumper writes `emacs.pdmp` and the installed `emacs` is "actually an exact copy of `temacs`". The manual calls `pdump` "the most preferred" method because it avoids memory tricks that clash with modern address-space security ([Emacs manual](https://www.gnu.org/software/emacs/manual/html_node/elisp/Building-Emacs.html)).
- **V8 snapshots.** V8 boots each new context by deserializing a prepared heap instead of building the global object and builtins by hand. In 2015 it opened this to embedders: custom snapshots cut context creation from 40 ms to under 2 ms on desktop and from 270 ms to 10 ms on an average phone ([V8 blog](https://v8.dev/blog/custom-startup-snapshots)). In 2018 V8 moved builtin machine code out of the snapshot into the binary's `.text` section, so it is shared between processes instead of deserialized per isolate ([V8 blog](https://v8.dev/blog/embedded-builtins)).
- **Node.js.** A 2017 V8 team proposal set out to snapshot Node.js's own bootstrap, then about 200 ms for `node -e ""` against about 50 ms for V8's `d8` shell ([design doc](https://docs.google.com/document/d/1YEIBdH7ocJfm6PWISKw03szNAgnstA2B3e8PZr_-Gp4/mobilebasic)). Node later exposed user-land snapshots through `--build-snapshot` ([Node.js API](https://docs.deno.com/api/node/v8/~/startupSnapshot)).
- **CRIU and process snapshots.** CRIU checkpoints a Linux process tree entirely from user space and is integrated into OpenVZ, LXC, Docker, Podman and Kubernetes ([criu.org](https://www.criu.org/)). Version 4.0 (September 2024) added a plugin for NVIDIA CUDA applications ([CRIU 4.x](https://criu.org/Download/criu/4.x)); see [[Checkpointing#Transparent Process and Container Checkpoints|Checkpointing]] for the GPU side.
- **CRaC.** OpenJDK's Project CRaC, sponsored by the HotSpot Group, aims at "a new standard mechanism-agnostic API" to tell Java programs about checkpoint and restore ([OpenJDK](https://openjdk.org/projects/crac)). Spring (from Spring 6.1 and Spring Boot 3.2), Micronaut, Quarkus and Helidon support it ([Azul](https://docs.azul.com/crac/usage/frameworks)); Spring Framework's `Lifecycle` beans close and reopen resources around it ([Spring](https://docs.spring.io/spring-framework/reference/7.1/integration/checkpoint-restore.html)).
- **Serverless.** Lambda SnapStart shipped for Java on 28 November 2022 and for Python and .NET on 18 November 2024 ([AWS News Blog](https://aws.amazon.com/blogs/aws/aws-lambda-snapstart-for-python-and-net-functions-is-now-generally-available)). The uniqueness problem it raised had been written up by AWS engineers in 2021 ([Brooker et al.](https://arxiv.org/abs/2102.12892)).

## ***How It Works***
---
*Four concrete systems show the design space: CRIU dumps a process from outside, CRaC makes the JVM tidy up for it, SnapStart snapshots a whole microVM behind a cache, and V8 serializes only its heap. The last subsection collects what all of them must rebuild.*

### CRIU - Dumping a Process From the Outside

*CRIU freezes a process tree with ptrace, reads most of its state from `/proc`, and injects a small "parasite" into each process to read the rest from inside. Restore is the reverse: CRIU forks the tree and then turns itself into the processes it is restoring.*

Dumping, from the [CRIU wiki](https://criu.org/Checkpoint/Restore):

1. **Freeze the tree.** Starting from the root PID, CRIU walks `/proc/$pid/task/` and the `children` lists; "while walking tasks are stopped using the ptrace's PTRACE_SEIZE command".
2. **Read what `/proc` and ptrace expose.** Memory areas come from `/proc/$pid/smaps` and `map_files`, file descriptors from `/proc/$pid/fd`, registers through ptrace.
3. **Inject the parasite.** CRIU writes the bytes of an `mmap` system call at the task's current instruction pointer, runs it to get a block of memory, copies its parasite code there and runs it. From inside the address space the parasite dumps memory contents and credentials.
4. **Cure the task.** CRIU removes the parasite, puts back the original instructions and detaches, so the task can keep running or be killed.

```mermaid
flowchart LR
    A[Seize tree<br/>PTRACE_SEIZE] --> B[Read /proc<br/>maps, fds, stat]
    B --> C[Inject mmap<br/>at current IP]
    C --> D[Parasite dumps<br/>memory, creds]
    D --> E[Remove parasite,<br/>restore code]
    E --> F[(Image files)]
    F --> G[Fork tree]
    G --> H[Open files, sockets,<br/>namespaces, memory]
    H --> I[Jump to restorer blob]
    I --> J[Remap memory,<br/>timers, creds, threads]
```

Restoring, from the same page: CRIU reads the images, works out which processes share which resources, and `fork()`s the tree. Each process opens its files, builds sockets and namespaces and fills private memory. The final layout can overlap CRIU's own memory, so CRIU jumps into a small "restorer blob" that "doesn't intersect with criu mappings AND target mappings", unmaps CRIU, maps the target layout, and only then restores timers, credentials and threads. Processes must get their old PIDs back, which is why `clone3()` gained `set_tid` (see [[Processes and Threads]]). Kernel hardening can get in the way: sealing the vDSO and other kernel-made mappings breaks checkpoint/restore, which moves them (see [[System Calls and the User-Kernel Boundary]]).

CRIU needs no help from the program, which is both its strength and its limit. It saves an open TCP connection faithfully, but the other end has long since given up.

### CRaC - Making the JVM Cooperate

*CRaC turns CRIU's transparent snapshot into a coordinated one. Before the checkpoint the JVM asks every registered resource to close what cannot be saved, and refuses to checkpoint if anything is still open.*

The workflow, from [Azul's guidelines](https://docs.azul.com/crac/usage/guidelines) and the [Spring docs](https://docs.spring.io/spring-framework/reference/7.1/integration/checkpoint-restore.html):

```bash
# 1. start with a checkpoint directory, then warm the app up
java -XX:CRaCCheckpointTo=/crac -jar app.jar
# 2. take the checkpoint once it is warm
jcmd app.jar JDK.checkpoint
# 3. start every later instance from the image
java -XX:CRaCRestoreFrom=/crac
```

The program's side is the `org.crac` API. A resource registers with a `Context`, usually the global one; `beforeCheckpoint()` hooks run in one order and `afterRestore()` hooks in the reverse ([Azul](https://docs.azul.com/crac/usage/guidelines)). A connection pool that must not carry live sockets into the image looks like this:

```java
public final class PoolResource implements org.crac.Resource {
    private final DataSourcePool pool;

    PoolResource(DataSourcePool pool) {
        this.pool = pool;
        // keep a strong reference: the Context holds only a weak one
        org.crac.Core.getGlobalContext().register(this);
    }

    @Override public void beforeCheckpoint(org.crac.Context<? extends org.crac.Resource> c) {
        pool.closeAll();          // no open sockets in the image
    }

    @Override public void afterRestore(org.crac.Context<? extends org.crac.Resource> c) {
        pool.reconnect(Config.reload());   // new host, maybe new credentials
    }
}
```

The weak-reference comment is real: AWS's SnapStart docs warn that `Context` "maintains only a `WeakReference` to the registered object", so a hook whose object is garbage-collected silently never runs ([AWS](https://docs.aws.amazon.com/lambda/latest/dg/snapstart-runtime-hooks-java.html)).

What CRaC adds over bare CRIU:

- **A safety check.** If a file or socket is still open at checkpoint time, the JVM throws a `CheckpointException` that "describes the problematic state in the application" instead of writing a broken image ([Azul](https://docs.azul.com/crac/usage/guidelines)).
- **Two kinds of checkpoint.** Spring's automatic mode, `-Dspring.context.checkpoint=onRefresh`, checkpoints after all singletons are built but before the app starts serving. It "does not allow to have a fully warmed-up JVM". An on-demand checkpoint after real traffic gives a restored JVM that is "equally warmed-up, allowing potentially peak performance immediately", but needs a way to send it that traffic before the checkpoint ([Spring](https://docs.spring.io/spring-framework/reference/7.1/integration/checkpoint-restore.html)).
- **Pluggable engines.** CRIU is the usual engine. Azul's `warp` engine "does not require additional capabilities", whereas CRIU in a container needs `CHECKPOINT_RESTORE` and `SYS_PTRACE`. The image is roughly the size of the JVM's resident memory ([Azul](https://docs.azul.com/crac/usage/guidelines)).
- **The JIT keeps going.** A restored HotSpot JVM "retains all the capabilities of the HotSpot JVM, including further JIT optimizations at runtime" ([Spring Boot docs](https://docs.spring.io/spring-boot/reference/packaging/checkpoint-restore.html)). Profiles and [[Code Cache Management|code cache]] contents come back as they were, and the JIT can still [[Deoptimization and Speculation|deoptimize]] or recompile if production behaves differently from the warm-up traffic.

Eclipse OpenJ9 takes the same approach with its own API and adds JVM-level care: during checkpoint it swaps in a restricted security provider, and a restore option controls whether code compiled after restore may be non-portable ([OpenJ9 docs](https://eclipse.dev/openj9/docs/criusupport/)).

### JIT Code and Machine Shape

*An image full of JIT-compiled code is a binary compiled for the checkpoint machine. Restoring it somewhere else is like running a `-march=native` build on an older CPU.*

A JIT normally asks the CPU what it supports and uses all of it. HotSpot, for example, picks vector widths and instructions during [[Instruction Selection|instruction selection]] from the features it detected at startup. After a restore, that code is already in the code cache, and, as Azul's docs put it, "CRaC cannot reconfigure an already running JVM to stop using CPU features" ([Azul](https://docs.azul.com/crac/usage/cpu-features)). So the image records the features it used, and the restoring JVM checks them:

| `-XX:CPUFeatures=` | Meaning | Cost |
|---|---|---|
| `native` (default) | Use everything this CPU has | Image restores only on equal or newer CPUs |
| `generic` | A conservative baseline meant to run on all current CPUs | "can reduce performance because advanced instructions may be disabled" |
| hex bitmasks | Exactly the features given; take the bitwise AND of every target fleet's masks | Only the features every target shares |
| `ignore` | Do not record features | "weakens restore compatibility guarantees" |

On the restore side, Zulu's `-XX:CheckCPUFeatures=compatible` (the default) accepts any CPU that has at least the recorded features; skipping the check can end in a `SIGILL` crash ([Azul](https://docs.azul.com/crac/usage/cpu-features)). Getting this right is still work in progress: an October 2025 fix for "CRaC restore fails with different CPUs" left a reviewer noting that an Ivy Bridge to Sandy Bridge test "is still crashing", suspected to be features (`CMPXCHG16B`, `LAHF64_SAHF64`) the mask did not track ([crac-dev](https://mail.openjdk.org/pipermail/crac-dev/2025-October/002866.html)).

CPU features are only one part of machine shape. A JVM also sizes its heap, GC threads and JIT compiler threads from the cores and memory it saw at startup. OpenJ9 reuses the heap sizes and regions fixed at checkpoint; a checkpoint taken without memory limits and restored with them "does not detect the memory limits" ([OpenJ9 docs](https://eclipse.dev/openj9/docs/criusupport/)), and only a subset of options, such as compilation thread counts, can be changed at restore ([javapro, July 2026](https://javapro.io/2026/07/30/beyond-cold-starts-operating-restored-java-services-with-openj9-criu-support/)). [[AOT Caches and Training Runs|AOT caches]] avoid most of this by checking compatibility at startup and falling back to the JIT, which a fully restored process cannot do.

### Lambda SnapStart - Snapshotting the Whole MicroVM

*SnapStart takes a Firecracker snapshot of a function's entire execution environment after its init code runs, stores it as encrypted chunks behind three cache tiers, and restores from it instead of running init on every cold start.*

From AWS's [under-the-hood post](https://aws.amazon.com/blogs/compute/under-the-hood-how-aws-lambda-snapstart-optimizes-function-startup-latency) (August 2025):

- **When.** Publishing a function version runs initialization and saves a Firecracker snapshot "of the memory and disk state" of the environment. This can take a few minutes. Lambda regenerates snapshots for patches and runtime upgrades.
- **Where.** Snapshots are split into 512 KB chunks. A chunk takes up to hundreds of milliseconds from S3, single-digit milliseconds from a per-Availability-Zone cache, and about 1 ms from a cache on the worker host.
- **What first.** On the first restore, Lambda records which chunks the function touches. Later cold starts load that working set ahead of need, so rarely used memory is fetched only if touched.
- **Result.** Cold starts drop to "as low as sub-second" for functions with long init; functions that already init in hundreds of milliseconds are pointed to provisioned concurrency instead.

Code that never ran during init is not warm in the snapshot. AWS suggests *priming*: calling the code paths you care about during init or in a before-snapshot hook, so their classes are loaded and their methods compiled before the snapshot ([AWS](https://aws.amazon.com/blogs/compute/under-the-hood-how-aws-lambda-snapstart-optimizes-function-startup-latency)). That is a training run in all but name.

Restore has a deadline: the runtime must load and all `afterRestore()` hooks must finish within 10 seconds, or the invoke fails with `SnapStartTimeoutException` ([AWS Java hooks](https://docs.aws.amazon.com/lambda/latest/dg/snapstart-runtime-hooks-java.html)).

A Python function shows the uniqueness trap and its fix:

```python
import random, uuid
from snapshot_restore_py import register_after_restore

rng = random.Random()          # seeded once, during init
INSTANCE_ID = str(uuid.uuid4())  # created during init

# BUG without the hook: every environment restored from this snapshot
# has the same rng state and the same INSTANCE_ID.

@register_after_restore
def refresh_uniqueness():
    global INSTANCE_ID
    rng.seed()                 # reseed from os.urandom, which Lambda reseeds
    INSTANCE_ID = str(uuid.uuid4())

def handler(event, context):
    return {"id": INSTANCE_ID, "roll": rng.randint(1, 6)}
```

The hook decorators come from `snapshot_restore_py`, built into the Python runtime ([AWS News Blog](https://aws.amazon.com/blogs/aws/aws-lambda-snapstart-for-python-and-net-functions-is-now-generally-available)). AWS's own guidance is simpler still: create unique values in the handler, not during init, and use generators that read the kernel on every call (`random.SystemRandom` in Python, `new SecureRandom()` in Java, `RandomNumberGenerator` in .NET, `crypto/rand` in Go). Lambda reseeds `/dev/random` and `/dev/urandom` with fresh entropy on restore, but Java's `DRBG` and `SHA1PRNG` algorithms keep internal state and "don't guarantee unique values" after restore. For Java, AWS publishes a SpotBugs plugin that flags code assuming uniqueness ([AWS](https://docs.aws.amazon.com/lambda/latest/dg/snapstart-uniqueness.html)). Below the guest, the same problem is handled by VM generation IDs, covered in [[MicroVMs and Sandboxing#Snapshots and Fast Restore|MicroVMs and Sandboxing]].

### V8 and Node.js Startup Snapshots

*V8 never snapshots a process. It serializes objects in its heap to a blob and deserializes them into a fresh isolate, so the embedder must re-supply every pointer that leads outside the heap.*

A V8 context is a graph of heap objects: the global object, builtins, and whatever a startup script created. `CreateSnapshotDataBlob` runs a script in a new context and serializes the resulting heap; an isolate created from that blob gets contexts that are "exact copies of the one from which we took a snapshot" ([V8 blog](https://v8.dev/blog/custom-startup-snapshots)). What cannot be captured is everything that points out of the heap:

- **Native callbacks.** Functions backed by C++ cannot be serialized by V8; their addresses must be registered as *external references* and supplied again in the same order when deserializing ([Node.js design doc](https://docs.google.com/document/d/1YEIBdH7ocJfm6PWISKw03szNAgnstA2B3e8PZr_-Gp4/mobilebasic)).
- **Off-heap memory.** The 2015 post ruled out typed arrays because "the backing store may be allocated outside of V8".
- **Time and randomness.** Values from `Math.random` or `Date.now` taken while building the snapshot are frozen into it ([V8 blog](https://v8.dev/blog/custom-startup-snapshots)).

Node.js exposes the same mechanism to applications:

```bash
node --snapshot-blob snap.blob --build-snapshot entry.js   # build once
node --snapshot-blob snap.blob                             # start from it
```

Inside `entry.js`, `v8.startupSnapshot.addSerializeCallback` can "release resources that should not or cannot be serialized", `addDeserializeCallback` re-acquires them, and `setDeserializeMainFunction` sets the entry point after restore. `process.env` and `process.argv` are refreshed on deserialization, and an application started from a user-land snapshot "cannot be snapshotted again" ([Node.js API](https://docs.deno.com/api/node/v8/~/startupSnapshot)).

Compared with CRaC, a V8 snapshot is portable and small but less warm: it saves objects and, if the embedder asks, bytecode, but no threads, no OS state and none of the optimizing compilers' output, so [[Tiering Policies and Warm-up|tiering]] starts from scratch.

### What Must Be Re-seeded on Restore

*Across every system the list of things to fix after restore is the same; only who fixes them differs.*

| Category | Example | Usual fix | Done by |
|---|---|---|---|
| Kernel randomness | `/dev/urandom` pool | Inject entropy; VM generation ID | Platform (Lambda, VMGenID) |
| User-space PRNG state | `SHA1PRNG`, Python `random.Random` | Reseed in after-restore hook, or read the kernel each call | Program or library |
| Identities | Instance UUIDs, request-ID prefixes | Generate after restore or per request | Program |
| Clocks and timers | Cache expiry, fixed-rate schedules | Recompute deadlines; time namespaces for monotonic clocks | Program; kernel for containers |
| Network | Pooled TCP and TLS connections | Close before checkpoint, reconnect after | Program (CRaC refuses open sockets) |
| Files and config | Config read at init | Close before checkpoint, re-read after | Program |
| Machine shape | CPU features, core count, memory limit | Record and check; resize thread pools | Runtime, partly |
| Secrets | Credentials read during init | Fetch after restore; protect the image | Program and operator |

## ***Where It Is Now***
---
*As of December 2026: checkpoint/restore is production-grade on AWS Lambda and available in several Java distributions, but not in mainline OpenJDK, which is betting on Leyden's AOT cache instead. Kubernetes is building pod-level checkpointing, pushed largely by GPU inference cold starts.*

- **Java.** Project CRaC remains an OpenJDK project with no JEP; its repository tracks mainline, merging JDK 27 builds in February 2026 ([crac-dev](https://mail.openjdk.org/pipermail/crac-dev/2026-February/003101.html)). Users get it through CRaC-enabled builds such as Azul Zulu and BellSoft Liberica, which Spring Boot 4.2's docs name as requirements ([Spring Boot](https://docs.spring.io/spring-boot/reference/packaging/checkpoint-restore.html)). Mainline is shipping [[AOT Caches and Training Runs|Leyden's AOT cache]] instead; in VirtusLab's October 2026 tests CRaC was still the fastest of the two on startup (61% and 85% gains), with the machine-shape caveat ([VirtusLab](https://virtuslab.com/blog/software-development/jep-544-project-leyden-takes-the-next-step/)). OpenJ9's CRIU support is still labelled a "technical preview" for containers on Red Hat UBI 8 and 9 ([OpenJ9](https://eclipse.dev/openj9/docs/criusupport/)).
- **Serverless.** Lambda SnapStart covers Java, Python 3.12+ and .NET 8+, charges for caching each snapshot and for each restore, and keeps snapshots refreshed as runtimes are patched ([AWS News Blog](https://aws.amazon.com/blogs/aws/aws-lambda-snapstart-for-python-and-net-functions-is-now-generally-available), [AWS](https://aws.amazon.com/blogs/compute/under-the-hood-how-aws-lambda-snapstart-optimizes-function-startup-latency)).
- **Kubernetes.** The kubelet's container checkpoint API, built for forensics, has been beta and on by default since v1.30 ([Kubernetes docs](https://kubernetes.io/docs/reference/node/kubelet-checkpoint-api)). A Checkpoint/Restore Working Group formed on 21 January 2026, listing "Accelerating startup of applications with long initialization times, including Java applications and LLM inference services" among its goals ([Kubernetes blog](https://www.kubernetes.io/blog/2026/01/21/introducing-checkpoint-restore-wg/)). KEP-5823 adds `CheckpointPod`/`RestorePod` CRI calls and a `PodCheckpoint` object, with alpha targeted at v1.38 and restricted to same-node restore ([KEP-5823](https://www.kubernetes.dev/resources/keps/5823/)).
- **GPU inference.** Most of CRIU's 2026 news is about cold starts for LLM serving: snapshotting vLLM, SGLang and NVIDIA Dynamo servers ([criu.org](https://www.criu.org/)). The mechanism is the CRIU plus `cuda-checkpoint` design described in [[Checkpointing#Transparent Process and Container Checkpoints|Checkpointing]]; for an inference server the "warm state" is mostly loaded model weights and compiled kernels rather than JIT code.
- **JavaScript.** V8 snapshots are an invisible default in Chrome and Node.js; user-land snapshots remain a flag-driven Node.js feature whose API is marked unstable ([Node.js API](https://docs.deno.com/api/node/v8/~/startupSnapshot)).

## ***Trade-offs & Open Problems***
---
*Checkpoint/restore wins on raw startup speed and loses on portability, security and the need for every library to cooperate. The open problems are about making a frozen process safe to copy, not about making it faster.*

| | AOT cache | Closed-world AOT | Process/VM snapshot | Heap snapshot |
|---|---|---|---|---|
| Startup | Faster | Fastest cold binary | Fastest, already warm | Fast for init, cold for JIT |
| Peak performance | JIT reaches it | Limited by build-time knowledge | Immediate if the checkpoint was warm | JIT reaches it |
| Portability | Checked at startup, falls back safely | Per target binary | Tied to CPU features, kernel, sometimes PIDs | Same binary only |
| Program changes needed | None | Reflection config | Hooks for every stateful resource | Hooks for native state |
| Secrets risk | Low | Build-time heap only | Everything the process saw | What the snapshot script saw |
| Artifact size | Cache files | One binary | About the process's resident memory | Heap size |

- **Cooperation does not compose.** A program is only safe to snapshot if every library holding a socket, file, PRNG or timer registers a hook. One library that caches a `SecureRandom` instance with internal state is enough to duplicate nonces across instances. Static checkers such as AWS's SpotBugs rules help, but only for patterns they know ([AWS](https://docs.aws.amazon.com/lambda/latest/dg/snapstart-uniqueness.html)).
- **Reseeding has a race.** Even with VM generation IDs, there is a window between restore and the moment a library notices it was cloned. Brooker et al. conclude that none of the mechanisms fully prevent reuse and that an external fence, such as a health check before taking traffic, is still needed ([Brooker et al.](https://arxiv.org/abs/2102.12892)).
- **Images are secrets.** A snapshot contains whatever the process had in memory: credentials, decrypted keys, user data from warm-up requests. Images shipped inside container images need the same protection as the secrets themselves ([Spring](https://docs.spring.io/spring-framework/reference/7.1/integration/checkpoint-restore.html)).
- **Warm for whom?** A checkpoint is as warm as the traffic that preceded it. Spring's automatic checkpoint is barely warm; an on-demand checkpoint after synthetic traffic carries that traffic's profiles, the same representativeness problem as [[AOT Caches and Training Runs#The Training-Run Bargain|training runs]] and [[Profile-Guided Optimization]].
- **The kernel keeps moving.** Hardening such as sealed system mappings and shadow stacks has to be taught to CRIU one feature at a time (CRIU 4.0 added shadow-stack support, [CRIU 4.x](https://criu.org/Download/criu/4.x)).
- **Portable JIT code.** The clean fix for machine-shape ties would be a JIT that knows its code may outlive the CPU it was compiled on, compiling for a fleet-wide baseline before the checkpoint and recompiling hot methods for the local CPU after restore. OpenJ9's portable/non-portable restore modes and CRaC's feature masks are first steps.
- **No standard in the JDK.** CRaC's API lives outside `java.*`, and mainline OpenJDK has so far chosen AOT caches, which never trust stale state, over process snapshots, which always do.

## ***Resources***
---
*Read the CRIU wiki page for the mechanism, Azul's CRaC guidelines and CPU-features page for the JVM side, then AWS's uniqueness page and Brooker et al. for why restore is harder than it looks.*

**Process snapshots**
- [Checkpoint/Restore](https://criu.org/Checkpoint/Restore) (CRIU wiki): dump with ptrace and parasite code, restore via the restorer blob. [criu.org](https://www.criu.org/) for news, [CRIU 4.x](https://criu.org/Download/criu/4.x) for release notes.
- [Project CRaC](https://openjdk.org/projects/crac) (OpenJDK) and the [crac-dev list](https://mail.openjdk.org/pipermail/crac-dev/2026-February/003101.html).
- [CRaC usage guidelines](https://docs.azul.com/crac/usage/guidelines) and [CPU features](https://docs.azul.com/crac/usage/cpu-features) (Azul).
- [JVM Checkpoint Restore](https://docs.spring.io/spring-framework/reference/7.1/integration/checkpoint-restore.html) (Spring Framework) and [Checkpoint and Restore With the JVM](https://docs.spring.io/spring-boot/reference/packaging/checkpoint-restore.html) (Spring Boot).
- [CRIU support](https://eclipse.dev/openj9/docs/criusupport/) (Eclipse OpenJ9) and [Beyond Cold Starts](https://javapro.io/2026/07/30/beyond-cold-starts-operating-restored-java-services-with-openj9-criu-support/) (javapro, July 2026).

**VM snapshots and serverless**
- [Under the hood: how AWS Lambda SnapStart optimizes function startup latency](https://aws.amazon.com/blogs/compute/under-the-hood-how-aws-lambda-snapstart-optimizes-function-startup-latency) (AWS, August 2025).
- [Handling uniqueness with Lambda SnapStart](https://docs.aws.amazon.com/lambda/latest/dg/snapstart-uniqueness.html) and [runtime hooks for Java](https://docs.aws.amazon.com/lambda/latest/dg/snapstart-runtime-hooks-java.html) (AWS docs).
- [SnapStart for Python and .NET](https://aws.amazon.com/blogs/aws/aws-lambda-snapstart-for-python-and-net-functions-is-now-generally-available) (AWS News Blog, November 2024).
- [Restoring Uniqueness in MicroVM Snapshots](https://arxiv.org/abs/2102.12892) (Brooker et al., AWS, 2021).

**Heap snapshots**
- [Custom startup snapshots](https://v8.dev/blog/custom-startup-snapshots) (V8, 2015) and [Embedded builtins](https://v8.dev/blog/embedded-builtins) (V8, 2018).
- [Speeding up Node.js startup using V8 snapshot](https://docs.google.com/document/d/1YEIBdH7ocJfm6PWISKw03szNAgnstA2B3e8PZr_-Gp4/mobilebasic) (V8 team design doc, 2017) and the [`v8.startupSnapshot` API](https://docs.deno.com/api/node/v8/~/startupSnapshot).
- [Building Emacs](https://www.gnu.org/software/emacs/manual/html_node/elisp/Building-Emacs.html) (Emacs Lisp manual) and [save-lisp-and-die](https://koji-kojiro.github.io/sb-docs/build/html/sb-ext/function/SAVE-LISP-AND-DIE.html) (SBCL).

**Kubernetes**
- [Announcing the Checkpoint/Restore Working Group](https://www.kubernetes.io/blog/2026/01/21/introducing-checkpoint-restore-wg/) (January 2026), [KEP-5823](https://www.kubernetes.dev/resources/keps/5823/), [Kubelet Checkpoint API](https://kubernetes.io/docs/reference/node/kubelet-checkpoint-api).

**Comparison**
- [JEP 544: Project Leyden takes the next step](https://virtuslab.com/blog/software-development/jep-544-project-leyden-takes-the-next-step/) (VirtusLab, October 2026): CRaC against Leyden on startup.

## ***Related Notes***
---
*Checkpoint/restore sits beside the other answers to warm-up and leans on the OS and VM machinery that does the actual freezing; these notes cover both sides.*

- [[AOT Caches and Training Runs]] — The cautious alternative: save selected artifacts, check them at startup, fall back to the JIT.
- [[Closed-World AOT Compilation]] — Snapshots only the heap at build time and drops the JIT entirely.
- [[Tiering Policies and Warm-up]] — The warm-up that a restored process skips.
- [[JIT Compilation]] — The tiers whose output ends up frozen in the image.
- [[Code Cache Management]] — Where restored JIT code lives.
- [[Deoptimization and Speculation]] — How a restored JVM recovers when production disagrees with its warm-up.
- [[Instruction Selection]] — Where CPU-feature-specific code that ties an image to a machine is chosen.
- [[Profile-Guided Optimization]] — The same "is the training traffic representative" problem.
- [[Garbage Collection]] — Heap layout that a restored JVM cannot change.
- [[MicroVMs and Sandboxing]] — Firecracker snapshots and VM generation IDs under SnapStart.
- [[Checkpointing]] — CRIU with GPU state, and checkpoints for fault tolerance rather than startup.
- [[Containers, Namespaces and cgroups]] — The isolation CRIU has to rebuild on restore.
- [[Timekeeping and Timers]] — Time namespaces that keep restored clocks consistent.
- [[Processes and Threads]] — `clone3` and `set_tid`, which let CRIU restore exact PIDs.
- [[System Calls and the User-Kernel Boundary]] — Mapping sealing that checkpoint/restore must work around.
- [[Mixed-Mode AOT Binaries]] — Putting a JIT back into an AOT binary, another way to mix ahead-of-time and run-time state.
