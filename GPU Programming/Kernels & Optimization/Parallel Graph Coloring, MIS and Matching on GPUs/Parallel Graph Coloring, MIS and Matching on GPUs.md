---
tags:
  - gpu-programming
  - kernels
  - graph-algorithms
  - graph-coloring
  - maximal-independent-set
  - matching
  - multigrid
  - sparse
aliases:
  - GPU Graph Coloring
  - GPU Maximal Independent Set
  - GPU Graph Matching
  - Luby MIS on GPUs
  - Jones-Plassmann Coloring
  - MIS-2
status: complete
sources:
  - https://users.cs.utah.edu/~hari/teaching/bigdata/SICOM86-LubyM-Parallel.Algorithm.Graph.Maximal.Independent.Set.pdf
  - https://www.osti.gov/biblio/883821
  - https://www.osti.gov/servlets/purl/940875
  - https://eecs.wsu.edu/~assefaw/publications/DAM131-1-2003.pdf
  - https://www.eecs.wsu.edu/~assefaw/CSCAPES-src/coloringpage/abstracts/sirev.htm
  - https://research.nvidia.com/sites/default/files/pubs/2011-06_Exposing-Fine-Grained-Parallelism/nvr-2011-002.pdf
  - https://dspace.library.uu.nl/bitstream/1874/378660/1/Algorithm.pdf
  - https://research.nvidia.com/publication/parallel-graph-coloring-applications-incomplete-lu-factorization-gpu
  - https://developer.nvidia.com/blog/graph-coloring-more-parallelism-for-incomplete-lu-factorization
  - https://docs.nvidia.com/cuda/cusparse/legacy-api/reorderings-reference.html
  - https://hpc.pnl.gov/people/hala/suitor.html
  - https://research.nvidia.com/publication/2015-10_amgx-library-gpu-accelerated-algebraic-multigrid-and-preconditioned-iterative
  - https://www.osti.gov/servlets/purl/1344720
  - https://userweb.cs.txstate.edu/~mb92/papers/topc18.pdf
  - https://userweb.cs.txstate.edu/~mb92/papers/ppopp20.pdf
  - https://iris.cnr.it/retrieve/69e3ff66-a889-4da0-b529-bec1a0d7a2e8/ParCo2020.pdf
  - https://ar5iv.labs.arxiv.org/html/2303.02352
  - https://ar5iv.arxiv.org/html/2107.00075
  - https://arxiv.org/pdf/2204.02934
  - https://hypre.readthedocs.io/en/latest/solvers-boomeramg.html
  - https://arxiv.org/html/2401.06713v2
  - https://par.nsf.gov/servlets/purl/10552378
  - https://par.nsf.gov/servlets/purl/10611144
  - https://hpcrl.github.io/ICS2025-webpage/program/Proceedings_ICS25/ics25-56.pdf
  - https://userweb.cs.txstate.edu/~fsr11/pubs/ics26.pdf
  - https://arxiv.org/html/2605.29604v1
  - https://arxiv.org/pdf/2611.39501
  - https://arxiv.org/html/2309.11488v2
created: 2026-12-09
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Problems in One Table|Three Problems in One Table]]
    - [[#Why Random Priorities Work - Luby's Argument|Why Random Priorities Work - Luby's Argument]]
    - [[#Worked Example - Coloring a Stencil|Worked Example - Coloring a Stencil]]
    - [[#Worked Example - Why Half-Approximate Matching Is Good Enough|Worked Example - Why Half-Approximate Matching Is Good Enough]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#MIS - One Round as a CUDA Kernel|MIS - One Round as a CUDA Kernel]]
    - [[#MIS on Real GPUs - ECL-MIS and Its Successors|MIS on Real GPUs - ECL-MIS and Its Successors]]
    - [[#Distance-2 MIS for Aggregation|Distance-2 MIS for Aggregation]]
    - [[#Coloring - Three Families|Coloring - Three Families]]
    - [[#Distance-2 and Distributed Coloring|Distance-2 and Distributed Coloring]]
    - [[#Matching - Handshakes and Suitors|Matching - Handshakes and Suitors]]
    - [[#Where the Results Are Used|Where the Results Are Used]]
    - [[#Libraries|Libraries]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Graph coloring, maximal independent sets (MIS) and matching answer the same question for a parallel machine: which pieces of work can safely run at the same time? GPUs compute them with randomized or priority-based rounds descended from Luby's 1986 algorithm, and the results feed multigrid coarsening, parallel Gauss-Seidel and ILU, and graph partitioning.*

- **What they are.** An **independent set** is a set of vertices with no edge between any two of them; a *maximal* one cannot grow without breaking that rule. A **coloring** gives every vertex a color so that neighbors differ, which splits the graph into independent sets (one per color). A **matching** is a set of edges that share no vertex, which pairs vertices up.
- **Why a GPU cares.** Vertices in an independent set don't touch each other, so their updates can run in parallel without races. A coloring turns a sequential sweep (Gauss-Seidel, ILU, triangular solves) into one parallel step per color. MIS and matching pick the coarse points or aggregates of [[Algebraic Multigrid on GPUs|algebraic multigrid]] and the contracted vertices of multilevel graph partitioning.
- **The core trick.** Give each vertex a priority (random, or degree-based plus random). Each round, every undecided vertex that beats all its undecided neighbors joins the set, and its neighbors drop out. Luby proved this takes $O(\log n)$ expected rounds ([Luby 1986](https://users.cs.utah.edu/~hari/teaching/bigdata/SICOM86-LubyM-Parallel.Algorithm.Graph.Maximal.Independent.Set.pdf)). Jones-Plassmann coloring repeats the idea, and parallel matching does the same with "point to your heaviest neighbor, match if the pointing is mutual".
- **What good GPU codes add.** Fixed priorities computed from a hash (no random-number state), one status byte per vertex, asynchronous rounds without atomics, worklists of undecided vertices, and warp-per-vertex work for hubs. ECL-MIS ran 9.4x to 56.5x faster (geomean) than the CUSP, IrGL and Pannotia MIS codes, and its sets were about 12% larger than Ligra's and PBBS's ([ECL-MIS, TOPC 2018](https://userweb.cs.txstate.edu/~mb92/papers/topc18.pdf)).
- **Quality is a real variable.** A coloring with fewer colors means fewer sequential steps; cuSPARSE's `csrcolor` used about 4x more colors (geomean) than Kokkos's edge-based coloring ([Deveci et al. 2016](https://www.osti.gov/servlets/purl/1344720)). But more parallelism usually means a weaker smoother or preconditioner: OPM Flow's coloring-based ILU(0) needed about 1.8x the iterations of level scheduling ([OPM Flow study](https://arxiv.org/html/2309.11488v2)).
- **Where it is now (Dec 2026).** cuSPARSE's `csrcolor` is marked deprecated ([cuSPARSE docs](https://docs.nvidia.com/cuda/cusparse/legacy-api/reorderings-reference.html)); the live implementations are in Kokkos Kernels, hypre (PMIS), AmgX, BootCMatchG, ECL and research codes. 2025 and 2026 work scaled MIS to many GPUs (cuMIS: about a trillion edges in 2.06 s on 256 H100s), put the neighbor count on [[Tensor Cores]] (TC-MIS), and maintained an MIS under edge updates (DMG-MIS).

## ***The Problem***
---
*Many fast sequential algorithms are fast because each step sees the results of the previous one. A GPU needs a way to find large groups of steps that do not depend on each other, and the graph of dependencies is exactly what these three problems partition.*

The dependency graph of a sparse computation is usually the matrix's own sparsity graph: unknowns $i$ and $j$ are connected when $a_{ij} \ne 0$. Three common needs map onto three graph problems:

| Need | Sequential version | What breaks on a GPU | Graph problem that fixes it |
|---|---|---|---|
| Gauss-Seidel or SOR smoothing, ILU and IC factorization and solves | Update unknowns in order, each using the newest values of earlier neighbors | One unknown at a time; level scheduling gives thousands of tiny levels on hard matrices | **Coloring:** reorder by color, then each color is one fully parallel step |
| Classical AMG coarsening (choose C-points) | Ruge-Stüben picks the best point by a greedy measure, then updates measures | One pick at a time | **MIS** on the strength graph (PMIS, CLJP) |
| Aggregation AMG and multilevel partitioning (group vertices) | Greedy aggregation or heavy-edge matching visits vertices in order | One aggregate at a time | **Distance-2 MIS** (roots) or **matching** (pairs) |

The sequential greedy algorithms are easy and good: greedy coloring never needs more than $\Delta + 1$ colors, where $\Delta$ is the maximum degree, because a vertex has at most $\Delta$ neighbors to avoid. The parallel versions trade some of that quality for rounds that touch every undecided vertex at once. Two GPU-specific complications sit on top:

- **The work is irregular.** It is a frontier-style graph traversal, with the same power-law load imbalance, scattered neighbor reads and launch-per-round overheads as BFS ([[Graph Analytics on GPUs]]).
- **The result changes the numerics.** A different coloring or aggregate set is a different smoother or hierarchy, so the "fastest" coloring can lose overall if it costs iterations (see [[#Where the Results Are Used|Where the Results Are Used]]).

## ***Foundations***
---
*Four ideas carry the rest of the note: what the three problems are, why random priorities finish in logarithmic rounds, what a coloring buys on a regular stencil, and why half-optimal matchings are acceptable.*

### Three Problems in One Table

| Problem | Output | Sequential greedy | Parallel template | Quality measure |
|---|---|---|---|---|
| **MIS** | Set $I$: no two members adjacent, every non-member has a member neighbor | Scan vertices; take each one whose neighbors are not taken | Luby: local priority maxima join, their neighbors leave, repeat | Size of $I$ (bigger is usually better) |
| **Distance-2 MIS (MIS-2)** | Members at least 3 hops apart, maximal | Same on the squared graph $G^2$ | Same template, comparing against the 2-hop neighborhood | Number of roots, aggregate sizes |
| **Distance-1 coloring** | Color per vertex, neighbors differ | First-fit in some vertex order (at most $\Delta+1$ colors) | Jones-Plassmann (repeated MIS), or speculate then fix conflicts | Number of colors (fewer is better) |
| **Distance-2 coloring** | Vertices within 2 hops differ | First-fit on $G^2$ | Same, over 2-hop neighborhoods | Number of colors |
| **Maximal matching** | Edge set, no shared endpoints, maximal | Visit edges (heaviest first for weighted) | Each vertex points at its heaviest free neighbor; mutual pointers match | Total weight (locally dominant gives at least 1/2 of optimal) |

Coloring and MIS are two views of the same thing: each color class is an independent set, and repeatedly extracting an MIS and giving it the next color is a valid coloring. Distance-2 coloring also has a classic use outside solvers: partitioning a sparse Jacobian's columns into structurally orthogonal groups, so that a few finite-difference or AD passes recover all its entries, is a distance-2 coloring problem ([Gebremedhin, Manne, Pothen, SIAM Review 2005](https://www.eecs.wsu.edu/~assefaw/CSCAPES-src/coloringpage/abstracts/sirev.htm)).

### Why Random Priorities Work - Luby's Argument

Luby's "Algorithm A" gives every vertex a random value; a vertex joins the set if its value is smaller than all its neighbors' values; the new members and their neighbors are deleted; repeat. "Algorithm B" instead lets each vertex flip a coin that comes up 1 with probability $1/2d(v)$, then settles conflicts between neighbors that both came up 1. For both, Luby showed that each round removes a constant fraction of the remaining edges on average, so the expected number of rounds is

$$\mathbb{E}[\text{rounds}] = O(\log n)$$

([Luby, SIAM J. Comput. 15(4), 1986](https://users.cs.utah.edu/~hari/teaching/bigdata/SICOM86-LubyM-Parallel.Algorithm.Graph.Maximal.Independent.Set.pdf)).

*In words: random priorities make it very unlikely that long chains of vertices wait on each other, so the graph shrinks geometrically.* A graph with a million vertices, if each round removed half the edges, would finish in about $\log_2(10^6) \approx 20$ rounds. Real codes report this range on random graphs: cuMIS averaged about 8.8 rounds on its Graph500 inputs ([cuMIS, ICS 2026](https://userweb.cs.txstate.edu/~fsr11/pubs/ics26.pdf)).

The guarantee needs *random* priorities. cuMIS uses deterministic degree-and-ID priorities, and its authors note this can give up the $O(\log |V|)$ bound; on the europe-osm road network it took **2,441** rounds, against 11 on soc-twitter-2010 (same source). A road graph with IDs laid out along roads can contain long monotone chains where each vertex waits for its neighbor. ECL-MIS keeps a random term (to break ties between equal degrees) and Kokkos uses a proper hash (xorshift*), because plain xorshift raised one matrix's round count from 8 to 23 ([Kelley and Rajamanickam](https://arxiv.org/pdf/2204.02934)).

### Worked Example - Coloring a Stencil

A coloring's value is the number of colors $c$: a Gauss-Seidel sweep becomes $c$ parallel steps, and a triangular solve becomes $c$ steps with a diagonal block inside each ([[Incomplete Factorization Preconditioners on GPUs#Exact Route 2 - Reordering and Multicoloring|ILU note]]).

- **7-point stencil (3D Poisson).** Point $(i,j,k)$ couples only to points that differ by 1 in one coordinate, which flips the parity of $i+j+k$. Coloring by $(i+j+k) \bmod 2$ (red-black) uses **2 colors**.
- **27-point stencil (the HPCG problem).** Point $(i,j,k)$ couples to every point within 1 in each coordinate. Color by the parity triple $(i \bmod 2, j \bmod 2, k \bmod 2)$: two coupled points differ by at most 1 in each coordinate and differ somewhere, so they differ in at least one parity bit. That gives **8 colors**, and 8 is the minimum because any $2\times2\times2$ block is 8 mutually coupled points.

With $n = 104^3 = 1{,}124{,}864$ unknowns on one GPU, an 8-color sweep has $1{,}124{,}864 / 8 = 140{,}608$ independent rows per step, so one sweep is 8 large parallel steps instead of a pipeline of many small levels. On unstructured matrices there is no formula, which is why the coloring algorithm matters: on the G3_circuit matrix, NVIDIA's coloring cut level scheduling from thousands of levels to **9** ([NVIDIA blog, 2015](https://developer.nvidia.com/blog/graph-coloring-more-parallelism-for-incomplete-lu-factorization)). Vendor HPCG codes use this kind of multicolor reordering ([[HPCG and HPG-MxP Optimization]]).

### Worked Example - Why Half-Approximate Matching Is Good Enough

A matching edge is **locally dominant** if it is at least as heavy as every other edge touching either endpoint. Any maximal set of locally dominant edges weighs at least half the maximum-weight matching; this is the guarantee behind the "half-approximate" Suitor and pointer-based GPU matchers ([Mandulak et al., SC24](https://par.nsf.gov/servlets/purl/10611144), [Bernaschi et al.](https://iris.cnr.it/retrieve/69e3ff66-a889-4da0-b529-bec1a0d7a2e8/ParCo2020.pdf)).

Path $a - b - c - d$ with weights $w(ab) = 3$, $w(bc) = 4$, $w(cd) = 3$:

- $b$ and $c$ both point at each other along the 4-edge, so $\{bc\}$ is matched; $a$ and $d$ have no free neighbor left. Weight **4**.
- The optimum is $\{ab, cd\}$ with weight **6**.
- Ratio $4/6 \approx 0.67 \ge 1/2$.

In practice the gap is smaller than the bound: the multi-GPU LD-GPU matcher came within about **6.4%** of the optimal weight in its tests (same SC24 paper). For coarsening, a heavy pairing is what matters, not the last few percent of weight.

## ***How We Got Here***
---
*The algorithms are from the PRAM era of the 1980s and 1990s; GPU work since 2011 has been about making them cheap per round, good in quality, and now big enough for trillion-edge graphs.*

```mermaid
timeline
    title Parallel MIS, coloring and matching
    1986 : Luby randomized MIS
    1993 : Jones-Plassmann parallel coloring
    2000s : Speculative coloring (Gebremedhin-Manne) : PMIS coarsening (2006)
    2011-2012 : Bell-Dalton-Olson MIS(2) in CUSP : Auer-Bisseling GPU matching
    2015 : cuSPARSE csrcolor : AmgX : GPU Suitor matching
    2016-2020 : Kokkos VB and EB coloring : ECL-MIS : ECL-GC : BootCMatchG
    2022-2024 : Kokkos MIS-2 : multi-GPU coloring : Jet partitioner : Picasso : LD-GPU matching
    2025-2026 : MG-MIS : cuMIS (trillion edges) : TC-MIS : DMG-MIS : csrcolor deprecated
```

- **1986, Luby.** Two randomized parallel MIS algorithms with $O(\log n)$ expected rounds ([Luby](https://users.cs.utah.edu/~hari/teaching/bigdata/SICOM86-LubyM-Parallel.Algorithm.Graph.Maximal.Independent.Set.pdf)).
- **1993, Jones and Plassmann** turned Luby's idea into a distributed coloring heuristic (each vertex colors itself once its higher-priority neighbors are colored); a later survey notes they reported no speedup in their message-passing experiments ([Gebremedhin et al., DAM 2003](https://eecs.wsu.edu/~assefaw/publications/DAM131-1-2003.pdf)).
- **2000s, speculation and PMIS.** Gebremedhin and Manne's approach colored optimistically in parallel and repaired the few conflicts afterwards (described in the same DAM paper and built on by [Deveci et al.](https://www.osti.gov/servlets/purl/1344720)). De Sterck, Yang and Heys introduced **PMIS** coarsening for parallel AMG in 2006, based on Luby's algorithm: a point's measure is the number of points that strongly depend on it, plus a random number below 1 to break ties ([De Sterck et al., SIMAX 2006](https://www.osti.gov/biblio/883821); description in [De Sterck, Falgout, Nolting, Yang 2007](https://www.osti.gov/servlets/purl/940875)).
- **2011 to 2012, first GPU codes.** Bell, Dalton and Olson built smoothed-aggregation AMG on the GPU, with a Luby-style distance-2 MIS picking aggregate roots ([NVIDIA NVR-2011-002](https://research.nvidia.com/sites/default/files/pubs/2011-06_Exposing-Fine-Grained-Parallelism/nvr-2011-002.pdf)). Fagginger Auer and Bisseling's GPU matching (one thread per vertex, random blue/red roles, handshakes) reached up to 6.8x over sequential greedy on a Tesla C2050 ([Facing the Multicore-Challenge II, 2012](https://dspace.library.uu.nl/bitstream/1874/378660/1/Algorithm.pdf)).
- **2015, NVIDIA ships it.** Naumov, Castonguay and Cohen's report compared Jones-Plassmann-Luby and a multi-hash scheme for ILU and reached almost 8x over MKL's ILU on the CPU ([NVR-2015-001](https://research.nvidia.com/publication/parallel-graph-coloring-applications-incomplete-lu-factorization-gpu)); the coloring shipped as cuSPARSE `csrcolor`. AmgX shipped graph-matching aggregation and coloring-based smoothers ([NVIDIA Research](https://research.nvidia.com/publication/2015-10_amgx-library-gpu-accelerated-algebraic-multigrid-and-preconditioned-iterative)). PNNL's GPU Suitor matching beat the previous best GPU matcher by 10x to 100x on over 100 of 269 inputs ([HiPC 2015](https://hpc.pnl.gov/people/hala/suitor.html)).
- **2016 to 2020, quality catches up.** Kokkos's vertex- and edge-based speculative coloring cut colors 4x (geomean) versus `csrcolor` ([Deveci et al.](https://www.osti.gov/servlets/purl/1344720)). ECL-MIS (2018) and ECL-GC (PPoPP 2020) showed that careful priorities and asynchrony give both speed and quality ([ECL-MIS](https://userweb.cs.txstate.edu/~mb92/papers/topc18.pdf), [ECL-GC](https://userweb.cs.txstate.edu/~mb92/papers/ppopp20.pdf)). BootCMatchG put Suitor matching inside a GPU AMG ([Parallel Computing 2020](https://iris.cnr.it/retrieve/69e3ff66-a889-4da0-b529-bec1a0d7a2e8/ParCo2020.pdf)).
- **2021 to 2024, portable and distributed.** Deterministic MIS-2 aggregation in Kokkos Kernels ([Kelley and Rajamanickam](https://arxiv.org/pdf/2204.02934)); hybrid MPI+GPU distance-1 and distance-2 coloring up to 76.7 billion edges on 128 GPUs ([Bogle et al.](https://ar5iv.arxiv.org/html/2107.00075)); the Jet GPU partitioner ([SISC 2024](https://par.nsf.gov/servlets/purl/10552378)); Picasso's memory-light coloring for quantum chemistry ([IPDPS 2024](https://arxiv.org/html/2401.06713v2)); multi-GPU weighted matching ([SC24](https://par.nsf.gov/servlets/purl/10611144)).
- **2025 to 2026.** See [[#Where It Is Now|Where It Is Now]].

## ***How It Works***
---
*Every method below is the same loop with different details: compare against neighbors, decide what you can, shrink the active set, repeat. The engineering is in making each round cheap and making the decisions good.*

### MIS - One Round as a CUDA Kernel

A minimal Luby-style MIS with fixed hashed priorities, one thread per vertex over a CSR graph ([[Sparse Linear Algebra on GPUs|CSR]] as in the sparse notes):

```cuda
// status[v]: 0 = undecided, 1 = in the set, 2 = out
__device__ __forceinline__ unsigned long long prio(unsigned v) {
    unsigned h = v * 0x9E3779B1u;  h ^= h >> 15;  h *= 0x85EBCA6Bu;  h ^= h >> 13;
    return ((unsigned long long)h << 32) | v;          // hash, ties broken by id
}

__global__ void mis_round(const int* rowptr, const int* col,
                          volatile unsigned char* status, int n, int* changed) {
    int v = blockIdx.x * blockDim.x + threadIdx.x;
    if (v >= n || status[v] != 0) return;              // only undecided vertices work
    unsigned long long pv = prio(v);
    for (int e = rowptr[v]; e < rowptr[v + 1]; ++e) {
        int u = col[e];
        unsigned char su = status[u];
        if (su == 1) { status[v] = 2; *changed = 1; return; }   // a neighbor is in: I am out
        if (su == 0 && prio(u) > pv) return;                    // a live neighbor outranks me: wait
    }
    status[v] = 1; *changed = 1;                       // I beat every live neighbor: join
}
// Host: launch mis_round until *changed stays 0 (or check a worklist size).
```

Line by line:

- `prio` turns the vertex ID into a pseudo-random 32-bit value and appends the ID, so every pair of vertices compares strictly. No random-number state is stored, and any thread (or GPU) can recompute a neighbor's priority, the trick MG-MIS uses to avoid sending priorities between GPUs ([MG-MIS, ICS 2025](https://hpcrl.github.io/ICS2025-webpage/program/Proceedings_ICS25/ics25-56.pdf)).
- The early `return` skips decided vertices, so later rounds cost less; production codes go further and keep a compacted worklist of undecided vertices ([[Parallel Reduction and Scan|prefix sums]] build it).
- If any neighbor is already in the set, `v` can never join, so it marks itself out.
- If an undecided neighbor has a higher priority, `v` must wait for that neighbor's fate. The scan stops at the first such neighbor, which ECL-MIS identifies as an important saving.
- If the loop finishes, `v` beat every live neighbor and joins.
- Why reading half-updated neighbors is safe: for two adjacent undecided vertices, the lower-priority one can only join after seeing the higher one marked out, and the higher one only goes out if it has a member neighbor. So two neighbors never both join, and the globally highest undecided vertex always makes progress. `volatile` keeps the compiler from caching `status` in registers; a stricter version uses relaxed atomic loads ([[CUDA Memory Model and Atomics]]).

What the kernel leaves out: hub vertices with millions of edges serialize one thread (production codes give high-degree vertices a warp or block; [[Warp Divergence and Warp-Level Primitives]]), every neighbor read is a scattered gather ([[Memory Coalescing]]), and a host loop pays a launch per round.

### MIS on Real GPUs - ECL-MIS and Its Successors

**ECL-MIS** (Burtscher, Devale, Azimi, Jaiganesh, Powers; ACM TOPC 2018) is the reference single-GPU code, and its choices show what matters ([paper](https://userweb.cs.txstate.edu/~mb92/papers/topc18.pdf)):

| Choice | What ECL-MIS does | Why |
|---|---|---|
| Priority | Lower degree means higher priority, $f(x) = d_{avg}/(d_{avg}+x)$ for a vertex of degree $x$, with a random term only to break ties; fixed for the whole run | Low-degree vertices block few others, so taking them first gives larger sets (the same idea as greedy-by-degree) |
| State | One byte per vertex holds status *and* priority; the lowest bit marks whether the vertex is decided | One 1-byte read per neighbor instead of two arrays |
| Synchronization | "Asynchronous and atomic free": one kernel launch, no barriers between rounds | No launch or grid-sync cost per round |
| Early exit | Stop scanning at the first higher-priority neighbor | Less work per vertex per pass |

Results on a GTX Titan X: faster than Pannotia, CUSP and IrGL, with geomean speedups of 11.5x, 56.5x and 12.2x; on a K40, 9.4x, 43.7x and 10.6x. Sets averaged about 12% larger than Ligra's and serial PBBS's, and only 5.9% smaller than the *maximum* independent set where that was known.

Three successors in 2025 and 2026 extend it in different directions:

- **MG-MIS** (Texas State, ICS 2025) splits the graph across GPUs, recomputes remote priorities from the hash, and batches remote status checks. For graphs that don't fit on one GPU it was 22.88x faster than ECL-MIS with unified memory on two RTX 3080s, and 17.73x on four V100s; its random priorities give sets about 2.6% smaller than ECL-MIS's. For graphs that fit on one GPU, ECL-MIS is still faster ([ICS 2025](https://hpcrl.github.io/ICS2025-webpage/program/Proceedings_ICS25/ics25-56.pdf)).
- **cuMIS** (Texas State with NVIDIA's Kang and Rees, ICS 2026) is one code for single GPU, [[Unified Memory]], multi-GPU on one node (1D hash partitioning) and multi-node (2D partitioning). Its rounds are synchronous and process only the undecided vertices, with separate kernels for different degree groups ([[Multi-GPU Communication - NVLink and NCCL]]).
- **TC-MIS** (Nijhara and Banerjee, May 2026) rewrites the "how many candidate neighbors do I have" step as an SpMV over $16\times16$ adjacency tiles run with WMMA on [[Tensor Cores]], keeping priorities and state updates on CUDA cores ([arXiv 2605.29604](https://arxiv.org/html/2605.29604v1)).

### Distance-2 MIS for Aggregation

Aggregation AMG wants roots spread out so that each root plus its neighbors forms a separate aggregate; that is an MIS on $G^2$. Building $G^2$ explicitly is expensive, so GPU codes compare against the 2-hop neighborhood directly. Kokkos Kernels' MIS-2 ([Kelley and Rajamanickam, 2022](https://arxiv.org/pdf/2204.02934)):

1. **Tuples.** Each vertex has $(\text{status}, \text{priority}, \text{id})$ compared lexicographically with IN < UNDECIDED < OUT. The packed form stores an undecided vertex as `(priority << b) | (id + 1)`, with $b$ bits for the ID, so one integer comparison does the whole tuple comparison.
2. **Each round, four phases:** refresh priorities; compute each vertex's minimum tuple over its radius-1 neighborhood; take the minimum of those minima over neighbors (giving the radius-2 minimum) to decide IN or OUT; compact the worklists.
3. **Two worklists:** undecided vertices, and vertices not yet adjacent to an IN vertex; prefix sums compact both.

On a V100, the four optimizations (worklists, random priority, packed status, SIMD) gave 2.55x, 1.28x, 1.72x and 1.37x, 8.97x combined over the Bell et al. baseline. The paper's body puts it at 5-7x faster than CUSP, while its abstract says 3-8x faster than CUSP and ViennaCL, with similar quality. The same code runs on an AMD MI100 and CPUs and gives **the same result on every platform**, which matters for reproducible solvers ([[Deterministic and Batch-Invariant Kernels]]). In MueLu on a $100^3$ Laplace problem, MIS-2 aggregation needed 22 CG iterations against 25 for serial aggregation. The paper says aggregation got 22x faster, though its own table works out to about 19x.

PMIS for classical AMG is the distance-1 version on the *strength* graph (only couplings above a threshold count), with "number of points that strongly depend on me, plus random" as the priority. hypre's GPU builds default to PMIS ([hypre docs](https://hypre.readthedocs.io/en/latest/solvers-boomeramg.html)); details are in [[Algebraic Multigrid on GPUs#Parallel Coarsening - PMIS, MIS-2 and Matching|the AMG note]].

### Coloring - Three Families

```mermaid
flowchart LR
    subgraph JP["Jones-Plassmann (MIS rounds)"]
        J1[Fixed priorities] --> J2[Vertices whose higher-priority<br/>neighbors are all colored]
        J2 --> J3[Take smallest color<br/>not used by those neighbors]
        J3 --> J2
    end
    subgraph SP["Speculative (Gebremedhin-Manne style)"]
        S1[Every uncolored vertex picks<br/>smallest color it can see] --> S2[Detect edges with<br/>equal colors]
        S2 -->|conflicts| S3[Uncolor one endpoint<br/>by a rule] --> S1
    end
    subgraph HS["Hash / independent-set colors"]
        H1[k hash functions] --> H2[Local winners under each hash<br/>get a new color]
        H2 --> H3[Repeat on uncolored]
    end
```

**1. Jones-Plassmann (JP).** Priorities fix an order; a vertex colors itself, with the smallest color its already-colored neighbors don't use, once all its higher-priority neighbors are colored. With random priorities each round is a Luby MIS step; with largest-degree-first (LDF) priorities it mimics a good sequential order. JP is deterministic for fixed priorities, but its round count follows the longest priority chain.

- **ECL-GC** (Alabandi, Powers, Burtscher, PPoPP 2020) produces exactly the JP-LDF coloring in fewer steps with two shortcuts: a vertex may take its best possible color once no uncolored higher-priority neighbor can still choose that color, and an edge can be dropped once its endpoints' remaining color options no longer overlap. Parallelism rose 3.4x on average (up to 12.38x on rmat22). It used 30.6 colors (geomean) against 35.0 for CUSP and 149.4 for `csrcolor`, and was 5.5x faster than `csrcolor` and 29.9x faster than CUSP on a Titan V ([PPoPP 2020](https://userweb.cs.txstate.edu/~mb92/papers/ppopp20.pdf)).

**2. Speculative coloring.** Every uncolored vertex picks the smallest color not used by its neighbors *as it currently sees them*, in parallel; then a conflict pass finds edges whose endpoints chose the same color and uncolors one of them; repeat. Conflicts are rare because two neighbors must decide at the same moment. Kokkos's GPU versions ([Deveci, Boman, Devine, Rajamanickam 2016](https://www.osti.gov/servlets/purl/1344720)):

| Variant | Parallel over | Key trick | Result (K20X) |
|---|---|---|---|
| VB | Vertices | Each vertex scans its neighbors' colors and takes the smallest free one | 118.96 colors (geomean) |
| VB_BIT | Vertices | Forbidden colors as one integer bitmask held in a register | Up to 13.8x faster than VB |
| EB | Edges | Threads own edges instead of vertices, which spreads the work of high-degree vertices | 109.08 colors; 0.53 s vs 0.79 s for `csrcolor` (geomean) |

The VB_BIT idea in miniature: a thread keeps a 32- or 64-bit word with bit $c$ set if a neighbor uses color $c$ in the current window, then `__ffs(~forbidden)` gives the smallest free color in one instruction ([[Warp Divergence and Warp-Level Primitives|bit tricks]]). Compared with `csrcolor`, the colorings were 4x smaller (geomean, up to 48x), EB was 1.5x faster (up to 139x on a circuit matrix), and multicolor Gauss-Seidel with the better coloring finished PCG up to 33% faster.

**3. Hash-based independent sets.** NVIDIA's report and blog describe Jones-Plassmann-Luby (a random number per node; local maxima take a color) and the Cohen-Castonguay variant, which uses several hash functions to assign several colors per round ([NVIDIA blog](https://developer.nvidia.com/blog/graph-coloring-more-parallelism-for-incomplete-lu-factorization)). This is fast per round but, as the color counts above show, spends far more colors than LDF or first-fit. cuSPARSE's `csrcolor` is "an approximate coloring algorithm" with a `fractionToColor` parameter: it stops once that fraction of nodes is colored and gives every remaining node its own new color ([cuSPARSE docs](https://docs.nvidia.com/cuda/cusparse/legacy-api/reorderings-reference.html)), a deliberate trade of colors for setup time.

### Distance-2 and Distributed Coloring

Distance-2 coloring checks 2-hop neighborhoods, which multiplies work by the average degree. Bogle, Slota, Boman, Devine and Rajamanickam's hybrid MPI+GPU codes color each rank's part with Kokkos (VB_BIT, switching to EB_BIT above maximum degree 6,000, and NB_BIT for distance 2), exchange ghost colors, and recolor conflicts, preferring to recolor lower-degree vertices, which cut colors 8.9% and runtime about 7% for distance 1. They colored graphs of up to 76.7 billion edges on 128 V100s, and a 12.8-billion-vertex graph in under two seconds in weak scaling. Strong scaling is modest: 2.38x for distance 1 and 4.29x for distance 2 on 128 GPUs ([Parallel Computing](https://ar5iv.arxiv.org/html/2107.00075)). Coloring does little work per edge, so at scale it is a communication problem.

**Picasso** (PNNL, IPDPS 2024) attacks memory instead: each vertex draws a random list of $\alpha \log |V|$ colors from a palette of $\mathcal{P}$ colors, and only edges whose lists overlap (the conflict graph) are kept and colored with greedy list coloring; uncolored vertices go to the next round with a fresh palette. Building the conflict graph on an A100 made that step about 60x faster and the whole run about 16x faster, and the method used up to 68x less memory (140.23 GB down to 2.06 GB on one input). Quality held up: on one quantum-chemistry graph it used 880.6 colors on average, against 901 for sequential largest-degree-first, 943 for ECL-GC-R and 1,040 for Kokkos-EB ([arXiv 2401.06713](https://arxiv.org/html/2401.06713v2)). It is the same "drop edges whose endpoints cannot conflict" idea as ECL-GC's second shortcut, used to shrink a graph that would not fit.

### Matching - Handshakes and Suitors

All GPU matchers are variations of "propose, then match on mutual agreement":

| Algorithm | Round | Guarantee | GPU evidence |
|---|---|---|---|
| Handshake (Fagginger Auer and Bisseling) | Unmatched vertices are randomly blue (probability about 0.534) or red; blue proposes to a red neighbor, red accepts one proposal; mutual pairs match | Maximal; random matchings average over 99% of sequential greedy size | Up to 6.8x (random) and up to 37x (weighted) over sequential CPU codes on a C2050; slower below about $10^5$ edges ([paper](https://dspace.library.uu.nl/bitstream/1874/378660/1/Algorithm.pdf)) |
| Pointer / locally dominant | Every vertex points at its heaviest free neighbor; mutual pointers match; repeat | 1/2 of optimal weight | LD-GPU: 2-45x (geomean about 7x) over OpenMP Suitor on 256 threads; graphs to 5.8B edges on DGX-A100 ([SC24](https://par.nsf.gov/servlets/purl/10611144)) |
| Suitor | A vertex proposes to its heaviest neighbor that has no heavier suitor, displacing a lighter one, which then proposes elsewhere | 1/2 of optimal (same matching as locally dominant) | GPU Suitor on a K40 ([HiPC 2015](https://hpc.pnl.gov/people/hala/suitor.html)); inside BootCMatchG ([Parallel Computing 2020](https://iris.cnr.it/retrieve/69e3ff66-a889-4da0-b529-bec1a0d7a2e8/ParCo2020.pdf)) |

Two lessons from the multi-GPU SC24 matcher: synchronization and communication were about 90% of multi-GPU time, and NVLink was about 3x faster than PCIe on average. It was also much faster than RAPIDS cuGraph's matching (com-Orkut: 1.2 s against 32.4 s).

For **coarsening**, pairs are not enough: a graph halves per matching step. BootCMatchG gets a coarsening ratio of 4 by composing two pairwise prolongators ("double pairwise aggregates"), or $2^s$ by composing $s$ of them; its edge weights come from the matrix and a smooth vector, following compatible relaxation ([Bernaschi, D'Ambra, Pasquini](https://iris.cnr.it/retrieve/69e3ff66-a889-4da0-b529-bec1a0d7a2e8/ParCo2020.pdf)). The **Jet** multilevel partitioner runs heavy-edge matching on the GPU, then adds "two-hop" matches (leaves, twins and relatives) when more than 25% of vertices stay unmatched, as Mt-Metis does on CPUs; it coarsens to roughly 4k to 8k vertices and refines with a GPU label-propagation scheme. On an A100 it was at least 2x faster than Mt-Metis on more than 60% of instances and gave cuts more than 6% better than Metis and Mt-Metis ([Gilbert, Madduri, Boman, Rajamanickam, SISC 2024](https://par.nsf.gov/servlets/purl/10552378)).

### Where the Results Are Used

```mermaid
flowchart TB
    MIS[MIS / PMIS] --> CAMG[Classical AMG<br/>C/F splitting]
    MIS2[Distance-2 MIS] --> SA[Aggregation AMG<br/>roots + neighbors]
    MATCH[Weighted matching] --> PW[Pairwise aggregation AMG<br/>BootCMatchG, AmgX]
    MATCH --> PART[Multilevel graph partitioning<br/>Jet, coarsening]
    COL[Distance-1 coloring] --> GS[Multicolor Gauss-Seidel<br/>and ILU, HPCG]
    COL --> SCHED[Race-free parallel updates<br/>assembly, graph tasks]
    D2COL[Distance-2 coloring] --> JAC[Sparse Jacobian compression]
    D2COL --> CGS[Cluster / point GS with<br/>shared-neighbor updates]
```

- **Classical AMG.** PMIS picks C-points on the strength graph; it is hypre's GPU default and the source of most GPU AMG setup work besides SpGEMM ([[Algebraic Multigrid on GPUs]], [[Sparse Matrix-Matrix Multiplication (SpGEMM) on GPUs]]).
- **Aggregation AMG.** MIS-2 roots (CUSP, Kokkos/MueLu) or matchings (AmgX, BootCMatchG).
- **Smoothers and preconditioners.** Multicolor Gauss-Seidel and multicolor ILU apply one color at a time ([[Incomplete Factorization Preconditioners on GPUs]], [[Sparse Triangular Solve Kernels]]). Kokkos Kernels also colors *clusters* of vertices (built with MIS-2) for cluster multicolor Gauss-Seidel, which cut iterations by about 5% in the MIS-2 paper's tests.
- **Graph partitioning.** Matching-based coarsening is the first phase of multilevel partitioners like Jet, which in turn decide how distributed and multi-GPU solvers split work.
- **Race-free updates in general.** Coloring the conflict graph of a set of tasks lets each color run without atomics, and in a fixed order, which makes scatter-adds bitwise reproducible ([[Deterministic Scatter-Adds by Conflict-Free Scheduling]]); graph-task runtimes ran coloring itself as a relaxed-dependency workload ([[Work Stealing and Dynamic Load Balancing]], [[GPU-Resident Task Schedulers]]).

### Libraries

| Library | MIS | Coloring | Matching | Notes |
|---|---|---|---|---|
| cuSPARSE | | `csrcolor` (approximate, `fractionToColor`) | | Marked deprecated, "will be removed in the next major release" ([docs](https://docs.nvidia.com/cuda/cusparse/legacy-api/reorderings-reference.html)) |
| Kokkos Kernels | MIS-2, aggregation | VB, VB_BIT, EB, distance-2 (NB_BIT) | | Portable CUDA/HIP/CPU; used by MueLu and Trilinos ([Deveci](https://www.osti.gov/servlets/purl/1344720), [Kelley](https://arxiv.org/pdf/2204.02934)) |
| hypre BoomerAMG | PMIS (GPU default) | | | [hypre docs](https://hypre.readthedocs.io/en/latest/solvers-boomeramg.html) |
| AmgX | | Coloring for multicolor smoothers | Matching-based aggregation | [NVIDIA Research](https://research.nvidia.com/publication/2015-10_amgx-library-gpu-accelerated-algebraic-multigrid-and-preconditioned-iterative), [GitHub](https://github.com/NVIDIA/AMGX) |
| BootCMatchG | | | Suitor, weighted by a smooth vector | Single and multi-GPU ([multi-GPU paper](https://ar5iv.labs.arxiv.org/html/2303.02352)) |
| ECL suite (Texas State) | ECL-MIS | ECL-GC (JP-LDF with shortcuts) | | Research codes with source on the authors' pages |
| Jet | | | Heavy-edge + two-hop matching | Kokkos-based partitioner |

## ***Where It Is Now***
---
*As of December 2026, the algorithms are settled and the work is in scale, special hardware and dynamic graphs; NVIDIA's own library route for coloring is being retired.*

- **Vendor library.** cuSPARSE's `csrcolor` carries a deprecation notice saying it "will be removed in the next major release" ([cuSPARSE docs](https://docs.nvidia.com/cuda/cusparse/legacy-api/reorderings-reference.html)), part of the same retirement of legacy preconditioner routines noted in the [[Incomplete Factorization Preconditioners on GPUs|ILU note]]. Code that needs a GPU coloring should plan on Kokkos Kernels, AmgX or its own kernel.
- **Trillion-edge MIS (ICS 2026).** cuMIS computed an MIS of a Graph500 scale-35 graph (about a trillion edges) in **2.06 s** on 256 H100s. Against ECL-MIS on one H100 it was up to 5.8x faster, and against MG-MIS 15-65x faster ([cuMIS](https://userweb.cs.txstate.edu/~fsr11/pubs/ics26.pdf)). The paper states its speedups slightly differently in different places (for example "up to 5x" and 5.8x). It is a research code, not part of cuGraph.
- **Tensor-core MIS (May 2026).** TC-MIS reports average speedups over ECL-MIS of 2.84x (RTX A5000), 4.84x (L40S), 5.20x (RTX 5080) and **18.80x on an H200** (up to 44.38x), on graphs of 0.26 to 4.85 million vertices. Its best heuristic's set size was within 0.17% of ECL-MIS's. Hub-heavy power-law graphs gained little (1.14x on one), and the paper's profiling found its first phase taking 83% of the time ([arXiv 2605.29604](https://arxiv.org/html/2605.29604v1)). This is a preprint with tests on mid-sized graphs.
- **Dynamic MIS (Nov 2026).** DMG-MIS keeps an MIS valid under batched edge insertions and deletions across GPUs, re-running a Luby-style pass only on affected vertices. On two RTX 4090s over PCIe, batches of 1,000 updates were 20.86x (insertions) and 25.72x (deletions) faster than recomputing, but at batches of 10% of the edges several high-degree graphs fell below 1x; set sizes stayed within 1% of recomputation ([arXiv 2611.39501](https://arxiv.org/pdf/2611.39501)). This fits the wider move to [[Dynamic and Streaming Graphs on GPUs]].
- **Coloring and matching.** No new GPU coloring paper since Picasso (2024) has changed the picture we found; Kokkos (speculative), ECL-GC (deterministic JP-LDF) and Picasso (memory-light) cover the main needs. Multi-GPU matching is dominated by communication, and its main consumers (AMG coarsening and partitioning) only need a heavy maximal matching, not an optimal one.
- **In solvers.** hypre on GPUs defaults to PMIS coarsening ([[Algebraic Multigrid on GPUs]] covers its smoother choices); coloring stays central in HPCG implementations and in ILU-based codes such as OPM Flow, where the coloring route finished slightly faster than level scheduling despite needing 40,863 vs 22,626 iterations ([OPM Flow study](https://arxiv.org/html/2309.11488v2)).

## ***Trade-offs & Open Problems***
---
*The main tension is between parallelism and quality, in two senses: how good the set or coloring is as a graph object, and how good the numerical method built on it is.*

| Choice | Gains | Costs |
|---|---|---|
| Random priorities | $O(\log n)$ expected rounds; easy multi-GPU (hash) | Smaller sets and more colors than degree-aware orders |
| Degree-aware priorities (LDF, low-degree-first MIS) | Better quality | Long priority chains on some graphs (cuMIS: 2,441 rounds on a road network) |
| Asynchronous, atomic-free rounds | No launches or barriers per round | Results can vary run to run unless the rule is order-independent; relies on careful memory-model reasoning |
| Speculate and repair | Few colors, few rounds | Nondeterministic colorings; conflict passes |
| Hash/multi-hash colors | Very fast setup | Many more colors (`csrcolor`: about 4x the colors of Kokkos EB) |
| More colors or less regular aggregates | More parallel work per step | Weaker smoother or hierarchy, more iterations |

Open problems:

- **Picking the coloring by solver time, not colors.** The useful metric is time to solution. OPM Flow's coloring ILU nearly doubled iterations; Deveci et al. saw up to 33% faster PCG from fewer colors. There is no cheap predictor of which coloring or ordering a given matrix prefers ([[Incomplete Factorization Preconditioners on GPUs]]).
- **Determinism.** Speculative coloring and asynchronous MIS can give different results on different runs or GPUs; Kokkos's MIS-2 and ECL-GC show deterministic versions are possible, but not all libraries provide them ([[Deterministic and Batch-Invariant Kernels]]).
- **Hubs and memory.** Power-law hubs defeat one-thread-per-vertex and tile-based tensor-core formats (TC-MIS's weakest case), and $G^2$ for distance-2 problems can be far larger than $G$. Picasso's palette sparsification is one answer; implicit 2-hop scans are another.
- **Scale versus communication.** At 128+ GPUs, coloring and matching spend most of their time communicating (about 90% for multi-GPU matching), so better partitioning and fewer, larger messages matter more than kernel speed ([[Multi-GPU Communication - NVLink and NCCL]]).
- **Dynamic graphs.** DMG-MIS shows incremental updates win only for small batches; when to switch to recomputation, and whether colorings and matchings can be maintained as cheaply, is open (GPU coloring repair for scatter schedules is covered in [[Incremental Recoloring for Changing Scatter Patterns]]).
- **Tensor-core graph kernels.** TC-MIS's H200 gains are large, but on mid-sized graphs in a preprint; whether they hold on billion-edge, skewed graphs is not shown.

## ***Resources***
---
*Luby and the two PMIS papers for the theory; ECL-MIS, ECL-GC and the Kokkos papers for how to write the kernels; the 2024 to 2026 papers for scale.*

**Foundations**
- [A Simple Parallel Algorithm for the Maximal Independent Set Problem](https://users.cs.utah.edu/~hari/teaching/bigdata/SICOM86-LubyM-Parallel.Algorithm.Graph.Maximal.Independent.Set.pdf), Luby, SIAM J. Comput. 15(4), 1986.
- [Graph coloring on coarse grained multicomputers](https://eecs.wsu.edu/~assefaw/publications/DAM131-1-2003.pdf), Gebremedhin, Guerin Lassous, Gustedt, Telle, Discrete Applied Mathematics 131, 2003 (background on Jones-Plassmann and speculative coloring).
- [What Color Is Your Jacobian? Graph Coloring for Computing Derivatives](https://www.eecs.wsu.edu/~assefaw/CSCAPES-src/coloringpage/abstracts/sirev.htm), Gebremedhin, Manne, Pothen, SIAM Review 2005.
- [Reducing Complexity in Parallel Algebraic Multigrid Preconditioners](https://www.osti.gov/biblio/883821), De Sterck, Yang, Heys, SIMAX 2006 (PMIS), and [Distance-Two Interpolation for Parallel Algebraic Multigrid](https://www.osti.gov/servlets/purl/940875), De Sterck, Falgout, Nolting, Yang, 2007.

**GPU MIS**
- [A High-Quality and Fast Maximal Independent Set Implementation for GPUs](https://userweb.cs.txstate.edu/~mb92/papers/topc18.pdf), Burtscher et al., ACM TOPC 5(2), 2018.
- [Parallel, Portable Algorithms for Distance-2 Maximal Independent Set and Graph Coarsening](https://arxiv.org/pdf/2204.02934), Kelley and Rajamanickam, 2022.
- [A Multi-GPU Algorithm for Computing Maximal Independent Sets in Large Graphs](https://hpcrl.github.io/ICS2025-webpage/program/Proceedings_ICS25/ics25-56.pdf), ICS 2025.
- [cuMIS: A Unified Scalable Framework for Computing Maximal Independent Sets on Trillion-Edge Graphs](https://userweb.cs.txstate.edu/~fsr11/pubs/ics26.pdf), Nke, Lee, Kang, Rees, ICS 2026.
- [TC-MIS: Maximal Independent Set on Tensor-cores](https://arxiv.org/html/2605.29604v1), Nijhara and Banerjee, May 2026.
- [DMG-MIS: A Multi-GPU Algorithm for Maximal Independent Set Computation on Dynamic Graphs](https://arxiv.org/pdf/2611.39501), Murugan et al., Nov 2026.

**GPU coloring**
- [Parallel Graph Coloring with Applications to the Incomplete-LU Factorization on the GPU](https://research.nvidia.com/publication/parallel-graph-coloring-applications-incomplete-lu-factorization-gpu), Naumov, Castonguay, Cohen, NVR-2015-001, and the [NVIDIA blog post](https://developer.nvidia.com/blog/graph-coloring-more-parallelism-for-incomplete-lu-factorization).
- [cuSPARSE reorderings reference (`csrcolor`)](https://docs.nvidia.com/cuda/cusparse/legacy-api/reorderings-reference.html).
- [Parallel Graph Coloring for Manycore Architectures](https://www.osti.gov/servlets/purl/1344720), Deveci, Boman, Devine, Rajamanickam, IPDPS 2016.
- [Increasing the Parallelism of Graph Coloring via Shortcutting](https://userweb.cs.txstate.edu/~mb92/papers/ppopp20.pdf), Alabandi, Powers, Burtscher, PPoPP 2020.
- [Parallel Graph Coloring Algorithms for Distributed GPU Environments](https://ar5iv.arxiv.org/html/2107.00075), Bogle, Slota, Boman, Devine, Rajamanickam.
- [Picasso: Memory-Efficient Graph Coloring Using Palettes With Applications in Quantum Computing](https://arxiv.org/html/2401.06713v2), Ferdous et al., IPDPS 2024.

**GPU matching and its uses**
- [A GPU Algorithm for Greedy Graph Matching](https://dspace.library.uu.nl/bitstream/1874/378660/1/Algorithm.pdf), Fagginger Auer and Bisseling, LNCS 7174, 2012.
- [GPU Suitor](https://hpc.pnl.gov/people/hala/suitor.html) (Naim, Manne, Halappanavar, Tumeo, Langguth, HiPC 2015).
- [Efficient Weighted Graph Matching on GPUs](https://par.nsf.gov/servlets/purl/10611144), Mandulak, Ghosh, Ferdous, Halappanavar, Slota, SC24.
- [AMG based on compatible weighted matching for GPUs](https://iris.cnr.it/retrieve/69e3ff66-a889-4da0-b529-bec1a0d7a2e8/ParCo2020.pdf), Bernaschi, D'Ambra, Pasquini, Parallel Computing 92, 2020; [multi-GPU version](https://ar5iv.labs.arxiv.org/html/2303.02352).
- [Jet: Multilevel Graph Partitioning on Graphics Processing Units](https://par.nsf.gov/servlets/purl/10552378), Gilbert, Madduri, Boman, Rajamanickam, SISC 46(5), 2024.
- [Exposing Fine-Grained Parallelism in Algebraic Multigrid Methods](https://research.nvidia.com/sites/default/files/pubs/2011-06_Exposing-Fine-Grained-Parallelism/nvr-2011-002.pdf), Bell, Dalton, Olson, NVR-2011-002.

## ***Related Notes***
---
*These graph kernels sit between the irregular-traversal machinery they share with graph analytics and the solvers and partitioners that consume their output.*

- [[Incremental Recoloring for Changing Scatter Patterns]] — Repairing colorings when the graph changes, and when to rebuild instead.
- [[Biclique Covers and Bit-Mask Compilation]] — Collision masks from graph covers, with coloring as one way to find cliques.
- [[Treelet Restructuring and Partial BVH Repair on GPUs]] — Atomic-maximum locks that choose non-overlapping tree patches by gain.
- [[Leaf Packing and Triangle Pairs in GPU BVHs]] — Pairing mesh triangles by mutual best choice inside a warp.
- [[Algebraic Multigrid on GPUs]] — PMIS, MIS-2 and matching as coarsening, and the smoother choices that coloring enables.
- [[Incomplete Factorization Preconditioners on GPUs]] — Multicolor ILU and the iteration cost of reordering.
- [[Sparse Triangular Solve Kernels]] — Level scheduling, the alternative to coloring for triangular solves.
- [[HPCG and HPG-MxP Optimization]] — Multicolored Gauss-Seidel on the 27-point stencil.
- [[Sparse Matrix-Matrix Multiplication (SpGEMM) on GPUs]] — The other big cost of AMG setup.
- [[Krylov Solvers on GPUs]] — The solvers whose iteration counts these choices change.
- [[Sparse Linear Algebra on GPUs]] — CSR, SpMV and the sparsity graph these algorithms run on.
- [[Graph Analytics on GPUs]] — Frontiers, load balancing and gathers: the same traversal machinery as BFS.
- [[Dynamic and Streaming Graphs on GPUs]] — Graph updates, the setting of DMG-MIS.
- [[Parallel Reduction and Scan]] — Worklist compaction between rounds.
- [[Warp Divergence and Warp-Level Primitives]] — Hub vertices, warp-per-vertex work and bitmask color selection.
- [[Memory Coalescing]] — Neighbor status reads are gathers.
- [[CUDA Memory Model and Atomics]] — Why atomic-free asynchronous MIS is safe, and what `volatile` does and does not promise.
- [[Deterministic and Batch-Invariant Kernels]] — Reproducible colorings and aggregates.
- [[Work Stealing and Dynamic Load Balancing]] — Coloring as a relaxed-dependency task workload (Atos).
- [[Tensor Cores]] — TC-MIS's WMMA neighbor counts.
- [[Unified Memory]] — Out-of-core MIS and its page-thrashing limit.
- [[Multi-GPU Communication - NVLink and NCCL]] — The communication that dominates multi-GPU coloring and matching.
- [[Sorting and Hashing on GPUs]] — The hash functions behind fixed pseudo-random priorities.
- [[Register Allocation]] — The compiler's graph-coloring problem, solved sequentially and for a different goal.
- [[Deterministic Scatter-Adds by Conflict-Free Scheduling]] — Using colors as rounds for race-free, bitwise-reproducible scatter-adds, and the hub floor on round count.
- [[Lane-Capped Coloring and Round Packing]] — Balanced, equitable and size-capped colorings for warp rounds and global colors.
- [[Colored Gauss-Seidel in GPU Physics Solvers]] — Vertex-colored Gauss-Seidel in VBD and Newton, and recoloring for contacts.
- [[Vertex Covers and Symmetric Self-Collision Queries]] — Weighted vertex cover, the complement of an independent set, used to choose collision queries.
