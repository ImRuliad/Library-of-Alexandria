---
tags:
  - compilers
  - backends
  - hardware
  - eda
  - logic-synthesis
  - and-inverter-graphs
  - technology-mapping
  - fpga
  - ml-for-eda
status: complete
sources:
  - https://www.cs.nthu.edu.tw/~tingting/AST/17.pdf
  - https://rd.springer.com/content/pdf/10.1007/978-3-642-14295-6_5.pdf
  - https://www.cecs.uci.edu/~papers/iccad06/papers/2D_2.pdf
  - https://people.eecs.berkeley.edu/~alanmi/publications/2024/tech24_resub.pdf
  - https://people.eecs.berkeley.edu/~alanmi/publications/2024/tcad24_orch.pdf
  - https://people.eecs.berkeley.edu/~brayton/publications/index.html
  - https://yosyshq.readthedocs.io/projects/yosys/en/latest/cmd/index_passes_techmap.html
  - https://yosyshq.readthedocs.io/projects/yosys/en/latest/cmd/index_techlibs_common.html
  - https://yosyshq.readthedocs.io/projects/yosys/en/0.45/using_yosys/synthesis/abc.html
  - https://mockturtle.readthedocs.io/en/latest/algorithms/lut_mapping.html
  - https://www.arxiv.org/pdf/2110.11292
  - https://openreview.net/pdf?id=0t1O8ziRZp
  - https://ieda.oscc.cc/res/papers/25-TODAES-ML4LS.pdf
  - https://personal.hkust-gz.edu.cn/yuzhema/papers/C35-DAC2024-E-Syn.pdf
  - https://tefantasy.github.io/docs/dac23_gpu_logic_resyn.pdf
  - https://past.date-conference.com/proceedings-archive/2026/DATA/214.pdf
  - https://arxiv.org/pdf/2607.23672
  - https://arxiv.org/abs/2604.15082
  - https://arxiv.org/pdf/2608.12751
  - https://www.iwls.org/iwls2026/
  - https://github.com/alanminko/iwls2026-ls-contest/
created: 2026-12-18
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The AIG as an IR|The AIG as an IR]]
    - [[#Cuts and Cut Functions|Cuts and Cut Functions]]
    - [[#NPN Classes|NPN Classes]]
    - [[#Fanout-Free Cones and DAG-Aware Gain|Fanout-Free Cones and DAG-Aware Gain]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Pipeline|The Pipeline]]
    - [[#Balancing|Balancing]]
    - [[#Rewriting|Rewriting]]
    - [[#Worked Example: One Rewrite|Worked Example: One Rewrite]]
    - [[#Refactoring and Resubstitution|Refactoring and Resubstitution]]
    - [[#Scripts: resyn2, dc2 and Orchestration|Scripts: resyn2, dc2 and Orchestration]]
    - [[#Structural Choices|Structural Choices]]
    - [[#Cut Enumeration|Cut Enumeration]]
    - [[#LUT Mapping|LUT Mapping]]
    - [[#Standard-Cell Mapping|Standard-Cell Mapping]]
    - [[#Inside Yosys: abc and abc9|Inside Yosys: abc and abc9]]
    - [[#ML-Guided Recipes and OpenABC-D|ML-Guided Recipes and OpenABC-D]]
    - [[#The Compiler Parallels|The Compiler Parallels]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Logic synthesis is the optimizing compiler of hardware: it turns a gate-level description into a smaller, faster network and then maps it onto the LUTs or standard cells of a real chip. Since the mid-2000s the open-source workhorse, Berkeley's ABC, has done almost all of this on one tiny IR, the and-inverter graph, using fast local rewrites applied many times.*

- **One IR.** An **and-inverter graph (AIG)** is a DAG of two-input ANDs whose edges may be negated. Structural hashing keeps at most one AND per pair of fanins ([Brayton & Mishchenko, CAV 2010](https://rd.springer.com/content/pdf/10.1007/978-3-642-14295-6_5.pdf)). It is the same IR that [[Logic Equivalence Checking]] uses to check the result.
- **Local rewrites, repeated.** ABC replaced SIS's algebraic flow with three cheap passes: **rewriting** (swap a 4-input cut for a precomputed better subgraph), **refactoring** (collapse a bigger cone and re-factor it) and **resubstitution** (re-express a node using nodes that already exist). Interleaved with **balancing**, they form scripts like `resyn2` ([Mishchenko et al., DAC 2006](https://www.cs.nthu.edu.tw/~tingting/AST/17.pdf)).
- **DAG-aware gain.** A rewrite counts as a win only if the nodes it frees, minus the nodes it adds, is positive, and logic already shared elsewhere counts as free. That one idea made rewriting both fast and good.
- **Mapping is covering.** Technology mapping enumerates **k-feasible cuts** of every node and picks a cover of LUTs or library cells, first for depth and then recovering area. It is [[Instruction Selection]] for gates.
- **In practice.** Yosys hands each module's logic to ABC. Its default LUT script is `strash; &get -n; &fraig -x; &put; scorr; dc2; dretime; strash; dch -f; if; mfs2; lutpack -S 1` ([Yosys docs, 0.72-dev](https://yosyshq.readthedocs.io/projects/yosys/en/latest/cmd/index_passes_techmap.html)).
- **Late 2026.** The open questions are which order to run the passes in (the hardware version of phase ordering), how to escape the greedy local minima, and how to run it all faster. Learned recipe search (ABC-RL, ICLR 2024), e-graphs (E-Syn, DAC 2024), GPU rewriting and transduction (DAC 2023, DATE 2026) and LLM agents that edit ABC's own source (2026 preprints) are all active.

---

## ***The Problem***

---

*The input to logic synthesis is correct but bloated, and the target hardware charges for every node and every level. Exact minimization is hopeless at scale, so the job is good heuristics that scale to millions of nodes.*

After RTL elaboration (from Verilog, or from an HLS tool such as those in [[High-Level Synthesis from Functional Languages]]), a design is a netlist of generic gates. It has redundant logic, long chains and structure that reflects how the source was written rather than what it computes. The synthesis tool must:

| Goal | Measured as | Why it matters |
|---|---|---|
| **Area** | AND nodes before mapping; LUT count or cell area after | Silicon cost, FPGA capacity |
| **Delay** | Logic levels before mapping; LUT depth or timed delay after | Clock frequency |
| **Power** | Switching activity times capacitance | Battery, heat |
| **Runtime** | Seconds to minutes on million-node designs | Designers rerun it all day |

Finding the smallest circuit for a function is [[Exact Logic Synthesis|exact synthesis]]. The 2024 Berkeley report notes it gives minimum circuits for any 5-input function but fails on many 6-input functions ([Mishchenko et al., Standardizing Boolean Transforms](https://people.eecs.berkeley.edu/~alanmi/publications/2024/tech24_resub.pdf)). Real designs have thousands of inputs. So synthesis uses exact answers only for tiny windows, and stitches them together with greedy local improvement.

The earlier answer, Berkeley's SIS (1987 to 1991), used algebraic factoring: iterated elimination, substitution, kerneling and don't-care simplification in scripts like `script.rugged`. It gave good results but often failed to finish on large designs ([CAV 2010](https://rd.springer.com/content/pdf/10.1007/978-3-642-14295-6_5.pdf)).

---

## ***Foundations***

---

*Four ideas carry the whole field: the AIG itself, cuts (small windows of the graph with a known function), NPN classes (so one precomputed answer serves many functions), and fanout-free cones (so a rewrite's real benefit is counted correctly).*

### The AIG as an IR

An AIG node is $n = \ell_1 \wedge \ell_2$, where each $\ell_i$ is a literal: another node or a primary input, possibly complemented. OR and XOR are built from ANDs and complements by De Morgan:

$$
a \vee b = \neg(\neg a \wedge \neg b), \qquad a \oplus b = \neg(\neg(a \wedge \neg b) \wedge \neg(\neg a \wedge b))
$$

*In plain English: an OR is one AND with all three edges negated, and an XOR takes three ANDs.*

ABC's design choices make the IR cheap ([CAV 2010](https://rd.springer.com/content/pdf/10.1007/978-3-642-14295-6_5.pdf)):

- **Structural hashing.** When a node is created, its ordered fanin pair is looked up in a hash table; an existing node is reused. This is hash-consing, the same idea as value numbering in [[Classic Optimizations]] and the GVN built into [[Sea of Nodes]].
- **Complemented edges.** Inverters are a bit on the edge, not nodes, so De Morgan moves are free.
- **Topological array.** Nodes sit in one array in topological order; fanouts are computed only on demand, which the authors report saves about 50% memory. A minimal package uses 8 bytes per object against "32 or more" in typical packages.
- **Registers.** In a sequential AIG, each flip-flop becomes an extra input/output pair, so combinational passes see only the logic between registers.

AIGs are not canonical. The CAV paper's Figure 1 shows one function as a 6-node, 4-level AIG and as a 7-node, 3-level AIG. That gap between equivalent graphs is exactly what synthesis searches.

### Cuts and Cut Functions

A **cut** of node $n$ is a set of nodes (its *leaves*) such that every path from a primary input to $n$ passes through a leaf. A cut is **$K$-feasible** if it has at most $K$ leaves. The **cut function** is $n$'s Boolean function in terms of the leaves ([DAC 2006](https://www.cs.nthu.edu.tw/~tingting/AST/17.pdf)). For $K \le 6$ the cut function fits in one 64-bit word as a truth table, so comparing and looking it up is a machine operation.

Cuts are the windows that every local pass works through: rewriting replaces a cut's cone, and mapping turns one chosen cut into one LUT.

### NPN Classes

Two functions are **NPN-equivalent** if one becomes the other by Negating inputs, Permuting inputs and Negating the output. Those moves are free in an AIG (edge bits and wiring), so one optimal subgraph per class serves every member. All 65,536 functions of 4 inputs fall into 222 NPN classes ([DAC 2006](https://www.cs.nthu.edu.tw/~tingting/AST/17.pdf)).

### Fanout-Free Cones and DAG-Aware Gain

Replacing a node's cone only frees the nodes used *by nothing else*. The **maximum fanout-free cone (MFFC)** of $n$ is the set of nodes whose every path to an output goes through $n$; deleting $n$ deletes exactly those. ABC computes this with reference counts: dereference the old cone and count nodes that drop to zero, reference the new one and count nodes that rise from zero ([DAC 2006](https://www.cs.nthu.edu.tw/~tingting/AST/17.pdf)):

$$
\text{gain} = \text{NodesSaved} - \text{NodesAdded}
$$

*In plain English: a rewrite pays off only by the nodes it actually frees, minus the ones it really creates. A new node that already exists in the hash table costs nothing.* This is what "DAG-aware" means, as opposed to tree-based methods that pretend each cone is private.

---

## ***How We Got Here***

---

*Multi-level synthesis started with algebraic factoring in MIS and SIS, ran into scale limits, and was rebuilt around AIGs at Berkeley in 2005 to 2007. Since then the core passes have changed slowly while research moved to pass ordering, parallel hardware and learned guidance.*

```mermaid
timeline
    title Logic synthesis on AIGs
    1987-1991 : SIS (after MIS), algebraic multi-level synthesis
    1994 : FlowMap, depth-optimal LUT mapping in polynomial time
    Early 2000s : AIGs with hashing at IBM (Kuehlmann et al.)
    2005 : Berkeley moves from MVSIS to ABC; structural choices
    2006 : DAG-aware rewriting; refactoring and resubstitution; factor cuts
    2007 : Priority cuts for LUT and sequential mapping
    2018-2021 : ML recipe search (DAC 2018, DRiLLS); OpenABC-D dataset
    2023-2024 : GPU resynthesis; E-Syn e-graphs; ABC-RL; orchestration
    2026 : GPU transduction (DATE); LLM agents editing ABC; IWLS area-delay contest
```

- **SIS and its limits.** SIS's scripts gave good results but SIS "often does not finish" on large designs, and it plateaued in the mid-1990s ([CAV 2010](https://rd.springer.com/content/pdf/10.1007/978-3-642-14295-6_5.pdf)).
- **Mapping theory first.** FlowMap (Cong and Ding, IEEE TCAD 1994) showed depth-optimal $K$-LUT mapping is polynomial. Its key bound, that a node's optimal depth is $p$ or $p+1$ where $p$ is the largest fanin depth, still drives modern mappers ([Chatterjee et al., Factor Cuts, ICCAD 2006](https://www.cecs.uci.edu/~papers/iccad06/papers/2D_2.pdf)).
- **The switch to ABC (2005).** Experiments with the multi-valued MVSIS system led Berkeley to binary AIGs; "in summer 2005" the group switched to ABC, keeping MVSIS's best features ([CAV 2010](https://rd.springer.com/content/pdf/10.1007/978-3-642-14295-6_5.pdf)).
- **The 2005 to 2007 papers.** Structural choices (ICCAD 2005), DAG-aware rewriting (DAC 2006), refactoring and resubstitution ("Scalable logic synthesis using a simple circuit structure", IWLS 2006), improved LUT mapping (FPGA 2006, TCAD 2007) and priority cuts (ICCAD 2007) ([Brayton publication list](https://people.eecs.berkeley.edu/~brayton/publications/index.html)). On the IWLS 2005 benchmarks, MVSIS was on average 24.5x slower than ABC's rewriting, and ABC still produced 6% smaller FPGA mappings (area ratio 0.94 vs 1.01) ([DAC 2006](https://www.cs.nthu.edu.tw/~tingting/AST/17.pdf)).
- **Open flows.** Yosys's generic `synth` script calls ABC by default for fine-grained optimization and mapping ([Yosys `synth`](https://yosyshq.readthedocs.io/projects/yosys/en/latest/cmd/index_techlibs_common.html)); verification grew in the same tool, which won two of three categories of the 2008 hardware model checking competition ([CAV 2010](https://rd.springer.com/content/pdf/10.1007/978-3-642-14295-6_5.pdf)).
- **Learning the order (2018 onward).** With the passes fixed, research turned to *which sequence* of them to run, using CNNs (Yu et al., DAC 2018), reinforcement learning (DRiLLS, 2020) and tree search, then datasets such as OpenABC-D ([ABC-RL, ICLR 2024](https://openreview.net/pdf?id=0t1O8ziRZp)).

---

## ***How It Works***

---

*A typical flow hashes the netlist into an AIG, cleans it with equivalence sweeping, alternates balancing and local rewrites until gains stall, adds structural choices, then maps onto LUTs or cells with cut enumeration and area recovery. Each step is a short, greedy pass over the graph.*

### The Pipeline

```mermaid
flowchart LR
    A[Gate netlist from Yosys] --> B[strash: build hashed AIG]
    B --> C[fraig / scorr: merge equivalent nodes]
    C --> D[balance + rewrite + refactor + resub, repeated]
    D --> E[dch: record structural choices]
    E --> F{Target}
    F -->|FPGA| G[if: K-LUT mapping with priority cuts]
    F -->|ASIC| H[&nf: standard-cell mapping]
    G --> I[mfs2: don't-care resynthesis, lutpack]
    H --> J[buffer / upsize / dnsize with timing]
    I --> K[Mapped netlist back to Yosys]
    J --> K
```

The node names on this diagram are ABC commands from the default scripts Yosys runs ([Yosys docs](https://yosyshq.readthedocs.io/projects/yosys/en/latest/cmd/index_passes_techmap.html)).

### Balancing

Balancing (`b`) reduces depth by algebraic tree-height reduction: a chain of ANDs $((a \wedge b) \wedge c) \wedge d$ becomes $(a \wedge b) \wedge (c \wedge d)$, which has two levels instead of three with the same three nodes ([DAC 2006](https://www.cs.nthu.edu.tw/~tingting/AST/17.pdf); [CAV 2010](https://rd.springer.com/content/pdf/10.1007/978-3-642-14295-6_5.pdf)). It is the hardware version of reassociation in [[Classic Optimizations]].

### Rewriting

Rewriting (`rw`) works node by node ([DAC 2006](https://www.cs.nthu.edu.tw/~tingting/AST/17.pdf)):

1. Enumerate all 4-feasible cuts of the node.
2. For each cut, compute its 16-bit truth table and find its NPN class.
3. Try each precomputed subgraph for that class, with the inputs permuted and negated to fit.
4. Compute the DAG-aware gain of swapping it in; keep the best.
5. If the best gain is positive (or zero, in the `rwz` variant), replace.

The library is small. Of the 222 NPN classes, about 100 appeared more than once as cut functions on the benchmarks and about 40 were found to help. All non-redundant subgraphs for those classes form one shared DAG of about 1,000 nodes, compiled into ABC as an integer array. Rewriting is restricted so it does not add logic levels. The first zero-cost pass cut nodes by 14% (12% without zero-cost moves), and a second pass added about 18% of the first pass's gain.

Zero-gain moves matter because they reshape the graph so that a later pass finds a real gain, much like a compiler's canonicalization pass enabling later folds. Since 2024, Berkeley describes `drw` as superseding the original `rewrite` ([Standardizing Boolean Transforms](https://people.eecs.berkeley.edu/~alanmi/publications/2024/tech24_resub.pdf)).

### Worked Example: One Rewrite

Take $f = (a \wedge b) \vee (a \wedge c)$, written the way an elaborator might emit it. Its truth table is `0xA8` (index $4c + 2b + a$). As an AIG (`!` is a complemented edge):

```text
before (3 ANDs, 3 levels)        after (2 ANDs, 2 levels)
n1 = a & b                       m1 = !b & !c        // = !(b | c)
n2 = a & c                       f  = a & !m1        // = a & (b | c)
n3 = !n1 & !n2
f  = !n3
```

The cuts of the root `n3`, merged from its fanins' cuts, are `{n3}`, `{n1,n2}`, `{a,c,n1}`, `{a,b,n2}` and `{a,b,c}`. Rewriting looks at `{a,b,c}`, finds the factored 2-node subgraph in the library, and computes the gain:

| Situation | NodesSaved | NodesAdded | Gain | Taken by |
|---|---|---|---|---|
| `n1`, `n2` used only by `n3` | 3 (`n1`, `n2`, `n3`) | 2 (`m1`, new root) | **+1** | `rw` |
| `n1` also feeds another output | 2 (`n2`, `n3`; `n1` survives) | 2 | **0** | only `rwz` |
| `!b & !c` already exists elsewhere | 3 | 1 (root only; `m1` is hashed) | **+2** | `rw` |

The last two rows are the DAG-aware part: the same local rewrite is worth +2, +1 or 0 depending on what the rest of the graph shares. The cut enumeration and the functional equivalence of both versions were checked with a short pure-Python script on December 18 2026; no ABC binary was run.

### Refactoring and Resubstitution

- **Refactoring (`rf`)** computes one large cut per node instead of all small ones, and resynthesizes that cone as a factored form, accepting the result if the DAG-aware gain is positive ([DAC 2006](https://www.cs.nthu.edu.tw/~tingting/AST/17.pdf)). It catches restructurings bigger than a 4-input window, where enumerating every cut would explode.
- **Resubstitution (`rs`)** re-expresses a node as a small function of *divisors*: other nodes already in the graph. If $n$ equals $d_1 \wedge \neg d_2$ for two existing nodes, the whole cone of $n$ can go. Don't-care-based resubstitution first picks a minimal set of divisors, then computes the function over them ([Standardizing Boolean Transforms](https://people.eecs.berkeley.edu/~alanmi/publications/2024/tech24_resub.pdf)). Divisors are found cheaply with bit-parallel simulation signatures (about 256 random patterns, one 64-bit word per counterexample batch) and confirmed with SAT, the same simulate-then-prove loop as SAT sweeping in [[Logic Equivalence Checking]].
- **Don't-care resynthesis** goes further: input combinations that can never reach or never affect a node (its don't-cares, see [[Don't-Cares and Boolean Relations]]) leave freedom to pick a simpler function. Yosys's LUT script runs ABC's `mfs2` after mapping for this. **Transduction** pushes this to its limit: it temporarily *adds* function-preserving wires, then removes redundant ones with don't-cares, which lets it climb out of local minima that area-only passes get stuck in ([Lin & Lin, DATE 2026](https://past.date-conference.com/proceedings-archive/2026/DATA/214.pdf)).

The 2024 Berkeley report sorts all of these into three families, exact synthesis, don't-care-based resubstitution and rewriting, and proposes a common input format (a PLA variant) and output format so solvers can be compared ([Standardizing Boolean Transforms](https://people.eecs.berkeley.edu/~alanmi/publications/2024/tech24_resub.pdf)).

### Scripts: resyn2, dc2 and Orchestration

The passes are greedy and each one's result changes what the next can find, so ABC ships fixed sequences. `resyn2`, defined in `abc.rc`, is ([DAC 2006](https://www.cs.nthu.edu.tw/~tingting/AST/17.pdf)):

```text
b; rw; rf; b; rw; rwz; b; rfz; rwz; b
```

Balancing appears five times because every rewrite can lengthen paths. `dc2`, another built-in ABC script, is the one Yosys's default flow uses. On MCNC benchmarks, `resyn2` gave standard-cell area 0.87 and delay 0.96 relative to the unoptimized circuits, against 0.91 and 1.10 for MVSIS's `mvsis.rugged`, which took 7.12x as long.

**Orchestration** questions the one-pass-per-traversal model. Instead of a full `rw` pass then a full `rf` pass, it evaluates rewrite, resubstitution and refactoring at *each* node and applies the best (or the first that helps, in a fixed order). On 104 designs, one orchestrated traversal removed up to 16.7% of nodes against 12.7% for the best stand-alone pass (`rw`); inside `resyn`-style flows it raised node reduction from 15.7% to 19.2%, at about 1.6x the runtime ([Li et al., DAG-aware Synthesis Orchestration](https://people.eecs.berkeley.edu/~alanmi/publications/2024/tcad24_orch.pdf)).

### Structural Choices

Every greedy rewrite throws away the old structure, and the mapper later sees only what survived: this is **structural bias**. ABC's answer is **choices**: run several scripts, then merge the results into one AIG where functionally equivalent nodes are linked into equivalence classes (`dch`). The mapper may pick its cut from any member of a class ([Chatterjee, Mishchenko et al., Reducing Structural Bias, ICCAD 2005](https://people.eecs.berkeley.edu/~brayton/publications/index.html); [CAV 2010](https://rd.springer.com/content/pdf/10.1007/978-3-642-14295-6_5.pdf)). A choice AIG is a small, bounded relative of an e-graph: see [[E-Graphs and Equality Saturation]].

### Cut Enumeration

Cuts are built bottom-up. The cut set of an AND node $n$ with fanins $n_1, n_2$ is its trivial cut plus every union of one cut from each fanin that stays within $K$ leaves ([Factor Cuts, ICCAD 2006](https://www.cecs.uci.edu/~papers/iccad06/papers/2D_2.pdf)):

$$
\Phi(n) = \{\{n\}\} \cup \{\, u \cup v \;:\; u \in \Phi(n_1),\; v \in \Phi(n_2),\; |u \cup v| \le K \,\}
$$

*In plain English: a cut of a node is either the node itself, or a cut of its left input glued to a cut of its right input, as long as the result has at most $K$ leaves.* Redundant cuts created by reconvergence are pruned with bit signatures. The total grows as $O(n^K)$, which is why full enumeration stops scaling past about 6 or 7 inputs. Factor cuts keep only a subset and expand the rest on demand: at $K=9$, partial factorization kept about 15% of cuts in under 10% of the time. **Priority cuts**, used by ABC's `if` mapper, go further and keep only a small, fixed number of the best cuts per node by the current cost, so the number of cuts no longer explodes ([Mishchenko et al., ICCAD 2007](https://people.eecs.berkeley.edu/~brayton/publications/index.html)). mockturtle's ABC-inspired mappers default to 8 cuts per node ([mockturtle docs](https://mockturtle.readthedocs.io/en/latest/algorithms/lut_mapping.html)).

### LUT Mapping

A $K$-input LUT implements *any* function of $K$ inputs, so every $K$-feasible cut is a valid LUT and mapping is pure covering:

1. **Depth pass (forward).** In topological order, give each node the arrival time of its best cut:
   $$\text{depth}(n) = \min_{c \in \Phi(n)} \Big(1 + \max_{\ell \in c} \text{depth}(\ell)\Big)$$
   *In plain English: a node's depth is one LUT more than the slowest leaf of its best cut.*
2. **Cover (backward).** From the outputs, take each required node's chosen cut as a LUT and recurse into its leaves ([Factor Cuts](https://www.cecs.uci.edu/~papers/iccad06/papers/2D_2.pdf)).
3. **Area recovery.** Re-choose cuts off the critical path to save LUTs without breaking the depth target. **Area flow** estimates a cut's area by sharing each node's cost among its fanouts; **exact local area** then measures the real number of LUTs a choice adds by referencing and dereferencing, as in DAG-aware rewriting. mockturtle's `&mf`-inspired mapper uses its first round for delay, then two area-flow rounds and one exact-area round by default ([mockturtle docs](https://mockturtle.readthedocs.io/en/latest/algorithms/lut_mapping.html)).

In the worked example above, with $K = 3$ the cut `{a,b,c}` of the root is feasible, so the whole function becomes one 3-LUT with truth table `0xA8`, whichever AIG structure was fed in. LUT mapping is less sensitive to small AIG differences than cell mapping, but bias still shows up on larger cones.

### Standard-Cell Mapping

ASIC libraries offer a fixed menu of gates (NAND2, AOI21, full adders), each with area and timing. Mapping becomes *matching*: for each cut, find library cells whose function matches the cut function up to NPN, then pick a cover that meets timing at least area. This is tree and DAG covering, the same family of algorithms as [[Instruction Selection]], with Boolean rather than syntactic matching. Yosys's default ASIC script uses ABC's `&nf` mapper on a choice AIG, and with timing constraints follows it with `buffer`, `upsize`, `dnsize` and `stime` ([Yosys docs](https://yosyshq.readthedocs.io/projects/yosys/en/latest/cmd/index_passes_techmap.html)).

### Inside Yosys: abc and abc9

Yosys does the coarse, word-level work itself, maps the result to single-bit gates, and calls ABC for fine-grained optimization and mapping. In the generic `synth` script, the fine stage runs `abc` (or `abc -lut k`) unless `-noabc` is given ([Yosys `synth`, 0.72-dev](https://yosyshq.readthedocs.io/projects/yosys/en/latest/cmd/index_techlibs_common.html)). The default scripts it passes ([Yosys `abc`](https://yosyshq.readthedocs.io/projects/yosys/en/latest/cmd/index_passes_techmap.html)):

| Target | Script after the common prefix `strash; &get -n; &fraig -x; &put; scorr; dc2; dretime; strash;` |
|---|---|
| Liberty / genlib cells | `&get -n; &dch -f; &nf {D}; &put` |
| One LUT size | `dch -f; if; mfs2; lutpack -S 1` |
| Mixed LUT sizes | `dch -f; if; mfs2` |
| `abc9` (whole script) | `&scorr; &sweep; &dc2; &dch -f -r; &ps; &if {W} {D} {R} -v; &mfs` |

Read the common prefix as a compiler pipeline: hash into an AIG, sweep equivalent nodes (`&fraig -x`, the LEC engine reused as an optimizer), merge sequentially equivalent signals (`scorr`), optimize (`dc2`), retime (`dretime`), rehash.

The plain `abc` pass uses a unit delay model: every LUT costs one unit. `abc9` "generally provides superior mapping quality" because it knows real LUT and flip-flop timing and can see through **boxes**: hard blocks such as carry chains (whiteboxes, whose insides ABC may optimize around) and DSPs (blackboxes). With `abc9 -dff`, flip-flops go into ABC too, allowing sequential optimization ([Yosys ABC guide](https://yosyshq.readthedocs.io/projects/yosys/en/0.45/using_yosys/synthesis/abc.html)).

### ML-Guided Recipes and OpenABC-D

If the passes are fixed, the remaining freedom is the **recipe**: the sequence of passes. This is phase ordering, covered for software in [[ML-Guided Optimization]].

- **OpenABC-D** (Chowdhury, Tan, Karri, Garg, 2021) ran 1,500 random 20-step recipes over balance, rewrite, refactor and resubstitution (with `-z` variants) on 29 open IPs, saving the AIG after every step: 870,000 labelled AIGs. Its benchmark task is predicting a recipe's QoR from the AIG and the recipe, with a GCN baseline ([arXiv 2110.11292](https://www.arxiv.org/pdf/2110.11292)).
- **ABC-RL** (ICLR 2024) searches 10-step recipes over 7 transforms (about $10^7$ recipes) with Monte Carlo tree search guided by a pretrained agent. It found that a pretrained agent can *hurt* on unfamiliar designs, so it measures how close a new netlist is to the training set and trusts the agent only that much. Result: about 25% geometric-mean area-delay-product reduction over `resyn2` on 20 test netlists, and 3.8x faster to equal QoR than prior methods ([ABC-RL](https://openreview.net/pdf?id=0t1O8ziRZp)).
- A 2025 TODAES survey splits the field into ML that predicts metrics for a classic engine and ML that replaces a heuristic outright, and notes that classic RL generalizes poorly and GNN-based RL struggles on large circuits ([Liu et al., TODAES 2025](https://ieda.oscc.cc/res/papers/25-TODAES-ML4LS.pdf)).
- **Cost mismatch.** AIG node count does not always track mapped area: in E-Syn's example, `rewrite` cut nodes from 20 to 17 while mapped area went up. E-Syn moves the AIG into an e-graph (via `egg`), saturates with Boolean rules and extracts with a learned technology-aware cost model, reporting about 15% delay or 6% area savings against an ABC baseline on ASAP7 ([E-Syn, DAC 2024](https://personal.hkust-gz.edu.cn/yuzhema/papers/C35-DAC2024-E-Syn.pdf)).

### The Compiler Parallels

| Logic synthesis | Software compiler |
|---|---|
| AIG with structural hashing | SSA IR with hash-consed value numbering ([[Sea of Nodes]]) |
| Balancing | Reassociation for instruction-level parallelism |
| Cut rewriting from a precomputed library | Peephole rules found by [[Superoptimization]] |
| Resubstitution | Common-subexpression reuse of an existing value |
| `rwz` zero-gain moves | Canonicalization that enables later folds |
| Structural choices | Keeping alternatives in an [[E-Graphs and Equality Saturation\|e-graph]] |
| Technology mapping | [[Instruction Selection]] by tree/DAG covering |
| Recipe search | Phase ordering in [[ML-Guided Optimization]] |
| `&fraig`, `cec` afterward | [[Translation Validation]] via [[Logic Equivalence Checking]] |

---

## ***Where It Is Now***

---

*As of December 2026, ABC remains the open engine under Yosys and much academic work, with its core passes largely unchanged since 2007. The new work is parallel hardware, Pareto (area versus delay) thinking, and LLM agents that tune flows or edit the synthesis tool itself.*

- **Yosys.** The documentation for Yosys 0.72-dev still sends combinational logic to ABC with the scripts above, and `abc9` is the timing-aware path for FPGA flows ([Yosys docs](https://yosyshq.readthedocs.io/projects/yosys/en/latest/cmd/index_passes_techmap.html), read Dec 2026).
- **GPU synthesis.** Liu and Young (DAC 2023) parallelized refactoring and balancing on GPUs by partitioning the AIG into disjoint fanout-free cones and relaxing the gain to a lower bound; their GPU `resyn2` ran 45.9x faster than ABC with about 0.3% more area and 1.8% better delay, though designs under about 30k nodes ran slower ([DAC 2023 paper](https://tefantasy.github.io/docs/dac23_gpu_logic_resyn.pdf)). At DATE 2026, Lin and Lin's GPU transduction was about 130x faster than ABC's `&transduction` on large IWLS 2022 benchmarks with slightly smaller AIGs, and a full GPU flow was about 87x faster than ABC's `&transtoch` at similar size ([DATE 2026](https://past.date-conference.com/proceedings-archive/2026/DATA/214.pdf)).
- **IWLS 2026 contest (May 2026, Hong Kong).** Teams synthesized AIGs for 100 multi-output truth tables, and for the first time were scored on the area/delay Pareto front (AND count versus levels) rather than one best circuit; ABC checked every submission for equivalence. A JetBrains, NUP, EPFL and MBZUAI team won with a score of 90.24 from 1,935 AIGs ([contest repo](https://github.com/alanminko/iwls2026-ls-contest/); [IWLS 2026](https://www.iwls.org/iwls2026/)).
- **LLM agents on the tool itself.** Yu and Ren's April 2026 preprint has LLM agents rewrite ABC's source across flow tuning, minimization and mapping, recompiling and checking QoR each cycle; the abstract gives no numbers ([arXiv 2604.15082](https://arxiv.org/abs/2604.15082)). TACO (Zhu, 2026) uses agents to read ABC and mockturtle source and draft lemmas that are then audited, proving some pass applications always idle: skipping them kept outputs bit-identical and cut runtime from 38.2 s to 34.0 s on 66 circuits, and its compressed operator set beat orchestration on 14 of 16 circuits ([arXiv 2607.23672](https://arxiv.org/pdf/2607.23672)).
- **LLM agents on commercial flows.** SynAct (CUHK, Aug 2026) loops an LLM agent over a commercial synthesis tool's timing reports, retrieving command docs and proposing commands; on 14 OpenCores designs in ASAP7 it reduced worst negative slack to 27% of the baseline, against 72% for a one-shot LLM script, at about 10x the baseline runtime and 139k tokens per design ([arXiv 2608.12751](https://arxiv.org/pdf/2608.12751)).
- **Beyond AND gates.** mockturtle also offers majority (MIG), XOR-AND (XAG) and XOR-majority (XMG) graphs with their own passes, which the TACO paper's operator set includes ([arXiv 2607.23672](https://arxiv.org/pdf/2607.23672)). The [[LLM-Driven High-Level Synthesis]] note shows ABC used as the area yardstick for HLS output.

---

## ***Trade-offs & Open Problems***

---

*Local, greedy and fast is the bargain that made AIG synthesis scale. Almost every open problem is a cost of that bargain: lost global structure, a node count that is only a proxy, a pass order nobody can prove right, and a long tail of runtime.*

- **Greedy and local.** Each pass sees a small window and keeps one result. Choices, orchestration, e-graphs and transduction are all attempts to delay or undo commitment, and each costs runtime.
- **Proxy cost.** AIG node count and level count are cheap stand-ins for mapped area and timed delay. E-Syn's 20-to-17-node rewrite that increased mapped area shows the gap ([E-Syn](https://personal.hkust-gz.edu.cn/yuzhema/papers/C35-DAC2024-E-Syn.pdf)).
- **Pass order.** Fixed scripts like `resyn2` are folklore tuned on old benchmarks. Learned recipes help per design but generalize poorly, and a pretrained agent can be worse than plain search on new designs ([ABC-RL](https://openreview.net/pdf?id=0t1O8ziRZp)).
- **Area versus delay.** Balancing and rewriting pull in different directions; the 2026 contest's switch to Pareto scoring admits there is no single best circuit.
- **Parallelism versus quality.** Sequential rewriting benefits from earlier rewrites on the same pass; GPU versions give some of that up and need large designs to pay off ([DAC 2023](https://tefantasy.github.io/docs/dac23_gpu_logic_resyn.pdf)).
- **Checking the optimizer.** Every pass must preserve function. Sequential passes such as `scorr` and `dretime` change state encoding, so they need sequential equivalence to check, which is harder ([[Logic Equivalence Checking]]). Agent-edited synthesis tools make that check the main line of defence.
- **Benchmarks.** Results are reported on MCNC, EPFL, ISCAS and IWLS 2005 suites; papers pick different subsets and baselines (E-Syn against "ABC", orchestration against `resyn`, ABC-RL against `resyn2`), so numbers across papers do not compare directly.

---

## ***Resources***

---

*Founding ABC papers first, then tools and docs, then ML and late-2026 work.*

**ABC and its algorithms**

- Alan Mishchenko, Satrajit Chatterjee and Robert Brayton, [DAG-Aware AIG Rewriting: A Fresh Look at Combinational Logic Synthesis (DAC 2006)](https://www.cs.nthu.edu.tw/~tingting/AST/17.pdf).
- Robert Brayton and Alan Mishchenko, [ABC: An Academic Industrial-Strength Verification Tool (CAV 2010)](https://rd.springer.com/content/pdf/10.1007/978-3-642-14295-6_5.pdf).
- Satrajit Chatterjee, Alan Mishchenko and Robert Brayton, [Factor Cuts (ICCAD 2006)](https://www.cecs.uci.edu/~papers/iccad06/papers/2D_2.pdf).
- Robert Brayton's [publication list](https://people.eecs.berkeley.edu/~brayton/publications/index.html) for Reducing Structural Bias in Technology Mapping (ICCAD 2005), Scalable Logic Synthesis Using a Simple Circuit Structure (IWLS 2006), Improvements to Technology Mapping for LUT-Based FPGAs (FPGA 2006, TCAD 2007) and Combinational and Sequential Mapping with Priority Cuts (ICCAD 2007).
- Alan Mishchenko, Yukio Miyasaka, John Wawrzynek and Robert Brayton, [Standardizing Boolean Transforms (Berkeley report, 2024)](https://people.eecs.berkeley.edu/~alanmi/publications/2024/tech24_resub.pdf).
- Yingjie Li, Mingju Liu, Haoxing Ren, Alan Mishchenko and Cunxi Yu, [DAG-aware Synthesis Orchestration](https://people.eecs.berkeley.edu/~alanmi/publications/2024/tcad24_orch.pdf).

**Tools and docs**

- YosysHQ, [technology-mapping passes including `abc` and `abc9`](https://yosyshq.readthedocs.io/projects/yosys/en/latest/cmd/index_passes_techmap.html), [generic `synth` script](https://yosyshq.readthedocs.io/projects/yosys/en/latest/cmd/index_techlibs_common.html) and [The ABC toolbox guide](https://yosyshq.readthedocs.io/projects/yosys/en/0.45/using_yosys/synthesis/abc.html).
- EPFL LSI, [mockturtle LUT mapping](https://mockturtle.readthedocs.io/en/latest/algorithms/lut_mapping.html).

**ML-guided synthesis**

- Animesh Basak Chowdhury, Benjamin Tan, Ramesh Karri and Siddharth Garg, [OpenABC-D (arXiv 2021)](https://www.arxiv.org/pdf/2110.11292).
- Animesh Basak Chowdhury, Marco Romanelli, Benjamin Tan, Ramesh Karri and Siddharth Garg, [Retrieval-Guided Reinforcement Learning for Boolean Circuit Minimization (ICLR 2024)](https://openreview.net/pdf?id=0t1O8ziRZp).
- Miao Liu et al., [A Survey of Machine Learning Approaches in Logic Synthesis (ACM TODAES 2025)](https://ieda.oscc.cc/res/papers/25-TODAES-ML4LS.pdf).
- Chen Chen, Guangyu Hu, Dongsheng Zuo, Cunxi Yu, Yuzhe Ma and Hongce Zhang, [E-Syn (DAC 2024)](https://personal.hkust-gz.edu.cn/yuzhema/papers/C35-DAC2024-E-Syn.pdf).

**Recent work (2023 to 2026)**

- Tianji Liu and Evangeline F. Y. Young, [Rethinking AIG Resynthesis in Parallel (DAC 2023)](https://tefantasy.github.io/docs/dac23_gpu_logic_resyn.pdf).
- Zhuofan Lin and Shiju Lin, [GPU-Accelerated Efficient Transduction for Logic Optimization (DATE 2026)](https://past.date-conference.com/proceedings-archive/2026/DATA/214.pdf).
- Cunxi Yu and Haoxing Ren, [Autonomous Evolution of EDA Tools: Multi-Agent Self-Evolved ABC (arXiv, Apr 2026)](https://arxiv.org/abs/2604.15082).
- Keren Zhu, [Rethinking Logic Optimization Operators (TACO, arXiv 2026)](https://arxiv.org/pdf/2607.23672).
- Fangzhou Liu et al., [SynAct (arXiv, Aug 2026)](https://arxiv.org/pdf/2608.12751).
- [IWLS 2026](https://www.iwls.org/iwls2026/) and its [programming contest](https://github.com/alanminko/iwls2026-ls-contest/).

**Demos in this note** are pen-and-paper worked examples, checked with a short pure-Python script (Python 3, December 18 2026). No synthesis tools were run: this environment can't install ABC or Yosys.

---

## ***Related Notes***

---

*The checker that verifies this compiler, the software ideas it mirrors, and the hardware flows that feed it.*

- [[Logic Equivalence Checking]]: checks synthesis output on the same AIG IR, with the same simulate-then-SAT engine reused here as `&fraig`.
- [[Hardware Model Checking with IC3 and k-Induction]]: the sequential side of ABC (`scorr`, `pdr`).
- [[Instruction Selection]]: tree and DAG covering, the software twin of technology mapping.
- [[E-Graphs and Equality Saturation]]: the general form of structural choices, used directly by E-Syn.
- [[Exact Logic Synthesis]]: provably minimum circuits for small functions, the yardstick for these heuristics and the source of precomputed rewriting libraries (ABC's own 4-input library is described as non-redundant, not proven minimum).
- [[Superoptimization]] and [[Program Synthesis]]: the software versions of searching for the smallest program.
- [[Don't-Cares and Boolean Relations]]: how `mfs`/`mfs2` compute care sets in windows with simulation and SAT, and why multi-output relations beat per-node don't-cares.
- [[Craig Interpolation in Synthesis and Verification]]: how resubstitution reads a node's new function out of a SAT proof, and why raw interpolants need resynthesis.
- [[Functional ECO and Patch Generation]]: what designers do instead of rerunning this flow after a late spec change, and how raw patches get cleaned up by the same AIG passes.
- [[ML-Guided Optimization]]: phase ordering and learned heuristics in software compilers.
- [[Classic Optimizations]] and [[Sea of Nodes]]: value numbering and hash-consed IRs.
- [[LLM-Generated RTL]]: RTL rewriting for PPA, and LLM benchmarks checked with Yosys and ABC.
- [[High-Level Synthesis from Functional Languages]], [[LLM-Driven High-Level Synthesis]] and [[Dynamically Scheduled HLS and Elastic Circuits]]: the flows that produce the RTL this note optimizes.
- [[HLS Design Space Exploration]]: the same search-over-knobs problem one level up.
- [[MLIR]]: CIRCT's hardware dialects, another compiler stack for RTL.
- [[CRC and GF(2) Code Generation]]: finding the fewest XOR gates for a linear function, with and without cancellation.
