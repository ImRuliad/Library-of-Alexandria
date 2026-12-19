---
tags:
  - gpu-programming
  - kernels-optimization
  - load-balancing
  - persistent-kernels
  - work-queue
  - batched-solvers
  - irregular-workloads
status: complete
sources:
  - https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html
  - https://research.nvidia.com/sites/default/files/pubs/2009-08_Understanding-the-Efficiency/aila2009hpg_paper.pdf
  - https://dcgi.fel.cvut.cz/~havran/ARTICLES/eg2010_pt.pdf
  - https://klasses.cs.uchicago.edu/archive/2016/winter/32001-1/papers/AStudyofPersistentThreadsStyleGPUProgrammingforGPGPUWorkloads.pdf
  - https://research.nvidia.com/publication/2013-07_megakernels-considered-harmful-wavefront-path-tracing-gpus
  - https://arxiv.org/pdf/1611.02274
  - https://ar5iv.labs.arxiv.org/html/1607.03884
  - https://www.osti.gov/servlets/purl/1468222
  - https://arxiv.org/abs/2403.06478
  - https://arxiv.org/html/2405.01713v1
  - https://arxiv.org/html/2510.23993v2
  - https://arxiv.org/pdf/2610.28917
  - https://arxiv.org/pdf/2612.09389
  - https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/cluster-launch-control.html
  - https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes
  - https://www.wikipedia.org/wiki/LPT_algorithm
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Three Ways to Map a Problem to the Hardware|Three Ways to Map a Problem to the Hardware]]
    - [[#What the Block Scheduler Already Does|What the Block Scheduler Already Does]]
    - [[#Two Efficiencies - Lanes and Tails|Two Efficiencies - Lanes and Tails]]
    - [[#A Toy Workload|A Toy Workload]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Block per Problem - The Atomic Problem Counter|Block per Problem - The Atomic Problem Counter]]
    - [[#Thread per Problem - Refilling Lanes|Thread per Problem - Refilling Lanes]]
    - [[#Longest First by a Cost Proxy|Longest First by a Cost Proxy]]
    - [[#Relaunch on Unfinished - Bulk-Sparse, Event-Based and Wavefront|Relaunch on Unfinished - Bulk-Sparse, Event-Based and Wavefront]]
    - [[#Hardware Alternative - Cluster Launch Control|Hardware Alternative - Cluster Launch Control]]
    - [[#Choosing a Scheme|Choosing a Scheme]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Many GPU jobs are a big pile of small, independent problems whose cost is unknown until they finish: chemistry cells, ray paths, particle histories, sequence alignments, ODE instances. Getting good speed is about three losses, and each has its own fix.*

- **Loss 1, idle lanes.** With one problem per thread, a warp runs until its slowest lane finishes. In our toy workload (heavy-tailed step counts, random placement) only **18.4%** of lane-steps do useful work.
- **Loss 2, the tail.** With one problem per block, the kernel ends when the last heavy problem ends. Launch order wastes **18.5%** of the machine in our example; longest-first ordering, even by a noisy guess of cost, cuts that to **0.4%**.
- **Loss 3, setup.** Loading tables, factor patterns or a mechanism into shared memory once per resident block instead of once per problem is often the quiet win of a persistent kernel.
- **The fixes.** A persistent grid pulling problem indices from an atomic counter ([[Persistent Kernels and Stream-K]], [[Work Stealing and Dynamic Load Balancing]]); lanes that take a new problem when theirs finishes (path regeneration); sorting the queue longest first by a cost proxy; or relaunching only the unfinished problems after compacting them (bulk-sparse, event-based, wavefront).
- **The surprise.** A good cost proxy is nearly perfect for trimming the block-level tail (99.6% of ideal) but poor for grouping similar problems into warps (42% lane efficiency vs 98% with true costs). Lane-level waste needs refill or compaction, not just sorting.
- **The caution.** The hardware block scheduler already hands out blocks as SMs free up. Gupta, Stuart and Owens found it beats a software queue when there are many light items; persistence pays when items are heavy, setup is shared, or you need control of order ([Gupta et al., 2012](https://klasses.cs.uchicago.edu/archive/2016/winter/32001-1/papers/AStudyofPersistentThreadsStyleGPUProgrammingforGPGPUWorkloads.pdf)).

## ***The Problem***
---
*Independent problems look like the easiest kind of parallelism: no communication, no ordering. The catch is that their costs vary by orders of magnitude and are unknown before you start, and SIMT hardware pays for the slowest member of every group.*

Typical sources of "many independent problems with uneven cost":

| Domain | One problem | What makes cost vary | Note |
|---|---|---|---|
| Reacting flow, astrochemistry | One cell's chemistry ODE | Stiffness: ignition fronts need hundreds of steps, burnt or cold cells a few | [[Batched Stiff Chemistry Integration on GPUs]], [[Block-per-Cell Implicit Integrators on GPUs]] |
| ODE ensembles, parameter sweeps | One trajectory | Adaptive step control accepts and rejects differently | [[Batched Adaptive ODE Solvers on GPUs]] |
| Path tracing | One light path | Russian roulette ends paths at random depths | [[Megakernels]] |
| Monte Carlo transport | One particle history | Number of collisions | (no vault note yet) |
| Genomics | One read alignment | Read length and band width | (no vault note yet) |
| Batched iterative solvers | One small system | Iteration count to converge | [[Krylov Solvers on GPUs]] |

On a CPU with tens of cores, a dynamic loop (`schedule(dynamic)`) handles this almost for free. On a GPU three things go wrong at once:

1. **Lockstep groups pay for their slowest member.** 32 lanes of a warp, or all cells in a lockstep batch, advance until the last one finishes ([[Warp Divergence and Warp-Level Primitives]]). SUNDIALS' authors put it plainly for batched chemistry: "the overall effort to advance a block of cells is determined by the most difficult ones in the set" ([Balos et al., 2024](https://arxiv.org/html/2405.01713v1)).
2. **The end of the kernel is ragged.** Hundreds of SMs finish at different times, and the kernel lasts as long as the slowest one. With heavy-tailed costs, the single most expensive problem can be longer than everyone else's average share ([[Persistent Kernels and Stream-K]] covers the uniform-tile version of this tail effect).
3. **Per-problem setup repeats.** A block that loads a reaction mechanism or a sparse factorization pattern into shared memory, solves one cell and exits pays that load again in the next block.

## ***Foundations***
---
*Before choosing a scheduler, decide what unit of hardware owns one problem, know what the hardware scheduler already does for you, and measure the two separate losses: idle lanes inside warps and idle SMs at the end.*

### Three Ways to Map a Problem to the Hardware

| Mapping | Good when | Main loss | Fix |
|---|---|---|---|
| Thread per problem | Small state that fits in registers (explicit RK, small dense Jacobians), very many problems | Lanes wait for the slowest lane; unrelated lanes break coalescing | Group similar problems into warps, refill lanes, compact |
| Warp per problem | Medium problems, warp shuffles for reductions | Warp-level tail; lanes idle inside small problems | Subwarps that rejoin (AGAThA), packing several problems per warp |
| Block per problem | Large implicit solves with shared-memory LU ([[Block-per-Cell Implicit Integrators on GPUs]], [[Level-Scheduled Sparse LU Inside One Thread Block]]) | Block-level tail; setup per block | Persistent blocks, longest-first order |

Curtis, Niemeyer and Sung summarize the trade-off for chemistry: per-thread gives more concurrency, while "the impact of thread divergence on integrators is typically less severe when following a per-block strategy" ([Curtis et al., Combustion and Flame](https://ar5iv.labs.arxiv.org/html/1607.03884)).

### What the Block Scheduler Already Does

When you launch one block per problem, the GPU's block scheduler hands a new block to an SM whenever a slot frees up. That is already dynamic **list scheduling** (whoever is free takes the next item), so a non-persistent launch is not "static" at the block level. What you do not control:

- **The order.** CUDA's guide says thread blocks "may be executed in any order" and "There are no guarantees about the order in which thread blocks from a grid are assigned to SMs" ([CUDA Programming Guide 13.5](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)). In practice blocks start roughly in index order, but you cannot rely on it, so "launch the hard cells first" is not guaranteed by putting them at low `blockIdx`.
- **Setup reuse.** Every block starts cold.
- **Lane-level waste.** The block scheduler only sees whole blocks.

So a persistent queue wins for specific reasons, not by default. Gupta, Stuart and Owens measured this directly: persistent threads did well "on small, irregular work" and when there were few initial inputs, but "as the number of inputs grows, PT only does well when the kernel executes a lot of work per item", and they concluded PT is "not necessarily an out-right winner" ([Gupta et al., InPar 2012](https://klasses.cs.uchicago.edu/archive/2016/winter/32001-1/papers/AStudyofPersistentThreadsStyleGPUProgrammingforGPGPUWorkloads.pdf)). Older hardware was different: on the GTX 285, Aila and Laine found the work distributor, "optimized for homogeneous units of work", let long-running warps hold distribution slots and starve the cores ([Aila and Laine, HPG 2009](https://research.nvidia.com/sites/default/files/pubs/2009-08_Understanding-the-Efficiency/aila2009hpg_paper.pdf)).

### Two Efficiencies - Lanes and Tails

**Lane efficiency** (thread per problem). With $c_i$ the steps problem $i$ needs and warps $w$ of 32 lanes,

$$E_{\text{lane}} = \frac{\sum_i c_i}{32 \sum_w \max_{i \in w} c_i}$$

In plain words: useful lane-steps divided by the lane-steps the warps actually occupy. When there are enough problems to keep every SM busy, kernel time is proportional to the denominator. Example: one warp with 31 cells needing 10 steps and one needing 300 occupies $32 \times 300 = 9{,}600$ lane-steps for $31 \times 10 + 300 = 610$ useful ones, $E_{\text{lane}} = 6.4\%$.

**Tail efficiency** (block per problem). With $P$ resident blocks, list scheduling gives a makespan $T$ with

$$T \le \frac{\sum_i c_i}{P} + \left(1 - \frac{1}{P}\right) c_{\max}$$

In plain words: you finish at most one "largest problem" later than a perfect split. This is Graham's list-scheduling bound ([LPT scheduling](https://www.wikipedia.org/wiki/LPT_algorithm)). It explains why heavy tails hurt: when $c_{\max}$ is a large fraction of the per-worker share $\sum c_i / P$, the bound allows a big tail, and sorting longest first (LPT) is what closes it. Balance efficiency $E = (\sum_i c_i / P) / T$ as in [[Work Stealing and Dynamic Load Balancing]].

### A Toy Workload

The numbers in this note come from a small simulation written for this note (our own, not from a paper), to make the trade-offs concrete:

- **Problems:** 32,768 cells; step counts drawn from a log-normal with median 20 and $\sigma = 1$ (mean 32.7, 99th percentile 201, maximum 1,161 steps). Placement is random, the worst case Niemeyer and Sung also chose for their Pleiades test, where "adjacent threads ... handled potentially extremely different initial condition values" ([Niemeyer and Sung, 2014](https://arxiv.org/pdf/1611.02274)).
- **Cost proxy:** true cost times log-normal noise ($\sigma = 0.5$), a stand-in for "last time step's step count". Its log-correlation with the true cost is 0.89, a good but imperfect predictor.
- **Block case:** 528 resident blocks (an H100's 132 SMs × 4 blocks per SM), one cell per block claim. Ideal makespan $1{,}070{,}069 / 528 = 2{,}026.6$ steps; Graham's bound $2{,}026.6 + 1{,}161 \times (527/528) \approx 3{,}185$ steps.

Real cells are spatially correlated (neighbors in a flame have similar stiffness), so input order is usually much better than random. Treat the numbers as a stress test, not a forecast.

## ***How We Got Here***
---
*The ideas came from ray tracing first, then reappeared in Monte Carlo transport, combustion and genomics. The same two moves keep returning: keep threads busy by refilling them, or keep warps full by regrouping the survivors.*

```mermaid
timeline
    title Uneven independent problems on GPUs
    2009 : Persistent threads with a global ray pool, Aila and Laine
    2010 : Path regeneration refills finished lanes, Novák et al.
    2012 : Persistent threads study, Gupta, Stuart, Owens
    2013 : Wavefront path tracing, Laine, Karras, Aila
    2014 : Thread-per-ODE chemistry, Niemeyer and Sung
    2018 : Event-based Monte Carlo in Shift
    2024 : AGAThA uneven bucketing : SUNDIALS cost-based batching
    2025 : Blackwell Cluster Launch Control : bulk-sparse chemistry, Carreon et al.
    2026 : KROME-X measures divergence cost : Andes phases vs stealing
```

| Year | Work | What it showed |
|---|---|---|
| 2009 | [Aila and Laine](https://research.nvidia.com/sites/default/files/pubs/2009-08_Understanding-the-Efficiency/aila2009hpg_paper.pdf) (NVIDIA, HPG) | Launch "only enough threads to fill the machine once"; warps fetch batches of 3×32 = 96 rays from a global pool with one atomic, keep them in a shared-memory local pool. 1.5 to 2.2× faster traversal on a GTX 285, "within 10–20% of the theoretical upper bound". |
| 2010 | [Novák, Havran, Dachsbacher](https://dcgi.fel.cvut.cz/~havran/ARTICLES/eg2010_pt.pdf) (Eurographics short paper) | Without refill, only 32 to 35% of lanes were busy in path tracing. Giving a finished lane a new path in place, then a "closing phase" to drain, gave 1.2 to 2.2×, "up to double performance". |
| 2012 | [Gupta, Stuart, Owens](https://klasses.cs.uchicago.edu/archive/2016/winter/32001-1/papers/AStudyofPersistentThreadsStyleGPUProgrammingforGPGPUWorkloads.pdf) (InPar) | Persistent threads help for few or heavy irregular items and lose to the hardware scheduler for many light ones; 2 to 2.5× for global synchronization. |
| 2013 | [Laine, Karras, Aila](https://research.nvidia.com/publication/2013-07_megakernels-considered-harmful-wavefront-path-tracing-gpus) (HPG) | The opposite move: split the work into small kernels with queues of live paths between them, so each launch runs only survivors ([[Megakernels]]). |
| 2014 | [Niemeyer and Sung](https://arxiv.org/pdf/1611.02274) | Thread-per-ODE chemistry; random neighbors are the "worst-case" for divergence, sequential (similar) neighbors much better. |
| 2016 | [Curtis, Niemeyer, Sung](https://ar5iv.labs.arxiv.org/html/1607.03884) | Divergence from differing internal step sizes explains Radau-IIA slowdowns on GRI-Mech 3.0: "If only a handful of threads in a warp require many more internal time-steps than the others, they will force the majority of threads to wait." |
| ~2018 | [Hamilton, Evans, Slattery](https://www.osti.gov/servlets/purl/1468222) (ORNL, Shift) | Event-based transport (particles grouped by event, one small kernel per event) ran about 1.9× faster than history-based (one thread per particle for its whole life) on K40 and P100. |
| 2024 | [AGAThA](https://arxiv.org/abs/2403.06478) (Park et al., PPoPP) | Long-read alignment: "uneven bucketing" spreads the longest reads one per warp, and finished subwarps rejoin active ones. About 2.2× from bucketing; plain sorting by length gave only about 1.06×. |
| 2024 | [Balos et al., SUNDIALS](https://arxiv.org/html/2405.01713v1) | PeleLMeX estimates each patch's chemistry cost from the previous step's integrator effort and balances on it: "a 10% to 15% reduction of the overall PeleLMeX compute time" on Frontier. |
| 2025 | [Carreon et al.](https://arxiv.org/html/2510.23993v2) | Bulk-sparse explicit chemistry on H100s: relaunch over all cells in short bursts, then only over the unfinished ones through an index map; part of a 6× chemistry speedup. |
| 2026 | [KROME-X](https://arxiv.org/pdf/2610.28917) (Lupi, Grassi, Bovino) | Thread-per-cell with independent step control. Heterogeneous cells cost 1.7 to 2.7× uniform ones on the GPU vs 1.03 to 1.8× on the CPU: "the excess is the price of divergence within a warp". No queue or sorting. |

## ***How It Works***
---
*Four building blocks cover almost every design: an atomic problem counter for persistent blocks, lane refill for thread-per-problem kernels, longest-first ordering by a proxy, and relaunch with compaction. Blackwell adds a hardware version of the counter.*

### Block per Problem - The Atomic Problem Counter

A persistent block solves one problem after another, keeping shared tables loaded:

```cuda
__global__ void solve_cells(const int* order, int n, int* next, Mechanism m, CellState* s) {
  __shared__ MechTables tab;                 // mechanism tables in shared memory
  load_tables(tab, m);                        // once per resident block (ends with __syncthreads)
  __shared__ int cell;
  while (true) {
    if (threadIdx.x == 0) {
      int k = atomicAdd(next, 1);             // claim the next slot of the work list
      cell = (k < n) ? order[k] : -1;         // order[] may be sorted longest first
    }
    __syncthreads();                          // every thread sees the claimed cell
    const int c = cell;
    if (c < 0) break;                         // list drained: the whole block leaves together
    integrate_cell(c, tab, s);                // block-cooperative implicit solve
    __syncthreads();                          // all threads done before `cell` is overwritten
  }
}
// Host: grid = numSMs * blocksPerSM (from cudaOccupancyMaxActiveBlocksPerMultiprocessor);
//       cudaMemsetAsync(next, 0, sizeof(int), stream) before every launch.
```

Line by line:

- **`load_tables`:** the setup that a one-block-per-cell launch would repeat for every cell. For a mechanism with hundreds of reactions this can be a real fraction of a cheap cell's time.
- **`atomicAdd(next, 1)`:** one thread claims one list slot; distinct return values mean every slot is taken once ([[CUDA Memory Model and Atomics]]). One atomic per *problem* is fine here because each problem is heavy; light problems want chunks, as in [[Work Stealing and Dynamic Load Balancing]].
- **`order[k]`:** indirection through a work list lets you choose the order (longest first) and skip inactive cells, without moving cell data.
- **First `__syncthreads`:** publishes `cell` from shared memory to the block.
- **`if (c < 0) break`:** every thread read the same value, so the exit is uniform and no thread is left at a barrier.
- **Second `__syncthreads`:** stops thread 0 from overwriting `cell` while others are still using it.
- **Grid size:** exactly as many blocks as fit at once. More blocks than fit is harmless here (they start later and find the list drained), because nothing waits on another block ([[Forward Progress and Inter-Block Synchronization]]).

Results per cell do not depend on which block solved it, so the output is bitwise reproducible even though the assignment changes from run to run, as long as the per-cell algorithm itself does not depend on the block (same team size, no cross-cell sums) ([[Deterministic and Batch-Invariant Kernels]]).

### Thread per Problem - Refilling Lanes

The lane-level version of the queue is path regeneration: when a lane's problem finishes, it takes a new one, so lanes stay busy until the list drains. Claiming with one atomic per warp keeps contention down:

```cuda
__global__ void refill_lanes(const int* order, int n, int* next, CellState* s) {
  const unsigned lane = threadIdx.x & 31;
  int  cell = -1;                                   // this lane's current problem
  bool more = true;                                 // false once this lane saw the list empty
  while (true) {
    bool need = (cell < 0) && more;
    unsigned mask = __ballot_sync(0xffffffff, need);          // which lanes want work
    if (mask) {
      int leader = __ffs(mask) - 1, base;
      if (lane == leader) base = atomicAdd(next, __popc(mask)); // one atomic for the warp
      base = __shfl_sync(0xffffffff, base, leader);
      if (need) {
        int k = base + __popc(mask & ((1u << lane) - 1));     // my rank among requesters
        if (k < n) cell = order[k]; else more = false;
      }
    }
    if (__all_sync(0xffffffff, cell < 0)) break;   // no lane has work and none can get any
    if (cell >= 0 && advance_one_step(cell, s))    // one integrator step; true at end time
      cell = -1;                                   // finished: ask for a new cell next round
  }
}
```

Line by line:

- **`__ballot_sync`:** every lane reports whether it needs a problem; the result is a 32-bit mask.
- **Leader's `atomicAdd(next, __popc(mask))`:** the lowest requesting lane reserves as many slots as there are requesters; this is a warp-aggregated atomic ([[Warp Divergence and Warp-Level Primitives]]).
- **`__popc(mask & ((1u << lane) - 1))`:** counts requesting lanes below this one, giving each requester its own slot.
- **`__all_sync(..., cell < 0)`:** the warp exits only when no lane holds a problem after the latest claim, which means the list is empty.
- **`advance_one_step`:** the loop body is one *step*, not a whole problem, so lanes regroup at step boundaries and a finished lane waits at most one step.

What it costs: each lane works on an unrelated cell, so reads that were coalesced in a structure-of-arrays layout become scattered ([[Memory Coalescing]]); the per-step loop has bookkeeping; and a warp still lives until its last lane's last problem finishes, so the heaviest problem still sets the end.

In the toy workload with 128 persistent warps, refill raises lane efficiency from 18.4% (input order, no refill) to **53.8%**, and to **83.8%** when the list is also sorted longest first by the proxy. Novák et al. saw the same effect on real paths: utilization rose from about a third and frame rates "up to double" ([Novák et al., 2010](https://dcgi.fel.cvut.cz/~havran/ARTICLES/eg2010_pt.pdf)).

### Longest First by a Cost Proxy

Longest processing time first (LPT) needs a cost estimate before the work starts. Useful proxies:

| Proxy | Where it comes from | Used by |
|---|---|---|
| Last time step's step count or Newton iterations | The same cell one outer step ago | PeleLMeX patch balancing ([Balos et al.](https://arxiv.org/html/2405.01713v1)); suggested for chemistry in [[Block-per-Cell Implicit Integrators on GPUs]] |
| Temperature or a stiffness indicator | Cell state | Skipping cells below an ignition temperature ([Carreon et al.](https://arxiv.org/html/2510.23993v2)) |
| Sequence or band length | Input sizes | AGAThA's uneven bucketing ([Park et al.](https://arxiv.org/abs/2403.06478)) |
| Rows, nonzeros, KV length | Input sizes | Attention and sparse tiles ([[Work Stealing and Dynamic Load Balancing]]) |

Sorting 32,768 keys is a single [[Sorting and Hashing on GPUs|radix sort]] pass that costs far less than one stiff cell; the sorted index list is the `order[]` array above.

The toy workload shows the proxy's value depends on the level:

| Level | Order | Result |
|---|---|---|
| Block per cell (528 blocks) | Launch order | Makespan 2,488 steps, $E$ = 81.5% |
| | Longest first, true cost | 2,028, $E$ = 99.9% |
| | Longest first, noisy proxy | 2,034, $E$ = 99.6% |
| Thread per cell (warps of 32, no refill) | Input order | $E_{\text{lane}}$ = 18.4% |
| | Sorted by true cost | 97.7% |
| | Sorted by noisy proxy | 42.2% |

```mermaid
xychart-beta
    title "Lane efficiency, thread per cell (toy workload)"
    x-axis ["Input order", "Proxy sort", "Refill", "Refill + proxy", "Compact K=20", "Compact K=5", "True sort"]
    y-axis "Useful lane-steps (%)" 0 --> 100
    bar [18.4, 42.2, 53.8, 83.8, 75.1, 92.2, 97.7]
```

Why the difference: trimming the tail only needs the few biggest problems to start early, and a rough guess finds them. Grouping problems into warps needs every lane's neighbor to have nearly the same cost, which a proxy with 0.5 log-noise cannot provide. AGAThA found the same thing on real data: sorting by length alone gave about 1.06×, while spreading long reads one per warp plus subwarp rejoining gave about 2.2×, and at low shares of long reads sorting was slower than the original order ([Park et al., PPoPP 2024](https://arxiv.org/abs/2403.06478)).

### Relaunch on Unfinished - Bulk-Sparse, Event-Based and Wavefront

The opposite of a persistent kernel: run every problem for a short burst, then relaunch only on the ones still running, packed densely. Finished lanes disappear between launches instead of idling.

```mermaid
flowchart LR
    A[All active cells] --> B["Launch: each thread runs its cell for at most K steps"]
    B --> C["Count or compact unfinished cells (atomic counter or scan)"]
    C --> D{Active count > threshold?}
    D -- yes --> B
    D -- no --> E["Final launch over the index map: run survivors to completion"]
    E --> F[Done]
```

Three published forms:

- **Bulk-sparse** ([Carreon et al., 2025](https://arxiv.org/html/2510.23993v2)). Active cells are counted with an atomic counter and the count is copied to the host. While the count is above a threshold $N^\ast$, one kernel over all cells of all grids advances each by at most $K_{\max} = 5$ steps; then the kernel is relaunched. Below $N^\ast$, "manually tuned to $10^4$", a sparse phase runs the survivors with $K_{\max} = 10^5$ through "an index map, which indicates to each GPU thread where to locate the data for the cell it will integrate". The index map avoids copying cells into a compact array and back, at the price of less coalesced access, which the authors judge the smaller cost.
- **Event-based** ([Hamilton et al., Shift](https://www.osti.gov/servlets/purl/1468222)). Particles are sorted into event types (move, collide, source) and each type gets a small kernel, so "much lower thread divergence"; about 1.9× over history-based on P100.
- **Wavefront** ([Laine, Karras, Aila, 2013](https://research.nvidia.com/publication/2013-07_megakernels-considered-harmful-wavefront-path-tracing-gpus)). Queues of live paths between specialized kernels; [[Megakernels]] tells that story.

The knob is the burst length $K$. Short bursts waste few lane-steps but need many launches; long bursts the reverse. In the toy workload, compacting after every launch:

| Burst length $K$ | Launches | $E_{\text{lane}}$ |
|---|---|---|
| 5 | 233 | 92.2% |
| 20 | 59 | 75.1% |
| 50 | 24 | 50.7% |
| No bursts (one launch) | 1 | 18.4% |

Bulk-sparse without compaction during the bulk phase (finished cells keep their place, as in Carreon et al.) reaches only 25 to 33% here, because random placement leaves many warps with one straggler. With spatially correlated cells, as in a real flame, uncompacted bursts do much better, which is consistent with Carreon et al. accepting that their single kernel "may introduce warp divergence".

**Worked example (when do extra launches pay?).** Suppose a relaunch plus its compaction scan costs 4 µs (our assumption; see [[Kernel Launch Internals and Launch Overhead]]) and the ideal integration time, with every lane busy, is $W$. Going from $K = 20$ to $K = 5$ adds $233 - 59 = 174$ launches, about $0.70$ ms, and changes run time from $W / 0.751$ to $W / 0.922$, a saving of $0.247\,W$. It pays when $0.247\,W > 0.70$ ms, so for $W$ above about 2.8 ms of chemistry per outer step.

The host round trip for the count can be removed: a CUDA graph WHILE conditional node lets a kernel set the loop condition on the device ([NVIDIA blog](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes); [[CUDA Graphs]], [[GPU-Resident Control Loops]]). Compaction itself is a scan ([[Parallel Reduction and Scan]]); [[Recursive and Adaptive Algorithms on GPUs]] uses the same pattern for frontiers.

### Hardware Alternative - Cluster Launch Control

On Blackwell (compute capability 10.0 and later), Cluster Launch Control lets a running block cancel a block that has not launched yet and take its index ([CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/cluster-launch-control.html)). For independent problems this gives the atomic problem counter without a counter: launch one block per problem, map `blockIdx.x` through the sorted `order[]` list, and let early finishers steal. Setup is paid once per resident block, there is nothing to reset before the launch, and a failed steal simply exits, which also lets higher-priority work in. The full mechanics and code are in [[Work Stealing and Dynamic Load Balancing]]. It does not help lane-level waste, and like the hardware scheduler it gives no guarantee about which pending block a steal returns.

### Choosing a Scheme

```mermaid
flowchart TD
    A[Many independent problems, uneven cost] --> B{Problem fits one thread?}
    B -- no --> C["Block or warp per problem: persistent blocks or CLC, list sorted longest first by a proxy"]
    B -- yes --> D{Lockstep waste large? measure E_lane}
    D -- "no (similar neighbors)" --> E["Plain launch; maybe order by proxy"]
    D -- yes --> F{Launch count affordable?}
    F -- yes --> G["Relaunch on unfinished with compaction or index map (bulk-sparse)"]
    F -- no --> H["Persistent warps with lane refill, list sorted by proxy"]
```

| Scheme | Fixes idle lanes | Fixes the tail | Reuses setup | Extra cost |
|---|---|---|---|---|
| Plain one-block-per-problem launch | No | Partly (hardware list scheduling) | No | None |
| Persistent blocks + counter | No | Yes, with LPT order | Yes | Counter reset; one atomic per claim |
| Persistent warps + lane refill | Yes | Partly | Partly | Scattered memory access; step bookkeeping |
| Relaunch + compaction | Yes | Partly | No | Launches, scans, possible host sync |
| CLC | No | Yes, with LPT mapping | Yes | Blackwell only |

## ***Where It Is Now***
---
*As of December 2026, the building blocks are well known but rarely combined in scientific codes: chemistry solvers still mostly pay the divergence cost, the published fixes are bursts with compaction and cost-based batching, and runtime research is weighing persistent stealing against phase-based launches.*

- **Chemistry libraries measure the cost but mostly do not schedule around it.** KROME-X (October 2026) integrates each cell in its own thread with independent step control and reports heterogeneous cells costing 1.7 to 2.7× uniform ones on the GPU; it has no queue, sorting or relaunch, and retries failed cells on the host ([KROME-X](https://arxiv.org/pdf/2610.28917)). Its authors also find a SUNDIALS/MAGMA lockstep batch 2.5× slower on 10⁴ differing cells because "every cell follows the steps of the stiffest one".
- **Bulk-sparse is the most recent published combustion scheme.** Carreon et al.'s burst-and-relaunch with an index map, plus fusing all grids into one kernel, gave a 6× chemistry speedup and 2 to 5× overall on H100s, with near-ideal weak scaling to 96 GPUs ([Carreon et al.](https://arxiv.org/html/2510.23993v2)).
- **Cost-based batching works at the patch level.** PeleLMeX balances ODE patches on predicted integrator effort (10 to 15% saved on Frontier), but the SUNDIALS authors note that shrinking patches for finer balance "eventually degrades the performance" and list batching similar cells as future work ([Balos et al.](https://arxiv.org/html/2405.01713v1)).
- **Hardware stealing is available but used mainly for GEMM-like tiles.** CLC is in the CUDA 13 guide and in CUTLASS, Triton Gluon and TLX ([[Work Stealing and Dynamic Load Balancing]]); we found no published batched-ODE or chemistry kernel using it as of this writing.
- **Runtimes are testing persistent vs phased execution.** Andes (Northeastern, December 2026) runs dynamic tasks in bulk-synchronous phases launched from a device-side controller instead of a persistent kernel, and notes that "a phase must wait for its slowest task"; in its task-tree test, persistent work stealing won up to 65,535 tasks and phases won on larger trees ([Andes](https://arxiv.org/pdf/2612.09389); [[GPU-Resident Task Schedulers]]).
- **Masked batched solvers are the library-level version.** Libraries that keep iterating only on unconverged systems are covered in [[Masked and Early-Exit Batched Solvers]].

## ***Trade-offs & Open Problems***
---
*Every fix moves cost somewhere else: into atomics, memory traffic, launches or prediction. The open questions are about predicting cost well enough, keeping memory access coalesced, and combining the fixes.*

| Choice | Gain | Cost |
|---|---|---|
| One atomic per problem vs chunks | Shortest tail | Contention when problems are light; chunks of size $m$ add up to $m \cdot c_{\max}$ of tail |
| Sorting by proxy | Near-ideal tail at block level | Sort per outer step; stale proxies; little help inside warps |
| Lane refill | Busy lanes | Scattered loads; warps live until the end |
| Compaction every burst | Dense warps | Launches and scans; host sync unless done in a graph |
| Index map instead of copying | No data movement | Uncoalesced access in the sparse phase |
| Persistent vs plain launch | Setup reuse, order control | Occupancy must be known; worse for many light items (Gupta et al.) |

- **Prediction quality.** The toy model shows block-level LPT tolerating large errors while warp grouping does not. How well last-step costs predict the next step's in real flames, and how fast that degrades near ignition, is rarely reported.
- **Coalescing vs balance.** Every scheme that mixes unrelated problems in a warp (refill, index maps) breaks the structure-of-arrays layout that made thread-per-cell fast. Carreon et al. judged the penalty smaller than the savings; a general rule does not exist.
- **Combining fixes.** Nobody we found combines proxy-sorted persistent blocks with lane-level compaction inside a block, which would handle both losses in one kernel.
- **Forward progress is not an issue here, but sharing is.** Independent problems need no waits between blocks, so a too-large persistent grid is safe. Under MPS or green contexts the right grid size changes, and a grid sized for a whole GPU leaves a longer tail on a partition ([[MIG and MPS - Sharing a GPU]], [[Green Contexts and SM Partitioning]]).
- **Portability.** Counters and compaction port to HIP unchanged, but AMD Instinct (CDNA) wavefronts of 64 lanes double the lockstep group, so lane-level waste grows ([[ROCm and HIP]]). CLC is NVIDIA-only.
- **Reproducibility.** Dynamic assignment keeps per-problem results bitwise identical only if the per-problem algorithm is fixed; a kernel that changes team size or tolerance with the batch makes results depend on scheduling ([[Batched Adaptive ODE Solvers on GPUs]], [[Deterministic Control Flow from Floating-Point Reductions]]).

## ***Resources***
---
*Primary sources first, then the related vault notes that carry the general machinery.*

- [Understanding the Efficiency of Ray Traversal on GPUs](https://research.nvidia.com/sites/default/files/pubs/2009-08_Understanding-the-Efficiency/aila2009hpg_paper.pdf): Aila and Laine, NVIDIA, HPG 2009. Origin of persistent threads with a global work pool.
- [Path Regeneration for Interactive Path Tracing](https://dcgi.fel.cvut.cz/~havran/ARTICLES/eg2010_pt.pdf): Novák, Havran, Dachsbacher, Eurographics 2010 short paper. Lane refill.
- [A Study of Persistent Threads Style GPU Programming for GPGPU Workloads](https://klasses.cs.uchicago.edu/archive/2016/winter/32001-1/papers/AStudyofPersistentThreadsStyleGPUProgrammingforGPGPUWorkloads.pdf): Gupta, Stuart, Owens, InPar 2012.
- [Megakernels Considered Harmful: Wavefront Path Tracing on GPUs](https://research.nvidia.com/publication/2013-07_megakernels-considered-harmful-wavefront-path-tracing-gpus): Laine, Karras, Aila, HPG 2013.
- [GPU-Based Parallel Integration of Large Numbers of Independent ODE Systems](https://arxiv.org/pdf/1611.02274): Niemeyer and Sung, 2014.
- [An investigation of GPU-based stiff chemical kinetics integration methods](https://ar5iv.labs.arxiv.org/html/1607.03884): Curtis, Niemeyer, Sung, Combustion and Flame.
- [Continuous-Energy Monte Carlo on GPUs in Shift](https://www.osti.gov/servlets/purl/1468222): Hamilton, Evans, Slattery, ORNL.
- [AGAThA: Fast and Efficient GPU Acceleration of Guided Sequence Alignment for Long Read Mapping](https://arxiv.org/abs/2403.06478): Park et al., PPoPP 2024.
- [SUNDIALS Time Integrators for Exascale Applications with Many Independent ODE Systems](https://arxiv.org/html/2405.01713v1): Balos et al., 2024.
- [A GPU-based Compressible Combustion Solver for Applications Exhibiting Disparate Space and Time Scales](https://arxiv.org/html/2510.23993v2): Carreon, Singh, Sharma, Zhang, Raman, Computers & Fluids, 2025. Bulk-sparse.
- [KROME-X](https://arxiv.org/pdf/2610.28917): Lupi, Grassi, Bovino, 2026.
- [Andes: Efficient Dynamic Tasking on GPUs](https://arxiv.org/pdf/2612.09389): McCoy and Pandey, Northeastern, 2026.
- [CUDA Programming Guide: Programming Model](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html) and [Cluster Launch Control](https://docs.nvidia.com/cuda/cuda-programming-guide/04-special-topics/cluster-launch-control.html), CUDA 13.5.
- [Dynamic Control Flow in CUDA Graphs with Conditional Nodes](https://developer.nvidia.com/blog/dynamic-control-flow-in-cuda-graphs-with-conditional-nodes): NVIDIA blog.
- [LPT scheduling](https://www.wikipedia.org/wiki/LPT_algorithm): Graham's list-scheduling and LPT bounds.

## ***Related Notes***
---
*Where the general machinery lives, and the solver notes that motivated this one.*

- [[Work Stealing and Dynamic Load Balancing]] — Atomic counters, queues, stealing and CLC in general.
- [[Persistent Kernels and Stream-K]] — Waves, the tail effect and persistent tile loops.
- [[Megakernels]] — Persistent threads history and wavefront path tracing.
- [[GPU-Resident Task Schedulers]] — Task runtimes on the GPU, including phase-based ones.
- [[Block-per-Cell Implicit Integrators on GPUs]] — The block-per-problem solver that raised this topic.
- [[Batched Stiff Chemistry Integration on GPUs]] — Bulk-sparse and lockstep batches in context.
- [[Batched Adaptive ODE Solvers on GPUs]] — Per-instance step control and lane divergence.
- [[Chemical Kinetics Code Generation for GPUs]] — What runs inside each cell.
- [[Level-Scheduled Sparse LU Inside One Thread Block]] — The per-cell linear solve whose tables a persistent block keeps.
- [[Masked and Early-Exit Batched Solvers]] — Library-level per-system stopping: masks, compaction, refill.
- [[Kokkos Hierarchical Parallelism for Batched Solvers]] — Team mappings for batched solvers.
- [[Warp Divergence and Warp-Level Primitives]] — Lockstep lanes, ballots and warp-aggregated atomics.
- [[Forward Progress and Inter-Block Synchronization]] — Why independent problems avoid the deadlock risk.
- [[CUDA Graphs]] — WHILE nodes for device-side relaunch loops.
- [[Kernel Launch Internals and Launch Overhead]] — What each relaunch costs.
- [[Parallel Reduction and Scan]] — Compaction of unfinished problems.
- [[Sorting and Hashing on GPUs]] — Sorting the work list by a cost proxy.
- [[Recursive and Adaptive Algorithms on GPUs]] — Frontier compaction, the same pattern for generated work.
- [[Memory Coalescing]] — What refill and index maps cost.
- [[Deterministic and Batch-Invariant Kernels]] — When dynamic assignment changes results and when it does not.
- [[Batched Continuous Collision Detection on GPUs]] — Per-body time-of-impact queries, a small uneven batch that suits a work queue.
