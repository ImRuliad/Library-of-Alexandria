---
tags:
  - compilers
  - toolchains
  - hardware
  - eda
  - logic-synthesis
  - formal-verification
  - sat
  - eco
status: complete
sources:
  - https://www2.eecs.berkeley.edu/Pubs/TechRpts/1990/ERL-90-76.pdf
  - https://www.eecg.utoronto.ca/~veneris/tcad5.pdf
  - https://research.ibm.com/publications/deltasyn-an-efficient-logic-difference-optimizer-for-eco-synthesis
  - https://alcom.ee.ntu.edu.tw/assets/publications/iccad10-eco.pdf
  - https://past.date-conference.com/date15/files/proceedings/2012/pdffiles/12.6_1.pdf
  - https://unpaywall.org/10.1145%2F2429384.2429455
  - https://past.date-conference.com/date16/files/proceedings/2013/pdffiles/08.3_2.PDF
  - https://manuscript.isc.ac/Inventory/49/58092.htm
  - https://iccad-contest.org/2017/Problem_A/default.html
  - https://github.com/IDMIPPM/Functional_ECO
  - https://nianzelee.github.io/publication/2018-06-24-dac-2018
  - https://people.eecs.berkeley.edu/~alanmi/publications/other/dac19_eco.pdf
  - https://past.date-conference.com/proceedings-archive/2020/pdf/1064.pdf
  - https://past.date-conference.com/proceedings-archive/2020/pdf/1066.pdf
  - https://tsung-wei-huang.github.io/papers/cad-contest-iccad-21.pdf
  - https://www.iccad-contest.org/2025/History.html
  - https://par.nsf.gov/servlets/purl/10328882
  - https://my.eng.utah.edu/~kalla/ECE5740/partial-synthesis.pdf
  - https://hackage-content-origin.haskell.org/package/abcBridge-0.11/candidate/src/abc-build/src/sat/bmc/bmcEco.c
  - https://ersearch2.cvtisr.sk/vufind/SummonRecord/FETCH-LOGICAL-a179t-1d4a4e4d72e84bbd1334f325a0d90d86ed53ed8e3b99cf7e4cea26fd70c732303/UserComments?lng=de
  - https://arxiv.org/html/2604.14248
  - https://arxiv.org/abs/2608.03738
  - https://www.cadence.com/en_US/home/resources/datasheets/conformal-eco-designer-ds.html
  - https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/logic-equivalence-checking.html
  - https://origin-www.synopsys.com/implementation-and-signoff/signoff/formality-eco.html
  - https://blogs.sw.siemens.com/aprisa/2022/04/26/a-cure-for-eco-headaches-aprisa-automates-metal-eco/
created: 2026-12-18
updated: 2026-12-19
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Rectification Points and the Two Cofactors|Rectification Points and the Two Cofactors]]
    - [[#Worked Example: One Missing AND Gate|Worked Example: One Missing AND Gate]]
    - [[#Patch Support and Resource Cost|Patch Support and Resource Cost]]
    - [[#Several Targets at Once|Several Targets at Once]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Industrial Flow|The Industrial Flow]]
    - [[#Step 1: Finding Where to Cut|Step 1: Finding Where to Cut]]
    - [[#Step 2: Structural Matching (DeltaSyn and Friends)|Step 2: Structural Matching (DeltaSyn and Friends)]]
    - [[#Step 3: Functional Patches by Interpolation|Step 3: Functional Patches by Interpolation]]
    - [[#Step 4: Mapping Onto Spare Cells and Metal-Only Changes|Step 4: Mapping Onto Spare Cells and Metal-Only Changes]]
    - [[#Step 5: Proving the Patch|Step 5: Proving the Patch]]
    - [[#The Contest Problems|The Contest Problems]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*A functional ECO (engineering change order) fixes a finished, placed-and-routed netlist so that it matches a changed specification, while touching as little of it as possible. The tool finds where to cut the old circuit (rectification points), works out what new logic to put there (the patch), and proves the result equivalent to the new spec. It is the hardware version of hot-patching a binary instead of recompiling it.*

- **Why not just resynthesize?** Synthesis is not incremental. A one-line RTL change can reshuffle the whole netlist, undo weeks of timing closure, and, after tape-out, cost a full set of new masks. An ECO keeps everything except a small patch.
- **The core test.** If the old circuit with a net $t$ forced to 0 is wrong on some inputs and with $t$ forced to 1 is wrong on others, then a fix at $t$ exists exactly when those two input sets never overlap. The patch is any function that is 1 on the first set and 0 on the second ([Kalla's slides](https://my.eng.utah.edu/~kalla/ECE5740/partial-synthesis.pdf); [Wu et al.](https://alcom.ee.ntu.edu.tw/assets/publications/iccad10-eco.pdf)).
- **How patches are built.** Two families. Structural tools like IBM's DeltaSyn match the old and new netlists signal by signal and keep about 97% of the old logic ([ICCAD 2009](https://research.ibm.com/publications/deltasyn-an-efficient-logic-difference-optimizer-for-eco-synthesis)). Functional tools pose the two-copy SAT problem above and read the patch off the proof as a [[Craig Interpolation in Synthesis and Verification|Craig interpolant]] ([Wu et al.](https://alcom.ee.ntu.edu.tw/assets/publications/iccad10-eco.pdf)).
- **The real objective is cost, not just correctness.** Which existing signals feed the patch matters: some are cheap to tap, some are far away or timing-critical. The ICCAD 2017 contest, set by Cadence engineers, scored entries first on the summed weights of those signals ([problem page](https://iccad-contest.org/2017/Problem_A/default.html)).
- **After tape-out, logic must fit the spare cells.** Post-mask ECOs keep the transistor layers frozen and rewire only metal, using spare gates scattered during placement or metal-configurable gate-array cells ([Siemens Aprisa blog](https://blogs.sw.siemens.com/aprisa/2022/04/26/a-cure-for-eco-headaches-aprisa-automates-metal-eco/)).
- **Late 2026.** The commercial sign-off tools are Cadence's Conformal AI ECO and Synopsys's Formality ECO; both advertise patches several times smaller than earlier flows. Research is moving the ECO earlier (graph-diffing Google XLS IR, [arXiv 2604.14248](https://arxiv.org/html/2604.14248)) and making rectification-signal checks cheaper ([DAC 2025](https://ersearch2.cvtisr.sk/vufind/SummonRecord/FETCH-LOGICAL-a179t-1d4a4e4d72e84bbd1334f325a0d90d86ed53ed8e3b99cf7e4cea26fd70c732303/UserComments?lng=de)).

---

## ***The Problem***

---

*Chips are rarely finished when the spec stops changing. The question an ECO answers is: what is the smallest edit to an already-optimized netlist that makes it implement the new behaviour, without disturbing the timing, placement and routing that took weeks to reach?*

A typical late change looks harmless in RTL: a condition gains one more term, a mux select is inverted, a counter wraps one cycle earlier. Re-running the whole flow on the edited RTL gives a correct netlist, but a different one. Synthesis heuristics are chaotic: the new netlist renames and restructures logic far from the edit, so placement, clock-tree synthesis, routing and timing sign-off all have to be repeated. Ren et al. at IBM describe the goal as finding a small "logic delta" that can be placed by an incremental flow that keeps existing gates fixed ([DATE 2013](https://past.date-conference.com/date16/files/proceedings/2013/pdffiles/08.3_2.PDF)).

| When the change arrives | What may change | What the ECO must respect |
|---|---|---|
| Before placement (pre-layout) | Any gate in the netlist | Small diff, so reviews and LEC stay easy |
| After placement and routing (pre-mask) | New cells may be added | Minimal disturbance to timing closure |
| After tape-out (post-mask) | Only metal layers | Logic must be built from spare or gate-array cells already on the die |

Two things make this harder than ordinary synthesis.

- **The old circuit no longer looks like the RTL.** Synthesis merged, duplicated and restructured logic. The signal that "should" change may not exist as a single wire, which is why naive name matching fails and why [[Logic Equivalence Checking]] needs compare-point mapping in the first place.
- **There are many correct answers and most are bad.** Replacing the whole output cone with the newly synthesized logic is always correct and always useless. The tool has to find a small patch that taps signals which are cheap to reach.

This is close to what a compiler does with incremental compilation or binary patching: find the smallest unit that must change, prove the rest unchanged, and splice. The difference is that hardware has no function boundaries to recompile at; the "unit" must be discovered inside a flat gate network.

---

## ***Foundations***

---

*Everything rests on one observation about a single net: forcing it to 0 and forcing it to 1 shows exactly which inputs need which value. From that come the feasibility test, the range of valid patches, and the support-selection problem that real tools optimize.*

### Rectification Points and the Two Cofactors

Let $f(\vec{x})$ be the new (golden) specification and $g(\vec{x}, t)$ the old implementation, with an internal net $t$ cut loose and treated as a free input. Define the two miter cofactors:

$$
M_0(\vec{x}) = f(\vec{x}) \oplus g(\vec{x}, 0) \qquad M_1(\vec{x}) = f(\vec{x}) \oplus g(\vec{x}, 1)
$$

*In words:* $M_0$ is the set of input vectors where the circuit is wrong if $t$ is 0, so the patch must drive $t$ to 1 there. $M_1$ is where it is wrong with $t$ at 1, so the patch must drive 0 there.

$t$ is a valid **rectification point** if and only if

$$
M_0(\vec{x}) \wedge M_1(\vec{x}) \equiv 0
$$

*In words:* no input is wrong whichever value $t$ takes. If one is, no function at $t$ can fix it ([Kalla, "Partial Logic Synthesis" slides](https://my.eng.utah.edu/~kalla/ECE5740/partial-synthesis.pdf)).

Every valid patch $p(\vec{x})$ then lies between two bounds:

$$
M_0 \;\subseteq\; p \;\subseteq\; \neg M_1
$$

*In words:* $M_0$ is the patch's on-set, $M_1$ its off-set, and every other input is a don't-care. The smallest patch is $M_0$ itself, the largest is $\neg M_1$, and anything in between works. This is exactly the interval of an incompletely specified function from [[Don't-Cares and Boolean Relations]].

A primary output is always a valid rectification point: cutting it gives $M_0 = f$ and $M_1 = \neg f$, which never overlap, and the patch is the whole new output function. Wu et al. use this as the fallback when nothing smaller works ([ICCAD 2010 paper](https://alcom.ee.ntu.edu.tw/assets/publications/iccad10-eco.pdf)).

### Worked Example: One Missing AND Gate

Spec: 3-input majority, $f = ab + ac + bc$. The netlist has $n_1 = ab$, $n_2 = ac$, and a third term $t$ that was wired to $b$ alone (the designer meant $bc$). Output: $n_1 + n_2 + t$. Cut $t$:

| $a\,b\,c$ | $f$ | $g(t{=}0)$ | $g(t{=}1)$ | Needed at $t$ |
|---|---|---|---|---|
| 000 | 0 | 0 | 1 | 0 (off-set) |
| 001 | 0 | 0 | 1 | 0 |
| 010 | 0 | 0 | 1 | 0 |
| 011 | 1 | 0 | 1 | **1 (on-set)** |
| 100 | 0 | 0 | 1 | 0 |
| 101 | 1 | 1 | 1 | don't care |
| 110 | 1 | 1 | 1 | don't care |
| 111 | 1 | 1 | 1 | don't care |

- $M_0 = \{011\} = \bar{a}bc$ and $M_1 = \{000, 001, 010, 100\}$. They do not overlap, so $t$ is a rectification point.
- Valid patches include $\bar{a}bc$ (the on-set), $bc$, and $ab+ac+bc$ (the complement of the off-set). All three make the netlist equal to majority on all eight inputs.
- Now try a broken design where the output is $a + t$. At input $100$ the spec says 0 but $a=1$ forces the output to 1 whatever $t$ does, so $100$ is in both cofactors and no fix at $t$ exists. The tool must cut somewhere else.

All of the above was checked by brute-force enumeration in a short Python script (December 18 2026); see Resources.

### Patch Support and Resource Cost

The bounds above are functions of the primary inputs. A real patch must be built from signals that already exist in the old netlist, its **support** (the contest calls them base nodes). A support set $V$ works if the on-set and off-set stay apart when projected onto $V$: no two input vectors that look the same on $V$ may need different patch values.

Continuing the example, add one more existing signal, $n_3 = bc$, that some other output already computes. Candidate supports and their feasibility:

| Support $V$ | On-set seen on $V$ | Off-set overlaps? | Patch | Cost with $w(b){=}w(c){=}1,\ w(n_3){=}4$ | Cost with $w(b){=}w(c){=}5,\ w(n_3){=}1$ |
|---|---|---|---|---|---|
| $\{b\}$ | $b=1$ | Yes ($010$ also has $b=1$) | none | | |
| $\{b, c\}$ | $bc=11$ | No | new AND gate $b \wedge c$ | **2** | 10 |
| $\{n_3\}$ | $n_3=1$ | No | wire: $t = n_3$ | 4 | **1** |

The cheapest support flips with the weights. If $b$ and $c$ are nearby and slack-rich, a new AND gate wins. If they are far away and $n_3$ is next door, the patch is just a rewire. That is why the 2017 contest made the summed weight of base nodes the primary score and gate count only the tie-breaker ([problem page](https://iccad-contest.org/2017/Problem_A/default.html)). The weights stand for routing distance, timing slack and layer constraints that only the physical database knows.

Finding a minimum-weight support is itself a search: each candidate set costs a SAT call, which is why tools pre-filter candidates with random simulation before proving anything ([Wu et al.](https://alcom.ee.ntu.edu.tw/assets/publications/iccad10-eco.pdf)).

### Several Targets at Once

Real changes often need several cuts. With targets $t_1, \dots, t_k$ the question becomes: do there exist functions $p_1, \dots, p_k$, each over its own allowed support, that together make the circuit correct? Jiang, Kravets and Lee show this is a **DQBF** (dependency-quantified Boolean formula) in general, because each $p_i$ may see a different set of signals, and that combinational ECO with given rectification cones is NEXPTIME-complete. If all targets share one dependency set it drops to a 2QBF, which is PSPACE ([DATE 2020 survey](https://past.date-conference.com/proceedings-archive/2020/pdf/1064.pdf)).

Tang et al. made the multi-target case practical with a SAT reduction: rectifiability is a $\forall\vec{x}\,\exists\vec{t}$ condition, checked by growing a small set of cofactors that cover counterexamples, then building the patches one at a time as interpolants, each conditioned on the earlier ones ([DATE 2012](https://past.date-conference.com/date15/files/proceedings/2012/pdffiles/12.6_1.pdf)). The order matters: once $p_1$ is fixed, the don't-cares left for $p_2$ shrink.

---

## ***How We Got Here***

---

*ECO grew out of design debugging. Locating a bug in a netlist and fixing it are the same problem, so the field moved from fault diagnosis, to structural diffing at IBM, to SAT and interpolation from National Taiwan University and Berkeley, and then to cost-aware and multi-target formulations driven by Cadence-run contests.*

```mermaid
timeline
    title Functional ECO lineage
    1989 to 1999 : PRIAM and AutoFix, early functional rectification (cited in Kravets, Lee and Jiang, DAC 2019)
    2005 : SAT-based fault diagnosis with multiplexers on every line (Smith, Veneris et al., TCAD)
    2009 : DeltaSyn, structural logic-difference extraction at IBM (ICCAD)
    2010 : Interpolation-based ECO engine with error models (Wu, Yang, Huang, Jiang)
    2012 : Multi-patch generation by interpolation (DATE) ; ICCAD contest on minimal logic difference
    2013 : Match and Replace (TCAD) ; intuitive ECO with functional correspondences at IBM (DATE)
    2017 : ICCAD contest on resource-aware patch generation, set by Cadence engineers
    2018 : Efficient ECO patch functions (Dao et al., DAC) ; cost-aware multi-target rectification (Zhang and Jiang, DAC)
    2019 : Symbolic sampling for rectification search (Kravets, Lee, Jiang, DAC)
    2020 : DQBF complexity of ECO and learning from observed changes (DATE special session)
    2021 : ICCAD contest on functional ECO with behavioral change guidance (Cadence)
    2025 : Conformal AI ECO ; efficient rectification-signal validation (DAC)
    2026 : Graph-diff ECO for HLS IR (arXiv)
```

- **Incremental synthesis.** Watanabe and Brayton's 1990 Berkeley report rectifies a circuit after masks exist by attaching a least-cost network in front of the primary inputs (and after the outputs if needed); the allowed outputs form a Boolean relation computed with BDD image computation and then minimized exactly. It is also where [[Don't-Cares and Boolean Relations]] takes its adder-and-comparator Boolean relation example ([UCB/ERL M90/76](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1990/ERL-90-76.pdf)).
- **Debugging first.** (See [[SAT-Based Design Debugging]] for this line of work in depth.) Smith, Veneris, Ali and Viglas put a multiplexer on every line of the circuit, with a select variable choosing between the real value and a free one, copied the circuit once per failing test, and asked SAT for exactly $N$ active selects. The solutions are the sets of lines that could explain every failure. A binary adder tree kept the cardinality constraint to $O(n)$ clauses ([TCAD 2005](https://www.eecg.utoronto.ca/~veneris/tcad5.pdf)). Tang et al. use this encoding directly to locate errors before building patches ([DATE 2012](https://past.date-conference.com/date15/files/proceedings/2012/pdffiles/12.6_1.pdf)).
- **Structural diffing at IBM.** DeltaSyn (Krishnaswamy, Ren, Modi, Puri) found equivalent signals from the inputs forward, matched downstream logic from the outputs backward, and patched only the gap, keeping an average of 97% of the existing logic; a typical ECO on a 10K-gate design took about 200 seconds ([ICCAD 2009](https://research.ibm.com/publications/deltasyn-an-efficient-logic-difference-optimizer-for-eco-synthesis)).
- **Interpolation.** Wu, Yang, Huang and Jiang paired a library of small error models with an interpolation engine for everything else ([paper](https://alcom.ee.ntu.edu.tw/assets/publications/iccad10-eco.pdf)). The detail is in Step 3 below.
- **Contests.** The ICCAD CAD contest set ECO problems in 2012 (minimal logic difference), 2017 (resource-aware patch generation) and 2021 (functional ECO with behavioral change guidance) ([contest history](https://www.iccad-contest.org/2025/History.html)). The 2017 and 2021 problems came from Cadence engineers ([2017 page](https://iccad-contest.org/2017/Problem_A/default.html); [2021 contest overview](https://tsung-wei-huang.github.io/papers/cad-contest-iccad-21.pdf)), and the benchmarks they released shaped the next wave of papers, including Dao et al. and Zhang and Jiang at DAC 2018 ([publication record](https://nianzelee.github.io/publication/2018-06-24-dac-2018); [DATE 2020 survey](https://past.date-conference.com/proceedings-archive/2020/pdf/1064.pdf)).
- **Industrial cases go public.** Kravets (IBM), Jiang (NTU) and Riener (EPFL) described nine industrial ECO cases, one with a block instantiated 48 times and 40 outputs each, and released them as NAND2/INV netlists on Zenodo (doi 10.5281/zenodo.3588388) ([DATE 2020](https://past.date-conference.com/proceedings-archive/2020/pdf/1066.pdf)).

---

## ***How It Works***

---

*A production ECO is a pipeline: compare old and new, localize the difference, build the patch structurally where possible and functionally where not, map it to cells the layout can accept, and prove the result with LEC. Each stage trades completeness for speed.*

### The Industrial Flow

```mermaid
flowchart TD
    A[Old RTL + old netlist<br/>placed and routed] --> C
    B[New RTL] --> S[Quick synthesis<br/>of new RTL] --> C
    C[LEC: find non-equivalent<br/>compare points] --> D[Localize: candidate<br/>rectification points]
    D --> E{Structural match<br/>covers it?}
    E -- yes --> F[Reuse matched signals,<br/>patch the gap]
    E -- no --> G[Functional patch:<br/>two-copy SAT + interpolant]
    F --> H[Optimize patch,<br/>choose cheap support]
    G --> H
    H --> I{Post-mask?}
    I -- yes --> J[Map onto spare or<br/>gate-array cells, metal only]
    I -- no --> K[Insert new cells,<br/>incremental place and route]
    J --> L[Final LEC: patched netlist<br/>vs new RTL]
    K --> L
```

Cadence describes Conformal ECO Designer the same way: LEC at the start finds mismatched modules and logic cones, the tool computes and optimizes the logic change, writes an ECO netlist and optionally a script that edits the place-and-route database directly, and LEC at the end confirms it ([datasheet](https://www.cadence.com/en_US/home/resources/datasheets/conformal-eco-designer-ds.html)).

### Step 1: Finding Where to Cut

- **Fan-in intersection.** Run equivalence checking, collect the failing outputs, and intersect their transitive fan-in cones. Gates inside the intersection are the first candidates ([Kalla slides](https://my.eng.utah.edu/~kalla/ECE5740/partial-synthesis.pdf)).
- **Simulation-guided backtrace.** Wu et al. simulate failing vectors and trace back from the wrong outputs looking for a signal whose flip corrects them, preferring nodes near the inputs. Each candidate is screened with 100 to 500 batches of 64-bit random vectors before any SAT call ([paper](https://alcom.ee.ntu.edu.tw/assets/publications/iccad10-eco.pdf)).
- **SAT diagnosis.** The multiplexer encoding from the 2005 TCAD paper ([[SAT-Based Design Debugging]]) gives a complete list of single or double sites at the cost of one circuit copy per failing vector ([TCAD 2005](https://www.eecg.utoronto.ca/~veneris/tcad5.pdf)).
- **Pins, not just nets.** Kravets, Lee and Jiang treat gate input pins as rectification points, which matters when a net fans out to places that must keep the old value. They enumerate feasible pin sets symbolically over a sampled set of error vectors with BDDs, then validate each candidate with a resource-limited SAT call. On 11 IBM microprocessor ECO cases they report an average gate-count ratio of 0.17 against DeltaSyn (0.21 for nets), and the abstract reports patches about 5x smaller than a commercial tool's ([DAC 2019](https://people.eecs.berkeley.edu/~alanmi/publications/other/dac19_eco.pdf)).

### Step 2: Structural Matching (DeltaSyn and Friends)

Structural methods assume most of the old circuit is still right and look for the seam.

1. **Forward pass.** Starting from primary inputs, hash and sweep (as in SAT sweeping in [[Logic Equivalence Checking]]) to find signals in the new netlist that are functionally equal to signals in the old one. These form the input boundary of the change.
2. **Backward pass.** From the outputs, match downstream logic in both netlists that is isomorphic or Boolean-matched. This is the output boundary.
3. **Patch the gap.** Only the logic between the two boundaries is new ([DeltaSyn](https://research.ibm.com/publications/deltasyn-an-efficient-logic-difference-optimizer-for-eco-synthesis)).

The weakness is that synthesis may have restructured the logic near the change, so the boundaries end up far apart. IBM's 2013 follow-up seeds the matching with "functional correspondences": names preserved through synthesis, designer hints, and a greedy search over candidate pairs. Across 12 IBM microprocessor macros the logic delta shrank to about 6% of DeltaSyn's, and post-ECO worst negative slack improved 14% ([DATE 2013](https://past.date-conference.com/date16/files/proceedings/2013/pdffiles/08.3_2.PDF)). NTU's Match and Replace combines SAT sweeping with cut matching to find matches, then picks patches with equivalence checks and a linear-time heuristic ([TCAD 2013](https://manuscript.isc.ac/Inventory/49/58092.htm)).

### Step 3: Functional Patches by Interpolation

When matching does not close the gap, the tool solves for the patch directly.

- **Try cheap fixes first.** Wu et al.'s error-model library covers a missing or extra inverter, a gate input wired to the wrong signal, and a wrong gate type (AND, OR, XOR and two inverted-input variants). They insert multiplexers for each candidate modification, make the select signals the solver's first decisions, and read a minimal set of modifications from the proof core ([paper](https://alcom.ee.ntu.edu.tw/assets/publications/iccad10-eco.pdf)).
- **Otherwise interpolate.** Make two copies of the old network, one with the rectification signal at 0 and one at 1, both tied to the same patch inputs $V$, each paired with a copy of the spec. Copy 1 asserts "wrong with 0", copy 2 asserts "wrong with 1". If the conjunction is unsatisfiable, $V$ is a sufficient support, and the [[Craig Interpolation in Synthesis and Verification|interpolant]] over $V$ is a patch. This is the SAT version of the $M_0 \wedge M_1 = 0$ test, restricted to $V$.
- **Bound the damage.** If an interpolant exceeds a size limit, the tool falls back to the golden logic for that output. A 10% limit (relative to the swept circuit) gave the smallest patches on most of their 15 cases; 1% pushed most fixes onto primary outputs ([paper](https://alcom.ee.ntu.edu.tw/assets/publications/iccad10-eco.pdf)).
- **Results.** On the ten largest cases the hybrid was never worse than interpolation alone: 2 versus 6 nodes and 2 versus 8 on the two industrial designs, 122 versus 180 on s38417. In five of the ten, interpolation proof time was zero, meaning the error models solved the case alone ([paper](https://alcom.ee.ntu.edu.tw/assets/publications/iccad10-eco.pdf)).
- **Many targets.** Tang et al.'s joint interpolation produced patches averaging about 11% of the earlier multi-pass approach's size on ISCAS89 and ITC99 cases; on an SDRAM controller case, 6 cells against 47 ([DATE 2012](https://past.date-conference.com/date15/files/proceedings/2012/pdffiles/12.6_1.pdf)).
- **Enumeration instead of interpolation.** Berkeley ABC has an experimental ECO routine (`bmcEco.c`): it builds a miter of golden and old circuits with the old root replaced by a free input, then enumerates cubes over the divisors from SAT conflicts until the on-set is covered, reporting "no patch over these divisors" if the off-set check is satisfiable ([source](https://hackage-content-origin.haskell.org/package/abcBridge-0.11/candidate/src/abc-build/src/sat/bmc/bmcEco.c)). Cube enumeration gives a sum-of-products patch directly; interpolation gives a circuit shaped by the proof, which then needs [[Logic Synthesis with And-Inverter Graphs|AIG optimization]].
- **Arithmetic.** Bit-level methods struggle with multipliers. Rao, Ondricek, Kalla and Enescu model integer arithmetic circuits as polynomials over the rationals and compute multi-target patches with Gröbner bases; their don't-care-aware patch for a 16-bit multiplier with two targets had 114 gates against 823 for the greedy one, though Gröbner basis computation timed out on several larger cases ([ICCD 2021](https://par.nsf.gov/servlets/purl/10328882)).

### Step 4: Mapping Onto Spare Cells and Metal-Only Changes

Before masks are made, the patch is inserted as new cells and placed incrementally. After tape-out the transistor layers (front end of line) are frozen, so the patch has to be built from cells that are already on the die, by changing metal only.

- **Spare cells.** During placement, designers scatter spare buffers, inverters, NAND, NOR, mux, AOI gates and flops. An ECO routes wires to the spares it needs. Each spare has one fixed function and limited drive strength, which causes DRC and timing trouble at advanced nodes ([Siemens Aprisa blog](https://blogs.sw.siemens.com/aprisa/2022/04/26/a-cure-for-eco-headaches-aprisa-automates-metal-eco/)).
- **Gate-array cells.** Library vendors supply filler and decap cells whose function is set by their metal connections, so one filler can become an inverter or a buffer as needed. The tool maps each ECO cell to one or more nearby fillers by size, within a distance limit, and skips mappings that would break timing ([Siemens Aprisa blog](https://blogs.sw.siemens.com/aprisa/2022/04/26/a-cure-for-eco-headaches-aprisa-automates-metal-eco/)).
- **Logic and placement interact.** The patch must be technology-mapped onto whatever spares are close, so the cheapest Boolean patch is not always the cheapest physical one. Conformal ECO Designer's post-mask mode reads the layout (DEF, LEF, Liberty, SDC), maps ECO logic onto standard-cell and gate-array spares considering timing and location, and can recycle cells the patch freed ([datasheet](https://www.cadence.com/en_US/home/resources/datasheets/conformal-eco-designer-ds.html)). The academic line here (spare-cell selection, constant insertion, metal-configurable cells, ECO routing) is surveyed in the [DATE 2020 paper](https://past.date-conference.com/proceedings-archive/2020/pdf/1064.pdf).

In the worked example, the $\{b,c\}$ patch needs one AND gate (or a spare NAND2 plus INV); the $\{n_3\}$ patch needs no cell at all, only a new wire. Post-mask, that difference decides whether the fix is possible.

### Step 5: Proving the Patch

The ECO is only done when [[Logic Equivalence Checking]] proves the patched netlist equal to the new RTL. Conformal runs LEC at both ends of the flow ([datasheet](https://www.cadence.com/en_US/home/resources/datasheets/conformal-eco-designer-ds.html)), and the LEC note's flow table lists functional ECO as one of the netlist changes LEC must sign off. Two details make this harder than the first LEC:

- **Hand-written patches skip synthesis.** No synthesis tool vouches for them, so LEC is the only check.
- **Sequential changes.** If the change moves a register or retimes logic, compare points no longer line up one-to-one and the check needs the sequential techniques in [[Logic Equivalence Checking]] and [[Hardware Model Checking with IC3 and k-Induction]]. Sequential ECO under retiming and resynthesis is its own research thread (Lee et al., ICCAD 2017, cited in the [DATE 2020 survey](https://past.date-conference.com/proceedings-archive/2020/pdf/1064.pdf)).

### The Contest Problems

| Year | Problem | Inputs | Scored on |
|---|---|---|---|
| 2012 | Finding the minimal logic difference for functional ECO | Old netlist, newly synthesized netlist | Smallest patch ([abstract](https://unpaywall.org/10.1145%2F2429384.2429455)) |
| 2017 | Resource-aware patch generation (Cadence) | Old netlist F with floating target wires, new netlist G, weights on F's internal nodes | Correctness, then summed weight of base nodes, then patch gates, then runtime; 1800 s, single thread ([problem page](https://iccad-contest.org/2017/Problem_A/default.html)) |
| 2021 | Functional ECO with behavioral change guidance (Cadence) | Not described in the sources read | Not described in the sources read ([contest overview](https://tsung-wei-huang.github.io/papers/cad-contest-iccad-21.pdf)) |

In 2017 the target points were given, half the benchmarks needed a single fix and half several, and node weights stood in for physical cost; unlisted nodes counted as infinitely expensive ([problem page](https://iccad-contest.org/2017/Problem_A/default.html)). Some entries are public, for example a Python tool built around ABC's equivalence checking by Stempkovskiy, Telpukhov and Soloviev, described at MWENT 2018 ([GitHub](https://github.com/IDMIPPM/Functional_ECO)).

---

## ***Where It Is Now***

---

*As of December 2026, functional ECO is a mature sign-off step owned by the two big LEC vendors, with AI-labelled heuristics on top of SAT engines. Research is pushing the ECO earlier into high-level synthesis and making the expensive rectification checks cheaper; the 2026 "agentic ECO" work is about physical repair, not functional patching.*

- **Cadence Conformal AI ECO.** Part of Conformal AI Studio (launched March 2025, see [[Logic Equivalence Checking]]). Cadence says reinforcement learning chooses among several patch-generation algorithms to shrink patches, claims up to 10x faster runtime, and quotes MediaTek reporting 83% smaller "tactical" ECO patches and Renesas a 90% shrink on one ECO. These are vendor claims with no stated benchmark conditions ([product page](https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/logic-equivalence-checking.html), read December 18 2026).
- **Synopsys Formality ECO.** Advertises starting ECO generation as soon as the ECO RTL is ready, 10x faster turnaround with "Targeted Synthesis" and 5x smaller patches, without saying how the patches are built ([product page](https://origin-www.synopsys.com/implementation-and-signoff/signoff/formality-eco.html), read December 18 2026).
- **Physical implementation tools** automate the metal-only half: Siemens Aprisa maps ECO cells to gate-array fillers ([blog, April 2022](https://blogs.sw.siemens.com/aprisa/2022/04/26/a-cure-for-eco-headaches-aprisa-automates-metal-eco/)).
- **Cheaper rectification checks.** Tung, Hsu, Huang and Huang (NTU) at DAC 2025 target the first stage, validating candidate rectification signals efficiently for optimal patches. Only the opening of the abstract was readable ([record](https://ersearch2.cvtisr.sk/vufind/SummonRecord/FETCH-LOGICAL-a179t-1d4a4e4d72e84bbd1334f325a0d90d86ed53ed8e3b99cf7e4cea26fd70c732303/UserComments?lng=de)).
- **ECO before RTL.** Azadi, Kent (UNB), Rigge and Mahintorabi (Google) diff the original and revised Google XLS IR with exact graph edit distance, turn the edits into patches, and pin surviving nodes to their old pipeline stages so registers stay put. They report up to 95% structural reuse and 75 to 90% schedule preservation, but Conformal LEC found state mismatches on two designs and one did not finish verification ([arXiv 2604.14248](https://arxiv.org/html/2604.14248), 2026). This connects ECO to [[High-Level Synthesis from Functional Languages]]: if the HLS schedule is stable, the netlist ECO downstream is smaller.
- **Agentic physical ECO.** AgenticECO (Ren, Han, Shen, Jia, Fu, Yu and Ho, August 2026) uses an LLM agent to repair bond-level defects in routed 3D-IC layouts on the open-source TaiWei flow, fixing 7 of 9 cases against 2 for full reroute, with every accepted fix passing a structural equivalence check ([arXiv 2608.03738](https://arxiv.org/abs/2608.03738)). It is a timing and physical ECO, not a functional one, but it shows where "AI ECO" research is heading.
- **No open-source sign-off ECO.** Yosys, ABC and circt-lec give the equivalence-checking half ([[Logic Equivalence Checking]]); for patch generation there are research prototypes and contest entries but no maintained open flow that this run found.

---

## ***Trade-offs & Open Problems***

---

*Every ECO tool balances patch quality against runtime and completeness, and the cost that matters (physical) is only weakly visible to the logic algorithms that choose the patch.*

| Approach | Strength | Weakness |
|---|---|---|
| Structural matching (DeltaSyn style) | Fast; patches look like the designer's change; easy to review | Fails when synthesis restructured the region; patch can be far from minimal |
| Error-model search | Finds tiny fixes (one inverter, one rewire) with a proof of minimality | Only covers the modelled error kinds |
| Single-target interpolation | Complete for a given target and support; scales to large circuits | Patch shape follows the SAT proof, not the designer; needs resynthesis |
| Multi-target joint methods | Handles correlated changes that single fixes miss | Choosing targets and order is a search; the general problem is NEXPTIME-complete |
| Symbolic sampling (2019) | Searches rectification pin sets broadly, smaller patches on industrial cases | BDDs over samples; validation still needs SAT per candidate |
| Algebraic (Gröbner bases) | Handles arithmetic that defeats bit-level SAT | Basis computation blows up past small widths |

Open problems:

- **Physical cost inside the logic search.** Contest weights are a proxy. Real cost depends on which spares are near which nets after the patch is mapped, which the Boolean search does not see. Tools iterate between the two.
- **Which targets?** Most methods take targets as given (the 2017 contest supplied them) or pick them heuristically. Choosing targets is where structural hints, simulation and now learning are applied.
- **Patch shape.** Interpolants are correct but follow the solver's proof. Making them look like what an engineer would write, or forcing them to reuse chosen signals, is the same problem as constrained interpolation in [[Craig Interpolation in Synthesis and Verification]].
- **Sequential and hierarchical changes.** Retimed registers, changed state encodings, and changes that cross module boundaries break the one-to-one compare-point picture.
- **Learning from history.** Kravets, Jiang and Riener argue that observed past changes can guide new ones, and released industrial cases for that purpose ([DATE 2020](https://past.date-conference.com/proceedings-archive/2020/pdf/1066.pdf)). Vendor "AI ECO" claims are not yet backed by public benchmarks.

---

## ***Resources***

---

*Start with the DATE 2020 survey for the formal picture, the Wu et al. paper for the interpolation engine, and DeltaSyn for the structural side. The contest pages show what industry thinks the problem is.*

**Surveys and foundations**

- Yosinori Watanabe, Robert Brayton, [Incremental Synthesis for "Engineering Changes" (UCB/ERL M90/76, 1990)](https://www2.eecs.berkeley.edu/Pubs/TechRpts/1990/ERL-90-76.pdf).
- Jie-Hong R. Jiang, Victor N. Kravets, Nian-Ze Lee, [Engineering Change Order for Combinational and Sequential Design Rectification (DATE 2020)](https://past.date-conference.com/proceedings-archive/2020/pdf/1064.pdf).
- Victor N. Kravets, Jie-Hong R. Jiang, Heinz Riener, [Learning to Automate the Design Updates From Observed Engineering Changes in the Chip Development Cycle (DATE 2020)](https://past.date-conference.com/proceedings-archive/2020/pdf/1066.pdf).
- Priyank Kalla, [Partial Logic Synthesis: Synthesis of ECO and Rectification Functions (slides, University of Utah)](https://my.eng.utah.edu/~kalla/ECE5740/partial-synthesis.pdf).
- Alexander Smith, Andreas Veneris, Moayad Fahim Ali, Anastasios Viglas, [Fault Diagnosis and Logic Debugging Using Boolean Satisfiability (TCAD 2005)](https://www.eecg.utoronto.ca/~veneris/tcad5.pdf).

**Structural ECO**

- Smita Krishnaswamy, Haoxing Ren, Nilesh Modi, Ruchir Puri, [DeltaSyn: An Efficient Logic Difference Optimizer for ECO Synthesis (ICCAD 2009)](https://research.ibm.com/publications/deltasyn-an-efficient-logic-difference-optimizer-for-eco-synthesis).
- Haoxing Ren, Ruchir Puri, Lakshmi Reddy, Smita Krishnaswamy, Cindy Washburn, Joel Earl, Joachim Keinert, [Intuitive ECO Synthesis for High Performance Circuits (DATE 2013)](https://past.date-conference.com/date16/files/proceedings/2013/pdffiles/08.3_2.PDF).
- Shao-Lun Huang, Wei-Hsun Lin, Po-Kai Huang, Chung-Yang Huang, [Match and Replace: A Functional ECO Engine for Multierror Circuit Rectification (TCAD 2013)](https://manuscript.isc.ac/Inventory/49/58092.htm).

**Functional ECO**

- Bo-Han Wu, Chun-Ju Yang, Chung-Yang (Ric) Huang, Jie-Hong Roland Jiang, [A Robust Functional ECO Engine by SAT Proof Minimization and Interpolation Techniques](https://alcom.ee.ntu.edu.tw/assets/publications/iccad10-eco.pdf) (ICCAD 2010 per its file name; the paper's text does not state the venue).
- Kai-Fu Tang, Po-Kai Huang, Chun-Nan Chou, Chung-Yang (Ric) Huang, [Multi-Patch Generation for Multi-Error Logic Rectification by Interpolation with Cofactor Reduction (DATE 2012)](https://past.date-conference.com/date15/files/proceedings/2012/pdffiles/12.6_1.pdf).
- Ai Quoc Dao, Nian-Ze Lee, Li-Cheng Chen, Mark Po-Hung Lin, Jie-Hong R. Jiang, Alan Mishchenko, Robert K. Brayton, [Efficient Computation of ECO Patch Functions (DAC 2018)](https://nianzelee.github.io/publication/2018-06-24-dac-2018).
- Victor N. Kravets, Nian-Ze Lee, Jie-Hong R. Jiang, [Comprehensive Search for ECO Rectification Using Symbolic Sampling (DAC 2019)](https://people.eecs.berkeley.edu/~alanmi/publications/other/dac19_eco.pdf).
- Vikas Rao, Haden Ondricek, Priyank Kalla, Florian Enescu, [Rectification of Integer Arithmetic Circuits using Computer Algebra Techniques (ICCD 2021)](https://par.nsf.gov/servlets/purl/10328882).
- Tzu-Yu Tung, Yu-Ling Hsu, Shao-Lun Huang, Chung-Yang Ric Huang, [Efficient Rectification Signal Validation for Optimal Functional ECO Patch Generation (DAC 2025)](https://ersearch2.cvtisr.sk/vufind/SummonRecord/FETCH-LOGICAL-a179t-1d4a4e4d72e84bbd1334f325a0d90d86ed53ed8e3b99cf7e4cea26fd70c732303/UserComments?lng=de).
- Alan Mishchenko, [ABC `bmcEco.c`](https://hackage-content-origin.haskell.org/package/abcBridge-0.11/candidate/src/abc-build/src/sat/bmc/bmcEco.c) (read from a packaged copy of the ABC source).

**Contests**

- [ICCAD 2012 contest: minimal logic difference for functional ECO](https://unpaywall.org/10.1145%2F2429384.2429455).
- [ICCAD 2017 contest Problem A: resource-aware patch generation](https://iccad-contest.org/2017/Problem_A/default.html), and one public entry, [IDMIPPM Functional_ECO](https://github.com/IDMIPPM/Functional_ECO).
- [ICCAD 2021 contest overview](https://tsung-wei-huang.github.io/papers/cad-contest-iccad-21.pdf) and [contest history](https://www.iccad-contest.org/2025/History.html).

**Frontier**

- Alireza Azadi, Kenneth B. Kent, Paul Rigge, Ethan Mahintorabi, [Graph-Based ECO and Patch Generation for High-Level Synthesis (arXiv 2604.14248)](https://arxiv.org/html/2604.14248).
- Shuo Ren, Yaohui Han, Libo Shen, Zhiqiang Jia, Rongliang Fu, Bei Yu, Tsung-Yi Ho, [AgenticECO: An Agentic Framework for ECO on 3D Integrated Circuits (arXiv 2608.03738)](https://arxiv.org/abs/2608.03738).

**Tools**

- [Cadence Conformal ECO Designer datasheet](https://www.cadence.com/en_US/home/resources/datasheets/conformal-eco-designer-ds.html) and [Conformal AI Studio page](https://www.cadence.com/en_US/home/tools/digital-design-and-signoff/logic-equivalence-checking.html).
- [Synopsys Formality ECO](https://origin-www.synopsys.com/implementation-and-signoff/signoff/formality-eco.html).
- [Siemens Aprisa: automating metal ECO](https://blogs.sw.siemens.com/aprisa/2022/04/26/a-cure-for-eco-headaches-aprisa-automates-metal-eco/).

**Demos in this note.** The majority example (cofactors, the infeasible $a + t$ case, the three valid patches and the weighted support table) was checked by brute-force enumeration in a short pure-Python script (Python 3, December 18 2026). No SAT solver, ABC or commercial ECO tool was run: this environment cannot install them. The example and its weights are made up for illustration. Not confirmed from the sources read: the details of the 2021 contest problem, the methods inside Dao et al. and Zhang and Jiang (DAC 2018; only bibliographic records and citations were readable), and the 2017 contest winners.

---

## ***Related Notes***

---

*The theory ECO borrows, the checker that signs it off, and the synthesis it is trying not to rerun.*

- [[Craig Interpolation in Synthesis and Verification]]: how the patch is read off the two-copy SAT proof, and constrained interpolation for better-shaped patches.
- [[Don't-Cares and Boolean Relations]]: the on-set, off-set and don't-care interval every patch lives in, and the relation view of multi-target ECO.
- [[Logic Equivalence Checking]]: miters, SAT sweeping and compare points, used both to localize the change and to sign off the patch.
- [[Logic Synthesis with And-Inverter Graphs]]: the synthesis an ECO avoids rerunning, and the AIG optimization that cleans up raw patches.
- [[Exact Logic Synthesis]]: smallest-circuit search, the extreme end of minimizing a small patch.
- [[Hardware Model Checking with IC3 and k-Induction]]: the sequential reasoning needed when an ECO moves registers.
- [[Sequential Logic Optimization]]: retiming and register correspondence, which make sequential ECO hard.
- [[High-Level Synthesis from Functional Languages]]: where ECO is now being pushed upstream.
- [[Translation Validation]]: the compiler-side analogue of proving each change rather than the tool.
- [[Program Synthesis]]: Skolem functions and QBF synthesis, the general form of computing patch functions.
- [[SAT-Based Design Debugging]]: the localization step in depth, from the multiplexer encoding to unsat cores, MaxSAT and long-trace windowing.
- [[Minimal Unsatisfiable Subsets and Correction Sets]]: the MUS/MCS theory behind rectification-point search and MaxSAT localization.
- [[MaxSAT Algorithms]]: the optimization solvers that pick the cheapest set of rectification points.
