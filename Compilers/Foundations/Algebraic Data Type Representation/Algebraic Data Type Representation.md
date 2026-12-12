---
tags:
  - compilers
  - foundations
  - algebraic-data-types
  - data-representation
  - tagged-unions
  - niche-filling
  - pointer-tagging
  - unboxing
  - ocaml
  - rust
  - swift
  - haskell
  - oxcaml
status: complete
sources:
  - https://ocaml.org/manual/5.5/intfc.html
  - https://dev.realworldocaml.org/runtime-memory-layout.html
  - https://ocaml.org/manual/5.5/attributes.html
  - https://ocaml.org/changelog/2026-06-19-ocaml-550
  - https://arxiv.org/abs/2311.07369
  - https://www.lix.polytechnique.fr/Labo/Gabriel.Scherer/research/constructor-unboxing/constructor-unboxing-ml-workshop-2021.pdf
  - https://github.com/goldfirere/ocaml-rfcs/blob/unboxed-types/rfcs/unboxed-types.md
  - https://icfp24.sigplan.org/details/ocaml-2024-papers/8/A-Non-allocating-Option
  - https://doc.rust-lang.org/beta/nightly-rustc/rustc_abi/enum.TagEncoding.html
  - https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_abi/layout/enum_layout.rs.html
  - https://doc.rust-lang.org/nightly/nightly-rustc/rustc_abi/enum.NicheOptimizations.html
  - https://github.com/rust-lang/rust/pull/94075
  - https://github.com/rust-lang/rust/issues/46213
  - https://github.com/rust-lang/rust/pull/130508
  - https://github.com/rust-lang/compiler-team/issues/922
  - https://github.com/apple/swift/blob/master/docs/ABI/TypeLayout.rst
  - https://forums.swift.org/t/multi-payload-enum-optimizations/65506
  - https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/ptr-tagging.pdf
  - https://mail.haskell.org/pipermail/ghc-commits/2017-December/035702.html
  - https://downloads.haskell.org/ghc/9.4.1/docs/users_guide/9.4.1-notes.html
  - https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/primitives.html
  - https://compilers.iecc.com/comparch/article/93-04-116
  - https://v8.dev/blog/pointer-compression
  - https://arxiv.org/html/2411.16544v3
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Tag Plus Payload|Tag Plus Payload]]
    - [[#Five Places a Tag Can Live|Five Places a Tag Can Live]]
    - [[#Counting Bit Patterns|Counting Bit Patterns]]
    - [[#Uniform Versus Per-Type Layout|Uniform Versus Per-Type Layout]]
    - [[#Why a Tag Makes Matching One Switch|Why a Tag Makes Matching One Switch]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#OCaml - Immediates and Tagged Blocks|OCaml - Immediates and Tagged Blocks]]
    - [[#Rust - Two Candidate Layouts, Smaller Wins|Rust - Two Candidate Layouts, Smaller Wins]]
    - [[#Rust Worked Example - A Tag Hidden in a char|Rust Worked Example - A Tag Hidden in a char]]
    - [[#Swift - Extra Inhabitants and Spare Bits|Swift - Extra Inhabitants and Spare Bits]]
    - [[#GHC - Pointer Tagging and Unboxed Sums|GHC - Pointer Tagging and Unboxed Sums]]
    - [[#OxCaml - or_null and Unboxed Variants|OxCaml - or_null and Unboxed Variants]]
    - [[#Dynamic Languages - Smis, NaN-Boxing and Self-Tagging|Dynamic Languages - Smis, NaN-Boxing and Self-Tagging]]
    - [[#Side by Side|Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A value of a sum type has to carry two things: which case it is, and that case's data. Every compiler answers the same question differently: where does the "which case" bit pattern go, and how many bytes or allocations does it cost?*

- **The tag can live in five places:** its own field next to the payload, the heap block's header, the low bits of the pointer, values the payload can never hold (a **niche** or **extra inhabitant**), or bits the payload never uses (**spare bits**).
- **OCaml** stores cases without data as plain tagged integers (`2n+1`) and cases with data as heap blocks whose header byte is the constructor number ([OCaml manual](https://ocaml.org/manual/5.5/intfc.html)).
- **Rust** builds two candidate layouts for every enum, a direct tag and a niche-filled one, and keeps the smaller ([rustc enum_layout.rs](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_abi/layout/enum_layout.rs.html)). That is why `Option<&T>`, `Option<char>` and `Option<bool>` cost nothing extra.
- **Swift** fills extra inhabitants for single-payload enums and scatters the tag into common spare bits for multi-payload ones ([Swift TypeLayout.rst](https://github.com/apple/swift/blob/master/docs/ABI/TypeLayout.rst)).
- **GHC** puts "evaluated, and which constructor" in the low 3 bits of a pointer, which cut runtimes by 13.7% on 64-bit when introduced ([Marlow, Yakushev and Peyton Jones, ICFP 2007](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/ptr-tagging.pdf)); unboxed sums go further and put the tag and payload in registers.
- **Whatever the encoding,** a `match` becomes: decode the tag to a small integer, then one `switch` ([[Pattern Matching Compilation]]). Cheap encodings make that decode a load; dense encodings make it a little arithmetic.

---

## ***The Problem***

---

*A sum type says "one of these shapes". The machine has only bytes, so the compiler must invent a bit pattern that tells the shapes apart, and choose between speed, size and allocations.*

Take a small type:

```ocaml
type shape =
  | Empty
  | Circle of float
  | Rect of float * float
```

Any representation has to answer four questions:

| Question | Why it matters |
|---|---|
| How does code tell `Empty`, `Circle` and `Rect` apart? | Every `match` starts there; it decides how fast dispatch is. |
| How big is a `shape`? | Arrays, struct fields and stack slots all pay for it. |
| Does making a `Circle` allocate? | Allocation means GC pressure and a pointer chase on every read. |
| Can the garbage collector find the pointers inside? | A tracing GC must know which words are pointers ([[Garbage Collection]]). |

The naive answer is a C tagged union: an integer tag, then a union big enough for the largest case. That costs a whole aligned word for a tag that needs two bits, and nothing about it is shared with the payload. Each language below does better in some way, and each pays for it somewhere else.

---

## ***Foundations***

---

*Four ideas cover almost everything: tag plus payload, the places a tag can hide, counting unused bit patterns, and whether layout is uniform or per type.*

### Tag Plus Payload

*The baseline layout is a discriminant followed by the largest payload, rounded up for alignment. Everything clever is a way to shrink or remove that discriminant.*

For a sum with cases $P_1, \dots, P_n$, the direct-tag layout costs

$$\text{size}(T) = \text{align\_up}\Big(\text{size}(\text{tag}) + \max_i \text{size}(P_i),\ \max_i \text{align}(P_i)\Big)$$

In plain English: one tag, then room for the biggest case, then padding so arrays of $T$ stay aligned. A one-byte tag in front of an 8-byte `f64` costs 16 bytes, not 9, because of the padding. Rust's `Shape` with an `f64` payload measures 24 bytes on rustc 1.97.0 (the two-`f64` case plus an 8-byte-aligned tag slot).

### Five Places a Tag Can Live

*Each place trades a different resource: memory, allocation, pointer bits or value range.*

```mermaid
flowchart TD
    Q{"Where does the<br/>'which case' go?"} --> F["Separate field<br/>(C union, Rust direct tag)"]
    Q --> H["Heap block header<br/>(OCaml tag byte, GHC info table)"]
    Q --> P["Low pointer bits<br/>(GHC pointer tags, V8 Smi bit)"]
    Q --> N["Invalid values of the payload<br/>(Rust niche, Swift extra inhabitants)"]
    Q --> S["Unused bits of valid values<br/>(Swift spare bits, NaN-boxing)"]
    F --> F1["Costs bytes + padding"]
    H --> H1["Costs an allocation<br/>and a load to read"]
    P --> P1["Free, but only 2-3 bits<br/>from alignment"]
    N --> N1["Free if enough invalid values<br/>exist; decode may need math"]
    S --> S1["Free if all cases share<br/>the same unused bits"]
```

- **Separate field.** Always works, always costs space.
- **Header.** Only possible when the value is already boxed. OCaml and GHC put the constructor number where the GC already looks.
- **Pointer bits.** Heap objects aligned to 8 bytes have three zero low bits on 64-bit machines. A runtime can store a tag there and mask it off before loading.
- **Niche / extra inhabitants.** A `&T` is never null, a `bool` is never 2, a `char` is never above `0x10FFFF`. Those impossible values can name the dataless cases. Rust calls them *niches*; Swift calls them *extra inhabitants*.
- **Spare bits.** If every payload leaves the same bits unused (say, the top bits of 21-bit scalars stored in 32 bits), the tag can sit in those bits even when every valid value is in use.

### Counting Bit Patterns

*A tag can be free only if the payload's bit patterns leave room for it. Counting tells you when.*

Write $|P|$ for the number of valid values of type $P$ and $2^{8 \cdot \text{size}(P)}$ for the number of bit patterns it occupies. A sum needs $\sum_i |P_i|$ distinct patterns. If the largest payload $P_u$ has

$$2^{8 \cdot \text{size}(P_u)} - |P_u| \ \ge\ \#\{\text{patterns needed by the other cases}\}$$

the other cases can be packed into $P_u$'s invalid patterns and the sum costs no more than $P_u$. Read it as: "the leftover patterns of the biggest case must cover everything else." `Option<&T>` needs one extra pattern and a reference has exactly one invalid one (null). An enum with three dataless cases next to a `&T` needs three, finds one, and falls back to a separate tag; rustc 1.97.0 makes `enum Big { A(&u8), B, C, D }` 16 bytes, but `enum Small { A(&u8), B }` 8 bytes.

### Uniform Versus Per-Type Layout

*Polymorphic languages that compile one copy of `List.map` for every element type need every value to look the same. Languages that specialize can give every type its own layout.*

- **Uniform representation** (OCaml, GHC by default): every value is one word, either an immediate or a pointer. One compiled `map` works for all types, and the GC scans every word the same way. The cost is boxing: a `Some 3.14` allocates.
- **Per-type layout** (Rust, C++, Swift): each instantiation knows its own size, so `Option<f64>` is 16 inline bytes. Rust gets this from [[Monomorphization]]; Swift gets it from value witness tables that pass size and copy operations at run time ([[Swift Witness Tables and Resilience]]).
- **The middle ground** is opt-in unboxing inside a uniform language: GHC's unboxed sums and OxCaml's layouts (also covered from the value-type side in [[Value Types and Flattening]]).

### Why a Tag Makes Matching One Switch

*Constructors of a closed sum partition the values, so a match compiler can test the tag once and jump.*

Every value has exactly one constructor, and the constructors are numbered densely from 0. The match compiler from [[Pattern Matching Compilation]] therefore emits "decode tag, `switch`", and [[Branch Lowering and If-Conversion]] turns that `switch` into a jump table, a bit test or a short compare tree. The representation decides only how expensive "decode tag" is:

| Encoding | Decode |
|---|---|
| Separate tag field | one load |
| OCaml | test low bit (immediate or block), else load the header byte |
| GHC pointer tag | `ptr & 7` for small types; info table load for big ones |
| Rust niche | load the niche field, subtract an offset, range-check |
| Swift spare bits | load, mask and shift |

Class hierarchies have no dense tag, which is why Java and Scala pattern matches become chains of type tests instead ([[Subtype Checking]]).

---

## ***How We Got Here***

---

*Tagging started in Lisp and Smalltalk implementations that needed to tell integers from pointers at run time; typed functional languages reused the trick for constructors; systems languages then hid tags inside the payload's invalid values.*

```mermaid
timeline
    title Sum type representation
    1991 : Peyton Jones and Launchbury make unboxed values first class in GHC
    1993 : Gudeman surveys dynamic type tags, including NaN encoding
    2007 : GHC dynamic pointer tagging (ICFP)
    2017 : GHC 8.2.1 unboxed sums
         : GHC work on tagging big constructor families
    2020 : V8 pointer compression keeps the Smi low-bit tag
    2022 : GHC 9.4 tag inference
    2024 : Unboxed data constructors for ML (POPL)
         : OxCaml or_null, a non-allocating option
    2025 : Float self-tagging (OOPSLA)
    2026 : rustc proposal to drop tags in uninhabited variants
```

| When | What | Source |
|---|---|---|
| 1991 | Peyton Jones and Launchbury, "Unboxed Values as First Class Citizens" (FPCA): `Int#` and boxing as a Core transformation | backlog source list, see [[Value Types and Flattening]] |
| Apr 1993 | Gudeman's comp.compilers summary lists tagged words (high or low bits), pattern partitioning, NaN encoding ("make everything a legal IEEE float, using the NaN bit patterns to encode all other types of data"), object pointers and descriptors | [comp.compilers](https://compilers.iecc.com/comparch/article/93-04-116) |
| 2007 | GHC tags pointers with evaluatedness and the constructor; vectored returns "carry no net benefit, and can safely be retired" | [ICFP 2007](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/ptr-tagging.pdf) |
| 2017 | `UnboxedSums` ships ("Since: 8.2.1") | [GHC User's Guide](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/primitives.html) |
| Dec 2017 | GHC branch work: families with more than 7 constructors get tags 1 to 6 in the pointer and 7 meaning "read the info table" | [ghc-commits](https://mail.haskell.org/pipermail/ghc-commits/2017-December/035702.html) |
| Mar 2020 | V8 pointer compression limits Smis to 31 bits and cuts heap size "up to 43%" | [v8.dev](https://v8.dev/blog/pointer-compression) |
| 2022 | GHC 9.4.1: "Tag inference has been implemented" to skip redundant evaluatedness checks | [9.4.1 notes](https://downloads.haskell.org/ghc/9.4.1/docs/users_guide/9.4.1-notes.html) |
| 2024 | Chataing, Dolan, Scherer and Yallop: selective constructor unboxing for ML, with a termination check on type expansion | [arXiv 2311.07369](https://arxiv.org/abs/2311.07369) |
| 2024 | OxCaml `or_null`: `Null` is the all-zero word | [OCaml Workshop 2024](https://icfp24.sigplan.org/details/ocaml-2024-papers/8/A-Non-allocating-Option) |
| 2025 | Melançon, Serrano and Feeley: float self-tagging avoids heap allocation for nearly all floats | [OOPSLA 2025](https://arxiv.org/html/2411.16544v3) |
| 2026 | rustc compiler-team proposal #922 to omit tags in uninhabited variants | [compiler-team #922](https://github.com/rust-lang/compiler-team/issues/922) |

---

## ***How It Works***

---

*The same type comes out very differently in each compiler. The sections below show the exact rules and, where possible, real compiler output.*

### OCaml - Immediates and Tagged Blocks

*OCaml keeps one-word values everywhere. Cases without data are immediates; cases with data are blocks whose header byte is the constructor number.*

The manual's rules ([OCaml 5.5 manual, Interfacing C](https://ocaml.org/manual/5.5/intfc.html)):

- Integers are unboxed 63-bit values; "Is_long(v) is true if value v is an immediate integer". [Real World OCaml](https://dev.realworldocaml.org/runtime-memory-layout.html) adds that a word "is an integer if the lowest bit ... is nonzero", so an int $n$ is stored as $2n+1$ and pointers (even) are told apart by one bit test.
- "The constant constructors and the non-constant constructors for a given concrete type are numbered separately, starting from 0, in the order in which they appear."
- "A constant constructor is represented by the unboxed integer equal to its constructor number."
- "A non-constant constructor declared with n arguments is represented by a block of size n, tagged with the constructor number."

Applied to `shape` (worked from those rules, not compiler output, since no OCaml toolchain was available for this run):

| Value | Representation |
|---|---|
| `Empty` | immediate 0, the word `1` |
| `Circle 2.0` | block, header tag 0, one field pointing to a boxed float (tag 253) |
| `Rect (1.0, 2.0)` | block, header tag 1, two fields pointing to boxed floats |

The header holds the tag in its low byte, then 2 GC color bits, then the size in words (22 bits on 32-bit platforms, which is why strings were limited to 16 MB there):

```mermaid
packet-beta
0-7: "tag (constructor number)"
8-9: "color"
10-31: "size in words (32-bit layout)"
```

The tag byte is shared with the runtime's own kinds. Tags at or above `No_scan_tag` (251) mark opaque data the GC skips: `String_tag` 252, `Double_tag` 253, `Double_array_tag` 254, `Custom_tag` 255. That is why a type can have only "around 240 variants with parameters" ([Real World OCaml](https://dev.realworldocaml.org/runtime-memory-layout.html)). A `match` on `shape` therefore compiles to: if the low bit is set, it is `Empty`; otherwise load the header byte and switch on it.

Two variations:

- **Polymorphic variants** have no fixed numbering, so `` `Foo `` is "represented by caml_hash_variant("VConstr")" of its name, and `` `Foo v `` is a block of size 2 holding the hash and the argument ([manual](https://ocaml.org/manual/5.5/intfc.html)). Matching switches on a hash, which is sparse, so it usually lowers to a compare tree rather than a jump table.
- **`[@@unboxed]`** removes the block for a type that is "a single-field record or a concrete type with a single constructor that has a single argument" ([OCaml 5.5 attributes](https://ocaml.org/manual/5.5/attributes.html)). Unboxing one constructor of a type that has several (Yallop's `Short of int [@unboxed] | Long of int list`) is not in mainline OCaml 5.5; see [[#Where It Is Now|Where It Is Now]].

### Rust - Two Candidate Layouts, Smaller Wins

*rustc computes a direct-tag layout and, if it can, a niche-filled layout, then keeps the smaller. The tag encoding is recorded in the layout so codegen knows how to read it back.*

`layout_of_enum` in `rustc_abi` builds both ([source](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_abi/layout/enum_layout.rs.html)):

1. **Niche-filling candidate.** Lay out every variant, pick the largest one as the *untagged variant*; it must have a niche. Reserve as many invalid values as there are other variants, then try to fit every other variant's fields before or after the niche bytes. If any variant doesn't fit, there is no niche candidate.
2. **Direct-tag candidate.** Choose the smallest integer that holds the discriminants, prefix every variant with it, and widen the tag to the alignment of the first field where that costs nothing ("we'll just truncate the value we load in codegen").
3. **Pick.** The source comment: "Pick the smaller layout; otherwise, pick the layout with the larger niche; otherwise, pick tagged as it has simpler codegen."

The niche case is described by `TagEncoding::Niche { untagged_variant, niche_variants, niche_start }`. For a variant index $i \ne$ `untagged_variant`, the stored tag is $(i - v_0) + s$ with wrapping arithmetic at the niche field's width, where $v_0$ is `niche_variants.start` and $s$ is `niche_start` ([TagEncoding docs](https://doc.rust-lang.org/beta/nightly-rustc/rustc_abi/enum.TagEncoding.html)). Decoding reverses it:

$$\text{variant}(t) = \begin{cases} (t - s) + v_0 & \text{if } (t - s) \bmod 2^w \le v_1 - v_0 \\ \text{untagged\_variant} & \text{otherwise} \end{cases}$$

In words: subtract the start of the reserved range; if the result lands inside the range of niche variants, that is the variant; anything else is a valid payload of the big variant. Because "the discriminant and variant index of each variant coincide" for this encoding, no lookup table is needed.

Sizes measured with rustc 1.97.0 on x86-64 for this note:

| Type | Bytes | Encoding |
|---|---|---|
| `Option<bool>` / `Option<Option<bool>>` | 1 / 1 | niche: `None` is byte 2; the outer `None` is byte 255 |
| `Option<char>` | 4 | niche: `None` is `0xFFFFFFFF`, above `0x10FFFF` |
| `Option<u32>` | 8 | no niche, direct tag |
| `Option<NonZeroU32>` | 4 | niche: zero |
| `Option<Box<u8>>` / `Option<Vec<u8>>` | 8 / 24 | niche: null pointer; same as the payload |
| `Option<std::cmp::Ordering>` | 1 | niche: `Ordering` uses only -1, 0, 1 |
| `enum Small { A(&u8), B }` | 8 | niche: null |
| `enum Big { A(&u8), B, C, D }` | 16 | direct tag 1, 2, 3 at offset 0; a reference has only one niche value |
| `enum E2 { A(u32, bool), B(u16), C }` | 8 | direct tag at offset 0 (tag fits in what would be padding) |
| `enum Never { A(u8), B(Infallible) }` | 1 | uninhabited `B` needs no tag value |

Three rules sit next to the algorithm:

- **`repr` turns it off.** `#[repr(C)]` and `#[repr(u8)]` (etc.) fix a C-compatible tagged layout; the niche candidate is skipped when `repr.inhibit_enum_layout_opt()` is set ([source](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_abi/layout/enum_layout.rs.html)). Field order and size are otherwise unspecified, which lets rustc reorder fields to expose a niche ([[Data Layout Optimization]]).
- **Interior mutability hides niches.** "`UnsafeCell` and `UnsafePinned` both disable niche optimizations" ([NicheOptimizations](https://doc.rust-lang.org/nightly/nightly-rustc/rustc_abi/enum.NicheOptimizations.html)): if another thread may write the payload through a shared reference, the compiler can't store a tag inside it.
- **Padding is not a niche.** "Padding is not used as a niche -- it could contain anything" (review comment on [rust-lang/rust#94075](https://github.com/rust-lang/rust/pull/94075), which fixed [issue #46213](https://github.com/rust-lang/rust/issues/46213) and let niche filling apply when several variants carry data). Producing an invalid value is undefined behavior precisely because the compiler may be using it as a tag ([[Undefined Behavior and Compiler Semantics]]).

### Rust Worked Example - A Tag Hidden in a char

*Three variants, two of them carrying data, fit in 8 bytes with no tag field: rustc moves the `char` to offset 0 and uses its impossible values.*

```rust
pub enum Tok { Num(u32, char), Op(u8), Eof }

#[no_mangle]
pub fn kind(t: &Tok) -> u32 {
    match t { Tok::Num(n, _) => *n, Tok::Op(o) => *o as u32 + 100, Tok::Eof => 7 }
}
```

Bytes of each value (rustc 1.97.0, x86-64, little-endian):

| Value | Bytes | Reading |
|---|---|---|
| `Num(1, 'a')` | `61 00 00 00 01 00 00 00` | `char` 'a' at offset 0, `u32` at offset 4 |
| `Op(5)` | `00 00 11 00 05 00 00 00` | niche value `0x110000` at offset 0, `u8` at offset 4 |
| `Eof` | `01 00 11 00 00 00 00 00` | niche value `0x110001` |

So `untagged_variant` is `Num`, `niche_variants` is `Op..=Eof` and `niche_start` is `0x110000`, the first value past the largest Unicode scalar. `Op`'s byte is placed after the niche, exactly as `try_fit_variants_around_niche_tag` describes. The optimized LLVM IR decodes the niche, then does the one `switch` from [[Pattern Matching Compilation]]:

```llvm
%0 = load i32, ptr %t, align 4, !range !4
%1 = icmp samesign ugt i32 %0, 1114111        ; above 0x10FFFF?
%2 = zext nneg i32 %0 to i64
%3 = add nsw i64 %2, -1114111                 ; Op -> 1, Eof -> 2
%_2 = select i1 %1, i64 %3, i64 0              ; else Num -> 0
switch i64 %_2, label %bb1 [ i64 0, label %bb4
                             i64 1, label %bb3
                             i64 2, label %bb5 ]
```

and the x86-64 assembly keeps that shape, with the decode as `lea`/`cmp`/`cmovae`:

```asm
kind:
    mov     eax, dword ptr [rdi]
    lea     rdx, [rax - 1114111]
    xor     ecx, ecx
    cmp     rax, 1114112
    cmovae  rcx, rdx          ; rcx = variant index
    test    rcx, rcx
    je      .LBB1_4           ; Num
    mov     eax, 7
    cmp     ecx, 1
    jne     .LBB1_3           ; Eof
    movzx   eax, byte ptr [rdi + 4]
    add     eax, 100          ; Op
.LBB1_3:
    ret
.LBB1_4:
    mov     eax, dword ptr [rdi + 4]
    ret
```

The one-niche case is cheaper still. `fn deref_or_zero(x: Option<&u8>) -> u8` compiles to `test rdi, rdi; je ...; movzx eax, byte ptr [rdi]`: the null check *is* the tag check.

### Swift - Extra Inhabitants and Spare Bits

*Swift fixed its enum layout rules as part of its stable ABI, so they are written down. Single-payload enums use invalid payload values; multi-payload enums use bits every payload leaves unused.*

From [TypeLayout.rst](https://github.com/apple/swift/blob/master/docs/ABI/TypeLayout.rst):

- **No data cases:** an integer tag "with the minimal number of bits to contain all of the cases"; `EnumLike8` (A to H) is `i3`. Values past the last case become extra inhabitants for an enclosing enum.
- **Single payload:** extra inhabitants of the payload "are used to represent the no-data cases, with extra inhabitants in order of ascending numeric value". If there aren't enough, "a tag bit is added": `IntOrInfinity` is `<{ i64, i1 }>`, with `NegInfinity = {0, 1}` and `Int(20721) = {20721, 0}`.
- **Multi payload:** the ABI "will first try to find common spare bits" and "the tag will be scattered into these spare bits as much as possible"; failing that, "additional bits are added". No-payload cases "are collected under a common tag". `IntDoubleOrBignum` is `<{ i64, i2 }>`.

The document's showcase, `TerminalChar` with `Plain`, `Bold`, `Underline`, `Blink` each holding a 21-bit `UnicodeScalar` and the tag in bits 21 to 23, is out of date: `Unicode.Scalar` became a 32-bit integer in 2014, so it has no spare bits and the documented layout doesn't reproduce. "This optimization is still widely used in the compiler" for other payloads, such as references with spare pointer bits ([Swift Forums, June 2023](https://forums.swift.org/t/multi-payload-enum-optimizations/65506)). For resilient (non-`@frozen`) library enums, clients don't know the layout at all and go through value witness functions instead ([[Swift Witness Tables and Resilience]]).

### GHC - Pointer Tagging and Unboxed Sums

*Laziness means a pointer might lead to an unevaluated thunk. GHC uses spare pointer bits to say "already evaluated, and it's constructor k", which skips a jump into the heap object.* The evaluatedness side, thunks and GHC 9.4 tag inference are covered in [[Lazy Evaluation and the STG Machine]].

[Marlow, Yakushev and Peyton Jones (ICFP 2007)](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/ptr-tagging.pdf):

- "on a 32-bit architecture the two least-significant bits of a pointer are always zero, and on a 64-bit architecture there are three zero-bits."
- The bits record whether the pointer is to a constructor and, "For constructors, the tag of the constructor". Zero is always safe: it "makes no commitment about the closure type".
- A type is *compact* if it has at most 3 (32-bit) or 7 (64-bit) constructors; bigger types only got the "evaluated" bit.
- Result: runtimes "reduced by 13.7%" (geometric mean, 64-bit AMD) and 12.8% on 32-bit Intel; 5.5% and 3.4% better than the semi-tagging alternative.

Later work, whose GHC release could not be confirmed (GHC's GitLab blocked fetching), extended big families: tags 1 to 6 stay in the pointer and tag 7 means "get the precise tag from the info table and switch on that" ([ghc-commits, Dec 2017](https://mail.haskell.org/pipermail/ghc-commits/2017-December/035702.html)). GHC 9.4 added **tag inference**, so a worker can "simply assume all arguments are fully evaluated and properly tagged" and skip re-checking ([GHC 9.4.1 notes](https://downloads.haskell.org/ghc/9.4.1/docs/users_guide/9.4.1-notes.html)).

**Unboxed sums** remove the heap object altogether. `(# Int | Bool #)` is "represented as their components, just like unboxed tuples": a tag plus slots, and "in the best case, size of an unboxed sum is size of its biggest alternative plus one word (for a tag)". Slots are shared by representation (one pointer slot serves both a `String` and a `Maybe Int` alternative), but "floating point types can't overlap with other types, because of limitations of the code generator" ([GHC 9.14.2 User's Guide](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/primitives.html)).

### OxCaml - or_null and Unboxed Variants

*Jane Street's OCaml fork attacks the allocation in `Some x` from two sides: a null-based option for pointer payloads, and a layout system that can describe unboxed sums.*

- **`or_null`** has constructors `This` and `Null`, and uses "an all-0, or *null*, value to denote error conditions" ([OCaml Workshop 2024](https://icfp24.sigplan.org/details/ocaml-2024-papers/8/A-Non-allocating-Option)). All-zero is free because OCaml never uses it: immediates are odd and blocks aren't at address 0. It is Rust's `Option<&T>` niche, done by hand for OCaml's uniform representation. The key step, per the abstract, is to "distinguish with-null types from no-null types". That split is what keeps `This Null` from being confused with `Null`: a payload that may itself be null is not allowed.
- **Unboxed variants** in the unboxed-types RFC are "like a C union with a tag": a new layout former `+`, so a type's layout can read `(immediate * immediate) + (float64 * bits32) + bits32 + void`, and "in memory, an unboxed variant is laid out just like an unboxed tuple" ([RFC](https://github.com/goldfirere/ocaml-rfcs/blob/unboxed-types/rfcs/unboxed-types.md)). The value-type side (products, `float64`, separability) is in [[Value Types and Flattening]].

### Dynamic Languages - Smis, NaN-Boxing and Self-Tagging

*Without static types, every value carries its own tag. The same tricks appear, now to tell integers, floats and pointers apart.*

- **Low-bit tags.** V8 distinguishes small integers (Smis) from heap pointers by the least significant bit; with pointer compression, Smis carry a 31-bit payload ([v8.dev, 2020](https://v8.dev/blog/pointer-compression)). OCaml's `2n+1` is the same idea with the bit flipped.
- **NaN-boxing** stores everything as a 64-bit double and hides pointers and integers in NaN payloads (Gudeman's "NaN encoding" in [1993](https://compilers.iecc.com/comparch/article/93-04-116)). Floats are unboxed, but "NaN/NuN-boxing puts additional run time costs on type checks and the handling of other objects".
- **Float self-tagging** uses the fact that real programs use a narrow range of exponents: a few tag values are chosen so that common floats already carry them, which "eliminates heap allocation of nearly all floating-point numbers" ([Melançon, Serrano and Feeley, OOPSLA 2025](https://arxiv.org/html/2411.16544v3)). Relative to NuN-boxing, Gambit's 4-tag variant measured 0.90x to 1.04x on float benchmarks, depending on the machine; Bigloo's variants were 1.06x to 1.34x.

These tags then steer JIT speculation: a JIT checks the tag once and specializes the code after it ([[Inline Caches and Code Patching]], [[Deoptimization and Speculation]]). The full layouts of V8, JavaScriptCore, SpiderMonkey, LuaJIT and CRuby are in [[Dynamic Value Representation]].

### Side by Side

*The same three-case type in each scheme.*

| | `Empty` | `Circle 2.0` | Where the tag is | Allocations |
|---|---|---|---|---|
| C tagged union | `{0, ?}` | `{1, 2.0}` | separate field | 0 |
| OCaml | immediate `1` | block tag 0 → boxed float | low bit, then header byte | 2 |
| Rust (`f64` payload) | tag 2, 24 bytes | tag 0 + `f64` | separate field (no niche in `f64`) | 0 |
| Swift | common no-payload tag | payload, tag 0 | added tag bits (no spare bits in `Double`) | 0 |
| GHC (boxed) | static closure, pointer tag 1 | heap constructor, pointer tag 2 | pointer low bits + info table | 1 to 2 |
| GHC unboxed sum | tag + empty slots | tag + `Double#` slot | separate word, in registers | 0 |

---

## ***Where It Is Now***

---

*As of December 2026, the encodings themselves are stable; the active work is on squeezing out the remaining tags (uninhabited variants, user-defined niches) and on bringing unboxed sums to OCaml.*

- **Rust (rustc 1.97.0, July 2026).** Niche filling covers several data-carrying variants, as the `Tok` example shows. A later PR, approved but not confirmed merged in the thread read for this note, makes niche choice use "the optimal niche selection decided in `univariant()`" instead of depending on field order ([rust-lang/rust#130508](https://github.com/rust-lang/rust/pull/130508)). Compiler-team proposal #922 would omit tags in uninhabited variants and drop the tag entirely when only one variant is inhabited, shrinking `enum Foo { A { a: u8, never: ! }, B { b: u8, never: ! } }` from two bytes to one; as of September 2026 it had a work-in-progress implementation (PR #145337) and no second ([compiler-team #922](https://github.com/rust-lang/compiler-team/issues/922)). The unstable `pattern_types` feature (nightly only) is the proposed route to niches declared on user types; its unstable-book page could not be read for this note.
- **OCaml 5.5 (June 2026).** `[@@unboxed]` still applies only to single-constructor, single-argument types ([attributes](https://ocaml.org/manual/5.5/attributes.html)); the release fixes type-checker failures "when mixing polymorphic types and unboxed constructors" ([changelog](https://ocaml.org/changelog/2026-06-19-ocaml-550)). Per-constructor unboxing (POPL 2024, [arXiv 2311.07369](https://arxiv.org/abs/2311.07369)) checks that unboxed constructors' "head shapes" are disjoint, but has not landed in mainline.
- **OxCaml.** `or_null` and the layout system are developed in Jane Street's fork; unboxed variants are specified in the RFC but whether they ship in the fork today was not confirmed for this note.
- **GHC 9.14.** Unboxed sums are unchanged from 8.2 in their rules, including separate slots for floating-point fields ([User's Guide 9.14.2](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/primitives.html)).
- **Swift.** Spare-bit packing is "still widely used", but the ABI document's flagship example no longer matches the compiler ([Swift Forums](https://forums.swift.org/t/multi-payload-enum-optimizations/65506)).
- **Dynamic languages.** Float self-tagging (OOPSLA 2025) is the newest point in the 30-year NaN-boxing versus pointer-tagging argument.

---

## ***Trade-offs & Open Problems***

---

*Every trick saves something by spending something else: decode time, ABI freedom, pointer bits or type-checker complexity.*

- **Size versus decode cost.** A niche saves bytes but turns a tag load into load, subtract, compare and select (the `kind` assembly above). When sizes are equal and the niche layout leaves no bigger niche, rustc keeps the tagged layout because it "has simpler codegen". For hot matches over cold data the bytes usually win; the opposite can happen in tight loops over small arrays.
- **Layout freedom versus ABI.** Rust's default layout is unspecified so rustc can reorder fields and use niches; `repr(C)` and FFI need a fixed one. Swift had to write its rules into a stable ABI, and its showcase example then drifted. A stable ABI freezes today's cleverness ([[Calling Conventions and ABIs]]).
- **Uniform representation versus allocation.** OCaml's one-word values make polymorphism and GC scanning simple and cost a box per data-carrying case. Unboxing needs either specialization ([[Monomorphization]]) or a kind/layout system that tells the compiler each type's shape (OxCaml layouts, GHC levity).
- **Pointer bits are contested.** Alignment gives only 2 or 3 low bits. High bits are used by hardware memory tagging and address masking (MTE, TBI, LAM; see [[Hardware Memory Safety]]) and by collectors like ZGC for color bits ([[Garbage Collection]]). A runtime that wants all of them has to choose.
- **Proving unboxing safe can diverge.** To check that unboxed constructors can't be confused, the compiler expands type definitions, which "is not necessarily normalizing in presence of recursive type definitions"; the POPL 2024 paper needed an on-the-fly non-termination check ([arXiv 2311.07369](https://arxiv.org/abs/2311.07369)).
- **Invalid values are a promise.** Niches only work if no code ever writes an invalid value. That is why producing a null `&T` or a `bool` of 2 is undefined behavior in Rust, and why interior mutability disables niches ([[Undefined Behavior and Compiler Semantics]]).
- **Big families.** Tags that fit in pointer bits stop working past 7 constructors; GHC falls back to the info table, OCaml to the header byte with a ~240-case limit.

---

## ***Resources***

---

*Primary sources first, then explainers.*

**OCaml**
- [OCaml 5.5 manual, Interfacing C with OCaml](https://ocaml.org/manual/5.5/intfc.html): the official representation of integers, constructors and polymorphic variants.
- [Real World OCaml, Memory Representation of Values](https://dev.realworldocaml.org/runtime-memory-layout.html): headers, reserved tags and the variant limit.
- [OCaml 5.5 attributes](https://ocaml.org/manual/5.5/attributes.html) and [OCaml 5.5.0 changelog](https://ocaml.org/changelog/2026-06-19-ocaml-550).
- [Chataing, Dolan, Scherer and Yallop, Unboxed data constructors (POPL 2024)](https://arxiv.org/abs/2311.07369) and the [2021 ML Workshop abstract](https://www.lix.polytechnique.fr/Labo/Gabriel.Scherer/research/constructor-unboxing/constructor-unboxing-ml-workshop-2021.pdf).
- [Unboxed types RFC (OxCaml)](https://github.com/goldfirere/ocaml-rfcs/blob/unboxed-types/rfcs/unboxed-types.md) and [A Non-allocating Option (OCaml Workshop 2024)](https://icfp24.sigplan.org/details/ocaml-2024-papers/8/A-Non-allocating-Option).

**Rust**
- [`TagEncoding` docs](https://doc.rust-lang.org/beta/nightly-rustc/rustc_abi/enum.TagEncoding.html): the niche encoding formula.
- [`enum_layout.rs`](https://doc.rust-lang.org/nightly/nightly-rustc/src/rustc_abi/layout/enum_layout.rs.html): both candidate layouts and the selection rule.
- [`NicheOptimizations`](https://doc.rust-lang.org/nightly/nightly-rustc/rustc_abi/enum.NicheOptimizations.html), [rust-lang/rust#46213](https://github.com/rust-lang/rust/issues/46213), [#130508](https://github.com/rust-lang/rust/pull/130508), [compiler-team #922](https://github.com/rust-lang/compiler-team/issues/922).

**Swift**
- [Swift ABI TypeLayout.rst](https://github.com/apple/swift/blob/master/docs/ABI/TypeLayout.rst): enum layout rules with worked bit values.
- [Swift Forums, Multi-payload enum optimizations (2023)](https://forums.swift.org/t/multi-payload-enum-optimizations/65506).

**GHC**
- [Marlow, Yakushev and Peyton Jones, Faster laziness using dynamic pointer tagging (ICFP 2007)](https://www.cs.tufts.edu/~nr/cs257/archive/simon-peyton-jones/ptr-tagging.pdf).
- [GHC commit for big-family tagging (2017)](https://mail.haskell.org/pipermail/ghc-commits/2017-December/035702.html), [GHC 9.4.1 notes](https://downloads.haskell.org/ghc/9.4.1/docs/users_guide/9.4.1-notes.html), [User's Guide on unboxed sums](https://downloads.haskell.org/ghc/latest/docs/users_guide/exts/primitives.html).

**Dynamic typing**
- [Gudeman, Representations of Dynamic Type Information (comp.compilers, 1993)](https://compilers.iecc.com/comparch/article/93-04-116).
- [V8, Pointer Compression (2020)](https://v8.dev/blog/pointer-compression).
- [Melançon, Serrano and Feeley, Float Self-Tagging (OOPSLA 2025)](https://arxiv.org/html/2411.16544v3).

---

## ***Related Notes***

---

*Where representation meets matching, layout, ABIs and memory management.*

- [[Pattern Matching Compilation]] — Turns a match into "decode tag, then switch"; this note is the "decode tag" half.
- [[Value Types and Flattening]] — Unboxing from the product side: Valhalla, Rust niches as null markers, OxCaml layouts.
- [[Data Layout Optimization]] — Why rustc reorders fields, including to expose a niche.
- [[Swift Witness Tables and Resilience]] — How Swift handles enums whose layout a client can't know.
- [[Monomorphization]] — What lets Rust give every `Option<T>` its own layout.
- [[Branch Lowering and If-Conversion]] — How the tag `switch` becomes a jump table or compare tree.
- [[Subtype Checking]] — What class-based languages do instead of tags.
- [[Calling Conventions and ABIs]] — How tagged values are passed in registers and frozen into ABIs.
- [[Garbage Collection]] — Why the GC must tell pointers from immediates, and ZGC's colored pointer bits.
- [[Undefined Behavior and Compiler Semantics]] — Why invalid values must never exist if niches are to work.
- [[Type Systems and Inference]] — Sum types, sealed hierarchies and the type theory behind them.
- [[Closure Conversion and Defunctionalization]] — Turns closures into ordinary tagged constructors.
- [[Reference Counting and Reuse]] — Reusing a constructor's cell in place when its tag changes.
- [[Inline Caches and Code Patching]] — How JITs speculate on dynamic tags.
- [[Deoptimization and Speculation]] — What happens when a speculated tag check fails.
- [[Hardware Memory Safety]] — Hardware uses of pointer high bits that compete with software tags.
- [[Coverage Checking with Guards and GADTs]] — Exhaustiveness when some constructors are impossible, the same question as uninhabited variants.
- [[Enum Dispatch]] — Using an enum of known types instead of a trait object, and what its layout costs.
- [[Dynamic Value Representation]] — Smis, NaN-boxing, flonums and self-tagging in dynamically typed runtimes.
- [[Lazy Evaluation and the STG Machine]] — Thunks, update frames, and pointer tags and tag inference as evaluatedness checks.
