---
tags:
  - gpu-programming
  - foundations
  - bit-masks
  - graph-algorithms
  - collision-detection
  - robotics
aliases:
  - Biclique Cover
  - Bipartite Dimension
  - Mask Compilation
  - Collision Mask Compiler
  - Boolean Rank
status: complete
sources:
  - https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/mujoco/collision_masks.py
  - https://newton-physics.github.io/newton/latest/solvers/mujoco.html
  - https://newton-physics.github.io/newton/latest/concepts/collisions.html
  - https://raw.githubusercontent.com/newton-physics/newton/main/CHANGELOG.md
  - https://mujoco.readthedocs.io/en/3.11.0/computation/index.html
  - https://raw.githubusercontent.com/google-deepmind/mujoco_menagerie/main/unitree_g1/g1.xml
  - https://raw.githubusercontent.com/google-deepmind/mujoco_menagerie/main/shadow_hand/right_hand.xml
  - https://github.com/urrsk/universal_robot/blob/2acca6623cac26553a3cebdb2932305938165a51/ur20_moveit_config/config/ur20.srdf
  - https://arxiv.org/pdf/2601.13900
  - https://arxiv.org/pdf/2302.12775
  - https://www.ac.tuwien.ac.at/files/pub/FleischnerMujuniPaulusmaSzeider09.pdf
  - https://drops.dagstuhl.de/opus/volltexte/2017/6929/pdf/LIPIcs-IPEC-2016-11.pdf
  - https://en.wikipedia.org/wiki/Bipartite_dimension
  - https://geometry.stanford.edu/lgl_2024/papers/ehmrst-fehmrmp-08/ehmrst-fehmrmp-08.pdf
  - https://arxiv.org/html/2407.15278v1
  - https://patents.justia.com/patent/20240116179
  - https://www.iccs-meeting.org/archive/iccs2025/papers/159040245.pdf
  - https://github.com/Funatiq/cuBool
  - https://arxiv.org/html/2401.05039v2
  - https://docs.rs/boxdd-sys/0.3.0/boxdd_sys/ffi/struct.b2Filter.html
  - https://idanarye.github.io/bevy-tnua/rapier2d/geometry/struct.InteractionGroups.html
  - https://jrouwe.github.io/JoltPhysics/class_object_layer_pair_filter_mask.html
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#One Bit Is One Block|One Bit Is One Block]]
    - [[#A Mask Is a Pattern with Wildcards|A Mask Is a Pattern with Wildcards]]
    - [[#How Many Bits Are Needed|How Many Bits Are Needed]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Step 1 - Shrink the Graph|Step 1: Shrink the Graph]]
    - [[#Step 2 - Propose Blocks and Pick Greedily|Step 2: Propose Blocks and Pick Greedily]]
    - [[#What Newton's Compiler Does|What Newton's Compiler Does]]
    - [[#Bits Needed by Real Robots|Bits Needed by Real Robots]]
    - [[#Chains with a Gray Code|Chains with a Gray Code]]
    - [[#Exact Solvers|Exact Solvers]]
    - [[#The GPU Side|The GPU Side]]
    - [[#When It Does Not Fit|When It Does Not Fit]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Physics engines often ask for collision rules as two 32-bit numbers per shape. Turning a list of allowed pairs into those numbers is a graph covering problem. It is hard in theory and usually easy for robots, if the compiler looks for the right patterns.*

- **One bit is one block of pairs.** Everything that carries the bit on one side collides with everything that carries it on the other. The compiler has to cover exactly the allowed pairs with at most 32 such blocks, called bicliques.
- **Robots need few bits.** This note compiled two public robot models. The Unitree G1 humanoid (36 collision shapes) and the Shadow Hand (38) each fit in **5 bits**.
- **Simple candidate lists miss that.** Newton's compiler tries group blocks and one star per shape. With this note's copy of those candidates, G1 took 31 or 34 bits, depending on whether shapes of the same body count as excluded. Two extra objects were enough to overflow 32 bits in the better case.
- **A chain needs only a logarithm.** For $n$ links where only neighbors are excluded, $\lceil \log_2(n-1) \rceil$ bits suffice. A Gray code gives them in four lines.
- **Many separate pairs are the hard case.** 33 pairs that may only touch their own partner need 33 bits. That is why 33 stacked worlds can never be kept apart by masks.
- **Tell the compiler what it can ignore.** Pairs that another rule already removes, such as body-wide excludes, are free to be covered. For G1 that brings 5 bits down to 1.

## ***The Problem***
---
*You know which pairs may collide. The engine wants two integers per shape. Between them sits a compiler that can fail.*

MuJoCo gives every shape ("geom") a `contype` and a `conaffinity`. A pair passes the filter if the `contype` of one and the `conaffinity` of the other share a bit, in either direction ([docs](https://mujoco.readthedocs.io/en/3.11.0/computation/index.html)):

```cuda
__device__ bool mayCollide(unsigned typeA, unsigned affA, unsigned typeB, unsigned affB) {
  return ((typeA & affB) | (typeB & affA)) != 0;
}
```

- **Inputs:** the two integers of shape A and the two of shape B.
- **Work:** two ANDs and one OR. There is no search and no branch, so it suits a kernel.
- **Size:** 8 bytes per shape, shared by all worlds.

The rules rarely start in this form. A robot file says "neighboring links do not collide". A scene builder keeps groups and a list of excluded pairs ([[Contact Filtering on GPUs]]). Someone has to translate.

**What goes wrong:**

| Mistake | Result |
|---|---|
| A forbidden pair gets a common bit | The arm fights its own elbow |
| An allowed pair gets none | Objects pass through each other, with no error |
| More than 32 bits needed | The compiler needs another plan |

So the goal is exact: every allowed pair covered and no forbidden pair touched, in 32 bits or fewer.

## ***Foundations***
---
*Three views of the same thing help. A bit is a block of pairs, a mask is a pattern with wildcards, and simple counting shows what 32 bits can never do.*

### One Bit Is One Block

Draw a graph with one node per shape and an edge for each allowed pair. Take one bit. Call $A$ the set of shapes that have it in `contype`, and $B$ the set that have it in `conaffinity`. The bit then allows **every** pair with one shape in $A$ and one in $B$. Such an all-to-all block is a **biclique**.

Compiling masks means finding blocks $(A_1, B_1), \dots, (A_k, B_k)$ so that

- every edge lies in at least one block, and
- no block contains a forbidden pair.

The smallest possible $k$ is the **biclique cover number**, also called bipartite dimension ([overview](https://en.wikipedia.org/wiki/Bipartite_dimension)). Written as a 0/1 matrix with OR in place of plus, it is the Boolean rank ([survey](https://arxiv.org/pdf/2601.13900)).

**Two blocks worth knowing:**

| Block | $A$ | $B$ | Cost |
|---|---|---|---|
| **Star** | One shape | All its allowed partners | Always valid, 1 bit per shape |
| **Clique** | A set that all collide with each other | The same set | 1 bit for any size |

The clique is a small gift of physics engines. In the textbook problem $A$ and $B$ may not overlap, so five mutually colliding shapes need $\lceil \log_2 5 \rceil = 3$ bits. An engine never tests a shape against itself, so a shape may sit on both sides, and one bit is enough. MuJoCo's default (`contype = conaffinity = 1` everywhere) is exactly this clique.

### A Mask Is a Pattern with Wildcards

Leave the clique trick aside for a moment. Then each shape has, for each bit, one of three states:

- in `contype` only: write **0**
- in `conaffinity` only: write **1**
- in neither: write **\***, "don't care"

Two shapes collide if some position holds 0 for one and 1 for the other. Two shapes ignore each other if no position does, so some full bit string matches both patterns. In short: **allowed pairs must disagree somewhere, and excluded pairs must share a bit string.**

This gives a neat lower bound. Take a set of shapes that all ignore each other. Their patterns match pairwise, and for such patterns this means that one bit string matches all of them. Two different *maximal* sets of this kind cannot share a string, or together they would form a bigger set. So with $m$ maximal sets of mutually excluded shapes,

$$2^k \ge m \quad\Rightarrow\quad k \ge \lceil \log_2 m \rceil$$

Lyu and Hicks prove this bound in general ([paper](https://arxiv.org/pdf/2302.12775), Theorem 1). For a chain of 60 links, the maximal excluded sets are the 59 neighbor pairs, so $k \ge \lceil \log_2 59 \rceil = 6$.

**It holds only without shapes on both sides.** For a chain of 10 links it says 4 bits, and this note's exact search confirmed that. With overlap allowed, the same search found a valid cover with 3.

### How Many Bits Are Needed

| Allowed pairs | Bits | Why |
|---|---|---|
| All with all | 1 | One clique |
| $g$ groups, all colliding except inside a group | $\lceil \log_2 g \rceil$ at most | Number the groups in binary |
| Chain of $n$, neighbors excluded | $\lceil \log_2 (n-1) \rceil$ at most | Gray code, below |
| Each shape has at most $d$ excluded partners | On the order of $d \log n$ | Random blocks work ([survey](https://arxiv.org/pdf/2601.13900), Theorem 21) |
| Any graph on $n$ shapes | $n - 1$ at most | One star per shape, the last one is not needed |
| $p$ separate pairs, nothing else | $p$ | No block can hold two of them |

**The $d \log n$ row is the good news.** Robots exclude neighbors, so $d$ is small and stays small as the robot grows. This note's search on random exclusions agrees:

| Shapes | 2 excluded partners | 4 | 8 |
|---|---|---|---|
| 32 | 6 bits | 8 | 11 |
| 64 | 7 bits | 10 | 16 |
| 128 | 8 bits | not run | not run |

(Each shape has *up to* that many partners. One random graph per cell, bits found by a heuristic.)

**The last row is the bad news.** Suppose bit 1 allowed both pair $a$–$b$ and pair $c$–$d$. Then it would also allow $a$ with $d$ or $a$ with $c$, which is forbidden. So 33 pairs that may only touch their own partner need 33 bits. The same argument covers worlds: 33 copies of a scene, each allowed to touch only itself, contain 33 such pairs.

**Counting gives a hard limit.** With $k$ bits there are $2^{2kn}$ ways to label $n$ shapes, and there are $2^{n(n-1)/2}$ possible rule sets. So

$$2kn \ge \frac{n(n-1)}{2} \quad\Rightarrow\quad k \ge \frac{n-1}{4}$$

is needed if *every* rule set should be expressible. For $k = 32$ that ends at $n = 129$. In plain words: above 129 shapes, some rule sets do not fit, however clever the compiler is. Structure is what saves us.

## ***How We Got Here***
---
*The mathematics is fifty years old and came from databases and matrix theory. Physics engines used masks for decades as something people wrote by hand. Compiling them automatically is recent.*

- **1975 to 1977.** Stockmeyer and Orlin show that finding the smallest cover is NP-complete ([survey](https://arxiv.org/pdf/2601.13900)).
- **1981.** De Caen, Gregory and Pullman show that "everyone except yourself" costs only about $\log_2 n$ blocks (same survey).
- **2008.** Security researchers meet the same problem as *role mining*: find few roles that explain who may access what. Ene and colleagues solve nine real data sets exactly, seven of them by simplification alone ([paper](https://geometry.stanford.edu/lgl_2024/papers/ehmrst-fehmrmp-08/ehmrst-fehmrmp-08.pdf)). Real rules have structure.
- **2014.** Chalermsook and colleagues show that even a rough approximation is hard in the worst case, within a factor of $n^{1-\varepsilon}$ (same survey).
- **2022.** A patent application on robot simulation turns exclusion graphs into bit masks. It colors the exclusion graph, so each color class is a set that may all collide, and gives each such clique one bit. Running out of bits is named as "a failure mode" ([application](https://patents.justia.com/patent/20240116179)). Cliques are one kind of block, so this can need more bits than bicliques.
- **2026.** Newton's MuJoCo solver compiles its groups and excluded pairs into masks and names the task a biclique cover ([source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/mujoco/collision_masks.py)).

## ***How It Works***
---
*Simplify the graph, propose blocks, pick greedily, verify. The quality depends almost entirely on which blocks are proposed.*

```mermaid
flowchart TD
    A["Allowed pairs<br/>groups, exclusions, bodies"] --> B["Mark pairs decided elsewhere<br/>as free"]
    B --> C["Merge shapes with<br/>the same partners"]
    C --> D["Propose blocks:<br/>cliques, stars, grown bicliques"]
    D --> E["Pick the block covering<br/>the most open pairs"]
    E --> F{"All pairs covered?"}
    F -->|"no, bits left"| D
    F -->|"yes"| G["Verify every pair"]
    F -->|"no bits left"| H["Fallback: exclude lists,<br/>or no masks at all"]
```

### Step 1 - Shrink the Graph

**Merge twins.** Two shapes with the same allowed partners can share the same masks. All eight collision shapes of a palm become one node. This is also the standard first step of exact algorithms ([Fleischner et al.](https://www.ac.tuwien.ac.at/files/pub/FleischnerMujuniPaulusmaSzeider09.pdf), Rule 2), which show that a graph with a $k$-block cover has at most $3^k$ nodes left afterwards.

One trap: if the merged shapes must *not* collide with each other, their node may not sit on both sides of a block. If they must, it may.

**A cheap safe answer.** If at most 32 classes remain, give class $c$ the bit $c$ in `contype` and put the bits of all allowed classes in `conaffinity`. That is a lookup table stored in masks. No search is needed, and it works with both the OR test and the AND test described under [[#Where It Is Now|Where It Is Now]].

**Mark free pairs.** Some pairs never reach the mask test or are rejected anyway. MuJoCo never collides geoms of the same body, and this test cannot be switched off ([docs](https://mujoco.readthedocs.io/en/3.11.0/computation/index.html)). Body pairs under `<exclude>` are gone too. A block may cover such pairs without harm. This is the same freedom that logic optimizers call [[Don't-Cares and Boolean Relations|don't-cares]].

### Step 2 - Propose Blocks and Pick Greedily

Greedy set cover: keep a list of open pairs, take the block that covers the most of them, repeat. What matters is the list of blocks. A block can be **grown**:

1. Start from an open pair $a$–$b$. Set $A = \{a\}$ and $B$ = all partners of $a$.
2. Try adding a shape to $A$. $B$ shrinks to the partners that all of $A$ shares.
3. Keep the addition that covers the most open pairs. Stop when each addition would make it worse.
4. At the end, add to $A$ every shape that is allowed with all of $B$.

Repeat from many random starts and keep the best block. The role-mining greedy is close to this: it starts from one node, takes all its neighbors, then adds everything adjacent to all of them. On nine data sets it found the optimum four times and was 1% to 24% above it otherwise.

### What Newton's Compiler Does

The function `compile_newton_collision_graph` builds the exact pair matrix and picks greedily from five fixed families ([source](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/mujoco/collision_masks.py)):

| Family | Block | Usable when |
|---|---|---|
| Positive group | The group with itself (a clique) | No excluded pair inside |
| Positive with negative | All positive shapes with all negative ones | No excluded pair between them |
| Binary code of negative groups | Groups with bit 0 against groups with bit 1 | No excluded pair between them |
| Group pair | One group with another | No excluded pair between them |
| **Star** | One shape with all its allowed partners | **Always** |

- **It never allows a forbidden pair.** A block with even one is dropped. If open pairs remain at 32 bits, the result is marked inexact and must not be used.
- **It is guaranteed for 33 shapes.** The comment argues with stars: $n - 1$ of them always suffice, and $33 - 1 = 32$. Greedy choice alone does not prove that, since other blocks get picked too. This note ran a copy of the method on 612,991 random small graphs (5 to 14 shapes). None went above $n - 1$.
- **It is skipped** above 256 shapes or 1,024 excluded pairs, because it checks every pair.

**The weak spot is one exclusion inside a big group.** Newton puts every shape in group 1 by default ([docs](https://newton-physics.github.io/newton/latest/concepts/collisions.html)). For a plain robot, all shapes are then one positive group with neighbor exclusions inside. That single family is dropped, no other group exists, and only stars are left. Star covers need almost one bit per shape.

A second function handles groups without exclusions in linear time. It gives each positive group its own bit and reuses the same bits as binary codes for the negative groups.

### Bits Needed by Real Robots

This note rebuilt Newton's five families in Python, plus a grower as in step 2, and ran both on public models. Parent and child bodies are excluded, and so are the pairs that the files exclude. Every cover was verified pair by pair.

| Model | Shapes | Classes after merging | Newton's families | Grown blocks |
|---|---|---|---|---|
| UR20 arm (MoveIt list) | 7 | 7 | 4 | **3** (proven best) |
| Unitree G1, same-body pairs excluded | 36 | 28 | 31 | **5** |
| Unitree G1, same-body pairs allowed | 36 | 28 | **34, does not fit** | **5** |
| Shadow Hand, same-body pairs excluded | 38 | 25 | 25 | **5** |
| Shadow Hand, same-body pairs allowed | 38 | 25 | **36, does not fit** | **5** |

Both same-body variants are listed because the compiler sees only shape indices, groups and excluded pairs. Newton's docs say that same-body pairs are no longer stored in the excluded list. What the solver passes to the compiler was not checked here.

**Adding objects** in the same group to G1 (same-body pairs excluded):

| Scene | Shapes | Newton's families | Grown |
|---|---|---|---|
| G1 | 36 | 31 | 5 |
| G1 + 1 object | 37 | 32 | 5 |
| G1 + 2 objects | 38 | **33, does not fit** | 5 |
| Two G1 | 72 | 67 | 6 |

What this shows:

- **The 32-bit limit is not the problem for robots.** The candidate list is.
- **Merging twins alone would help.** Both robots have at most 28 classes, so one bit per class already fits.
- **A failed compile is often harmless in Newton.** When the search does not fit, the solver first tries to encode "the collision groups alone and relies on body-wide excludes for the excluded pairs" ([docs](https://newton-physics.github.io/newton/latest/solvers/mujoco.html)). For parent-child exclusions that is exact, and it needs 1 bit. Trouble starts when an excluded pair is not covered by a body-wide exclude, or when soft bodies ("flexes") need a bit and none is left.
- **Five may not be the minimum.** Only the UR20 result is proven. For G1, 5 is the lower bound for textbook covers, but overlapping blocks might do better.
- **These are not runs of Newton itself.** The families were rebuilt from a description of the source, and no simulator was run.

### Chains with a Gray Code

A robot arm is close to a chain where only neighbors ignore each other. The pattern view gives a direct construction. Number the $n - 1$ joints with a **Gray code**, a counting order in which consecutive numbers differ in one bit. Link $i$ sits between joints $i-1$ and $i$. Its pattern is what the two codes have in common, with a wildcard where they differ.

| Link | Code of left joint | Code of right joint | Pattern | `contype` | `conaffinity` |
|---|---|---|---|---|---|
| 0 | none | 000 | 000 | 111 | 000 |
| 1 | 000 | 001 | 00\* | 110 | 000 |
| 2 | 001 | 011 | 0\*1 | 100 | 001 |
| 3 | 011 | 010 | 01\* | 100 | 010 |
| 4 | 010 | 110 | \*10 | 001 | 010 |
| 5 | 110 | none | 110 | 001 | 110 |

Links 2 and 3 share joint code 011, so no position disagrees: excluded. Links 2 and 5 disagree in the first position: allowed.

```cuda
__host__ __device__ unsigned gray(unsigned x) { return x ^ (x >> 1); }
__host__ __device__ void chainMasks(int i, int n, unsigned all, unsigned& type, unsigned& aff) {
  unsigned left  = gray(i == 0     ? 0     : i - 1);   // joint before link i
  unsigned right = gray(i == n - 1 ? n - 2 : i);       // joint after link i
  type = ~(left | right) & all;                        // both codes have a 0 here
  aff  = left & right;                                 // both codes have a 1 here
}
```

- **`all`** holds one 1 for each of the $\lceil \log_2(n-1) \rceil$ bits in use.
- **`left` and `right`** differ in one position, and there the link gets no bit at all.
- **End links** have one joint, so both codes are equal and no wildcard appears.

**Why it works.** Each link covers two corners of a cube of bit strings, its two joint codes. Links that are not neighbors have no code in common, and two such patterns always disagree somewhere. For 60 links this takes 6 bits, which matches the known minimum for textbook covers, $\lceil \log_2(n-1) \rceil$ ([Lyu and Hicks](https://arxiv.org/pdf/2302.12775), Corollary 3).

The function was compiled as C++ and gave the right answer for all pairs with 12 chain lengths from 3 to 3,000. It was not run on a GPU. For branching robots the grower does this job.

### Exact Solvers

For small graphs the minimum can be found:

- **List all maximal blocks, then choose the fewest.** The choice is a set-cover integer program. Tripunitara did this for role mining with Gurobi: the time followed the number of maximal bicliques and not the input size, from 1 second with 1,823 of them to 5 hours with about 2.3 million ([paper](https://arxiv.org/html/2407.15278v1)).
- **Simplify first.** If covering one pair always covers another, drop the second one. This solved seven of the nine cases of Ene and colleagues outright.
- **Do not count on theory.** The problem can be solved quickly for small $k$, but the running time is doubly exponential in $k$, and unless a standard conjecture (ETH) fails, that cannot improve ([Chandran, Issac and Karrenbauer](https://drops.dagstuhl.de/opus/volltexte/2017/6929/pdf/LIPIcs-IPEC-2016-11.pdf)).

For masks, exact is rarely needed. The question is "32 or fewer?", not "what is the minimum?".

### The GPU Side

**Scoring a block with popcounts.** Store sets as bit rows. The number of open pairs in block $(A, B)$ is then a few ANDs and popcounts per row:

```cuda
__global__ void scoreBlocks(const unsigned* A, const unsigned* B, const unsigned* open,
                            int n, int W, int blocks, int* score) {
  int c = blockIdx.x * blockDim.x + threadIdx.x;        // one thread per candidate block
  if (c >= blocks) return;
  int all = 0, twice = 0;
  for (int i = 0; i < n; i++) {
    if (!((A[c * W + (i >> 5)] >> (i & 31)) & 1u)) continue;      // shape i not in A
    bool inB = (B[c * W + (i >> 5)] >> (i & 31)) & 1u;
    for (int w = 0; w < W; w++) {
      unsigned hit = B[c * W + w] & open[i * W + w];              // open partners of i in B
      all += __popc(hit);
      if (inB) twice += __popc(hit & A[c * W + w]);               // seen from both ends
    }
  }
  score[c] = all - twice / 2;
}
```

- **`W`** is the number of 32-bit words per row: 8 words for 256 shapes.
- **`open`** is the matrix of pairs not yet covered, one row per shape.
- **`twice`** corrects for shapes on both sides, whose pairs are counted from each end.

The loop body gave the same counts as a direct pair count on 2,000 random cases in C++. It was not run on a GPU.

**Is a GPU needed here?** Not for one robot. A pair matrix for 256 shapes is 8 KB, and Newton's compiler is plain NumPy on the CPU. It pays where the matrix is large, and that field exists under the name Boolean matrix factorization. There a few wrong entries are usually accepted:

| Tool | Idea | Reported |
|---|---|---|
| [cuBool](https://github.com/Funatiq/cuBool) (2018) | Flip random bits in the factors, 32 entries packed per integer | Up to rank 32 |
| [cuTeBool](https://www.iccs-meeting.org/archive/iccs2025/papers/159040245.pdf) (2025) | Same idea, errors computed on [[Tensor Cores]] | 2× faster than cuBool on average |
| [cuMBE](https://arxiv.org/html/2401.05039v2) (2024) | Lists all maximal bicliques, depth-first with work stealing | 6.1× a serial CPU code, 6.3× a parallel one |

An engine cannot accept wrong entries, so the first two would need a repair step.

**What the kernel saves at run time.** Three exact ways to store a rule, with this note's arithmetic for G1 (36 shapes, 28 classes):

| Storage | Bytes for G1 | Loads per pair | Limit |
|---|---|---|---|
| Two masks per shape | 288 | 4 | 32 blocks |
| Class id plus class table | 36 + 112 = 148 | 3 | None in practice |
| Bit matrix over shapes | 288 | 1, plus the ids | $n^2/8$ bytes: 125 KB at 1,000 shapes |

At this size the masks win nothing. They are the *interface* that MuJoCo, Rapier and others offer. If you write the kernel yourself, a class table or bit matrix expresses any rule and needs no compiler.

**Many partners at once.** With sets stored per bit, one word operation tests 32 partners. For shape $u$, OR together the `conaffinity` rows of the bits in its `contype`, and the other way round. With 5 bits in use, that is at most 10 ORs per 32 partners. (Checked on 300 random mask sets in C++.)

### When It Does Not Fit

In order of preference:

1. **Move whole categories out.** Worlds belong in a world index, and "same body" in a body test.
2. **Use the engine's exception list.** Cover what fits, and let `<exclude>` or a pair list handle the rest. In MuJoCo an explicit `<pair>` skips both the parent and the mask test. An `<exclude>` covers two whole bodies, not two shapes.
3. **Split the scene.** A block that joins two robots needs one bit, however large they are.
4. **Skip masks.** Newton's own collision pipeline (`use_mujoco_contacts=False`) applies groups and pairs directly.
5. **Never cut silently.** After 32 greedy blocks, a random rule set on 60 shapes still had 67 of its 877 allowed pairs open in this note's test. Those objects would fall through each other.

Newton's last fallback goes the other way. It uses an older graph-coloring scheme "which may allow extra contacts" ([docs](https://newton-physics.github.io/newton/latest/solvers/mujoco.html)). Coloring also starts from cliques, as in [[Parallel Graph Coloring, MIS and Matching on GPUs]].

## ***Where It Is Now***
---
*As of December 2026, Newton is the one engine found here that compiles masks automatically. Others leave them to the user, and engines disagree on what two masks mean.*

- **Newton** (docs read Dec 26, 2026) reuses the masks from a MuJoCo file when all shapes come from one import and nothing was added. Otherwise it compiles new ones. Version 1.5 (Aug 11, 2026) fixed a sign overflow in bit 32 and kept imported masks intact ([changelog](https://raw.githubusercontent.com/newton-physics/newton/main/CHANGELOG.md)).
- **Menagerie models barely use masks.** G1 and the Shadow Hand leave both at 1 for collision shapes and 0 for visual ones, and lean on the parent-child rule plus zero and two excludes.
- **Engines use different tests and widths:**

| Engine | Bits | Test |
|---|---|---|
| MuJoCo, MuJoCo Warp | 32 + 32 | Either direction (OR) |
| [Rapier](https://idanarye.github.io/bevy-tnua/rapier2d/geometry/struct.InteractionGroups.html) | 32 + 32 | Both directions (AND), OR can be chosen |
| [Box2D 3](https://docs.rs/boxdd-sys/0.3.0/boxdd_sys/ffi/struct.b2Filter.html) | 64 + 64 | A group number can override the masks |
| [Jolt](https://jrouwe.github.io/JoltPhysics/class_object_layer_pair_filter_mask.html) mask filter | Group and mask in one layer id | Both directions (AND) |

**Moving masks between OR and AND engines.** Copying the numbers is wrong. A block $(A, B)$ for an OR engine becomes two blocks, $(A, B)$ and $(B, A)$, for an AND engine. So $k$ bits become at most $2k$, and cliques stay at one. G1's 5 bits need at most 10.

**Not confirmed here.**

- The Newton source was read through a summarizing fetch tool and not line by line.
- The release that first shipped Newton's exact mask compiler. The changelog copy read here ends at 1.6.0 (Sept 10, 2026) and does not name it.
- Three Newton bug reports about masks (5326, 5415, 5530) are known by title only, because their pages hit a fetch limit.
- The PR2 robot's exclusion list, a good larger test, could not be opened for the same reason.
- Robot trees and shape counts were taken from the model files by the same tool. Loading them in MuJoCo could show small differences.

## ***Trade-offs & Open Problems***
---
*Compile when the engine forces you to. Otherwise a small table is simpler and always exact.*

| Choice | Good for | Watch out for |
|---|---|---|
| One bit per class | Up to 32 classes, any rule | Uses all bits early |
| Stars and group blocks | Simple and predictable | Breaks near 33 shapes with one exclusion |
| Grown blocks | Robots of any size seen here | Heuristic, random starts |
| Exact search | Proving a limit, small graphs | Time can explode |
| Class table in the kernel | Your own collision code | Not available through a mask-only API |

**A checklist.**

1. Verify every pair after compiling. It costs $n^2/2$ mask tests, about 500,000 for 1,000 shapes.
2. Treat "not covered" as an error, and never ship a partly covered mask.
3. Log the bit count. A jump from 5 to 31 after one new exclusion says that a pattern broke.
4. Keep masks shared by all worlds. If worlds differ, see [[Changing Contact Filters While a Simulation Runs]].

**Open problems.**

- **No survey of real models.** Three robots are a small sample. Hands holding tools, or humanoids with tuned exclusion lists, may need more.
- **Lower bounds with overlap.** The $\log_2$ bound fails when shapes may sit on both sides. A bound that fits physics engines was not found in the papers read.
- **Best use of free pairs.** Choosing which exclusions to leave to the exception list, and which to encode, is a joint problem. Newton does it in two separate attempts.
- **Changing rules.** One new exclusion can break a block that covered half the scene. How to patch a cover with few changes was not found.

## ***Resources***
---
*Start with Newton's docs for the practical side and the Boolean-rank survey for the theory.*

- [Newton, SolverMuJoCo](https://newton-physics.github.io/newton/latest/solvers/mujoco.html): when masks are reused, compiled or replaced by a fallback.
- [Newton, collision_masks.py](https://raw.githubusercontent.com/newton-physics/newton/main/newton/_src/solvers/mujoco/collision_masks.py): both directions of the translation.
- [MuJoCo, Computation](https://mujoco.readthedocs.io/en/3.11.0/computation/index.html): the filters a geom pair has to pass.
- [Parnas, survey on Boolean and binary rank](https://arxiv.org/pdf/2601.13900) (2026): bounds, hardness and the $d \log n$ theorem.
- [Lyu and Hicks, bounds on the biclique cover number](https://arxiv.org/pdf/2302.12775): the $\log_2$ bound and the chain result.
- [Fleischner et al.](https://www.ac.tuwien.ac.at/files/pub/FleischnerMujuniPaulusmaSzeider09.pdf): merging twins and the $3^k$ size limit.
- [Ene et al., role minimization](https://geometry.stanford.edu/lgl_2024/papers/ehmrst-fehmrmp-08/ehmrst-fehmrmp-08.pdf) (2008) and [Tripunitara](https://arxiv.org/html/2407.15278v1) (2024): greedy and exact solvers with measured quality.
- [cuTeBool](https://www.iccs-meeting.org/archive/iccs2025/papers/159040245.pdf) (2025) and [cuMBE](https://arxiv.org/html/2401.05039v2) (2024): the GPU side.
- Models used: [Unitree G1](https://raw.githubusercontent.com/google-deepmind/mujoco_menagerie/main/unitree_g1/g1.xml), [Shadow Hand](https://raw.githubusercontent.com/google-deepmind/mujoco_menagerie/main/shadow_hand/right_hand.xml), [UR20](https://github.com/urrsk/universal_robot/blob/2acca6623cac26553a3cebdb2932305938165a51/ur20_moveit_config/config/ur20.srdf).

## ***Related Notes***
---
*Masks are one way to store a contact rule. These notes cover the others, and the graph algorithms next door.*

- [[Contact Filtering on GPUs]] — Where masks sit among groups, tables and exclusion lists.
- [[Changing Contact Filters While a Simulation Runs]] — What happens when a compiled rule has to change.
- [[Vertex Covers and Symmetric Self-Collision Queries]] — Another cover problem on the same allowed-pair graph.
- [[Parallel Graph Coloring, MIS and Matching on GPUs]] — Coloring, which finds the clique blocks.
- [[Per-World Sweep Directions for Batched Simulators]] — Worlds, which masks cannot separate.
- [[Ray-Tracing-Core Collision Detection]] — The 8-bit masks of ray-tracing hardware.
- [[Tensor Cores]] — Hardware that also speeds up Boolean matrix factorization.
- [[Don't-Cares and Boolean Relations]] — Free entries as a tool in logic optimization.
