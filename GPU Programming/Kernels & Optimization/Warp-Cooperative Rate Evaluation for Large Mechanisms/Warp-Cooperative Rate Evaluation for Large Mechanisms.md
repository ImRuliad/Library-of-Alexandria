---
tags:
  - gpu-programming
  - kernels-and-optimization
  - chemical-kinetics
  - combustion
  - atmospheric-chemistry
  - warp-level
  - segmented-reduction
  - atomics
  - register-pressure
  - occupancy
aliases:
  - Warp per Cell Rate Evaluation
  - Deep Vectorization of Chemical Kinetics
  - Per-Block Chemistry
  - Reaction-Parallel Rate Evaluation
status: complete
sources:
  - https://www.arxiv.org/pdf/1809.01029
  - https://arxiv.org/pdf/1608.05794
  - https://arxiv.org/pdf/1309.3018
  - https://ar5iv.labs.arxiv.org/html/1607.03884
  - https://arxiv.org/html/2411.02640v2
  - https://arxiv.org/html/2510.23993v2
  - https://mdpi.com/1996-1073/14/9/2710/html
  - https://github.com/MatthewBonanni/mallard/pull/119
  - https://arxiv.org/html/2501.00011v1
  - https://arxiv.org/html/2405.17363v1
  - https://arxiv.org/pdf/2005.11468
  - https://gmd.copernicus.org/articles/19/1281/2026/
  - https://www.osti.gov/servlets/purl/1881665/
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Where the Parallelism Is Inside One Cell|Where the Parallelism Is Inside One Cell]]
    - [[#Shallow and Deep, Thread and Block|Shallow and Deep, Thread and Block]]
    - [[#The Reduction Into Species|The Reduction Into Species]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Warp-per-Cell Pipeline|The Warp-per-Cell Pipeline]]
    - [[#A Warp-per-Cell Rate Kernel, Line by Line|A Warp-per-Cell Rate Kernel, Line by Line]]
    - [[#Scatter, Gather or Matrix|Scatter, Gather or Matrix]]
    - [[#Worked Example - Lane Utilization by Mechanism|Worked Example: Lane Utilization by Mechanism]]
    - [[#Worked Example - How Many Cells Fill an H100|Worked Example: How Many Cells Fill an H100]]
    - [[#Worked Example - Shared Memory per Cell|Worked Example: Shared Memory per Cell]]
    - [[#Why Generated Constants and Lane-Parallel Reactions Clash|Why Generated Constants and Lane-Parallel Reactions Clash]]
    - [[#Choosing a Mapping|Choosing a Mapping]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Most GPU chemistry gives each grid cell one thread. For large mechanisms that thread runs out of registers and the GPU runs out of cells to keep busy, so the alternative is to give each cell a warp (or a team): lanes split the reactions, then sum their contributions into species. The split is easy; the sum, the parameter loads and the residency are where it is won or lost.*

- **Two mappings, two names.** Each thread evaluating a different cell is "shallow" vectorization; lanes cooperating on one cell is "deep" vectorization, "also referred to as 'per-block' in previous GPU works" ([pyJac-v2](https://www.arxiv.org/pdf/1809.01029)). Every published chemistry code generator emits the shallow form ([[Chemical Kinetics Code Generation for GPUs]]).
- **Why shallow stops paying.** Unrolled one-thread rate code for GRI-Mech 3.0 keeps 178 doubles live and spills 404 bytes even at 255 registers; for a 129-species ethanol mechanism, 401 live doubles and 2,288 bytes spilled ([KinetiX](https://arxiv.org/html/2411.02640v2), [[Register Pressure and Spilling]]). A thread that needs 255 registers also lets only 256 threads live on an SM.
- **What a warp buys.** Reactions are independent, so 32 lanes take 32 reactions at a time (11 rounds for GRI-Mech's 325 reactions, 92% of lanes busy; this note's arithmetic). The cell's state moves to [[Shared Memory and Bank Conflicts|shared memory]], each lane holds only one reaction's temporaries, and about 4,000 to 8,000 cells fill an H100 instead of tens of thousands.
- **What it costs.** Each reaction adds into 3 to 6 species, so lanes collide. The choices are shared-memory atomics (fast, but the summation order changes run to run), a gather over a species-to-reaction list (deterministic, uneven) or a matrix product $\nu q$ ([[Segmented Reductions and Sorts on GPUs]]).
- **The evidence is thin but consistent.** Block-per-ODE beat thread-per-ODE below about 1,000 ODEs and lost by up to 2× above that (Stone & Davis, via the [Niemeyer & Sung review](https://arxiv.org/pdf/1309.3018)). pyJac-v2's deep path needed FP64 atomics that NVIDIA's OpenCL lacked, so it was never measured on a GPU ([pyJac-v2](https://www.arxiv.org/pdf/1809.01029)). A 2026 Kokkos solver picks "a warp per cell on GPUs from 16 species" and reports large gains on 100-species and larger mechanisms, in combination with other changes ([mallard PR 119](https://github.com/MatthewBonanni/mallard/pull/119)).

## ***The Problem***
---
*A reacting-flow code evaluates the same rate function for every cell, many times per step. One thread per cell is the obvious mapping and the right one for small mechanisms; it breaks down from two sides as mechanisms grow: the thread's working set no longer fits, and there may not be enough cells to fill the machine.*

The rate function computes, for every reaction, a forward and reverse rate constant and a rate of progress $q_j$, then sums those into a production rate $\dot\omega_k$ for every species ([[Chemical Kinetics Code Generation for GPUs]] derives the formulas). With one thread per cell ([[Batched Stiff Chemistry Integration on GPUs]]):

- **Registers run out.** The thread must hold the cell's concentrations, the per-species thermodynamic terms and whatever intermediates the compiler keeps. KinetiX measured 46 live doubles for a 9-species hydrogen mechanism (fits), 178 for GRI-Mech 3.0 and 401 for ethanol; a thread can hold about 127 doubles ([KinetiX](https://arxiv.org/html/2411.02640v2)). The rest goes to local memory.
- **Occupancy collapses.** A thread at the 255-register limit allows 8 warps per SM, one eighth of the 64 an H100 SM can hold ([[Occupancy and Latency Hiding]]).
- **Cells run out.** Adaptive mesh refinement codes process hundreds of small grids per step, and integrators end with a tail of a few stiff cells ([Carreon et al.](https://arxiv.org/html/2510.23993v2)); flamelet and 0-D reactor studies may have only hundreds of states. A one-cell-per-thread kernel with 300 active cells uses 300 threads of a GPU that holds 270,336.
- **Cells diverge.** In an adaptive integrator, cells in one warp take different numbers of steps, and "the realized cost will be the maximum number of iterations needed by any thread within the same thread warp" ([Stone, Alferman & Niemeyer](https://arxiv.org/pdf/1608.05794)).

The alternative is to keep the cell intact and spread its work across a warp. The reactions are the natural unit to split, because each reaction's rate depends only on temperature, pressure and a handful of concentrations.

## ***Foundations***
---
*Three ideas: inside one cell, reactions and species are both parallel loops separated by one reduction; the literature calls the two mappings shallow/per-thread and deep/per-block; and the reduction from reactions into species is a sparse, irregular sum that decides the design.*

### Where the Parallelism Is Inside One Cell

One rate evaluation for one cell has four phases:

| Phase | Loop over | Count (GRI-Mech 3.0) | Dependencies |
|---|---|---|---|
| Shared scalars | none | $\ln T$, $1/T$, total concentration | Every later phase reads them |
| Species thermodynamics | species | 53 Gibbs terms $e_k = \exp(-g_k/RT)$ | Independent per species |
| Reactions | reactions | 325 rate constants and rates of progress $q_j$ | Read $e_k$ and $C_k$ of 2 to 6 species; independent of each other |
| Production rates | species | 53 sums $\dot\omega_k = \sum_j \nu_{kj} q_j$ | Each needs every reaction the species appears in |

Counts from [KinetiX](https://arxiv.org/html/2411.02640v2). Phases 2 and 3 are embarrassingly parallel. Phase 4 is a reduction whose "segments" (the reactions touching one species) overlap: one reaction contributes to several species. A barrier separates phase 2 from 3 and phase 3 from 4.

The independence is old news: Adhikari et al.'s batched reactor code notes that "the forward rate expression for different reactions can be evaluated separately and independently" and runs one GPU kernel each for forward constants, equilibrium constants and reverse constants ([Adhikari et al.](https://arxiv.org/pdf/2005.11468)).

### Shallow and Deep, Thread and Block

| Name in the literature | Meaning | Who uses the term |
|---|---|---|
| Shallow vectorization, per-thread, one-thread-per-ODE | Each lane or thread handles a different cell | pyJac-v2, Curtis et al., Stone & Davis |
| Deep vectorization, per-block, one-block-per-ODE | Lanes or threads of one compute unit cooperate on one cell | pyJac-v2, Stone & Davis |
| Team per cell (Kokkos) | A Kokkos team, which is a CUDA block or a slice of one, cooperates on one cell | TChem, TChem-atm, mallard |
| Warp per cell | The team is exactly one warp (32 lanes; 64 on most AMD GPUs) | mallard; [[Block-per-Cell Implicit Integrators on GPUs]] |

pyJac-v2 defines deep vectorization as a compute unit using its "SIMD lanes/SIMT threads cooperatively to evaluate the thermochemical source terms for a single thermochemical state", and names its costs: it "requires synchronization between SIMD lanes/SIMT threads via memory fences/barriers", "a potentially expensive operation", and "may result in SIMD waste or SIMT thread divergence" ([pyJac-v2](https://www.arxiv.org/pdf/1809.01029)). Curtis et al. add the advantages: "A per-block approach also offers significantly more local cache memory and available registers for solving an IVP", and "the impact of thread divergence on integrators is typically less severe" ([Curtis, Niemeyer & Sung](https://ar5iv.labs.arxiv.org/html/1607.03884)).

Note one trap in names: Stone, Alferman and Niemeyer's "deep" vectorization is a CPU thread whose compiler vectorizes the species and reaction loops of one ODE; their GPU runs were one thread per ODE ([Stone, Alferman & Niemeyer](https://arxiv.org/pdf/1608.05794)).

Memory layout flips with the mapping. pyJac-v2 shows that per-cell-contiguous ("C") order "may lead to uncoalesced memory accesses on the GPU" for shallow kernels, while species-contiguous across cells ("F") order "enables coalesced memory accesses for 'F'-ordered, deep SIMT vectorization" in its layout scheme ([pyJac-v2](https://www.arxiv.org/pdf/1809.01029)). The plain-CUDA version: with one thread per cell, adjacent threads should read adjacent cells, so species $k$ of all cells must be contiguous; with one warp per cell, adjacent lanes read adjacent species of one cell, so each cell's species must be contiguous ([[Memory Coalescing]]).

### The Reduction Into Species

$$
\dot\omega_k = \sum_{j=1}^{N_R} (\nu''_{kj} - \nu'_{kj})\, q_j
$$

*In words: species $k$'s production rate is the signed sum of the rates of every reaction it takes part in, weighted by how many molecules it gains or loses.* The matrix $\nu = \nu'' - \nu'$ is $N_S \times N_R$ and very sparse: a reaction usually has two reactants and two products (third-body collision partners change $q_j$ but not $\nu$).

With one thread per cell this sum is free: the generated code writes each species' terms as one expression. With lanes holding different reactions, three ways exist to compute it:

- **Scatter.** Each lane adds $\pm q_j$ into each of its reaction's species with an atomic add. Number of atomic operations: about $s \cdot N_R$ for $s$ species per reaction.
- **Gather.** Lanes write $q_j$ to shared memory; after a barrier, each lane owns a species and sums over a precomputed list of its reactions (the transpose of $\nu$, stored like a CSR matrix). This is a [[Segmented Reductions and Sorts on GPUs|segmented reduction]] with uneven segments.
- **Matrix.** Treat $\nu q$ as a matrix-vector product, or across many cells as a matrix-matrix product ([Barwey & Raman](https://mdpi.com/1996-1073/14/9/2710/html), [[Tiled Matrix Multiplication (GEMM)]]).

The same three choices appear in [[GPU Histogram and Scatter-Add Kernels]] (planned) and in sparse matrix transposes; what is special here is that the pattern is fixed by the mechanism and known before compilation.

## ***How We Got Here***
---
*Early GPU chemistry tried every mapping; one thread per cell won for the common case of many cells and moderate mechanisms, and code generators were built around it. Warp- and team-level mappings stayed alive for large mechanisms and few cells, and came back in 2026 Kokkos solvers.*

```mermaid
timeline
    title Mapping chemistry onto GPU threads
    2010 : S3D getrates on GPU - all grid points in parallel
    Early 2010s : Shi et al. - all reactions of one system in parallel, pays only for large mechanisms
    2013 : Stone and Davis - one block per ODE wins below about 1000 ODEs
    2016-18 : Stone, Alferman, Niemeyer - shallow vs deep on CPU, MIC, GPU : pyJac-v2 - deep path needs FP64 atomics
    2021 : Barwey and Raman - matrix formulation over cells, species, reactions : TChem v2 - Kokkos team parallelism
    2025 : CAMP GPU derivative - one thread per reaction with atomicAdd : Carreon et al. - back to one thread per cell
    2026 : mallard - warp per cell from 16 species
```

| When | What | What it showed |
|---|---|---|
| 2010 | Spafford et al. port S3D's species-rate routine, computing "the rates for all grid points in parallel" for a 22-species ethylene mechanism | About 15× (FP32) and 9× (FP64); one thread per grid point is the default ([Niemeyer & Sung review](https://arxiv.org/pdf/1309.3018)) |
| Early 2010s | Shi et al. use the GPU to "simultaneously calculate all the reaction rates for a single kinetic system" | Up to 22× for mechanisms above 1,000 species; under 100 species "the GPU version performed similarly or even slower than the CPU-only version" (same review) |
| 2013 | Stone & Davis compare one-block-per-ODE with one-thread-per-ODE for RKF45 and DVODE | "At lower numbers of ODEs (e.g., <1000), the one-block-per-ODE approach is more efficient"; "the thread-based approach performs up to twice as fast for larger numbers of ODEs" (same review) |
| 2016–17 | Curtis et al. and Stone et al. build per-thread GPU integrators; Curtis et al. summarize Stone & Davis | "a per-thread implicit integration algorithm outperforms the per-block implementation of the same algorithm", and per-block tuning "requires significant manual tuning" ([Curtis et al.](https://ar5iv.labs.arxiv.org/html/1607.03884)) |
| 2018 | pyJac-v2 generates both shallow and deep OpenCL | "The Intel and Nvidia OpenCL runtimes lack implementations of atomic operations on double-precision variables; pyJac currently needs these to run deep-vectorized code." Deep code ran only on POCL (a CPU runtime), where "No speedup is achieved for either vectorization type" ([pyJac-v2](https://www.arxiv.org/pdf/1809.01029)) |
| 2021 | Barwey & Raman write kinetics as matrix products over a batch of cells, as two neural-network-like layers with exponential activations | Lets cuBLAS do the work; "does not require training and exactly represents the chemistry mechanism" ([Barwey & Raman](https://mdpi.com/1996-1073/14/9/2710/html)) |
| 2021–26 | TChem and TChem-atm run a Kokkos "team routine" per sample, with "nested parallel loops" for rate constants, rates of progress and net production rates | Team size and vector length are tunable; tuning gave "up to a factor-of-two speed improvement on the NVIDIA H100" ([TChem-atm](https://gmd.copernicus.org/articles/19/1281/2026/)) |
| Jan 2025 | BSC's CAMP GPU derivative: "The number of GPU threads initialized is equal to the number of reactions", summed with `atomicAdd` | About 1.2× at 10,000 cells; host transfers took "near 90% of the GPU execution time" ([Guzman et al.](https://arxiv.org/html/2501.00011v1)) |
| Oct 2025 | Carreon et al. (Michigan) replace the cells-and-species matrix approach with "a single kernel across all cells from all grids" where "each thread is mapped to a single cell" | "cuBLAS performs poorly on small grids"; launch overhead across hundreds of AMR grids outweighed it; up to 6× on chemistry together with a bulk-then-sparse integration scheme ([Carreon et al.](https://arxiv.org/html/2510.23993v2)) |
| Oct 2026 | mallard (an open Kokkos solver) writes every chemistry kernel once for thread or team per cell and picks "a warp per cell on GPUs from 16 species, one thread per cell on CPUs" | Production rates computed in chunks of four reactions so no lane carries a long row; fixed-order reductions ([mallard PR 119](https://github.com/MatthewBonanni/mallard/pull/119)) |

The Stone & Davis and Shi et al. results are quoted from the Niemeyer & Sung review; this run did not read the original papers.

## ***How It Works***
---
*A warp-per-cell rate kernel loads one cell into shared memory, lets lanes split species and then reactions, and reduces reaction rates into species. The worked examples size each piece on an H100: how many lanes do useful work, how many cells fill the GPU, and how much shared memory each cell takes.*

### The Warp-per-Cell Pipeline

```mermaid
flowchart LR
    A[Load cell state<br/>lane k reads species k<br/>coalesced] --> B[Shared scalars<br/>ln T, 1/T, C total<br/>every lane computes]
    B --> C[Species phase<br/>lane k computes e_k<br/>for k = lane, lane+32, ...]
    C --> S1{{__syncwarp}}
    S1 --> D[Reaction phase<br/>lane computes q_j<br/>for j = lane, lane+32, ...]
    D --> E{Reduce into species}
    E -->|scatter| F[atomicAdd into<br/>shared wdot]
    E -->|gather| G[store q_j, __syncwarp,<br/>lane k sums its reactions]
    F --> S2{{__syncwarp}}
    G --> H[Write wdot<br/>lane k writes species k]
    S2 --> H
```

Barriers are `__syncwarp()` because one warp owns the cell; a team larger than a warp needs `__syncthreads()` or a [[Cooperative Groups]] tile barrier instead ([[Warp Divergence and Warp-Level Primitives]]).

### A Warp-per-Cell Rate Kernel, Line by Line

Illustrative CUDA, not any tool's output: forward rates only, every reaction with exactly two reactants and two products, `NS` species known at compile time.

```cpp
struct Rxn { double lnA, beta, EaR; int r0, r1, p0, p1; };

template <int NS>
__global__ void rates_warp_per_cell(const double* __restrict__ T,     // [ncell]
                                    const double* __restrict__ C,     // [ncell][NS], cell-major
                                    const Rxn*    __restrict__ rx, int NR,
                                    double*       __restrict__ wdot, int ncell) {
  __shared__ double sm[8][2 * NS];                     // 8 warps per block, one cell each
  const int lane = threadIdx.x & 31, w = threadIdx.x >> 5;
  const int cell = blockIdx.x * 8 + w;
  if (cell >= ncell) return;                           // the whole warp leaves together
  double* c = sm[w];  double* wd = sm[w] + NS;
  for (int k = lane; k < NS; k += 32) { c[k] = C[cell * NS + k]; wd[k] = 0.0; }
  __syncwarp();
  const double lnT = log(T[cell]), invT = 1.0 / T[cell];
  for (int j = lane; j < NR; j += 32) {
    const Rxn r = rx[j];
    const double q = exp(r.lnA + r.beta * lnT - r.EaR * invT) * c[r.r0] * c[r.r1];
    atomicAdd(&wd[r.r0], -q);  atomicAdd(&wd[r.r1], -q);
    atomicAdd(&wd[r.p0],  q);  atomicAdd(&wd[r.p1],  q);
  }
  __syncwarp();
  for (int k = lane; k < NS; k += 32) wdot[cell * NS + k] = wd[k];
}
```

- `sm[8][2 * NS]`: each warp gets a private slice for its cell's concentrations and production rates. The cell's state now lives in shared memory, not in one thread's registers.
- `cell = blockIdx.x * 8 + w`: warp `w` of the block owns one cell. The early `return` is safe because all 32 lanes of a warp share `cell`, so no lane is left waiting at a later `__syncwarp()`.
- `C[cell * NS + k]` with `k = lane`: adjacent lanes read adjacent species of the same cell, so the load is coalesced in cell-major layout, the opposite of what a one-thread-per-cell kernel wants.
- `__syncwarp()`: every lane must see every concentration before any reaction reads one.
- `lnT`, `invT`: computed redundantly by all 32 lanes. This costs one `log` per lane but no communication; a shuffle broadcast would cost about as much.
- `for (int j = lane; j < NR; j += 32)`: lane $l$ takes reactions $l, l+32, l+64, \dots$. The loop runs $\lceil N_R/32 \rceil$ times; in the last round some lanes idle.
- `const Rxn r = rx[j]`: the reaction's parameters come from global memory through the cache. They cannot be folded into the instruction stream as in generated one-thread code, because each lane needs a different reaction's constants (see [[#Why Generated Constants and Lane-Parallel Reactions Clash|below]]).
- `atomicAdd(&wd[...], ±q)`: the scatter. Double-precision `atomicAdd` needs compute capability 6.0 or later ([[CUDA Memory Model and Atomics]]). Two lanes updating the same species in the same round serialize, and the order of additions differs from run to run, so results are not bitwise reproducible ([[Deterministic and Batch-Invariant Kernels]]).
- The final loop writes the cell's production rates, again one species per lane.

A real kernel adds reverse rates (reading $e_k$ from a second shared array filled in a species phase), third-body sums, falloff reactions and variable reactant counts; the structure stays the same.

### Scatter, Gather or Matrix

| Strategy | Work per cell | Synchronization | Deterministic | Weak spot |
|---|---|---|---|---|
| Scatter (shared `atomicAdd`) | $\approx s \cdot N_R$ atomic adds | One barrier after the reaction loop | No | Hub species (H, O, OH, HO₂ in hydrocarbon mechanisms) collide within a round |
| Gather (species owns a reaction list) | $\approx s \cdot N_R$ reads and adds, plus $N_R$ stores of $q_j$ | Barrier between storing $q$ and summing | Yes, fixed order | Hub species have long lists, so a few lanes do most of the work |
| Gather with split hubs | Same, with long lists split across lanes and combined by shuffles | Extra shuffle step | Yes, if the split is fixed | More generated code |
| Matrix ($\nu q$, GEMV per cell or GEMM across cells) | $N_S \cdot N_R$ multiply-adds, mostly zeros | Kernel boundaries or none | Yes | Dense work on a sparse matrix; library overhead on small batches |

Worked comparison for GRI-Mech 3.0, assuming $s = 4$ species per reaction (this note's assumption, not a count of the real mechanism): scatter or gather performs about $4 \times 325 = 1{,}300$ additions per cell, while a dense $\nu q$ performs $53 \times 325 = 17{,}225$, about 13× more. *Reading it: the matrix form only wins if its arithmetic runs much faster than the irregular forms, which is the bet the Barwey & Raman formulation makes across many cells, and which Carreon et al. found did not hold on "small grids" ([Carreon et al.](https://arxiv.org/html/2510.23993v2)).*

Making scatter deterministic without giving up its simplicity: assign reactions to rounds so that no two reactions in one round share a species. Then each round's updates go to distinct addresses and can be plain stores in a fixed order. The catch is that the number of rounds is at least the number of reactions of the busiest species, which for a hub radical can be far more than $\lceil N_R/32 \rceil$ (this note's reasoning; no published chemistry code using this was found). [[Deterministic Scatter-Adds by Conflict-Free Scheduling]] works through the round bounds and splitting hub species into private copies. mallard instead uses reductions in a fixed order for each lane count ([mallard PR 119](https://github.com/MatthewBonanni/mallard/pull/119)).

### Worked Example - Lane Utilization by Mechanism

With $N_R$ reactions over a warp of $W$ lanes, the reaction loop runs $\lceil N_R / W \rceil$ rounds, and the fraction of lane-slots doing useful work is

$$
U = \frac{N_R}{W \lceil N_R / W \rceil}
$$

*In words: utilization is the reactions divided by the lane-slots the rounds occupy; only the last round has idle lanes, so utilization approaches 100% as the mechanism grows.*

| Mechanism (species / reactions) | Rounds, 32 lanes | $U$, 32 lanes | Rounds, 64 lanes (AMD wavefront) | $U$, 64 lanes |
|---|---|---|---|---|
| H₂ (9 / 21) | 1 | 65.6% | 1 | 32.8% |
| GRI-Mech 3.0 (53 / 325) | 11 | 92.3% | 6 | 84.6% |
| Ethanol (129 / 1,231) | 39 | 98.6% | 20 | 96.2% |

Mechanism sizes from [KinetiX](https://arxiv.org/html/2411.02640v2); arithmetic is this note's. *Reading it: the reaction loop itself wastes little for any real mechanism. Lane utilization is not why small mechanisms should stay one thread per cell; the barriers, shared-memory traffic and redundant scalar work are, because for 21 reactions they are not amortized over enough rounds. On AMD's 64-wide wavefronts ([[ROCm and HIP]]) the same mechanism has half as many rounds to amortize them.* Sorting reactions by type, as KinetiX already does for one-thread code, keeps each round's lanes on the same branch (plain Arrhenius, falloff, pressure-log), so lanes in a round do not diverge ([[Warp Divergence and Warp-Level Primitives]]).

### Worked Example - How Many Cells Fill an H100

An H100 SXM has 132 SMs, each with 65,536 registers and room for 2,048 threads, so the whole GPU holds $132 \times 2{,}048 = 270{,}336$ threads ([[Register Pressure and Spilling]], [[Occupancy and Latency Hiding]]). Registers are allocated per warp in multiples of 8 per thread. Resident cells (this note's arithmetic):

| Mapping | Registers per thread | Warps per SM (register limit) | Cells per SM | Cells to fill 132 SMs |
|---|---|---|---|---|
| Thread per cell, small mechanism | 32 | 64 | 2,048 | 270,336 |
| Thread per cell, GRI-Mech or larger (spilling) | 255 → 256 | $65{,}536 / (256 \cdot 32) = 8$ | 256 | 33,792 |
| Warp per cell, light lanes | 32 | 64 | 64 | 8,448 |
| Warp per cell, heavier lanes | 64 | 32 | 32 | 4,224 |

*Reading it: a spilling one-thread kernel needs about 34,000 cells just to put one wave on the GPU, and runs at one-eighth occupancy even then. A warp-per-cell kernel fills the GPU with 4,000 to 8,000 cells at much higher occupancy, which is exactly the regime of AMR patches and integrator tails. With hundreds of thousands of small-mechanism cells, one thread per cell keeps 32 times as many cells in flight.* This matches Stone & Davis's crossover, where block-per-ODE won below about 1,000 ODEs on 2013 hardware ([Niemeyer & Sung review](https://arxiv.org/pdf/1309.3018)).

### Worked Example - Shared Memory per Cell

The kernel above keeps concentrations and production rates in shared memory; a full kernel adds the Gibbs terms $e_k$, so about $3 N_S$ doubles per cell. A gather reduction also stores every $q_j$, another $N_R$ doubles.

| Mechanism | $3 N_S \times 8$ B | Plus $q_j$ for gather | Cells per SM from 228 KB |
|---|---|---|---|
| GRI-Mech 3.0 (53 / 325) | 1,272 B | +2,600 B = 3,872 B | Not the limit (registers cap it first) |
| Ethanol (129 / 1,231) | 3,096 B | +9,848 B = 12,944 B | At most 18 with gather |
| n-hexane (1,268 species) | 30,432 B | (reaction count not given) | At most 7 even with scatter |

Sizes from [KinetiX](https://arxiv.org/html/2411.02640v2) and [mallard PR 119](https://github.com/MatthewBonanni/mallard/pull/119); 228 KB per SM from [[Shared Memory and Bank Conflicts]]; arithmetic is this note's. *Reading it: for mechanisms up to a few hundred species, one warp per cell fits comfortably; with gather on a large mechanism, shared memory and not registers becomes the occupancy limit; for thousand-species mechanisms a single warp's slice already crowds the SM, which pushes toward a block per cell or a cluster per cell ([[Block-per-Cell Implicit Integrators on GPUs]], [[Thread Block Clusters and Distributed Shared Memory]]).*

### Why Generated Constants and Lane-Parallel Reactions Clash

One-thread generated code gets much of its speed from folding each reaction's $\ln A$, $\beta$ and $E_a/R$ into the instruction stream and expanding integer powers ([[Chemical Kinetics Code Generation for GPUs]]). That works because every thread runs the same reaction at the same instruction. When lane $l$ runs reaction $l + 32r$, the 32 lanes need 32 different sets of constants at the same instruction. The options:

- **Parameter table in `__constant__` memory.** Wrong: "Accesses to different addresses by threads within a warp are serialized", so 32 distinct reactions cost up to 32 sequential reads ([[Constant Memory and the Constant Caches]]).
- **Parameter table in global memory** (struct of arrays, read through L1 or the read-only path). Adjacent lanes read adjacent reactions, so loads coalesce ([[Read-Only Data Cache and Load Cache Hints]]). This is what the kernel above does, and it gives up constant folding.
- **Generated per-lane code** (a `switch` on lane and round). Every lane takes a different case, so the warp executes all 32 cases one after another: full divergence.
- **Generated per-round code with uniform structure.** If reactions are grouped so that a round's 32 reactions share a form (same type, same reactant count, integer β or not), the generator can emit one code path per round and load only the numeric constants from a table. This keeps the structural specialization and drops only the literal constants (this note's design sketch).

pyJac-v2 sidestepped the question by generating loops over data arrays rather than unrolled code, partly because static unrolling caused "large files, long compile times, and compiler failures" ([[Chemical Kinetics Code Generation for GPUs]], citing [pyJac-v2](https://www.arxiv.org/pdf/1809.01029)).

### Choosing a Mapping

| Situation | Better mapping | Why |
|---|---|---|
| Small mechanism (under about 20 species), many cells | Thread per cell | State fits in registers; no barriers; mallard switches to warps only "from 16 species" |
| Mid-size mechanism (50 to 150 species), many cells | Depends; measure both | One-thread code spills (GRI-Mech 404 B, ethanol 2,288 B) but keeps 8× more cells in flight than a warp per cell |
| Any mechanism, few cells (AMR patches, integrator tails, reactor studies) | Warp or block per cell | Fills the GPU with about 4,000 to 8,000 cells instead of tens of thousands |
| Large mechanism (several hundred species and up) | Warp, block or cluster per cell | Shared-memory slice per cell; the linear solve also needs a team |
| CPU host in the same portable code | Thread per cell | mallard's 32-lane team per cell made a hydrogen case "3.4x slower" on CPUs |
| Bitwise reproducibility required | Thread per cell, or a team with fixed-order gather | Atomics reorder sums run to run |

Sources: [mallard PR 119](https://github.com/MatthewBonanni/mallard/pull/119), [KinetiX](https://arxiv.org/html/2411.02640v2), [Niemeyer & Sung review](https://arxiv.org/pdf/1309.3018); the 50-to-150 row is this note's judgment from the occupancy arithmetic above.

The rate function is rarely the whole kernel. In an implicit integrator the Newton solve usually dominates, and a team that already holds the cell for the linear algebra might as well evaluate the rates too ([[Block-per-Cell Implicit Integrators on GPUs]], [[Kokkos Hierarchical Parallelism for Batched Solvers]]).

## ***Where It Is Now***
---
*As of December 2026, every published chemistry code generator still emits one-thread-per-cell code, and the biggest 2025 combustion solver moved back to it. Warp- and team-per-cell rate evaluation lives in Kokkos solvers (TChem, TChem-atm, mallard), where the team is chosen per mechanism and per machine.*

- **Generators: still shallow.** KinetiX, CEPTR, ChemGen, KROME-X and pyJac generate one-cell-per-thread code; KinetiX's register-aware ordering is the current answer to spilling inside one thread ([[Chemical Kinetics Code Generation for GPUs]], [[Register-Aware Scheduling of Generated Straight-Line Code]]).
- **Carreon et al., Oct 2025 (Michigan, H100s).** Replaced the matrix approach (cells and species in parallel, cuBLAS) with one fused thread-per-cell kernel across all AMR grids and a bulk-then-sparse integration that switches when fewer than $10^4$ cells remain active. They report "up to a 6x speedup for the chemistry routine", credited to that scheme and to kernel fusion; the paper notes that the new design gives up parallelism across species and may add warp divergence ([Carreon et al.](https://arxiv.org/html/2510.23993v2)).
- **mallard, Oct 2026 (A100, Kokkos).** One source for thread or team per cell; automatic warp per cell on GPUs from 16 species; cells sorted by last measured cost so that lanes of a warp get cells of similar cost (5 to 7% gain). Team and thread results "agree to 1e-6 ... not bitwise". Throughput at $\Delta t = 10^{-8}$ s, before vs after this change set ([mallard PR 119](https://github.com/MatthewBonanni/mallard/pull/119)):

| Mechanism | Before (thread per cell, dense LU) | After (default: warp per cell, sparse LU, cost order) |
|---|---|---|
| H₂/O₂ (10 species) | 6.75 M cells/s | 6.53 M cells/s |
| GRI-Mech 3.0 (53) | 121 k cells/s | 525 k cells/s |
| n-dodecane (100) | 11.7 k cells/s | 308 k cells/s |
| n-hexane (1,268) | 3.9 cells/s | 5.13 k cells/s |

*Reading it: the small mechanism did not gain, and the gains grow with mechanism size, which is the pattern this note predicts. The "after" column changes three things at once (team mapping, sparse LU and cost ordering), and the whole step includes the integrator, so these numbers do not isolate the rate kernel. mallard is a single-developer open-source project; treat them as a practitioner's report.*

- **TChem-atm v2.0.0 (2026).** Runs the right-hand side as a Kokkos team routine with nested loops over reaction types, rates of progress and production rates; architecture-aware team and vector sizes gave up to 2× on an H100 over the Kokkos default ([TChem-atm](https://gmd.copernicus.org/articles/19/1281/2026/), [[Kokkos Hierarchical Parallelism for Batched Solvers]]).
- **Atmospheric codes.** BSC's CAMP keeps one thread per reaction with `atomicAdd` for its derivative, but CPU-GPU transfers dominate ([Guzman et al.](https://arxiv.org/html/2501.00011v1)); its linear solver uses one block per cell with "the number of threads per block" equal to the number of species, 35× over one CPU core ([Guzman et al., thread blocks](https://arxiv.org/html/2405.17363v1)).
- **No head-to-head study.** This run found no paper that measures the rate kernel alone, one thread per cell against one warp per cell, on the same mechanism and GPU across mechanism sizes. pyJac-v2's conclusion that "Deep vectorization deserves further study with other platforms (e.g., CUDA)" still stands ([pyJac-v2](https://www.arxiv.org/pdf/1809.01029)).

## ***Trade-offs & Open Problems***
---
*Warp per cell trades per-cell state and inter-cell divergence for barriers, atomics and lost constant folding. The open questions are where the crossover sits on current GPUs, how to generate warp-level code without giving up specialization, and how to make the reduction deterministic cheaply.*

- **Registers vs residency.** A warp per cell removes spills but holds 32 lanes per cell, so far fewer cells are in flight. With many cells and a mid-size mechanism, a spilling one-thread kernel with good L1 hit rates can still win; the crossover has not been published for Hopper or Blackwell.
- **Atomics vs determinism.** Shared FP64 atomics are the simplest reduction and change the result's last bits from run to run. A fixed-order gather is deterministic but uneven, and hub species make the longest list the critical path ([[Deterministic Control Flow from Floating-Point Reductions]], [[Segmented Reductions and Sorts on GPUs]]).
- **Specialization vs lane parallelism.** One-thread generated code folds every constant; lane-parallel code needs per-lane constants. Generating per-round code over uniform reaction groups is a plausible middle ground, untested in any published generator found by this run.
- **Divergence moves, it does not vanish.** Between cells it disappears (one warp, one cell); within a round it appears when lanes hold different reaction types. Sorting reactions by type removes most of it; falloff and pressure-log reactions remain expensive outliers.
- **The rate kernel is not the integrator.** Warp-level rates pay most when the same team also does the Newton solve ([[Block-per-Cell Implicit Integrators on GPUs]]); a warp-level rate kernel called from a thread-per-cell integrator would need a layout change at every call.
- **Few cells vs many.** Problems shift regime within one run: a full grid of reacting cells early, a thin tail of stiff cells later ([Carreon et al.](https://arxiv.org/html/2510.23993v2)). Switching mapping mid-run (thread per cell for the bulk, warp per cell for the tail) is an open design question ([[Masked and Early-Exit Batched Solvers]], [[Persistent Work-Queue Kernels for Uneven Independent Problems]]).
- **Wider SIMD.** AMD's 64-lane wavefronts halve the rounds and double the idle tail for small mechanisms; CPU SIMD widths of 2 to 8 doubles make deep vectorization a different trade again ([Stone, Alferman & Niemeyer](https://arxiv.org/pdf/1608.05794)).

## ***Resources***
---
*The pyJac-v2 paper and the Niemeyer & Sung review define the vocabulary; KinetiX supplies the register numbers; mallard and Carreon et al. are the 2025–26 field reports.*

- [Curtis, Niemeyer & Sung, Using SIMD and SIMT vectorization to evaluate sparse chemical kinetic Jacobian matrices and thermochemical source terms (pyJac-v2)](https://www.arxiv.org/pdf/1809.01029): shallow vs deep definitions, data orderings, FP64-atomic requirement for deep code.
- [Stone, Alferman & Niemeyer, Accelerating finite-rate chemical kinetics with coprocessors](https://arxiv.org/pdf/1608.05794): SIMD vs SIMT on CPU, Xeon Phi and K20m; warp-maximum cost of divergence.
- [Niemeyer & Sung, Recent progress and challenges in exploiting graphics processors in computational fluid dynamics](https://arxiv.org/pdf/1309.3018): review with Stone & Davis, Shi et al. and Spafford et al. results.
- [Curtis, Niemeyer & Sung, An investigation of GPU-based stiff chemical kinetics integration methods](https://ar5iv.labs.arxiv.org/html/1607.03884): per-thread vs per-block reasoning.
- [Danciu & Frouzakis, KinetiX](https://arxiv.org/html/2411.02640v2): live-variable and spill counts for one-thread rate kernels.
- [Carreon et al., A GPU-based compressible combustion solver for disparate space and time scales](https://arxiv.org/html/2510.23993v2): moving from a matrix approach to fused thread-per-cell chemistry.
- [Barwey & Raman, A neural network-inspired matrix formulation of chemical kinetics for acceleration on GPUs](https://mdpi.com/1996-1073/14/9/2710/html): kinetics as matrix products over cells.
- [mallard PR 119, Chemistry milestone 10: GPU performance](https://github.com/MatthewBonanni/mallard/pull/119): team per cell with automatic warp mapping, cost ordering and benchmarks (Oct 2026).
- [Guzman et al., Adapting atmospheric chemistry components for efficient GPU accelerators](https://arxiv.org/html/2501.00011v1): thread per reaction with `atomicAdd` in CAMP.
- [Guzman et al., Optimized thread-block arrangement for atmospheric chemistry](https://arxiv.org/html/2405.17363v1): block per cell with a thread per species.
- [Adhikari, Sayre & Chandy, Batched PSR calculations on GPGPUs](https://arxiv.org/pdf/2005.11468): reaction-parallel rate-constant kernels.
- [TChem-atm v2.0.0](https://gmd.copernicus.org/articles/19/1281/2026/) and [TChem slides](https://www.osti.gov/servlets/purl/1881665/): Kokkos team routines for chemistry.

## ***Related Notes***
---
*The kinetics and integrator notes are where this kernel sits; the warp, reduction, atomics and register notes explain its costs.*

- [[Chemical Kinetics Code Generation for GPUs]] — The one-thread generated code this note splits across a warp.
- [[Register-Aware Scheduling of Generated Straight-Line Code]] — Keeping one-thread code in registers, the alternative to splitting.
- [[Batched Stiff Chemistry Integration on GPUs]] — The integrators that call the rate function.
- [[Block-per-Cell Implicit Integrators on GPUs]] — Warp, block and cluster per cell for the Newton solve.
- [[Kokkos Hierarchical Parallelism for Batched Solvers]] — Teams, team threads and vector lanes on CUDA and HIP.
- [[Segmented Reductions and Sorts on GPUs]] — Summing reaction contributions by species.
- [[GPU Histogram and Scatter-Add Kernels]] — Planned: atomics vs privatized sums for scatter-adds.
- [[Warp Divergence and Warp-Level Primitives]] — `__syncwarp`, shuffles and divergence within a round.
- [[Cooperative Groups]] — Tile barriers for teams larger or smaller than a warp.
- [[CUDA Memory Model and Atomics]] — FP64 `atomicAdd` and its ordering.
- [[Deterministic and Batch-Invariant Kernels]] — Fixed-order reductions instead of atomics.
- [[Deterministic Control Flow from Floating-Point Reductions]] — When reordered sums change step decisions.
- [[Register Pressure and Spilling]] — Why large mechanisms spill in one thread.
- [[Occupancy and Latency Hiding]] — Registers per thread versus resident cells.
- [[Shared Memory and Bank Conflicts]] — The per-cell slice and atomic collisions.
- [[Memory Coalescing]] — Cell-major vs species-major layouts.
- [[Constant Memory and the Constant Caches]] — Why per-lane reaction constants do not belong there.
- [[Read-Only Data Cache and Load Cache Hints]] — Where per-lane parameter tables go instead.
- [[Tiled Matrix Multiplication (GEMM)]] — The matrix formulation of $\nu q$.
- [[Thread Block Clusters and Distributed Shared Memory]] — When one cell outgrows an SM's shared memory.
- [[Masked and Early-Exit Batched Solvers]] — Handling the thin tail of active cells.
- [[Persistent Work-Queue Kernels for Uneven Independent Problems]] — Scheduling cells of uneven cost.
- [[ROCm and HIP]] — 64-lane wavefronts.
- [[Performance Portability Layers - Kokkos, RAJA and C++ stdpar]] — One source for thread and team mappings.
- [[Deterministic Scatter-Adds by Conflict-Free Scheduling]] — Conflict-free rounds for the reaction-to-species sum, with hub splitting and round bounds.
