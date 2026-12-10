---
tags:
  - compilers
  - runtimes
  - free-threading
  - cpython
  - python
  - gil
  - reference-counting
  - memory-reclamation
  - concurrency
status: complete
sources:
  - https://peps.python.org/pep-703/
  - https://peps.python.org/pep-0779/
  - https://peps.python.org/pep-0836/
  - https://docs.python.org/3.15/howto/free-threading-python.html
  - https://docs.python.org/3.15/howto/free-threading-extensions.html
  - https://docs.python.org/3.15/c-api/synchronization.html
  - https://docs.python.org/3.15/whatsnew/3.15.html
  - https://docs.python.org/3/whatsnew/3.14.html
  - https://docs.python.org/3/library/sys.html#sys.setswitchinterval
  - https://chromium.googlesource.com/external/github.com/python/cpython/+/a728080492e6cdcffebbfe11e520a1cf6e7aaee1/InternalDocs/qsbr.md
  - https://chromium.googlesource.com/external/github.com/python/cpython/+/6ea3f8cd7ff4ff9769ae276dabc0753e09dca998%5E%21
  - https://chromium.googlesource.com/external/github.com/python/cpython/+/6b9a6c6ec3bbc9795df67b87340e2ea58f42b3d4/Lib/test/test_thread_local_bytecode.py
  - https://core.ac.uk/download/186334775.pdf
  - https://mail.python.org/archives/list/python-dev@python.org/thread/ABR2L6BENNA6UPSPKV474HCS4LWT26GY
  - https://discuss.python.org/t/a-steering-council-notice-about-pep-703-making-the-global-interpreter-lock-optional-in-cpython/30474/1
  - https://discuss.python.org/t/pep-703-making-the-global-interpreter-lock-optional-in-cpython-acceptance/37075/1
  - https://lwn.net/SubscriberLink/940780/3fa7d5411d265979/
  - https://lwn.net/Articles/1078367/
  - https://lwn.net/Articles/1102102/
  - https://discuss.python.org/t/improving-multithreaded-scaling-in-numpy/108331
  - https://arxiv.org/html/2603.04782
  - https://pycon-archive.python.org/2016/schedule/presentation/2101
created: 2026-11-29
updated: 2026-11-29
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What the GIL Actually Protected|What the GIL Actually Protected]]
    - [[#Why Reference Counting Is the Hard Part|Why Reference Counting Is the Hard Part]]
    - [[#Safe Memory Reclamation|Safe Memory Reclamation]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Object Header|The Object Header]]
    - [[#Biased Reference Counting|Biased Reference Counting]]
    - [[#Immortal Objects|Immortal Objects]]
    - [[#Deferred and Per-Thread Reference Counting|Deferred and Per-Thread Reference Counting]]
    - [[#mimalloc and Optimistic Lock-Free Reads|mimalloc and Optimistic Lock-Free Reads]]
    - [[#QSBR: When Old Memory Can Be Freed|QSBR: When Old Memory Can Be Freed]]
    - [[#Per-Object Locks and Critical Sections|Per-Object Locks and Critical Sections]]
    - [[#A Stop-the-World Collector|A Stop-the-World Collector]]
    - [[#The Specializer and the JIT Without a GIL|The Specializer and the JIT Without a GIL]]
    - [[#What Changes for C Extensions|What Changes for C Extensions]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Free-threaded CPython is a build of the standard Python interpreter with the global interpreter lock (GIL) removed, so Python threads can run bytecode on several cores at once. Getting there meant redesigning reference counting, memory reclamation, container locking and the specializing interpreter so a single thread pays only a few percent.*

- **What it is.** A `--disable-gil` build (binary names end in `t`, like `python3.14t`) designed in [PEP 703](https://peps.python.org/pep-703/) by Sam Gross. It was experimental in 3.13 (Oct 2024), became officially supported but optional in 3.14 under [PEP 779](https://peps.python.org/pep-0779/), and in 3.15 (released 9 Oct 2026) gained a stable ABI, `abi3t` ([What's New in 3.15](https://docs.python.org/3.15/whatsnew/3.15.html)).
- **The core tricks.** *Biased* reference counting makes the owning thread's increments non-atomic; *immortal* objects skip counting; *deferred* counting skips stack references to hot shared objects like functions and modules; *QSBR* delays freeing a list's or dict's old storage until no reader can still see it; per-object mutexes plus "critical sections" replace the one big lock ([PEP 703](https://peps.python.org/pep-703/); [QSBR internals](https://chromium.googlesource.com/external/github.com/python/cpython/+/a728080492e6cdcffebbfe11e520a1cf6e7aaee1/InternalDocs/qsbr.md)).
- **The cost.** Single-threaded overhead on pyperformance is about 1% on macOS aarch64 to 8% on x86-64 Linux, and memory use is higher (non-GC objects like `None` grow from 16 to 32 bytes on AMD64) ([free-threading HOWTO](https://docs.python.org/3.15/howto/free-threading-python.html)).
- **Late 2026.** The specializing interpreter now runs unconditionally in the free-threaded build; the experimental JIT never became free-threading safe and its path to support (PEP 836) was withdrawn in October 2026 ([PEP 836](https://peps.python.org/pep-0836/); [LWN, Oct 2026](https://lwn.net/Articles/1102102/)).

## ***The Problem***
---
*CPython's runtime, and thousands of C extensions, were written assuming that only one thread touches Python objects at a time. Removing the GIL means every one of those assumptions has to be replaced by something cheap enough that single-threaded code barely notices.*

The GIL is one mutex per interpreter. A thread must hold it to run bytecode or touch Python objects, and the interpreter makes the running thread offer it to others every *switch interval* (5 ms by default, see [`sys.setswitchinterval`](https://docs.python.org/3/library/sys.html#sys.setswitchinterval)). That gives three properties for free:

| Free with the GIL | What breaks without it |
|---|---|
| Reference count updates are plain `++`/`--` | Two threads racing on `ob_refcnt` lose updates, so objects leak or are freed while in use |
| `list.append`, `dict[k] = v` never see a half-finished resize | A reader can follow a pointer into a backing array another thread just freed |
| The interpreter can rewrite its own bytecode and inline caches in place | Another thread can execute a half-written specialized instruction |

The obvious fix, making every refcount operation atomic and putting a lock on every container, was tried. Larry Hastings' Gilectomy did roughly that, and PEP 703 says its own design improves on Gilectomy's single-thread performance and scalability ([PEP 703, Related Work](https://peps.python.org/pep-703/)). Atomic read-modify-writes on every `INCREF` are expensive, and they turn shared objects like `None` or a module's globals dict into cache-line ping-pong between cores.

So the real problem is a compiler-and-runtime one: find, for each kind of access, a protocol that is correct under true parallelism and nearly free in the common case where only one thread is involved.

## ***Foundations***
---
*Three ideas underpin the design: what the GIL guaranteed, why reference counting is the bottleneck, and how lock-free readers can coexist with freeing memory.*

### What the GIL Actually Protected

*The GIL protected the interpreter's internals, not user code. Code like `counter += 1` was never atomic under the GIL either; free threading makes such races more likely to show up but does not create them.*

```python
# Illustrative, not run here: racy in BOTH builds.
import threading
counter = 0
def work():
    global counter
    for _ in range(1_000_000):
        counter += 1          # LOAD_GLOBAL, BINARY_OP, STORE_GLOBAL: a switch can land between them
threads = [threading.Thread(target=work) for _ in range(4)]
for t in threads: t.start()
for t in threads: t.join()
print(counter)                # may print less than 4_000_000 under either build
```

What the GIL did make safe was the interpreter's own data: refcounts, the internal state of `list`, `dict` and `set`, the allocator, the garbage collector's lists, and the inline caches the specializer writes. Free threading has to keep *those* safe, and keep Python-level operations like `list.append` free of crashes, while leaving higher-level atomicity to the programmer (see [[Concurrency Memory Models]] for the vocabulary).

### Why Reference Counting Is the Hard Part

*CPython frees an object the moment its count hits zero, and it touches counts on nearly every bytecode. Any synchronization added to `Py_INCREF`/`Py_DECREF` is paid billions of times.*

[[Reference Counting and Reuse]] covers the general family. The specific constraints here:

- Counts change on every load from a local, every push to the evaluation stack and every call, so the operation must stay a few instructions.
- Some objects are shared by *every* thread (`None`, small ints, builtins, a module's functions). Atomic updates on them serialize all cores on one cache line.
- Some objects are read without a lock (see below), so a reader may try to `INCREF` an object at the very moment another thread drops it to zero.

The insight from Choi, Shull and Torrellas's *Biased Reference Counting* (PACT 2018) is that "most objects are only accessed by a single thread". Giving each object an owner thread lets the owner use non-atomic updates; in their Swift implementation this made RC operations "more than twice faster in the common case" and cut client programs' average execution time by 22.5% ([Choi's dissertation, ch. 4](https://core.ac.uk/download/186334775.pdf)).

### Safe Memory Reclamation

*If readers take no lock, a writer that replaces a data structure cannot free the old one immediately; it must wait until every reader that might hold a pointer to it has moved on.*

This is the problem [[Read-Copy-Update (RCU)]] solves in the Linux kernel, and that hazard pointers and epochs solve elsewhere ([[Lock-Free Data Structures and Memory Ordering]]). CPython's version is QSBR, *quiescent-state-based reclamation*, modeled on FreeBSD's "Global Unbounded Sequences". A thread is *quiescent* when it holds no pointers into shared structures that might be reclaimed; memory retired at time $g$ may be freed once every thread has passed a quiescent point after $g$ ([QSBR internals](https://chromium.googlesource.com/external/github.com/python/cpython/+/a728080492e6cdcffebbfe11e520a1cf6e7aaee1/InternalDocs/qsbr.md)):

$$
\text{free}(x) \text{ is safe } \iff \text{goal}(x) \le \text{rd\_seq} = \min_{t \in \text{attached threads}} \text{seq}_t
$$

*In words: tag the retired block with the write counter's new value; free it only once the slowest running thread has reported a quiescent state at least that recent.*

## ***How We Got Here***
---
*Attempts to drop the GIL go back almost thirty years; the one that stuck combined several known runtime techniques and accepted a slow, reversible rollout.*

```mermaid
timeline
    title Removing CPython's GIL
    1996 : Greg Stein's free-threading patch for Python 1.4
    2016 : Larry Hastings' Gilectomy (atomic RC and fine-grained locks)
    2018 : Biased reference counting paper (Choi, Shull, Torrellas, PACT)
    2021 : Sam Gross posts nogil fork based on 3.9
    2023 : PEP 703 accepted in October with three phases
    2024 : Python 3.13 ships experimental free-threaded build
    2025 : Python 3.14, PEP 779 makes it supported (Phase II)
    2026 : Python 3.15 adds abi3t stable ABI, macOS installs it by default
```

- **Gilectomy (2016).** Larry Hastings presented "Removing Python's GIL: The Gilectomy" at PyCon 2016 ([PyCon 2016 talk](https://pycon-archive.python.org/2016/schedule/presentation/2101)): atomic counts and fine-grained locks, an approach PEP 703 later beat on single-thread speed and scaling.
- **Earlier attempts.** Greg Stein's 1996 patch against Python 1.4, Adam Olsen's python-safethread, Trent Nelson's PyParallel and PyPy-STM all predate PEP 703; Jython and IronPython never had a GIL but cannot load CPython extensions ([PEP 703, Related Work](https://peps.python.org/pep-703/)).
- **nogil (2021).** Sam Gross, then at Meta, announced "Python multithreading without the GIL" on python-dev in October 2021 with a working fork ([python-dev thread](https://mail.python.org/archives/list/python-dev@python.org/thread/ABR2L6BENNA6UPSPKV474HCS4LWT26GY)). Its key move was to combine biased RC, immortalization, deferred RC and mimalloc instead of making everything atomic.
- **PEP 703 and its conditions (2023).** The Steering Council announced its intent to accept on 28 July 2023, wanting the ability to "call off PEP 703 and find another solution if it looks to become problematic" ([SC notice](https://discuss.python.org/t/a-steering-council-notice-about-pep-703-making-the-global-interpreter-lock-optional-in-cpython/30474/1)). Formal acceptance on 24 October 2023 set three phases: experimental, supported-but-not-default, default; and required a single ABI for both builds before leaving the experimental phase ([acceptance](https://discuss.python.org/t/pep-703-making-the-global-interpreter-lock-optional-in-cpython-acceptance/37075/1)). LWN summarized it as a process that "will play out rather deliberately, slowly, over five years or more" ([LWN, Aug 2023](https://lwn.net/SubscriberLink/940780/3fa7d5411d265979/)).
- **3.13 (Oct 2024).** Phase I. Thomas Wouters later described it as having a "20-40% slowdown on single-threaded workloads" ([LWN, Jun 2026](https://lwn.net/Articles/1078367/)), largely because the specializing interpreter was disabled in that build.
- **3.14 (Oct 2025).** "The implementation described in PEP 703 has been finished", the specializing interpreter was enabled, and the single-thread penalty fell to "roughly 5-10%" ([What's New in 3.14](https://docs.python.org/3/whatsnew/3.14.html)). PEP 779 set the bar for supported status: at most 15% CPU overhead and 20% memory overhead, measured at the time as about 10% (3% on macOS) and 15 to 20% ([PEP 779](https://peps.python.org/pep-0779/)).
- **3.15 (Oct 2026).** The stable ABI requirement was met with `abi3t` ([PEP 803 in What's New](https://docs.python.org/3.15/whatsnew/3.15.html)).

## ***How It Works***
---
*Each GIL guarantee is replaced by a targeted mechanism: split refcounts, skipped refcounts, delayed frees, optimistic reads, per-object locks and brief stop-the-world pauses.*

```mermaid
flowchart LR
    subgraph RC[Reference counting]
        B[Biased RC<br/>owner: non-atomic]
        I[Immortal<br/>no counting]
        D[Deferred RC<br/>stack refs skipped]
    end
    subgraph MEM[Memory]
        M[mimalloc<br/>type-stable heaps]
        Q[QSBR<br/>delayed free]
    end
    subgraph SYNC[Synchronization]
        L[Per-object PyMutex<br/>critical sections]
        O[Optimistic lock-free reads<br/>list/dict]
        S[Stop-the-world GC]
    end
    O --> Q
    O --> M
    D --> S
    B --> S
```

### The Object Header

*Every object grows a thread id, a split refcount, a one-byte mutex and GC bits, which is why small non-GC objects double in size.*

| Field (free-threaded `PyObject`) | Size | Purpose |
|---|---|---|
| `ob_tid` | pointer | Owning thread id; `0` means no owner |
| padding / flags | small | Alignment and internal flags |
| `ob_mutex` | 1 byte | Per-object `PyMutex`, reserved for critical sections |
| `ob_gc_bits` | 1 byte | GC flags (replacing the default build's `_gc_prev`/`_gc_next` links for flags) |
| `ob_ref_local` | 32 bits | Owner's count, updated non-atomically; top two bits mark immortal or deferred |
| `ob_ref_shared` | `Py_ssize_t` | Other threads' count, atomic, shifted left by 2; low two bits are a state |
| `ob_type` | pointer | As in the default build |

On AMD64 this makes `None` 32 bytes instead of 16; GC-tracked objects like lists and dicts are the same size in both builds because the default build's GC links are dropped ([HOWTO](https://docs.python.org/3.15/howto/free-threading-python.html); [PEP 703](https://peps.python.org/pep-703/)).

### Biased Reference Counting

*The thread that created an object updates its local count with plain loads and stores; everyone else uses an atomic add on a second counter, and the two are merged when the local one hits zero.*

```c
// Simplified from PEP 703's description; illustrative, not CPython source.
static inline void Py_INCREF(PyObject *op) {
    uint32_t local = op->ob_ref_local;
    if (local & IMMORTAL_BIT) return;                 // immortal: do nothing
    if (op->ob_tid == my_thread_id()) {
        op->ob_ref_local = local + 1;                 // owner: non-atomic
    } else {
        atomic_add(&op->ob_ref_shared, 1 << 2);       // others: atomic, count lives above the 2 state bits
    }
}

static inline void Py_DECREF(PyObject *op) {
    if (op->ob_ref_local & IMMORTAL_BIT) return;
    if (op->ob_tid == my_thread_id()) {
        if (--op->ob_ref_local == 0)
            _Py_MergeZeroRefcount(op);                // if shared count is also 0 in default state: free fast
    } else {
        _Py_DecRefShared(op);                         // may go negative: queue a merge for the owner
    }
}
```

The shared field's low two bits are a small state machine that only moves forward, changed by compare-and-swap ([PEP 703](https://peps.python.org/pep-703/)):

```mermaid
stateDiagram-v2
    [*] --> Default: object created (owner set)
    Default --> Weakrefs: first weakref, or a non-owner does a lock-free read
    Default --> Queued: shared count goes negative
    Weakrefs --> Queued: shared count goes negative
    Queued --> Merged: owner merges (or acting thread, if owner exited)
    Default --> Merged
    Weakrefs --> Merged
    Merged --> [*]: shared count reaches 0, freed
    note right of Default: only state that allows the fast free path
    note right of Merged: ob_tid = 0, only the atomic count is used
```

Why the count can go negative: thread B may `DECREF` an object it received from owner A before A's matching `INCREF` is visible in the shared field. A negative shared count means "the true count might be zero", so B pushes the object onto A's merge queue and signals A through the *eval breaker*, the flag the interpreter loop checks periodically. A then adds the two counts and frees the object if the sum is zero.

### Immortal Objects

*Some objects are never freed, so their counts need not be maintained at all; this removes the worst contention points.*

Setting `ob_ref_local` to `UINT32_MAX` marks an object immortal and makes `INCREF`/`DECREF` no-ops. PEP 703 listed interned strings, small integers, static types, `True`, `False` and `None` ([PEP 703](https://peps.python.org/pep-703/)); this parallels [PEP 683](https://peps.python.org/pep-0683/) in the default build but with a different bit layout. As of 3.14 the free-threaded build also immortalizes code constants (numeric, string and constant-tuple literals) and strings interned with `sys.intern()`, which therefore live until shutdown ([HOWTO](https://docs.python.org/3.15/howto/free-threading-python.html)).

### Deferred and Per-Thread Reference Counting

*Objects that many threads use but that are not immortal, such as top-level functions, code objects, modules and methods, skip refcounting for evaluation-stack references; the true count is only computed when all threads are paused.*

The interpreter does not `INCREF` on pushing such an object onto the evaluation stack or `DECREF` on popping it. Their true count is

$$
rc(o) = \text{ob\_ref\_local}(o) + \text{ob\_ref\_shared}(o) + \big|\{\text{stack slots in all threads pointing to } o\}\big|
$$

*In words: what is stored plus the references the interpreter deliberately did not count.* The last term can be computed safely only while all threads are stopped, so deferred objects are freed only by the cyclic garbage collector, which is why their types must be GC-tracked ([PEP 703](https://peps.python.org/pep-703/)). This is Deutsch and Bobrow's 1976 deferral idea from [[Reference Counting and Reuse]] applied per object, and the collector's stack scan is the same root scan [[Safepoints and Stack Maps]] describes for tracing collectors.

Heap type objects get a third scheme: each thread keeps a local array of counts indexed by a per-type number, updated on allocation and deallocation of instances and summed by the GC. The HOWTO lists heap types, code objects and module `__dict__`s as using per-thread counting, and `threading.local` objects as using deferred counting, so they may be freed at the next GC rather than immediately ([HOWTO](https://docs.python.org/3.15/howto/free-threading-python.html)).

### mimalloc and Optimistic Lock-Free Reads

*Lists and dicts are read without taking their lock: load the item, try to increment its count only if it is non-zero, then confirm nothing moved. This only works because the allocator keeps memory "type-stable".*

`list[i]`, `dict[key]`, their iterators and `list.__contains__` use a fast path ([PEP 703](https://peps.python.org/pep-703/)):

```c
// Illustrative pseudocode of the optimistic read path.
PyObject *list_get_item_fast(PyListObject *self, Py_ssize_t i) {
    PyObject **items = atomic_load(&self->ob_item);   // backing array
    if (i >= atomic_load(&self->allocated)) goto slow;
    PyObject *item = atomic_load(&items[i]);
    if (item == NULL || !_Py_TryIncref(item))         // fails if count already 0 (object dying)
        goto slow;
    if (item != atomic_load(&self->ob_item[i])) {     // slot or array changed under us?
        Py_DECREF(item);
        goto slow;
    }
    return item;
slow:
    return list_get_item_locked(self, i);             // take the per-object lock
}
```

Two dangers remain. First, `item` may be freed between the load and `_Py_TryIncref`, so the refcount field must still be readable memory with the refcount at the same offset. CPython replaces pymalloc with mimalloc and splits objects into separate heaps (non-GC objects, GC objects with managed dicts, other GC objects); a mimalloc *page* holds blocks of one size, and an empty page is not reused for another size class until no reader can be looking ([PEP 703](https://peps.python.org/pep-703/); [QSBR internals](https://chromium.googlesource.com/external/github.com/python/cpython/+/a728080492e6cdcffebbfe11e520a1cf6e7aaee1/InternalDocs/qsbr.md)). Second, the backing array `items` may be freed by a concurrent resize, which QSBR handles. Reader-writer locks were rejected because "readers still write shared state" and scale poorly ([PEP 703](https://peps.python.org/pep-703/)). See [[Memory Allocators]] for mimalloc's design.

### QSBR: When Old Memory Can Be Freed

*Retired list arrays, dict key tables and mimalloc pages wait on a deferred-free list until every running thread has passed a quiescent point.*

```mermaid
sequenceDiagram
    participant W as Writer thread
    participant G as Interpreter (wr_seq, rd_seq)
    participant R as Reader thread
    R->>R: load list->ob_item (old array A)
    W->>W: append triggers resize, publish new array B
    W->>G: advance wr_seq to 5, retire A with goal 5
    R->>R: still reading A, safe because A not freed
    R->>G: eval breaker, quiescent, my seq = 5
    W->>G: poll, rd_seq = min over attached threads = 5
    G-->>W: goal 5 <= rd_seq 5, free A
```

Details from the internals doc ([QSBR internals](https://chromium.googlesource.com/external/github.com/python/cpython/+/a728080492e6cdcffebbfe11e520a1cf6e7aaee1/InternalDocs/qsbr.md)):

- `wr_seq` is per interpreter, starts at 1 and advances by 2. Detached threads (blocked in I/O or C code) are left out of the minimum, so they never stall reclamation.
- To avoid contention on `wr_seq`, a thread may tag an item with the *next* value instead of advancing; it advances once deferred memory exceeds 1 MiB or 127 items (for mimalloc pages, 4096 × 20 bytes).
- Only *shared* dicts and lists use it; storage a single thread owns is freed immediately on resize.
- Computing `rd_seq` scans every thread state, which may become a bottleneck past roughly a thousand threads.

The user-visible effect: memory can stay allocated until the next poll or `gc.collect()` ([HOWTO](https://docs.python.org/3.15/howto/free-threading-python.html)).

### Per-Object Locks and Critical Sections

*Mutations of lists, dicts and sets take a one-byte per-object mutex. To avoid deadlocks, a thread holding such locks releases them whenever it would block, exactly where the GIL would have been released.*

`PyMutex` is one byte, initialized to zero, and detaches the thread state while waiting ([C API: synchronization](https://docs.python.org/3.15/c-api/synchronization.html)). Holding two object locks while calling arbitrary code (a `__del__`, a `__hash__`) invites deadlock, so CPython wraps them in *critical sections*:

```c
Py_BEGIN_CRITICAL_SECTION(self);           // lock self->ob_mutex
Py_SETREF(self->field, Py_XNewRef(value)); // may run a finalizer that blocks...
Py_END_CRITICAL_SECTION();                 // ...in which case the lock was suspended and re-taken
```

- If code inside a critical section blocks (for example, calls `PyEval_SaveThread()`), the runtime suspends the section and releases its lock, then reacquires it on resume. So critical sections "do not provide exclusive access such as provided by traditional locks like `PyMutex`" ([C API](https://docs.python.org/3.15/c-api/synchronization.html)).
- Only the innermost section is guaranteed to hold its lock. To lock two objects, `Py_BEGIN_CRITICAL_SECTION2(a, b)` takes both in address order; there is no way to lock three.
- In the default build the macros expand to `{` and `}`, so the same C source compiles both ways.

This is a deliberate imitation of GIL semantics with finer granularity: correctness arguments that held under the GIL ("nothing changes unless I block or call out") mostly carry over per object. Compare [[Locks and Synchronization]].

### A Stop-the-World Collector

*The cyclic GC pauses every thread twice per collection, uses a single generation, and is where deferred counts are reconciled and biased-RC merges are finished.*

Threads are `ATTACHED` (running Python), `DETACHED` (blocked) or `GC` (paused). The collector moves detached threads to `GC` with compare-and-swap and asks attached ones to stop via the eval breaker, a cooperative poll much like a JVM safepoint. During the pause it adds stack references to `gc_refs` (for deferred RC) and processes queued merges. Finalizers and deallocation run after threads resume, to avoid new deadlocks. Generations were dropped because young-generation collections would pause all threads too often and per-generation lists are hard to maintain without the GIL ([PEP 703](https://peps.python.org/pep-703/)). See [[Garbage Collection]] and [[Safepoints and Stack Maps]].

### The Specializer and the JIT Without a GIL

*CPython's specializing interpreter rewrites bytecode in place, which is a data race if two threads run the same function. The shipped solution gives each thread its own copy of the bytecode to specialize.*

PEP 659's specializer ([[Quickening and Interpreter Specialization]]) replaces generic instructions like `BINARY_OP` with specialized ones like `BINARY_OP_ADD_INT` and writes [[Inline Caches and Code Patching|inline caches]] next to them. PEP 703 proposed specializing each instruction only once under a mutex ([PEP 703](https://peps.python.org/pep-703/)). The design that shipped is *thread-local bytecode* (TLBC):

- With `-X tlbc=1`, a new thread starts from unspecialized bytecode and specializes independently; CPython's tests check that the main thread's copy holds `BINARY_OP_ADD_INT` while another thread's copy of the same function holds `BINARY_OP_ADD_UNICODE`, and that copies are reused by later threads ([test_thread_local_bytecode.py](https://chromium.googlesource.com/external/github.com/python/cpython/+/6b9a6c6ec3bbc9795df67b87340e2ea58f42b3d4/Lib/test/test_thread_local_bytecode.py)).
- With `-X tlbc=0`, all threads share one copy and no specialization happens at all.
- Inline counters use relaxed atomics, so some counter updates may be lost without affecting correctness ([PEP 703](https://peps.python.org/pep-703/)).

The 3.14 release enabled specialization in free-threaded mode family by family behind an `ENABLE_SPECIALIZATION_FT` gate ([What's New in 3.14](https://docs.python.org/3/whatsnew/3.14.html)). In January 2026 Sam Gross removed that gate because "the specializing interpreter now works with free threading", so specialization is unconditional in the 3.15 free-threaded build ([commit 6ea3f8c](https://chromium.googlesource.com/external/github.com/python/cpython/+/6ea3f8cd7ff4ff9769ae276dabc0753e09dca998%5E%21)).

The [[Copy-and-Patch Compilation|copy-and-patch]] JIT ([[JIT Compilation]]) is a different story: free-threaded builds were never supported. PEP 836 said the JIT "must be made free-threading safe as soon as possible", expected a naive fix to cost 1 to 2% geomean, and set a target of at least 20% speedup for JIT plus free threading over the free-threaded interpreter, rejecting "optimizations that rely solely on the GIL build" ([PEP 836](https://peps.python.org/pep-0836/)). The PEP was withdrawn on 19 October 2026 before any of that happened.

### What Changes for C Extensions

*Extensions must declare that they work without the GIL, stop relying on borrowed references into mutable containers, and protect their own caches and globals.*

- **Declare support.** Add a `Py_mod_gil` slot set to `Py_MOD_GIL_NOT_USED`. Importing an extension that does not declare it prints a warning and re-enables the GIL for the whole process; `PYTHON_GIL=0` or `-X gil=0` forces it off for testing ([extensions HOWTO](https://docs.python.org/3.15/howto/free-threading-extensions.html)).
- **Replace borrowed references.** `PyList_GetItem` returns a pointer another thread may free before the caller uses it. Use strong-reference variants:

| Borrowed (unsafe on shared mutable containers) | Strong reference |
|---|---|
| `PyList_GetItem`, `PyList_GET_ITEM` | `PyList_GetItemRef` |
| `PyDict_GetItem`, `PyDict_GetItemWithError` | `PyDict_GetItemRef` |
| `PyDict_SetDefault` | `PyDict_SetDefaultRef` |
| `PyWeakref_GetObject` | `PyWeakref_GetRef` |
| `PyImport_AddModule` | `PyImport_AddModuleRef` |
| `PyDict_Next` | wrap the loop in `Py_BEGIN_CRITICAL_SECTION(dict)` |

- **Allocate objects only in the object domain** (`PyObject_Malloc`), because mimalloc's per-kind heaps and QSBR depend on it.
- **Protect internal state.** Caches and C globals the GIL used to guard need a lock or thread-local storage; use a separate `PyMutex` field rather than locking `ob_mutex` directly.
- **ABI.** Wheels for the free-threaded build carry a `t` tag (`cp314t`, `cp315t`). From 3.15, an extension can target `abi3t` by switching to PEP 697 opaque instance data and the new `PyModExport_*` hook (PEPs 793 and 820) ([What's New in 3.15](https://docs.python.org/3.15/whatsnew/3.15.html)).

## ***Where It Is Now***
---
*As of late November 2026, free-threaded CPython is a supported, optional build with a stable ABI and broad package support; it is not the default, and the JIT is on its way out of CPython rather than becoming free-threading aware.*

| Area | State (Nov 2026) | Source |
|---|---|---|
| **Status** | Phase II since 3.14: supported, not default. 3.15 released 9 Oct 2026 | [PEP 779](https://peps.python.org/pep-0779/), [What's New 3.15](https://docs.python.org/3.15/whatsnew/3.15.html) |
| **Single-thread cost** | About 1% (macOS aarch64) to 8% (x86-64 Linux) on pyperformance | [HOWTO](https://docs.python.org/3.15/howto/free-threading-python.html) |
| **Memory** | 15 to 20% higher at PEP 779 time; immortal interned strings, 32-byte non-GC headers, delayed frees | [PEP 779](https://peps.python.org/pep-0779/), [HOWTO](https://docs.python.org/3.15/howto/free-threading-python.html) |
| **ABI** | `abi3t` stable ABI in 3.15; supported by meson-python, scikit-build-core and Maturin | [What's New 3.15](https://docs.python.org/3.15/whatsnew/3.15.html) |
| **Distribution** | Official macOS binaries install free-threading support by default from 3.15 | [What's New 3.15](https://docs.python.org/3.15/whatsnew/3.15.html) |
| **Packages** | More than half of the top 360 binary wheels on PyPI support it (May 2026) | [LWN, Jun 2026](https://lwn.net/Articles/1078367/) |
| **Specializer** | Unconditionally enabled, per-thread bytecode copies | [commit 6ea3f8c](https://chromium.googlesource.com/external/github.com/python/cpython/+/6ea3f8cd7ff4ff9769ae276dabc0753e09dca998%5E%21) |
| **JIT** | Never free-threading safe; PEP 836 withdrawn 19 Oct 2026; JIT likely removed early in the 3.16 cycle | [PEP 836](https://peps.python.org/pep-0836/), [LWN, Oct 2026](https://lwn.net/Articles/1102102/) |
| **Phase III** | No PEP yet. Wouters' personal guess: default after 3.16 (Oct 2027) and before 3.20 (Oct 2031) | [LWN, Jun 2026](https://lwn.net/Articles/1078367/) |

Scaling work has moved into libraries. A July 2026 Quansight effort on NumPy's multithreaded scaling reported no degradation past 18 threads and roughly 4× the throughput of a multiprocessing version on 32 cores ([discuss.python.org, Jul 2026](https://discuss.python.org/t/improving-multithreaded-scaling-in-numpy/108331)). Independent measurements on 3.14.2 found about 4× speedups on six cores for parallel numeric and low-contention object workloads, but 13 to 43% slowdowns for purely sequential code and up to 12× slowdowns when threads mutate the same shared objects ([Montoya Salazar, 2026](https://arxiv.org/html/2603.04782)).

## ***Trade-offs & Open Problems***
---
*Free threading trades a few percent of single-thread speed and noticeably more memory for real parallelism, and it moves correctness responsibility onto extension authors and application code.*

- **Single-thread tax.** Every `INCREF` now checks immortality and ownership, and container mutations take a lock. PEP 703 attributed most of the overhead to biased RC, then per-object locking ([PEP 703](https://peps.python.org/pep-703/)). The cost has fallen from 20 to 40% (3.13) to single digits, but it is not zero on x86-64.
- **Memory.** Bigger headers, immortal interned strings, deferred frees via QSBR, merges deferred to GC and four mimalloc heaps all raise RSS. `MIMALLOC_PURGE_DELAY=0` returns memory sooner at some speed cost ([HOWTO](https://docs.python.org/3.15/howto/free-threading-python.html)). PEP 779 explicitly left the CPU-versus-memory trade-off for Phase III to community input.
- **Contention moves, it doesn't vanish.** Biased RC helps only when objects stay with one thread. Objects shared and mutated across threads fall back to atomics and locks; the 12× slowdown on a shared-mutation benchmark is the extreme case ([Montoya Salazar, 2026](https://arxiv.org/html/2603.04782)).
- **Delayed deallocation is observable.** Deferred-RC objects and `threading.local` values are freed at the next GC, not at refcount zero, which matters for code that relies on prompt finalization ([HOWTO](https://docs.python.org/3.15/howto/free-threading-python.html)).
- **Weaker guarantees than people assumed.** Sharing one iterator across threads can drop or duplicate elements, and reading another thread's `frame.f_locals` may crash ([HOWTO](https://docs.python.org/3.15/howto/free-threading-python.html)). Critical sections can be silently suspended, so C code cannot assume state is unchanged across a blocking call.
- **Ecosystem split.** Until Phase III, maintainers ship and test two builds; one undeclared extension silently re-enables the GIL for the process.
- **The JIT question.** Specialization survived the transition by duplicating bytecode per thread. A JIT has to share or duplicate machine code, inline caches and deoptimization metadata safely, and CPython's own attempt ended before solving it. Whether a future CPython JIT is designed free-threaded from the start is open.
- **QSBR scalability.** The `rd_seq` scan is linear in threads; the internals doc suggests trees or incremental scanning as future work ([QSBR internals](https://chromium.googlesource.com/external/github.com/python/cpython/+/a728080492e6cdcffebbfe11e520a1cf6e7aaee1/InternalDocs/qsbr.md)).

## ***Resources***
---
*Start with PEP 703 for the design and the HOWTO for current behaviour; the QSBR internals doc and the C API page cover the two least obvious mechanisms.*

**Design documents**
- [PEP 703: Making the Global Interpreter Lock Optional in CPython](https://peps.python.org/pep-703/): Sam Gross. The full design: biased, deferred and immortal RC, mimalloc, optimistic reads, critical sections, GC.
- [PEP 779: Criteria for supported status](https://peps.python.org/pep-0779/): the Phase II bar and measured overheads.
- [PEP 836: JIT Go Brrr](https://peps.python.org/pep-0836/) (withdrawn): what a free-threading-safe JIT was supposed to deliver.
- [QSBR internals doc](https://chromium.googlesource.com/external/github.com/python/cpython/+/a728080492e6cdcffebbfe11e520a1cf6e7aaee1/InternalDocs/qsbr.md): CPython's reclamation scheme in detail.

**Official documentation**
- [Python support for free threading (HOWTO)](https://docs.python.org/3.15/howto/free-threading-python.html).
- [C API extension support for free threading](https://docs.python.org/3.15/howto/free-threading-extensions.html).
- [C API: synchronization primitives](https://docs.python.org/3.15/c-api/synchronization.html): `PyMutex` and critical sections.
- [What's New in Python 3.14](https://docs.python.org/3/whatsnew/3.14.html) and [3.15](https://docs.python.org/3.15/whatsnew/3.15.html).

**Papers and history**
- Choi, Shull and Torrellas, *Biased Reference Counting*, PACT 2018 ([dissertation version](https://core.ac.uk/download/186334775.pdf)).
- [Python multithreading without the GIL](https://mail.python.org/archives/list/python-dev@python.org/thread/ABR2L6BENNA6UPSPKV474HCS4LWT26GY): Sam Gross, python-dev, October 2021.
- Steering Council [notice](https://discuss.python.org/t/a-steering-council-notice-about-pep-703-making-the-global-interpreter-lock-optional-in-cpython/30474/1) (July 2023) and [acceptance](https://discuss.python.org/t/pep-703-making-the-global-interpreter-lock-optional-in-cpython-acceptance/37075/1) (October 2023).

**Reporting and measurement**
- LWN: [CPython without a global interpreter lock](https://lwn.net/SubscriberLink/940780/3fa7d5411d265979/) (Aug 2023), [Wouters' PyCon US 2026 talk](https://lwn.net/Articles/1078367/) (Jun 2026), [Python's experimental JIT to be removed](https://lwn.net/Articles/1102102/) (Oct 2026).
- [Improving multithreaded scaling in NumPy](https://discuss.python.org/t/improving-multithreaded-scaling-in-numpy/108331), Jul 2026.
- [Unlocking Python's Cores](https://arxiv.org/html/2603.04782): hardware and energy measurements of the no-GIL build, 2026.

## ***Related Notes***
---
*The runtime techniques this build combines, and the kernel and memory-model ideas they borrow.*

- [[Reference Counting and Reuse]] — Biased, deferred and immortal RC in the general RC family; Deutsch-Bobrow deferral.
- [[Garbage Collection]] — The stop-the-world, single-generation cyclic collector that reconciles deferred counts.
- [[Safepoints and Stack Maps]] — The eval breaker as a cooperative safepoint; scanning stacks for deferred references.
- [[Inline Caches and Code Patching]] — Why in-place bytecode rewriting is a race, and thread-local bytecode as the fix.
- [[Quickening and Interpreter Specialization]] — PEP 659's specializing interpreter that TLBC makes thread-safe.
- [[JIT Compilation]] — CPython's copy-and-patch JIT, which never supported this build.
- [[Tiering Policies and Warm-up]] — With per-thread bytecode, each new thread warms up its own specialized copy.
- [[Concurrency Memory Models]] — Atomics, relaxed counters and happens-before in the refcount and read paths.
- [[Memory Models and Pointer Provenance]] — What a racing read of a freed pointer means at the language level.
- [[Green Threads and Virtual Threads]] — The other road to concurrency, which shares a core instead of using many.
- [[Read-Copy-Update (RCU)]] — The kernel's grace-period reclamation, the model for QSBR.
- [[Lock-Free Data Structures and Memory Ordering]] — Hazard pointers and epochs, the alternatives to QSBR.
- [[Locks and Synchronization]] — Mutexes, lock ordering and deadlock avoidance behind critical sections.
- [[Memory Allocators]] — mimalloc and why type-stable pages make lock-free reads safe.
