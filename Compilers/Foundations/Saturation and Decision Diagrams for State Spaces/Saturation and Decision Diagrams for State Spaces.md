---
tags:
  - compilers
  - foundations
  - verification
  - model-checking
  - decision-diagrams
  - mdd
  - saturation
  - petri-nets
  - fixpoints
  - variable-ordering
status: complete
sources:
  - https://ntrs.nasa.gov/api/citations/20010022506/downloads/20010022506.pdf
  - https://link.springer.com/content/pdf/10.1007/3-540-36577-X_27.pdf
  - https://link.springer.com/content/pdf/10.1007/978-3-540-45069-6_4.pdf
  - https://link.springer.com/content/pdf/10.1007/11560548_13.pdf
  - https://www2.eecs.berkeley.edu/Pubs/TechRpts/1996/3122.html
  - https://www2.eecs.berkeley.edu/Pubs/TechRpts/1996/ERL-96-75.pdf
  - https://meddly.sourceforge.io/
  - https://asminer.github.io/meddly/all_releases.html
  - https://link.springer.com/content/pdf/10.1007/s10009-016-0433-2.pdf
  - https://sylvan.readthedocs.io/
  - https://ris.utwente.nl/ws/files/167913726/Dijk2019_Chapter_Multi_coreOn_The_FlySaturation.pdf
  - https://link.springer.com/content/pdf/10.1007/978-3-662-46681-0_61.pdf
  - https://www.lrde.epita.fr/wiki/Publications/hamez.09.fi
  - https://link.springer.com/content/pdf/10.1007/978-3-662-46681-0_20.pdf
  - https://ddd.lip6.fr/index.html
  - https://projects.laas.fr/tina/manuals/tedd.html
  - https://arxiv.org/pdf/1807.02973
  - https://web.eecs.umich.edu/~imarkov/pubs/conf/glsvlsi03-force.pdf
  - https://arxiv.org/pdf/1511.08678
  - https://link.springer.com/doi/10.1007/978-3-662-58381-4_4
  - https://iris.unito.it/bitstream/2318/1710943/4/TopNocVarOrder-rev2.pdf
  - https://iris.unito.it/bitstream/2318/1764225/1/Variable%20order%20metrics%20for%20decision%20diagrams%20in%20system%20verification%20-%20STTT.pdf
  - https://github.com/greatspn/SOURCES
  - https://mcc.lip6.fr/2025/results.php
  - https://mcc.lip6.fr/2026/
  - https://mcc.lip6.fr/2026/pdf/MCC-2026-results.pdf
  - https://arxiv.org/pdf/2602.03565
created: 2026-12-19
updated: 2026-12-25
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Levels, Local States and MDDs|Levels, Local States and MDDs]]
    - [[#Events, Locality and Product Form|Events, Locality and Product Form]]
    - [[#What Saturated Means|What Saturated Means]]
    - [[#Worked Example: One Token in a Ring of Three Places|Worked Example: One Token in a Ring of Three Places]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Saturation Algorithm|The Saturation Algorithm]]
    - [[#BFS, Chaining and Saturation Side by Side|BFS, Chaining and Saturation Side by Side]]
    - [[#Local State Spaces Found on the Fly|Local State Spaces Found on the Fly]]
    - [[#Beyond Reachability: CTL and General Relations|Beyond Reachability: CTL and General Relations]]
    - [[#Three Decision-Diagram Families|Three Decision-Diagram Families]]
    - [[#Variable Order: Sloan, FORCE and Friends|Variable Order: Sloan, FORCE and Friends]]
    - [[#Parallel Saturation|Parallel Saturation]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Saturation is a different order of firing events when building a reachable state space with decision diagrams. Instead of advancing every event one breadth-first step at a time, it closes each low level of the diagram under the events that live there before moving up. On concurrent systems with local events this keeps intermediate diagrams small, and it beat earlier symbolic generators by orders of magnitude.*

- **The setting.** A concurrent model (a Petri net, a set of processes) is split into $K$ submodels. A global state is a tuple of local states $(i_K, \dots, i_1)$, and a set of global states is stored as a **multi-valued decision diagram** (MDD) with one level per submodel ([Kam et al. 1996](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1996/3122.html)).
- **The key fact.** Most events touch only a few submodels. Call the highest level an event touches its **Top**. An MDD node at level $k$ is **saturated** when "it encodes a set of states that is a fixed point with respect to the firing of any event at its level or at a lower level" ([Ciardo, Lüttgen, Siminiceanu 2001](https://ntrs.nasa.gov/api/citations/20010022506/downloads/20010022506.pdf)).
- **The payoff.** Saturating bottom-up means the peak diagram is "often close to" the final one. The 2001 paper generated 1000 dining philosophers in under a second with 390 KB, 384 times faster than the previous MDD method. Two years later, against NuSMV, the authors reported "speed-up ratios over 100,000 and memory reduction ratios over 1,000" ([TACAS 2003](https://link.springer.com/content/pdf/10.1007/3-540-36577-X_27.pdf)).
- **The variants.** Meddly (MDDs, Iowa State) implements saturation directly; Sylvan stores states as **list decision diagrams** (LDDs) and runs saturation on many cores; libDDD and ITS-Tools use **hierarchical set decision diagrams** (SDDs) and get saturation by automatically rewriting the transition relation ([Hamez, Thierry-Mieg, Kordon 2009](https://www.lrde.epita.fr/wiki/Publications/hamez.09.fi)).
- **What matters most in practice.** The variable order. Sloan's sparse-matrix ordering cut peak nodes by factors of 1,000 to 10,000 on larger Model Checking Contest nets ([Meijer and van de Pol](https://arxiv.org/pdf/1511.08678)).
- **Where it is now, December 2026.** Decision-diagram tools still own the Model Checking Contest's StateSpace category. In 2025 tedd (TINA, SDD-based) took gold with 26,048 points and GreatSPN+red silver; in the 2026 edition in Hamburg tedd computed all 3,849 of its values correctly and was the only StateSpace tool given awards ([MCC 2025](https://mcc.lip6.fr/2025/results.php); [MCC 2026 results](https://mcc.lip6.fr/2026/pdf/MCC-2026-results.pdf)).

> Not the same "saturation" as [[E-Graphs and Equality Saturation|equality saturation]]. Both apply rules until nothing changes, but equality saturation grows an e-graph of equivalent programs, while this saturation grows a set of reachable states, level by level.

---

## ***The Problem***

---

*Breadth-first symbolic reachability on an asynchronous system builds huge intermediate decision diagrams, then shrinks them. The final set of states is often tiny as a diagram; the trip there is what runs out of memory.*

[[Symbolic Model Checking]] computes the reachable states as a least fixpoint: start from the initial states, add every successor, repeat until nothing changes. The classic version applies the whole next-state relation to the whole current set (or the newest frontier) in each iteration, which is a breadth-first search over sets.

For synchronous hardware, where every latch updates on every clock, that is natural. For asynchronous systems it fights the structure. In a Petri net or a set of interleaved processes, one transition moves a token between two or three places and leaves the rest of the state alone. Breadth-first order fires those local events in lockstep with distant ones, so each intermediate set is a slice of "states at distance exactly $d$" that has no reason to be regular. Regular sets compress well in a decision diagram; slices do not. The intermediate diagrams can grow far beyond the final one, and that peak, not the answer, sets the memory bill. The SDD saturation paper calls it the "peak effect" and notes that saturation "has empirically been shown to mostly avoid" it ([Hamez, Thierry-Mieg, Kordon](https://www.lrde.epita.fr/wiki/Publications/hamez.09.fi)).

A second problem is encoding. A state of a Petri net is a vector of token counts, and a process state is a program counter plus small variables. Forcing those into bits, as a [[Binary Decision Diagrams|BDD]] does, adds levels, hides the integer structure, and makes the transition relation a function over $2n$ Boolean variables. The saturation line of work keeps integers as integers and never builds the monolithic relation.

---

## ***Foundations***

---

*Four ideas: an MDD level per submodel, events with a small range of levels, a next-state function that factors into local pieces, and a precise notion of a node being "done" with respect to everything below it.*

### Levels, Local States and MDDs

*An MDD is a BDD whose variables take many values. Each submodel becomes one MDD level, and its local states are the values.*

Kam, Villa, Brayton and Sangiovanni-Vincentelli define the reduced ordered MDD the way Bryant defined the BDD: every nonterminal vertex is labeled by a multi-valued variable and has one child per value, variables follow a fixed total order, no vertex has all children equal, and no two vertices are isomorphic. With those rules, "for any multi-valued function F, there is a unique reduced ordered (up to isomorphism) MDD denoting F", so equality is a pointer check, exactly as for BDDs ([UCB/ERL M96/75](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1996/ERL-96-75.pdf)). Their package built MDDs on top of BDDs with a logarithmic or one-hot encoding of each variable; saturation tools instead store MDD nodes natively, with one child pointer per local state.

| Concept | Meaning here |
|---|---|
| Level $k \in \{1, \dots, K\}$ | submodel $k$; level $K$ is the root, level 1 is closest to the terminals |
| Local state $i_k \in \mathcal{S}_k$ | a value of variable $k$, numbered $0, 1, 2, \dots$ |
| Global state | $(i_K, \dots, i_1)$ |
| Set of global states | an MDD; a node at level $k$ with child $p[i_k]$ for each local state |
| $\mathcal{B}(p)$ | the set of sub-tuples $(i_k, \dots, i_1)$ that node $p$ encodes |

### Events, Locality and Product Form

*An event only reads and writes a few submodels, and its effect on the global state is the product of its effects on each submodel. That product structure is what lets saturation work one level at a time.*

The 2001 paper assumes the next-state function is partitioned by events, $\mathcal{N} = \bigcup_{e} \mathcal{N}_e$, and that each event has a product form: it changes each local state independently, so $\mathcal{N}_e$ is a cross-product of local functions, one per level ([ICASE report](https://ntrs.nasa.gov/api/citations/20010022506/downloads/20010022506.pdf)). Later papers write this as a Kronecker product of local 0/1 matrices:

$$
\mathbf{N}_e = \mathbf{N}_{K,e} \otimes \mathbf{N}_{K-1,e} \otimes \cdots \otimes \mathbf{N}_{1,e}, \qquad \mathbf{N} = \sum_{e} \mathbf{N}_e
$$

In plain English: event $e$ can move global state $\mathbf{i}$ to $\mathbf{j}$ exactly when every submodel can make its own local move $i_k \to j_k$ for $e$. A submodel that $e$ does not touch has the identity matrix as its factor. The CAV 2003 paper credits this "Kronecker encoding" with letting it "detect and exploit event locality" ([Ciardo and Siminiceanu](https://link.springer.com/content/pdf/10.1007/978-3-540-45069-6_4.pdf)), and the TACAS 2003 paper reports that the whole Kronecker representation stayed under 300 KB in every model except one ([Saturation Unbound](https://link.springer.com/content/pdf/10.1007/3-540-36577-X_27.pdf)).

**Locality.** For each event, let $\mathrm{Top}(e)$ and $\mathrm{Bot}(e)$ be the highest and lowest levels whose factor is not the identity (the 2001 paper writes First and Last). An event with $\mathrm{Top}(e) = \mathrm{Bot}(e) = k$ is a **local event**; all of them at one level can be merged into one macro-event. The **span** $\mathrm{Top}(e) - \mathrm{Bot}(e) + 1$ is how many levels the event touches, and the variable order decides it.

### What Saturated Means

*A node is saturated when nothing reachable by events living at or below its level is missing. Saturation builds the diagram so every node is saturated, bottom-up.*

Let $\mathcal{N}_{\le k} = \bigcup_{e : \mathrm{Top}(e) \le k} \mathcal{N}_e$ be all events that live entirely at level $k$ or below. A node $p$ at level $k$ is saturated when

$$
\mathcal{B}(p) = \mathcal{N}_{\le k}^{*}\big(\mathcal{B}(p)\big)
$$

where $\mathcal{N}^{*}$ means "apply any number of times, including zero". In plain English: firing any sequence of events that live at or below this node, starting from anything the node already holds, produces nothing new. Because saturation works bottom-up, when a node is saturated all its descendants already are ([ICASE report](https://ntrs.nasa.gov/api/citations/20010022506/downloads/20010022506.pdf)). When the root is saturated with respect to all events, the diagram holds exactly the reachable states.

This is a fixpoint of the same kind as in [[Dataflow Analysis]] and [[Abstract Interpretation]]: a monotone function on a finite lattice of sets, iterated to its least fixpoint. What saturation changes is not the answer but the **iteration order**, the same freedom a worklist solver uses when it picks which node to update next.

### Worked Example: One Token in a Ring of Three Places

*Three places in a ring hold one token. The example shows a lower level being closed under its own event before the root moves on.*

Places $p_3, p_2, p_1$ (top to bottom), one level each, local states 0 or 1 tokens. Transitions move the token around the ring:

| Event | Effect | Levels touched | Top |
|---|---|---|---|
| $t_3$ | $p_3 \to p_2$ | 3, 2 | 3 |
| $t_2$ | $p_2 \to p_1$ | 2, 1 | 2 |
| $t_1$ | $p_1 \to p_3$ | 3, 1 | 3 |

Initial state $(p_3,p_2,p_1) = (1,0,0)$. Saturation proceeds as follows:

1. Build the initial chain of nodes and saturate from the bottom. Level 1 has no event with Top 1. The level-2 node for $(p_2,p_1) = (0,0)$ has event $t_2$, which needs a token in $p_2$: not enabled. Both nodes are saturated as they are.
2. At the root (level 3), fire the Top-3 events. $t_3$ from $p_3 = 1$ creates a new level-2 node for $(1,0)$ under root branch $p_3 = 0$.
3. **Before continuing at the root, saturate that new node.** It sits at level 2, so fire $t_2$: $(1,0) \to (0,1)$. The node now encodes $\{(1,0), (0,1)\}$ and is saturated.
4. Back at the root, fire $t_1$ from branch $p_3 = 0$ with $p_1 = 1$: it gives $(1,0,0)$, already present. No root event adds anything. Done: three states.

Breadth-first search reaches the same three states in three image steps plus one step to detect the fixpoint, each step applying all three events to the frontier. On this toy the gain is nothing; on a net with thousands of places it is the difference between closing local behavior once, deep in the diagram, and rediscovering it in every global layer.

```mermaid
flowchart TD
    R["level 3: p3"] -- "1" --> A["level 2: p2 (0,0 only)"]
    R -- "0" --> B["level 2: p2 (saturated by t2)"]
    A -- "0" --> C["level 1: p1 = 0"]
    B -- "1" --> C
    B -- "0" --> D["level 1: p1 = 1"]
    C -- "0" --> T1(["1"])
    D -- "1" --> T1
```

The diagram is the final MDD: each root-to-terminal path is one reachable marking, $(1,0,0)$, $(0,1,0)$ and $(0,0,1)$.

---

## ***How We Got Here***

---

*From multi-valued decision diagrams in logic synthesis, to saturation at NASA's ICASE, to three families of tools that now meet every year at the Model Checking Contest.*

```mermaid
timeline
    1996 : Kam, Villa, Brayton, Sangiovanni-Vincentelli define reduced ordered MDDs (UCB/ERL M96/75)
    2001 : Ciardo, Lüttgen, Siminiceanu introduce saturation (ICASE report, TACAS 2001), implemented in SMART
    2003 : Saturation Unbound learns local state spaces on the fly (TACAS) and saturation-style EU for CTL (CAV)
         : FORCE variable-ordering heuristic (Aloul, Markov, Sakallah, GLSVLSI)
    2005 : Ciardo and Yu extend saturation to general relations with conjunctive and disjunctive partitioning (CHARME)
    2009 : Hamez, Thierry-Mieg, Kordon get automatic saturation from hierarchical SDDs (Fundamenta Informaticae)
    2010 : Meddly's first public release (Iowa State)
    2015 : ITS-Tools and Sylvan papers at TACAS; Sloan ordering for symbolic model checking (arXiv)
    2017 : Sylvan journal version with LDDs (STTT)
    2018 : Comparison of 18 variable-ordering algorithms for Petri-net MDDs (ToPNoC XIII); tedd counts markings through net reductions
    2019 : Multi-core on-the-fly saturation in Sylvan (TACAS)
    2025 : tedd wins the MCC StateSpace category
    2026 : MCC in Hamburg; tedd again the only StateSpace tool with awards
```

- **MDDs first.** The Berkeley report was aimed at logic synthesis and verification with multi-valued variables, and it implemented MDDs over BDDs ([Kam et al.](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1996/3122.html)).
- **Saturation, 2001.** Gianfranco Ciardo, Gerald Lüttgen and Radu Siminiceanu wrote it up as ICASE Report 2001-5 (NASA/CR-2001-210663), "to appear" at TACAS 2001, and built it into SMART, the Simulation and Markovian Analyzer for Reliability and Timing. Its baselines were earlier MDD generators, not BDDs: up to two orders of magnitude faster than the recursive approach (384x on 1000 dining philosophers) and up to one order faster than the forwarding approach (38x on a 50-slot ring) ([report](https://ntrs.nasa.gov/api/citations/20010022506/downloads/20010022506.pdf)).
- **2003, two extensions.** *Saturation Unbound* removed the need to know each submodel's local states in advance ([TACAS 2003](https://link.springer.com/content/pdf/10.1007/3-540-36577-X_27.pdf)). *Structural Symbolic CTL Model Checking of Asynchronous Systems* applied the same ideas to CTL's EU operator ([CAV 2003](https://link.springer.com/content/pdf/10.1007/978-3-540-45069-6_4.pdf)).
- **2005, general relations.** Ciardo and Yu dropped the product-form requirement so saturation "can now be applied to completely general asynchronous systems", generating a leader-election model with about $1.8 \times 10^{26}$ states in 145.6 s and 114.3 KB where SMV did not finish ([CHARME 2005](https://link.springer.com/content/pdf/10.1007/11560548_13.pdf)).
- **SDDs and automatic saturation.** The Paris group (LIP6, EPITA) put sets on the arcs of decision diagrams and wrote transitions as inductive homomorphisms, which the library can rewrite "to produce a saturation effect at runtime" with very limited user input ([2009](https://www.lrde.epita.fr/wiki/Publications/hamez.09.fi)). That became libDDD and ITS-Tools ([TACAS 2015](https://link.springer.com/content/pdf/10.1007/978-3-662-46681-0_20.pdf)).
- **Many cores.** Saturation "seems inherently sequential", and earlier parallel attempts gained little. Van Dijk, Meijer and van de Pol answered with Sylvan's work-stealing saturation over LDDs ([TACAS 2019](https://ris.utwente.nl/ws/files/167913726/Dijk2019_Chapter_Multi_coreOn_The_FlySaturation.pdf)).

---

## ***How It Works***

---

*The algorithm is two mutually recursive procedures over the diagram; the rest is about representation, learning the relation, ordering variables and spreading the work over cores.*

### The Saturation Algorithm

*Saturate a node by firing its level's events until nothing changes; whenever firing creates a new node lower down, saturate that node first.*

The 2001 algorithm has three main routines ([ICASE report](https://ntrs.nasa.gov/api/citations/20010022506/downloads/20010022506.pdf)):

| Routine | Job |
|---|---|
| `Generate(s)` | build the MDD for the initial state, saturating each node as it is created, bottom-up |
| `Saturate(k, p)` | repeatedly fire every event with $\mathrm{Top}(e) = k$ on node $p$ until no new states are added |
| `RecFire(e, l, q)` | fire event $e$ on node $q$ at level $l$ below the event's top; build the result node, **saturate it**, and return it |

The mutual recursion is the whole trick. `RecFire` never returns an unsaturated node, so `Saturate` at level $k$ only ever combines children that are already closed under everything below. A unique table keeps nodes canonical and operation caches stop repeated work, as in any [[Binary Decision Diagrams|BDD]] package.

In pseudo-code, close to the TACAS 2019 formulation ([van Dijk et al.](https://ris.utwente.nl/ws/files/167913726/Dijk2019_Chapter_Multi_coreOn_The_FlySaturation.pdf)), with events sorted by Top:

```text
saturate(S, level):
    if S is a terminal or no events remain: return S
    if cached(S, level): return cache
    if some events have Top == level:
        repeat
            S = saturate-children(S, level)          # close everything below first
            for each event e with Top(e) == level:
                S = S ∪ relprod(S, N_e)              # fire e; new children get saturated
        until S stops changing
    else:
        S = node(level, saturate(child) for each child)
    cache and return S
```

The 2001 paper's memory claim follows: since every stored node is closed under its own and lower events, the diagram never holds the irregular "frontier slices" that breadth-first search does, and "the peak memory requirements of our algorithm are often close to its final memory requirements" ([report](https://ntrs.nasa.gov/api/citations/20010022506/downloads/20010022506.pdf)).

### BFS, Chaining and Saturation Side by Side

*Three orders for the same fixpoint. Each one trades parallelism for smaller intermediate sets.*

| Strategy | One iteration | Intermediate diagrams | Parallelism |
|---|---|---|---|
| BFS | apply all events to the frontier, union the results | largest: exact distance layers | easiest: all events at once |
| Chaining | apply events one after another, each to the set the previous one produced | smaller: later events see earlier results in the same pass | less |
| Saturation | close each node under events at its level and below, bottom-up | smallest in the reported benchmarks | hardest |

LTSmin's measurements on Model Checking Contest Petri nets put chaining significantly ahead of parallel BFS and saturation significantly ahead of chaining (see [[Symbolic Model Checking]] for numbers). The TACAS 2019 paper also attributes part of its superlinear parallel speedups to "effects of saturation's chaining" ([van Dijk et al.](https://ris.utwente.nl/ws/files/167913726/Dijk2019_Chapter_Multi_coreOn_The_FlySaturation.pdf)).

### Local State Spaces Found on the Fly

*The original saturation needed each submodel's local states up front. Saturation Unbound discovers them during the search and only expands those proven reachable.*

Pre-generating each submodel's local states in isolation can fail (the local space may be unbounded although the global one is bounded) or waste effort on local states that never occur. Modellers used to add inhibitor arcs or complementary places just to keep local spaces finite, a fix the authors call "at best burdensome" and "at worst dangerous" because it can hide errors ([TACAS 2003](https://link.springer.com/content/pdf/10.1007/3-540-36577-X_27.pdf)).

*Saturation Unbound* "merges explicit local state-space discovery with symbolic global state-space generation". A local state is **confirmed** once some global firing actually reaches it; only then is it explored explicitly one step, adding rows to the sparse local matrices. Unconfirmed states form a small "rim" with little memory overhead. The cost over pre-generation was "at most 70%" in run time, and the method beat NuSMV by up to 100,000x in time: 200 dining philosophers in 0.15 s and 48 KB, against 18,129.3 s and 21,618 KB.

LTSmin and Sylvan take the same idea further for arbitrary languages: transition relations are **learned** during saturation by projecting the current set onto the slots an event reads and calling the language front end on the short projected states ([TACAS 2019](https://ris.utwente.nl/ws/files/167913726/Dijk2019_Chapter_Multi_coreOn_The_FlySaturation.pdf)).

### Beyond Reachability: CTL and General Relations

*Saturation helps least-fixpoint operators like EF and EU. Greatest fixpoints like EG are harder.*

For $\mathrm{E}[p \;\mathrm{U}\; q]$, Ciardo and Siminiceanu split events into **safe** ones (cannot leave $p \cup q$) and **unsafe** ones. Each outer iteration takes one breadth-first step over unsafe events, filtered to $p \cup q$, then saturates over safe events, which need no filtering. If every event is safe, as in $\mathrm{EF}\, q = \mathrm{E}[\mathit{true} \;\mathrm{U}\; q]$, one saturation suffices. The traditional EU was "up to 20 times slower" and ran out of memory on large models. Their saturation-based EG, built from forward and backward reachable sets, could be "pathologically poor", so the experiments used a traditional greatest-fixpoint EG with the Kronecker encoding instead ([CAV 2003](https://link.springer.com/content/pdf/10.1007/978-3-540-45069-6_4.pdf)). Fair-cycle detection for LTL has the same tension; see [[LTL Model Checking and Büchi Automata]].

Ciardo and Yu's 2005 algorithm handles relations that are not in product form by mixing conjunctive and disjunctive partitioning, which is what lets saturation run on models with arbitrary guards and assignments ([CHARME 2005](https://link.springer.com/content/pdf/10.1007/11560548_13.pdf)).

### Three Decision-Diagram Families

*All three store sets of integer vectors canonically. They differ in node shape and in how the transition relation is expressed.*

| Family | Node shape | Transition relation | Saturation | Main tools |
|---|---|---|---|---|
| **MDD** (multi-valued DD) | one child per local state | Kronecker or MDD-encoded relation ("MxD") per event | explicit algorithm | SMART, Meddly, GreatSPN's RGMEDD |
| **LDD** (list DD) | binary node: a value, a **down** edge to the next level, a **right** edge to the next larger value | LDD over read and write slots, learned on the fly | explicit, parallel | Sylvan, LTSmin |
| **SDD** (hierarchical set DD) | arcs labeled with sets, which are themselves DDs | inductive homomorphisms | automatic, by rewriting homomorphisms | libDDD, ITS-Tools, TINA's tedd |

- **MDDs in Meddly.** MEDDLY, the Multi-terminal and Edge-valued Decision Diagram LibrarY, is an LGPL C++ library from Iowa State. Its release log adds saturation prototypes for partitioned relations and on-the-fly saturation in 0.13 (2016), "various saturation improvements and extensions" in 0.15 (2018), and edge-valued EV+ and EV* forests for numeric functions ([release history](https://asminer.github.io/meddly/all_releases.html)).
- **LDDs in Sylvan.** An LDD is "a linked-list representation of quasi-reduced MDDs": values along right edges ascend, down never points to the 0 leaf, right never points to the 1 leaf. Missing values simply do not appear, which suits sparse integer domains, and every node is binary with a fixed size, which makes memory allocation easier. The price is more pointers. On the BEEM models, LDDs ran up to several orders of magnitude faster than BDDs in LTSmin: one model took 989 s with BDDs and 61 s with LDDs on one worker, 9.4 s with LDDs on 48 ([Sylvan, STTT 2017](https://link.springer.com/content/pdf/10.1007/s10009-016-0433-2.pdf)).
- **SDDs in libDDD.** Putting a whole sub-diagram on an arc lets the state representation mirror the model's composition, and "with a particular recursive folding SDD are able to offer solutions for symmetric systems in logarithmic complexity with respect to other DD" ([2009](https://www.lrde.epita.fr/wiki/Publications/hamez.09.fi); [ITS-Tools, TACAS 2015](https://link.springer.com/content/pdf/10.1007/978-3-662-46681-0_20.pdf)).

### Variable Order: Sloan, FORCE and Friends

*Locality depends on which submodel sits at which level. Good static orders come from sparse-matrix and placement heuristics applied to the event-variable incidence matrix.*

Write the model as a **dependency matrix**: rows are events, columns are variables (places), with a mark where an event reads or writes a variable. A good order puts each event's marks close together, which shrinks spans and keeps Tops low.

- **FORCE** (Aloul, Markov, Sakallah, GLSVLSI 2003) is one-dimensional force-directed placement. Treat variables as points on a line and events (originally CNF clauses) as hyperedges. Repeatedly move each variable to the average "center of gravity" of the hyperedges it belongs to, then re-sort, for about $c \log V$ rounds or until total span stops falling. Each round is linear plus a sort, so it "runs in near-linear time" ([paper](https://web.eecs.umich.edu/~imarkov/pubs/conf/glsvlsi03-force.pdf)).
- **Bandwidth reduction.** Meijer and van de Pol show event span is bounded by twice the matrix **bandwidth**, so orderings built for sparse linear solvers apply. Cuthill-McKee is a breadth-first traversal that targets bandwidth; **Sloan** targets profile and wavefront. Running Sloan on the total graph of the symmetrized matrix gave the best orders on 2015 MCC nets, in milliseconds with off-the-shelf libraries: "an improvement in peak nodes of factors 1000 to 10000, and time of factors 10 to 100" on larger cases ([arXiv 1511.08678](https://arxiv.org/pdf/1511.08678)). The same reverse Cuthill-McKee idea reorders matrices for fill-in in [[Incomplete Factorization Preconditioners on GPUs]].
- **The big comparison.** Amparore, Donatelli, Beccuti, Garbi and Miner ran 18 algorithms on 393 Petri-net instances. Sloan solved the most (331 instances for its SLO-16 variant), with Tovchigrechko/Noack and Force next; BFS and DFS orders were poor. Gradient-P, which uses P-semiflows ([[Petri Net Structural Reductions and Invariants#P-Semiflows and Place Invariants|place invariants]]), found the single best order most often ([ToPNoC XIII, 2018](https://link.springer.com/doi/10.1007/978-3-662-58381-4_4); [author copy](https://iris.unito.it/bitstream/2318/1710943/4/TopNocVarOrder-rev2.pdf)).
- **Predicting a good order.** Amparore, Donatelli and Ciardo tested 12 static metrics against final diagram size. The P-semiflow span metric (PSF) correlated best, average Spearman 0.798 on improved orders; bandwidth was always the worst; and none reached a very high correlation ([STTT, author copy](https://iris.unito.it/bitstream/2318/1764225/1/Variable%20order%20metrics%20for%20decision%20diagrams%20in%20system%20verification%20-%20STTT.pdf)).

tedd exposes these choices directly: `-order-auto` uses its built-in metric, and `-order-<spec>` picks dfs, bfs, rcm (reverse Cuthill-McKee), wrcm, struct and others, with a `force` modifier ([tedd manual](https://projects.laas.fr/tina/manuals/tedd.html)). Dynamic reordering, central for BDDs, is much less used here; see [[Binary Decision Diagrams]].

### Parallel Saturation

*The firing order that makes saturation small also makes it sequential. Sylvan parallelizes across independent children and lets threads learn relations without locks.*

Sylvan's version never updates nodes in place and calls the relational product as an ordinary library operation, so it stays "orthogonal to the specific decision diagram implementation". When the current level has no events, it recurses on the right and down children in parallel with Lace work stealing. Threads learn new transitions concurrently, merging them into the relation with compare-and-swap ([TACAS 2019](https://ris.utwente.nl/ws/files/167913726/Dijk2019_Chapter_Multi_coreOn_The_FlySaturation.pdf)).

| Setting (301 models, total time) | 1 worker | 16 workers | Speedup |
|---|---|---|---|
| Pre-learned, Sloan order | 932 s | 151 s | 6.2x |
| Pre-learned, Force order | 856 s | 180 s | 4.7x |
| On the fly, Sloan / Force | | | 5.9x / 7.9x |

The average per-model speedup at 16 workers was only 1.8x, because many small models get slower. Single-threaded, Meddly was faster on the Sloan-ordered models (572 s against 932 s) and Sylvan about twice as fast on the Force-ordered ones (856 s against 1,738 s).

---

## ***Where It Is Now***

---

*As of December 2026, decision diagrams with saturation-style iteration remain the strongest way to build and count whole state spaces of concurrent models, and the Model Checking Contest is where that is measured each year.*

- **Model Checking Contest 2026.** The sixteenth edition ran at Petri Nets 2026 in Hamburg in June 2026 ([MCC 2026](https://mcc.lip6.fr/2026/)). In StateSpace, tedd computed 3,849 values with all of them correct, ITS-Tools 3,522, TY 1,252 and petrivet 431 of 460 correct; tedd was the only tool named under the category's awards, with 5,490 computed values and 2,085 unique values ([results slides](https://mcc.lip6.fr/2026/pdf/MCC-2026-results.pdf)). Both tedd and ITS-Tools are built on set decision diagrams.
- **MCC 2025.** tedd ranked first in StateSpace with 26,048 points and GreatSPN+red second with 20,777; ITS-Tools and TINA.tedd both reported decision diagrams as their StateSpace technique ([MCC 2025](https://mcc.lip6.fr/2025/results.php)). GreatSPN's state-space engine is the decision-diagram checker RGMEDD ([GreatSPN sources](https://github.com/greatspn/SOURCES)).
- **Counting without enumerating.** The TINA team pairs tedd with [[Petri Net Structural Reductions and Invariants|Petri-net reductions]]: the reduced net's markings plus linear equations reconstruct the original's, and counts become lattice-point counts (the problem of [[Ehrhart Polynomials and Counting Integer Points]]). About 19% of MCC models were fully reducible, with speedups such as Kanban-1000 in 0.11 s against the MCC's best 240 s ([Berthomieu, Le Botlan, Dal Zilio, arXiv 1807.02973](https://arxiv.org/pdf/1807.02973)).
- **Libraries.** Meddly's dated release log runs through 0.17.7 on January 23, 2025, adding EV+ and EV* comparisons ([releases](https://asminer.github.io/meddly/all_releases.html)). Sylvan (BDDs, MTBDDs, LDDs) is documented at revision 0278500f, 2023 ([docs](https://sylvan.readthedocs.io/)). ITS-Tools' libDDD remains LGPL ([ddd.lip6.fr](https://ddd.lip6.fr/index.html)).
- **New representations.** Morard and Buchs (Geneva) encode markings as intervals of vectors rather than vectors of intervals, and implement CTL with "saturation and clustering principles derived from other symbolic model checking techniques"; the extended version of their Petri Nets 2024 paper appeared on arXiv in 2026 ([arXiv 2602.03565](https://arxiv.org/pdf/2602.03565)).
- **For hardware, not this.** Synchronous circuits lack the event locality saturation needs, and bit-level safety checking belongs to SAT methods such as IC3; see [[Symbolic Model Checking]].

---

## ***Trade-offs & Open Problems***

---

*Saturation is a bet on locality. When events are local and the order is good it wins by orders of magnitude; when either fails it is no better than breadth-first search and harder to parallelize.*

| Issue | What happens | Mitigation |
|---|---|---|
| No locality | if most events have Top near $K$, saturation degenerates to firing everything at the root | none in general; synchronous designs suit BDD or SAT methods better |
| Variable order | span and Tops depend on it; reported gains of 1,000x to 10,000x in peak nodes from Sloan | Sloan, FORCE, Gradient-P; metrics like PSF to choose |
| Predicting the order's quality | best static metric (PSF) correlates only around 0.8 with final size | run several heuristics, as tedd's `-order-auto` and MCC tools do |
| Unknown local state spaces | pre-generation can diverge or waste work | Saturation Unbound, at up to 70% time overhead; on-the-fly learning in LTSmin |
| Greatest fixpoints (EG, fair cycles) | saturation-based EG can be "pathologically poor" | traditional iteration with locality-aware encodings |
| Parallelism | the firing order is sequential; 1.8x average per model on 16 cores | work stealing over independent children, lock-free relation learning |
| Node representation | MDD nodes vary in size; LDDs add pointers; SDDs need hand-written homomorphisms | choose per model family |

Open questions in the sources: whether parallel saturation can scale on small models, and how to predict a good order reliably. Ciardo's question, quoted in the 2019 paper, still frames the first: "Parallel symbolic state-space exploration is difficult, but what is the alternative?"

---

## ***Resources***

---

*Primary papers first, then libraries and the contest that measures them.*

**Saturation**
- Ciardo, Lüttgen, Siminiceanu, [Saturation: An Efficient Iteration Strategy for Symbolic State-space Generation](https://ntrs.nasa.gov/api/citations/20010022506/downloads/20010022506.pdf), ICASE Report 2001-5 (TACAS 2001).
- Ciardo, Marmorstein, Siminiceanu, [Saturation Unbound](https://link.springer.com/content/pdf/10.1007/3-540-36577-X_27.pdf), TACAS 2003.
- Ciardo and Siminiceanu, [Structural Symbolic CTL Model Checking of Asynchronous Systems](https://link.springer.com/content/pdf/10.1007/978-3-540-45069-6_4.pdf), CAV 2003.
- Ciardo and Yu, [Saturation-Based Symbolic Reachability Analysis Using Conjunctive and Disjunctive Partitioning](https://link.springer.com/content/pdf/10.1007/11560548_13.pdf), CHARME 2005.
- van Dijk, Meijer, van de Pol, [Multi-core On-The-Fly Saturation](https://ris.utwente.nl/ws/files/167913726/Dijk2019_Chapter_Multi_coreOn_The_FlySaturation.pdf), TACAS 2019.

**Decision diagrams**
- Kam, Villa, Brayton, Sangiovanni-Vincentelli, [Multi-Valued Decision Diagrams for Logic Synthesis and Verification](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1996/ERL-96-75.pdf), UCB/ERL M96/75, 1996.
- van Dijk and van de Pol, [Sylvan: multi-core framework for decision diagrams](https://link.springer.com/content/pdf/10.1007/s10009-016-0433-2.pdf), STTT 2017; [Sylvan docs](https://sylvan.readthedocs.io/).
- Hamez, Thierry-Mieg, Kordon, [Building Efficient Model Checkers using Hierarchical Set Decision Diagrams and Automatic Saturation](https://www.lrde.epita.fr/wiki/Publications/hamez.09.fi), Fundamenta Informaticae 2009.
- Thierry-Mieg, [Symbolic Model-Checking Using ITS-Tools](https://link.springer.com/content/pdf/10.1007/978-3-662-46681-0_20.pdf), TACAS 2015; [ITS-Tools and libDDD](https://ddd.lip6.fr/index.html).
- [MEDDLY](https://meddly.sourceforge.io/) and its [release history](https://asminer.github.io/meddly/all_releases.html); [tedd manual](https://projects.laas.fr/tina/manuals/tedd.html); [GreatSPN sources](https://github.com/greatspn/SOURCES).

**Variable ordering**
- Aloul, Markov, Sakallah, [FORCE: A Fast and Easy-To-Implement Variable-Ordering Heuristic](https://web.eecs.umich.edu/~imarkov/pubs/conf/glsvlsi03-force.pdf), GLSVLSI 2003.
- Meijer and van de Pol, [Bandwidth and Wavefront Reduction for Static Variable Ordering in Symbolic Model Checking](https://arxiv.org/pdf/1511.08678), arXiv 2015.
- Amparore, Donatelli, Beccuti, Garbi, Miner, [Decision Diagrams for Petri Nets: A Comparison of Variable Ordering Algorithms](https://link.springer.com/doi/10.1007/978-3-662-58381-4_4), ToPNoC XIII, LNCS 11090, 2018 ([author copy](https://iris.unito.it/bitstream/2318/1710943/4/TopNocVarOrder-rev2.pdf)).
- Amparore, Donatelli, Ciardo, [Variable order metrics for decision diagrams in system verification](https://iris.unito.it/bitstream/2318/1764225/1/Variable%20order%20metrics%20for%20decision%20diagrams%20in%20system%20verification%20-%20STTT.pdf), STTT (author copy).

**Contest and recent work**
- Model Checking Contest [2025 results](https://mcc.lip6.fr/2025/results.php), [2026 page](https://mcc.lip6.fr/2026/) and [2026 results slides](https://mcc.lip6.fr/2026/pdf/MCC-2026-results.pdf).
- Berthomieu, Le Botlan, Dal Zilio, [Petri Net Reductions for Counting Markings](https://arxiv.org/pdf/1807.02973), arXiv 2018.
- Morard and Buchs, [Symbolic Model Checking using Intervals of Vectors](https://arxiv.org/pdf/2602.03565), arXiv 2026.
- LTSmin's PINS and LDD reachability: [TACAS 2015](https://link.springer.com/content/pdf/10.1007/978-3-662-46681-0_61.pdf).

---

## ***Related Notes***

---

*The model checking this serves, the data structures it builds on, and the fixpoint analyses that share its shape.*

- [[Superposition and Saturation Theorem Proving]]: the same word in theorem proving, where a set of clauses is closed under inference.
- [[Symbolic Model Checking]]: the image-based fixpoints, partitioned relations and BDD-versus-SAT story this note specializes.
- [[Binary Decision Diagrams]]: canonical form, Apply, unique tables, caches and dynamic reordering.
- [[LTL Model Checking and Büchi Automata]] (planned): fair-cycle detection, the greatest-fixpoint problem saturation handles poorly.
- [[Knowledge Compilation and Model Counting]] (planned): other canonical forms and counting.
- [[Petri Net Structural Reductions and Invariants]]: semiflows, structural reductions and reduction equations, the stage that runs before decision diagrams.
- [[Vector Addition Systems and Coverability]]: unbounded Petri nets, where no finite decision diagram holds the state space and coverability is the question.
- [[Partial Order Reduction]]: stubborn sets and DPOR, which exploit the same locality of interleaved events by exploring fewer orders rather than storing sets symbolically.
- [[Ehrhart Polynomials and Counting Integer Points]]: lattice-point counting, used to count markings after net reductions.
- [[E-Graphs and Equality Saturation]]: a different "saturation", over equivalent programs rather than states.
- [[Dataflow Analysis]] and [[Abstract Interpretation]]: least fixpoints over lattices, where worklist order plays the role firing order plays here.
- [[Formal Methods in Practice]]: explicit-state checking with TLC and the state explosion in distributed protocols.
- [[Incomplete Factorization Preconditioners on GPUs]]: reverse Cuthill-McKee reordering in its original sparse-matrix setting.
