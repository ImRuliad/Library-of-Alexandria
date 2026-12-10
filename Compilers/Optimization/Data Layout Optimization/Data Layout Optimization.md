---
tags:
  - compilers
  - data-layout
  - structure-splitting
  - structure-peeling
  - field-reordering
  - cache-locality
  - false-sharing
  - aos-soa
  - pgo
  - memprof
  - bolt
  - llvm
  - gcc
status: complete
sources:
  - https://cseweb.ucsd.edu/~calder/abstracts/ASPLOS-98-CCDP.html
  - https://www.microsoft.com/en-us/research/publication/cache-conscious-structure-layout-2/
  - https://ftp1.cs.wisc.edu/wwt/pldi99_cache_def.pdf
  - https://cs.utexas.edu/~mckinley/papers/oor-oopsla-2004.pdf
  - https://llvm.org/pubs/2005-05-21-PLDI-PoolAlloc.html
  - https://gcc.gnu.org/pipermail/gcc-patches/2007-July/220758.html
  - https://gcc.gnu.org/pipermail/gcc-patches/2010-June/285489.html
  - https://gcc.gnu.org/legacy-ml/gcc-patches/2011-03/msg01485.html
  - https://gcc.gnu.org/pipermail/gcc/2020-July/233239.html
  - https://LLVM.org/devmtg/2014-10/Slides/Prashanth-DLO.pdf
  - https://lists.llvm.org/pipermail/llvm-dev/2021-December/154357.html
  - https://discourse.llvm.org/t/rfc-add-a-new-structure-layout-optimization-pass/80596
  - https://discourse.llvm.org/t/rfc-profile-guided-static-data-partitioning/83744
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20251013/1754910.html
  - https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20260112/796159.html
  - https://releases.llvm.org/22.1.0/tools/lld/docs/ReleaseNotes.html
  - https://llvm.org/docs/MemPGO.html
  - https://llvm.googlesource.com/llvm-project.git/+/refs/heads/main/bolt/lib/Passes/ReorderData.cpp
  - https://llvm.org/docs/doxygen/OptimizedStructLayout_8h.html
  - https://clang.llvm.org/extra/clang-reorder-fields.html
  - https://docs.openeuler.org/en/docs/25.09/server/development/gcc/gcc_basic_performance_optimization_user_guide.html
  - https://spec.cs.miami.edu/cpu2026/flags/aocc-flags.html
  - https://rust.googlesource.com/rust/+/HEAD/compiler/rustc_abi/src/layout.rs
  - https://doc.rust-lang.org/nightly/unstable-book/compiler-flags/randomize-layout.html
  - https://go.googlesource.com/tools/+/master/go/analysis/passes/fieldalignment/fieldalignment.go
  - https://lore.kernel.org/all/b9ac3b26-fe48-46bc-8a10-89c682e71322@lunn.ch/T/
  - https://lwn.net/Articles/893856/
  - https://rgambord.github.io/c99-doc/sections/6/7/2/1/index.html
  - https://brevzin.github.io/c++/2025/05/02/soa
  - https://openjdk.org/jeps/519
  - https://www.oracle.com/java/technologies/javase/27-relnote-issues.html
created: 2026-11-29
updated: 2026-12-10
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Cache Lines and What a Load Really Costs|Cache Lines and What a Load Really Costs]]
    - [[#Alignment and Padding|Alignment and Padding]]
    - [[#Array of Structs, Struct of Arrays and the Hybrid|Array of Structs, Struct of Arrays and the Hybrid]]
    - [[#Hot Fields, Cold Fields and Affinity|Hot Fields, Cold Fields and Affinity]]
    - [[#When Is a Layout Change Legal|When Is a Layout Change Legal]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Field Reordering by Size|Field Reordering by Size]]
    - [[#Field Reordering by Affinity and by Hand|Field Reordering by Affinity and by Hand]]
    - [[#Structure Splitting and Peeling|Structure Splitting and Peeling]]
    - [[#The Legality Analysis - Why GCC's First Pass Died|The Legality Analysis - Why GCC's First Pass Died]]
    - [[#Shrinking Fields - Dead Fields and Compression|Shrinking Fields - Dead Fields and Compression]]
    - [[#Placing Static Data - BOLT and LLVM's Static Data Partitioning|Placing Static Data - BOLT and LLVM's Static Data Partitioning]]
    - [[#Placing Heap Data - Pools, Hints and Moving Collectors|Placing Heap Data - Pools, Hints and Moving Collectors]]
    - [[#False Sharing - When Fields Must Be Kept Apart|False Sharing - When Fields Must Be Kept Apart]]
    - [[#What Languages Let the Compiler Do|What Languages Let the Compiler Do]]
    - [[#Measured - Splitting, Padding and False Sharing|Measured - Splitting, Padding and False Sharing]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Data layout optimization changes where data lives, not what the code computes: which fields share a cache line, which objects sit next to each other, and which globals share a page. It matters because memory moves in 64-byte lines, so a program that needs 4 bytes from each record but stores 64-byte records pays for 16 times the traffic.*

- **Four families.** *Field reordering* changes the order of fields inside a struct (to drop padding, or to put fields used together in the same line). *Structure splitting* moves rarely used fields into a separate object reached through a pointer. *Structure peeling* breaks an array of structs into several parallel arrays (the compiler's version of array-of-structs to struct-of-arrays). *Data placement* decides where whole objects go: hot globals into a hot section, related heap objects into one pool, objects reordered by a copying collector.
- **The hard part is legality, not profitability.** C requires struct members to sit at increasing addresses in declaration order, and any cast, escaped pointer, `sizeof`, `offsetof`, file format or ABI boundary can depend on the layout. A compiler can only change a type it sees completely, so automatic splitting and peeling need whole-program analysis ([[Linking and LTO|LTO]]). GCC shipped a struct-reorg pass in 2007, disabled it in 2010 because "even its analysis phase is non-conservative", and removed it in 2011.
- **What actually ships, as of November 2026:** languages that leave layout unspecified reorder for size automatically (Rust's default representation sorts fields by alignment and places niches); vendor compilers peel structs under LTO (AMD AOCC's `-fstruct-layout=N`, openEuler GCC's `-fipa-struct-reorg`); upstream LLVM has no struct peeling, but it now partitions static data into `.hot` and `.unlikely` sections from profiles and passes hot/cold hints to the heap allocator (MemProf); BOLT reorders hot data symbols after linking; JDK 27 made 8-byte compact object headers the default.
- **Most real wins are still made by hand.** Linux's 2023 networking rework grouped `tcp_sock` fast-path fields by cache line, from 12 lines to 8, and cut CPU time per TCP round trip by roughly 35% to 44% on one AMD machine. Data-oriented designs (Zig's `MultiArrayList`, C++26 reflection-based SoA containers) give the programmer the struct-of-arrays layout without a compiler having to prove it is safe.
- **Measured here:** counting keys over 8 Mi 64-byte records took 4.8 ns per record with the key inside the record and 0.37 ns with the keys split into their own array (13x, partly from vectorization; 5.4x with vectorization off). Two threads incrementing atomic counters in the same cache line ran 6 to 8 times slower than with the counters on separate lines.

## ***The Problem***
---
*Processors fetch memory in fixed-size lines and pages, but programmers group fields by meaning, not by use. Whatever the program does not need from a line still occupies the cache, the memory bus and the TLB.*

Take a typical record:

```c
struct Rec { int key; char name[56]; int hits; };   // 64 bytes: one cache line per record
```

A loop that scans only `key` reads one 4-byte field per 64-byte line, so 94% of every line it pulls in is wasted. Calder, Krintz, John and Austin framed the issue in 1998: as the gap between processor and memory speeds widens, cache efficiency becomes a bigger part of performance, and the compiler had already learned to place *code* for the instruction cache but not *data* ([ASPLOS 1998](https://cseweb.ucsd.edu/~calder/abstracts/ASPLOS-98-CCDP.html)).

The same waste happens at every level:

| Level | Unit | Waste looks like |
|---|---|---|
| Cache | 64-byte line | Cold fields sharing a line with hot ones; padding between fields |
| TLB | 4 KiB or 2 MiB page | Hot globals scattered across pages full of cold globals |
| Heap | Allocator size class, arena | Nodes of one list interleaved with unrelated objects |
| Coherence | Cache line, shared between cores | Two counters written by different threads in one line ("false sharing") |

A compiler would like to fix these automatically. It knows every field access, and a profile can tell it which ones are hot. But a layout is also a contract: with other translation units, with the ABI, with files on disk, with code that casts pointers. The optimizer may only change it when it can prove nobody else depends on it. That proof is why automatic data layout transformations are rare in production compilers, while the same transformations done by hand are routine.

## ***Foundations***
---
*Five ideas carry the topic: how lines and pages turn one load into a block transfer, why fields get padded, the three ways to lay out a collection of records, how to decide which fields belong together, and what a compiler must prove before it moves a field.*

### Cache Lines and What a Load Really Costs

*A load brings in the whole line around the address, and keeps it only until something else needs the space. Good layout makes the rest of that line useful.*

- **Spatial locality.** Data near a recently used address is likely to be used soon. Layout creates it by putting fields that are used together in the same line.
- **Temporal locality.** Data used recently is likely to be used again. Layout protects it by keeping the hot working set small enough to stay cached.
- **Two metrics** from Chilimbi, Davidson and Larus make "good layout" measurable ([PLDI 1999](https://ftp1.cs.wisc.edu/wwt/pldi99_cache_def.pdf)): *cache block pressure*, the average number of a structure's cache blocks active in an interval (lower is better), and *cache block utilization*, the average fraction of each active block actually used (higher is better).

The [[Microarchitectural Performance Models]] note covers the latencies behind these: an L1 hit costs a few cycles, a miss to DRAM costs hundreds, and hardware prefetchers hide much of that only for regular strides.

### Alignment and Padding

*Most ABIs require each field to start at a multiple of its alignment, and the whole struct to be a multiple of its largest alignment. Declaration order therefore decides how many bytes are wasted on padding.*

Measured with GCC 13 on x86-64:

```c
struct Decl   { char tag; double weight; char flag; int count; };   // size 24
// offsets: tag 0, weight 8 (7 bytes padding before it), flag 16, count 20 (3 bytes padding)

struct Sorted { double weight; int count; char tag; char flag; };   // size 16
// offsets: weight 0, count 8, tag 12, flag 13, then 2 bytes tail padding
```

Sorting fields from largest to smallest alignment removes almost all interior padding. That is what Rust's default layout does, what openEuler GCC's `-fipa-reorder-fields` does ("arranging structure members from largest to smallest based on their size", [openEuler docs](https://docs.openeuler.org/en/docs/25.09/server/development/gcc/gcc_basic_performance_optimization_user_guide.html)), and what Go's `fieldalignment` analyzer suggests to programmers. The [[Calling Conventions and ABIs]] note covers the ABI rules that fix these sizes and alignments.

Smallest is not always fastest. LLVM's general layout helper warns that a size-minimizing order "may have a mixed impact on locality", because fields that were adjacent may end up apart ([OptimizedStructLayout.h](https://llvm.org/docs/doxygen/OptimizedStructLayout_8h.html)), and Go's analyzer says "the most compact order is not always the most efficient" ([fieldalignment.go](https://go.googlesource.com/tools/+/master/go/analysis/passes/fieldalignment/fieldalignment.go)).

### Array of Structs, Struct of Arrays and the Hybrid

*A collection of records can store each record contiguously, each field contiguously, or small blocks of each field. The choice decides which loops get dense, vectorizable access.*

| Layout | Memory picture | Good for | Bad for |
|---|---|---|---|
| **AoS** (array of structs) | `x y z id | x y z id | ...` | Code that touches a whole record at a time | Loops over one field: every line also carries the others |
| **SoA** (struct of arrays) | `x x x ... | y y y ... | z z z ...` | Loops over a few fields; [[Vectorization]] with plain unit-stride loads | Code that touches a whole record: one record spans several lines and pages |
| **AoSoA** (blocked) | `x x x x y y y y z z z z | x x x x ...` | Both, with block size equal to the vector width | Indexing is more complex |

The [[Memory Coalescing]] note shows the same choice on GPUs, where a warp's loads coalesce only if neighboring threads read neighboring addresses, so SoA is often the default there.

### Hot Fields, Cold Fields and Affinity

*Profiling answers two questions per field: how often is it used (hot or cold), and which other fields is it used with (affinity). Splitting acts on the first; reordering acts on the second.*

Chilimbi, Davidson and Larus built a *field affinity graph* per structure from an access trace: fields accessed within 100 ms of each other get an edge, weighted by how often that happens; a greedy algorithm then orders the fields to maximize what they call "configuration locality" ([PLDI 1999](https://ftp1.cs.wisc.edu/wwt/pldi99_cache_def.pdf)). A simplified form of the objective:

$$\max_{\text{layout}} \sum_{\substack{f, g \text{ in the same}\\ \text{cache block}}} A(f, g), \qquad A(f,g) = \#\{\text{intervals in which both } f \text{ and } g \text{ are accessed}\}$$

*In plain English: count how often each pair of fields is used close together in time, then pack the pairs with the highest counts into the same cache line.*

For splitting, their Java implementation marked a field cold when its access count fell below a threshold derived from the class's total accesses and field count, and only considered classes larger than 8 bytes with more than two fields.

### When Is a Layout Change Legal

*A compiler can move a field only if no code, inside or outside the program, depends on where that field is. In C and C++ that is hard to prove, because layout is observable.*

- **The language rule.** C says non-bit-field members "have addresses that increase in the order in which they are declared", and "there may be unnamed padding within a structure object, but not at its beginning" (§6.7.2.1, [C99 text](https://rgambord.github.io/c99-doc/sections/6/7/2/1/index.html)). A C compiler may reorder only when no program could tell the difference: the "as if" rule.
- **What can tell the difference:** casts between the struct type and other types or `char *`; taking the address of a field; passing the struct or a pointer to it to code the compiler cannot see (a library, a system call, an indirect call); `sizeof` and `offsetof`, which the front end folds into constants long before the optimizer runs; memory written to files or the network; debuggers that read the layout from debug info.
- **Hence whole-program analysis.** Every published automatic pass runs at link time with the whole program in view, and gives up on any type that *escapes*. The CompilerTree implementation for LLVM listed its bail-outs as casts to or from the struct type, escaped types or address-of-field, parameter types and nested structures ([LLVM Dev Meeting 2014](https://LLVM.org/devmtg/2014-10/Slides/Prashanth-DLO.pdf)).

Languages that never promised a layout (Rust's default representation, Java objects, most managed runtimes) do not have this problem for field order, which is why those are where automatic reordering is routine.

## ***How We Got Here***
---
*Research in 1998 and 1999 established cache-conscious placement, splitting and reordering. Two decades of production attempts then hit the legality wall, and the field moved toward profile-guided placement of whole objects and sections, plus layouts programmers choose themselves.*

```mermaid
timeline
    title Data layout optimization
    1998 : Calder et al. cache-conscious data placement (ASPLOS)
    1999 : Chilimbi, Hill, Larus clustering and coloring (ccmorph, ccmalloc)
         : Chilimbi, Davidson, Larus structure splitting and field reordering
    2004 : Online object reordering in a copying GC (OOPSLA)
    2005 : Lattner and Adve automatic pool allocation (PLDI)
    2007 : GCC struct-reorg peeling patch (-fipa-struct-reorg)
    2010-2011 : GCC disables, then removes struct-reorg
    2014 : CompilerTree data layout passes for LLVM (Dev Meeting)
    2019 : BOLT post-link optimizer (CGO), later with reorder-data for hot globals
    2020 : GCC LTO dead field elimination patches (not merged upstream)
    2023 : Linux networking structs regrouped by cache line
    2024 : LLVM structure layout RFC (not merged); static data partitioning RFC
    2025 : JDK 25 compact object headers; LLVM static data hotness from data access profiles
    2026 : JDK 27 compact headers on by default; Clang -fpartition-static-data-sections documented
```

| Year | Work | What it added |
|---|---|---|
| 1998 | Calder, Krintz, John, Austin, "Cache-Conscious Data Placement" ([ASPLOS](https://cseweb.ucsd.edu/~calder/abstracts/ASPLOS-98-CCDP.html)) | Profile-built temporal relationship graph to place stack, global, heap and constant data; data cache miss rate down 24% on average |
| 1999 | Chilimbi, Hill, Larus, "Cache-Conscious Structure Layout" ([PLDI](https://www.microsoft.com/en-us/research/publication/cache-conscious-structure-layout-2/)) | *Clustering* and *coloring* of linked structures; `ccmorph` reorganizes trees, `ccmalloc` places objects used together in the same block |
| 1999 | Chilimbi, Davidson, Larus, "Cache-Conscious Structure Definition" ([PLDI](https://ftp1.cs.wisc.edu/wwt/pldi99_cache_def.pdf)) | Automatic class splitting for Java (6% to 18% faster on top of co-location); field reordering advice for C via `bbcache` (2% to 3% on SQL Server) |
| 2004 | Huang, Blackburn, McKinley et al., "The Garbage Collection Advantage" ([OOPSLA](https://cs.utexas.edu/~mckinley/papers/oor-oopsla-2004.pdf)) | A copying collector that copies hot-field referents next to their parents |
| 2005 | Lattner and Adve, "Automatic Pool Allocation" ([PLDI](https://llvm.org/pubs/2005-05-21-PLDI-PoolAlloc.html)) | Pointer analysis puts each data structure instance in its own pool; 10% to 25% faster on many heap-heavy programs |
| 2007 to 2011 | GCC `ipa-struct-reorg` ([2007 patch](https://gcc.gnu.org/pipermail/gcc-patches/2007-July/220758.html), [2010 disable](https://gcc.gnu.org/pipermail/gcc-patches/2010-June/285489.html), [2011 removal](https://gcc.gnu.org/legacy-ml/gcc-patches/2011-03/msg01485.html)) | Automatic structure peeling under whole-program mode; +44% on SPEC 179.art; dropped as unsound |
| 2014 | CompilerTree, "Implementing Data Layout Optimizations in LLVM" ([slides](https://LLVM.org/devmtg/2014-10/Slides/Prashanth-DLO.pdf)) | Peeling, splitting, reordering, instance interleaving and array remapping as LLVM module passes, never upstreamed |
| 2020 | Ochoa, "LTO Dead Field Elimination" ([GCC list](https://gcc.gnu.org/pipermail/gcc/2020-July/233239.html)) | Type-escape analysis at link time plus removal of unused fields, C only |
| 2023 | Coco Li et al., networking struct reorganization ([netdev](https://lore.kernel.org/all/b9ac3b26-fe48-46bc-8a10-89c682e71322@lunn.ch/T/)) | Hand-made cache-line groups for `tcp_sock`, `net_device`, `netns_ipv4`, with documentation of every fast-path field |
| 2024 | Structure layout RFC ([LLVM Discourse](https://discourse.llvm.org/t/rfc-add-a-new-structure-layout-optimization-pass/80596)); Liu, Kumar, Li, static data partitioning RFC ([LLVM Discourse](https://discourse.llvm.org/t/rfc-profile-guided-static-data-partitioning/83744)) | The first stalled on legality; the second split static data into hot and cold sections and was merged from January 2025 |
| 2025 to 2026 | JEP 519 ([JDK 25](https://openjdk.org/jeps/519)), JEP 534 ([JDK 27](https://www.oracle.com/java/technologies/javase/27-relnote-issues.html)) | Smaller object headers in HotSpot, made the default in September 2026 |

## ***How It Works***
---
*Each transformation is a rewrite of types plus a rewrite of every access to them. The rewrite is simple; deciding when it is safe and worth it is the work.*

### Field Reordering by Size

*The cheapest layout optimization: sort fields so padding disappears. It needs no profile, and it is legal whenever the language leaves order unspecified.*

Rust does this for every struct with the default representation. In `rustc_abi`'s `layout.rs`, `layout_of_univariant` sorts fields unless the representation inhibits reordering (`repr(C)` does), using the key ([layout.rs](https://rust.googlesource.com/rust/+/HEAD/compiler/rustc_abi/src/layout.rs)):

```rust
(
    // Then place largest alignments first.
    cmp::Reverse(alignment_group_key(f)),
    // Then prioritize niche placement within alignment group ...
    niche_size_key,
    // Then among fields with equally-sized niches prefer the ones
    // closer to the start/end of the field.
    inner_niche_offset_key,
)
```

Two details matter. First, an unsized tail field stays last, so that `&Foo<T>` can be converted to `&Foo<dyn Trait>`. Second, the compiler tries placing the biggest *niche* (an invalid bit pattern, such as zero in a reference) at the start and at the end, and keeps whichever leaves more room for an enclosing `Option` or enum to store its tag. The [[Value Types and Flattening]] note covers niches in more detail, and [[Algebraic Data Type Representation]] shows how the enum layout uses them.

Where the language forbids reordering, tools do it to the source instead: `clang-reorder-fields` rewrites a struct and all its initializers (`clang-reorder-fields -record-name Foo -fields-order z,w,y,x example.c --`, [docs](https://clang.llvm.org/extra/clang-reorder-fields.html)), and Go's `fieldalignment` reports structs that would be smaller sorted. It also reports *pointer bytes*, the prefix of an object the garbage collector must scan: `struct { uint32; string }` has 16 pointer bytes, `struct { string; uint32 }` only 8 ([fieldalignment.go](https://go.googlesource.com/tools/+/master/go/analysis/passes/fieldalignment/fieldalignment.go)).

### Field Reordering by Affinity and by Hand

*For large structs, the goal is not size but which fields share a line. Tools can suggest an order; in C, people still apply it.*

Chilimbi's `bbcache` examined about 2,000 structures in Microsoft SQL Server 7.0, picked 5 active ones it was free to change, and reordering them improved TPC-C performance by 2% to 3%. Several other promising structures could not be touched because of persistent data formats and code that depended on the layout, and "bbcache's recommendations must be examined by a programmer before they can be applied to C programs" ([PLDI 1999](https://ftp1.cs.wisc.edu/wwt/pldi99_cache_def.pdf)).

The Linux kernel did the same by hand in 2023. Coco Li's series grouped fields of the hottest networking structs into *read-mostly TX*, *read-mostly TXRX*, *read-mostly RX* and *read-write* groups, with cache-line boundaries between read-mostly and read-write data so that writes do not invalidate lines other cores only read ([netdev v2 cover letter](https://lore.kernel.org/all/b9ac3b26-fe48-46bc-8a10-89c682e71322@lunn.ch/T/)):

| Struct | Fast-path cache lines before | After |
|---|---|---|
| `tcp_sock` | 12 | 8 |
| `net_device` | 12 | 4 |
| `netns_ipv4` | 4 | 2 |
| SNMP MIB counters (hot counters moved to the front of the enum) | 12 | 2 |

On an AMD machine with a 100 Gb/s NIC, CPU time per TCP round trip (neper `tcp_rr`) improved by roughly 35% to 44% for IPv4 across 1k to 30k flows; on an Intel machine with a 200 Gb/s NIC the gains were about 1% to 5%, and one configuration was 3.3% worse. Reviewers asked the obvious follow-up: how to stop later patches from silently undoing the grouping (a `pahole` check in CI was one suggestion).

### Structure Splitting and Peeling

*Splitting keeps one object but moves its cold fields behind a pointer. Peeling removes the object: each group of fields becomes its own array indexed the same way. Both shrink the hot working set.*

Splitting a linked-list node (sizes measured with GCC 13 on x86-64):

```c
// Before: 72 bytes per node, under one node per 64-byte line
struct node { long key; struct node *next; char name[48]; int visits; };

// After splitting: the hot part is 24 bytes, so about 2.7 nodes per line
struct node_cold { char name[48]; int visits; };
struct node      { long key; struct node *next; struct node_cold *cold; };
```

A traversal that compares keys now touches a third as many lines. Accesses to `name` cost an extra pointer load, and every allocation and free must handle two objects. Chilimbi's automatic Java version did this for classes where profiling showed a clear "temperature differential" between fields.

Peeling an array of particles:

```c
// Before: 48-byte records
struct particle { double x, y, z; int id; char tag[20]; } *p;   // p[i].x

// After peeling: two parallel arrays, 24 bytes each, same index
struct particle_pos  { double x, y, z; }      *pos;            // pos[i].x
struct particle_meta { int id; char tag[20]; } *meta;          // meta[i].id
```

In LLVM IR the rewrite is mostly a change of the element type in each address computation. Clang 18 at `-O1` emits, for a loop summing `x` (illustrative: the right-hand side is what a peeling pass would have to produce, here obtained by compiling the peeled source):

```llvm
; before: stride 48 bytes
%9 = getelementptr inbounds %struct.particle, ptr %0, i64 %7
; after peeling: stride 24 bytes
%9 = getelementptr inbounds %struct.particle_pos, ptr %0, i64 %7
```

The pass must also replace the one `malloc` of `n * 48` bytes with allocations for each new array, rewrite every other access, and update `memcpy`s and frees. GCC's 2007 implementation supported only the built-in `malloc`, chose groups with a frequency model from profile data or static branch prediction, and peeled completely when it had neither ([gcc-patches](https://gcc.gnu.org/pipermail/gcc-patches/2007-July/220758.html)).

The CompilerTree passes added two relatives ([slides](https://LLVM.org/devmtg/2014-10/Slides/Prashanth-DLO.pdf)): *instance interleaving*, the full array-of-structs to struct-of-arrays conversion, and *array remapping*, which regroups a strided access pattern like `A[i + const]` into contiguous runs using

$$\mathrm{remap}(i) = (i \bmod G)\cdot N_G + \lfloor i / G \rfloor$$

*In plain English: with $G$ elements per group and $N_G$ groups, element $i$ moves next to the elements at the same position in the other groups, so a loop that visited them with a stride now walks memory sequentially.*

The slides reported "significant" gains on SPEC's libquantum (splitting and peeling), mcf (array copy and instance interleaving) and lbm (array remapping), without numbers.

### The Legality Analysis - Why GCC's First Pass Died

*Every automatic pass relies on a type escape analysis: find the types whose every use the compiler can see and rewrite. Getting that analysis exactly right in C is the reason most attempts never shipped.*

The pipeline every implementation follows:

```mermaid
flowchart LR
    A["Whole program IR (LTO)"] --> B["Type escape analysis: which struct types are fully visible?"]
    B --> C["Profile or static estimate: field hotness and affinity"]
    C --> D["Choose transform per type: reorder, split, peel, drop dead fields"]
    D --> E["Create new types"]
    E --> F["Rewrite allocations, address computations, copies, frees"]
    F --> G["Fix debug info"]
    B -- "escapes: cast, address taken, external call, varargs" --> X[Leave type alone]
```

GCC's history shows what goes wrong. The 2007 peeling patch relied on `ipa-type-escape` and handled accesses through both pointers and array references ([gcc-patches, 2007](https://gcc.gnu.org/pipermail/gcc-patches/2007-July/220758.html)). In June 2010 Richard Guenther disabled it: "I tried to fix it up, but even its analysis phase is non-conservative" ([gcc-patches, 2010](https://gcc.gnu.org/pipermail/gcc-patches/2010-June/285489.html)). In March 2011 he removed both passes, noting it had "been un-enableable on the 4.6 branch for half a year now", and kept `-fipa-struct-reorg` as a no-op flag ([gcc-patches, 2011](https://gcc.gnu.org/legacy-ml/gcc-patches/2011-03/msg01485.html)).

In LLVM the problem got harder after the move to *opaque pointers*: IR pointers no longer carry the type they point to, so "which accesses touch `struct particle`" has to be reconstructed. The 2024 structure layout RFC therefore proposed to follow *allocations* rather than types, accepting an allocation only when all its address computations used consistent strides and access sizes. Reviewers raised escape analysis, alias analysis, debug info and ABI concerns, suggested restricting it to internal-linkage code at LTO time, and asked for benchmark numbers; Johannes Doerfert noted that allocations in LLVM IR carry no meaningful type and pointed to the Attributor's `AAPointerInfo` for tracking uses ([LLVM Discourse, August 2024](https://discourse.llvm.org/t/rfc-add-a-new-structure-layout-optimization-pass/80596)). The pass was not merged. A 2021 llvm-dev question summed up the state: "such optimizations have not been implemented in LLVM" ([llvm-dev](https://lists.llvm.org/pipermail/llvm-dev/2021-December/154357.html)). See [[Pointer and Alias Analysis]] and [[Escape Analysis]] for the analyses these passes lean on.

### Shrinking Fields - Dead Fields and Compression

*If a field is never read, it can be deleted; if its values always fit in fewer bits, it can be narrowed. Both make every instance smaller, with the same legality requirements as reordering.*

- **Dead field elimination.** Erick Ochoa's 2020 GCC patches analysed "non-escaping structs for fields that are not used in the linking unit" at link time and deleted them. Limits listed by the author: it only worked with `-flto-partition=none`, was not yet safe with `-fipa-sra`, supported only C, and could not change `sizeof()` and `offsetof()` results the front end had already computed ([GCC list, July 2020](https://gcc.gnu.org/pipermail/gcc/2020-July/233239.html)). It was not merged upstream.
- **Field compression.** AMD AOCC's `-fstruct-layout=N` "analyzes the whole program to determine if the structures in the code can be peeled", from level 1 (least aggressive) to 7; levels 4 and 5 add "safe compression of 64-bit integer fields to 32-bit integer fields", levels 6 and 7 compression to 16 bits, and it is "effective only under flto" ([AOCC flags description](https://spec.cs.miami.edu/cpu2026/flags/aocc-flags.html)). openEuler's GCC has static (`-fipa-struct-sfc`) and dynamic (`-fipa-struct-dfc`, which "dynamically compress[es] structure members by cloning the program path") compression on top of its struct-reorg pass ([openEuler docs](https://docs.openeuler.org/en/docs/25.09/server/development/gcc/gcc_basic_performance_optimization_user_guide.html)). Dynamic compression needs a runtime check that values still fit, and a fallback path when they do not, much like [[Deoptimization and Speculation|speculation]] in a JIT.

### Placing Static Data - BOLT and LLVM's Static Data Partitioning

*Globals, constants and jump tables are laid out by the compiler and linker, so their order is free to change. Grouping the hot ones means fewer cache lines and fewer TLB entries for the working set.*

This is the data twin of hot/cold code splitting in [[Code Layout]].

**BOLT's `-reorder-data`** works on the final binary. It reads a memory-access profile, credits each sampled load to the data symbol it hits, and moves hot symbols of the named sections (`default` means `.rodata`, `.data` and `.bss`) into a new `<name>.hot` section, renaming the original to `.bolt.org<name>`. `-reorder-data-algo=count` sorts by access count divided by size ("sort hot data by read counts"); `funcs` sorts by the execution counts of the hot functions that use each symbol. It needs relocations and skips jump tables and symbols it cannot move ([ReorderData.cpp](https://llvm.googlesource.com/llvm-project.git/+/refs/heads/main/bolt/lib/Passes/ReorderData.cpp)).

**LLVM's static data partitioning** does it in the compiler. Mingming Liu, Snehasish Kumar and David Xinliang Li proposed it in December 2024 ([RFC](https://discourse.llvm.org/t/rfc-profile-guided-static-data-partitioning/83744)):

| Kind of static data | Where its hotness comes from |
|---|---|
| Module-internal: jump tables, constant pools, internal globals | Ordinary [[Profile-Guided Optimization|PGO]] counters on the code that uses them |
| Named, stable symbols: vtables, RTTI, named globals | A *data access profile* (sampled loads, symbolized), stored in the MemProf profile |
| Unnamed data such as LTO-externalized string literals | Matched by source location (planned) |

A `.rodata` prototype showed a 0.3% throughput gain on a large internal benchmark, and the authors measured that un-symbolizable data accounts for about 30% of accesses to read-only data. The first patch landed in January 2025. In October 2025 the pass learned to combine both hotness sources: if either says hot, the global is hot; it is cold only if both say cold ([commit 1cec6be](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20251013/1754910.html)). As of January 2026 the Clang driver option is `-fpartition-static-data-sections`, which emits `.hot` and `.unlikely` section prefixes, paired with `-Wl,-z,keep-data-section-prefix` in LLD ([cfe-commits](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20260112/796159.html)); LLD 22 recognizes `.data.rel.ro.hot` and `.data.rel.ro.unlikely` as RELRO sections "allowing profile-guided static data partitioning" ([LLD 22.1.0 release notes](https://releases.llvm.org/22.1.0/tools/lld/docs/ReleaseNotes.html)).

### Placing Heap Data - Pools, Hints and Moving Collectors

*Heap objects get their addresses at run time, so the compiler influences their layout indirectly: by choosing which allocator or pool to call, or, in a managed runtime, by letting the collector move them.*

- **Pools.** Lattner and Adve's automatic pool allocation used a context-sensitive pointer analysis to give each data structure instance its own pool, so a list's nodes sit together instead of interleaved with everything else. Heap-intensive programs ran 10% to 25% faster in many cases, about 2x in two, and over 10x in two small benchmarks ([PLDI 2005](https://llvm.org/pubs/2005-05-21-PLDI-PoolAlloc.html)). The [[Arena and Bump Allocators]] and [[Region-Based Memory Management]] notes cover programmer-directed versions of the same idea.
- **Hot/cold allocation hints (MemProf).** LLVM's memory profiler attributes access counts and lifetimes to each allocation's full calling context, classifies allocations as cold, hot or not cold, and passes an 8-bit hint to a compatible `operator new` (tcmalloc): 1 for cold, 128 for not cold, 222 for ambiguous, 254 for hot. When one allocation wrapper serves both hot and cold callers, ThinLTO or full LTO can "clone `allocate` into two versions: one for the hot path and one for the cold path" ([MemPGO docs](https://llvm.org/docs/MemPGO.html)). The allocator then keeps cold objects away from hot ones. See [[Memory Allocators]] for size classes and arenas.
- **Copying collectors.** A collector that moves objects chooses their order for free. Huang, Blackburn, McKinley and colleagues' *online object reordering* had the JIT mark fields of hot methods as hot, then copied the objects those fields point to next to their parents. It "matches or improves upon the best static order", with overhead "on average negligible and always less than 2%"; static orders alone varied by up to 25% on one benchmark ([OOPSLA 2004](https://cs.utexas.edu/~mckinley/papers/oor-oopsla-2004.pdf)). See [[Garbage Collection]].
- **Smaller headers.** Every Java object starts with a header, so its size is a layout cost on every object. JEP 519 made compact object headers a product feature in JDK 25; in one setting SPECjbb2015 used "22% less heap space and 8% less CPU time" ([JEP 519](https://openjdk.org/jeps/519)). JDK 27, released September 2026, made them the default (JEP 534, [release notes](https://www.oracle.com/java/technologies/javase/27-relnote-issues.html)).

### False Sharing - When Fields Must Be Kept Apart

*Packing data together is right for one thread and can be wrong for several. If two cores write different fields in the same line, the line bounces between their caches on every write.*

Cache coherence works per line, so a write to one field invalidates the whole line in every other core's cache. Two independent counters in one line behave like one contended counter. Go's `fieldalignment` warns that its suggested compact order may in rare cases put "two variables each updated by its own goroutine" in "the same CPU cache line", causing "false sharing" ([fieldalignment.go](https://go.googlesource.com/tools/+/master/go/analysis/passes/fieldalignment/fieldalignment.go)). The fix is the opposite of compaction: pad or align write-heavy per-thread fields to their own line, as the kernel's read-mostly versus read-write groups do. The [[Lock-Free Data Structures and Memory Ordering]] and [[Concurrency Memory Models]] notes cover the coherence side. A runtime's own metadata can suffer too: HotSpot's one-element `secondary_super_cache` shared a line with the array read on every interface check, and Netflix measured almost 3x the cycles per instruction on the affected nodes ([[Subtype Checking]]).

Automatic layout passes generally do not model this, which is one more reason they restrict themselves to single-threaded hot loops or leave the decision to people. BOLT's `ReorderData.cpp` carries a TODO noting that writable data should avoid sharing cache lines unless it is used at the same time ([ReorderData.cpp](https://llvm.googlesource.com/llvm-project.git/+/refs/heads/main/bolt/lib/Passes/ReorderData.cpp)).

### What Languages Let the Compiler Do

*How much freedom the compiler has is a language design decision, made before any optimizer runs.*

| Language | Field order | Notes |
|---|---|---|
| C | Fixed by declaration order | Only an LTO pass that proves no one can observe the layout may change it |
| Rust | Unspecified for the default representation; `repr(C)` fixes it | Sorted by alignment with niche placement; `-Zrandomize-layout` instead shuffles fields "pseudorandomly ... within the degrees of freedom provided by the largely unspecified default representation" to catch code that depends on layout ([unstable book](https://doc.rust-lang.org/nightly/unstable-book/compiler-flags/randomize-layout.html)) |
| Java (HotSpot) | Chosen by the JVM | Fields are laid out by the VM; value classes in [[Value Types and Flattening]] go further and inline whole objects |
| Go | Declaration order | The compiler does not reorder; the `fieldalignment` analyzer advises |
| Zig, C++26 | Programmer picks SoA through a library | Zig's `MultiArrayList` stores each field in its own chunk of one allocation; Barry Revzin built a C++26 reflection `SoaVector<T>` in under 100 lines using `define_aggregate` and `nonstatic_data_members_of` ([blog, May 2025](https://brevzin.github.io/c++/2025/05/02/soa)) |

Layout randomization is the security mirror image: the Linux kernel's `randstruct` shuffles the fields of marked structs per build so that exploits cannot rely on fixed offsets, first through a GCC plugin and, since 2022, through Clang's own structure layout randomization ([LWN](https://lwn.net/Articles/893856/)). It shows the same freedom used to make layouts *unpredictable* rather than faster.

### Measured - Splitting, Padding and False Sharing

*Three small C programs, GCC 13.3 at `-O2`, on a 4-vCPU Intel Xeon cloud VM at 2.3 GHz. The scan timings are the best of 7 repetitions in each of two runs; the false sharing timings are three separate runs. They show the size of the effects, not a benchmark of any compiler pass; treat the numbers as indicative.*

| Experiment | Layout A | Layout B | Ratio |
|---|---|---|---|
| Count keys `< 0` over 8 Mi records | Key inside a 64-byte record: 4.83 to 4.90 ns per record | Keys in their own `int` array (hot/cold split): 0.37 to 0.39 ns | About 13x |
| Same, with `-fno-tree-vectorize` | 3.92 to 4.89 ns | 0.72 to 0.90 ns | About 5.4x |
| Struct size, `{char; double; char; int}` | Declaration order: 24 bytes | Sorted by alignment: 16 bytes | 1.5x smaller |
| Two threads, 50 M relaxed atomic increments each | Counters in one 16-byte struct: 1.76 to 2.01 s | Each counter on its own 64-byte line: 0.26 to 0.30 s | About 6 to 8x |

The split layout reads 32 MiB of keys instead of 512 MiB of records, and its unit-stride `int` loop is also something GCC vectorizes, which is why the gap grows from 5.4x to 13x: layout and [[Vectorization]] compound. A plain (non-atomic) `volatile` increment showed no false sharing penalty on this machine, likely because the core forwarded stores locally; the atomic version is the realistic case for shared counters.

## ***Where It Is Now***
---
*As of November 2026: automatic struct transformations exist in vendor compilers under whole-program LTO, upstream LLVM and GCC have none, and the active upstream work is profile-guided placement of static data and heap allocations.*

| Toolchain | What it does with data layout (as of November 2026) |
|---|---|
| **Upstream LLVM / Clang** | No struct splitting or peeling (the August 2024 RFC was not merged). Static data partitioning into `.hot` and `.unlikely` sections from PGO counters and data access profiles, exposed as `-fpartition-static-data-sections` (documented January 2026). MemProf hot/cold allocation hints with context cloning under LTO. |
| **BOLT** | `-reorder-data` moves hot data symbols into a `.hot` section using sampled memory profiles; in-place reordering is not yet supported. |
| **Upstream GCC** | No struct reorganization since 2011, when `-fipa-struct-reorg` was kept only as a no-op flag. The 2020 dead-field-elimination patches were not merged. |
| **openEuler GCC** (Huawei, documented for openEuler 25.09) | `-fipa-struct-reorg`, `-fipa-reorder-fields`, `-fipa-struct-sfc`, `-fipa-struct-dfc`, all requiring `-O3 -flto -flto-partition=one`. |
| **AMD AOCC** | `-fstruct-layout=1..7` structure peeling and integer field compression under LTO, plus single-dimensional array layout transforms. |
| **Rust** | Default representation reorders fields by alignment and niche; `-Zrandomize-layout` (nightly) for testing layout assumptions. |
| **HotSpot** | Compact object headers default in JDK 27 (September 2026); value classes (JEP 401) in preview in the JDK 28 mainline, covered in [[Value Types and Flattening]]. |
| **Linux kernel** | Hand-maintained cache-line groups for core networking structs since 2023, with per-field documentation under `Documentation/networking/net_cachelines/`. |

Two trends stand out. First, the profiling infrastructure that made code layout routine at scale ([[Profile-Guided Optimization]], sampled hardware events, [[Linking and LTO|LTO]]) is now being pointed at data, starting with the easy case: data whose layout no one can observe, like section placement and allocator choice. Second, where struct layout itself changes, it increasingly happens because a language left it unspecified (Rust, managed runtimes) or a programmer asked for it through a library (Zig, C++26 reflection), not because a C compiler proved it safe.

## ***Trade-offs & Open Problems***
---
*Every layout is a bet on an access pattern. The open problems are proving a change safe in languages that expose layout, and choosing a layout that stays good as access patterns change.*

| Trade-off | One side | Other side |
|---|---|---|
| Compact versus fast | Sorting by size minimizes memory | Fields used together may end up in different lines |
| Splitting | Hot part shrinks | Every cold access pays a pointer load; two allocations per object |
| SoA versus AoS | Dense single-field loops, easy vectorization | Whole-record access touches several lines and pages; more pointers to manage |
| Packing versus false sharing | Fewer lines for one thread | Lines bounce between cores when different threads write neighbors |
| Automatic versus manual | Applies everywhere, keeps up with code changes | Must prove legality; often gives up on any escaping type |
| One layout per type | Simple and predictable | Different phases or inputs want different layouts |

Open problems:

- **Legality without types.** With opaque pointers, LLVM IR no longer says which struct an access belongs to. Allocation-based analyses (the 2024 RFC, the Attributor's per-byte `AAPointerInfo`) and front-end metadata for types and fields were both suggested; none is upstream.
- **Debug info and tooling.** Debuggers, crash dumps and profilers read layouts from DWARF; a pass that splits or peels a struct must describe the new layout or the program becomes undebuggable. Reviewers raised this for every LLVM proposal.
- **Separate compilation.** Libraries, plugins and system calls see the original layout, so only types private to an LTO unit can change. Whole-program assumptions break with dynamic loading.
- **Keeping manual layouts correct.** The kernel's cache-line groups are documented and partly checked, but reviewers still asked how to keep later patches from undoing them. Assertions on offsets and `pahole` checks help; nothing enforces "these fields are hot".
- **Multithreaded profitability.** Few automatic models account for false sharing or read-mostly versus read-write separation, which is where the kernel found its gains.
- **Adaptive layout.** Copying collectors can re-layout objects as the program runs; ahead-of-time compilers cannot. Dynamic field compression (openEuler `-fipa-struct-dfc`) is one step toward choosing layouts at run time, with a guard and a fallback path.

## ***Resources***
---
*Start with Chilimbi, Davidson and Larus for splitting and reordering, and Calder et al. for placement. For the legality wall, read the GCC disable and removal emails and the 2024 LLVM RFC thread. For current practice, read the static data partitioning RFC and the MemPGO docs, then the kernel's networking cover letter for what careful manual layout buys.*

**Papers**
- [Cache-Conscious Data Placement](https://cseweb.ucsd.edu/~calder/abstracts/ASPLOS-98-CCDP.html): Calder, Krintz, John, Austin, ASPLOS 1998.
- [Cache-Conscious Structure Layout](https://www.microsoft.com/en-us/research/publication/cache-conscious-structure-layout-2/): Chilimbi, Hill, Larus, PLDI 1999.
- [Cache-Conscious Structure Definition](https://ftp1.cs.wisc.edu/wwt/pldi99_cache_def.pdf): Chilimbi, Davidson, Larus, PLDI 1999.
- [The Garbage Collection Advantage: Improving Program Locality](https://cs.utexas.edu/~mckinley/papers/oor-oopsla-2004.pdf): Huang, Blackburn, McKinley et al., OOPSLA 2004.
- [Automatic Pool Allocation](https://llvm.org/pubs/2005-05-21-PLDI-PoolAlloc.html): Lattner and Adve, PLDI 2005.

**Compiler threads, talks and docs**
- GCC: [struct-reorg peeling patch](https://gcc.gnu.org/pipermail/gcc-patches/2007-July/220758.html) (2007), [disable](https://gcc.gnu.org/pipermail/gcc-patches/2010-June/285489.html) (2010), [removal](https://gcc.gnu.org/legacy-ml/gcc-patches/2011-03/msg01485.html) (2011), [LTO Dead Field Elimination](https://gcc.gnu.org/pipermail/gcc/2020-July/233239.html) (2020).
- LLVM: [Implementing Data Layout Optimizations in LLVM](https://LLVM.org/devmtg/2014-10/Slides/Prashanth-DLO.pdf) (Dev Meeting 2014), [structure transformations question](https://lists.llvm.org/pipermail/llvm-dev/2021-December/154357.html) (2021), [structure layout optimization RFC](https://discourse.llvm.org/t/rfc-add-a-new-structure-layout-optimization-pass/80596) (2024), [profile-guided static data partitioning RFC](https://discourse.llvm.org/t/rfc-profile-guided-static-data-partitioning/83744) (2024), [hotness reconciliation commit](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20251013/1754910.html) (2025), [Clang option docs](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20260112/796159.html) (2026), [MemPGO](https://llvm.org/docs/MemPGO.html), [OptimizedStructLayout.h](https://llvm.org/docs/doxygen/OptimizedStructLayout_8h.html), [clang-reorder-fields](https://clang.llvm.org/extra/clang-reorder-fields.html), [LLD 22.1.0 release notes](https://releases.llvm.org/22.1.0/tools/lld/docs/ReleaseNotes.html).
- BOLT: [ReorderData.cpp](https://llvm.googlesource.com/llvm-project.git/+/refs/heads/main/bolt/lib/Passes/ReorderData.cpp).
- Vendor compilers: [openEuler GCC performance guide](https://docs.openeuler.org/en/docs/25.09/server/development/gcc/gcc_basic_performance_optimization_user_guide.html), [AOCC flags description](https://spec.cs.miami.edu/cpu2026/flags/aocc-flags.html).

**Languages and runtimes**
- Rust: [layout.rs](https://rust.googlesource.com/rust/+/HEAD/compiler/rustc_abi/src/layout.rs), [`-Zrandomize-layout`](https://doc.rust-lang.org/nightly/unstable-book/compiler-flags/randomize-layout.html).
- Go: [fieldalignment](https://go.googlesource.com/tools/+/master/go/analysis/passes/fieldalignment/fieldalignment.go).
- C: [§6.7.2.1 structure and union specifiers](https://rgambord.github.io/c99-doc/sections/6/7/2/1/index.html).
- C++26 and Zig: Barry Revzin, [Implementing a Struct of Arrays](https://brevzin.github.io/c++/2025/05/02/soa).
- Java: [JEP 519](https://openjdk.org/jeps/519), [JDK 27 release notes](https://www.oracle.com/java/technologies/javase/27-relnote-issues.html).

**Kernel practice**
- [Analyze and Reorganize core Networking Structs to optimize cacheline consumption](https://lore.kernel.org/all/b9ac3b26-fe48-46bc-8a10-89c682e71322@lunn.ch/T/), Coco Li et al., netdev, 2023.
- [randstruct with Clang](https://lwn.net/Articles/893856/), LWN, 2022.

## ***Related Notes***
---
*The code-side twin of this note, the analyses that decide legality, the runtimes that move objects, and the hardware that sets the cost.*

- [[Algebraic Data Type Representation]] — How rustc uses the niche that field ordering exposes to store enum tags.
- [[Code Layout]] — The same hot/cold and ordering ideas applied to code; BOLT and Propeller.
- [[Profile-Guided Optimization]] — Where the hotness of fields, globals and allocations comes from.
- [[Linking and LTO]] — Whole-program visibility, the precondition for any automatic struct transformation.
- [[Pointer and Alias Analysis]] — Proving which accesses touch which type, and whether a type escapes.
- [[Escape Analysis]] — Scalar replacement, the per-object cousin of splitting.
- [[Value Types and Flattening]] — Inlining whole objects into their containers; Rust niches.
- [[Calling Conventions and ABIs]] — The ABI rules that fix sizes, alignments and layouts across boundaries.
- [[Vectorization]] — Why struct-of-arrays layouts vectorize and arrays of structs often do not.
- [[Loop Optimizations]] — Tiling and interchange change access order; layout changes the data instead.
- [[Microarchitectural Performance Models]] — Cache and TLB costs that layout decisions trade.
- [[Garbage Collection]] — Copying collectors that reorder objects as a side effect.
- [[Arena and Bump Allocators]] — Programmer-controlled placement of related objects.
- [[Region-Based Memory Management]] — Pools and regions as a language feature.
- [[Memory Allocators]] — Size classes and arenas, where MemProf's hints land.
- [[Lock-Free Data Structures and Memory Ordering]] — False sharing and padding for concurrent data.
- [[Concurrency Memory Models]] — What cache coherence guarantees per line.
- [[Virtual Memory and Paging]] — Pages and TLBs, the reason hot data is grouped by page.
- [[NUMA]] — Placement across memory nodes, the next level up.
- [[Memory Coalescing]] — The GPU version of the AoS versus SoA choice.
- [[Data-Oriented Compiler Design]] — Planned: compilers that use SoA layouts for their own IRs.
- [[Software Prefetching]] — Planned: hiding latency when layout cannot remove it.
- [[Pointer Compression]] — Planned: shrinking pointer fields, the runtime cousin of field compression.
- [[LLVM]] — Where MemProf and static data partitioning live.
- [[Subtype Checking]] — A false-sharing case study in runtime metadata: HotSpot's secondary super cache.
