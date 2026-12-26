---
tags:
  - compilers
  - formal-methods
  - compiler-correctness
  - simulation
  - coinduction
  - proof-assistants
status: complete
sources:
  - https://arxiv.org/pdf/0902.2137
  - https://compcert.org/doc/index.html
  - https://compcert.org/doc/html/compcert.common.Smallstep.html
  - https://compcert.org/doc/html/compcert.driver.Compiler.html
  - https://compcert.org/doc/html/compcert.driver.Complements.html
  - https://compcert.org/doc/html/compcert.cfrontend.Csem.html
  - https://compcert.org/doc/html/compcert.cfrontend.Cstrategy.html
  - https://compcert.org/doc/html/compcert.backend.Constpropproof.html
  - https://compcert.org/doc/html/compcert.backend.Tailcallproof.html
  - https://compcert.org/doc/html/compcert.backend.Linearizeproof.html
  - https://compcert.org/doc/html/compcert.backend.Renumberproof.html
  - https://newreleases.io/project/github/AbsInt/CompCert/release/v2.7
  - https://ijcai.org/proceedings/1971/50
  - https://www.microsoft.com/en-us/research/?p=145187
  - https://ir.cwi.nl/pub/1393/1393D.pdf
  - https://people.mpi-sws.org/~viktor/papers/jacm-compcerttso.pdf
  - https://plv.mpi-sws.org/paco/ppcp.pdf
  - https://arxiv.org/pdf/1906.00046
  - https://arxiv.org/pdf/1611.09606
  - https://people.mpi-sws.org/~dreyer/papers/stuttering-for-free/paper.pdf
  - https://pub.ista.ac.at/~msammler/paper/simuliris.pdf
  - https://pub.ista.ac.at/~msammler/paper/dimsum.pdf
  - https://people.mpi-sws.org/~viktor/papers/sepcompcert.pdf
  - https://people.mpi-sws.org/~viktor/papers/pilsner.pdf
  - https://www.cs.princeton.edu/~appel/papers/compcomp.pdf
  - https://sf.snu.ac.kr/publications/compcertm.pdf
  - https://flint.cs.yale.edu/flint/publications/compcerto.pdf
  - https://eprint.iacr.org/2019/926.pdf
  - https://arxiv.org/html/2612.19713v1
  - https://arxiv.org/html/2611.21084
  - https://arxiv.org/pdf/2611.18055
  - https://arxiv.org/pdf/2610.37244
  - https://arxiv.org/html/2605.26698
  - https://zoep.github.io/blog/2026/12/04/certirocq-verified-compiler/
  - https://www.basis.ai/blog/verified-compiler/
  - https://lean-lang.org/doc/reference/latest/releases/v4.25.0
created: 2026-12-26
updated: 2026-12-26
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Programs as Step Machines|Programs as Step Machines]]
    - [[#Which Side Has to Follow|Which Side Has to Follow]]
    - [[#A Warning About the Names|A Warning About the Names]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Square|The Square]]
    - [[#Worked Example - Removing a Decided Branch|Worked Example - Removing a Decided Branch]]
    - [[#Standing Still, but Not Forever|Standing Still, but Not Forever]]
    - [[#Turning the Proof Around|Turning the Proof Around]]
    - [[#Trying It by Machine|Trying It by Machine]]
    - [[#When the Program May Choose|When the Program May Choose]]
    - [[#Proofs That Never End|Proofs That Never End]]
- [[#What Real Passes Use|What Real Passes Use]]
- [[#Code You Have Never Seen|Code You Have Never Seen]]
- [[#Two Runs at Once - The Cube|Two Runs at Once - The Cube]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A simulation proof shows that two programs behave alike without ever looking at a whole run. You link their states, then show that one step on one side can always be answered by steps on the other. CompCert and many other [[Verified Compilers|verified compilers]] are built from such proofs.*

- **The idea:** find a relation between source states and target states. Show that it holds at the start and that every step keeps it. Then it holds forever.
- **The trap of standing still:** an optimizer deletes code, so one side sometimes moves while the other waits. That is fine, but only finitely often in a row. Without this rule you can "prove" that a program that hangs equals one that finishes.
- **The trap of direction:** the theorem you want is "the target does nothing new". The proof that is easy to do is "the target can do what the source does". If the target has no choices of its own, the second gives you the first. If it has, it doesn't.
- **I tested both traps** on 100,000 random pairs of tiny programs each. With a target that never chooses, the easy direction was never wrong. With one that may choose, about one acceptance in five was a [[#Trying It by Machine|miscompilation]].
- **What stays hard:** linking with code nobody has proved anything about, choice and concurrency, and finding the relation in the first place.
- **As of December 2026:** language models now write such proofs by the thousand lines. Their typical failures are the two you would expect: a relation that is too strict, and a theorem that says nothing.

## ***The Problem***
---
*A compiler pass must be right for every program and every input, including programs that run forever. No test and no direct calculation can cover that.*

Here is an ordinary optimization. `x` is known to be 4, so the comparison is already decided:

```c
// source                        // target
1: x = 4;                        1: x = 4;
2: y = x * 2;                    2: y = 8;
3: if (x > 0) goto 5;
4: print(0);
5: print(y);                     5: print(y);
```

It is plainly right. But how do you *prove* it, for every program in which some branch happens to be decided?

**First try: compute both results and compare.** That works for expressions. Whole programs have loops, and some loops never end. A server has no final result.

**Second try: compare the runs, step by step.** The runs don't have the same length. The source takes a step for line 3 and the target doesn't. In other passes one source step becomes five target steps.

**What works: compare states.** Say when a source state and a target state *belong together*. Then show that they can't drift apart. This is the same move as a loop invariant, only that the invariant spans two programs. [[Relational Verification and Hyperproperties]] covers the general method for pairs of programs. This note is about the form that compiler proofs use, where the pass is proved once for all programs.

## ***Foundations***
---
*Three things need fixing before a proof can start: what a step is, what an observer can see, and which program has to keep up with which.*

### Programs as Step Machines

*A program is a set of states and a step relation. Most steps are silent. The outside world only sees the others.*

$$
s \xrightarrow{\;e\;} s'
$$

*In words: in state $s$ the program can take a step to $s'$, and the outside sees $e$.* Mostly $e$ is nothing at all, a **silent** step. Otherwise it is an event such as a system call.

What a program *does* is the list of events, plus how it ends. [[Verified Compilers#Behaviors and Semantic Preservation|CompCert's version]] has three endings: it finishes, it runs forever, or it crashes ("goes wrong", which for C means [[Undefined Behavior and Compiler Semantics|undefined behavior]]).

Two programs that are equal in this sense may differ in everything else: steps, registers, stack layout, speed.

### Which Side Has to Follow

*"The target can do what the source does" and "the target does only what the source can do" are different promises. Users need the second.*

[Leroy's 2009 paper](https://arxiv.org/pdf/0902.2137) lists the options. In short:

| Promise | In words | Good enough? |
|---|---|---|
| Every source behavior is a target behavior | The target **can** do the right thing | No. It might also do something else |
| Every target behavior is a source behavior | The target does **only** right things | Yes |
| Both | Exactly the same behaviors | Too strict |

The last row is too strict because C leaves things open. In `f() + g()` either call may come first, and CompCert's C semantics [really allows both](https://compcert.org/doc/html/compcert.cfrontend.Csem.html). The compiler picks one. From then on the target does less than the source could.

There is one more exception. If the source crashes, the target may do anything from that point on. So the full promise is: *if the source can't crash, every target behavior is a source behavior.*

### A Warning About the Names

*The words "forward" and "backward" mean different things in different papers. Always check which program does the moving.*

| Who has to answer whose steps | CompCert says | CompCertTSO says | Automata theory says |
|---|---|---|---|
| Source moves, target answers | **forward** simulation | downward | (forward, from source to target) |
| Target moves, source answers | **backward** simulation | upward | **forward** simulation, from target to source |
| Target moves, source's *earlier* state is found | no name | no name | **backward** simulation |

In CompCert the word says which way you travel through the *compiler*. In [Lynch and Vaandrager's theory](https://ir.cwi.nl/pub/1393/1393D.pdf) it says which way you travel through *time*. CompCert's backward simulation is a forward simulation in their sense. (That reading is mine, from the two sets of definitions.)

This note uses CompCert's words.

## ***How We Got Here***
---
*The idea is as old as program proof. The work since then went into three details: standing still, choice, and unknown code.*

```mermaid
timeline
    title Simulation, from theory to compilers
    1971 : Milner defines simulation between programs
    1988 : Abadi and Lamport, helper variables complete the method
    1995 : Lynch and Vaandrager sort the variants
    2009 : CompCert's four diagrams
    2011 : CompCertTSO, targets that may choose
    2013 : Paco, coinduction without the pain
    2015 : Compositional CompCert, Pilsner
    2016 : CompCert proof covers separate compilation
    2020 : Interaction trees, a cube for constant time
    2022 : Simuliris, for concurrent programs
    2023 : FreeSim and DimSum
    2026 : Language models write simulation proofs
```

- **1971.** Robin Milner defines [simulation between programs](https://ijcai.org/proceedings/1971/50). He wants to abstract from details such as control flow and data layout, to get at the algorithm underneath. His proof technique is modeled on Floyd's for single programs.
- **1988.** Abadi and Lamport ask when the method can fail although the claim is true. Answer: you may have to add [helper variables](https://www.microsoft.com/en-us/research/?p=145187) to the lower program first. *History* variables record the past. *Prophecy* variables guess the future.
- **1995.** Lynch and Vaandrager put [all the variants](https://ir.cwi.nl/pub/1393/1393D.pdf) in one frame, with exact statements of what each can and can't prove.
- **2009.** Leroy distills [four diagrams](https://arxiv.org/pdf/0902.2137) that cover the passes of a real C compiler.

Since then, each milestone removes one of CompCert's simplifying assumptions: one thread, whole programs, one run at a time.

## ***How It Works***
---
*Draw a square, make sure nobody waits forever, prove the easy direction, and turn it around at the end.*

### The Square

*If the two states match, and one side steps, the other side can step so that they match again.*

$$
s_1 \sim t_1 \;\wedge\; s_1 \xrightarrow{e} s_2 \;\Longrightarrow\; \exists\, t_2.\;\; t_1 \xrightarrow{e}{}^{+}\, t_2 \;\wedge\; s_2 \sim t_2
$$

*In words: whenever the states match and the source takes a step showing $e$, the target can take one or more steps that together show $e$, and the new states match.*

```mermaid
flowchart LR
    s1["source s1"] -->|"one step, shows e"| s2["source s2"]
    t1["target t1"] -->|"1 or more steps, show e"| t2["target t2"]
    s1 -.-|"match"| t1
    s2 -.-|"match"| t2
```

You also need two easy facts: the start states match, and if the source is finished, the target can finish with the same result.

That is the entire method. Squares put side by side cover a run of any length, even an endless one. And squares put on top of each other cover several passes: CompCert has one lemma, [`compose_forward_simulations`](https://compcert.org/doc/html/compcert.common.Smallstep.html), and chains it over the whole compiler.

**All the thinking goes into the relation $\sim$.** The squares are then a long case analysis, one case for each kind of instruction.

### Worked Example - Removing a Decided Branch

*The five-line program from above. The relation has two parts: where each side is, and what is known about the variables.*

"Match" means:

1. **Position.** The target is at the same line as the source. The exception: if the source is at line 3, the target is already at line 5.
2. **Values.** All variables are equal on both sides, and from line 2 on, `x` is 4.

Now check every source step:

| Source step | Target's answer | Do they match again? |
|---|---|---|
| 1 → 2, `x = 4` | 1 → 2, `x = 4` | Yes, and now `x` is 4 |
| 2 → 3, `y = x * 2` | 2 → 5, `y = 8` | Yes, because `x` is 4, so `x * 2` is 8 |
| 3 → 5, branch taken | **nothing** | Yes: source at 5, target already at 5 |
| 3 → 4, branch not taken | | Can't happen, since `x` is 4 |
| 5 → end, shows `y` | 5 → end, shows `y` | Yes, `y` is equal on both sides |

The second part of the relation, "`x` is 4", is not something the optimizer checks at run time. It is what the [[Dataflow Analysis|constant analysis]] claims. So the proof has two layers: the analysis is right about every state that can occur, and *given that*, each step is matched.

The third row breaks the rule of the last section. The target took no step at all.

### Standing Still, but Not Forever

*Allow zero steps, but demand proof that this can't go on. Otherwise an endless loop matches everything.*

Change line 3 to `goto 3`. The source now hangs and never prints. Suppose the "optimizer" still emits the same target, which prints 8 and stops.

With "zero steps is fine", the proof goes through. The source runs around its loop, the target stands still, and they match forever. Leroy calls it the [infinite stuttering problem](https://arxiv.org/pdf/0902.2137).

The cure is a number that goes down:

$$
s_1 \sim t_1 \;\wedge\; s_1 \xrightarrow{\text{silent}} s_2 \;\Longrightarrow\; \big(\text{the target steps too}\big) \;\;\vee\;\; \big(s_2 \sim t_1 \;\wedge\; |s_2| < |s_1|\big)
$$

*In words: the target may stand still, but then the **measure** $|\cdot|$ of the source state must shrink.* A natural number can't shrink forever. So sooner or later the target has to move.

In the example, set the measure to 1 at line 3 and 0 elsewhere. The step 3 → 5 goes from 1 to 0. For `goto 3` it would have to go from 1 to something less than 1, and still be 1. No measure exists, and the proof fails, as it should.

Real measures look much the same:

| CompCert pass | Measure |
|---|---|
| [Constant propagation](https://compcert.org/doc/html/compcert.backend.Constpropproof.html) | How many no-ops and decided branches are left to skip |
| [Linearization](https://compcert.org/doc/html/compcert.backend.Linearizeproof.html) | 1 at the start of a block, otherwise 0 |
| [Tail calls](https://compcert.org/doc/html/compcert.backend.Tailcallproof.html) | Call stack depth times a constant, plus the distance to the return |

The third one shows why it can take thought. When a tail call is optimized, the source still has to walk back through all the callers one by one. The target returns once. So the depth of the stack has to be in the measure.

### Turning the Proof Around

*Prove that the target can follow the source. If the target has only one way to go, it also shows that the target does nothing else.*

What we want is the backward direction: the *target* moves, the *source* answers. It is unpleasant to prove. One source instruction may become five target instructions, and after the second of them the target is in a state that corresponds to nothing. The relation would have to describe all of those [in-between states](https://people.mpi-sws.org/~viktor/papers/jacm-compcerttso.pdf).

Forward proofs never look at them. The source takes one step, and you show five target steps in one go.

The way out needs one property of the target language, proved once: **from any state there is only one possible next step.** Then argue like this:

1. The target is about to step. The source hasn't crashed, so it can step too, or it is finished.
2. By the forward proof, the target has *some* way to answer the source's step.
3. But the target has only one way to go. So the step it is about to take *is* the start of that answer.

If the answer is "stand still", let the source go on. The measure guarantees that this ends.

**CompCert's real statement is a bit finer.** A program that reads input isn't deterministic: `read()` may return anything. So the lemma [`forward_to_backward_simulation`](https://compcert.org/doc/html/compcert.driver.Compiler.html) asks for two things:

- The target is **determinate**: two different steps from one state can only come from [different answers of the outside world](https://compcert.org/doc/html/compcert.common.Smallstep.html).
- The source is **receptive**: if it can go on after one answer, it can go on after any other possible answer.

**And C itself is not determinate at all.** So CompCert takes a detour:

```mermaid
flowchart LR
    C["C, any evaluation order"] -->|"backward, proved directly"| S["C, one fixed order"]
    S -->|"forward, one proof per pass, then turned around"| A["Assembly"]
    C ==>|"backward, the final theorem"| A
```

The fixed order is the [one that the compiler implements](https://compcert.org/doc/html/compcert.cfrontend.Cstrategy.html): effects first, leftmost and innermost. Choosing it is a genuine loss of behaviors, so this one step has to be proved in the hard direction.

The [final theorem](https://compcert.org/doc/html/compcert.driver.Compiler.html), `transf_c_program_correct`, says that if compilation succeeds, there is a backward simulation from C to assembly.

### Trying It by Machine

*For tiny programs a computer can find the best relation by itself. That makes it possible to see which rule catches which bug.*

I wrote a small checker in Python. It starts with *all* pairs of states and throws out each pair that breaks the rule, until nothing changes. What survives is the largest simulation there is. If the pair of start states survives, a proof exists.

The heart of it is one line. `R` holds the pairs that have survived so far:

```python
ok = all( any((n, m) in R for m in answers(b, event))     # b answers and they match again
          or (event is silent and (n, b) in shrinking)    # or b waits, but not forever
          for event, n in steps(a) )
```

`shrinking` is built from the empty set upwards. So a pair only gets in if the waiting ends after finitely many steps. That does the job of the measure, and you don't have to invent one.

**First, nine hand-made pairs.** "Correct" means that I listed all behaviors and compared them:

| Change made by the "compiler" | Correct? | Forward | Backward | Backward, waiting allowed forever |
|---|---|---|---|---|
| Delete two no-ops | yes | yes | yes | yes |
| Delete an endless loop | **no** | no | no | no |
| Add an endless loop at the end | **no** | no | no | **yes** |
| Crash instead of printing | **no** | no | no | no |
| Print `a`, or sometimes `b` | **no** | **yes** | no | no |
| Source crashes, target goes on | yes | yes | yes | yes |
| Source prints `ab` or `ba`, target always `ab` | yes | no | yes | yes |
| Make a choice *later* than the source | yes | yes | **no** | no |
| Make a choice *earlier* than the source | yes | no | yes | yes |

Read the bold entries:

- **The coin flip** passes the forward check. The target *can* do the right thing. That is the danger of the easy direction.
- **The added loop** passes if waiting is unlimited. Deleting an endless loop is the mirror image: there it is the *forward* check that needs the rule. Without it, forward says yes.
- **The crash** is only caught because of a second rule: if the source can go on, so must the target. A crashed target takes no steps, so without that rule there is nothing to answer. CompCert's backward simulation has the rule as a field of its own, [`bsim_progress`](https://compcert.org/doc/html/compcert.common.Smallstep.html).
- **"Later"** is correct, and still has no backward simulation. More on that below.

**Then, random pairs.** Four source states, three target states, 100,000 pairs each:

| | Target never chooses | Target may choose |
|---|---|---|
| Forward says yes | 19,567 | 22,351 |
| ... and it is a miscompilation | **0** | **4,636** |
| Backward says yes | 28,248 | 24,435 |
| ... and it is a miscompilation | 0 | 0 |
| Correct, but no backward simulation | 0 | 30 |

The left column is the theorem from the last section, seen in the wild. The right column shows what happens if you forget its condition.

**What this doesn't show:** I compared behaviors only up to five events, there is no memory and no input, and random programs are not compiler output. It illustrates the theorems. It doesn't prove them.

### When the Program May Choose

*Threads, schedulers and shared memory make even assembly nondeterministic. Then you can't turn proofs around so easily.*

**Threads.** With several threads and the x86 memory model, the target chooses all the time. CompCertTSO's authors say it directly: the CompCert approach "[is not applicable](https://people.mpi-sws.org/~viktor/papers/jacm-compcerttso.pdf)". Their way out is to look at **one thread at a time**. Everything the other threads do is input from outside. A single thread *is* determinate, so its proof can be turned around. A second theorem then lifts it to the whole machine. Most passes could keep their old proofs. Two passes that change which memory is accessed needed about 18,000 lines of their own. See [[Concurrency Memory Models]].

**Mixing directions.** Determinism is "[a per-state property, not a per-language property](https://sf.snu.ac.kr/publications/compcertm.pdf)", as the CompCertM authors put it. If only a few states have a choice, prove backward there and forward everywhere else.

**The choice made too late.** Look at the pair from the table:

```mermaid
flowchart LR
    subgraph Source["Source: decides first"]
      s0(( )) -->|a| s1(( )) -->|b| s3(( ))
      s0 -->|a| s2(( )) -->|c| s4(( ))
    end
    subgraph Target["Target: decides after a"]
      t0(( )) -->|a| t1(( )) -->|b| t3(( ))
      t1 -->|c| t4(( ))
    end
```

Both print `ab` or `ac`. But when the target prints `a`, the source must answer now. It has to commit to the upper or lower path, and it doesn't know yet which one the target will take.

Theory says exactly what is missing. A step-by-step relation has no knowledge of the future. Add a **prophecy** variable that guesses it, or match backwards in time, and [the gap closes](https://ir.cwi.nl/pub/1393/1393D.pdf): every correct pair can then be proved, given some conditions that keep the choices finite. In my random test it was needed 30 times in 24,465 correct pairs. In real compilers it comes up too. One of CompCertTSO's fence optimizations [needed a special simulation](https://people.mpi-sws.org/~viktor/papers/jacm-compcerttso.pdf), because it adds choices that nobody can observe.

### Proofs That Never End

*An endless run has no last step to do induction on. The tool is coinduction: assume what you want to show, but only use it after making progress.*

Ordinary induction builds up from a base case. For a server loop there is none. **Coinduction** starts from the other end: a claim stands as long as nobody can break it. My checker does just that, by starting with all pairs and removing the bad ones. [[Trait Solving]] uses the same idea for cyclic trait bounds.

In a proof assistant it looks like this. To show that two loops match, assume that they do. Walk once around both loops. You are back at the start, so use the assumption. The one rule is that you must have taken a step first. Otherwise you have proved the claim from itself.

**Rocq's built-in version is awkward.** It checks that rule only [when the proof is finished](https://plv.mpi-sws.org/paco/ppcp.pdf), by inspecting the finished proof term. So you may work for an hour and then be told that some step was illegal. Lemmas can't be split off easily either.

**Paco** (2013) puts the rule into the statement. It writes $G_f(x)$ for "true by coinduction, where $x$ may be used after one step":

$$
y \sqsubseteq G_f(x) \iff y \sqsubseteq G_f(x \sqcup y)
$$

*In words: while proving $y$, you may add $y$ itself to the things you're allowed to use later.* The assumption is locked at first, and unlocks when you take a step. On the paper's own example, writing the whole relation down up front took 74 lines, and this took 8.

**Then the measure became annoying.** With explicit measures you have to think about the number at every step. With implicit ones, both sides must eventually step *together*, and you have to find the right moment for it. **FreeSim** (2023) drops this. Each side gets its own small progress flag. Once both flags are up, however far apart in time, the assumption unlocks. It proves [nothing that the older ones couldn't](https://people.mpi-sws.org/~dreyer/papers/stuttering-for-free/paper.pdf), as its authors stress. It is a better interface.

**Or avoid it entirely:**

- **Interaction trees** describe a program as a possibly infinite tree of events. Two trees are equal if they agree after dropping any *finite* number of silent steps. The library proves the coinductive part once. A small compiler proof on top of it "[follows straightforwardly by structural induction and elementary rewriting](https://arxiv.org/pdf/1906.00046)".
- **Induction on the program text** works for many optimizations, with coinduction [used once, inside a general lemma](https://arxiv.org/pdf/1611.09606) about function definitions.

## ***What Real Passes Use***
---
*CompCert has 20 passes in its documentation and only a handful of diagrams. Which one a pass uses tells you what it does to the run.*

I looked these up in the proofs of [version 3.18](https://compcert.org/doc/index.html), August 2026:

| Pass | One source step becomes | Why |
|---|---|---|
| [Renumbering](https://compcert.org/doc/html/compcert.backend.Renumberproof.html) | exactly one | Only the labels change |
| [Constant propagation](https://compcert.org/doc/html/compcert.backend.Constpropproof.html) | one, or none with a measure | Decided branches vanish |
| [Tail calls](https://compcert.org/doc/html/compcert.backend.Tailcallproof.html) | one, or none with a measure | Returns collapse |
| [Linearization](https://compcert.org/doc/html/compcert.backend.Linearizeproof.html) | one or more, or none with a measure | Jumps appear and disappear |

All of these are [special cases](https://compcert.org/doc/html/compcert.common.Smallstep.html) of one general form: one or more steps, or zero or more while an index shrinks. A newer diagram, called `eventually`, covers the opposite case. There the *source* takes some extra silent steps before the two sides match again.

**The relation itself is rarely plain equality.** For constant propagation, the registers must agree [only where the source has a defined value](https://compcert.org/doc/html/compcert.backend.Constpropproof.html). Where it doesn't, the target may hold anything. The same goes for memory. That slack is what allows the optimization. The art is to give just enough of it.

| If the relation is | Then |
|---|---|
| Too strict | Some step breaks it, and the proof gets stuck |
| Too loose | It holds everywhere, but the next event no longer follows from it |

So the relation is found by trial and error. Take the obvious one, see which case fails, add the missing fact, start over. It is the same loop as finding an inductive [[Loop Invariants and Hoare Logic|loop invariant]].

**Not every pass is proved like this.** If the algorithm is complicated, CompCert checks its result instead. [Register allocation](https://compcert.org/doc/index.html) is one of these. The simulation proof is then about the *checker*: if it accepts, a simulation exists. See [[Translation Validation]] and [[Register Allocation]].

## ***Code You Have Never Seen***
---
*So far both sides were complete programs. Real programs call libraries, compiled by someone else. The proof then has to hold no matter what that code does.*

At the call `foo()` the square has a hole. The source calls some `foo`, the target calls another, and both may change memory. What has to be true for the two sides to match when they return?

You must *assume* something about the outside, and *promise* the same in return. Two properties are wanted, and they pull against each other:

- **Horizontal:** compile A and B separately, link them, and the result is right.
- **Vertical:** prove passes one by one, and the chain is right.

For whole programs, vertical is easy. For open ones it is the hard part. Two passes make different assumptions about the outside, and those have to be merged into one.

| Approach | Idea | Price or limit |
|---|---|---|
| [SepCompCert](https://people.mpi-sws.org/~viktor/papers/sepcompcert.pdf) (2016) | Only link code from the *same* compiler. Then the old proofs nearly suffice | 2 to 3% more proof. Says nothing about code compiled any other way |
| [Compositional CompCert](https://www.cs.princeton.edu/~appel/papers/compcomp.pdf) (2015) | Modules talk through C-style calls. Private and public memory are tracked | Pass proofs [grew by 146%](https://sf.snu.ac.kr/publications/compcertm.pdf) |
| [Pilsner](https://people.mpi-sws.org/~viktor/papers/pilsner.pdf) (2015) | Simulations with the outside as a parameter, for an ML-like language | Over 55,000 lines, several person-years |
| [CompCertM](https://sf.snu.ac.kr/publications/compcertm.pdf) (2020) | Close each module with a well-behaved context, then use whole-program refinement | Pass proofs +14%. x86 only |
| [CompCertO](https://flint.cs.yale.edu/flint/publications/compcerto.pdf) (2021) | A module is a machine with questions and answers. Each pass states how the two sides' questions relate | Pass proofs +3%, by its own count |
| [DimSum](https://pub.ista.ac.at/~msammler/paper/dimsum.pdf) (2023) | No common language at all. Each language is a machine with its own events, and wrappers translate | Only "nothing bad happens", not "something good does" |

The percentages come from different versions of CompCert and different counts. Take them as an order of magnitude.

**The cheap version is the one that shipped.** Since [version 2.7](https://newreleases.io/project/github/AbsInt/CompCert/release/v2.7) of June 2016, CompCert's own theorem covers separate compilation. [Its current form](https://compcert.org/doc/html/compcert.driver.Complements.html): if the C files can be linked, so can their assembly files, and the result behaves as the linked C program would.

**It wasn't only theory.** The SepCompCert authors [found a wrong assumption](https://people.mpi-sws.org/~viktor/papers/sepcompcert.pdf) in a part of CompCert that had been proved. The value analysis believed that a variable declared `extern` and `const` is never set elsewhere. For one whole file that holds. With two files, the program printed 2 instead of 0. The proof was right, but it was about whole programs.

[[Linking and LTO]] has the view from the linker's side.

## ***Two Runs at Once - The Cube***
---
*A simulation compares one source run with one target run. Secrecy compares two runs of the same program. Put together, the square becomes a cube.*

Constant-time code must not let its timing depend on a secret. That is a statement about *two* runs, and a simulation says nothing about it. The authors of the constant-time CompCert put it plainly: the usual simulations are "[not adapted to prove our security property](https://eprint.iacr.org/2019/926.pdf), as it involves two different executions".

So take two source runs and the two target runs that follow them. That makes four steps between eight states:

> If the two source steps leak the same, then the two target steps leak the same.

The good news from the [constant-time version of CompCert](https://eprint.iacr.org/2019/926.pdf) (2020) is how rarely the full cube is needed. Of 17 passes, **one** used it, linearization. For the other 16, a sharper ordinary simulation was enough, one that also says what happens to the leakage:

| What happens to the leakage | Passes |
|---|---|
| Stays the same | 6 |
| Parts are erased | 5 |
| Is changed in a way that can be computed from the source's | 5 |
| Needs the cube | 1 |

The whole extension took about half a person-year and 14% more code. More in [[Constant-Time Code Generation]] and [[Relational Verification and Hyperproperties#Why a Correct Compiler Can Still Break It|why a correct compiler can still break this]].

## ***Where It Is Now***
---
*As of December 26, 2026. The method is stable. New are the size of what is proved with it, and who writes the proofs.*

| When | What | Role of simulation |
|---|---|---|
| **April 2026** | [Basis](https://www.basis.ai/blog/verified-compiler/): agents try to verify a JavaScript compiler in Lean | It ran, but no real theorem was finished. See below |
| **May 2026** | [Almost Fair Simulations](https://arxiv.org/html/2605.26698) | Simulations that also prove "something good happens again and again", in a form that stays usable by hand. Rocq |
| **October 2026** | [Specifications through compilation](https://arxiv.org/pdf/2610.37244) | The simulation also carries *ownership* of memory, so that a proof about the source becomes a usable proof about the target |
| **November 2026** | [CompCert4Lean](https://arxiv.org/html/2611.21084) | All of CompCert's simulations, ported to Lean. Endless runs were a difficulty: Lean has coinductive *statements* ([since 4.25](https://lean-lang.org/doc/reference/latest/releases/v4.25.0), November 2025) but no coinductive *data* |
| **November 2026** | [DeCompCert](https://arxiv.org/pdf/2611.18055) | A verified *decompiler*. It runs the passes in reverse, but the simulation still goes from the C code to the assembly |
| **December 2026** | [CertiRocq](https://zoep.github.io/blog/2026/12/04/certirocq-verified-compiler/) | End-to-end theorem for programs that finish. Its new code generator is proved with a logical relation instead. Endless runs are proved for most passes, but not yet in the final theorem |
| **December 2026** | [VessaCC](https://arxiv.org/html/2612.19713v1) | See below |

**VessaCC** is a preprint of December 12 with a bold claim: verified compilers are slow because of how they were built, not because verification costs speed. It replaces the middle of CompCert4Lean with an optimizer on [[SSA Form]].

- By its authors' measurements, its code takes 1.105 times as long as Clang's at `-O1`. CompCert 3.17 takes 1.746 times as long.
- The proof has the shape described above. Each stage has a forward simulation, which is then turned around "via target determinacy and source receptiveness".
- What is new is how the optimizer is handled. It records its edits as a list. Each edit has a small proof of its own, and the whole follows by induction over the list, whichever passes ran.

**What goes wrong when models write the proofs.** The two reports from this year are worth reading together, since they describe the same weak spots:

- **The relation was too strict.** Basis' agents first demanded *equal* heaps on both sides of closure conversion. But that pass allocates. It took about 16 escalations and three days to arrive at "the target's heap contains the source's".
- **The theorem was empty.** One of their definitions could never be satisfied, so "the compiler could do anything and the proof would still go through". In CertiRocq an earlier theorem assumed that the garbage collector always has room. That can't hold, so the theorem said nothing. There an agent noticed it.
- **The easy cases grew.** One agent wrote 240 KB of proof for the cases in which closure conversion changes nothing.

CertiRocq's author draws the conclusion: "Writing proofs is no longer the hard part. What remains is deciding what to prove."

## ***Trade-offs & Open Problems***
---
*A simulation is a strong and local argument. It pays for that with rigid step-matching, and it is only as good as the two semantics underneath.*

- **Forward or backward?** Forward if the target can't choose. Otherwise backward, or forward per thread, or a mix. Many a proof that looks stuck is simply going in the wrong direction.
- **Reordering fits badly.** If a pass swaps two instructions, there is a moment in which neither side matches. Small swaps can be handled by [remembering what is half done](https://arxiv.org/html/2611.21084). For loop interchange there is no useful relation until the very end. See [[Relational Verification and Hyperproperties#When No Alignment Exists|when no alignment exists]].
- **Linking with anything.** Every approach above limits the outside in some way: the same compiler, C-like calls, well-behaved contexts. *Hostile* outside code is a subject of its own: [[Secure Compilation and Property Preservation]].
- **Promises about progress.** Most frameworks with many languages or threads prove only that nothing bad happens. [Simuliris](https://pub.ista.ac.at/~msammler/paper/simuliris.pdf) shows that the target hangs only if the source could too, assuming a fair scheduler. [[Liveness Proofs for Distributed Protocols]] has the same problem without a compiler.
- **What isn't in the events isn't preserved.** Time, energy, memory use, power side channels. Running out of memory is a classic gap: the source has endless memory, the target doesn't.
- **Several notions, few bridges.** Simulations, logical relations, interaction trees and refinement all do similar work. A compiler that starts with one tends to be stuck with it.
- **The two semantics are trusted.** If the C semantics is wrong, the simulation proves the wrong thing perfectly. See [[Mechanized Language Specifications]].

## ***Resources***
---
*Start with sections 2 and 3.7 of Leroy's paper, then read one short CompCert proof next to it. Renumbering is the shortest path in.*

**Read first**
- Leroy, [A Formally Verified Compiler Back-End](https://arxiv.org/pdf/0902.2137), 2009: the promises, and the diagrams.
- CompCert 3.18, [annotated proofs](https://compcert.org/doc/index.html): [the simulation library](https://compcert.org/doc/html/compcert.common.Smallstep.html), [the final theorem](https://compcert.org/doc/html/compcert.driver.Compiler.html), and [what it means for users](https://compcert.org/doc/html/compcert.driver.Complements.html).

**Theory**
- Milner, [An Algebraic Definition of Simulation Between Programs](https://ijcai.org/proceedings/1971/50), IJCAI 1971 (abstract read).
- Abadi and Lamport, [The Existence of Refinement Mappings](https://www.microsoft.com/en-us/research/?p=145187), LICS 1988 (abstract read).
- Lynch and Vaandrager, [Forward and Backward Simulations, Part I](https://ir.cwi.nl/pub/1393/1393D.pdf), 1995: which variant can prove what.

**Making the proofs bearable**
- Hur et al., [The Power of Parameterization in Coinductive Proof](https://plv.mpi-sws.org/paco/ppcp.pdf), POPL 2013: Paco.
- Schneider, Smolka, Hack, [An Inductive Proof Method](https://arxiv.org/pdf/1611.09606), 2018.
- Xia et al., [Interaction Trees](https://arxiv.org/pdf/1906.00046), POPL 2020.
- Cho et al., [Stuttering for Free](https://people.mpi-sws.org/~dreyer/papers/stuttering-for-free/paper.pdf), OOPSLA 2023: also a good tour of the older kinds.

**Choice, threads and secrets**
- Ševčík et al., [CompCertTSO](https://people.mpi-sws.org/~viktor/papers/jacm-compcerttso.pdf), JACM 2013.
- Gäher et al., [Simuliris](https://pub.ista.ac.at/~msammler/paper/simuliris.pdf), POPL 2022.
- Barthe et al., [A Constant-Time Preserving C Compiler](https://eprint.iacr.org/2019/926.pdf), POPL 2020.

**Linking**
- Kang et al., [Lightweight Verification of Separate Compilation](https://people.mpi-sws.org/~viktor/papers/sepcompcert.pdf), POPL 2016.
- Stewart et al., [Compositional CompCert](https://www.cs.princeton.edu/~appel/papers/compcomp.pdf), POPL 2015.
- Neis et al., [Pilsner](https://people.mpi-sws.org/~viktor/papers/pilsner.pdf), ICFP 2015.
- Song et al., [CompCertM](https://sf.snu.ac.kr/publications/compcertm.pdf), POPL 2020.
- Koenig and Shao, [CompCertO](https://flint.cs.yale.edu/flint/publications/compcerto.pdf), PLDI 2021.
- Sammler et al., [DimSum](https://pub.ista.ac.at/~msammler/paper/dimsum.pdf), POPL 2023.

**From 2026**
- Chen et al., [VessaCC](https://arxiv.org/html/2612.19713v1). Wang et al., [CompCert4Lean](https://arxiv.org/html/2611.21084). Priya et al., [DeCompCert](https://arxiv.org/pdf/2611.18055). Abate et al., [Preserving Separation Logic Specifications](https://arxiv.org/pdf/2610.37244). Correnson et al., [Almost Fair Simulations](https://arxiv.org/html/2605.26698). All preprints.
- Paraskevopoulou, [The CertiRocq Verified Compiler](https://zoep.github.io/blog/2026/12/04/certirocq-verified-compiler/), and Basis, [Building an unverified compiler with agents](https://www.basis.ai/blog/verified-compiler/).

## ***Related Notes***
---
*Verified Compilers shows what is built with this method. Relational Verification shows the method without the compiler.*

- [[Verified Compilers]]: CompCert, CakeML and the others, and what they leave trusted.
- [[Relational Verification and Hyperproperties]]: linking two programs in general, and finding the alignment automatically.
- [[Translation Validation]]: finding a simulation after each compiler run instead of proving one for all.
- [[Loop Invariants and Hoare Logic]]: the invariant for one program.
- [[Dataflow Analysis]]: the facts that the relation relies on.
- [[Undefined Behavior and Compiler Semantics]]: why "the source crashed" allows anything.
- [[Constant-Time Code Generation]]: the main user of the cube.
- [[Concurrency Memory Models]]: where the target's choices come from.
- [[Partial Order Reduction]] and [[Symbolic Model Checking]]: matching steps up to stuttering, for finite systems.
- [[Trait Solving]]: coinduction in a type checker.
- [[Verified JIT Compilers]] and [[Deoptimization and Speculation]]: matching states when the code changes at run time.
- [[Verified Assembly and Machine-Code Proofs]]: proofs about the target alone.
- [[Mechanized Language Specifications]]: where the two semantics come from.
- [[Proof Assistant Kernels]]: what checks the finished proof.
- [[Secure Compilation and Property Preservation]]: linking with code that is hostile, and proofs that go from target to source.
- [[Linking and LTO]]: what the linking theorems are about.
