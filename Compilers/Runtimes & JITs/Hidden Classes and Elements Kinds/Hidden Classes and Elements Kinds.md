---
tags:
  - compilers
  - runtimes
  - jit
  - hidden-classes
  - object-layout
  - shapes
  - elements-kinds
  - javascript
  - v8
  - javascriptcore
  - spidermonkey
  - cpython
  - self
status: complete
sources:
  - https://bibliography.selflanguage.org/implementation.html
  - https://people.cs.umass.edu/~emery/classes/cmpsci710-spring2003/p146-chambers.pdf
  - https://v8.dev/docs/hidden-classes
  - https://v8.dev/blog/fast-properties
  - https://v8.dev/blog/elements-kinds
  - https://chromium.googlesource.com/v8/v8.git/+/main/docs/objects/fields-and-elements.md
  - https://v8.dev/blog/react-cliff
  - https://v8.dev/blog/slack-tracking
  - https://v8.dev/blog/faster-class-features
  - https://v8.dev/blog/static-roots
  - https://v8.dev/blog/json-stringify
  - https://mathiasbynens.be/notes/shapes-ics
  - https://webkit.org/blog/7846
  - https://webkit.org/blog/10298/inline-caching-delete/
  - https://webkit.org/?p=10308
  - https://opensource.apple.com/source/JavaScriptCore/JavaScriptCore-7606.4.5/runtime/IndexingType.h.auto.html
  - https://arai.searchfox.org/firefox-main/source/js/src/vm/Shape.h
  - https://searchfox.org/firefox-main/source/js/src/vm/PropMap.h
  - https://bugzilla.mozilla.org/show_bug.cgi?id=reshape
  - https://spidermonkey.dev/blog/2021/07/19/newsletter-firefox-90-91.html
  - https://peps.python.org/pep-0412/
  - https://raw.githubusercontent.com/python/cpython/main/Objects/object_layout.md
  - https://github.com/tc39/proposal-structs
created: 2026-12-12
updated: 2026-12-12
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Self's Maps|Self's Maps]]
    - [[#What a Hidden Class Records|What a Hidden Class Records]]
    - [[#Transition Trees|Transition Trees]]
    - [[#Why Everything Only Widens|Why Everything Only Widens]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#V8 - Maps, Descriptor Arrays and Slack Tracking|V8 - Maps, Descriptor Arrays and Slack Tracking]]
    - [[#V8 - Field Representations and Map Deprecation|V8 - Field Representations and Map Deprecation]]
    - [[#V8 - Elements Kinds|V8 - Elements Kinds]]
    - [[#Dictionary Mode|Dictionary Mode]]
    - [[#JavaScriptCore - Structures, Butterflies and Watchpoints|JavaScriptCore - Structures, Butterflies and Watchpoints]]
    - [[#SpiderMonkey - Shapes and Property Maps|SpiderMonkey - Shapes and Property Maps]]
    - [[#CPython - Shared Keys and Inline Values|CPython - Shared Keys and Inline Values]]
    - [[#What the JIT Does With a Hidden Class|What the JIT Does With a Hidden Class]]
    - [[#Side by Side|Side by Side]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***

---

*JavaScript objects behave like hash tables, but engines store them like C structs by giving every object a hidden "class" that it never asked for. Knowing how that hidden class is built, widened and thrown away explains most of the object and array performance cliffs in a dynamic-language runtime.*

- **One idea, four names.** A *hidden class* records an object's property names, attributes and slot offsets, but not its values. V8 calls it a *map*, JavaScriptCore a *structure*, SpiderMonkey a *shape*; Self invented it as a *map* in 1989 ([Meurer and Bynens, 2018](https://mathiasbynens.be/notes/shapes-ics); [Chambers, Ungar and Lee, OOPSLA 1989](https://bibliography.selflanguage.org/implementation.html)).
- **Objects built the same way share one.** Adding a property moves an object along a *transition tree*, so objects that gain the same properties in the same order end at the same hidden class. That turns `p.x` into "compare the hidden class, load at a fixed offset" ([[Inline Caches and Code Patching]]).
- **Hidden classes also carry types.** V8 records, per field, a *representation* (None, Smi, Double, HeapObject, Tagged), whether the field has ever changed, and sometimes the class of what it holds. Arrays get an *elements kind* such as `PACKED_SMI_ELEMENTS` or `HOLEY_DOUBLE_ELEMENTS` ([V8 docs](https://chromium.googlesource.com/v8/v8.git/+/main/docs/objects/fields-and-elements.md)).
- **All of it only widens.** Smi becomes Double becomes Tagged; packed becomes holey; an array never goes back. One-way lattices make the information safe for a JIT to rely on, at the price of cliffs: one `-0` or `NaN` turns an integer array into a float array for good ([Bynens, 2017](https://v8.dev/blog/elements-kinds)).
- **Widening a field can retire whole subtrees.** V8 *deprecates* the old maps and migrates each object lazily the next time it is touched. A bad interaction with `Object.preventExtensions` made React's fiber nodes spray thousands of orphan maps until V8 v7.4 fixed it ([Meurer and Bynens, 2019](https://v8.dev/blog/react-cliff)).
- **The escape hatch is dictionary mode.** Deleting properties, adding very many, or churning shapes makes the object carry its own hash table, which caches cannot key on ([V8 docs](https://chromium.googlesource.com/v8/v8.git/+/main/docs/objects/fields-and-elements.md)).
- **Late 2026:** the design is mature and still earning wins: V8 marks hidden classes "fast-json-iterable" to double `JSON.stringify` speed (2025), CPython stores attribute values inline in the object (3.13, widened in 3.14), and the TC39 structs proposal (Stage 2) would give JavaScript objects whose shape can never change.

## ***The Problem***

---

*The language says an object is a mutable map from strings to values with per-property attributes. Implemented literally, every property read is a hash lookup and every object carries its own table of keys.*

```js
function Point(x, y) { this.x = x; this.y = y; }
const pts = [];
for (let i = 0; i < 1e6; i++) pts.push(new Point(i, i + 1));
let s = 0;
for (const p of pts) s += p.x;
```

Read literally, this program builds a million small hash tables, each holding the strings `"x"` and `"y"` plus the attribute bits `[[Writable]]`, `[[Enumerable]]` and `[[Configurable]]` for each ([Meurer and Bynens, 2018](https://mathiasbynens.be/notes/shapes-ics)), and the loop does a million hash lookups for `"x"`. Three costs follow:

| Cost | Literal implementation | What a hidden class buys |
|---|---|---|
| **Memory** | Keys and attributes repeated in every object | Stored once in the shared hidden class; each object keeps only values |
| **Property access** | Hash the name, probe a table, check attributes | Compare one pointer, load at a fixed offset |
| **Optimization** | The compiler knows nothing about an object's layout | The hidden class is a type the JIT can test once and rely on |

Arrays have the same problem one level down. A JavaScript array may hold anything, have holes that fall through to the prototype chain, and grow without bound; a loop over it wants a plain contiguous buffer of machine integers or doubles. *Elements kinds* are the hidden-class answer for that half.

## ***Foundations***

---

*The trick is to notice that objects which are not formally of one class are still almost always built the same way, record that shared structure once, and track how it changes as a small set of one-way transitions.*

### Self's Maps

*Self had no classes at all, so its implementers had to invent them behind the programmer's back. Everything JavaScript engines do starts here.*

In Self every object defines its own slots, and objects are made by cloning prototypes. In principle every object could be unique; in practice most objects are cloned from a common prototype and stay "struck from the same mold". Chambers and Ungar call such a group a *clone family* and give it a shared, immutable **map** ([Chambers and Ungar, PLDI 1989](https://people.cs.umass.edu/~emery/classes/cmpsci710-spring2003/p146-chambers.pdf)):

- For each slot, the map records its name, whether it is a parent slot, and either its **offset** in the object (assignable slots) or its **contents** (constant slots such as methods).
- The object itself holds only "the contents of the object's assignable slots" plus a pointer to its map.
- Maps are immutable so they can be shared. Changing an object's format gives it a new map and starts a new clone family.

The OOPSLA 1989 paper puts the purpose in one line: the system "uses implementation-level maps to transparently group objects cloned from the same prototype" ([Chambers, Ungar and Lee, 1989](https://bibliography.selflanguage.org/implementation.html)). The PLDI paper's conclusion: "Maps enable prototype-based languages to be as space-efficient as class-based ones", and they double as compile-time types, since a send whose receiver map is known can be looked up in the map at compile time, bound statically and inlined ([[Inlining]], [[Virtual and Interface Dispatch]]).

### What a Hidden Class Records

*A modern hidden class is a compact description of everything about an object except its values, and every engine draws the line between "shape" and "contents" in the same place.*

| Recorded in the hidden class | Stored in the object |
|---|---|
| Property names, attributes and slot offsets (in V8, the *descriptor array*) | Property values |
| Prototype | Indexed elements (pointer to a separate backing store) |
| Number of in-object slots | Out-of-object property values (pointer to a backing store) |
| Per-field representation, constness and field type (V8) | |
| Elements kind or indexing type | |
| Flags: extensible, frozen, dictionary mode, "fast-json-iterable" (V8, 2025) | |

Sources: [Bruni, 2017](https://v8.dev/blog/fast-properties); [V8 docs](https://chromium.googlesource.com/v8/v8.git/+/main/docs/objects/fields-and-elements.md); [Thier, 2025](https://v8.dev/blog/json-stringify). SpiderMonkey's header says the same thing in one sentence: "the shape implies the property structure (keys, attributes, property order for enumeration) but not the property values" ([Shape.h](https://arai.searchfox.org/firefox-main/source/js/src/vm/Shape.h)). What a *static* language puts in the equivalent header is covered in [[Runtime Type Metadata and Reflection]].

### Transition Trees

*Hidden classes are discovered, not declared: each property addition is an edge from one hidden class to the next, and the edges are cached so the next object takes the same path.*

```js
const a = {};  a.x = 1;  a.y = 2;   // M0 {} → M1 {x} → M2 {x, y}
const b = {};  b.x = 3;  b.y = 4;   // same edges, ends at M2: shares a's hidden class
const c = {};  c.y = 5;  c.x = 6;   // M0 → M3 {y} → M4 {y, x}: a different hidden class
a.z = 7;                            // M2 → M5 {x, y, z}
```

*Transitions as described by V8's and JSC's documentation; hand-written, untested. Map names are illustrative.*

```mermaid
flowchart TD
    M0["M0 {}"] -->|"+x"| M1["M1 {x@0}"]
    M1 -->|"+y"| M2["M2 {x@0, y@1}"]
    M2 -->|"+z"| M5["M5 {x@0, y@1, z@2}"]
    M0 -->|"+y"| M3["M3 {y@0}"]
    M3 -->|"+x"| M4["M4 {y@0, x@1}"]
```

Three properties of the tree matter:

- **Order matters.** `{x, y}` and `{y, x}` are different hidden classes, so a site that sees both is *polymorphic* ([[Inline Caches and Code Patching]]).
- **Each node adds one property.** "Every `Shape` only needs to know about the new property it introduces," and finding a property means walking back toward the root, so engines add a lookup table for long chains ([Meurer and Bynens, 2018](https://mathiasbynens.be/notes/shapes-ics)).
- **The tree is a cache.** JSC describes adding a property as: build or find the new structure, store the value, point the object at the new structure; the transition is remembered so later objects share it ([Michaud, 2020](https://webkit.org/blog/10298/inline-caching-delete/)).

### Why Everything Only Widens

*The type information in a hidden class is only useful if code compiled against it stays valid, so engines let it change in one direction only. That is a monotone lattice, the same structure that makes dataflow analysis terminate.*

V8 tracks each field's representation in a small lattice and each array's elements kind in another. A store computes the least upper bound of what the field allowed and what the new value needs:

$$r_{\text{new}} = r_{\text{old}} \sqcup \operatorname{rep}(v)$$

*In words: after storing value $v$, the field's representation becomes the narrowest one that covers both everything stored before and $v$. Since $\sqcup$ never moves down, a field can change only a bounded number of times, and compiled code that assumed "this field is a Double" only has to be thrown away when the field actually widens.*

This is the [[Dataflow Analysis]] and [[Abstract Interpretation]] idea applied at run time, to the whole heap: the facts are monotone, so the system converges, and every change is an event a JIT can subscribe to ([[Deoptimization and Speculation]]).

## ***How We Got Here***

---

*Self's maps were rediscovered by the JavaScript engines in 2008, then grew representation tracking, elements kinds and dependency-based deoptimization. The last few years have been about memory (SpiderMonkey's ReShape), cliffs (React, delete) and using the hidden class for more than property access.*

```mermaid
timeline
    title Hidden classes
    1989 : Self maps (Chambers, Ungar, Lee) and map-keyed customization
    2008 : V8 launches with maps and inline caches
    2012 : PEP 412 key-sharing dictionaries in Python 3.3
    2017 : V8 explains fast properties and its 21 elements kinds
    2019 : V8 7.4 fixes the React map-deprecation cliff
    2020 : JSC caches delete transitions; V8 slack-tracking post
    2021 : SpiderMonkey ReShape moves properties into PropMaps
    2022 : V8 explains class-field inline caches (from v9.7); CPython 3.11 managed dicts
    2024 : V8 static roots; CPython 3.13 inline values; JS structs reach Stage 2
    2025 : V8 fast-json-iterable maps make JSON.stringify over 2x faster
```

| Year | Event | Source |
|---|---|---|
| Oct 1989 | Chambers, Ungar and Lee, "An Efficient Implementation of Self", OOPSLA '89: maps and receiver-map customization | [Self bibliography](https://bibliography.selflanguage.org/implementation.html) |
| 1989 | Chambers and Ungar, "Customization", PLDI '89: maps as the compiler's type information | [PDF](https://people.cs.umass.edu/~emery/classes/cmpsci710-spring2003/p146-chambers.pdf) |
| 2008 | V8 ships hidden classes and inline caches with Chrome | [[JIT Compilation]] |
| Feb 2012 | PEP 412 (Shannon): instance dicts share a keys table cached on the class; 10% to 20% less memory in OO programs | [PEP 412](https://peps.python.org/pep-0412/) |
| Aug 2017 | Bruni, "Fast properties in V8": in-object, fast and dictionary properties | [v8.dev](https://v8.dev/blog/fast-properties) |
| Sep 2017 | Bynens, "Elements kinds in V8": "21 different elements kinds", one-way lattice | [v8.dev](https://v8.dev/blog/elements-kinds) |
| Jun 2018 | Meurer and Bynens, "Shapes and Inline Caches": the cross-engine picture | [mathiasbynens.be](https://mathiasbynens.be/notes/shapes-ics) |
| Aug 2019 | The React cliff: map deprecation plus non-extensible objects; fixed in V8 v7.4 | [v8.dev](https://v8.dev/blog/react-cliff) |
| Apr 2020 | JSC caches deletion transitions instead of giving each object its own structure | [webkit.org](https://webkit.org/blog/10298/inline-caching-delete/) |
| Sep 2020 | Stanton, "Slack tracking in V8" | [v8.dev](https://v8.dev/blog/slack-tracking) |
| Jul 2021 | SpiderMonkey ReShape: property info moved from shapes into PropMaps, JS memory down 5% to 6% | [spidermonkey.dev](https://spidermonkey.dev/blog/2021/07/19/newsletter-firefox-90-91.html) |
| Apr 2022 | V8 v9.7 inline-caches class field initialization keyed on hidden-class pairs | [v8.dev](https://v8.dev/blog/faster-class-features) |
| 2022 to 2025 | CPython moves `__dict__` into a pre-header (3.11), tags it (3.12), inlines values (3.13), widens inlining (3.14) | [object_layout.md](https://raw.githubusercontent.com/python/cpython/main/Objects/object_layout.md) |
| Feb 2024 | V8 static roots: map checks become compares against build-time constants (landed in Chrome 111) | [v8.dev](https://v8.dev/blog/static-roots) |
| Dec 2024 | TC39 structs proposal Stage 2 draft | [proposal-structs](https://github.com/tc39/proposal-structs) |
| Aug 2025 | V8 13.8: `JSON.stringify` "more than twice as fast", partly via a hidden-class flag | [v8.dev](https://v8.dev/blog/json-stringify) |

## ***How It Works***

---

*V8 is described in the most depth because it publishes the most, then JavaScriptCore, SpiderMonkey and CPython, then how an optimizing JIT turns all of this into one compare and one load.*

### V8 - Maps, Descriptor Arrays and Slack Tracking

*A V8 map is a node in a transition tree that points at a shared descriptor array. Objects get spare in-object slots up front, and V8 takes the unused ones back after watching a few constructions.*

**Three places a named property can live** ([Bruni, 2017](https://v8.dev/blog/fast-properties)):

| Kind | Where | Speed |
|---|---|---|
| **In-object** | Directly inside the object; "the number of in-object properties is predetermined by the initial size of the object" | Fastest |
| **Fast** | A separate linear *properties store*; metadata in the map's descriptor array | One extra load |
| **Slow (dictionary)** | "a self-contained dictionary as a properties store"; metadata moves out of the map | Inline caches "don't work" |

Indexed properties are separate: "Elements and properties are stored in two separate data structures," and adding elements does not create new maps ([Bruni, 2017](https://v8.dev/blog/fast-properties)).

**How the tree is stored** ([V8 docs: Maps](https://v8.dev/docs/hidden-classes)):

- Every map has a **back pointer** toward the root, so "from any Map in the tree, you can walk up the tree, too."
- A map with one successor links to it directly (a *simple transition*); a map that branches keeps a **TransitionArray** keyed by property name.
- Because properties are in insertion order, all the maps along one chain **share one descriptor array**, each reading only its own prefix. Sharing stops at a split.

**Slack tracking** ([Stanton, 2020](https://v8.dev/blog/slack-tracking)). A constructor's *initial map* guesses how many properties its instances will get (summing assignments along the constructor chain), then adds eight more slots. While the map's construction counter, "initialized with one of the more mystical magic numbers in the system: seven," counts down, unused slots are filled with one-word filler objects so the GC can walk the heap. On the 7th construction V8 sizes the whole map family to the largest number of properties any descendant actually used and lets the GC reclaim the rest; in the post's `Peak` example the instance shrinks from 52 to 20 bytes. If optimized code is compiled before tracking finishes, V8 ends tracking early for that family. Properties added after that go to the out-of-object store.

**Class fields.** Fields are defined with "define" semantics, not assignment, so until v9.7 V8 initialized every field with a runtime call. Since v9.7 each field initializer has a feedback slot recording the pair of maps the instance moved between, and the inline cache replays that transition directly when the pattern repeats ([Cheung, 2022](https://v8.dev/blog/faster-class-features)).

### V8 - Field Representations and Map Deprecation

*V8's maps don't just say where a field is; they say what kind of bits are there. Widening a field is cheap when the storage format stays the same and expensive when it changes, because then old maps must be retired and objects migrated.*

The representation lattice, from V8's own documentation ([fields-and-elements.md](https://chromium.googlesource.com/v8/v8.git/+/main/docs/objects/fields-and-elements.md)):

```mermaid
flowchart TD
    None --> Smi
    None --> HeapObject
    Smi --> Double
    Double --> Tagged
    HeapObject --> Tagged
    Smi --> Tagged
```

*Edges drawn from the transitions the docs list: Smi → Double, Double → Tagged (a non-number is stored), HeapObject → Tagged (a Smi is stored). Every field starts at None and only moves down.*

| Representation | Stored as | What the JIT can skip |
|---|---|---|
| **Smi** | A tagged small integer | Number boxing; it can untag directly |
| **Double** | Pointer to a *mutable* `HeapNumber` the object owns; stores overwrite it in place | Allocation on store; Maglev and TurboFan load the float64 directly |
| **HeapObject** | A tagged heap pointer, never a Smi | The Smi check on loads |
| **Tagged** | Anything | Nothing |

Two more facts ride along with each field ([same docs](https://chromium.googlesource.com/v8/v8.git/+/main/docs/objects/fields-and-elements.md)):

- **Constness.** A field starts `kConst` and becomes `kMutable` the first time it is overwritten. While it is const, optimized code can treat the loaded value as a constant.
- **Field type.** A HeapObject field can record `FieldType::Class(Foo)`, meaning "always holds objects of map Foo", which widens to `FieldType::Any()` when something else is stored.

**Widening in place versus deprecation.** The docs split generalization into two cases:

1. **In place.** Constness changes, field-type widening, and widening to Tagged without changing storage format just edit the shared descriptor array. Optimized code that depended on the old fact is deoptimized through *dependency groups* (field constness, field type, field representation). No maps die and no objects move.
2. **Tree replay.** When the storage format changes (Smi → Double needs a box), `MapUpdater` walks to the root map, replays the descriptors to find or build a compatible branch, finds the *split map* where old and new branches diverge, **deprecates** the old subtree, and builds the new maps. Objects still pointing at deprecated maps are migrated **lazily**, "when an IC, runtime call, or compiler check encounters a deprecated map".

**The React cliff, worked through** ([Meurer and Bynens, 2019](https://v8.dev/blog/react-cliff)):

```js
function FiberNode() {
  this.actualStartTime = 0;          // field starts as Smi
  // ... more fields ...
  Object.preventExtensions(this);    // one more transition: "non-extensible"
}
const f = new FiberNode();
f.actualStartTime = performance.now();  // a non-Smi float: Smi → Double
```

*Shape of the code described in the post; hand-written, untested.*

The Smi → Double change forces a tree replay, but before v7.4 V8 could not replay the non-extensible transition, so each affected node got its own orphaned map ("orphan islands"), and real React apps could have tens of thousands of fiber nodes affected. V8's summary: it "essentially just gave up trying to make sense of this." The fix replays the extensibility transition in the new chain. React's own workaround was to initialize timing fields with `Number.NaN` so they start as Double. The same post notes that `-0` is a `HeapNumber` (it has no two's-complement Smi form), which is why it also pushes fields and arrays to Double ([[Dynamic Value Representation]]).

### V8 - Elements Kinds

*An array's elements kind says what its backing store holds and whether it may have holes. Kinds only move toward more general, and the compiler uses the kind to skip type and hole checks.*

V8's docs list the fast kinds and their stores ([fields-and-elements.md](https://chromium.googlesource.com/v8/v8.git/+/main/docs/objects/fields-and-elements.md)):

| Kind | Backing store | Holes |
|---|---|---|
| `PACKED_SMI_ELEMENTS` | `FixedArray` of Smis | none |
| `HOLEY_SMI_ELEMENTS` | `FixedArray` of Smis | the hole sentinel |
| `PACKED_DOUBLE_ELEMENTS` | `FixedDoubleArray` of raw float64 | none |
| `HOLEY_DOUBLE_ELEMENTS` | `FixedDoubleArray` | a reserved NaN bit pattern (`kHoleNanInt64`) |
| `PACKED_ELEMENTS` | `FixedArray` of any tagged value | none |
| `HOLEY_ELEMENTS` | `FixedArray` of any tagged value | the hole sentinel |
| `DICTIONARY_ELEMENTS` | `NumberDictionary` | sparse |

The 2017 post counted "21 different elements kinds" in total, the rest covering typed arrays, strings and arguments objects ([Bynens, 2017](https://v8.dev/blog/elements-kinds)). The transitions form a lattice, and "it's only possible to transition downwards":

```mermaid
flowchart TD
    PS["PACKED_SMI"] --> PD["PACKED_DOUBLE"]
    PD --> PE["PACKED_ELEMENTS"]
    PS --> HS["HOLEY_SMI"]
    PD --> HD["HOLEY_DOUBLE"]
    PE --> HE["HOLEY_ELEMENTS"]
    HS --> HD
    HD --> HE
```

```js
const a = [1, 2, 3];   // PACKED_SMI_ELEMENTS
a.push(4.56);          // PACKED_DOUBLE_ELEMENTS: whole store converted to raw float64
a.push('x');           // PACKED_ELEMENTS: whole store converted to tagged values
a[9] = 1;              // HOLEY_ELEMENTS: indices 5 to 8 are holes, forever
const b = [1, 2, -0];  // PACKED_DOUBLE_ELEMENTS: -0 is not a Smi (so are NaN, Infinity)
```

*Transitions as described in V8's post and docs; hand-written, untested.*

Rules worth knowing ([docs](https://chromium.googlesource.com/v8/v8.git/+/main/docs/objects/fields-and-elements.md); [post](https://v8.dev/blog/elements-kinds)):

- **Packed means no hole checks.** A packed kind guarantees no holes in `0 <= i < length`, so compiled code can skip both the hole test and the prototype-chain lookup a hole would require.
- **Holey is forever**, even after the holes are filled, and an array that became DOUBLE stays DOUBLE even if every element is later an integer. A 2025 update to the post notes one exception for `Array.prototype.fill`.
- **Smi → Double and Double → Elements rewrite the whole backing store.**
- **The enum order is not the lattice order.** `PACKED_ELEMENTS` (2) and `HOLEY_ELEMENTS` (3) are numbered before the double kinds (4, 5) so that "is this backed by a `FixedArray`?" is one unsigned compare, `kind <= HOLEY_ELEMENTS`. Generality must be asked with helper functions, not `<`.
- **The post's measured example:** reading one element past the end in a loop (an off-by-one bound) made the loop 6x slower, because the out-of-bounds read falls through to the prototype chain.

### Dictionary Mode

*Every engine keeps a way out of the hidden-class system for objects used as hash tables. The question is what pushes an object there, because once there it stops benefiting from caches.*

| Engine | What triggers it | What the object becomes |
|---|---|---|
| **V8** | More than 1020 properties, `delete`, or megamorphic shape churn | Open-addressed `NameDictionary` of (key, value, details), sorted by an enumeration index for `for..in` order |
| **JavaScriptCore (before 2020)** | Any deleted property | Its own unshared structure, so "we can no longer cache most property accesses" |
| **JavaScriptCore (since 2020)** | Deletes are ordinary *deletion transitions*, cached like additions | Objects with the same deletion history share a structure |
| **SpiderMonkey** | Removing a property other than the last, or changing attributes of a non-last property | A `DictionaryShape` "private to a single object" with a mutable dictionary property map |

Sources: [V8 docs](https://chromium.googlesource.com/v8/v8.git/+/main/docs/objects/fields-and-elements.md); [Michaud, 2020](https://webkit.org/blog/10298/inline-caching-delete/); [Shape.h](https://arai.searchfox.org/firefox-main/source/js/src/vm/Shape.h).

JSC's change shows what is at stake: caching deletion transitions removed a performance cliff and was worth about 1% on Speedometer overall and 6% on its EmberJS Debug subtest; once deletes were cacheable, JSC could also inline-cache `delete` itself and, in the DFG, delete through objects that [[Escape Analysis|allocation sinking]] then removed entirely ([Michaud, 2020](https://webkit.org/blog/10298/inline-caching-delete/)). Sparse arrays have the same escape hatch on the elements side: `sparse[9999] = 'foo'` gives dictionary elements, as does defining an index with a custom property descriptor ([Bruni, 2017](https://v8.dev/blog/fast-properties)).

### JavaScriptCore - Structures, Butterflies and Watchpoints

*JSC splits an object into a fixed-size cell and an optional, growable "butterfly", tracks array storage with an indexing-type byte, and lets the compiler subscribe to structures instead of re-checking them.*

**Structures.** "Every object has a structure, which contains the hashtable used for mapping property names to slots," and the structure "is referenced using a 32-bit index into a structure table" ([Pizlo, 2017](https://webkit.org/blog/7846)). Structures are hash-consed, so a structure check is one compare ([Pizlo, 2020](https://webkit.org/?p=10308)).

**Cell and butterfly** ([Pizlo, 2017](https://webkit.org/blog/7846)):

```
            named property storage  |  indexed storage
   ... p2 | p1 | p0                 | header | e0 | e1 | e2 ...
                                    ^
                     butterfly pointer (held in the cell)

   cell: [ structure ID + type bits | butterfly ptr | inline properties ... ]
```

*Layout as described in the post (named properties to the left of the pointer, array header and elements to the right); diagram hand-drawn.*

The cell "never moves and never changes size"; out-of-line named properties grow left from the butterfly pointer and elements grow right, and "butterflies are optional. Many objects don't have a butterfly." Growing an array only swaps the butterfly pointer, while "whether or not the butterfly has array elements is reflected in the structure".

**Indexing types** are JSC's elements kinds, a byte in each object ([IndexingType.h](https://opensource.apple.com/source/JavaScriptCore/JavaScriptCore-7606.4.5/runtime/IndexingType.h.auto.html)):

| Bits | Shape | Roughly V8's |
|---|---|---|
| `0x00` | `NoIndexingShape` | (no elements) |
| `0x02` | `UndecidedShape` | empty literal not yet written |
| `0x04` | `Int32Shape` | `*_SMI_ELEMENTS` |
| `0x06` | `DoubleShape` | `*_DOUBLE_ELEMENTS` |
| `0x08` | `ContiguousShape` | `*_ELEMENTS` |
| `0x0A` / `0x0C` | `ArrayStorageShape` / `SlowPutArrayStorageShape` | sparse and exotic cases |

plus flag bits `IsArray (0x01)`, `CopyOnWrite (0x10)` and `MayHaveIndexedAccessors (0x20)`. The "Roughly V8's" column is this note's comparison, not JSC's.

**Watchpoints** are JSC's way to turn a structure check into a promise ([Pizlo, 2020](https://webkit.org/?p=10308)):

- A **structure transition watchpoint** fires if any object leaves a structure; it "establishes a structure as a leaf in the structure transition tree." While it holds, "the DFG can use watchpoints to remove redundant CheckStructures even when there is a side effect between them."
- A **property replacement watchpoint** fires the first time a property is overwritten, which lets the compiler constant-fold properties of prototypes and globals: `Math.pow` compiles to a constant "except for pathological programs".
- "Failing watchpoints cause immediate jettison" of the dependent code ([[Deoptimization and Speculation]]). V8's dependency groups on field constness, type and representation are the same idea.

### SpiderMonkey - Shapes and Property Maps

*SpiderMonkey's 2021 redesign separated "what kind of object is this" from "what properties does it have", which halved shape memory on most pages.*

From the current headers ([Shape.h](https://arai.searchfox.org/firefox-main/source/js/src/vm/Shape.h); [PropMap.h](https://searchfox.org/firefox-main/source/js/src/vm/PropMap.h)):

- **Shape kinds:** `SharedShape` (normal native objects), `DictionaryShape` (dictionary mode), `ProxyShape`, `WasmGCShape`.
- **BaseShape** holds class, realm and prototype; "many shapes can share a single BaseShape."
- **Shared shapes are hash-consed:** "immutable tuples stored in a hash table, so that objects with the same structure end up with the same shape" ([[Interning and Hash-Consing]]).
- **A shape points at a PropMap plus a length.** "Each property map can store up to 8 properties"; more are linked with a `previous` pointer. Shared maps form a tree, forking when a different property is added, and are shared per zone. Small maps are searched linearly; larger ones get a `PropMapTable` hash table that "can be discarded on GC and recreated when needed." *Compact* maps drop the table and previous pointer and use one-byte slot numbers where possible.

The **ReShape** project (bug 1704430, Jan de Mooij) started from three complaints about the old shape tree: "6 words (48 bytes) per property on 64-bit platforms is a lot," "megamorphic lookups are very hot for modern JS code," and the tree "conflates object state (BaseShape, ObjectFlags) with property information." Its prototype "more than halves our shape memory on most pages" ([bugzilla](https://bugzilla.mozilla.org/show_bug.cgi?id=reshape)), and the shipped work in Firefox 90 to 91 cut JS memory by 5% to 6% ([newsletter](https://spidermonkey.dev/blog/2021/07/19/newsletter-firefox-90-91.html)).

### CPython - Shared Keys and Inline Values

*Python reached the same design from the other side: it started with a real dict per object and has spent a decade turning it into a hidden class plus a values array inside the object.*

- **2012, PEP 412.** An instance `__dict__` becomes a *split table*: the keys table is "cached in the type, potentially allowing all attribute dictionaries of instances of one class to share keys", and each instance stores only values. Memory use drops 10% to 20% in object-oriented programs. A dict that resizes or whose keys diverge converts back to a combined table ([PEP 412](https://peps.python.org/pep-0412/)). The shared keys table is Python's hidden class; diverging is its dictionary mode.
- **3.11.** The dict and values pointers move into a pre-header at a fixed offset, so `__dict__` is created lazily only when asked for.
- **3.12.** The two pointers merge into one tagged pointer, low bit 1 meaning "values array", to make room for the weakref list.
- **3.13.** The values array is embedded in the object itself: "Access to values is even faster as there is one less load." In 3.13 only plain instances qualified; **3.14** extends inline values to any class with `tp_itemsize == 0`.

Sources: [object_layout.md](https://raw.githubusercontent.com/python/cpython/main/Objects/object_layout.md). The specializing interpreter's attribute caches that key on this layout are covered in [[Quickening and Interpreter Specialization]], and the free-threaded build's constraints on it in [[Free-Threaded CPython]].

### What the JIT Does With a Hidden Class

*In optimized code a hidden class is a type: check it once, and every field offset, representation and elements kind it implies becomes a compile-time fact.*

```js
function sumX(points) {
  let s = 0;
  for (let i = 0; i < points.length; i++) s += points[i].x;
  return s;
}
```

With feedback saying `points` is a `PACKED_ELEMENTS` array of objects with map `M2`, whose `x` is a Smi in in-object slot 0, an optimizing tier can emit roughly:

```
; pseudo-IR in the style of Maglev/TurboFan, hand-written and untested
  CheckMaps        points, [JSArray map, PACKED_ELEMENTS]   ; once, before the loop
  len  = LoadField points.length                            ; Smi
loop:
  e    = LoadElement points.elements[i]                     ; packed: no hole check
  CheckMaps        e, [M2]                                  ; one compare per element
  x    = LoadField e[slot 0]                                ; representation Smi
  s    = Int32AddWithOverflow s, untag(x)                   ; deopt on overflow
  ...
```

What each fact removed:

| Fact from the hidden class | Check it removes |
|---|---|
| Map `M2`, `x` at in-object slot 0 | Property lookup; becomes one load ([[Inline Caches and Code Patching]]) |
| `x` has representation Smi | Number type test; plain integer add ([[Dynamic Value Representation]]) |
| Elements kind is packed | Hole test and prototype-chain fallback ([[Bounds Check Elimination]] handles the index) |
| Map stable (no transitions out), or field const | Further map checks or loads, via dependencies or watchpoints ([[Deoptimization and Speculation]]) |

Two newer uses push the same idea past the JIT. V8's **static roots** put the read-only heap at the start of every pointer-compression cage, so core objects and maps have fixed compressed addresses: "an object is a string if its map has a compressed address between `0xdd` and `0x49d`", which made such checks constant compares and gave about 1% on Speedometer 2 on an M1 ([Flückiger, 2024](https://v8.dev/blog/static-roots)). And V8's `JSON.stringify` marks a hidden class *fast-json-iterable* after serializing one object of it, so later objects with the same map skip per-key checks ([Thier, 2025](https://v8.dev/blog/json-stringify)).

### Side by Side

*One table for the four designs.*

| | V8 | JavaScriptCore | SpiderMonkey | CPython 3.13+ |
|---|---|---|---|---|
| Name | Map | Structure | Shape (+ BaseShape, PropMap) | Shared keys on the type |
| Object points to it by | Tagged map pointer (compressed) | 32-bit StructureID into a table | Shape pointer | `ob_type` plus the dict's keys |
| Property metadata | Descriptor array shared along a chain | Property table in the structure | PropMaps of 8, tree-shared | Keys table |
| Value storage | In-object slots + properties store | Inline in cell + left side of butterfly | Fixed slots + dynamic slots | Values inline after the object |
| Per-field type info | Representation, constness, field type | Via profiling and watchpoints | (not covered here) | No |
| Array storage kinds | Elements kinds (packed/holey, Smi/Double/any, dictionary) | Indexing type byte (Int32, Double, Contiguous, ArrayStorage) | (not covered here) | n/a |
| Dictionary mode | Per-object `NameDictionary` | Since 2020, deletes stay cacheable | `DictionaryShape` | Combined-table dict |
| Change notification | Dependency groups deoptimize code | Watchpoints jettison code | (not covered here) | Type version and `keys_version` checked by the specializing interpreter's caches |

*The SpiderMonkey "fixed slots + dynamic slots" row row is this note's summary from the header rather than a quoted source, and the CPython version-check row comes from [[Quickening and Interpreter Specialization]] and [[Inline Caches and Code Patching]]; "not covered here" marks what this run's sources did not describe.*

## ***Where It Is Now***

---

*As of December 2026 the hidden-class designs of the three browser engines are stable. The work is on memory, on removing cliffs, on reusing the hidden class for library fast paths, and on giving programmers a way to promise a fixed shape.*

- **V8** documents the current model in its own repo ([fields-and-elements.md](https://chromium.googlesource.com/v8/v8.git/+/main/docs/objects/fields-and-elements.md)), including a `V8_ENABLE_UNDEFINED_DOUBLE` build mode under which storing `undefined` no longer forces a Double field to Tagged; this run found no public post describing it yet. The elements-kinds post gained a 2025 note that `Array.prototype.fill` is an exception to "kinds never go back" ([v8.dev](https://v8.dev/blog/elements-kinds)). V8 13.8 (Chrome 138, 2025) uses the fast-json-iterable map flag for a "more than 2x" gain on JetStream2's json-stringify-inspector ([v8.dev](https://v8.dev/blog/json-stringify)), and mutable heap numbers (2025) extend Double-style in-place storage to script-context slots ([[Dynamic Value Representation]]).
- **SpiderMonkey** runs the post-ReShape design: shared and dictionary shapes, BaseShapes, and compact PropMaps ([Shape.h](https://arai.searchfox.org/firefox-main/source/js/src/vm/Shape.h)).
- **JavaScriptCore** keeps structures, butterflies and watchpoints as described in Pizlo's posts, with cacheable delete transitions since 2020 ([webkit.org](https://webkit.org/blog/10298/inline-caching-delete/)).
- **CPython 3.14** inlines attribute values for any class with `tp_itemsize == 0`, finishing the move from a per-object dict to a hidden class plus inline values ([object_layout.md](https://raw.githubusercontent.com/python/cpython/main/Objects/object_layout.md)).
- **JavaScript structs** (TC39, Stage 2; champions Shu-yu Guo and Ron Buckton) would add `struct` declarations whose instances are sealed with a fixed prototype, so engines "should make an immutable shape" and optimizers can handle field accesses "without worrying about deopts". Shared structs add data-race-free sharing across agents with `Atomics.Mutex` and `Atomics.Condition` ([proposal-structs](https://github.com/tc39/proposal-structs)).

## ***Trade-offs & Open Problems***

---

*Hidden classes trade a little bookkeeping on every object creation for huge wins on every access, but the one-way design means performance depends on the history of an object, not just its current contents.*

| Design choice | Wins | Loses |
|---|---|---|
| Transition trees keyed on insertion order | Same-built objects share layout for free | `{x, y}` and `{y, x}` differ; order bugs create polymorphism |
| Per-field representation (V8) | Raw doubles and Smi-only fields in hot code | Widening can deprecate whole subtrees and migrate objects lazily |
| One-way elements kinds | Safe facts for the JIT; no re-checking of every element | One `-0`, `NaN` or hole makes an array slower for its whole life |
| Dictionary mode | Correct, bounded cost for hash-table-like objects | Falls off inline caches; easy to trigger by accident with `delete` |
| Watchpoints and dependencies | Removes checks entirely | A single transition can throw away large amounts of compiled code |
| Spare in-object slots (slack tracking) | Fast property adds during construction | A guess; extra properties after tracking go out-of-object |

Open problems:

- **History-dependent performance.** The React cliff and JSC's delete cliff were both cases where ordinary code fell into a slow path because of the order of operations, not the data ([v8.dev](https://v8.dev/blog/react-cliff); [webkit.org](https://webkit.org/blog/10298/inline-caching-delete/)). Engines fix cliffs one at a time; there is no general way to tell a programmer which history their objects have.
- **Megamorphism.** SpiderMonkey's ReShape cites megamorphic lookups as "very hot for modern JS code" ([bugzilla](https://bugzilla.mozilla.org/show_bug.cgi?id=reshape)). Code that sees many shapes (frameworks, generic utilities, JSON-shaped data) gets little from hidden classes beyond memory savings ([[Inline Caches and Code Patching]]).
- **Memory of the metadata itself.** Shapes cost "6 words (48 bytes) per property" in SpiderMonkey's old design; trees of maps, descriptor arrays and transition arrays are themselves heap objects the [[Garbage Collection|GC]] must trace and that deprecation leaves behind.
- **Concurrency.** A hidden class changes under the compiler's feet; JSC's design for concurrent JavaScript put "a lock around transitions" ([Pizlo, 2017](https://webkit.org/blog/7846)), and the shared structs proposal avoids the issue by making shapes immutable. [[Free-Threaded CPython]] faces the same question for inline values.
- **Opting in to fixed shapes.** Structs would let code promise a shape, but they are still Stage 2, and nothing yet says how much engines will specialize on them beyond what hidden classes already infer ([proposal-structs](https://github.com/tc39/proposal-structs)).

## ***Resources***

---

*Engine documentation and design posts first, then the papers that started it.*

**Engine documentation and design posts**
- V8, [Maps (Hidden Classes) in V8](https://v8.dev/docs/hidden-classes).
- V8, [Field Representations and Elements Kinds](https://chromium.googlesource.com/v8/v8.git/+/main/docs/objects/fields-and-elements.md) (in the V8 repo).
- Camillo Bruni, [Fast properties in V8 (Aug 2017)](https://v8.dev/blog/fast-properties).
- Mathias Bynens, [Elements kinds in V8 (Sep 2017, updated 2025)](https://v8.dev/blog/elements-kinds).
- Benedikt Meurer and Mathias Bynens, [The story of a V8 performance cliff in React (Aug 2019)](https://v8.dev/blog/react-cliff).
- Michael Stanton, [Slack tracking in V8 (Sep 2020)](https://v8.dev/blog/slack-tracking).
- Joyee Cheung, [Faster initialization of instances with new class features (Apr 2022)](https://v8.dev/blog/faster-class-features).
- Olivier Flückiger, [Static Roots (Feb 2024)](https://v8.dev/blog/static-roots).
- Patrick Thier, [How we made JSON.stringify more than twice as fast (Aug 2025)](https://v8.dev/blog/json-stringify).
- Filip Pizlo, [Concurrent JavaScript: It can work! (Aug 2017)](https://webkit.org/blog/7846) (cells, butterflies, structure IDs).
- Justin Michaud, [A Tour of Inline Caching with Delete (Apr 2020)](https://webkit.org/blog/10298/inline-caching-delete/).
- Filip Pizlo, [Speculation in JavaScriptCore (Jul 2020)](https://webkit.org/?p=10308) (structures, watchpoints).
- JavaScriptCore, [`IndexingType.h` (Apple open source)](https://opensource.apple.com/source/JavaScriptCore/JavaScriptCore-7606.4.5/runtime/IndexingType.h.auto.html).
- SpiderMonkey, [`Shape.h`](https://arai.searchfox.org/firefox-main/source/js/src/vm/Shape.h) and [`PropMap.h`](https://searchfox.org/firefox-main/source/js/src/vm/PropMap.h) (Searchfox); [ReShape meta bug 1704430](https://bugzilla.mozilla.org/show_bug.cgi?id=reshape); [SpiderMonkey Newsletter, Firefox 90 to 91](https://spidermonkey.dev/blog/2021/07/19/newsletter-firefox-90-91.html).
- CPython, [`Objects/object_layout.md`](https://raw.githubusercontent.com/python/cpython/main/Objects/object_layout.md) and Mark Shannon, [PEP 412: Key-Sharing Dictionary (2012)](https://peps.python.org/pep-0412/).
- TC39, [JavaScript Structs proposal](https://github.com/tc39/proposal-structs).

**Papers**
- Craig Chambers, David Ungar, Elgin Lee, "An Efficient Implementation of Self, a Dynamically-Typed Object-Oriented Language Based on Prototypes", OOPSLA 1989 ([Self bibliography](https://bibliography.selflanguage.org/implementation.html)).
- Craig Chambers, David Ungar, [Customization: Optimizing Compiler Technology for Self (PLDI 1989)](https://people.cs.umass.edu/~emery/classes/cmpsci710-spring2003/p146-chambers.pdf).

**Explainers**
- Benedikt Meurer and Mathias Bynens, [JavaScript engine fundamentals: Shapes and Inline Caches (Jun 2018)](https://mathiasbynens.be/notes/shapes-ics).

## ***Related Notes***

---

*Where hidden classes meet value representation, caching and speculation.*

- [[JIT Compilation]] — The short version of hidden classes and the tiers that use them.
- [[Inline Caches and Code Patching]] — The caches keyed on maps, structures and shapes.
- [[Dynamic Value Representation]] — Smis, HeapNumbers and why Double fields and double arrays exist.
- [[Deoptimization and Speculation]] — What happens when a map check, dependency or watchpoint fails.
- [[Type Feedback and Value Profiling]] — How engines record which maps and elements kinds a site saw (planned note).
- [[Runtime Type Metadata and Reflection]] — The static-language counterpart: what a header points at.
- [[Virtual and Interface Dispatch]] — Self's map-keyed customization and its class-based descendants.
- [[Quickening and Interpreter Specialization]] — CPython's attribute caches keyed on shared keys.
- [[Free-Threaded CPython]] — Inline values and dicts under concurrent mutation.
- [[Escape Analysis]] — JSC's allocation sinking, which can remove objects whose structure is known.
- [[Bounds Check Elimination]] — The index check that elements kinds leave behind.
- [[Garbage Collection]] — Filler objects during slack tracking and the cost of shape metadata.
- [[Value Types and Flattening]] — Fixed layouts declared up front instead of inferred.
- [[Data Layout Optimization]] — Static compilers choosing field order and splitting, the AOT cousin.
- [[Interning and Hash-Consing]] — Why shared shapes and structures can be compared by pointer (planned note).
- [[Dataflow Analysis]] — Monotone lattices, the theory behind one-way transitions.
- [[Abstract Interpretation]] — Lattices of facts and joins, applied here at run time.
- [[Inlining]] — Self's original payoff from knowing a receiver's map.
