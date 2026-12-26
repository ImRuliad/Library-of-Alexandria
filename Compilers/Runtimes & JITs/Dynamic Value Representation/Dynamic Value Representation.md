---
tags:
  - compilers
  - runtimes
  - jit
  - value-representation
  - pointer-tagging
  - nan-boxing
  - unboxing
  - javascript
  - v8
  - javascriptcore
  - spidermonkey
  - luajit
  - ruby
  - ocaml
  - cpython
  - webassembly
status: complete
sources:
  - https://compilers.iecc.com/comparch/article/93-04-116
  - https://wingolog.org/archives/2011/05/18/value-representation-in-javascript-implementations
  - https://v8.dev/blog/pointer-compression
  - https://chromium.googlesource.com/v8/v8.git/+/main/docs/objects/fields-and-elements.md
  - https://v8.dev/blog/maglev
  - https://v8.dev/blog/mutable-heap-number
  - https://opensource.apple.com/source/JavaScriptCore/JavaScriptCore-7611.2.7.0.4/runtime/JSCJSValue.h.auto.html
  - https://bugs.webkit.org/show_bug.cgi?id=202002
  - https://webkit.org/?p=10308
  - https://searchfox.org/firefox-main/source/js/public/Value.h
  - https://www.freelists.org/post/luajit/Few-questions-about-LuaJIT-internals-on-64-bit,1
  - https://redmine.ruby-lang.org/issues/6763
  - https://git.ruby-lang.org/ruby.git/plain/include/ruby/internal/special_consts.h?h=v4.0.3
  - https://docs.ruby-lang.org/capi/en/master/d3/d26/internal_2numeric_8h_source.html
  - https://dev.realworldocaml.org/runtime-memory-layout.html
  - https://blog.janestreet.com/what-is-gained-and-lost-with-63-bit-integers/
  - https://arxiv.org/html/2411.16544v3
  - https://arxiv.org/pdf/2606.05466
  - https://www.github.com/python/cpython/issues/117139
  - https://discuss.python.org/t/using-tagged-pointers-to-support-efficient-integer-operations/87950
  - https://tanishiking.github.io/posts/wasm-gc
  - https://v8.dev/blog/wasm-gc-porting
  - https://groups.google.com/g/sbcl-devel/c/f98Yg4UpK8Q/m/qa1yCFytAwAJ
created: 2026-12-12
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Where the Type Can Live|Where the Type Can Live]]
    - [[#Why Low Bits Are Free|Why Low Bits Are Free]]
    - [[#Why NaNs Are Free|Why NaNs Are Free]]
    - [[#What Every Scheme Must Answer|What Every Scheme Must Answer]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#V8 - Smis, HeapNumbers and Pointer Compression|V8 - Smis, HeapNumbers and Pointer Compression]]
    - [[#JavaScriptCore - Offset NaN-Boxing|JavaScriptCore - Offset NaN-Boxing]]
    - [[#SpiderMonkey - Punboxing|SpiderMonkey - Punboxing]]
    - [[#LuaJIT - NaN-Tagging and GC64|LuaJIT - NaN-Tagging and GC64]]
    - [[#CRuby - Fixnums, Flonums and Special Constants|CRuby - Fixnums, Flonums and Special Constants]]
    - [[#OCaml - 2n+1 and Boxed Floats|OCaml - 2n+1 and Boxed Floats]]
    - [[#Float Self-Tagging|Float Self-Tagging]]
    - [[#How JITs Get Past the Tag|How JITs Get Past the Tag]]
    - [[#Side by Side|Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*A dynamically typed runtime has to tell an integer from a float from a pointer by looking at one 64-bit word. Every engine picks a bit layout for that word, and the choice decides which values cost an allocation, how fast a type check is, and how much work the JIT has to do to get rid of it.*

- **Two big families.** *Pointer tagging* steals the low bits that aligned pointers leave as zero, so small integers live inline and floats are usually boxed on the heap (V8, CRuby, OCaml). *NaN-boxing* makes every value a valid 64-bit double and hides pointers and other types in the unused NaN bit patterns, so floats are free and pointers cost a mask (JavaScriptCore, SpiderMonkey, LuaJIT).
- **Each family pays somewhere.** Low-bit tagging makes integer and pointer checks a single bit test but allocates a heap box for most floats. NaN-boxing stores floats unboxed but needs 64-bit words even where pointers are 32 bits, and its tag checks are wider constants.
- **Hybrids fill the gaps.** CRuby's *flonums* and the OOPSLA 2025 *float self-tagging* scheme store "most" floats inline inside a low-bit tagging scheme by rotating exponent bits into the tag position, falling back to the heap for the rare ones.
- **V8 compresses instead.** Pointer compression (2020) shrank every tagged value to 32 bits inside a 4 GB heap cage; Smis became 31-bit, and the heap shrank by up to 43% ([v8.dev](https://v8.dev/blog/pointer-compression)).
- **JITs exist partly to erase tags.** Optimizing tiers profile which tags show up, check once, then keep values untagged in registers and raw fields, deoptimizing if the guess fails ([[Deoptimization and Speculation]]).
- **Late 2026:** the trade-off is still being measured, not settled: float self-tagging (OOPSLA 2025), a 2026 re-measurement of tag-check costs on modern AArch64 and x86-64 (Watt), V8's mutable heap numbers (2025), Wasm GC's 31-bit `i31ref`, and CPython's slow move toward tagged integers.

## ***The Problem***

---

*In `a + b` with no static types, the runtime doesn't know whether it is adding two integers, two floats, two strings or calling a user method. The answer has to be readable from the values themselves, cheaply, millions of times a second.*

Consider one JavaScript line:

```js
function f(a, b) { return a + b; }
```

Before it can do anything, the engine must learn the type of `a` and `b`. Three costs are in tension:

| Cost | What drives it | Who suffers |
|---|---|---|
| **Type check** | How many instructions it takes to read the type out of a value | Every operation in the interpreter and every unspecialized path |
| **Allocation** | Which values need a heap box rather than living inside the word | Numeric code: a float loop that boxes every result hammers the [[Garbage Collection\|GC]] |
| **Size** | How wide a value slot is | Memory, caches, and the GC's scanning time |

The simplest design, "everything is a pointer to an object whose header names its type", makes the check a memory load and every number an allocation. Watt's 2026 measurements put header-based type tests at roughly 10 to 30 times slower than tag-bit tests on current CPUs, and stored payloads at 2 to 5 times slower than immediate ones ([Watt, 2026](https://arxiv.org/pdf/2606.05466)). That gap is why every serious dynamic runtime puts at least some type information in the value word itself, and the [[Garbage Collection|GC]] needs it there too: a precise collector must tell an immediate integer from a pointer without guessing.

## ***Foundations***

---

*The design space is small and old: a value word can carry its type in its high bits, its low bits, the NaN space of a double, or not at all (a header). Gudeman's 1993 survey already names nearly every trick in use today.*

### Where the Type Can Live

*Gudeman's taxonomy, still the clearest map.*

David Gudeman's 1993 summary ([comp.compilers](https://compilers.iecc.com/comparch/article/93-04-116)) sorts representations into a few families:

- **Tagged words:** the type is in the machine word itself, at the high end, the low end, or both.
- **Partitioning by pattern:** the bit pattern's range decides the type; BIBOP ("big bag of pages") is the variant where the address's page decides.
- **NaN encoding:** "make everything a legal IEEE float, using the NaN bit patterns to encode all other types of data".
- **Object pointers:** plain pointers to self-describing heap blocks with a header.
- **Descriptors:** two words, one for the type and one for the value.
- **Segregated type codes:** types kept apart from values, for example in a frame's metadata or an aggregate's header.

Modern engines mix these: a tagged word for the common cases, a header for everything that lives on the heap ([[Runtime Type Metadata and Reflection]] covers what that header points at).

### Why Low Bits Are Free

*If every heap object is 8-byte aligned, every pointer to one ends in three zero bits. Those bits can carry a tag at no space cost.*

With 8-byte alignment, a pointer `p` always satisfies `p mod 8 = 0`. A runtime can therefore say:

- low bit `1` means "the other 63 bits are an integer", and
- low bit `0` means "this is a pointer"

or the reverse. Integer `n` is stored as $2n+1$ (OCaml, CRuby) or as $2n$ (V8's Smis), and pointers either stay as-is or carry a `1` that the load instruction's offset cancels out. The cost is a lost bit of integer range (63-bit or 31-bit integers) and a little tag arithmetic:

$$\text{enc}(a) + \text{enc}(b) - 1 = (2a+1) + (2b+1) - 1 = 2(a+b)+1 = \text{enc}(a+b)$$

*In words: with the $2n+1$ scheme, adding two tagged integers needs one extra subtraction to keep the tag right. Multiplication and division need shifts as well.*

### Why NaNs Are Free

*An IEEE 754 double has about $2^{53}$ NaN bit patterns but hardware only produces one or two of them. Everything else is spare room for 48-bit pointers and 32-bit integers.*

A double is NaN when its 11 exponent bits are all ones and its 52-bit fraction is non-zero. That is roughly $2 \times 2^{52} = 2^{53}$ patterns, and as LuaJIT's source puts it, "the FPU only generates one type of NaN" (quoted via a vendored copy of `lj_obj.h`; see [[#Resources|Resources]]). x86-64 and AArch64 user-space pointers fit in 47 or 48 bits, so a pointer can sit in the fraction field of a NaN with a few bits left over for a type tag. Two conditions make this safe:

1. **NaNs must be canonicalized.** If a computation produces some other NaN pattern, the runtime must rewrite it to the one canonical NaN before storing it, or it would be read back as a pointer. JavaScript makes this legal because, as the ECMAScript spec says and JSC's engineers cite, "all NaN values are indistinguishable from each other" ([WebKit bug 202002](https://bugs.webkit.org/show_bug.cgi?id=202002)).
2. **Pointers must fit.** The scheme assumes the top 16 or 17 bits of every pointer are zero. LuaJIT's maintainers note that if a system exposes more address bits, "assertions may fail" and "NaN packing becomes harder" ([Cawley, 2017](https://www.freelists.org/post/luajit/Few-questions-about-LuaJIT-internals-on-64-bit,1)). Hardware features that use high pointer bits (Arm TBI and MTE, Intel LAM, [[Pointer Authentication]]) compete for the same space ([[Hardware Memory Safety]]).

There are two orientations. **NaN-boxing proper** leaves doubles as raw bits and puts other types in NaN space. **NuN-boxing** adds a constant to every double so that pointers can have all-zero high bits and be used directly ([Melançon et al., OOPSLA 2025](https://arxiv.org/html/2411.16544v3)). JavaScriptCore does the second; SpiderMonkey and LuaJIT do the first. Wingo's 2011 survey records the Mozilla names: "nunbox" for the 32-bit layout and "punbox" ("packed") for the 64-bit one ([wingolog](https://wingolog.org/archives/2011/05/18/value-representation-in-javascript-implementations)).

### What Every Scheme Must Answer

*Any layout is a set of answers to the same five questions.*

| Question | Why it matters |
|---|---|
| How is "is this a pointer?" tested? | The GC asks this for every slot it scans |
| How is "is this an int32 / small int?" tested? | The interpreter's fast arithmetic path starts here |
| Which floats are stored inline? | Decides allocation rate in numeric code |
| How wide is a value? | 32-bit values halve memory but leave no room to NaN-box a double |
| How are `null`, `undefined`, booleans and holes encoded? | They need cheap truthiness tests and must never be mistaken for pointers |

## ***How We Got Here***

---

*Lisp machines put tags in hardware, then stock CPUs pushed tags into software, and 64-bit address spaces made NaN-boxing practical. The last decade has been about shrinking values (V8) and unboxing more floats (flonums, self-tagging).*

```mermaid
timeline
    title Dynamic value representation
    1993 : Gudeman surveys type representations, names NaN encoding
    2011 : Wingo's survey - JSC and SpiderMonkey NaN-box, V8 keeps Smis, LuaJIT credited with popularizing NaN-boxing
    2012 : CRuby flonums land for Ruby 2.0
    2014 : Jane Street measures what 63-bit ints cost OCaml
    2017 : LuaJIT GC64 mode gives every object a 47-bit pointer
    2020 : V8 pointer compression, 31-bit Smis, heap up to 43% smaller
    2020 : JSC speculation post: value profiling and OSR exit costs
    2023 : WasmGC toolchains for Dart, Java, Kotlin and OCaml; V8 Maglev splits tagged and untagged frame slots
    2024 : CPython tags evaluation-stack references for free-threading
    2025 : Float self-tagging at OOPSLA; V8 mutable heap numbers
    2026 : Watt re-measures tag checks vs headers vs NaN-boxing
```

| Year | Event | Source |
|---|---|---|
| Apr 1993 | Gudeman's summary of representations, including "NaN encoding" | [comp.compilers](https://compilers.iecc.com/comparch/article/93-04-116) |
| 2011 | Wingo: "Initially, all JavaScript implementations used tagged pointers"; JSC switched to NaN-boxing; V8 "still does it this way"; credits LuaJIT with popularizing NaN-boxing | [wingolog](https://wingolog.org/archives/2011/05/18/value-representation-in-javascript-implementations) |
| Jul to Oct 2012 | Koichi Sasada's flonum proposal: represent a small Float "in special bit pattern", about 2x on simple float code, merged for Ruby 2.0 | [Ruby #6763](https://redmine.ruby-lang.org/issues/6763) |
| Sep 2014 | Jane Street measures OCaml's tagged-int arithmetic at roughly 2x slower than untagged on Sandy Bridge | [Jane Street](https://blog.janestreet.com/what-is-gained-and-lost-with-63-bit-integers/) |
| Mar 2017 | Peter Cawley describes LuaJIT's three layouts, the newest (GC64) with 47-bit pointers and a 17-bit NaN/type tag | [LuaJIT list](https://www.freelists.org/post/luajit/Few-questions-about-LuaJIT-internals-on-64-bit,1) |
| Sep 2019 | JSC discusses canonicalizing NaNs to shrink the tag to 14 bits | [WebKit 202002](https://bugs.webkit.org/show_bug.cgi?id=202002) |
| Mar 2020 | V8 pointer compression: 32-bit tagged values, 31-bit Smis, heap "up to 43%" smaller | [v8.dev](https://v8.dev/blog/pointer-compression) |
| Jul 2020 | Pizlo's "Speculation in JavaScriptCore" | [webkit.org](https://webkit.org/?p=10308) |
| Sep 2024 | CPython tags evaluation-stack references (low bit marks a deferred reference) for PEP 703 | [cpython #117139](https://www.github.com/python/cpython/issues/117139) |
| Feb 2025 | V8 mutable heap numbers: ~2.5x on `async-fs`, ~1.6% on JetStream2 | [v8.dev](https://v8.dev/blog/mutable-heap-number) |
| Apr 2025 | Mark Shannon proposes tagged integers for CPython, starting on the evaluation stack | [discuss.python.org](https://discuss.python.org/t/using-tagged-pointers-to-support-efficient-integer-operations/87950) |
| 2025 | Float self-tagging (Melançon, Serrano, Feeley) at OOPSLA | [arXiv](https://arxiv.org/html/2411.16544v3) |
| 2026 | "Look Before You Leap: Checking In on Type Tag Checking" (Watt) | [arXiv 2606.05466](https://arxiv.org/pdf/2606.05466) |

## ***How It Works***

---

*Six real layouts, each a different answer to the same questions, followed by how optimizing JITs make most tag checks disappear.*

### V8 - Smis, HeapNumbers and Pointer Compression

*V8 tags pointers, not doubles. Small integers live inline; every other number is a `HeapNumber` on the heap, unless the JIT or the object's shape lets it be stored raw.*

**Tag bits** ([v8.dev, 2020](https://v8.dev/blog/pointer-compression)):

| Value | Low bits | Payload |
|---|---|---|
| Smi | `...0` | 31-bit signed integer (compressed builds and 32-bit); 32 bits in the upper half on uncompressed 64-bit |
| Strong heap pointer | `...01` | address |
| Weak heap pointer | `...11` | address |

**Pointer compression.** All objects live in one 4 GB "cage" whose base is 4 GB-aligned, and every tagged slot holds a 32-bit offset. Compressing is truncation; decompressing adds the base. To make Smis fit, they shrank to 31 bits in the low half. The final decompression is "Smi-corrupting": it adds the base unconditionally (7 bytes, 2 instructions on x64), and code that reads a Smi just ignores the upper 32 bits. A branchless masking version was about 7% slower than a branchy one, and the unconditional add beat both. Result: V8 heap "up to 43%" smaller and Chrome renderer memory up to 20% smaller, with the conclusion that V8 "uses as much memory as if we were running a 32-bit application, while having the performance of a 64-bit one" ([v8.dev](https://v8.dev/blog/pointer-compression)).

**Doubles.** A 64-bit double cannot fit in a 32-bit compressed slot, so a double in a generic slot is a pointer to an immutable `HeapNumber`, and each new float result allocates one. V8 recovers some of this with shape information ([V8 docs](https://chromium.googlesource.com/v8/v8.git/+/main/docs/objects/fields-and-elements.md)):

- **Field representations** widen one way: None → Smi → Double → Tagged, with HeapObject a separate branch that also widens to Tagged ([[Hidden Classes and Elements Kinds]]). A field marked *Double* points to a *mutable* `HeapNumber` that the object "exclusively owns", so a store overwrites it in place with no allocation.
- **Elements kinds** for arrays: `PACKED_SMI_ELEMENTS` → `PACKED_DOUBLE_ELEMENTS` (raw float64s in a `FixedDoubleArray`, with a NaN sentinel for holes) → `PACKED_ELEMENTS`. Transitions only go toward more general kinds.

```js
let a = [1, 2, 3];   // PACKED_SMI_ELEMENTS: three 31-bit Smis
a.push(4.5);         // PACKED_DOUBLE_ELEMENTS: now raw float64s, no boxes
a.push("x");         // PACKED_ELEMENTS: every slot tagged; 4.5 becomes a HeapNumber
```

*Behaviour as described in V8's field and elements documentation; the snippet is hand-written and untested.*

### JavaScriptCore - Offset NaN-Boxing

*JSC adds $2^{49}$ to every double so that pointers keep all-zero high bits and integers get a top tag of `0xfffe`. Checks become one AND against a constant.*

The 64-bit constants in `JSCJSValue.h` ([Apple open source](https://opensource.apple.com/source/JavaScriptCore/JavaScriptCore-7611.2.7.0.4/runtime/JSCJSValue.h.auto.html)):

```cpp
static constexpr size_t  DoubleEncodeOffsetBit = 49;          // DoubleEncodeOffset = 1 << 49
static constexpr int64_t NumberTag    = 0xfffe000000000000ll;
static constexpr int32_t OtherTag     = 0x2;
static constexpr int32_t BoolTag      = 0x4;
static constexpr int32_t UndefinedTag = 0x8;
static constexpr int32_t ValueFalse   = OtherTag | BoolTag | false;  // 0x06
static constexpr int32_t ValueTrue    = OtherTag | BoolTag | true;   // 0x07
static constexpr int32_t ValueUndefined = OtherTag | UndefinedTag;   // 0x0a
static constexpr int32_t ValueNull    = OtherTag;                     // 0x02
static constexpr int64_t NotCellMask  = NumberTag | OtherTag;
```

Reading the layout off those constants (the hex values below are computed from them):

| Value | Encoding | Example |
|---|---|---|
| Cell pointer | top 16 bits `0x0000`, bit `0x2` clear | heap address as-is |
| Int32 | `NumberTag \| (uint32)i` | `5` → `0xfffe000000000005` |
| Double | raw bits $+\,2^{49}$ | `1.5` (`0x3ff8000000000000`) → `0x3ffa000000000000` |
| `null`, `undefined`, `false`, `true` | small constants with `OtherTag` set | `0x02`, `0x0a`, `0x06`, `0x07` |

Because NaNs are canonicalized ("purified") before boxing, the largest raw double is negative infinity (`0xfff0...`), which encodes to `0xfff2...`. So every encoded double has top bits strictly between `0x0000` and `0xfffe`, and the type tests are:

```mermaid
flowchart TD
    V["64-bit JSValue v"] --> N{"v & NumberTag == NumberTag?"}
    N -- yes --> I["Int32: low 32 bits"]
    N -- no --> D{"v & NumberTag != 0?"}
    D -- yes --> F["Double: v - 2^49, reinterpret"]
    D -- no --> C{"v & OtherTag == 0?"}
    C -- yes --> P["Cell pointer: use v directly"]
    C -- no --> O["null / undefined / true / false"]
```

`isCell(v)` is `(v & NotCellMask) == 0`, one AND and one compare, and a cell pointer needs no unmasking at all. A build option adds a heap-free 32-bit BigInt with `BigInt32Tag = 0x12` ([same header](https://opensource.apple.com/source/JavaScriptCore/JavaScriptCore-7611.2.7.0.4/runtime/JSCJSValue.h.auto.html)). The 2019 discussion of always purifying NaNs proposed squeezing the tag to 14 bits; it remained an open proposal in the bug ([WebKit 202002](https://bugs.webkit.org/show_bug.cgi?id=202002)).

### SpiderMonkey - Punboxing

*SpiderMonkey keeps doubles as raw bits and puts a 17-bit tag above a 47-bit payload. Any value at or below the canonical NaN pattern is a double.*

From `js/public/Value.h` ([Searchfox](https://searchfox.org/firefox-main/source/js/public/Value.h)): on 64-bit, `JSVAL_TAG_SHIFT` is 47 because "we only actually need 47 bits to store all possible object or string addresses". Each tag is `JSVAL_TAG_MAX_DOUBLE (0x1FFF0) | JSVAL_TYPE_*`, with types `DOUBLE 0x00, INT32 0x02, NULL 0x04, UNDEFINED 0x06, BOOLEAN 0x08, MAGIC 0x0a, PRIVATE_GCTHING 0x0b, OBJECT 0x0c, BIGINT 0x0d, STRING 0x0e, SYMBOL 0x0f`.

Shifting those tags left by 47 gives (computed):

| Type | Value bits |
|---|---|
| Double | any raw double up to `0xfff8000000000000` |
| Int32 | `0xfff9000000000000 \| (uint32)i` (so `5` → `0xfff9000000000005`) |
| Undefined | `0xfffb000000000000` |
| Object | `0xfffe000000000000 \| address` |
| String | `0xffff000000000000 \| address` |

Design notes from the header:

- "Numbers (Double and Int32) are the lowest tags, to simplify isNumber checks," and every non-double tag has its top bit set, so `isDouble` is one unsigned compare.
- **Spectre hardening:** to unbox an object pointer, the engine XORs with the *expected* tag instead of masking. If the value was really a string, the result is a wild, non-canonical address rather than a valid pointer of the wrong type ([[Spectre Mitigations in Compilers]]).
- **Magic values** carry a reason (`JS_ELEMENTS_HOLE`, `JS_UNINITIALIZED_LEXICAL`, `JS_OPTIMIZED_OUT`) so the engine can assert that only the expected sentinel reaches a given point.

### LuaJIT - NaN-Tagging and GC64

*LuaJIT made NaN-tagging famous. Its newer GC64 mode stores 47-bit pointers under a 17-bit NaN-and-type tag, replacing a design where GC objects had to live in the low 32-bit address space.*

LuaJIT's tags are small negative numbers counted down from all-ones (`LJ_TNIL = ~0u`, `LJ_TFALSE = ~1u`, ... `LJ_TTAB = ~11u`, `LJ_TNUMX = ~13u`), so "interpreted as a double these are special NaNs" sitting above `0xfff80000` in the high word. Peter Cawley (a LuaJIT maintainer) summarized the three layouts in 2017 ([LuaJIT list](https://www.freelists.org/post/luajit/Few-questions-about-LuaJIT-internals-on-64-bit,1)):

| Mode | GC object pointers | Layout |
|---|---|---|
| x86 | 32-bit | 32-bit pointer + 32-bit NaN/type tag |
| x64 (classic) | 32-bit for GC objects; light userdata up to 47 bits | GC objects must be allocated low in the address space |
| x64 GC64 | 47-bit | 47-bit pointer + 17-bit NaN/type tag |

Cawley's point about cost is the general lesson: the TValue layout is designed first and "the interpreter (assembly) and compiler (C) are built on top of it", so changing it "after the fact is somewhat difficult". GC64 took years for that reason. A Java-style compressed-pointer design was considered and rejected as similar effort for a smaller payoff.

### CRuby - Fixnums, Flonums and Special Constants

*CRuby is a low-bit tagging scheme that still unboxes most floats: it rotates three exponent bits into the tag position, so any double with a "reasonable" exponent fits in the word.*

The tag table in `special_consts.h` for 64-bit builds with flonums ([Ruby 4.0.3 source](https://git.ruby-lang.org/ruby.git/plain/include/ruby/internal/special_consts.h?h=v4.0.3)):

| Value | Bit pattern | Constant |
|---|---|---|
| `false` | `...0000 0000` | `RUBY_Qfalse = 0x00` |
| `nil` | `...0000 0100` | `RUBY_Qnil = 0x04` |
| `true` | `...0001 0100` | `RUBY_Qtrue = 0x14` |
| undefined (internal) | `...0010 0100` | `RUBY_Qundef = 0x24` |
| Fixnum | `...xxxx xxx1` | `RUBY_FIXNUM_FLAG = 0x01` ($2n+1$, 63-bit) |
| Flonum | `...xxxx xx10` | `RUBY_FLONUM_FLAG = 0x02` |
| Static symbol | `...xxxx 1100` | `RUBY_SYMBOL_FLAG = 0x0c` |
| Heap object | `...xxxx x000` (not one of the above) | pointer |

`false` and `nil` differ only in bit 2, so Ruby's truthiness test is one AND: the header's comment shows `RTEST(v)` as checking that `v` has some bit set other than `0x04`, i.e. `(v & ~Qnil) != 0`.

**Flonum encoding** ([`internal/numeric.h`](https://docs.ruby-lang.org/capi/en/master/d3/d26/internal_2numeric_8h_source.html)). A double qualifies if the top three bits of its exponent are `011` or `100`, meaning exponents within about $\pm 256$ of 1.0, i.e. magnitudes from $2^{-255} \approx 1.7 \times 10^{-77}$ up to about $2.3 \times 10^{77}$. The encoder rotates the 64-bit pattern left by 3 and forces the low bits to `10`:

```c
/* shape of rb_float_new_inline, paraphrased from internal/numeric.h */
bits = (v >> 60) & 7;                      /* top 3 exponent bits */
if (v != 0x3000000000000000 && (bits == 3 || bits == 4))
    return (ROTL(v, 3) & ~1) | 2;          /* flonum */
else if (v == 0)                           /* +0.0 */
    return 0x8000000000000002;
else
    return heap_float(d);                  /* everything else is boxed */
```

Why it works: in both allowed patterns the second and third exponent bits are equal and opposite to the first, so the rotation can throw two of them away and the decoder rebuilds them from bit 63. Worked values (computed with this algorithm, untested against a live Ruby):

| Float | Raw bits | Flonum |
|---|---|---|
| `1.5` | `0x3ff8000000000000` | `0xffc0000000000002` |
| `2.0` | `0x4000000000000000` | `0x0000000000000002` |
| `0.1` | `0x3fb999999999999a` | `0xfdccccccccccccd2` |
| `0.0` | `0x0000000000000000` | `0x8000000000000002` (special case) |
| `-0.0`, `1e100`, `1e-80` | out of range | heap `RFloat` |

The odd exclusion `0x3000000000000000` ($2^{-255}$) is there because its rotated form would be exactly `0x8000000000000002`, the code already used for `+0.0`. Sasada's proposal reported about a 2x speedup on simple float code ([Ruby #6763](https://redmine.ruby-lang.org/issues/6763)); the main compatibility cost was that C extensions could no longer assume every Float is a `struct RFloat`.

### OCaml - 2n+1 and Boxed Floats

*OCaml is statically typed but uses a uniform representation, so it faces the same question at runtime: the GC must tell ints from pointers.*

An `int` `x` is stored as `(x << 1) | 1`; everything else is a pointer to a block with a header word holding size, GC color and a tag byte ([Real World OCaml](https://dev.realworldocaml.org/runtime-memory-layout.html)). Floats are boxed, except inside float arrays and all-float records, which store raw doubles. The arithmetic fix-ups ([Jane Street, 2014](https://blog.janestreet.com/what-is-gained-and-lost-with-63-bit-integers/)):

| Source | Compiled as |
|---|---|
| `x + y` | `x + y - 1` (one fix-up even for chains) |
| `x * y` | `(x >> 1) * (y - 1) + 1` |
| `x / y` | `(((x >> 1) / (y >> 1)) << 1) + 1` |

Brankov measured tagged arithmetic at roughly 2x slower overall on Sandy Bridge, up to about 3.3x for dependent multiplies, while noting that unboxed ints mean no allocation, no headers, and "less work for the garbage collector". Constructor tags and OxCaml's unboxed layouts are covered in [[Algebraic Data Type Representation]] and [[Value Types and Flattening]].

### Float Self-Tagging

*A 2025 generalization of the flonum idea: pick tag values that common floats already carry in their exponent bits, so nearly every float in a real program stores unboxed in a low-bit tagging scheme.*

Melançon, Serrano and Feeley ([OOPSLA 2025](https://arxiv.org/html/2411.16544v3)) apply an invertible bit transform (a bias plus a rotation) so that the exponent bits typical of real programs land on a few 3-bit tags. With 3-bit tags, each tag claims 1/8 of all bit patterns, and the paper's float profile shows computed floats clustering near 1.0. Variants use 1 to 4 tags; the 1-tag version covers "about 90%" of profiled floats, and the paper says the scheme "eliminates heap allocation of nearly all floating-point numbers". Boxing costs about 3 to 4 register operations plus a predictable branch; floats that miss fall back to a heap box.

Measured in Bigloo and Gambit (C back ends) against NuN-boxing on AMD, Intel, Apple M2 and RISC-V:

| System and variant | Float benchmarks vs NuN-boxing | Non-float benchmarks |
|---|---|---|
| Bigloo, 3 tags | 1.09x to 1.19x (slower) | about 1.00x |
| Bigloo, NaN-boxing | about 0.84x to 0.90x (faster) | slowest of the encodings |
| Gambit, 4 tags | 0.90x to 1.04x | 0.89x to 0.97x |

The authors' own conclusion: "none of the evaluated encodings is a better alternative overall". Self-tagging wins when non-float operations matter as much as floats, works on 32-bit targets, and needs no assumptions about NaN patterns; it costs reserved tags and a hybrid boxed path. CRuby's flonums are, per the paper, "a variant close to the 1-tag encoding".

### How JITs Get Past the Tag

*Representation is only the interpreter's problem. An optimizing JIT checks a tag once, proves or speculates it holds, and then keeps the value raw: untagged int32 in a register, float64 in an FP register, raw doubles in object fields.*

The steps, in V8 and JSC terms:

1. **Profile.** JSC's [[Type Feedback and Value Profiling|value profiling]] records the last value seen at each site and merges types into a `SpeculatedType` set; prediction propagation, "an abstract interpreter that tracks the set of types that each variable in the program can have", fills the gaps ([Pizlo, 2020](https://webkit.org/?p=10308); [[Abstract Interpretation]]).
2. **Speculate and check once.** The optimizer emits a guard (for example "is Int32") and, once it passes, "the compiler can assume that the property that was checked is now fact". A failed guard exits to the baseline tier ([[Deoptimization and Speculation]], [[On-Stack Replacement]]). Pizlo estimates a failure costs about 2,500 ns in JSC's DFG and 10,000 ns in its FTL tier, which is why profiling must be good.
3. **Choose representations.** V8's Maglev runs "representation selection on loop phis" after graph building, since a loop-carried value needs one representation that fits every input, and splits each stack frame into a tagged region the GC scans and an untagged one it skips ([v8.dev, 2023](https://v8.dev/blog/maglev); [[Safepoints and Stack Maps]]). JIT-compiled float code passes doubles "directly ... in floating point registers instead of allocating a heap object".
4. **Store raw where shapes allow.** V8's Double fields and double elements, and its 2025 mutable heap numbers for script-context slots, avoid reboxing. The `async-fs` benchmark's `Math.random` seed was being reallocated as a fresh `HeapNumber` on every call; tracking slot types as constant, Smi, HeapNumber or raw Int32 gave "~2.5x" on that benchmark ([v8.dev, 2025](https://v8.dev/blog/mutable-heap-number)).

A small illustration of what this buys, in pseudo-IR (hand-written, untested):

```
; generic path (interpreter / baseline), V8-style Smis
  t1 = load a ; t2 = load b
  if (t1 & 1) or (t2 & 1) goto slow   ; either is a heap pointer?
  r  = add_overflow t1, t2            ; Smi + Smi needs no fix-up when tag is 0
  if overflow goto slow
; optimized loop after speculation: a and b proven Int32 at loop entry
  r = add_overflow_i32 a_raw, b_raw   ; untagged, no tag tests inside the loop
```

Wingo's 2011 argument for why V8 never NaN-boxed rests on exactly this: once the compiler can unbox values in registers and on the stack, the heap format matters less for hot code than for memory and cold code ([wingolog](https://wingolog.org/archives/2011/05/18/value-representation-in-javascript-implementations)). See also [[Inline Caches and Code Patching]] and [[Quickening and Interpreter Specialization]] for how interpreters specialize on tags before a JIT runs.

### Side by Side

*One table for the six layouts.*

| Runtime | Value width | Small ints | Floats | Pointer test | Pointer decode |
|---|---|---|---|---|---|
| V8 (compressed) | 32 bits | 31-bit Smi, low bit 0 | `HeapNumber` box, raw in Double fields and double arrays | low bit 1 | add cage base |
| JavaScriptCore | 64 bits | int32 under `0xfffe` tag | inline, offset by $2^{49}$ | `(v & NotCellMask) == 0` | none |
| SpiderMonkey | 64 bits | int32 under tag `0x1FFF2` | inline, raw | tag compare | XOR expected tag |
| LuaJIT GC64 | 64 bits | doubles (integer itype in dual-number builds) | inline, raw | itype compare in high bits | mask off 17 bits |
| CRuby | 64 bits | 63-bit Fixnum, low bit 1 | flonum if exponent near 1.0, else heap | low 3 bits zero and not special | none |
| OCaml | 64 bits | 63-bit, low bit 1 | boxed, flat in float arrays and records | low bit 0 | none |

## ***Where It Is Now***

---

*As of December 2026 the big engines' layouts are stable, and the activity is at the edges: measuring the trade-off again, unboxing more floats, and bringing tagged integers to runtimes that never had them.*

- **The trade-off is being re-measured.** Watt's 2026 paper (arXiv, June 2026) benchmarks header-based types, low-bit tags and two NaN-boxing layouts on Apple M3 Max, AMD EPYC 9554 and six other hosts. Tag-only loops ran about 10x to 32x slower with headers than with low-bit tags on mainstream hosts; NaN-boxing was 1.1x to 3.5x slower than low-bit tags on tag-only loops but only 1.0x to 1.3x on arithmetic. Its advice: "Low-bit tagging remains the simplest and usually fastest choice for mostly symbolic workloads", while NaN-boxing "is close in access cost and avoids the time and space of heap allocation for ordinary floating-point values" ([arXiv 2606.05466](https://arxiv.org/pdf/2606.05466)). The results are synthetic microbenchmarks, and the author says so.
- **Float self-tagging** (OOPSLA 2025) is the newest point in the space, implemented in Bigloo and Gambit; the paper reports no production JavaScript engine adopting it ([arXiv](https://arxiv.org/html/2411.16544v3)).
- **V8** keeps 31-bit Smis and 32-bit compressed slots; its recent work is on storing more numbers raw (mutable heap numbers, February 2025) and on JIT representation selection in Maglev ([v8.dev](https://v8.dev/blog/mutable-heap-number)).
- **CPython** tagged its evaluation-stack references in 2024 (low bit marks a deferred reference, for [[Free-Threaded CPython]]); the issue reported a "slight (10%) speedup on fibonacci microbenchmarks" on free-threaded builds ([cpython #117139](https://www.github.com/python/cpython/issues/117139)). Shannon's April 2025 plan extends this to tagged integers, interpreter first, with the C API later and needing a PEP; he said "some very narrow use of tagged ints might happen in 3.14" ([discuss.python.org](https://discuss.python.org/t/using-tagged-pointers-to-support-efficient-integer-operations/87950)). How far this had shipped by late 2026 was not confirmed in this run.
- **WebAssembly GC** gives source languages one unboxed scalar, `i31ref`: "31 bits are used to store the actual value and the remaining 1 bit is used to flag" it as not a pointer, created with `ref.i31` and read with `i31.get_s` / `i31.get_u` ([tanishiking, 2024](https://tanishiking.github.io/posts/wasm-gc)). Dart, Java (J2Wasm), Kotlin and OCaml (wasm_of_ocaml) target WasmGC ([v8.dev](https://v8.dev/blog/wasm-gc-porting)). The width is a compromise: an OCaml-to-Wasm engineer told SBCL developers in 2020 that 63-bit integers were "extremely unlikely to make it into the specification", and SBCL's 60 to 63-bit fixnums made `i31ref` look like a regression ([sbcl-devel](https://groups.google.com/g/sbcl-devel/c/f98Yg4UpK8Q/m/qa1yCFytAwAJ)). See [[WebAssembly]].
- **CRuby 4.0** still ships the 2012 flonum and special-constant layout (`special_consts.h` at v4.0.3).

## ***Trade-offs & Open Problems***

---

*No layout wins everywhere; the right one depends on how float-heavy the language's programs are, how wide pointers are, and how much the JIT can unbox anyway.*

| Choice | Wins | Loses |
|---|---|---|
| Low-bit tags, boxed floats (V8, OCaml) | One-bit int and pointer tests; can shrink to 32-bit slots; portable | Every escaping float result allocates; numeric code leans on the JIT and on shape-based raw storage |
| NaN-boxing (JSC, SpiderMonkey, LuaJIT) | Floats never allocate; one word per value | 64-bit slots everywhere; depends on canonical NaNs and on pointers fitting in 47 to 48 bits |
| Low-bit tags plus flonum or self-tagging (CRuby, Bigloo, Gambit) | Most floats inline without NaN tricks; works on 32-bit | Hybrid path for out-of-range floats; reserved tags; `-0.0` and extremes still box |
| Headers only | Simplest; unlimited types | Watt's 10x to 30x slower type tests; every number allocates |

Open problems:

- **Address-space growth.** 5-level paging (57-bit addresses), Arm TBI and MTE, Intel LAM and pointer authentication all want the high bits that NaN-boxing uses. Cawley warned in 2017 that as pointers grow, "NaN packing becomes harder and may eventually require a major overhaul" ([LuaJIT list](https://www.freelists.org/post/luajit/Few-questions-about-LuaJIT-internals-on-64-bit,1)).
- **Compression versus doubles.** V8's own pointer-compression post lists double-field unboxing as disabled because "the double values simply do not fit into the compressed fields anymore", with a plan to restore it "in a pointer-compression-friendly way" ([v8.dev](https://v8.dev/blog/pointer-compression)). Mutable heap numbers are a partial answer.
- **Speculation is a bet.** Unboxing in the JIT is only as good as the profile; Pizlo calls speculation "a bet with tiny benefit and enormous cost" when wrong ([webkit.org](https://webkit.org/?p=10308)). Polymorphic sites keep paying tag checks.
- **C API exposure.** CPython's experience shows that once an API hands out raw `PyObject *`, tagging those pointers would be "lying to both the C compiler and to API consumers", so tagged values need a new opaque handle API ([discuss.python.org](https://discuss.python.org/t/using-tagged-pointers-to-support-efficient-integer-operations/87950)). The same freeze is why CRuby's flonums broke extensions in 2012.
- **Security.** Reading a value as the wrong type is exactly what speculative execution can do past a tag check; SpiderMonkey's XOR-unboxing makes a mistyped pointer unusable rather than proving it can't happen ([Searchfox](https://searchfox.org/firefox-main/source/js/public/Value.h); [[Spectre Mitigations in Compilers]]).
- **Whole-program evidence is thin.** Both the OOPSLA 2025 and the 2026 studies rely on benchmark suites or synthetic loops; a cross-engine comparison on real workloads is still missing.

## ***Resources***

---

*Primary sources first: engine headers and design posts, then papers and surveys.*

**Engine sources and design posts**
- V8, [Pointer Compression in V8 (2020)](https://v8.dev/blog/pointer-compression).
- V8, [Field Representations and Elements Kinds](https://chromium.googlesource.com/v8/v8.git/+/main/docs/objects/fields-and-elements.md) (V8's own docs).
- V8, [Maglev - V8's Fastest Optimizing JIT (Dec 2023)](https://v8.dev/blog/maglev).
- Victor Gomes, [Turbocharging V8 with mutable heap numbers (Feb 2025)](https://v8.dev/blog/mutable-heap-number).
- JavaScriptCore, [`JSCJSValue.h` (Apple open source)](https://opensource.apple.com/source/JavaScriptCore/JavaScriptCore-7611.2.7.0.4/runtime/JSCJSValue.h.auto.html).
- WebKit, [Bug 202002: always represent NaNs as pureNaN before boxing (2019)](https://bugs.webkit.org/show_bug.cgi?id=202002).
- Filip Pizlo, [Speculation in JavaScriptCore (Jul 2020)](https://webkit.org/?p=10308).
- SpiderMonkey, [`js/public/Value.h` (Searchfox)](https://searchfox.org/firefox-main/source/js/public/Value.h).
- Peter Cawley, [LuaJIT's 64-bit layouts (LuaJIT list, Mar 2017)](https://www.freelists.org/post/luajit/Few-questions-about-LuaJIT-internals-on-64-bit,1). LuaJIT tag constants and the "FPU only generates one type of NaN" comment were read from a copy of `lj_obj.h` vendored in [Apache Traffic Server](https://apache.googlesource.com/trafficserver/+/refs/heads/7.0.x/lib/luajit/src/lj_obj.h) (older, pre-GC64 LuaJIT); LuaJIT's own repository was not read in this run.
- Koichi Sasada, [Ruby Feature #6763: flonum (2012)](https://redmine.ruby-lang.org/issues/6763).
- Ruby, [`special_consts.h` at v4.0.3](https://git.ruby-lang.org/ruby.git/plain/include/ruby/internal/special_consts.h?h=v4.0.3) and [`internal/numeric.h` (C API docs)](https://docs.ruby-lang.org/capi/en/master/d3/d26/internal_2numeric_8h_source.html).
- CPython, [Set up tagged pointers in the evaluation stack (#117139)](https://www.github.com/python/cpython/issues/117139) and Mark Shannon, [Using tagged pointers to support efficient integer operations (Apr 2025)](https://discuss.python.org/t/using-tagged-pointers-to-support-efficient-integer-operations/87950).

**Papers and surveys**
- David Gudeman, [Summary: Representations of Dynamic Type Information (comp.compilers, 1993)](https://compilers.iecc.com/comparch/article/93-04-116); the full report is Univ. of Arizona TR 93-27.
- Olivier Melançon, Manuel Serrano, Marc Feeley, [Float Self-Tagging (OOPSLA 2025)](https://arxiv.org/html/2411.16544v3).
- Stephen M. Watt, [Look Before You Leap: Checking In on Type Tag Checking (2026)](https://arxiv.org/pdf/2606.05466).

**Explainers**
- Andy Wingo, [Value representation in JavaScript implementations (2011)](https://wingolog.org/archives/2011/05/18/value-representation-in-javascript-implementations).
- Real World OCaml, [Memory Representation of Values](https://dev.realworldocaml.org/runtime-memory-layout.html).
- Vladimir Brankov, [What is gained and lost with 63-bit integers? (Jane Street, 2014)](https://blog.janestreet.com/what-is-gained-and-lost-with-63-bit-integers/).
- [New types and instructions to be introduced in WasmGC (2024)](https://tanishiking.github.io/posts/wasm-gc) and Alon Zakai, [A new way to bring garbage collected programming languages efficiently to WebAssembly (V8, Nov 2023)](https://v8.dev/blog/wasm-gc-porting).
- [sbcl-devel: WASM GC i31ref, usefulness or lack thereof for Lisp (2020)](https://groups.google.com/g/sbcl-devel/c/f98Yg4UpK8Q/m/qa1yCFytAwAJ).

## ***Related Notes***

---

*Where value representation meets type layout, garbage collection and speculative JITs.*

- [[Algebraic Data Type Representation]] — The static-language side of tags: niches, spare bits and OCaml constructor tags.
- [[Value Types and Flattening]] — Unboxing compound values; OxCaml's `float64` layouts.
- [[Runtime Type Metadata and Reflection]] — What the header of a boxed value points at.
- [[Hidden Classes and Elements Kinds]] — Field representations and elements kinds in depth.
- [[Garbage Collection]] — Why the collector must tell immediates from pointers.
- [[Safepoints and Stack Maps]] — How a JIT tells the GC which frame slots are tagged.
- [[Deoptimization and Speculation]] — What happens when a speculated tag check fails.
- [[Inline Caches and Code Patching]] — Caching on the type a tag or header reveals.
- [[Quickening and Interpreter Specialization]] — Interpreters specializing bytecodes on observed tags.
- [[JIT Compilation]] — The tiers that unbox values.
- [[Verified JIT Compilers]] — SafeJIT's NaN-boxing needs pointers below 2^47, an assumption that went unchecked until someone reviewed the proof's model.
- [[Tiering Policies and Warm-up]] — When profiling has seen enough tags to optimize.
- [[On-Stack Replacement]] — Entering and leaving the untagged world mid-loop.
- [[Abstract Interpretation]] — The theory behind JSC's prediction propagation.
- [[Free-Threaded CPython]] — Why CPython tagged its stack references.
- [[Reference Counting and Reuse]] — Deferred and immortal references, which CPython marks with a tag bit.
- [[WebAssembly]] — `i31ref` as the one unboxed scalar in Wasm GC.
- [[Floating-Point Semantics]] — NaN payloads and canonicalization.
- [[Pointer Authentication]] — Another user of a pointer's high bits.
- [[Hardware Memory Safety]] — TBI, MTE and LAM, which compete with software tags.
- [[Spectre Mitigations in Compilers]] — Why SpiderMonkey unboxes with XOR.
- [[Lazy Evaluation and the STG Machine]] — GHC's pointer tags, which record evaluatedness rather than type.
- [[Type Feedback and Value Profiling]] — Value profiles, `SpeculatedType` and V8's arithmetic feedback lattice in detail.
