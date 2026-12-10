---
tags:
  - compilers
  - backends
  - control-flow
  - gpu
  - structurization
  - divergence
  - llvm
  - amdgpu
  - spir-v
  - mlir
status: complete
sources:
  - https://www.llvm.org/docs/doxygen/StructurizeCFG_8cpp_source.html
  - https://ara-mdk.googlesource.com/platform/external/llvm/+/6b7d99d47321ebb478b22afd2e317fe89d2149db%5E%21/lib/Target/R600/AMDGPUStructurizeCFG.cpp
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20130603/176439.html
  - https://llvm.org/docs/doxygen/UnifyLoopExits_8cpp_source.html
  - https://llvm.org/docs/doxygen/SIAnnotateControlFlow_8cpp_source.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240812/1428760.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20250811/1704114.html
  - https://llvm.org/docs/ConvergentOperations.html
  - https://llvm.org/docs/ConvergenceAndUniformity.html
  - https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20221219/1108932.html
  - https://registry.khronos.org/SPIR-V/specs/unified1/SPIRV.html
  - https://llvm.org/docs/doxygen/SPIRVStructurizer_8cpp_source.html
  - https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20240916/622667.html
  - https://llvm.org/devmtg/2024-04/slides/TechnicalTalks/Bock-LiftingCFGs.pdf
  - https://mlir.llvm.org/doxygen/CFGToSCF_8cpp_source.html
  - https://research.google/pubs/perfect-reconstructability-of-control-flow-from-demand-dependence-graphs/
  - https://vetss-dev.doc.ic.ac.uk/wp-content/uploads/2024/05/2023_3-V-Klimis.pdf
  - https://docs.vulkan.org/spec/latest/proposals/proposals/VK_KHR_shader_maximal_reconvergence.html
  - https://www.vulkan.org/user/pages/09.events/vulkanised-2025/T08-Hugo-Devillers-SaarlandUniversity.pdf
  - https://www.collabora.com/news-and-blog/blog/2024/04/25/re-converging-control-flow-on-nvidia-gpus/
  - https://lists.freedesktop.org/archives/mesa-commit/2020-August/107055.html
  - https://hgpu.org/?p=6303
  - https://casl.gatech.edu/publications/characterization-and-transformation-of-unstructured-control-flow-in-bulk-synchronous-gpu-applications
  - https://www.compilers.cs.uni-saarland.de/papers/moll_parlin_pldi18.pdf
  - https://www.doi.org/10.1145/321992.321999
  - https://www.cs.tufts.edu/~nr/cs257/archive/laurie-hendren/taming.pdf
  - https://dblp1.uni-trier.de/rec/journals/cacm/BohmJ66.html
  - https://github.com/llvm/llvm-project/pull/239541
  - https://github.com/llvm/llvm-project/pull/244111
  - https://github.com/llvm/llvm-project/pull/201675
  - https://github.com/llvm/llvm-project/pull/238291
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Structured Control Flow|Structured Control Flow]]
    - [[#Execution Masks and Why GPUs Care|Execution Masks and Why GPUs Care]]
    - [[#Uniform, Divergent and Temporal Divergence|Uniform, Divergent and Temporal Divergence]]
    - [[#Convergent Operations and Convergence Tokens|Convergent Operations and Convergence Tokens]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The AMDGPU Pipeline|The AMDGPU Pipeline]]
    - [[#StructurizeCFG - Flow Blocks and Predicates|StructurizeCFG - Flow Blocks and Predicates]]
    - [[#A Worked Example|A Worked Example]]
    - [[#Loops, Breaks and Exit Hubs|Loops, Breaks and Exit Hubs]]
    - [[#From Structure to Exec-Mask Intrinsics|From Structure to Exec-Mask Intrinsics]]
    - [[#Leaving Uniform Regions Alone|Leaving Uniform Regions Alone]]
    - [[#SPIR-V - Structure as a Validity Rule|SPIR-V - Structure as a Validity Rule]]
    - [[#MLIR - Lifting cf to scf|MLIR - Lifting cf to scf]]
    - [[#Alternatives - Linearize Less, or Do Not Structurize|Alternatives - Linearize Less, or Do Not Structurize]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Control-flow structurization rewrites an arbitrary control-flow graph into nested single-entry, single-exit regions (if/else and loops). GPU compilers do it because lanes that take different sides of a branch share one instruction stream, and the compiler needs well-nested points where it can switch lanes off and back on.*

- **What it is.** A pass that turns a [[Intermediate Representations|CFG]] of arbitrary branches into a CFG where every branch opens a region with one way in and one way out, so it can be read as `if`/`else`/`loop`. New "Flow" blocks and boolean φ-nodes carry the information that the deleted edges used to carry ([StructurizeCFG.cpp](https://www.llvm.org/docs/doxygen/StructurizeCFG_8cpp_source.html)).
- **Why GPUs need it.** AMD GPUs run divergent code by *execution masking*: both sides of a divergent branch run, with lanes switched off. Christian König's original pass was written to put the CFG into "a form suited to hardware that handles control flow through execution masking" ([2012 commit](https://ara-mdk.googlesource.com/platform/external/llvm/+/6b7d99d47321ebb478b22afd2e317fe89d2149db%5E%21/lib/Target/R600/AMDGPUStructurizeCFG.cpp)). See [[Warp Divergence and Warp-Level Primitives]] for the hardware side.
- **Where it runs (late 2026).**
    - **LLVM AMDGPU:** `UnifyDivergentExitNodes` → `FixIrreducible` → `UnifyLoopExits` → `StructurizeCFG` → `SIAnnotateControlFlow` before instruction selection ([PR #102814](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240812/1428760.html)).
    - **SPIR-V for Vulkan:** shaders must declare every `if` and loop with `OpSelectionMerge`/`OpLoopMerge`; LLVM's SPIR-V backend got its own structurizer in Sept 2024 for HLSL ([commit](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20240916/622667.html)).
    - **MLIR:** `--lift-cf-to-scf` turns `cf` branches into `scf.if`/`scf.while` with no code duplication ([Böck, 2024](https://llvm.org/devmtg/2024-04/slides/TechnicalTalks/Bock-LiftingCFGs.pdf)).
- **Prerequisite.** Structurizers need [[Irreducible Control Flow|reducible]] input with tidy loop exits, so they run after passes that fix irreducible cycles and give loops a single exit.
- **The hard part is not the graph, it's the semantics.** Moving a branch can change *which lanes run together*, which changes the result of subgroup operations and barriers. LLVM's convergence tokens and Vulkan's *maximal reconvergence* exist to pin that down ([ConvergentOperations](https://llvm.org/docs/ConvergentOperations.html), [Khronos](https://docs.vulkan.org/spec/latest/proposals/proposals/VK_KHR_shader_maximal_reconvergence.html)).

## ***The Problem***
---
*A CPU can jump anywhere. A GPU wavefront can only "jump" when every active lane agrees; otherwise it runs both paths with lanes masked off, and it needs to know exactly where the masked lanes come back. Arbitrary gotos make "where they come back" ill-defined.*

Take a kernel where each lane decides independently:

```c
if (a[i] > 0) {           // divergent: depends on the lane
    x = f(x);
    if (b[i]) goto out;   // early exit from the "then" side
    x = g(x);
} else {
    x = h(x);
}
x = k(x);
out:
y[i] = x;
```

On a CPU this is fine. On a SIMT GPU (see [[Warp Divergence and Warp-Level Primitives]]):

- Lanes with `a[i] > 0` and lanes with `a[i] <= 0` both stay in the same wavefront. The machine runs the `then` code with the second group switched off, then the `else` code with the first group switched off, then turns everybody back on at the join.
- The `goto out` breaks that pattern. Some lanes skip from the middle of `then` straight to `out`, past the join where `else` lanes are re-enabled, past `k(x)`. There is no single nested point where "everyone from this branch is back".

Hardware that tracks lanes with a mask (AMD GCN/RDNA) needs the program shaped so that every divergent branch has a matching, properly nested point where its mask is restored. The shader IR used by Vulkan, SPIR-V, makes the same shape a *validity rule*: "Selections must be structured", "Loops must be structured" ([SPIR-V spec 2.16.2](https://registry.khronos.org/SPIR-V/specs/unified1/SPIRV.html)). [[WebAssembly]] has the same requirement for a different reason (no `goto` in the bytecode).

So the compiler has to answer: given any CFG that LLVM or a front end produces, possibly after [[Jump Threading]] and [[Classic Optimizations|CFG simplification]] have scrambled it, how do you rebuild properly nested `if`/`else`/`loop` regions without blowing up code size, without making uniform code slower, and without changing which lanes execute communication operations together?

## ***Foundations***
---
*Four ideas: what "structured" means, how GPUs execute divergent branches, which branches actually diverge, and which operations care about who is running with whom.*

### Structured Control Flow

*Structured control flow is control flow made of nested single-entry, single-exit (SESE) regions. Any program can be written this way if you are allowed extra boolean variables; the cost is in those variables and the tests on them.*

- **SESE region.** A set of blocks with exactly one edge in and one edge out. `if`/`else` and `while` produce these; `goto`, `break` out of two loops and early `return` do not.
- **Böhm and Jacopini (1966)** ([CACM, dblp](https://dblp1.uni-trier.de/rec/journals/cacm/BohmJ66.html)) showed sequencing, selection and iteration suffice for any flowchart, provided you add flag variables. Every structurizer since is a strategy for *how few* flags and tests to add.
- **Reducibility first.** Structuring algorithms assume every cycle has a single header. A cycle with two entries must first be fixed by node splitting or a dispatch block; see [[Irreducible Control Flow]] and [[Loop-Nesting Forests]].
- **Two different notions of "structured".**

| Notion | What it requires | Who uses it |
|---|---|---|
| Region nesting | Every branch's two sides rejoin at a single block before anything else merges in | AMDGPU `StructurizeCFG` |
| Declared constructs | Each header names its merge block (and for loops a continue target) up front | SPIR-V `OpSelectionMerge`/`OpLoopMerge` |
| Lexical nesting | Blocks and loops are syntactic scopes; branches target enclosing labels | [[WebAssembly]], MLIR `scf` |

### Execution Masks and Why GPUs Care

*An AMD wavefront has one program counter and an exec mask with one bit per lane. A divergent branch becomes "turn some lanes off, run this side, flip, run the other side, restore".*

- The 2012 header comment describes the target: hardware that "handles control flow through execution masking", which covers all AMD GPUs and might help other hardware too ([König](https://ara-mdk.googlesource.com/platform/external/llvm/+/6b7d99d47321ebb478b22afd2e317fe89d2149db%5E%21/lib/Target/R600/AMDGPUStructurizeCFG.cpp)).
- A mask has to be saved at the branch and restored at the join. If regions nest, the saves and restores nest like a stack, which is exactly what `SIAnnotateControlFlow` exploits: it keeps a stack of saved masks while it walks the structured CFG ([SIAnnotateControlFlow.cpp](https://llvm.org/docs/doxygen/SIAnnotateControlFlow_8cpp_source.html)).
- NVIDIA hardware before Volta used a per-warp reconvergence stack at the immediate post-dominator (see [[Warp Divergence and Warp-Level Primitives]]); Volta and later are "entirely unstructured", with barrier registers the compiler sets and waits on ([Ekstrand, 2024](https://www.collabora.com/news-and-blog/blog/2024/04/25/re-converging-control-flow-on-nvidia-gpus/)). Even there, the compiler still has to *choose* reconvergence points, which is the same structural question in another form.

### Uniform, Divergent and Temporal Divergence

*Only divergent branches need masks. Knowing which branches are uniform is what lets a structurizer leave most code alone.*

LLVM's definitions ([ConvergenceAndUniformity](https://llvm.org/docs/ConvergenceAndUniformity.html)):

- A value is **uniform** "if it is the same in those threads, and divergent otherwise"; a branch is uniform if its condition is.
- A **join node** of a branch "is a node reachable along disjoint paths starting from that branch". A φ at a join of a divergent branch is divergent even if its inputs are uniform.
- **Temporal divergence.** A value computed uniformly inside a loop becomes divergent *outside* it when lanes leave after different numbers of iterations. Threads "executing convergently inside the cycle produce uniform values" that still disagree after the exit.
- **Irreducible cycles** are handled conservatively, because "a static analysis cannot always determine the convergence of nodes in irreducible cycles".

In plain English: divergence comes from three places. The condition itself differs per lane; a merge point mixes values from lanes that went different ways; or a loop exit releases lanes at different times.

### Convergent Operations and Convergence Tokens

*Some instructions read or write other lanes: subgroup reductions, shuffles, barriers, derivatives in pixel shaders. Their result depends on which lanes execute them together, so a transform that moves branches can silently change program results.*

- LLVM's model: each executed instruction has *dynamic instances*, "the formal objects by which we talk about communicating threads in convergent operations". A **convergence token** "represents the dynamic instance of the instruction that produced it", and a convergent call names its token in a `convergencectrl` operand bundle ([ConvergentOperations](https://llvm.org/docs/ConvergentOperations.html)).
- Three intrinsics mint tokens: `llvm.experimental.convergence.entry` (inherit the caller's set), `.anchor` (an implementation-chosen set), `.loop` (one set per iteration, the loop's *heart*).
- The document's jump-threading example shows the same barrier synchronizing different lane sets depending on CFG shape; tokens fix the set so structurization or [[Jump Threading]] cannot change it.
- The old `convergent` attribute is weaker and inconsistently implemented: "The semantics of the `convergent` attribute as implemented in LLVM differs from the documented semantics."

## ***How We Got Here***
---
*Structurization started as goto elimination for readable source and decompilers, then became a code-generation requirement once GPUs, shader IRs and Wasm made structure part of the target.*

```mermaid
timeline
    title Control-flow structurization, from gotos to GPUs
    1966 : Böhm and Jacopini - any flowchart is expressible with sequence, selection, iteration plus flags
    1977 : Baker - algorithm for structuring flowgraphs (JACM)
    1994 : Erosa and Hendren - goto elimination in McCAT
    2011-2012 : Wu, Diamos et al. - unstructured control flow in CUDA apps and a structurizing transform
    2012 : König - AMDGPUStructurizeCFG for Radeon SI (Flow blocks)
    2013 : Arsenault moves StructurizeCFG to generic LLVM Transforms
    2015 : Bahmann, Reissmann et al. - perfect reconstructability of control flow
    2018 : Moll and Hack - partial control-flow linearization (PLDI)
    2020 : Mesa NIR gets a structurizer for unstructured SPIR-V
    2022 : LLVM uniformity analysis for irreducible control flow
    2023 : Klimis et al. - SPIR-V structured control flow formalized (POPL)
    2024 : MLIR lift-cf-to-scf, NVK goes unstructured, LLVM SPIR-V structurizer
    2026 : StructurizeCFG clean-ups - zero-cost Else hoisting split out, callbr islands, shared loop headers
```

- **Source-level origins.** Baker structured flowgraphs for readable output ([JACM 1977](https://www.doi.org/10.1145/321992.321999)); Erosa and Hendren eliminated `goto` in C so their compiler's analyses could assume structure ([1994](https://www.cs.tufts.edu/~nr/cs257/archive/laurie-hendren/taming.pdf)). Decompilers still do the same job; see [[Binary Lifting and Decompilation]].
- **GPUs make it mandatory.** Wu, Diamos, Li and Yalamanchili found that existing divergence schemes handle structured flow well but "none handles unstructured control flow efficiently", and built an unstructured-to-structured transform for CUDA kernels, suggested as a JIT pass for portability ([2011 workshop](https://hgpu.org/?p=6303); journal version [IJHPCA 2012](https://casl.gatech.edu/publications/characterization-and-transformation-of-unstructured-control-flow-in-bulk-synchronous-gpu-applications)).
- **LLVM.** Christian König's "R600: New control flow for SI v2" added a pass that "structurize[s] the graph before transforming it to machine instruction", fixing 20 piglit tests ([commit](https://ara-mdk.googlesource.com/platform/external/llvm/+/6b7d99d47321ebb478b22afd2e317fe89d2149db%5E%21/lib/Target/R600/AMDGPUStructurizeCFG.cpp)). In 2013 Matt Arsenault moved it to generic `Transforms` since it "may as well be useful for other types of hardware" ([llvm-commits](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20130603/176439.html)).
- **Analysis catches up.** Uniformity analysis that also handles irreducible cycles landed in LLVM in December 2022 ([commit 475ce4c](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20221219/1108932.html)), giving the structurizer and instruction selector a sound notion of which branches diverge.
- **Shader IRs.** SPIR-V's structure rules turned out to be "complex, ambiguous, inconsistent"; Klimis et al. formalized them, found 20 bugs in six compilers, and their fix ("structural dominance") went into SPIR-V 1.6 revision 2 ([POPL 2023](https://vetss-dev.doc.ic.ac.uk/wp-content/uploads/2024/05/2023_3-V-Klimis.pdf)).

## ***How It Works***
---
*The production path is a short pass pipeline: normalize exits, fix irreducibility, structurize region by region, then turn structure into mask operations. SPIR-V and MLIR do the same graph work with different outputs.*

### The AMDGPU Pipeline

*Each pass removes one kind of shape that StructurizeCFG cannot handle, so the structurizer itself can assume a tidy, reducible graph.*

```mermaid
flowchart LR
    A["UnifyDivergentExitNodes<br/>one exit for divergent returns"] --> B["FixIrreducible<br/>single-entry cycles"]
    B --> C["UnifyLoopExits<br/>one exit block per loop"]
    C --> D["StructurizeCFG<br/>Flow blocks + predicates"]
    D --> E["AnnotateUniformValues"]
    E --> F["SIAnnotateControlFlow<br/>amdgcn.if / else / loop / end.cf"]
    F --> G["RewriteUndefForPHI, LCSSA"]
    G --> H["Instruction selection"]
```

From `AMDGPUCodeGenPassBuilder::addPreISel` as filled in by [PR #102814](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240812/1428760.html) (Aug 2024):

| Pass | Why it is there |
|---|---|
| `AMDGPUUnifyDivergentExitNodes` | Divergent returns form multi-exit regions that "StructurizeCFG won't recognize" |
| `FixIrreducible` | Adds a guard hub so every cycle has one header ([[Irreducible Control Flow]]) |
| `UnifyLoopExits` | "For each natural loop with multiple exit blocks, this pass creates a new block N such that all exiting blocks now branch to N" ([UnifyLoopExits.cpp](https://llvm.org/docs/doxygen/UnifyLoopExits_8cpp_source.html)) |
| `StructurizeCFG` | Rebuilds nested regions |
| `SIAnnotateControlFlow` | "Annotates the control flow with hardware specific intrinsics" |

`FixIrreducible` and `UnifyLoopExits` sit behind an `EnableStructurizerWorkarounds` switch, and the whole block can be skipped for late (machine-level) structurization.

### StructurizeCFG - Flow Blocks and Predicates

*The pass works on one SESE region at a time, innermost first. It puts the region's blocks in a fixed order and then makes control flow follow that order, using boolean φ-nodes to remember which blocks should really run.*

The class comment: it "Transforms the control flow graph on one single entry/exit region at a time", inserting "Flow" blocks that rejoin the flow, and "The back edge of the "Flow" block is always on the false side of the branch" ([StructurizeCFG.cpp](https://www.llvm.org/docs/doxygen/StructurizeCFG_8cpp_source.html)). Its stages:

1. **`orderNodes`.** Topologically sort the region's nodes, keeping each inner cycle's nodes together.
2. **`analyzeLoops`.** Find where each loop ends (its back edges).
3. **`gatherPredicates` / `collectInfos`.** For every node, compute under which conditions control would have reached it in the original CFG.
4. **`insertConditions`, `createFlow`.** Lay the nodes out in order. Before each node that some path skipped, insert a Flow block that branches into the node if its predicate holds and around it otherwise.
5. **`setPhiValues`, `rebuildSSA`.** Fill in the real φ values and repair the "rare case" where a moved definition no longer dominates its uses ([[SSA Form]]).

The predicate for a node $n$ is the disjunction, over the original edges $p \to n$, of "we were in $p$ and took that edge":

$$
\mathit{pred}(n) \;=\; \bigvee_{p \to n} \big(\mathit{reached}(p) \wedge \mathit{cond}(p \to n)\big)
$$

*In plain English: after structurization, a block always gets a chance to run in program order, and the Flow block in front of it tests whether, in the original program, any of its predecessors would actually have jumped to it.* Each disjunction becomes a φ of `i1` values in a Flow block.

### A Worked Example

*The smallest case: a divergent if/else. StructurizeCFG turns the diamond into two triangles chained through a Flow block, which is the shape exec-mask hardware wants.*

Before (simplified LLVM IR, `%c` divergent):

```llvm
entry:
  br i1 %c, label %then, label %else
then:
  %a = call float @f(float %x)
  br label %end
else:
  %b = call float @h(float %x)
  br label %end
end:
  %r = phi float [ %a, %then ], [ %b, %else ]
```

After structurization (shape as described by the pass's header comments; names simplified):

```llvm
entry:
  br i1 %c, label %then, label %Flow
then:
  %a = call float @f(float %x)
  br label %Flow
Flow:                                   ; rejoins after "then"
  %go.else = phi i1 [ false, %then ], [ true, %entry ]
  %a.in    = phi float [ %a, %then ], [ poison, %entry ]
  br i1 %go.else, label %else, label %end
else:
  %b = call float @h(float %x)
  br label %end
end:
  %r = phi float [ %a.in, %Flow ], [ %b, %else ]
```

```mermaid
flowchart LR
    subgraph Before
        E1[entry] -->|c| T1[then]
        E1 -->|!c| L1[else]
        T1 --> X1[end]
        L1 --> X1
    end
    subgraph After
        E2[entry] -->|c| T2[then]
        E2 -->|!c| F2[Flow]
        T2 --> F2
        F2 -->|go.else| L2[else]
        F2 -->|!go.else| X2[end]
        L2 --> X2
    end
```

What changed:

- `else` is no longer a sibling of `then`; it is *after* `then`, guarded by a condition carried in a φ. The original header says "The condition for the optional Else region is carried by a PHI node" ([König](https://ara-mdk.googlesource.com/platform/external/llvm/+/6b7d99d47321ebb478b22afd2e317fe89d2149db%5E%21/lib/Target/R600/AMDGPUStructurizeCFG.cpp)).
- Every branch now has a single nested join: `entry`'s branch rejoins at `Flow`, `Flow`'s at `end`. That is exactly the stack discipline exec masks need: turn off `!c` lanes, run `then`, at `Flow` flip the mask to the other lanes, run `else`, at `end` restore all lanes.
- The `poison` in `%a.in` is a value that only matters on lanes that never reach `end` from that path. Getting those placeholders right is where many bugs live: in Nov 2026 a bug where poison from Flow φs leaked into a merge block's result, when the Else block has several predecessors, was first patched in place ([PR #239541](https://github.com/llvm/llvm-project/pull/239541), closed unmerged) and then fixed by splitting the "zero-cost Else" hoisting that replaced such values into a checked follow-up pass ([PR #244111](https://github.com/llvm/llvm-project/pull/244111)).

The early-exit `goto out` from [[#The Problem|The Problem]] works the same way: `out` gets a predicate "reached `then` and `b`, or fell through from `k(x)`", and the code between becomes guarded by Flow blocks rather than jumped over.

### Loops, Breaks and Exit Hubs

*A divergent loop runs until every lane has left. Lanes that leave early are parked with their bits off while the others keep iterating.*

- `UnifyLoopExits` first funnels all loop exits through a new block, "then control flow is redistributed to all the original exit blocks" with guard blocks, so the loop has one exit to restore the mask at ([UnifyLoopExits.cpp](https://llvm.org/docs/doxygen/UnifyLoopExits_8cpp_source.html)).
- StructurizeCFG puts each loop's back edge on the false side of a Flow block; the loop condition is a network of φ-nodes where true means "this lane breaks" ([König](https://ara-mdk.googlesource.com/platform/external/llvm/+/6b7d99d47321ebb478b22afd2e317fe89d2149db%5E%21/lib/Target/R600/AMDGPUStructurizeCFG.cpp)).
- Values defined in the loop and used after it are temporally divergent ([[#Uniform, Divergent and Temporal Divergence|above]]). Getting this wrong makes a branch look uniform when it is not; a 2026 draft fixes a case where a structurized inner loop shares its header with the outer loop, so "UniformityInfo sees a single cycle and misses the temporal divergence" ([PR #238291](https://github.com/llvm/llvm-project/pull/238291)).

### From Structure to Exec-Mask Intrinsics

*Once the CFG is nested, each region boundary maps to one mask operation. SIAnnotateControlFlow inserts AMDGPU intrinsics that instruction selection turns into scalar mask instructions.*

| Intrinsic | Placed at | Effect on the active-lane set ([SIAnnotateControlFlow.cpp](https://llvm.org/docs/doxygen/SIAnnotateControlFlow_8cpp_source.html)) |
|---|---|---|
| `llvm.amdgcn.if` | a divergent branch | Narrow to lanes taking the true side; return a saved mask (pushed on a stack) |
| `llvm.amdgcn.else` | a Flow block | Close the `then`, switch to the remaining lanes |
| `llvm.amdgcn.if.break` | loop exiting blocks | Accumulate lanes that have broken out |
| `llvm.amdgcn.loop` | the back edge | Remove broken lanes; loop while any lane remains |
| `llvm.amdgcn.end.cf` | the join | Restore the saved mask |

Uniform branches get none of these: `openIf`, `insertElse` and `handleLoop` return early when the condition "is uniform", so a uniform branch stays a plain scalar jump.

### Leaving Uniform Regions Alone

*Structurizing uniform code is pure overhead: extra blocks, extra φs, extra live values. The pass can skip a region whose own branches are all uniform.*

- `StructurizeCFG` takes a `SkipUniformRegions` flag. `hasOnlyUniformBranches` asks: "Can region R be left unstructurized because all of its own control flow is uniform?" It checks only the region's direct children, because sub-regions were already processed ([StructurizeCFG.cpp](https://www.llvm.org/docs/doxygen/StructurizeCFG_8cpp_source.html)).
- The catch is that uniformity is recomputed on a CFG the pass is changing. A wrong "uniform" verdict leaves divergent control flow unstructured, which the mask lowering then cannot handle. That is why bugs like the shared-loop-header case above are correctness bugs, not just performance ones.

### SPIR-V - Structure as a Validity Rule

*In SPIR-V, structure is not inferred by the consumer; the producer must declare it. A Vulkan shader that branches without a merge declaration is invalid.*

Rules from the SPIR-V spec (sections 2.11 and 2.16.2, [Khronos](https://registry.khronos.org/SPIR-V/specs/unified1/SPIRV.html)):

| Term | Meaning |
|---|---|
| Header block | "A block containing a merge instruction" (`OpSelectionMerge` or `OpLoopMerge`) |
| Merge block | The block a header names as its join |
| Continue target | The block a loop's back edge goes through, named by `OpLoopMerge` |
| Key rules | Each header "must strictly structurally dominate its merge block"; no block is the merge of two headers; "all back edges must branch to a loop header", with exactly one back edge each |

LLVM's SPIR-V backend structurizer ("Given a reducible CFG, produces a structurized CFG in the SPIR-V sense", [SPIRVStructurizer.cpp](https://llvm.org/docs/doxygen/SPIRVStructurizer_8cpp_source.html)) works in stages:

1. Split and simplify switches and branches so each case has a unique target.
2. Add `OpLoopMerge` to loop headers found by a *convergence region* analysis.
3. Add `OpSelectionMerge` at the immediate dominator of every block with two or more predecessors, sort them by nesting, and split blocks that would carry two merges.
4. Add merges to remaining divergent blocks, then fix up any construct with more than one exit by creating a single exit node that dispatches on a variable ("In SPIR-V, constructs must have a single exit/merge").

Nathan Gauër's 2024 commit says it builds on the convergence region analysis and passes most of DXC's structurization tests, with some switch shapes still unsupported ([cfe-commits](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20240916/622667.html)).

### MLIR - Lifting cf to scf

*MLIR goes the other way from most lowerings: it rebuilds `scf.if` and `scf.while` from unstructured `cf` branches, so dialects that need structure can consume code from anywhere.*

Markus Böck's `cfg_to_scf` driver (exposed as `--lift-cf-to-scf`, [EuroLLVM 2024 slides](https://llvm.org/devmtg/2024-04/slides/TechnicalTalks/Bock-LiftingCFGs.pdf)):

1. Merge all return-like ops into one exit block with block arguments.
2. Walk regions from the entry. Turn each cycle into a do-while (`scf.while`). Multiple entries or exits are routed through a `cf.switch` on a "destination" value, which becomes `scf.index_switch`.
3. Once the rest is acyclic, turn each conditional branch into an `scf.if` whose results flow through `yield`.

It claims "No code duplication", "Arbitrary control flow" and "Dialect agnostic" (dialects plug in through `CFGToSCFInterface`). The algorithm follows Bahmann, Reissmann, Jahre and Meyer's *Perfect Reconstructability of Control Flow from Demand Dependence Graphs* (TACO 2015, [Google Research](https://research.google/pubs/perfect-reconstructability-of-control-flow-from-demand-dependence-graphs/)), which the source file's header names as the algorithm it implements ([CFGToSCF.cpp](https://mlir.llvm.org/doxygen/CFGToSCF_8cpp_source.html)). See [[MLIR]].

### Alternatives - Linearize Less, or Do Not Structurize

*Structurization is one answer to "how do lanes share code". Vectorizers, NVIDIA drivers and Mesa have shipped others.*

- **Partial linearization (Moll and Hack, PLDI 2018).** A SIMD vectorizer must if-convert divergent code, but full if-conversion also flattens uniform branches. Partial linearization "has provable guarantees on which non-divergent branches are retained" and "will never duplicate code or insert additional branches", with speedups "up to 146% over ICC, GCC and Clang O3" on XSBench with AVX-512 ([paper](https://www.compilers.cs.uni-saarland.de/papers/moll_parlin_pldi18.pdf)). See [[Vectorization]] and [[Branch Lowering and If-Conversion]].
- **Stay unstructured, add barriers (NVK, 2024).** For Volta+, Mesa's NVIDIA compiler switched NIR to unstructured control flow and builds "scopes", SESE regions that begin with `bar_set_nv` and end with `bar_sync_nv`, with breaks cascading out one scope at a time. Faith Ekstrand: "The most important thing that structured NIR provides is a natural dominance-preserving ordering of the basic blocks", so unstructured NIR keeps its blocks ordered ([Collabora](https://www.collabora.com/news-and-blog/blog/2024/04/25/re-converging-control-flow-on-nvidia-gpus/)).
- **Structurize on input (Mesa NIR, 2020).** Mesa's structurizer (Julian Winkler) organizes blocks into "levels" and routes control with path variables, so unstructured SPIR-V kernels from OpenCL can enter a structured shader compiler ([mesa-commit](https://lists.freedesktop.org/archives/mesa-commit/2020-August/107055.html)).

## ***Where It Is Now***
---
*As of December 2026, structurization is stable infrastructure that still gets steady correctness work, while the bigger question has shifted from graph shape to reconvergence semantics.*

- **LLVM StructurizeCFG keeps being hardened (2026).**
    - The "zero-cost Else" hoist moved out of StructurizeCFG into a separate checked pass, `HoistZeroCostConditionalValues`, run right after it in optimized AMDGPU pipelines; merged Dec 6, 2026 (opened Nov 19, Kevin Choi). The old in-place hoist could wrongly replace an Else value, and structurization could add VGPR copies through [[Register Allocation|register coalescing]] interference ([PR #244111](https://github.com/llvm/llvm-project/pull/244111)).
    - "Islands": blocks whose terminator (e.g. `callbr` from inline asm) the pass cannot rewrite are left intact and their edges re-dispatched through a new exit Flow block; still in review as of late 2026 ([PR #201675](https://github.com/llvm/llvm-project/pull/201675)). A 2025 PR added `callbr` support to `FixIrreducible` and `UnifyLoopExits` ([PR #149308](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20250811/1704114.html)); UnifyLoopExits' header now says callbr is handled by "creating intermediate target blocks" ([UnifyLoopExits.cpp](https://llvm.org/docs/doxygen/UnifyLoopExits_8cpp_source.html)).
    - Jay Foad's draft (Nov 3, 2026) separates loop headers shared by nested loops so uniformity sees the inner loop's temporal divergence; review flagged that splitting headers that carry convergence tokens "can invalidate valid IR" ([PR #238291](https://github.com/llvm/llvm-project/pull/238291)).
- **SPIR-V from LLVM.** The SPIR-V backend's structurizer (Sept 2024) is part of Clang's HLSL-to-SPIR-V path; its author tested it against DXC's structurization tests with a SPIR-V simulator and `spirv-val` ([commit](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20240916/622667.html)).
- **Reconvergence gets specified.** Vulkan's `VK_KHR_shader_maximal_reconvergence` (with `SPV_KHR_maximal_reconvergence`) defines *tangles*, the sets of invocations that execute an instruction together, and ties them to the structured constructs: "The rules are designed to match shader author intuition of divergence and reconvergence in an HLL" ([proposal](https://docs.vulkan.org/spec/latest/proposals/proposals/VK_KHR_shader_maximal_reconvergence.html)). Hugo Devillers's Vulkanised 2025 talk notes that otherwise "Precisely when reconvergence happens is typically left undefined", and showed a compiler hoisting a texture sample out of a loop and breaking a scalarization pattern ([slides](https://www.vulkan.org/user/pages/09.events/vulkanised-2025/T08-Hugo-Devillers-SaarlandUniversity.pdf)).
- **Hardware split.** AMD's exec-mask model keeps structurization in the compiler; NVIDIA Volta+ is unstructured with compiler-placed barriers ([Ekstrand](https://www.collabora.com/news-and-blog/blog/2024/04/25/re-converging-control-flow-on-nvidia-gpus/)); the GPU-side story is in [[Warp Divergence and Warp-Level Primitives]] and [[GPU Kernel Compilers]].

## ***Trade-offs & Open Problems***
---
*Every structurizer trades code size, run-time tests and register pressure against how faithfully it keeps the original program's lane grouping. None is free.*

| Approach | Gains | Costs |
|---|---|---|
| Predicate + Flow blocks (StructurizeCFG) | Linear-ish size, no duplication, fits exec masks | Extra `i1` φs and branches; values must stay live across Flow blocks (VGPR pressure); uniform code pays if misclassified |
| Node splitting / duplication | No run-time tests | Exponential worst case ([[Irreducible Control Flow]]) |
| Dispatch variable + switch (SPIR-V exits, MLIR multiplexers) | Handles any shape | An indirect test on every routed edge |
| Partial linearization | Keeps uniform branches in SIMD code | Needs reducible input and a divergence analysis |
| No structurization, explicit barriers (NVK) | Matches unstructured hardware | Compiler must still pick reconvergence scopes; correctness depends on them |

Open problems:

- **Structure vs. semantics.** Structurization reorders blocks; with convergent operations that can change results. Convergence tokens make the intent explicit, but "it is not possible to fully translate implicit convergence control into explicit convergence control tokens" ([ConvergentOperations](https://llvm.org/docs/ConvergentOperations.html)), and front ends still mostly emit the implicit form.
- **Analysis on a moving target.** Uniformity is computed before and during structurization, and the structurizer creates new cycles and joins. The 2026 shared-header bug shows a wrong verdict turns into miscompiled divergent code ([PR #238291](https://github.com/llvm/llvm-project/pull/238291)).
- **Spec complexity.** SPIR-V's rules needed formal modeling to stop disagreeing with the validator and with each other ([Klimis et al.](https://vetss-dev.doc.ic.ac.uk/wp-content/uploads/2024/05/2023_3-V-Klimis.pdf)); producers still struggle with switches that fall through or exit regions ([SPIR-V structurizer commit](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20240916/622667.html)). Testing approaches overlap with [[Compiler Testing and Fuzzing]].
- **Which forest?** When cycles are irreducible, the choice of header (and so of where lanes reconverge) is not canonical; see [[Loop-Nesting Forests]].
- **Quality of the output.** Structurized code has more blocks and branches than the original. Later passes (scheduling, [[Code Layout]], register allocation) work on this shape, and there is little published measurement of what structurization itself costs on real kernels.

## ***Resources***
---
*Primary sources first: the LLVM passes and docs, the SPIR-V spec, then the papers.*

**LLVM**
- [StructurizeCFG.cpp](https://www.llvm.org/docs/doxygen/StructurizeCFG_8cpp_source.html), [UnifyLoopExits.cpp](https://llvm.org/docs/doxygen/UnifyLoopExits_8cpp_source.html), [SIAnnotateControlFlow.cpp](https://llvm.org/docs/doxygen/SIAnnotateControlFlow_8cpp_source.html), [SPIRVStructurizer.cpp](https://llvm.org/docs/doxygen/SPIRVStructurizer_8cpp_source.html).
- [R600: New control flow for SI v2](https://ara-mdk.googlesource.com/platform/external/llvm/+/6b7d99d47321ebb478b22afd2e317fe89d2149db%5E%21/lib/Target/R600/AMDGPUStructurizeCFG.cpp): König, 2012. [Move StructurizeCFG to generic Transforms](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20130603/176439.html): Arsenault, 2013.
- [AMDGPU/NewPM: Fill out addPreISelPasses, PR #102814](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20240812/1428760.html): the pipeline order.
- [Convergent Operation Semantics](https://llvm.org/docs/ConvergentOperations.html) and [Convergence And Uniformity](https://llvm.org/docs/ConvergenceAndUniformity.html).
- [Uniformity Analysis for Irreducible Control Flow](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20221219/1108932.html): 2022.
- [Add SPIR-V structurizer, #107408](https://lists.llvm.org/pipermail/cfe-commits/Week-of-Mon-20240916/622667.html): Gauër, 2024.
- 2026 PRs: [#239541](https://github.com/llvm/llvm-project/pull/239541) (Flow poison leak, closed in favor of #244111), [#244111](https://github.com/llvm/llvm-project/pull/244111) (HoistZeroCostConditionalValues), [#201675](https://github.com/llvm/llvm-project/pull/201675) (islands), [#238291](https://github.com/llvm/llvm-project/pull/238291) (shared loop headers); 2025: [#149308](https://lists.llvm.org/pipermail/llvm-commits/Week-of-Mon-20250811/1704114.html) (callbr in FixIrreducible and UnifyLoopExits).

**MLIR**
- [Lifting CFGs to SCF](https://llvm.org/devmtg/2024-04/slides/TechnicalTalks/Bock-LiftingCFGs.pdf): Böck, EuroLLVM 2024; [CFGToSCF.cpp](https://mlir.llvm.org/doxygen/CFGToSCF_8cpp_source.html).

**SPIR-V and Vulkan**
- [SPIR-V specification](https://registry.khronos.org/SPIR-V/specs/unified1/SPIRV.html), sections 2.11 and 2.16.
- [Taking Back Control in an Intermediate Representation for GPU Computing](https://vetss-dev.doc.ic.ac.uk/wp-content/uploads/2024/05/2023_3-V-Klimis.pdf): Klimis, Clark, Baker, Neto, Wickerson, Donaldson, POPL 2023.
- [VK_KHR_shader_maximal_reconvergence proposal](https://docs.vulkan.org/spec/latest/proposals/proposals/VK_KHR_shader_maximal_reconvergence.html); [Maximal Reconvergence talk](https://www.vulkan.org/user/pages/09.events/vulkanised-2025/T08-Hugo-Devillers-SaarlandUniversity.pdf), Devillers, Vulkanised 2025.

**Mesa**
- [Re-converging control flow on NVIDIA GPUs](https://www.collabora.com/news-and-blog/blog/2024/04/25/re-converging-control-flow-on-nvidia-gpus/): Ekstrand, 2024.
- [nir: Add a structurizer](https://lists.freedesktop.org/archives/mesa-commit/2020-August/107055.html): Winkler, 2020.

**Papers**
- [An Algorithm for Structuring Flowgraphs](https://www.doi.org/10.1145/321992.321999): Baker, JACM 1977.
- [Taming Control Flow](https://www.cs.tufts.edu/~nr/cs257/archive/laurie-hendren/taming.pdf): Erosa and Hendren, ICCL 1994.
- [Characterization and Transformation of Unstructured Control Flow in GPU Applications](https://hgpu.org/?p=6303): Wu, Diamos, Li, Yalamanchili, 2011; [journal version](https://casl.gatech.edu/publications/characterization-and-transformation-of-unstructured-control-flow-in-bulk-synchronous-gpu-applications), IJHPCA 2012.
- [Perfect Reconstructability of Control Flow from Demand Dependence Graphs](https://research.google/pubs/perfect-reconstructability-of-control-flow-from-demand-dependence-graphs/): Bahmann, Reissmann, Jahre, Meyer, TACO 2015.
- [Partial Control-Flow Linearization](https://www.compilers.cs.uni-saarland.de/papers/moll_parlin_pldi18.pdf): Moll and Hack, PLDI 2018.

## ***Related Notes***
---
*Structurization sits between control-flow analysis and GPU code generation.*

- [[Irreducible Control Flow]] — The fix-up that must run first; FixIrreducible's guard hub.
- [[Loop-Nesting Forests]] — Cycle hierarchies that structurizers and uniformity analysis consume.
- [[Dominator Tree Algorithms]] — Planned: dominators and post-dominators that place merges and joins.
- [[Jump Threading]] — Planned: the CFG rewrite that most often creates unstructured shapes, and a classic convergent-operation hazard.
- [[Warp Divergence and Warp-Level Primitives]] — The hardware side: masks, reconvergence stacks, Volta's barriers.
- [[GPU Kernel Compilers]] — Where GPU backends fit in the kernel compilation stack.
- [[WebAssembly]] — Another structured target; Relooper, stackifier and Beyond Relooper.
- [[MLIR]] — `scf` versus `cf` and the lift-cf-to-scf driver.
- [[LLVM]] — The AMDGPU, NVPTX and SPIR-V backends.
- [[SSA Form]] — φ-nodes as the carriers of Flow-block predicates.
- [[Dataflow Analysis]] — Uniformity analysis is a forward dataflow problem with extra join rules.
- [[Branch Lowering and If-Conversion]] — If-conversion on CPUs, the scalar cousin of linearization.
- [[Predication and Conditional Faulting]] — Predicated execution, which exec masks generalize.
- [[Vectorization]] — Whole-function vectorizers face the same divergence problem on CPUs.
- [[Binary Lifting and Decompilation]] — Structuring recovered CFGs into readable source.
- [[Intermediate Representations]] — Structured versus unstructured IR design.
- [[Register Allocation]] — Structurization extends live ranges and adds copies.
- [[Code Layout]] — Block order after structurization.
- [[Compiler Testing and Fuzzing]] — CFG fleshing and SPIR-V structure bugs.
