---
tags:
  - gpu-programming
  - kernels
  - sparse
  - sparse-lu
  - level-scheduling
  - static-pivoting
  - shared-memory
  - synchronization
  - code-generation
  - batched
aliases:
  - Block-Level Sparse LU
  - Level-Scheduled Sparse LU
  - Sparse LU per Thread Block
  - Static-Pivot Sparse LU in Shared Memory
status: complete
sources:
  - https://arxiv.org/pdf/1908.00204
  - https://intra.ece.ucr.edu/~stan/project/glu/glu_proj.htm
  - https://www.ssslab.cn/assets/papers/2021-zhao-sflu.pdf
  - https://arxiv.org/pdf/2306.14337
  - https://ar5iv.arxiv.org/html/2101.02270
  - https://scholarsmine.mst.edu/ele_comeng_facwork/2663
  - https://arxiv.org/pdf/2610.28917
  - https://kpp.readthedocs.io/en/stable/output/code_f90.html
  - https://gmd.copernicus.org/preprints/gmd-2017-63/gmd-2017-63.pdf
  - https://ar5iv.labs.arxiv.org/html/1705.06575
  - https://www.cs.toronto.edu/~mmehride/papers/HDag.pdf
  - https://core.ac.uk/download/49556029.pdf
  - https://arxiv.org/pdf/2411.14082
  - https://arxiv.org/html/2405.17363v1
  - https://ar5iv.labs.arxiv.org/html/2004.05371
  - https://www.csm.ornl.gov/srt/conferences/Scala/2023/paper_1.pdf
  - https://arxiv.org/pdf/2602.14289
  - https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html
created: 2026-12-19
updated: 2026-12-19
---

# Level-Scheduled Sparse LU Inside One Thread Block

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Static Pivots Make the Work Known in Advance|Static Pivots Make the Work Known in Advance]]
    - [[#The Elimination Tree Sets the Levels|The Elimination Tree Sets the Levels]]
    - [[#Right-Looking, Left-Looking and the Double-U Hazard|Right-Looking, Left-Looking and the Double-U Hazard]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Offline Pipeline|The Offline Pipeline]]
    - [[#A Table-Driven Level Kernel, Line by Line|A Table-Driven Level Kernel, Line by Line]]
    - [[#Worked Example - Barriers, Flops and Bytes on a 50-Unknown Pattern|Worked Example: Barriers, Flops and Bytes on a 50-Unknown Pattern]]
    - [[#Shared-Memory Layout of the Nonzeros|Shared-Memory Layout of the Nonzeros]]
    - [[#Tables vs Straight-Line Code|Tables vs Straight-Line Code]]
    - [[#Fewer Barriers - Coarsening and Sync-Free Variants|Fewer Barriers: Coarsening and Sync-Free Variants]]
    - [[#The Triangular Solves Use the Same Levels|The Triangular Solves Use the Same Levels]]
    - [[#When a Static Pivot Fails|When a Static Pivot Fails]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*When many small sparse systems share one nonzero pattern and one pivot order, the whole LU factorization becomes a fixed list of divides and multiply-subtracts that can be grouped into levels ahead of time. One thread block then factors one system in shared memory with a barrier between levels instead of a barrier per elimination step, which cuts arithmetic, memory and barriers at once, but leaves the threads with very little to do between barriers.*

- **The idea.** Fix the ordering and pivots offline (static pivoting), compute the fill and the elimination tree, and group pivot columns whose work is independent into levels. All columns in a level are eliminated in parallel; a `__syncthreads()` separates levels. This is the GPU circuit-simulation recipe of GLU, moved from one large matrix per GPU to one small matrix per block ([GLU3.0](https://arxiv.org/pdf/1908.00204), [[Sparse Triangular Solve Kernels]]).
- **What it buys.** On this note's 50-unknown example (a 7 × 7 grid plus one dense border row and column, like temperature in a chemistry Jacobian), nested dissection gives 16 levels and 4,140 flops against 49 elimination steps and 82,075 flops for dense LU: 20× less arithmetic, 3× fewer barriers and 4× less shared memory (5.0 KB vs 20 KB in FP64).
- **What it costs.** Barriers fall less than flops, so the work between barriers shrinks: about 130 flops per barrier instead of about 840, roughly 2 per thread in a 64-thread block. The dense border also funnels the updates of every independent column into one entry. Latency, not arithmetic, sets the speed, more so than for dense LU ([[Block-per-Cell Implicit Integrators on GPUs]]).
- **Generated per pattern.** The schedule is a property of the sparsity pattern, so it is generated once per mechanism or network, either as index tables (KPP, KROME-X) or as straight-line code (Sympiler-style), and then reused for every cell, contingency or Newton step ([KPP docs](https://kpp.readthedocs.io/en/stable/output/code_f90.html), [KROME-X](https://arxiv.org/pdf/2610.28917), [Sympiler](https://ar5iv.labs.arxiv.org/html/1705.06575)).
- **Status, December 2026.** Level-scheduled and sync-free sparse LU are established for single large circuit and power-grid matrices, and batched sparse LU for power flow puts different systems on different threads. KROME-X tried a team-of-threads Newton-matrix kernel that factored 3–30× faster at 28 and 34 equations, but whole integrations were usually slower and it is "not part of the released code" ([KROME-X](https://arxiv.org/pdf/2610.28917)). No released library was found that ships a level-scheduled sparse LU inside one thread block.

## ***The Problem***
---
*Mid-sized sparse systems that repeat millions of times fit badly into both standard GPU factorization designs. Dense batched LU wastes most of its work on zeros and most of its memory on them too; a large-matrix sparse solver has too little work per matrix to fill a GPU.*

- **The workload.** Implicit chemistry integrators solve a Newton system $I - \gamma J$ per grid cell; power-flow and contingency studies solve a Jacobian per case; circuit simulators refactor the same matrix every Newton step. In each case the nonzero pattern is fixed and only the values change ([[Batched Stiff Chemistry Integration on GPUs]], [[Batched Sparse Direct Solvers on GPUs]], [GLU3.0](https://arxiv.org/pdf/1908.00204)).
- **Dense wastes the sparsity.** A 655-species chemistry network's factors fill only 11% of the matrix, so a sparse factorization takes 73× fewer operations; on one CPU core the generated sparse LU took 2.17 s against 4.75 s for dense LAPACK and 17.4 s for KLU ([KROME-X](https://arxiv.org/pdf/2610.28917)).
- **One thread per system runs out of room.** KROME-X runs each cell's factorization in one thread; its device kernel, in which "Each thread factorizes its own dense matrix in global memory", is latency-bound at 6% occupancy with 255 registers per thread, and "Networks of hundreds of species currently remain faster on the CPU, even with sparse LU on the GPU, due to the GPU's memory limit" ([KROME-X](https://arxiv.org/pdf/2610.28917), [[Register Pressure and Spilling]]). The KPP CUDA port of an atmospheric mechanism needed about 50 KB of stack per cell for 155 species, "which exceeds on-chip capacity" in the authors' terms ([EMAC GPU paper](https://gmd.copernicus.org/preprints/gmd-2017-63/gmd-2017-63.pdf)).
- **A dense block LU is barrier-bound.** Giving each system a block with the dense matrix in shared memory removes divergence and spilling, but a dense LU needs about two barriers per elimination step, and each thread does only about 15 flops between them at 54 unknowns ([[Block-per-Cell Implicit Integrators on GPUs]]).
- **The question.** Can one block factor one sparse system in shared memory with far fewer barriers, bytes and flops, using a schedule computed once from the pattern?

## ***Foundations***
---
*Three facts make the design possible: a fixed pivot order turns the factorization into a fixed task graph, the elimination tree of that graph decides how many parallel steps are needed, and the direction of the updates decides whether two columns in one level can collide.*

### Static Pivots Make the Work Known in Advance

Gaussian elimination with partial pivoting chooses each pivot row from the current values, so the fill and the operation list are only known as the factorization runs. If the row and column orders are fixed before any numbers are seen, everything except the values is known offline:

| Decided offline | Decided at run time |
|---|---|
| Row and column ordering (fill-reducing, maybe a matching for large diagonals) | The values of $A$ |
| Fill pattern of $L$ and $U$ | The multipliers $L_{ik} = A_{ik} / U_{kk}$ |
| Every update $A_{ij} \mathrel{-}= L_{ik} U_{kj}$ as a triple of positions | The result of each update |
| Which updates can run together (levels) | Whether a pivot came out too small |

KPP, the chemical kinetics code generator, works exactly this way: KppDecomp "performs an in-place, non-pivoting, sparse LU decomposition", "Since the sparsity structure accounts for fill-in, all elements of the full LU decomposition are actually stored", and the index vectors "are constant as the sparsity pattern of the Jacobian does not change during the computation" ([KPP docs](https://kpp.readthedocs.io/en/stable/output/code_f90.html)). KROME-X's sparse LU likewise "avoids the pivoting and the analysis, its structure being fixed when the code is generated" ([KROME-X](https://arxiv.org/pdf/2610.28917)). Circuit and power-grid solvers get the same property by refactorization: factor the first matrix with pivoting on the CPU (KLU), then reuse that pivot sequence on the GPU ([ACOPF solvers](https://arxiv.org/pdf/2306.14337), [Wang et al.](https://ar5iv.arxiv.org/html/2101.02270)).

### The Elimination Tree Sets the Levels

Write step $k$ for the elimination of pivot $k$: it divides column $k$ below the diagonal by $U_{kk}$ and subtracts the outer product of that column and row $k$ from the trailing matrix. Step $k$ must wait for step $j < k$ whenever step $j$ changes something in row or column $k$. For a matrix with a symmetric pattern (or $A + A^T$), these waits form the **elimination tree**: the parent of $j$ is the first row below $j$ with a nonzero in column $j$ of $L$.

$$
\text{parent}(j) = \min\{\, i > j : L_{ij} \neq 0 \,\}, \qquad \text{level}(k) = 1 + \max_{\text{child } j \text{ of } k} \text{level}(j)
$$

*In words: a pivot can be eliminated as soon as all of its children in the tree are done, so the leaves all go first, together, and the number of levels is the height of the tree.* Kayaaslan and Uçar state it directly: "the height of the elimination tree corresponds to the critical path length of the task dependency graph", and finding the ordering with the shortest tree "is NP-complete"; their partitioning-based orderings cut tree height by about 28% against METIS on 99 matrices, at the price of more fill in $L$ ([Kayaaslan & Uçar, HiPC 2014](https://core.ac.uk/download/49556029.pdf)).

Two consequences decide whether the design pays:

- **The ordering trades fill against height.** Minimum degree minimizes fill; nested dissection makes short, bushy trees. A banded or natural ordering of a grid makes the tree a path, so every level holds one column and nothing runs in parallel (worked below).
- **Dense rows make chains.** A row and column that touch every unknown (temperature in chemistry, a slack bus in power flow) must be eliminated last and is an ancestor of every other pivot, so it caps the tree from above and collects updates from every branch. KROME-X keeps it out of the sparse part entirely, with "$T_{\rm gas}$ and the other non-chemical equations eliminated as a dense border" ([KROME-X](https://arxiv.org/pdf/2610.28917)).

### Right-Looking, Left-Looking and the Double-U Hazard

Columns in one level never read each other's results, but they can **write the same entry**. Two leaves $j_1$ and $j_2$ that both have nonzeros in rows $a$ and $b$ each want to subtract a product from $A_{ab}$.

| Formulation | Who updates $A_{ab}$ | Hazard inside a level |
|---|---|---|
| **Right-looking** (submatrix) | Each eliminated column pushes its updates forward | Two columns may write one entry: needs atomics, ordering, or an extra dependency |
| **Left-looking** (column) | Column $b$ pulls all its pending updates when its own turn comes | None: one owner per column, but that owner works through its updates in sequence |
| **Owner-computes right-looking** (this note) | Updates are pushed, but grouped offline so one thread owns each target entry | None: conflicts become a sequential sum per entry |

GLU, the GPU circuit solver, is right-looking and met this as the "double-U" dependency: GLU 2.0 "fixed a data dependency bug" from it, and its exact detector took $O(n^3)$ time; GLU3.0 replaced it with a "relaxed" detector that "does not detect the exact set" of dependencies but is 2–3 orders of magnitude faster ([GLU project page](https://intra.ece.ucr.edu/~stan/project/glu/glu_proj.htm), [GLU3.0](https://arxiv.org/pdf/1908.00204)). Inside one block, where the whole schedule is generated offline, the cheapest fix is to group the colliding updates by target so no two threads write one address ([[CUDA Memory Model and Atomics]]).

## ***How We Got Here***
---
*Level-scheduled sparse LU grew up in GPU circuit simulation, one big matrix per kernel; batching came from power systems, generated fixed-pattern LU from chemistry, and the sync-free and coarsening ideas from sparse triangular solves. The one-block-per-small-system combination is the newest and least settled.*

```mermaid
timeline
    title Fixed-pattern sparse LU on GPUs
    2014 : Kayaaslan and Ucar - elimination tree height is the critical path
    2016 : GLU 1.0 (TVLSI) - hybrid right-looking GPU LU with column levels
    2017 : GLU 2.0 fixes the double-U dependency : Zhou et al. batch LU for massive power flows : KPP chemistry ported to CUDA, one thread per cell : Sympiler generates code for a known pattern
    2018 : Lee et al. - dynamic kernel launch and pipelining for GLU levels
    2019 : GLU3.0 - relaxed dependency detection and three kernel modes
    2021 : SFLU (DAC) - synchronization-free, one block per column : Wang et al. - levels shared across a power-flow batch
    2023 : GPU-resident ACOPF - cuSolverRf, cuSolverGLU, Ginkgo sync-free
    2024 : One cell per block BCG for atmospheric chemistry : CKTSO - level then pipeline mode on CPUs
    2026 : KROME-X - generated static-pivot sparse LU tables, team kernel left unreleased
```

| When | Step | Why it mattered |
|---|---|---|
| Mar 2016 | GLU 1.0: "a hybrid right-looking LU factorization algorithm" on GPUs ([GLU page](https://intra.ece.ucr.edu/~stan/project/glu/glu_proj.htm)) | Columns grouped into dependency levels and factored level by level on the GPU |
| 2017 | GLU 2.0 fixes the double-U bug ([GLU page](https://intra.ece.ucr.edu/~stan/project/glu/glu_proj.htm)) | Showed that "independent" columns can still collide on writes |
| Nov 2017 | Zhou et al. batch many power-flow LUs "into one larger problem", up to 76× faster than KLU ([TPWRS letter](https://scholarsmine.mst.edu/ele_comeng_facwork/2663)) | First batched fixed-pattern sparse LU on GPUs |
| 2017 | KPP-generated chemistry on CUDA, "Each GPU thread calculates the chemical concentrations of an individual cell", 20.4× kernel speedup on a P100 ([EMAC GPU paper](https://gmd.copernicus.org/preprints/gmd-2017-63/gmd-2017-63.pdf)) | Generated non-pivoting sparse LU per thread; ran out of on-chip storage |
| 2017 | Sympiler: code specialized to a known pattern, 1.5× over CHOLMOD on average ([Sympiler](https://ar5iv.labs.arxiv.org/html/1705.06575)) | Generated straight-line sparse factorization code |
| 2019 | GLU3.0: three kernel modes chosen by columns per level, 6.7× (geometric mean) over GLU 2.0 ([GLU3.0](https://arxiv.org/pdf/1908.00204)) | Wide early levels and narrow late levels need different thread mappings |
| 2021 | SFLU replaces level barriers with per-column counters, 8.21× average over GLU on 1,309 matrices ([SFLU](https://www.ssslab.cn/assets/papers/2021-zhao-sflu.pdf)) | Barrier count, not flops, dominated deep schedules |
| 2021 | Wang et al. share one level schedule across a batch and add "fine-grained parallelization for serial levels" ([Wang et al.](https://ar5iv.arxiv.org/html/2101.02270)) | Batch on one axis, level columns on the other |
| Oct 2026 | KROME-X generates minimum-degree, static-pivot sparse LU tables and runs them one thread per cell ([KROME-X](https://arxiv.org/pdf/2610.28917)) | The chemistry generator closest to this note's design; its block version stayed unreleased |

## ***How It Works***
---
*An offline tool turns the pattern into a level schedule and tables; a short device function walks the levels with two barriers each; a small worked example shows where the time goes.*

### The Offline Pipeline

```mermaid
flowchart LR
    P["Fixed sparsity pattern<br/>(mechanism, network, circuit)"] --> O["Ordering<br/>min degree or nested dissection;<br/>dense rows last"]
    O --> S["Symbolic LU<br/>fill pattern of L+U"]
    S --> T["Elimination tree<br/>level of each pivot"]
    T --> G["Group updates by target entry<br/>(owner-computes, no write conflicts)"]
    G --> E["Emit tables or straight-line code<br/>+ value layout in shared memory"]
    E --> K["Device: one block per system<br/>2 barriers per level"]
    V["Values of A for system s"] --> K
```

Everything left of the device box runs once per pattern: once per chemistry mechanism, once per grid topology, once per circuit. Wang et al. run the equivalent once for the whole batch: "A directed acyclic graph … is used to describe and schedule the columns which can be finished at the same time", with AMD pre-ordering done once ([Wang et al.](https://ar5iv.arxiv.org/html/2101.02270)).

### A Table-Driven Level Kernel, Line by Line

An illustrative device function (not from a specific library). `v` holds the nonzeros of $L + U$ for one system in shared memory; all tables are built offline and are the same for every block.

```cuda
__device__ void factor_levels(double* v, int nlev,
    const short* __restrict__ lvl_div,  const short* __restrict__ lvl_tgt,
    const short* __restrict__ div_ent,  const short* __restrict__ div_piv,
    const short* __restrict__ tgt,      const short* __restrict__ tgt_op,
    const short* __restrict__ op_l,     const short* __restrict__ op_u) {
  for (int l = 0; l < nlev; ++l) {
    for (int d = lvl_div[l] + threadIdx.x; d < lvl_div[l + 1]; d += blockDim.x)
      v[div_ent[d]] /= v[div_piv[d]];                    // L(i,k) = A(i,k) / U(k,k)
    __syncthreads();
    for (int e = lvl_tgt[l] + threadIdx.x; e < lvl_tgt[l + 1]; e += blockDim.x) {
      double acc = v[tgt[e]];                            // one thread owns this entry
      for (int o = tgt_op[e]; o < tgt_op[e + 1]; ++o)
        acc -= v[op_l[o]] * v[op_u[o]];                  // every update to it, fixed order
      v[tgt[e]] = acc;
    }
    __syncthreads();
  }
}
```

- **Lines 1–5:** the tables come in as read-only global pointers, not `__constant__` arrays: each lane reads a different entry, and constant memory serializes "Accesses to different addresses by threads within a warp" ([[Constant Memory and the Constant Caches]], [[Read-Only Data Cache and Load Cache Hints]]). Every block on the SM reads the same tables, so they stay in L1.
- **Line 6:** one iteration per level of the elimination tree; `nlev` is the tree height.
- **Lines 7–8:** the divide phase. Every below-diagonal entry of every pivot column in this level becomes a multiplier. All pivots of the level are final, because only descendants update them and those are in earlier levels.
- **Line 9:** the first barrier: multipliers must be visible before anyone uses them.
- **Lines 10–14:** the update phase. The generator grouped all updates of this level by target entry, so thread `e` owns entry `tgt[e]` and applies every product to it in a fixed order. No atomics, and the result is bitwise reproducible from run to run ([[Deterministic and Batch-Invariant Kernels]]).
- **Line 14:** the targets of level $l$ lie in rows and columns of ancestors, which this level never reads, so reads and writes cannot overlap.
- **Line 16:** the second barrier, before the next level's divides read the updated pivots.

A common refinement computes $1/U_{kk}$ once per pivot and multiplies, turning many FP64 divides into one divide and several multiplies; another fuses a level's divide phase into the previous level's update phase by having the owner of each pivot entry also scale its column, which leaves one barrier per level at the cost of a less regular table.

### Worked Example - Barriers, Flops and Bytes on a 50-Unknown Pattern

*This example is this note's own computation (a short Python script doing symbolic elimination), not a published benchmark. The pattern is a 7 × 7 five-point grid plus one dense border row and column, a stand-in for a 49-species Jacobian with a temperature equation. "Min degree" is a plain greedy minimum-degree ordering, not AMD; "nested dissection" bisects the grid recursively and puts separators and the border last.*

| Ordering | $\text{nnz}(L+U)$ | Flops | Levels | Barriers (2 per level) | Dependent rounds |
|---|---|---|---|---|---|
| Natural (row by row) | 748 | 5,635 | 50 | 100 | 99 |
| Greedy minimum degree | 554 | 3,132 | 20 | 40 | 69 |
| Nested dissection | 626 | 4,140 | 16 | 32 | 65 |
| Dense LU, for comparison | 2,500 | 82,075 | 49 steps | 98 | 98 |

*Flops count one divide per multiplier and two per multiply-subtract. "Dependent rounds" adds, per level, one divide round plus the longest run of updates that land on one entry; it is a rough critical path, not a timing.*

```mermaid
xychart-beta
    title "Barriers per factorization (50 unknowns)"
    x-axis ["Dense LU", "Natural", "Min degree", "Nested dissection"]
    y-axis "Block barriers" 0 --> 110
    bar [98, 100, 40, 32]
```

Reading the table:

- **Flops.** Nested dissection needs $4{,}140 / 82{,}075 \approx 1/20$ of dense LU's arithmetic: 288 divides and 1,926 multiply-subtracts.
- **Barriers.** 32 against 98: three times fewer. The natural ordering gets no parallelism at all; its tree is a path of 50 levels, worse than dense LU.
- **Level widths.** Nested dissection's 16 levels hold 16, 8, 4, 4, 4, 2, 2, 2 and then eight single columns (the last separator and the border). The first level has 64 divides and 264 updates into 177 distinct entries.
- **The border is a funnel.** In that first level, all 16 columns update the border's diagonal entry, so its owner does 16 multiply-subtracts in a row while other threads finish after three or four. Every later level does the same with fewer columns, which is why dependent rounds fall only from 98 to 65.
- **Work per barrier.**

$$
\frac{F}{\text{barriers}} = \frac{4{,}140}{32} \approx 129 \text{ flops} \quad\text{vs}\quad \frac{82{,}075}{98} \approx 837 \text{ flops}
$$

*In words: sparsity removed far more arithmetic than synchronization. A 64-thread block does about 2 flops per thread between barriers, against about 13 for dense LU, so the block spends most of its time waiting on barriers, shared-memory loads and the divide latency, not computing.*

- **Bytes.** FP64 values of $L+U$: $626 \times 8 = 5{,}008$ B per system, against $50^2 \times 8 = 20{,}000$ B dense. On an H100 SM (228 KB of shared memory, at most 32 resident blocks) the dense layout fits about 11 systems; the sparse one would fit more than 32 by memory alone, so the block-count limit, not shared memory, now caps residency ([Compute Capabilities](https://docs.nvidia.com/cuda/cuda-programming-guide/05-appendices/compute-capabilities.html), [[Occupancy and Latency Hiding]]).
- **Tables.** About 1,926 × 2 operand indices plus 288 × 2 divide indices plus per-target offsets, roughly 10 KB of 16-bit integers, read by every block on the SM.

The lesson generalizes: a level-scheduled block LU wins on memory and arithmetic, so it lets more systems stay resident and hides latency across systems rather than inside one. That points to the hybrids below.

### Shared-Memory Layout of the Nonzeros

- **Store in schedule order.** The generator chooses where each nonzero lives in `v`. Placing a level's targets next to each other makes the update phase's writes contiguous across lanes; placing each pivot column's multipliers together helps the divide phase ([[Shared Memory and Bank Conflicts]]).
- **FP64 and banks.** Each double spans two 4-byte banks, so 32 lanes reading 32 scattered doubles can conflict; with a fixed schedule the conflicts are known offline and a layout pass can reduce them.
- **One copy or many.** Several systems per block can share the tables and interleave their values (system-minor), so lane $t$ handles the same operation for system $t$. That is the batch-across-lanes layout Wang et al. use for power flow, with "batchId" on one block axis and level columns on the other ([Wang et al.](https://ar5iv.arxiv.org/html/2101.02270), [[Memory Coalescing]]).
- **Band special case.** When the pattern is a band, MAGMA-style batched band LU already keeps "one thread-block per matrix" with a sliding shared-memory window of fixed size, and "Shared memory becomes a bottleneck for larger sizes", especially on MI250X ([Abdelfattah et al., ScalAH'23](https://www.csm.ornl.gov/srt/conferences/Scala/2023/paper_1.pdf), [[Tridiagonal and Banded Solvers on GPUs]]).

### Tables vs Straight-Line Code

| Emit style | Example | Pros | Cons |
|---|---|---|---|
| **Index tables** | KPP's `LU_IROW`, `LU_ICOL`, `LU_CROW`, `LU_DIAG`; KROME-X's generated factor tables | Small code, any pattern size, one kernel for all mechanisms of a size | Index loads on every operation; table traffic through L1 |
| **Straight-line code** | Sympiler's unrolled, peeled code for a known pattern; the arrow example in [[Batched Sparse Direct Solvers on GPUs]] | No index loads, constants folded, compiler can schedule freely | Code size grows with nnz; per-thread variants branch on `threadIdx` |
| **Per-level straight-line, per-warp** | Each warp gets a generated function per level | Uniform control flow within a warp | Many specialized functions; long compile times per pattern |

For one thread per system, straight-line code is natural: every thread runs the same instruction stream. Inside a block it is awkward, because different threads do different operations; the code becomes `switch (threadIdx.x)` blocks that diverge inside warps, and the instruction footprint grows with the number of distinct per-thread programs ([[Warp Divergence and Warp-Level Primitives]], [[Instruction Cache and Code Size on GPUs]]). Tables keep every lane on the same instructions with different data, which suits SIMT better. Sympiler reports that generating and compiling specialized code costs 6–197× one numeric triangular solve but at most 0.3× one Cholesky factorization, so the one-off cost is easily repaid when the pattern is reused ([Sympiler](https://ar5iv.labs.arxiv.org/html/1705.06575), [[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches]]).

### Fewer Barriers - Coarsening and Sync-Free Variants

The tail of the tree is a chain of one-column levels, and each one costs two block barriers for a handful of flops. Three ways around it:

- **Hand the tail to one warp.** Once levels are narrower than a warp, run the remaining levels in one warp with `__syncwarp()`, while the other warps start the next system's divides or its triangular solves. GLU3.0 makes the same distinction at grid scale with three kernel modes: one for wide early levels, one for mid levels, and a "stream mode" that starts "as long as the level size drops to 16" ([GLU3.0](https://arxiv.org/pdf/1908.00204), [[Cooperative Groups]]).
- **Coarsen levels offline.** Merge consecutive levels whenever the merged pieces are still independent subtrees assigned to the same thread or warp. HDagg merges wavefronts until "continuing to merge with the next wavefront results in load imbalance" and cut synchronizations 7.95× against plain wavefronts for ILU(0) on CPUs ([HDagg](https://www.cs.toronto.edu/~mmehride/papers/HDag.pdf)).
- **Replace barriers with counters.** SFLU gives each column a dependency counter, lets thread 0 poll it, and decrements it atomically when a dependency finishes; one kernel, no level barriers. Its largest win over GLU, 252×, came on a matrix where GLU "generated 9497 level-sets and thus need much synchronization cost" ([SFLU](https://www.ssslab.cn/assets/papers/2021-zhao-sflu.pdf)). Inside one block the same idea uses shared-memory flags and spinning warps; it needs no inter-block forward-progress guarantee, since all warps of a block are resident, but polling costs shared-memory traffic and its benefit for a 16-level schedule is untested ([[Forward Progress and Inter-Block Synchronization]], [[Sparse Triangular Solve Kernels]]).

The barrier instruction itself is cheap, on the order of 22 cycles per warp measured on a V100; what makes a level expensive is everything on its critical path: the slowest warp, the shared-memory loads and the FP64 divide ([Zhang et al., 2020](https://ar5iv.labs.arxiv.org/html/2004.05371)).

### The Triangular Solves Use the Same Levels

A Newton iteration solves with the factors several times per factorization. The forward solve with $L$ walks the same elimination tree bottom-up and the backward solve with $U$ top-down, so both reuse the factorization's level sets: 16 levels each way in the example, one barrier per level. CKTSO, a CPU circuit solver, keeps the solve level-by-level and avoids its pipelined mode there because "each MAC operation will need a waiting operation" ([CKTSO](https://arxiv.org/pdf/2411.14082), [[Sparse Triangular Solve Kernels]]).

### When a Static Pivot Fails

Fixed pivots can be tiny or zero for values the offline pass never saw.

- **Treat it as a failed step.** KROME-X factorizes "without pivoting (a zero pivot counts as a failed step)", and the integrator retries with a smaller step, which pushes $I - \gamma J$ toward the identity ([KROME-X](https://arxiv.org/pdf/2610.28917)).
- **Check each pivot and fall back.** CKTSO notes that plain refactorization "is numerically unstable since the matrix values are changing during circuit simulation iterations", so its fast path checks every pivot and restarts with pivoting when one fails; Wang et al. give a failed power-flow task "a second attempt with KLU numerical factorization" ([CKTSO](https://arxiv.org/pdf/2411.14082), [Wang et al.](https://ar5iv.arxiv.org/html/2101.02270)).
- **Refine, with care.** Iterative refinement can recover accuracy lost to a poor pivot, but not always: in GPU optimal power flow, static pivoting made MA57 30% faster, yet "even with up to 100 iterative refinement iterations, we could not recover solution accuracy" ([ACOPF solvers](https://arxiv.org/pdf/2306.14337), [[Mixed-Precision Iterative Refinement and HPL-MxP]], [[Rounding-Error Analysis for GPU Kernels]]).

In a block kernel, the pivot check is one comparison per divide plus a block-wide flag in shared memory; a failure can abort the system without diverging the other blocks.

## ***Where It Is Now***
---
*As of December 2026, the ingredients are mature separately: level and sync-free sparse LU for one large matrix, batched fixed-pattern LU across systems, and generated non-pivoting LU per thread. The combination this note describes, one generated sparse schedule per thread block, has been tried but not shipped.*

- **Large single matrices.** GLU3.0 (single precision on a GTX TITAN X, because Maxwell lacked FP64 atomics) measured 37 to 1,626 levels on its circuit matrices; SFLU's sync-free design beat it by 8.21× on average on a Titan RTX ([GLU3.0](https://arxiv.org/pdf/1908.00204), [SFLU](https://www.ssslab.cn/assets/papers/2021-zhao-sflu.pdf)). In GPU optimal power flow, cuSolverGLU factored about 3.4× faster than MA57 but its triangular solves were about 40% slower, and Ginkgo used "a sync-free scheduling approach based on a ready flag for each row" ([ACOPF solvers](https://arxiv.org/pdf/2306.14337)).
- **Batches across lanes.** Power-flow batch solvers share one level schedule over many cases and spread cases across threads; Wang et al. report over 100× against pandapower for repeated power flows, and note that on a GTX 1080 a batch of 512 leaves "75% of the SP … idle" without extra parallelism inside each level ([Wang et al.](https://ar5iv.arxiv.org/html/2101.02270)). Vendor batching (cuDSS uniform batch) is covered in [[Batched Sparse Direct Solvers on GPUs]].
- **Chemistry, per thread.** KROME-X ships generated static-pivot sparse LU per thread, yet "Networks of hundreds of species currently remain faster on the CPU, even with sparse LU on the GPU"; its team-of-threads Newton-matrix kernel factorized 3–30× faster at 28 and 34 equations but "whole integrations were usually slower" and stayed out of the release ([KROME-X](https://arxiv.org/pdf/2610.28917)).
- **Chemistry, per block, iterative.** The one-cell-per-block atmospheric chemistry solver on V100 uses BiCG, not LU, at 35× a single CPU core; about 35% of its time was synchronization ([Guzman et al.](https://arxiv.org/html/2405.17363v1), [[Block-per-Cell Implicit Integrators on GPUs]]).
- **Heterogeneous batches.** SuperLU_DIST's batched interface lets each system differ "in size, sparsity pattern and numerical property", a different design that pays per-system analysis ([Li & Liu](https://arxiv.org/pdf/2602.14289)).

## ***Trade-offs & Open Problems***
---
*The design trades arithmetic and memory for synchronization density. Whether it beats a dense block LU or a per-thread sparse LU depends on tree height, dense rows, and how many systems can share an SM.*

| Choice | Gains | Costs |
|---|---|---|
| Level-scheduled sparse LU per block | 10–20× fewer flops, several times less shared memory, far fewer barriers than dense | Very little work per barrier; tail levels serialize; a generator and tables per pattern |
| Dense LU per block | No generator, partial pivoting possible, regular access | All the zeros in flops and memory; about two barriers per step |
| Sparse LU per thread | No barriers, simple straight-line code | Registers and local memory; KROME-X: "too few cells" fit for large networks |
| Batch across lanes, levels shared | Wide parallelism from the batch; any level width | Needs large batches; values interleaved across systems |
| Sync-free counters in the block | No idle wait for the slowest column of a level | Polling traffic; untested at small depth |

- **Nested dissection or minimum degree?** In the example, minimum degree had 24% fewer flops but 25% more levels. Which wins depends on whether the block is flop-bound (rarely, at these sizes) or latency-bound (usually). Shorter trees are NP-hard to find exactly ([Kayaaslan & Uçar](https://core.ac.uk/download/49556029.pdf)).
- **The dense border.** Temperature-like rows make the last levels a chain and funnel updates into one entry. Splitting those sums into a small tree reduction, or eliminating the border with dense code as KROME-X does, are both possible; no comparison of the two inside a block was found.
- **Hybrid granularity.** Wide early levels suit one system per block; narrow late levels suit one system per warp or per thread. A kernel that switches mapping mid-factorization, as GLU3.0 does at grid scale, has not been published for small systems.
- **Pivot safety.** A failed static pivot costs a whole integrator step or a CPU fallback; how often this happens across a realistic batch is rarely reported (KROME-X reports no failed cells in its benchmarks for its per-thread solver, [[Batched Stiff Chemistry Integration on GPUs]]).
- **Compilation per pattern.** Straight-line code means one compile per mechanism or grid; tables avoid it but add index loads. Measured comparisons on GPUs for small systems were not found.
- **Unmeasured on current hardware.** No source found benchmarks a level-scheduled sparse LU inside one block on Hopper or Blackwell against dense block LU and per-thread sparse LU for the same mechanism.

## ***Resources***
---
*Start with GLU3.0 for level scheduling, SFLU for the sync-free alternative, and KROME-X and KPP for generated non-pivoting chemistry LU.*

- [Peng & Tan, GLU3.0 (arXiv 1908.00204)](https://arxiv.org/pdf/1908.00204): column levels, the double-U dependency, three kernel modes.
- [GLU project page (UC Riverside)](https://intra.ece.ucr.edu/~stan/project/glu/glu_proj.htm): what changed in GLU 1.0, 2.0, enhanced 2.0 and 3.0.
- [Zhao et al., SFLU (DAC 2021)](https://www.ssslab.cn/assets/papers/2021-zhao-sflu.pdf): one block per column with dependency counters.
- [Wang et al., batched Newton-Raphson power flow (arXiv 2101.02270)](https://ar5iv.arxiv.org/html/2101.02270): a level schedule shared across a batch.
- [Zhou et al., batch LU for massive power flows (IEEE TPWRS 2017)](https://scholarsmine.mst.edu/ele_comeng_facwork/2663): the first batched fixed-pattern GPU LU.
- [Świrydowicz et al., GPU-resident sparse direct solvers for ACOPF (arXiv 2306.14337)](https://arxiv.org/pdf/2306.14337): cuSolverRf, cuSolverGLU and Ginkgo refactorization; static pivoting pitfalls.
- [Lupi, Grassi & Bovino, KROME-X (arXiv 2610.28917)](https://arxiv.org/pdf/2610.28917): generated static-pivot sparse LU for chemistry; the unreleased team kernel.
- [KPP documentation, Fortran90 output](https://kpp.readthedocs.io/en/stable/output/code_f90.html): KppDecomp and its constant sparsity vectors.
- [GPU-accelerated KPP chemistry in EMAC (GMD 2017)](https://gmd.copernicus.org/preprints/gmd-2017-63/gmd-2017-63.pdf): one thread per cell and its stack footprint.
- [Cheshmi et al., Sympiler (arXiv 1705.06575)](https://ar5iv.labs.arxiv.org/html/1705.06575): code generation for a known sparsity pattern.
- [HDagg (Mehri Dehnavi's group, Toronto)](https://www.cs.toronto.edu/~mmehride/papers/HDag.pdf): merging wavefronts to cut synchronization.
- [Kayaaslan & Uçar, reducing elimination tree height (HiPC 2014)](https://core.ac.uk/download/49556029.pdf): tree height as the critical path.
- [Chen, CKTSO (arXiv 2411.14082)](https://arxiv.org/pdf/2411.14082): level and pipeline modes, pivot checks during refactorization.
- [Guzman et al., one cell per block for atmospheric chemistry (arXiv 2405.17363)](https://arxiv.org/html/2405.17363v1): block-per-cell BiCG and its synchronization share.
- [Zhang et al., synchronization methods on NVIDIA GPUs (arXiv 2004.05371)](https://ar5iv.labs.arxiv.org/html/2004.05371): measured warp and block barrier costs.
- [Abdelfattah et al., batched band LU (ScalAH'23)](https://www.csm.ornl.gov/srt/conferences/Scala/2023/paper_1.pdf): one block per band matrix with a sliding shared-memory window.

## ***Related Notes***
---
*The batched and block-per-cell notes give the setting; the triangular-solve note covers the same level-scheduling ideas for the solve phase.*

- [[GPU Power-Flow Solvers]] — Batched Newton power flow, where a shared level schedule runs across many cases.
- [[Block-per-Cell Implicit Integrators on GPUs]] — The dense block LU this note replaces, and where it sits in a BDF integrator.
- [[Batched Sparse Direct Solvers on GPUs]] — cuDSS uniform batches, refactorization and per-thread generated LU.
- [[Chemical Kinetics Code Generation for GPUs]] — Generators that would emit these schedules.
- [[Batched Stiff Chemistry Integration on GPUs]] — Why each cell needs a Newton matrix.
- [[Sparse Triangular Solve Kernels]] — Level scheduling and sync-free counters for the solves.
- [[Incomplete Factorization Preconditioners on GPUs]] — The same dependency graphs in ILU.
- [[Sparse Linear Algebra on GPUs]] — cuDSS, cuSPARSE and the large-matrix side.
- [[Dense LU and Cholesky Factorization on GPUs]] — Right-looking LU and partial pivoting.
- [[Batched Small-Matrix Linear Algebra]] — Batched dense LU, the main alternative.
- [[Tridiagonal and Banded Solvers on GPUs]] — The banded special case.
- [[Device-Side Math Libraries (MathDx)]] — cuSolverDx dense factorizations inside a block.
- [[Parallel Graph Coloring, MIS and Matching on GPUs]] — Another way to expose independent work in sparse graphs.
- [[Shared Memory and Bank Conflicts]] — Where the nonzeros live.
- [[Constant Memory and the Constant Caches]] — Why per-lane tables don't belong in constant memory.
- [[Read-Only Data Cache and Load Cache Hints]] — Where the tables should be read from.
- [[Occupancy and Latency Hiding]] — Hiding per-level latency across systems.
- [[Warp Divergence and Warp-Level Primitives]] — `__syncwarp` tails and per-thread code branches.
- [[Cooperative Groups]] — Block and warp tiles as synchronization scopes.
- [[Forward Progress and Inter-Block Synchronization]] — Why sync-free across blocks is riskier than inside one.
- [[CUDA Memory Model and Atomics]] — The atomics alternative to owner-computes.
- [[Deterministic and Batch-Invariant Kernels]] — Fixed update order gives reproducible factors.
- [[Instruction Cache and Code Size on GPUs]] — The cost of straight-line schedules.
- [[Register Pressure and Spilling]] — Why per-thread sparse LU runs out of room.
- [[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches]] — Compiling a schedule per pattern.
- [[Mixed-Precision Iterative Refinement and HPL-MxP]] — Recovering accuracy after a weak pivot.
- [[Rounding-Error Analysis for GPU Kernels]] — Why unpivoted elimination can lose accuracy.
- [[Persistent Work-Queue Kernels for Uneven Independent Problems]] — Planned: feeding blocks systems that finish at different times.
- [[Register-Aware Scheduling of Generated Straight-Line Code]] — Planned: live ranges in huge generated kernels.
