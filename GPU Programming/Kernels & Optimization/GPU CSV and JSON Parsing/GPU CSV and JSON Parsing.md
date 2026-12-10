---
aliases:
  - GPU CSV Parsing
  - GPU JSON Parsing
  - ParPaRaw
  - GpJSON
  - cuJSON
  - cuDF JSON Reader
tags:
  - gpu-programming
  - kernels
  - parsing
  - automata
  - csv
  - json
  - scan
  - databases
status: complete
sources:
  - https://arxiv.org/pdf/1905.13415
  - https://github.com/rapidsai/cudf/blob/branch-25.02/cpp/src/io/csv/csv_gpu.cu
  - https://github.com/rapidsai/cudf/blob/branch-25.02/cpp/src/io/json/nested_json_gpu.cu
  - https://github.com/rapidsai/cudf/blob/branch-25.02/cpp/src/io/fst/logical_stack.cuh
  - https://patentsgazette.uspto.gov/week05/OG/html/1531-1/US12217002-20250204.html
  - https://developer.nvidia.com/blog/gpu-accelerated-json-data-processing-with-rapids/
  - https://developer.nvidia.com/blog/json-lines-reading-with-pandas-100x-faster-using-nvidia-cudf
  - https://developer.nvidia.com/blog/accelerating-json-processing-on-apache-spark-with-gpus/
  - https://www.vldb.org/pvldb/vol18/p3216-bonetta.pdf
  - https://github.com/AutomataLab/cuJSON
  - https://ashkanvg.github.io/
  - https://dl.acm.org/doi/10.1145/3760250.3762222
  - https://par.nsf.gov/servlets/purl/10222359
  - https://arxiv.org/html/1902.08318v7
  - https://microsoft.com/en-us/research/wp-content/uploads/2016/02/asplos302-mytkowicz.pdf
  - https://research-collection.ethz.ch/bitstream/handle/20.500.11850/234616/2/p1118-li.pdf
  - https://par.nsf.gov/servlets/purl/10430766
  - https://docs.nvidia.com/cudf/26.10/cudf/io/read-json/
  - https://newreleases.io/project/github/NVIDIA/cudf/release/v26.06.00
  - https://github.com/NVIDIA/cudf/issues/24836
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Parsing Is Running an Automaton|Parsing Is Running an Automaton]]
    - [[#Transition Functions Compose|Transition Functions Compose]]
    - [[#Quote Masks with Prefix XOR|Quote Masks with Prefix XOR]]
    - [[#Nesting Needs a Stack|Nesting Needs a Stack]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#ParPaRaw - CSV from Enumerated States|ParPaRaw: CSV from Enumerated States]]
    - [[#A Worked Example Across Chunk Boundaries|A Worked Example Across Chunk Boundaries]]
    - [[#The Kernel in CUDA|The Kernel in CUDA]]
    - [[#From Boundaries to Columns|From Boundaries to Columns]]
    - [[#cuDF's CSV Reader - Row Contexts|cuDF's CSV Reader: Row Contexts]]
    - [[#cuDF's JSON Reader - Logical Stack plus Pushdown Automaton|cuDF's JSON Reader: Logical Stack plus Pushdown Automaton]]
    - [[#Structural Indexes - GpJSON and cuJSON|Structural Indexes: GpJSON and cuJSON]]
    - [[#Getting Bytes onto the GPU|Getting Bytes onto the GPU]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*CSV and JSON have no index: where a field or record starts depends on every quote, escape and bracket before it, which looks like a strictly serial job. GPUs parse them at GB/s anyway by running the parser's automaton from every possible state in each chunk, then fixing every chunk's real starting state with one prefix scan.*

- **The core trick:** split the input into small chunks; each thread runs the parsing DFA from **every** start state and records where each run ends, a **state-transition vector**. Vectors compose associatively, so an exclusive [[Parallel Reduction and Scan|scan]] gives each chunk its true start state with no sequential pre-pass ([ParPaRaw, Stehle and Jacobsen, PVLDB 13, 2020](https://arxiv.org/pdf/1905.13415)). It is the same enumerate-then-scan idea as [[GPU Regex and Automata Matching]].
- **CSV:** ParPaRaw parses RFC 4180 CSV with a 6-state DFA at up to **14.2 GB/s** on a Pascal Titan X, and loaded a 4.8 GB file in **0.44 s** including PCIe transfers. cuDF's CSV reader finds row offsets the same way, tracking 4 row contexts per 32-byte thread chunk ([csv_gpu.cu](https://github.com/rapidsai/cudf/blob/branch-25.02/cpp/src/io/csv/csv_gpu.cu)).
- **JSON adds nesting.** A DFA cannot match brackets, so cuDF first computes each byte's **stack context** (inside a struct, a list, or at the root) with scans and a stable sort, then runs a pushdown automaton as an ordinary transducer over (stack symbol, byte) pairs ([nested_json_gpu.cu](https://github.com/rapidsai/cudf/blob/branch-25.02/cpp/src/io/json/nested_json_gpu.cu), [logical_stack.cuh](https://github.com/rapidsai/cudf/blob/branch-25.02/cpp/src/io/fst/logical_stack.cuh)). Tokens become a tree, the tree becomes nested list and struct columns.
- **Query instead of load:** GpJSON builds simdjson-style quote masks and per-level bitmaps on the GPU and runs compiled JSONPath bytecode, **5 to 6x faster than cuDF** for the same files ([PVLDB 18, 2025](https://www.vldb.org/pvldb/vol18/p3216-bonetta.pdf)). cuJSON (ASPLOS 2026) moves validation, tokenization and bracket matching all onto the GPU and reports **2.5x** over the best prior GPU parser ([authors](https://ashkanvg.github.io/)).
- **Late 2026:** cuDF reads JSON Lines at 2 to 6 GB/s on an H100, about **133x pandas** ([NVIDIA, Feb 2025](https://developer.nvidia.com/blog/json-lines-reading-with-pandas-100x-faster-using-nvidia-cudf)); cuDF 26.x keeps hardening batch limits and nesting guards, and the Polars GPU engine scans CSV and NDJSON through it. The weak spots are small files, memory blow-up from indexes and tags, and error semantics.

## ***The Problem***
---
*Text formats are where most data starts, and a GPU engine that can't ingest them fast waits on the CPU. The difficulty is that a byte's meaning (delimiter, data, or end of record) depends on context that started arbitrarily far back.*

- **No metadata to split on.** Unlike [[GPU Parquet and File Decoding|Parquet]], CSV and JSON carry no page headers or offsets. To give 100,000 threads work, you must cut the file somewhere, and every cut lands at an unknown spot.
- **Context flips meaning.** In `a,"x,y"\n` the second comma is data, not a delimiter, because it sits inside quotes. In JSON, `"}"` is a string, not a closing brace. In CSV, `""` inside quotes is an escaped quote. A thread starting mid-file does not know whether it is inside a string.
- **Nesting is unbounded.** JSON objects and arrays nest to any depth, so which column a value belongs to depends on a whole path like `$.user.addresses[2].zip`, not just on the last delimiter.
- **The CPU answer is serial.** A classic parser walks bytes in order with a state machine. Even SIMD parsers like simdjson, which classify 64 bytes at a time, carry one bit of "inside a string" state from block to block ([Langdale and Lemire](https://arxiv.org/html/1902.08318v7)). A GPU needs thousands of independent starting points.
- **Output is irregular.** Fields have variable length, records have variable field counts, and JSON fields may be missing or change type. Turning tokens into dense [[GPU Databases and Dataframes|columns]] is a scatter problem on top of the parsing problem.

## ***Foundations***
---
*Four ideas carry the note: a parser is a finite automaton, automaton runs compose so they can be scanned, quote regions are a prefix XOR, and JSON's nesting needs a stack that can also be computed with scans.*

### Parsing Is Running an Automaton

A CSV dialect is a small **deterministic finite automaton (DFA)**: a set of states $S$ and a transition function $\delta: S \times \Sigma \to S$ over the byte alphabet $\Sigma$. ParPaRaw's RFC 4180 DFA has **six states**: end of record (EOR), enclosed in quotes (ENC), inside an unquoted field (FLD), end of field (EOF), escape (ESC), and invalid (INV) for malformed input ([ParPaRaw](https://arxiv.org/pdf/1905.13415)). A field delimiter "counts" only when the DFA reads it in a state outside quotes.

In practice bytes are first mapped to a few **symbol groups** so the transition table stays tiny. With, for example, four groups (quote, comma, newline, other), 6 states × 4 groups is 24 entries, which fits in registers or shared memory.

### Transition Functions Compose

Running a DFA over a chunk $c$ from every start state gives a vector $T_c$ with $T_c[s]$ = the state you end in if you entered the chunk in state $s$. Two consecutive chunks combine by function composition:

$$(T_a \circ T_b)[s] = T_b\big[T_a[s]\big], \qquad e[s] = s$$

*In words: to know where you end after chunk a then chunk b, look up where a leaves you, then where b takes you from there. The identity vector e maps each state to itself.*

Function composition is **associative**, so a parallel scan over the chunk vectors works. An exclusive scan seeded with $e$, read at the true start state $s_0$, gives chunk $k$'s real entry state:

$$s_{\text{in}}(k) = (T_0 \circ T_1 \circ \cdots \circ T_{k-1})[s_0]$$

**Cost.** Each thread does $|S|$ transitions per byte instead of one, so total work is $W = |S| \cdot n$. For ParPaRaw's 6 states and a 512 MB input that is about 3.2 billion table lookups instead of 537 million. That is fine on a GPU: the lookups hit registers, the bytes are read once, and the kernel stays memory-bound. Mytkowicz et al. noted that real automata **converge** (different start states quickly reach the same state), which keeps distinct live states few ([ASPLOS 2014](https://microsoft.com/en-us/research/wp-content/uploads/2016/02/asplos302-mytkowicz.pdf)).

### Quote Masks with Prefix XOR

JSON parsers on CPUs and GPUs find string interiors without a DFA. Mark each **unescaped** quote with a 1 bit in $q$. A byte is inside a string when an odd number of quotes precede it:

$$m_i = q_0 \oplus q_1 \oplus \cdots \oplus q_i$$

*In words: walk the bits left to right and flip "inside" every time you pass a quote.*

| Byte | `{` | `"` | `a` | `}` | `"` | `:` | `1` | `}` |
|---|---|---|---|---|---|---|---|---|
| $q$ | 0 | 1 | 0 | 0 | 1 | 0 | 0 | 0 |
| $m$ (prefix XOR) | 0 | 1 | 1 | 1 | 0 | 0 | 0 | 0 |

The first `}` has $m=1$, so it is string data, not a structural brace. A quote is escaped when an **odd-length** run of backslashes precedes it, which simdjson finds with shifts, adds and masks. simdjson computes the prefix XOR of a 64-bit word with one carry-less multiply (`PCLMULQDQ` against all ones) ([Langdale and Lemire](https://arxiv.org/html/1902.08318v7); see [[SIMD Text Search]]). GPUs have no carry-less multiply, so GpJSON implements the prefix XOR by hand ([PVLDB 18](https://www.vldb.org/pvldb/vol18/p3216-bonetta.pdf)). Across chunks, the parity is one bit per chunk, and an XOR-scan fixes it.

### Nesting Needs a Stack

Matching `{` with `}` needs a stack, which a finite automaton does not have. Two observations make it parallel:

1. **Depth is a prefix sum.** Score each push (`{`, `[` outside strings) as +1 and each pop as −1; the inclusive scan is every byte's nesting depth.
2. **The top of stack at depth d is the most recent push at depth d.** Group all operations by depth (a stable sort keeps input order), then propagate each push forward to the pops and reads at the same depth.

JSON is a **visibly pushdown** language: whether a byte pushes or pops is decided by the byte alone (once strings are masked out), not by the stack. That is what lets the stack be computed first and the rest of parsing run as a plain transducer afterwards ([nested_json_gpu.cu](https://github.com/rapidsai/cudf/blob/branch-25.02/cpp/src/io/json/nested_json_gpu.cu)). The same pushdown-automaton view drives [[Grammar-Constrained Decoding]].

## ***How We Got Here***
---
*The parallel-automaton idea came from CPU research in 2014; structural bitmaps came from JSON analytics in 2017 to 2019; GPU readers turned both into production code in RAPIDS from 2020 on.*

```mermaid
timeline
    title GPU text parsing, key steps
    2014 : Data-parallel FSMs (Mytkowicz et al.) enumerate start states and compose
    2017 : Mison builds per-level structural bitmaps for JSON analytics
    2019 : simdjson parses GB/s per core with SIMD bitmaps
         : ParPaRaw preprint, CSV on GPU from state-transition vectors
    2020 : ParPaRaw in PVLDB 13, up to 14.2 GB/s on Pascal
    2021 : Pison speculates string state to index JSON chunks in parallel
    2022 : NVIDIA files patent on GPU parsing of hierarchical text (May)
    2023 : cuDF nested JSON reader, structs and lists (Feb)
    2025 : GpJSON (PVLDB 18), Spark RAPIDS get_json_object, cuDF JSONL 133x pandas
    2026 : cuJSON at ASPLOS; cuDF 26.x hardens its CSV and JSON readers
```

| Year | Step | Source |
|---|---|---|
| 2014 | Mytkowicz, Musuvathi and Schulte run FSMs data-parallel by enumerating start states, up to 21x on 8 cores for Snort regexes | [ASPLOS 2014](https://microsoft.com/en-us/research/wp-content/uploads/2016/02/asplos302-mytkowicz.pdf) |
| 2017 | Mison (Microsoft) builds structural-character bitmaps, split by nesting level, to skip parsing fields a query never touches | [Li et al., PVLDB 10](https://research-collection.ethz.ch/bitstream/handle/20.500.11850/234616/2/p1118-li.pdf) |
| 2019 | simdjson: two stages, branchless bitmap indexing then a tape of 64-bit words | [Langdale and Lemire](https://arxiv.org/html/1902.08318v7) |
| 2019 to 2020 | ParPaRaw: CSV on GPU with state-transition vectors and a scan; at the time about 16x faster end to end than cuDF's reader on the yelp dataset | [Stehle and Jacobsen](https://arxiv.org/pdf/1905.13415) |
| 2021 | Pison: per-chunk JSON indexing on CPUs by inferring or speculating the string state; 4.6x end to end over simdjson on 16 cores | [Jiang, Qiu, Zhao, PVLDB 14](https://par.nsf.gov/servlets/purl/10222359) |
| 2022 | Pushdown transducers on GPU for CSV querying (effPDT), about 30x over CPU libraries | [Nguyen and Becchi, HiPC 2022](https://par.nsf.gov/servlets/purl/10430766) |
| 2022 to 2023 | NVIDIA patent (Stehle, Kimball): FST tokenization, logical stack, tree, schema from shared paths; cuDF's nested JSON reader ships | [US 12,217,002](https://patentsgazette.uspto.gov/week05/OG/html/1531-1/US12217002-20250204.html), [NVIDIA blog](https://developer.nvidia.com/blog/gpu-accelerated-json-data-processing-with-rapids/) |
| 2025 | GpJSON: JSONPath on GPU structural indexes | [PVLDB 18](https://www.vldb.org/pvldb/vol18/p3216-bonetta.pdf) |
| 2026 | cuJSON: all three phases (UTF-8 validation, tokenization, nesting) on the GPU | [ASPLOS 2026](https://dl.acm.org/doi/10.1145/3760250.3762222) |

Elias Stehle, ParPaRaw's first author, is a named inventor on NVIDIA's patent and a co-author of its post on the cuDF JSON reader, which helps explain why the two share the transducer-plus-scan design.

## ***How It Works***
---
*Two families exist. Readers (ParPaRaw, cuDF) turn the whole file into typed columns; indexers (GpJSON, cuJSON) build bitmaps or bracket pairs so a query can jump to the fields it needs.*

### ParPaRaw - CSV from Enumerated States

```mermaid
flowchart LR
    A[Raw bytes] --> B[Symbol groups<br/>branchless SWAR compare]
    B --> C[Per-thread chunk<br/>run DFA from all 6 states]
    C --> D[State-transition vectors]
    D --> E[Exclusive scan<br/>compose vectors]
    E --> F[Each chunk's true start state]
    F --> G[Re-run chunk once<br/>bitmaps: field, record, control]
    G --> H[Popcount + scans<br/>record and column offsets]
    H --> I[Stable radix sort by column tag]
    I --> J[Per-column strings<br/>then type conversion]
```

1. **Chunk.** Each thread takes a small chunk; 31 bytes per chunk measured best ([ParPaRaw](https://arxiv.org/pdf/1905.13415)). Bytes are classified into symbol groups with branchless SWAR comparisons, so threads in a warp never diverge on character class ([[Warp Divergence and Warp-Level Primitives]]).
2. **Enumerate.** The thread runs the DFA once per start state and writes a 6-entry transition vector.
3. **Scan.** An exclusive scan with the composition operator gives each chunk its entry state.
4. **Mark.** Knowing its real start, the thread walks the chunk once more and sets bits for field delimiters, record delimiters and control symbols (quotes that are not data).
5. **Count.** `POPCNT` on the record bitmap plus an exclusive prefix sum gives each chunk's first record number.

### A Worked Example Across Chunk Boundaries

A simplified 3-state CSV DFA makes the scan visible: **OUT** (not in quotes), **IN** (in quotes), **QQ** (just read a quote while IN; another quote means an escaped quote and returns to IN, anything else closes the field and acts as OUT).

| From \ byte | `"` | `,` | `\n` | other |
|---|---|---|---|---|
| OUT | IN | OUT (field end) | OUT (record end) | OUT |
| IN | QQ | IN | IN | IN |
| QQ | IN | OUT (field end) | OUT (record end) | OUT |

Input: `a,"x,""y"` then newline then `b,c` newline, 14 bytes, cut into 4-byte chunks:

| Chunk | Bytes | $T[\text{OUT}]$ | $T[\text{IN}]$ | $T[\text{QQ}]$ |
|---|---|---|---|---|
| 0 | `a , " x` | IN | OUT | IN |
| 1 | `, " " y` | OUT | IN | OUT |
| 2 | `" \n b ,` | IN | OUT | IN |
| 3 | `c \n` | (not needed) | | |

Scan from the true start OUT:

- Chunk 0 enters in **OUT**.
- Chunk 1 enters in $T_0[\text{OUT}] =$ **IN**. Its leading comma is therefore data inside `"x,""y"`, not a delimiter, even though a thread starting there blind would have split on it.
- Chunk 2 enters in $T_1[\text{IN}] =$ **IN**: `""` was an escaped quote.
- Chunk 3 enters in $T_2[\text{IN}] =$ **OUT**: the quote at byte 8 went to QQ and the newline closed the record.

A sequential walk gives the same states, but here each chunk's vector was computed independently and only the 4-element scan was ordered.

### The Kernel in CUDA

```cuda
struct TV { uint8_t s[3]; };                       // state-transition vector, 3 states

__device__ uint8_t step(uint8_t st, char c) {      // the table above
  if (c == '"')  return st == 1 ? 2 : 1;           // IN->QQ, OUT->IN, QQ->IN
  if (st == 1)   return 1;                         // anything else stays IN
  return 0;                                        // OUT or QQ on , \n other -> OUT
}

__global__ void chunk_vectors(const char* in, size_t n, int chunk, TV* out) {
  size_t t = blockIdx.x * (size_t)blockDim.x + threadIdx.x;
  size_t b = t * chunk;  if (b >= n) return;
  size_t e = min(b + chunk, n);
  uint8_t s0 = 0, s1 = 1, s2 = 2;                  // one run per start state
  for (size_t i = b; i < e; ++i) {
    char c = in[i];
    s0 = step(s0, c); s1 = step(s1, c); s2 = step(s2, c);
  }
  out[t] = TV{{s0, s1, s2}};
}

struct Compose {                                   // (a then b)[s] = b[a[s]]
  __device__ TV operator()(const TV& a, const TV& b) const {
    return TV{{b.s[a.s[0]], b.s[a.s[1]], b.s[a.s[2]]}};
  }
};
// cub::DeviceScan::ExclusiveScan(tmp, bytes, d_tv, d_prefix, Compose{},
//                                TV{{0,1,2}}, num_chunks);
// entry state of chunk k = d_prefix[k].s[0]   (file starts in OUT)
```

- `TV` holds one end state per possible start state; three bytes per chunk.
- `step` is the DFA. A real parser uses a symbol-group lookup and a table, but the logic is the same.
- Each thread owns `chunk` bytes starting at `t * chunk`. It reads each byte once and advances **all three** runs, so enumerating states costs extra ALU work, not extra memory traffic.
- `Compose` is the associative operator; CUB's scan needs nothing else ([[Parallel Reduction and Scan]]). The identity `{0,1,2}` maps each state to itself.
- After the scan, `d_prefix[k].s[0]` is chunk k's real entry state, because the file starts in OUT (state 0).

One caveat: with chunks of 31 or 32 bytes, adjacent threads read addresses 32 bytes apart, which is not [[Memory Coalescing|coalesced]]. Production code stages a block's bytes through [[Shared Memory and Bank Conflicts|shared memory]] with coalesced loads first.

### From Boundaries to Columns

Finding delimiters is half the job; the other half is producing one contiguous string per column ([ParPaRaw](https://arxiv.org/pdf/1905.13415)):

- **Column offsets with a custom scan.** A thread that saw a record delimiter knows its **absolute** column (fields since that delimiter); one that did not knows only a **relative** count. The scan operator lets an absolute value override what came before and adds relative ones. This is a segmented scan in disguise.
- **Tag and sort.** Each symbol gets a column tag; a stable radix sort on that tag (histogram, exclusive prefix sum, scatter) groups every column's bytes into a concatenated string in record order ([[Sorting and Hashing on GPUs]]).
- **Field index.** Run-length encoding over record tags gives field lengths; a prefix sum gives offsets, the same offsets-plus-chars layout as Arrow strings ([[GPU String Processing]]).
- **Type conversion at three levels.** One thread per field by default, a block (for example 64 threads) for long fields, and the whole device for fields bigger than a block's memory, so one huge field cannot stall a warp ([[Work Stealing and Dynamic Load Balancing]]).

### cuDF's CSV Reader - Row Contexts

libcudf's CSV reader (as of the 25.02 source) uses the same enumeration, specialized to finding row starts ([csv_gpu.cu](https://github.com/rapidsai/cudf/blob/branch-25.02/cpp/src/io/csv/csv_gpu.cu)):

- **Four contexts:** none, quote, comment, end of file. Each byte's effect is packed into one word: a 1-bit "row starts here" flag per input context in the low bits, and a 2-bit output context per input context in bits 8 to 15.
- **Phase 1.** Blocks of 512 threads cover 16 KiB, 32 bytes per thread. Each thread keeps a row bitmap per possible context, popcounts it, then the block merges the 512 packed contexts in a binary tree with warp shuffles. The merge rule in the source comment is `parent.count[k] = left.count[k] + right.count[left.outctx[k]]`: the transition-vector composition, carrying a row count along.
- **Between phases** the host combines block results to get each block's true start context and first row number.
- **Phase 2** walks the tree back down to give each thread its start context, then emits byte offsets of row starts with `__ffs` on the bitmap. Type detection and conversion then run one thread per row in 128-thread blocks.

### cuDF's JSON Reader - Logical Stack plus Pushdown Automaton

```mermaid
flowchart TB
    A[JSON bytes] --> B[to_stack_op DFA<br/>states: outside string, in string, after backslash<br/>emit push/pop for brackets outside strings]
    B --> C[Logical stack<br/>scan depth, stable sort by depth,<br/>scan push to pops, scatter, fill]
    C --> D[Stack symbol per byte:<br/>root, list or struct]
    D --> E[Tokenizer PDA run as FST<br/>on 11 byte groups x 3 stack symbols]
    E --> F[Tokens: StructBegin, FieldNameBegin,<br/>ValueBegin, ListEnd, ErrorBegin ...]
    F --> G[Tree of nodes and parents]
    G --> H[Shared paths, inferred schema]
    H --> I[Nested list and struct columns]
```

The stages, from the source and NVIDIA's patent:

1. **Bracket scanning.** A 3-state DFA (outside string, in string, after backslash) runs as a transducer and emits push and pop operations only for `{ [ } ]` outside strings. A variant also resets the stack at newlines, so each JSON Lines record starts fresh ([nested_json_gpu.cu](https://github.com/rapidsai/cudf/blob/branch-25.02/cpp/src/io/json/nested_json_gpu.cu)).
2. **Logical stack** ([logical_stack.cuh](https://github.com/rapidsai/cudf/blob/branch-25.02/cpp/src/io/fst/logical_stack.cuh)):
    - map pushes to +1, pops to −1, reads to 0; an inclusive scan gives each operation's depth (a segmented scan when newlines reset the stack);
    - stable radix sort by depth, carrying original positions;
    - a scan over the sorted list copies each push's symbol to the following pops and reads at the same depth;
    - scatter back to original positions, then a final scan fills every remaining byte with the last stack symbol to its left.
3. **Tokenizer PDA.** With the stack symbol known per byte, the pushdown automaton becomes deterministic over pairs: 11 input groups × 3 stack symbols = 33 symbol groups, 11 states (before value, in string, after field name, error, and so on). It emits begin and end tokens for structs, lists, struct members, field names, strings and values. Formats include strict JSON Lines and a **recover** mode in which a second FST drops the tokens of invalid lines; the source notes that "Spark has the special need to ignore everything that comes after the first JSON object" on a line.
4. **Tree and columns.** The patent's claim covers the rest: build a tree from the tokens' nesting, find shared paths in parallel, infer a schema from them, and store data according to it ([US 12,217,002](https://patentsgazette.uspto.gov/week05/OG/html/1531-1/US12217002-20250204.html)). In cuDF, objects map to struct columns and arrays to list columns, including any mix like `list<struct>` ([NVIDIA blog, 2023](https://developer.nvidia.com/blog/gpu-accelerated-json-data-processing-with-rapids/)).

The transducers themselves are simulated in parallel; I could not fetch libcudf's FST simulation source this run (`io/fst/lookup_tables.cuh`), so the claim that it uses ParPaRaw-style multi-state vectors is inferred from the shared author and design, not read.

### Structural Indexes - GpJSON and cuJSON

Readers materialize every field. Analytics often wants three fields out of fifty, so the other family builds an index and evaluates the query on it.

**GpJSON** ([Talluri et al., PVLDB 18(9), 2025](https://www.vldb.org/pvldb/vol18/p3216-bonetta.pdf)), from VU Amsterdam, Politecnico di Milano, TU Eindhoven and Oracle Labs:

- **Kernels per index**, all resident in GPU memory and passed by reference: a newline index (count, then write positions), then escape-carry, escape, quote and string indexes. The string index is the prefix XOR above.
- **One leveled bitmap** holds all structural characters by nesting depth and skips characters inside strings; about 20% less memory than Mison-style per-character bitmaps.
- **JSONPath as bytecode.** Queries compile to instructions like `MOVE_DOWN`, `MOVE_TO_KEY`, `MOVE_TO_INDEX` and `STORE_RESULT`, interpreted by a GPU kernel ([[Query Compilation and JIT on GPUs]]). Static analysis of the query's maximum depth sizes the index buffers up front.
- **Streaming.** 1 GB partitions over multiple CUDA streams, so files larger than GPU memory work ([[Streams, Events and Async Execution]]).
- **Assumptions.** Newline-delimited, well-formed input with no validation; no recursive descent (`$..author`) or open slices.

**cuJSON** ([Vedadi Gargary, Safari Loaliyan, Zhao, ASPLOS 2026](https://dl.acm.org/doi/10.1145/3760250.3762222); [code](https://github.com/AutomataLab/cuJSON)), from the UC Riverside group behind Pison:

- Puts **all three phases** on the GPU: UTF-8 validation, tokenization, and nesting-structure recognition, with low-branch kernels designed to break the dependencies so one large standard JSON file (not only JSON Lines) parses in parallel.
- Output is an array of structural-character positions plus `pair_pos`, mapping each opening bracket to its closing one, so a consumer can skip whole subtrees, as simdjson's tape does.
- The authors report **2.5x** over the best prior GPU JSON parser and **3.6x** over the best CPU parser ([author page](https://ashkanvg.github.io/)). I could not open the ACM full text this run to check datasets and hardware.

### Getting Bytes onto the GPU

Parsing speed only matters if bytes arrive faster than the parser eats them. With transfers overlapped, end-to-end time is roughly

$$T \approx \max\!\left(\frac{n}{B_{\text{link}}},\ \frac{n}{B_{\text{parse}}}\right) + T_{\text{first copy}} + T_{\text{last return}}$$

*In words: the slower of the link and the parser sets the pace, plus the copy that can't overlap at the start and the result that can't overlap at the end.*

- **ParPaRaw, Pascal on PCIe 3.0.** 4.8 GB in 0.44 s is about **10.9 GB/s** end to end, below its 14.2 GB/s on-GPU peak and close to what PCIe 3.0 x16 (15.75 GB/s theoretical, less in practice) carries. The link was the ceiling. Its streaming design double-buffers partitions and carries a partial record across partition boundaries; gains stopped at 128 to 256 MB partitions ([ParPaRaw](https://arxiv.org/pdf/1905.13415)).
- **cuDF on an H100.** 8.2 GB of JSON Lines (28 files, read from the page cache) in **1.5 s** through pylibcudf is about **5.5 GB/s**, far below PCIe Gen5, so here parsing and column building are the ceiling ([NVIDIA, Feb 2025](https://developer.nvidia.com/blog/json-lines-reading-with-pandas-100x-faster-using-nvidia-cudf)). JSON costs more per byte than CSV because of the stack, tokens and tree.
- **Splitting work across readers.** cuDF's `byte_range=(offset, size)` reads every record that **starts** in the range, so adjacent ranges need not align with records; non-adjacent ranges skip or duplicate rows ([cuDF docs, 26.10](https://docs.nvidia.com/cudf/26.10/cudf/io/read-json/)). Reading files straight from NVMe is in [[GPUDirect RDMA and Storage]].

## ***Where It Is Now***
---
*As of December 2026, GPU CSV and JSON reading is production code in cuDF and the tools built on it, while research has moved to indexing and querying JSON without fully loading it.*

| Area | State (Dec 2026) | Source |
|---|---|---|
| cuDF JSON reader | JSON and JSON Lines, nested structs and lists, byte ranges, multiple sources; options for single-quote normalization (Spark's `allowSingleQuotes`), recover-with-null on bad lines, dtype overrides that coerce mixed types to strings, column pruning by schema | [cuDF docs 26.10](https://docs.nvidia.com/cudf/26.10/cudf/io/read-json/), [NVIDIA, Feb 2025](https://developer.nvidia.com/blog/json-lines-reading-with-pandas-100x-faster-using-nvidia-cudf) |
| cuDF JSONL speed | 2 to 6 GB/s on H100; 8.2 GB in 2.1 s via cudf.pandas (133x pandas) and 1.5 s via pylibcudf (4.6x a tuned pyarrow) | [NVIDIA, Feb 2025](https://developer.nvidia.com/blog/json-lines-reading-with-pandas-100x-faster-using-nvidia-cudf) |
| cuDF 26.06 fixes | Large CSV files over 64 MB, CSV overflow guards, JSON batch-size allocation limit, max nesting depth and validation guards in the JSON reader | [v26.06.00 notes](https://newreleases.io/project/github/NVIDIA/cudf/release/v26.06.00) |
| Polars GPU engine | CSV and NDJSON scans run through libcudf; open bug (Oct 26, 2026): values that fail the requested dtype become null silently where Polars CPU raises an error | [NVIDIA/cudf #24836](https://github.com/NVIDIA/cudf/issues/24836) |
| Spark RAPIDS | `get_json_object` on GPU since 22.02; query grouping, sorting and cuDF's data-parallel tokenizer gave 5.6x on an RTX A6000; a retailer job went from 16.7 h to 3.8 h on T4s | [NVIDIA, Jan 2025](https://developer.nvidia.com/blog/accelerating-json-processing-on-apache-spark-with-gpus/) |
| GpJSON | 5 to 6x faster than cuDF on A4000 to A6000 and one fifth of cuDF's 13,948 MB peak memory; 3.2 to 4.5x over simdjson on an A100; only pays off above about 250 MB | [PVLDB 18, 2025](https://www.vldb.org/pvldb/vol18/p3216-bonetta.pdf) |
| cuJSON | ASPLOS 2026; 2.5x over the best prior GPU parser, validation included | [ASPLOS 2026](https://dl.acm.org/doi/10.1145/3760250.3762222), [author page](https://ashkanvg.github.io/) |
| CPU baselines | pyarrow 2 to 3 GB/s at 5 to 20 columns, falling to about 0.6 GB/s at 200 columns; DuckDB 0.2 to 1 GB/s; simdjson still the single-core reference | [NVIDIA, Feb 2025](https://developer.nvidia.com/blog/json-lines-reading-with-pandas-100x-faster-using-nvidia-cudf), [simdjson](https://arxiv.org/html/1902.08318v7) |

Note the gap: GpJSON's 5 to 6x over cuDF compares a query engine that extracts a few paths with a reader that materializes every column. The authors say so themselves.

## ***Trade-offs & Open Problems***
---
*The enumerate-and-scan trick is solved; what stays hard is everything around it: small inputs, memory, error handling, and the step from tokens to typed columns.*

| Trade-off | Detail |
|---|---|
| Enumerate vs speculate | Enumeration costs $\lvert S \rvert$ times the work but never fails. Pison-style speculation guesses one state (for example "outside a string") and repairs on a wrong guess, cheaper per byte but with a fix-up path ([Pison](https://par.nsf.gov/servlets/purl/10222359)). For JSON's 1-bit string state the two meet: the fix is a bit flip. |
| Small inputs | ParPaRaw reached about 50% of peak at 5 MB and 2 to 3 GB/s at 1 MB; each kernel launch costs 5 to 10 µs. GpJSON wants more than 250 MB. A burst of small files is better batched into one call or kept on the CPU. |
| Memory blow-up | Bitmaps, tags, tokens and trees are several times the input. GpJSON's 1 GB partition needed a 105 MB string index and a 211 MB leveled bitmap; cuDF peaked at 13.9 GB and failed above 2 GB of input on a 16 GB A4000 in GpJSON's tests. Byte ranges and batching are the workaround ([[Out-of-Core GPU Query Processing and Spilling]]). |
| Validation | Skipping validation (GpJSON) is faster but trusts the input. cuJSON validates UTF-8 on the GPU; cuDF has strict and recover modes. |
| Error semantics | Readers built for throughput turn bad values into nulls. That is right for Spark's recover mode and wrong for Polars, whose CPU engine raises ([#24836](https://github.com/NVIDIA/cudf/issues/24836)). Reporting the first bad row needs another reduction pass. |
| Schema and mixed types | JSON fields can be missing, change type, or be lists in one record and structs in another. Inferring a schema needs a pass over the whole tree; mixed fields fall back to strings. |
| Long or skewed fields | One 1 MB string field next to millions of short ones wrecks one-thread-per-field conversion; ParPaRaw's block and device levels exist for this. Spark's `get_json_object` hit divergence with multi-KiB strings and fields present in under 0.01% of records. |
| Number parsing | Turning digits into doubles exactly (correct rounding) is branchy per field; none of the sources here study it in depth on GPUs. |
| Coalescing vs chunk size | Small per-thread chunks give parallelism but uncoalesced reads; staging through shared memory fixes it at the cost of occupancy ([[Occupancy and Latency Hiding]]). |

Open questions worth watching: whether GPU readers adopt cuJSON-style full validation without losing throughput; fused parse-and-filter (push JSONPath or CSV predicates into the tokenizer, as GpJSON does, inside cuDF or Velox); and whether NVMe-to-GPU paths make JSON parse speed, not the link, the limit for more users.

## ***Resources***
---
*Primary papers and source code first; vendor posts for production numbers.*

**Papers**
- [ParPaRaw: Massively Parallel Parsing of Delimiter-Separated Raw Data](https://arxiv.org/pdf/1905.13415): Stehle and Jacobsen, PVLDB 13, 2020. The state-transition-vector design, columnar conversion, streaming.
- [GpJSON: High-performance JSON Data Processing on GPUs](https://www.vldb.org/pvldb/vol18/p3216-bonetta.pdf): Talluri, Di Donato et al., PVLDB 18(9), 2025.
- [cuJSON: A Highly Parallel JSON Parser for GPUs](https://dl.acm.org/doi/10.1145/3760250.3762222): Vedadi Gargary, Safari Loaliyan, Zhao, ASPLOS 2026; [code](https://github.com/AutomataLab/cuJSON).
- [Scalable Structural Index Construction for JSON Analytics (Pison)](https://par.nsf.gov/servlets/purl/10222359): Jiang, Qiu, Zhao, PVLDB 14(4), 2021.
- [Parsing Gigabytes of JSON per Second (simdjson)](https://arxiv.org/html/1902.08318v7): Langdale and Lemire.
- [Mison: A Fast JSON Parser for Data Analytics](https://research-collection.ethz.ch/bitstream/handle/20.500.11850/234616/2/p1118-li.pdf): Li et al., PVLDB 10, 2017.
- [Data-Parallel Finite-State Machines](https://microsoft.com/en-us/research/wp-content/uploads/2016/02/asplos302-mytkowicz.pdf): Mytkowicz, Musuvathi, Schulte, ASPLOS 2014.
- [A GPU-accelerated Data Transformation Framework Rooted in Pushdown Transducers](https://par.nsf.gov/servlets/purl/10430766): Nguyen and Becchi, HiPC 2022.

**Source code**
- [cuDF CSV row-offset kernels (csv_gpu.cu)](https://github.com/rapidsai/cudf/blob/branch-25.02/cpp/src/io/csv/csv_gpu.cu)
- [cuDF nested JSON tokenizer (nested_json_gpu.cu)](https://github.com/rapidsai/cudf/blob/branch-25.02/cpp/src/io/json/nested_json_gpu.cu)
- [cuDF logical stack (logical_stack.cuh)](https://github.com/rapidsai/cudf/blob/branch-25.02/cpp/src/io/fst/logical_stack.cuh)
- [US Patent 12,217,002, Parallel processing of hierarchical text](https://patentsgazette.uspto.gov/week05/OG/html/1531-1/US12217002-20250204.html): Stehle and Kimball, NVIDIA.

**Vendor posts and docs**
- [GPU-Accelerated JSON Data Processing with RAPIDS](https://developer.nvidia.com/blog/gpu-accelerated-json-data-processing-with-rapids/): Kimball, Stehle, Natarajan, Feb 2023.
- [JSON Lines Reading with pandas 100x Faster Using NVIDIA cuDF](https://developer.nvidia.com/blog/json-lines-reading-with-pandas-100x-faster-using-nvidia-cudf): Natarajan, Shivakumar, Kimball, Feb 2025.
- [Accelerating JSON Processing on Apache Spark with GPUs](https://developer.nvidia.com/blog/accelerating-json-processing-on-apache-spark-with-gpus/): Ahrens, Evans, Truong, Gao, Jan 2025.
- [cuDF: Working with JSON data (26.10)](https://docs.nvidia.com/cudf/26.10/cudf/io/read-json/)
- [cuDF v26.06.00 release notes](https://newreleases.io/project/github/NVIDIA/cudf/release/v26.06.00) and [cudf-polars CSV/NDJSON null bug #24836](https://github.com/NVIDIA/cudf/issues/24836)

## ***Related Notes***
---
*The automata and scan notes explain the core trick; the reader and dataframe notes show where parsed columns go next.*

- [[GPU Regex and Automata Matching]] — The same composable transition functions, for pattern matching.
- [[Parallel Reduction and Scan]] — The scan that resolves chunk states, offsets and stack depth.
- [[GPU Parquet and File Decoding]] — The binary-format readers next to these text readers.
- [[GPU Databases and Dataframes]] — cuDF and the engines that consume the parsed columns.
- [[GPU String Processing]] — The offsets-plus-chars layout parsed fields land in.
- [[Sorting and Hashing on GPUs]] — Stable radix sort for column tags and the logical stack.
- [[Warp Divergence and Warp-Level Primitives]] — Branchless classification, popcount, ballot and `__ffs`.
- [[Memory Coalescing]] — Why per-thread chunks are staged through shared memory.
- [[Shared Memory and Bank Conflicts]] — Staging tiles and per-block context trees.
- [[Work Stealing and Dynamic Load Balancing]] — Thread, block and device levels for skewed field lengths.
- [[Query Compilation and JIT on GPUs]] — GpJSON's JSONPath bytecode interpreter.
- [[Streams, Events and Async Execution]] — Overlapping transfers and parsing.
- [[GPUDirect RDMA and Storage]] — Reading raw files straight into GPU memory.
- [[Out-of-Core GPU Query Processing and Spilling]] — Batching when indexes outgrow memory.
- [[Occupancy and Latency Hiding]] — Chunk size, shared memory and occupancy.
- [[SIMD Text Search]] — CPU byte classification and simdjson's bitmaps.
- [[Lexing and Parsing]] — Automata, pushdown parsers and tokenizers in compilers.
- [[Grammar-Constrained Decoding]] — Pushdown automata over tokens, the LLM-sampling cousin.
- [[Grammar-Constrained Decoding Kernels]] — The GPU side of constrained decoding: token bitmasks, the apply kernel and CPU-GPU overlap.
