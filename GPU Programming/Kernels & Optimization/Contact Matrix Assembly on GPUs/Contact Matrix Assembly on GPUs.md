---
tags:
  - gpu-programming
  - kernels-and-optimization
  - sparse-matrix
  - contact
  - physics-simulation
  - atomics
  - sorting
  - matrix-free
aliases:
  - Contact Hessian Assembly
  - Contact-Aware Matrix Assembly
  - CAMA
  - Cached Contact Matrix Assembly
status: complete
sources:
  - https://zozo.box.com/s/ylqjobig0bq55eox5evjt49u2tcyqljm
  - https://raw.githubusercontent.com/st-tech/ppf-contact-solver/sigasia-2024/src/cpp/csrmat/csrmat.cu
  - https://raw.githubusercontent.com/st-tech/ppf-contact-solver/sigasia-2024/src/cpp/contact/contact.cu
  - https://raw.githubusercontent.com/st-tech/ppf-contact-solver/sigasia-2024/src/cpp/main/main.cu
  - https://raw.githubusercontent.com/st-tech/ppf-contact-solver/main/crates/ppf-cts-solver/src/kernels/csrmat/dynamic_csr.kernel.cpp
  - https://raw.githubusercontent.com/st-tech/ppf-contact-solver/main/crates/ppf-cts-solver/src/kernels/csrmat/fixed_csr.kernel.cpp
  - https://raw.githubusercontent.com/st-tech/ppf-contact-solver/main/README.md
  - https://st-tech.github.io/ppf-contact-solver/jupyterlab_api/log_channels.html
  - https://wanghmin.github.io/publication/tang-2016-cam/Tang-2016-CAM.pdf
  - https://arxiv.org/pdf/2008.00409
  - https://arxiv.org/pdf/2308.09400
  - https://arxiv.org/pdf/2407.00046
  - https://arxiv.org/pdf/2411.06224
  - https://arxiv.org/pdf/2512.12151v3
  - https://arxiv.org/pdf/2605.04773
  - https://arxiv.org/pdf/2509.00406
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/05-cuda-backend.md
  - https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/09-known-issues-and-roadmap.md
  - https://nvidia.github.io/warp/stable/domain_modules/sparse.html
  - https://docs.nvidia.com/cuda/parallel-thread-execution/index.html
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What One Contact Adds|What One Contact Adds]]
    - [[#Duplicates Are the Whole Story|Duplicates Are the Whole Story]]
    - [[#Three Tiers of Blocks|Three Tiers of Blocks]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Append and Merge per Row (CAMA)|Append and Merge per Row (CAMA)]]
    - [[#The Cached Index Table|The Cached Index Table]]
    - [[#Sort and Reduce by Key|Sort and Reduce by Key]]
    - [[#Memory for 168 Million Contacts|Memory for 168 Million Contacts]]
    - [[#Why Assembly Took 91% of One Benchmark|Why Assembly Took 91% of One Benchmark]]
    - [[#A Count Model of the Lookups|A Count Model of the Lookups]]
    - [[#Skipping the Matrix|Skipping the Matrix]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*An implicit contact solver rebuilds part of its matrix at every Newton step, because contacts come and go. Many contacts write to the same matrix block, so the real work is finding and summing duplicates. How you do that decides whether assembly is a footnote or the whole runtime.*

- **What is being built.** Each contact couples up to four vertices and adds ten $3 \times 3$ blocks to a symmetric matrix. Seven of the ten usually land in slots that already exist. Only three or four need a place in a pattern that changes.
- **Two families.** Either *look up* each block's slot and add with atomics, or *sort* all blocks by position and sum the runs.
- **Caching last step's pattern saves memory, not time.** It was invented so that 168 million contacts fit in 24 GB. Its author warned that it adds work and can make assembly "the most or second most expensive component" ([Ando 2024, supplement D](https://zozo.box.com/s/ylqjobig0bq55eox5evjt49u2tcyqljm)).
- **The 91% case.** The benchmark's authors blame "the inefficient GPU implementation of CSR matrix filling" ([Zheng, Luo and Li](https://arxiv.org/pdf/2512.12151v3)). The source shows three likely causes: the contact search runs twice *inside* the assembly timer, each lookup scans a row from the start, and one thread per row removes duplicates in quadratic time.
- **It has been fixed since.** The solver's current code keeps rows sorted, finds slots by bisection and compares only new entries. A comment in it says the old check was "the difference between a row costing microseconds and a row costing tens of seconds" ([current source](https://raw.githubusercontent.com/st-tech/ppf-contact-solver/main/crates/ppf-cts-solver/src/kernels/csrmat/dynamic_csr.kernel.cpp)).
- **In healthy solvers** assembly is 2% to 29% of the time, and the linear solve usually costs far more ([AGIPC, Table 1](https://arxiv.org/pdf/2605.04773)).

## ***The Problem***
---
*Elastic forces give a matrix whose shape never changes. Contacts give one whose shape changes at every step, and thousands of threads want to write to the same entries at once.*

An implicit solver takes Newton steps, and each one solves $H\,d = -g$ with conjugate gradients ([[Krylov Solvers on GPUs]]). $H$ has one row and column per vertex, and each entry is a $3 \times 3$ block.

For the elastic part, the pattern of nonzero blocks comes from the mesh. You compute it once. Every later assembly is a scatter into known slots.

Contacts break that:

| Difficulty | Why it hurts on a GPU |
|---|---|
| Unknown pattern | You cannot allocate rows before you know the contacts |
| Duplicates | Neighbouring contacts share vertices, so several blocks belong in one slot |
| Write conflicts | Two threads adding to one block need atomics or a grouping step |
| Uneven rows | One crowded vertex can own a row hundreds of times wider than average |
| Repetition | It happens at every Newton iteration, many times per frame |

CAMA put the root cause in one line: "the structure of the matrix varies over time and must be rebuilt in each time step" ([Tang et al. 2016](https://wanghmin.github.io/publication/tang-2016-cam/Tang-2016-CAM.pdf)).

## ***Foundations***
---
*Three facts shape every design: how many blocks a contact writes, how often two contacts write the same one, and how many of those blocks already have a home.*

### What One Contact Adds

Take a vertex touching a triangle. The contact point is a weighted mix of the four vertices, with weights $w = (1, -b_1, -b_2, -b_3)$. If $K$ is the contact's $3 \times 3$ stiffness, the block for vertices $i$ and $j$ is

$$H_{ij} = w_i \, w_j \, K$$

In plain words: one small matrix, copied sixteen times with different scale factors. $H$ is symmetric, so ten blocks are enough (four on the diagonal and six above it).

An edge touching an edge also involves four vertices and ten blocks.

### Duplicates Are the Whole Story

Call the number of incoming blocks divided by the number of distinct slots the **duplication factor**, $D$.

Picture a sheet lying on another. A vertex near the middle of a triangle fan touches several triangles, and most of them share vertices. In this note's model (see [[#A Count Model of the Lookups|below]]), $D$ is about 5 for two sheets at a small contact distance and about 8 for a dense pile.

So the final matrix is small and the stream that builds it is large. Every method is a way to get from one to the other. It is the same problem as a database group-by, with the pair $(i, j)$ as the key and "sum" as the aggregate ([[Group-By Aggregation Kernels on GPUs]]).

### Three Tiers of Blocks

Not all ten blocks are equal. For a vertex-triangle contact:

| Tier | Blocks per contact | Pattern | Slot found by |
|---|---|---|---|
| Diagonal | 4 | One per vertex, always there | Vertex number |
| Mesh | 3 (the triangle's edges) | Fixed at start-up | Search in a short sorted row |
| Contact | 3 (vertex to each corner) | Changes | Cache, hash or sort |

An edge-edge contact has 4, 2 and 4.

Checking the cheap tiers first removes 60% to 70% of the blocks before the hard part starts. This is why Ando's solver tries the mesh pattern first and falls back to the changing one:

- `if (!fixed.push(i, j, val)) dyn.push(i, j, val);` ([contact.cu](https://raw.githubusercontent.com/st-tech/ppf-contact-solver/sigasia-2024/src/cpp/contact/contact.cu))

Barrier-Augmented Lagrangian splits storage the same way: a dense vector for the diagonal, a fixed structure for mesh neighbours, and a coordinate list for contacts ([Section 5.1](https://arxiv.org/pdf/2407.00046)). That list is applied as it is, block by block with atomics. The paper does not say whether duplicates are merged.

## ***How We Got Here***
---
*The field first learned to rebuild the pattern on the GPU, then to avoid building it at all, then to build it by sorting. Memory pressure produced a fourth route, which reuses last step's pattern.*

- **2016, CAMA.** Contact-Aware Matrix Assembly builds block rows on the GPU in four stages: count, fill, remove duplicates, compact. Together with its new collision handling, it reports 10.2 to 15.4 times over a simple GPU version, on Kepler cards ([Tang et al.](https://wanghmin.github.io/publication/tang-2016-cam/Tang-2016-CAM.pdf)).
- **2020, P-Cloth.** The same stages on several GPUs. Each GPU first collects every element that touches its rows, then assembles with no communication. It switches to a padded block-ELL layout, because multiplying is all it does with the matrix, and on four GPUs its assembly is 2.2 to 2.7 times faster than CAMA ([P-Cloth](https://arxiv.org/pdf/2008.00409)).
- **2023 to 2024, GIPC.** Skips the global matrix. Each conjugate-gradient iteration multiplies the small per-contact matrices directly ([GIPC](https://arxiv.org/pdf/2308.09400)).
- **December 2024, cached assembly.** Ando keeps last step's column indices as a cache, so contacts that persist need no new memory ([supplements D and G](https://zozo.box.com/s/ylqjobig0bq55eox5evjt49u2tcyqljm)).
- **2025, StiffGIPC.** Returns to an assembled matrix, built by sorting 64-bit keys and summing runs with warp-level reductions. Its symmetric multiply is about ten times faster than GIPC's matrix-free one in its own test ([StiffGIPC](https://arxiv.org/pdf/2411.06224)).
- **2026, incremental engineering.** libuipc and the ZOZO solver both rework this path, described in [[#Where It Is Now|Where It Is Now]].

## ***How It Works***
---
*The lookup family counts, reserves, fills with atomics and cleans up. The sort family writes everything, orders it and sums it. The first is limited by its searches, the second by its memory.*

### Append and Merge per Row (CAMA)

1. **Count.** Visit every contact. For each block, bump a counter for its row.
2. **Reserve.** A prefix sum turns counters into row offsets ([[Parallel Reduction and Scan]]).
3. **Fill.** Visit every contact again. Each block claims a slot in its row with an atomic fetch-and-add.
4. **Merge.** One thread per row removes duplicates.

CAMA does step 4 with "a simple serial merge/sort operator" per row, all rows in parallel. It writes indices first and adds values with atomics after the pattern is compact.

The weakness is step 3. The reserved space must hold *every* incoming block, duplicates included, so it is $D$ times larger than the result.

### The Cached Index Table

Contacts tend to last. Two sheets resting on each other touch at nearly the same places one step later. Ando's version therefore starts each row with last step's column indices:

```mermaid
flowchart TD
    A["Last step's columns, per row"] --> B["Dry pass: visit contacts"]
    B --> C{"Column already<br/>in the cache?"}
    C -- yes --> D["Reserve nothing"]
    C -- no --> E["Row counter += 1"]
    D --> F["Prefix sum:<br/>cached + new slots"]
    E --> F
    F --> G["Copy cached columns in,<br/>clear all values"]
    G --> H["Fill pass: visit contacts again"]
    H --> I{"In the cache?"}
    I -- yes --> J["Atomic add into that block"]
    I -- no --> K["Append (column, block)"]
    J --> L["Per row: merge duplicates,<br/>drop untouched entries"]
    K --> L
    L --> M["Compact columns become<br/>the next cache"]
```

The core of it, as this note's sketch of the scheme in the 2024 source:

```cuda
struct Row { unsigned *col; float *val; unsigned cached; unsigned head; };

__device__ void addBlock(Row &r, unsigned j, const float b[9]) {
  for (unsigned k = 0; k < r.cached; ++k)       // linear scan of the cached part
    if (r.col[k] == j) {
      for (int c = 0; c < 9; ++c)
        atomicAdd(&r.val[9 * k + c], b[c]);     // slot known: nine atomic adds
      return;
    }
  unsigned k = atomicAdd(&r.head, 1u);          // slot unknown: claim a new one
  r.col[k] = j;                                 // only this thread writes slot k
  for (int c = 0; c < 9; ++c) r.val[9 * k + c] = b[c];
}
```

- **The scan** reads the row from its start, so its cost grows with row width.
- **Nine atomic adds** per block in this sketch, one per float. A half-updated block does no harm, since nobody reads it until the pass ends ([[CUDA Memory Model and Atomics]]). On Hopper and later, `atomicAdd` also takes a `float4`, atomic per float, so three adds are enough if blocks are padded or the writes are shifted to 16-byte boundaries. No contact solver read here does this ([[Vector Atomics and Multi-Float Reductions]]).
- **The append path** needs one atomic. `r.head` starts at `r.cached`, and the dry pass guarantees there is room.
- **Appended blocks may repeat each other.** A new column written by five contacts takes five slots until the merge step.

The multiply then needs the lower triangle too. Rather than store it, the solver builds a second index that *points* to the upper blocks, which the supplement calls "two orders of magnitude faster than explicit fill-ins".

### Sort and Reduce by Key

The other family asks nothing about last step ([StiffGIPC, Section 6.2](https://arxiv.org/pdf/2411.06224); [AGIPC supplement](https://arxiv.org/pdf/2605.04773)):

1. **Emit** every block as a triplet (row, column, $3 \times 3$ values).
2. **Key** each with 64 bits: row in the upper half, column in the lower.
3. **Radix-sort** the keys. Carrying a 4-byte index is cheaper than moving a 36- or 72-byte block, and libuipc then reads the blocks through that index ([[Sorting and Hashing on GPUs]]).
4. **Mark** where the key changes. A prefix sum over the marks gives each triplet its output slot.
5. **Sum** each run. Warps reduce their own 32 lanes in registers and use an atomic only for runs that cross a warp boundary ([[Segmented Reductions and Sorts on GPUs]]).

Step 5 is where the atomics go away. StiffGIPC's version beats CUB's reduce-by-key by 1.2 to 1.4 times at typical FEM duplication. It also handles $12 \times 12$ blocks, for which CUB would not compile.

The output has a bonus: triplets come out sorted by row, and half the matrix is enough. StiffGIPC's measured multiply speeds, relative to cuSPARSE's block format:

| Multiply | Speed |
|---|---|
| Unsorted triplets with atomics | 0.16 |
| GIPC's matrix-free | 0.18 |
| cuSPARSE CSR | 0.75 |
| cuSPARSE BSR | 1.00 |
| Sorted, symmetric (StiffGIPC) | **1.85** |

In plain words: the sort pays for itself in the solve, because an assembled matrix is multiplied dozens to hundreds of times.

**A trick for rigid bodies.** When a contact touches stiff bodies, each vertex block becomes a $12 \times 12$ block, sixteen times bigger. StiffGIPC first sums the $3 \times 3$ blocks per vertex pair and only then expands. That ordering alone was worth nearly 5 times over a single-level reduction.

### Memory for 168 Million Contacts

Ando's five-cylinder scene peaked at 168.35 million contacts on a 24 GB card ([[Cubic Barrier and Dynamic Contact Stiffness]]). A stored FP32 block costs 40 bytes: nine floats and a column index. This note's arithmetic, if every contact is vertex-triangle:

| Scheme | Blocks held at peak | Memory |
|---|---|---|
| All ten blocks per contact, no tiers | 1,684M | 67 GB |
| Contact tier only, duplicates kept | 505M | 20 GB |
| Contact tier, $D = 5$, perfect cache (44 bytes with its index) | 101M | 4.4 GB |

- **Tiers** are worth 3.3 times.
- **Caching** is worth up to $D$ times more. The supplement says duplicates can take "an order of magnitude more memory than actually needed".
- **The cache is cheap.** It adds one 4-byte index per slot, from 40 to 44 bytes.
- **Sorting has the same problem.** It must hold the full stream, plus 64-bit keys and a second buffer for the sort.

### Why Assembly Took 91% of One Benchmark

[[Cubic Barrier and Dynamic Contact Stiffness]] records the test: 1.15 million contacts, 452.92 s per time step, of which 414.42 s is the "Hess" column ([Table 1](https://arxiv.org/pdf/2512.12151v3)). At 33.13 Newton iterations per step, that is **12.5 s for each assembly**, or about 92,000 contacts per second. The conjugate-gradient solve took 0.9 s per iteration.

The paper gives one reason, "the inefficient GPU implementation of CSR matrix filling". The solver's `sigasia-2024` branch is kept to match the paper, and its README says it is "not optimized for best performance" ([README](https://raw.githubusercontent.com/st-tech/ppf-contact-solver/main/README.md)). It shows what that can mean:

1. **The search is inside the timer.** The function that adds contact blocks walks the BVH itself, in the same kernel. No contact list is stored: `for (int stage = 0; stage < 2; ++stage)` runs the whole traversal once to count and once to fill ([contact.cu](https://raw.githubusercontent.com/st-tech/ppf-contact-solver/sigasia-2024/src/cpp/contact/contact.cu)). The call sits between the `"matrix assembly"` log's push and pop ([main.cu](https://raw.githubusercontent.com/st-tech/ppf-contact-solver/sigasia-2024/src/cpp/main/main.cu)). So this number is not pure assembly.
2. **Each lookup scans.** In both passes, each block compares its column with the cached entries one by one.
3. **The merge is quadratic.** One thread per row compares every entry with every distinct entry before it ([csrmat.cu](https://raw.githubusercontent.com/st-tech/ppf-contact-solver/sigasia-2024/src/cpp/csrmat/csrmat.cu)).

The third is the one that explodes. A row with $n$ distinct entries costs about $n^2/2$ comparisons on *one* thread, while the other 31 lanes of its warp and the rest of the GPU wait. At $n = 20{,}000$ that is 200 million.

The author's own later comment describes this: "a row of tens of thousands would cost hundreds of millions of comparisons on a single thread", with a step that "costs tens of seconds instead of a fraction of one" ([current source](https://raw.githubusercontent.com/st-tech/ppf-contact-solver/main/crates/ppf-cts-solver/src/kernels/csrmat/dynamic_csr.kernel.cpp)).

> **How sure is this?** The code structure is read from source. Which of the three dominated the 12.5 s is this note's inference. No published profile was found. The benchmark paper says only that it used the official repository, not which branch or date, so it may have run the branch that is not tuned for speed.

### A Count Model of the Lookups

This note counted comparisons on a CPU for stacks of cloth grids with vertex-triangle contacts, sliding a little between two steps. Only the contact tier is counted. "Hit rate" is the share of blocks found in last step's pattern.

| Scene | Slide (edge lengths) | $D$ | Hit rate | Slots, no cache / cache |
|---|---|---|---|---|
| Loose stack, 11 contacts per vertex | 0.02 | 5.2 | 100% | 5.2x |
| Loose stack, 10 per vertex | 1.0 | 5.1 | 56% | 1.5x |
| Tight stack, 41 per vertex | 0.02 | 6.6 | 100% | 6.6x |
| Dense pile, 220 per vertex | 0.02 | 8.1 | 100% | 7.9x |
| Dense pile, 200 per vertex | 1.0 | 8.0 | 51% | 1.6x |

Now the comparisons per incoming block, for the same rows:

| Scene | No cache, merge only | Cached, linear scan (two passes + merge) | Sorted cache, bisection |
|---|---|---|---|
| Loose, 0.02 | 3.8 | 8.7 | 6.3 |
| Loose, 1.0 | 3.4 | 15.2 | 8.1 |
| Tight, 0.02 | 11.2 | 24.5 | 9.2 |
| Dense, 0.02 | 47.3 | 102.5 | 13.3 |
| Dense, 1.0 | 45.5 | 196.5 | 17.7 |

What it shows:

- **The linear cache does 2.2 to 4.5 times as many comparisons as no cache.** It pays in time to save memory, as its author said.
- **A stale cache is the worst case.** Move by one edge length per step and half the lookups scan the whole row in vain, then append anyway. The memory saving falls to about 1.5 times.
- **Sorting the row removes the dependence on width.** From 11 to 220 contacts per vertex, bisection goes from 6 to 13 comparisons. The linear version goes from 9 to 103.
- **These scenes are even.** No row has more than 119 distinct entries. One large triangle under a finely meshed cloth can produce the very wide rows behind the quadratic blow-up.

The model counts comparisons only. It says nothing about traversal time, atomics or memory speed.

### Skipping the Matrix

Matrix-free methods apply contacts directly inside the solver. There are three versions, and they differ a lot:

| Version | Stored per contact | Cost per multiply |
|---|---|---|
| Recompute everything | Nothing | Search, derivatives and atomics each time |
| Store the local matrix | Up to 144 floats | Read all of it, 12 atomic adds |
| Store the factors $w$ and $K$ | 4 indices, 4 weights, 6 floats = 56 bytes | Below |

Ando rejects the first as expensive "at every CG iteration", and the second as "more memory-consuming than the full matrix assembly" because of duplicates.

The third uses the structure from [[#What One Contact Adds|above]]. Since $H_{ij} = w_i w_j K$:

$$y_i \mathrel{+}= w_i \, K \Big(\sum_j w_j x_j\Big)$$

```cuda
__device__ void applyContact(const int v[4], const float w[4], const float3x3 &K,
                             const float3 *x, float3 *y) {
  float3 s = make_float3(0.f, 0.f, 0.f);
  for (int a = 0; a < 4; ++a) s += w[a] * x[v[a]];      // motion at the contact point
  float3 f = K * s;                                     // force there
  for (int a = 0; a < 4; ++a) atomicAdd3(&y[v[a]], w[a] * f);  // spread it back
}
```

- **First loop:** interpolate the four vertex motions to the contact point.
- **Middle line:** one $3 \times 3$ multiply instead of sixteen.
- **Last loop:** give each vertex its share, with three atomic float adds each (`atomicAdd3` is a helper, not a CUDA function).

This note checked it against the assembled matrix on 200 random contact sets in double precision. They agreed to $2 \times 10^{-14}$.

**When is it smaller?** The assembled contact tier costs $3 \times 40 / D$ bytes per vertex-triangle contact. That equals 56 at $D \approx 2.1$. With fewer duplicates the factored form reads less. At $D = 5$ it reads 2.3 times more, and still needs 12 atomic adds per contact in every multiply. So it suits sparse, scattered contact and few solver iterations. No published GPU comparison of this form was found.

## ***Where It Is Now***
---
*As of December 2026, assembled and symmetric is the common choice for GPU barrier solvers. The active work is on doing less sorting, fewer atomics and shorter searches.*

- **ZOZO's solver (main branch, last commit December 19, 2026)** keeps the cached design and changes its searches ([dynamic_csr](https://raw.githubusercontent.com/st-tech/ppf-contact-solver/main/crates/ppf-cts-solver/src/kernels/csrmat/dynamic_csr.kernel.cpp)):
    - Cached columns stay sorted, so a lookup bisects.
    - Cached entries are never compared with each other. Only the new ones are sorted (heapsort, chosen because it has no bad case) and summed.
    - A write past a row's reserved space is refused, so it cannot land in the next row.
    - Elements whose pattern never changes use a stored slot number instead of a search ([fixed_csr](https://raw.githubusercontent.com/st-tech/ppf-contact-solver/main/crates/ppf-cts-solver/src/kernels/csrmat/fixed_csr.kernel.cpp)).
    - Its log now splits the timer. `asm-contact` covers the contact part, with the CSR fill and the rebuild of the changing matrix ([log channels](https://st-tech.github.io/ppf-contact-solver/jupyterlab_api/log_channels.html)).
- **libuipc** sorts. Lower-triangle triplets get a key that sends them to the back, blocks are read through the sorted index, and one host read per conversion remains ([backend guide](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/05-cuda-backend.md)). On its benchmark case 46 in August 2026, contact assembly cost 4.47 ms per Newton iteration and the final conversion 1.86 ms ([roadmap](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/09-known-issues-and-roadmap.md)).
    - *One removal:* forwarding raw triplets instead of sorting them twice cut the contact stage by 22%.
    - *One failure:* splitting vertex-triangle and edge-edge contacts into separate launches made it slower, 7.67 ms against 4.52.
- **The barrier-free solver** stores the upper triangle in block rows and sums same-pair blocks inside a warp. On the 91% scene its whole Hessian stage takes 0.762 s per step, 14% of its time, in double precision and with half as many contacts ([Section 5](https://arxiv.org/pdf/2512.12151v3)).
- **Share of runtime.** Across seven scenes, gradient and Hessian building is 1.6% to 20% in StiffGIPC and 5.2% to 28.9% in AGIPC. The share rises in AGIPC mainly because its solve got faster ([AGIPC](https://arxiv.org/pdf/2605.04773)).
- **General tools have caught up in part.** Warp (1.19 documentation) can reuse a triplet-to-block mapping, keep a fixed topology, or leave spare room in each row, and offers atomic or atomic-free summing ([Warp sparse](https://nvidia.github.io/warp/stable/domain_modules/sparse.html)). A 2026 automatic-differentiation system for meshes inserts contact pairs into a double-buffered CSR matrix, and says itself that CSR "is not an ideal format for incremental insertion" ([Locality-Aware Automatic Differentiation](https://arxiv.org/pdf/2509.00406)).

## ***Trade-offs & Open Problems***
---
*Choose by what you are short of. Memory pushes toward a cache, speed at normal sizes toward sorting, and very sparse contact toward no matrix at all.*

| Method | Peak memory | Search cost | Atomics | Suits |
|---|---|---|---|---|
| Append and merge (CAMA) | $D\,\times$ result | Per-row merge | One per block | Modest contact counts |
| Cached, linear scan | Near result if contacts persist | Grows with row width | Nine per hit | Nothing, now that sorted caches exist |
| Cached, sorted rows | Same | Logarithmic, plus sorting new entries | Nine per hit | Huge, slow-moving contact |
| Sort and reduce | $D\,\times$ result, plus keys and buffer | Radix passes, independent of row width | Only across warps | The usual case |
| Factored matrix-free | 56 bytes per contact | None | 12 per contact, every multiply | Few duplicates, few iterations |

Practical rules:

- **Count wide rows.** Log the widest row, not only the total. A single row can stall a step, and an average hides it.
- **Check what your timer covers.** Two papers' "assembly" columns may differ by a whole collision search.
- **Store the contact list.** If the count and fill passes both walk the tree, you pay for the search twice. A list costs memory, which is the reason to skip it at 100 million contacts.
- **Expect run-to-run differences.** Atomic adds land in any order, and FP32 addition depends on order. In this note's test, summing five random positive floats in two orders gave a different last bit 33% of the time, so about 97% of $3 \times 3$ blocks changed. libuipc reports the same kind of "last-bit value differences" from its cross-warp sums. Fixes are in [[Deterministic Scatter-Adds by Conflict-Free Scheduling]] and [[Reproducible Floating-Point Summation]].

Open questions:

- **No shared benchmark.** The sources read here have no test of cached, sorted and matrix-free assembly on the same contacts and GPU.
- **Reusing the sort.** If most contacts persist, most keys are already in order. Sorting only the new ones and merging ([[Merge Path Partitioning]]) should combine the two families. The ZOZO code does this per row. No source read here does it for a global triplet list. [[Incremental Sorting of Slowly Changing Keys on GPUs]] works out when it would pay: contacts arrive in random order, so finding the old ones costs a lookup each, and one random read costs about 40% of a full 64-bit sort per element.
- **Hash tables.** A device hash from $(i, j)$ to slot would remove both the scan and the sort. No GPU contact solver among the sources uses one.
- **Fast-sliding contact.** The cache's value falls just when contacts multiply, and no source reports hit rates from real scenes.
- **Not confirmed.** Whether ZOZO's current code still searches for contacts twice. The kernel files read here do not include the driver that calls them.

## ***Resources***
---
*The two supplements explain the cached scheme better than the paper. The old and new source files side by side show what was wrong with it.*

- [Ando, supplementary documents 1 and 2](https://zozo.box.com/s/ylqjobig0bq55eox5evjt49u2tcyqljm): Section D (idea, cost warning, memory), Section G (data layout, all passes in pseudocode).
- ZOZO solver, 2024 branch: [csrmat.cu](https://raw.githubusercontent.com/st-tech/ppf-contact-solver/sigasia-2024/src/cpp/csrmat/csrmat.cu), [contact.cu](https://raw.githubusercontent.com/st-tech/ppf-contact-solver/sigasia-2024/src/cpp/contact/contact.cu), [main.cu](https://raw.githubusercontent.com/st-tech/ppf-contact-solver/sigasia-2024/src/cpp/main/main.cu). Current: [dynamic_csr](https://raw.githubusercontent.com/st-tech/ppf-contact-solver/main/crates/ppf-cts-solver/src/kernels/csrmat/dynamic_csr.kernel.cpp), [fixed_csr](https://raw.githubusercontent.com/st-tech/ppf-contact-solver/main/crates/ppf-cts-solver/src/kernels/csrmat/fixed_csr.kernel.cpp).
- [Tang et al., CAMA (2016)](https://wanghmin.github.io/publication/tang-2016-cam/Tang-2016-CAM.pdf): the original four-stage GPU assembly.
- [Li et al., P-Cloth (2020)](https://arxiv.org/pdf/2008.00409): multi-GPU assembly, Section 3.2.
- [Huang et al., StiffGIPC](https://arxiv.org/pdf/2411.06224): Section 6, sort-based assembly and symmetric multiply, Figures 15 to 18.
- [Zheng, Luo and Li, barrier-free IPC v3](https://arxiv.org/pdf/2512.12151v3): the 91% benchmark, Section 6.4.
- [AGIPC](https://arxiv.org/pdf/2605.04773): assembly and solve times side by side, Table 1.
- [GIPC](https://arxiv.org/pdf/2308.09400) and [Barrier-Augmented Lagrangian](https://arxiv.org/pdf/2407.00046): solving without a merged contact matrix.
- [libuipc backend guide](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/05-cuda-backend.md) and [roadmap](https://raw.githubusercontent.com/spiriMirror/libuipc/main/agent_docs/09-known-issues-and-roadmap.md): stage timings and rejected experiments.

## ***Related Notes***
---
*The solvers that need this matrix, and the primitives it is built from.*

- [[Cubic Barrier and Dynamic Contact Stiffness]] — The solver behind the cached scheme and the 91% benchmark.
- [[TOI Locking and Barrier-Free Penetration-Free Solvers]] — The solver on the other side of that benchmark.
- [[Collision-Free Line Searches in GPU IPC]] — Where the Newton direction goes next.
- [[Sparse Linear Algebra on GPUs]] — Block formats and the multiply that follows assembly.
- [[Krylov Solvers on GPUs]] — The solve that decides whether assembling pays.
- [[Segmented Reductions and Sorts on GPUs]] and [[Sorting and Hashing on GPUs]] — The two halves of sort-based assembly.
- [[Incremental Sorting of Slowly Changing Keys on GPUs]] — When reusing last step's order beats sorting again.
- [[Group-By Aggregation Kernels on GPUs]] — The same problem in databases, with hash tables compared to sorting.
- [[CUDA Memory Model and Atomics]] — What the atomic adds cost and guarantee.
- [[Vector Atomics and Multi-Float Reductions]] — Adding a block with three atomics instead of nine.
- [[Deterministic Scatter-Adds by Conflict-Free Scheduling]] — Getting the same bits every run.
- [[GPU Rigid-Body Contact Manifolds and Persistence]] — Matching contacts between steps, for warm starts instead of slots.
- [[Packed Memory Arrays on GPUs]] — Sorted storage with gaps for structures that keep changing.
- [[Approximate Contact Search on GPUs]] — The search that feeds this stage.
- [[Changing Contact Filters While a Simulation Runs]] — Another stored pattern that can go stale.
