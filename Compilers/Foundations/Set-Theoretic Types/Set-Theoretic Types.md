---
tags:
  - compilers
  - foundations
  - type-systems
  - subtyping
  - union-types
  - intersection-types
  - negation-types
  - semantic-subtyping
  - elixir
  - cduce
status: complete
sources:
  - https://www.irif.fr/~gc/papers/semantic_subtyping.pdf
  - https://www.irif.fr/~gc/papers/icalp-ppdp05.pdf
  - https://arxiv.org/abs/2111.03354
  - https://www.irif.fr/~gc/papers/popl19.pdf
  - https://usr.lmf.cnrs.fr/~kn/files/popl2014.pdf
  - https://arxiv.org/pdf/2611.09927
  - https://programming-journal.org/2024/8/4/
  - https://arxiv.org/pdf/2408.14345
  - https://elixir-lang.org/blog/2023/09/20/strong-arrows-gradual-typing/
  - https://elixir-lang.org/blog/2025/12/02/lazier-bdds-for-set-theoretic-types/
  - https://elixir-lang.org/blog/2026/06/03/elixir-v1-20-0-released
  - https://luau.org/news/2022-10-31-luau-semantic-subtyping/
  - https://rfcs.luau.org/negation-types.html
  - https://docs.astral.sh/ty/features/type-system/
  - https://typing.python.org/en/latest/spec/concepts.html
  - https://www.typescriptlang.org/docs/handbook/2/narrowing.html
  - https://docs.racket-lang.org/ts-guide/occurrence-typing.html
  - https://ballerina.io/spec/lang/draft/v2020-09-22
  - http://home.cse.ust.hk/~parreaux/publication/oopsla22a/
  - http://home.cse.ust.hk/~parreaux/publication/popl26/
created: 2026-12-19
updated: 2026-12-19
---

## Table Of Contents

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Types Are Sets of Values|Types Are Sets of Values]]
    - [[#Subtyping Is Emptiness|Subtyping Is Emptiness]]
    - [[#The Circularity and How It Is Broken|The Circularity and How It Is Broken]]
    - [[#Deciding Emptiness: Normal Forms and Atoms|Deciding Emptiness: Normal Forms and Atoms]]
    - [[#Worked Example: An Overloaded Function|Worked Example: An Overloaded Function]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Typing Programs with Connectives|Typing Programs with Connectives]]
    - [[#Polymorphism and Tallying|Polymorphism and Tallying]]
    - [[#Gradual Set-Theoretic Types|Gradual Set-Theoretic Types]]
    - [[#Elixir: Strong Arrows from Negation|Elixir: Strong Arrows from Negation]]
    - [[#Representing Types: DNFs, BDDs and Lazy BDDs|Representing Types: DNFs, BDDs and Lazy BDDs]]
    - [[#Luau: Semantic Subtyping as a Fallback|Luau: Semantic Subtyping as a Fallback]]
    - [[#ty, TypeScript, Typed Racket and Ballerina|ty, TypeScript, Typed Racket and Ballerina]]
    - [[#Boolean-Algebraic Subtyping: A Different Route|Boolean-Algebraic Subtyping: A Different Route]]
    - [[#Comparison|Comparison]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

---

## ***TL;DR***

---

*Set-theoretic types read every type as the set of values that have it, so union is set union, intersection is set intersection and negation is set complement. Subtyping then means set inclusion, and checking it reduces to asking whether one type is empty. That one idea gives precise types to overloading, type tests, pattern matching and narrowing, and it now ships in Elixir and shapes Luau and Python's ty.*

- **The model.** A type denotes a set of values; `A | B` is the union of the sets, `A & B` the intersection and `~A` the complement. Subtyping is inclusion: `S <: T` exactly when every value of `S` is a value of `T`. This is **semantic subtyping**, as opposed to subtyping defined by a list of syntactic rules ([Frisch, Castagna & Benzaken, JACM 2008](https://www.irif.fr/~gc/papers/semantic_subtyping.pdf)).
- **One algorithm.** Because the connectives behave like sets, $S \le T$ holds exactly when $S \wedge \neg T$ is empty. The checker puts that type in a normal form, splits it by kind (constants, pairs or records, functions) and tests emptiness kind by kind ([Castagna & Frisch, PPDP 2005](https://www.irif.fr/~gc/papers/icalp-ppdp05.pdf)).
- **Why negation matters.** With complements you can say "every value *except* these", which is what the `else` branch of a type test knows, and what Elixir needs to prove that a function errors outside its domain and so needs no run-time check ([strong arrows](https://elixir-lang.org/blog/2023/09/20/strong-arrows-gradual-typing/)).
- **The cost.** Deciding semantic subtyping is NP-hard (Luau reduces graph coloring to it) and takes time in $2^{O(n)}$ in the size of the type ([Luau 2022](https://luau.org/news/2022-10-31-luau-semantic-subtyping/); [Laurent & Nguyễn, OOPSLA 2026](https://arxiv.org/pdf/2611.09927)). Real implementations live or die on representation: binary decision diagrams, lazy unions, caching and simplification.
- **In December 2026.** Elixir 1.20 (June 2026) infers and checks set-theoretic types for every program without annotations, after Elixir 1.19 hit exponential blow-ups that the team fixed with lazier BDDs. Python's ty (beta) supports `A & B` and `~A` in annotations; Luau falls back to semantic subtyping when syntactic checks fail; Laurent and Nguyễn's OOPSLA 2026 paper is the first detailed study of how to implement these types fast.

---

## ***The Problem***

---

*Dynamic languages already program with sets of values: "this argument is an integer or a string", "this branch runs only when it isn't nil". Classic type systems either cannot write these down or write them down with ad hoc rules that reject correct programs. Set-theoretic types exist to type the code people already write.*

Look at a function that behaves differently on two kinds of input:

```elixir
def negate(x) when is_integer(x), do: -x
def negate(x) when is_boolean(x), do: not x
```

Its most precise type is "integers to integers **and** booleans to booleans": an intersection of two arrow types, `(integer() -> integer()) and (boolean() -> boolean())`. A type system with only one arrow per function must widen this to `integer() or boolean() -> integer() or boolean()`, which forgets that passing an integer gives back an integer. Castagna's survey makes the same point with $\lambda x.(x \in \mathtt{Int})\,?\,x+1 : \neg x$, which gets the type $(\mathtt{Int}\to\mathtt{Int})\wedge(\mathtt{Bool}\to\mathtt{Bool})$ ([Castagna, Programming with union, intersection, and negation types](https://arxiv.org/abs/2111.03354)).

Syntactic rules for unions and intersections also go wrong in the corners. Luau's old checker rejected `nil` as a subtype of `(number?) & (string?)`, even though `number & string` has no values, so the only value of that intersection is `nil`. The Luau team called such reports false positives, warnings that "don't correspond to errors which can occur at runtime" ([Semantic Subtyping in Luau](https://luau.org/news/2022-10-31-luau-semantic-subtyping/)).

| What the program does | What the type should say | Needs |
|---|---|---|
| Accepts an integer or a string | `integer() or binary()` | Union |
| Behaves differently per input kind | `(int -> int) and (bool -> bool)` | Intersection of arrows |
| In the `else` of `is_integer(x)` | `T and not integer()` | Negation |
| A `case` with no clauses left | `none()` / `never` | Empty type |
| Every value but `"a"` | `string & ~"a"` | Cofinite sets via negation |

The question is how to decide subtyping between any combination of these, including function types and recursive types, so that the answer matches what the types mean.

---

## ***Foundations***

---

*Four ideas carry everything else: types are sets, subtyping is emptiness, the definition is made non-circular by a bootstrap model, and emptiness is decided by splitting a normal form by kind.*

### Types Are Sets of Values

*For a strict language, a type is the set of values that have it, and the connectives are the set operations.*

Castagna's survey states the starting point: "In strict languages it is sensible to interpret a type as the set of values that have that type" ([arXiv 2111.03354](https://arxiv.org/abs/2111.03354)). The grammar is small:

$$
t ::= b \mid t \times t \mid t \to t \mid t \vee t \mid \neg t \mid \mathbb{0} \mid \mathbb{1}
$$

Here $b$ is a basic type (`Int`, `Bool`, a singleton like `"a"`), $\mathbb{0}$ is the empty type (`never`, `none()`), $\mathbb{1}$ is the type of everything (`any`, `term()`), and $t_1 \wedge t_2$ is defined as $\neg(\neg t_1 \vee \neg t_2)$. Recursive types are allowed as regular infinite terms, which is how lists and trees are written ([JACM 2008](https://www.irif.fr/~gc/papers/semantic_subtyping.pdf)).

The same reading now appears in language specs. Python's typing spec says "a fully static type denotes a set of potential runtime values" and that a union "represents the set of values formed by the union of the sets" ([typing spec](https://typing.python.org/en/latest/spec/concepts.html)). Ballerina's spec says "A type denotes a set of shapes" and "Subtyping in Ballerina is *semantic*" ([Ballerina spec draft, Sept 2020](https://ballerina.io/spec/lang/draft/v2020-09-22)).

### Subtyping Is Emptiness

*Once types are sets, every subtyping question becomes one emptiness question.*

$$
S \le T \iff [\![S]\!] \subseteq [\![T]\!] \iff [\![S]\!] \cap \overline{[\![T]\!]} = \emptyset \iff S \wedge \neg T \simeq \mathbb{0}
$$

*In words: `S` is a subtype of `T` when no value is in `S` but outside `T`.* Castagna and Frisch: "the problem of deciding whether two types are in subtyping relation can be reduced to the problem of deciding whether a type is empty" ([PPDP 2005](https://www.irif.fr/~gc/papers/icalp-ppdp05.pdf)). Equivalence of types is two subtyping checks, and "is this branch reachable?" is one emptiness check.

All the laws of sets come for free: unions and intersections distribute, `A & ~A` is empty, `A | ~A` is everything, and De Morgan holds. A syntactic system has to add each of these as a rule and usually misses some; the semantic system cannot miss them.

### The Circularity and How It Is Broken

*Function types make the obvious definition circular; the fix is to define subtyping on a model first and prove afterwards that it agrees with the language's values.*

"The set of values of type `Int -> Int`" depends on which lambda terms are well typed, typing an application depends on subtyping, and subtyping depends on the set of values. Castagna and Frisch draw this as a loop between the typing relation, values and the subtyping relation ([PPDP 2005](https://www.irif.fr/~gc/papers/icalp-ppdp05.pdf)).

The way out is **bootstrapping**:

1. Interpret types in a model $\mathcal{D}$ defined without the language. A function type is read as a set of *finite relations*: a function of type $t \to s$ is something that, given an element of $t$, returns an element of $s$ (with a special $\Omega$ marking failure) ([arXiv 2111.03354](https://arxiv.org/abs/2111.03354)).
2. Define $s \le_{\mathcal{D}} t$ as inclusion in that model, and use it in the language's subsumption rule.
3. Prove that interpreting types as the language's *own* values gives the same relation. The paper's words: "We have closed the circle we broke" ([PPDP 2005](https://www.irif.fr/~gc/papers/icalp-ppdp05.pdf)).

The model they use in practice is a universal one: anything that holds in any model holds in it. The JACM paper proves the resulting relation is decidable ("The subtyping relation induced by universal models is decidable", Theorem 5.8) ([JACM 2008](https://www.irif.fr/~gc/papers/semantic_subtyping.pdf)).

### Deciding Emptiness: Normal Forms and Atoms

*Put the type in disjunctive normal form, keep each conjunction to one kind of atom, and decide emptiness of each conjunction with a kind-specific rule.*

1. **Normal form.** "A type is in disjunctive normal form if and only if it is a finite union of finite intersections of atoms or their negations." Atoms are basic types, products and arrows ([PPDP 2005](https://www.irif.fr/~gc/papers/icalp-ppdp05.pdf)).
2. **Split by kind.** An intersection that mixes a product and an arrow positively is empty (no value is both a pair and a function); negated atoms of another kind can be dropped. So each conjunction is "all pairs", "all arrows" or "all basic types".
3. **Basic types** are finite or cofinite sets, so their emptiness is direct.
4. **Products.** With positive atoms $P$ and negative atoms $N$, $\bigwedge_{P}(t\times s) \wedge \bigwedge_{N}\neg(t'\times s')$ is empty iff for every $N' \subseteq N$:

$$
\Big(\bigwedge_{(t\times s)\in P} t \wedge \bigwedge_{(t'\times s')\in N'} \neg t'\Big) \simeq \mathbb{0}
\quad\text{or}\quad
\Big(\bigwedge_{(t\times s)\in P} s \wedge \bigwedge_{(t'\times s')\in N\setminus N'} \neg s'\Big) \simeq \mathbb{0}
$$

*In words: try every way of making each excluded pair fail on the left or on the right; if every split leaves one side empty, no pair survives.*

5. **Arrows.** $\bigwedge_{P}(t\to s) \wedge \bigwedge_{N}\neg(t'\to s')$ is empty iff there is one $(t'\to s') \in N$ such that for every $P' \subseteq P$:

$$
\Big(t' \wedge \bigwedge_{(t\to s)\in P'} \neg t\Big) \simeq \mathbb{0}
\quad\text{or}\quad
\Big(\bigwedge_{(t\to s)\in P\setminus P'} s \wedge \neg s'\Big) \simeq \mathbb{0}
$$

*In words: the positive arrows together already imply one of the negated arrows. For every input in `t'`, the arrows whose domains cover that input must all return something inside `s'`.*

6. **Recursion.** Recursive types are handled coinductively: assume the pair being checked is empty while checking its parts; termination follows from regularity ([PPDP 2005](https://www.irif.fr/~gc/papers/icalp-ppdp05.pdf)).

The subset enumeration is where the exponential cost comes from. The paper calls this a "high level specification" and notes that a direct implementation would backtrack and use too much memory.

```mermaid
flowchart TD
    Q["Is S a subtype of T?"] --> E["Build S and not T"]
    E --> D["Normalize: union of intersections of atoms and negated atoms"]
    D --> K{"Split each intersection by kind"}
    K --> B["Basic types: finite or cofinite set test"]
    K --> P["Products: try every split of negated pairs"]
    K --> A["Arrows: find one negated arrow implied by the positive ones"]
    P --> R["Recurse on component types, assuming the current goal (coinduction)"]
    A --> R
    B --> Z{"Every intersection empty?"}
    R --> Z
    Z -- yes --> Y["S is a subtype of T"]
    Z -- no --> N["Not a subtype"]
```

### Worked Example: An Overloaded Function

*The rule above proves that an overloaded function can be used where a one-arrow function is expected, which no syntactic rule list does by accident.*

Claim: $(\mathtt{Int}\to\mathtt{Int}) \wedge (\mathtt{Bool}\to\mathtt{Bool}) \le (\mathtt{Int}\vee\mathtt{Bool}) \to (\mathtt{Int}\vee\mathtt{Bool})$.

Check emptiness of $P = \{\mathtt{Int}\to\mathtt{Int},\ \mathtt{Bool}\to\mathtt{Bool}\}$ against $N = \{(\mathtt{Int}\vee\mathtt{Bool})\to(\mathtt{Int}\vee\mathtt{Bool})\}$, so $t' = s' = \mathtt{Int}\vee\mathtt{Bool}$. For each $P' \subseteq P$ one side must be empty:

| $P'$ | Left: $t' \wedge \neg$(domains in $P'$) | Right: codomains in $P \setminus P'$ $\wedge\ \neg s'$ | Empty side |
|---|---|---|---|
| $\emptyset$ | $\mathtt{Int}\vee\mathtt{Bool}$ (not empty) | $\mathtt{Int}\wedge\mathtt{Bool}\wedge\neg(\mathtt{Int}\vee\mathtt{Bool}) = \mathbb{0}$ | right |
| $\{\mathtt{Int}\to\mathtt{Int}\}$ | $\mathtt{Bool}$ (not empty) | $\mathtt{Bool}\wedge\neg(\mathtt{Int}\vee\mathtt{Bool}) = \mathbb{0}$ | right |
| $\{\mathtt{Bool}\to\mathtt{Bool}\}$ | $\mathtt{Int}$ (not empty) | $\mathtt{Int}\wedge\neg(\mathtt{Int}\vee\mathtt{Bool}) = \mathbb{0}$ | right |
| $P$ | $(\mathtt{Int}\vee\mathtt{Bool})\wedge\neg\mathtt{Int}\wedge\neg\mathtt{Bool} = \mathbb{0}$ | (no codomains: $\neg s'$, not empty) | left |

Every row has an empty side, so the intersection minus the target arrow is empty and the subtyping holds. The same procedure shows the reverse direction fails, as it should: a function that sends `1` to `true` is in the wide arrow but not in the overloaded one. So the intersection of two arrows is strictly more precise than the single wide arrow: it is real overloading.

---

## ***How We Got Here***

---

*Set-theoretic types grew out of XML processing, where documents are regular trees and types are regular languages. Adding functions forced the semantic-subtyping theory; two decades later the same theory became the type system of a mainstream dynamic language.*

- **XML types.** XDuce typed XML with types that are "regular languages of documents" but had no arrow types; CDuce, "an XML-oriented transformation language", added functions, and its type system is the one the JACM paper founds ([JACM 2008](https://www.irif.fr/~gc/papers/semantic_subtyping.pdf)).
- **Theory.** The gentle introduction (PPDP 2005) and the JACM paper (2008) gave the model, the bootstrapping argument and the decision procedure.
- **Occurrence typing.** Typed Racket independently made unions practical in a dynamic language by refining a variable's union type in each branch of a test, which Castagna calls "a typing technique pioneered by Typed Racket" ([arXiv 2111.03354](https://arxiv.org/abs/2111.03354); [TR guide](https://docs.racket-lang.org/ts-guide/occurrence-typing.html)). See [[Occurrence Typing and Narrowing]].
- **Polymorphism.** Adding type variables was "a longstanding open problem"; Castagna and Xu's convexity property and the polymorphic CDuce papers (POPL 2014 and a part 2) solved it with type substitutions and the *tallying* algorithm ([arXiv 2111.03354](https://arxiv.org/abs/2111.03354); [Castagna et al., part 1](https://usr.lmf.cnrs.fr/~kn/files/popl2014.pdf)).
- **Gradual.** Castagna, Lanvin, Petrucciani and Siek reinterpreted the unknown type `?` with set-theoretic types (POPL 2019).
- **Industry.** Luau moved to semantic subtyping in 2022; Elixir's design paper appeared in 2024, and Elixir reached inference for every program in 1.20; ty brought intersections and negations to Python.

```mermaid
timeline
    title Set-theoretic types, from XML to Elixir
    2005 : Castagna and Frisch, A Gentle Introduction to Semantic Subtyping (PPDP)
    2008 : Frisch, Castagna, Benzaken, Semantic Subtyping (JACM)
    2014 : Polymorphic Functions with Set-Theoretic Types, part 1 (POPL)
    2019 : Gradual Typing - A New Perspective (POPL), set-theoretic gradual types
    2022 : Luau adopts semantic subtyping : MLstruct, Boolean-algebraic subtyping (OOPSLA)
    2023 : Elixir strong arrows announced
    2024 : The Design Principles of the Elixir Type System (Programming)
    2025 : Elixir 1.19 type inference, lazier BDDs fix blow-ups : ty beta with intersection and negation types
    2026 : Boolean-algebraic subtyping semantics (POPL) : Elixir 1.20 infers all programs : Implementing Set-Theoretic Types (OOPSLA)
```

---

## ***How It Works***

---

*The theory is the same everywhere; the engineering differs. What follows is how connectives type programs, how polymorphism and gradual typing fit in, and how Elixir, Luau, ty and others represent and check these types in practice.*

### Typing Programs with Connectives

*Each connective matches a language construct: unions for branches and alternatives, intersections for overloading and narrowing, negation for "the test failed".*

- **Type tests.** In `(x ∈ t) ? e1 : e2`, the checker types `e1` with `x : T ∧ t` and `e2` with `x : T ∧ ¬t`. If either is empty, that branch is dead. Core CDuce writes this as $(x = e \in t)\,?\,e_1 : e_2$ ([arXiv 2111.03354](https://arxiv.org/abs/2111.03354)).
- **Pattern matching.** A pattern denotes the set of values it accepts, so each clause sees the input minus everything earlier clauses caught, and a match is exhaustive when what is left is empty. This is the set-theoretic version of [[Coverage Checking with Guards and GADTs]] and of the decision trees in [[Pattern Matching Compilation]].
- **Overloading.** A function's type is the intersection of one arrow per behavior, as in the worked example.
- **Narrowing.** Python's ty states it directly: "Type narrowing in ty is based on intersections." After `isinstance(obj, Versioned)` on `obj: Serializable`, ty reveals `Serializable & Versioned`, and in the `else` of `isinstance(items, list)` on `Item | list[Item]` it computes `list[Item] & ~Item` ([ty docs](https://docs.astral.sh/ty/features/type-system/)). The analysis that decides *where* these refinements apply is in [[Occurrence Typing and Narrowing]] and [[Dataflow Analysis]].

### Polymorphism and Tallying

*Type variables cannot be read as fixed sets of values, so polymorphic subtyping needs its own semantics and its own constraint solver.*

The survey notes that "42 is neither of type $\alpha$ nor of type $\neg\alpha$", so a value interpretation of type variables does not work directly ([arXiv 2111.03354](https://arxiv.org/abs/2111.03354)). Castagna and Xu's answer is a property of models called *convexity*; Gesbert, Genevès and Layaïda took a logic-based route (ICFP 2011 preprint) ([preprint](https://wam-guernesey.inrialpes.fr/publications/2011/icfp11.pdf)).

For programs, the polymorphic CDuce calculus lets each λ-abstraction carry a set of type substitutions; applying the set gives the intersection of the instances, and the body is relabeled lazily when the function is applied ([Castagna, Nguyễn, Xu, Im, Lenglet, Padovani, part 1](https://usr.lmf.cnrs.fr/~kn/files/popl2014.pdf)). Inferring those substitutions means solving subtyping constraints like $\alpha \to \mathtt{Int} \le t$, which is the **tallying** problem; Laurent and Nguyễn describe tallying as "a decidable type constraint-solving algorithm" ([OOPSLA 2026](https://arxiv.org/pdf/2611.09927)). Tallying plays the role unification plays in Hindley-Milner ([[Type Systems and Inference]]).

### Gradual Set-Theoretic Types

*The unknown type behaves like a type variable that can be chosen differently at each use, which lets gradual subtyping reduce to ordinary set-theoretic subtyping.*

Castagna, Lanvin, Petrucciani and Siek start from the observation that "the unknown type ? acts like a type variable". Replacing each `?` by a fresh variable (*discrimination*) gives a set of static polymorphic types whose meaning comes from semantic subtyping. Positive and negative occurrences of `?` get different variables, which makes gradual subtyping decidable and reducible to static subtyping, and *materialization* (replacing some `?` with types) is the preorder that corresponds to inserted casts ([POPL 2019](https://www.irif.fr/~gc/papers/popl19.pdf)). Python's spec uses the same vocabulary: "Materialization transforms a 'more dynamic' type to a 'more static' type", and assignability is "consistent subtyping" ([typing spec](https://typing.python.org/en/latest/spec/concepts.html)). The wider picture of casts and blame is in [[Gradual Typing]] and [[Higher-Order Contracts]].

### Elixir: Strong Arrows from Negation

*Negation lets Elixir ask "what happens outside this function's domain?" and so prove return types trustworthy without inserting checks.*

Elixir's type system, by Castagna, Duboc and Valim, adapts polymorphic set-theoretic types to the Erlang VM, with extensions for function arity, guards, records and maps, and a new approach to gradual typing ([Programming 2024](https://programming-journal.org/2024/8/4/)). The syntax uses `or`, `and` and `not`, with `none()` as the empty type and `dynamic()` as the gradual type.

A function is **strong** if it errors on every input outside its domain. To check this the compiler negates the domain, types the body against it, and accepts if the result is `none()` or inside the declared output ([strong arrows post](https://elixir-lang.org/blog/2023/09/20/strong-arrows-gradual-typing/)):

```elixir
# (integer() -> integer()) and (float() -> float())
def increment(x) when is_number(x), do: x + 1

# Check with x : not number():
#   the guard is_number(x) cannot succeed, so the body has type none().
# => the arrow is strong: untyped callers can trust the result type.
```

Without negation you cannot write "everything that is not a number", so you cannot ask the question. With it, dynamic code calling `increment/1` gets `integer()` or `float()` back with no cast, because the VM's own guard already rejects other inputs. Castagna and Duboc call the result **safe erasure**: "The compiler does not insert any dynamic check in the code apart from those explicitly written by the programmer" ([arXiv 2408.14345](https://arxiv.org/pdf/2408.14345)).

Elixir 1.20's inferred types show negation at work: `not is_map_key(x, :foo)` gives `x` the type `%{..., foo: not_set()}`, and `dynamic()` "effectively works as a range, which can be refined as it is used throughout the program" ([Elixir 1.20 release](https://elixir-lang.org/blog/2026/06/03/elixir-v1-20-0-released)).

### Representing Types: DNFs, BDDs and Lazy BDDs

*A naive normal form multiplies out on every intersection; [[Binary Decision Diagrams|binary decision diagrams]] share structure but blow up on repeated unions; lazy BDDs keep unions unexpanded until a check needs them.*

**DNF.** Intersecting two unions of $m$ and $n$ terms gives $m \cdot n$ terms. Elixir's team: DNF intersections are Cartesian products, which "can lead to exponential blow ups when performing the intersection of unions" ([Lazier BDDs, Dec 2025](https://elixir-lang.org/blog/2025/12/02/lazier-bdds-for-set-theoretic-types/)).

**BDDs.** Each component of a type is a decision diagram over atoms, as in [[Logic Equivalence Checking]]. Elixir's encoding:

```elixir
type bdd() = :top or :bottom or {type(), constrained :: bdd(), dual :: bdd()}
# a node means (type and constrained) or (not type and dual)
```

Intersections and differences are cheap, but "the BDD expansion grows exponentially in size on consecutive unions" (same post).

**Lazy BDDs.** CDuce and Elixir add a third branch that holds unions unexpanded, `{type, constrained, uncertain, dual}`. Elixir 1.19's inference of anonymous functions introduced negations (for a clause that matches maps *without* a `full_name` key, the type is `%{first_name: ..., last_name: ...} and not %{full_name: ...}`), which made inference "exponentially expensive, which caused some projects to take minutes to compile". New intersection formulas that keep shared unions in the lazy branch fixed it: "most projects now type check faster than in Elixir v1.18" (same post; a note added in March 2026 removed some special cases that degraded performance in Elixir 1.20).

**What the measurements say.** Laurent and Nguyễn's SSTT library stores each kind as binary decision trees ("variants of Reduced Ordered Binary Decision Diagrams") whose leaves can be lattice elements, layered by kind (constants, products, arrows) with type variables on top ([OOPSLA 2026](https://arxiv.org/pdf/2611.09927)). Their findings:

| Technique | Finding |
|---|---|
| Semantic simplification (remove nodes a subtyping test proves redundant) | Default; without it "types grow too large", with intermediate types that could "peak at 50MB" |
| Emptiness after simplification | Can be decided "just by checking if the definition of the node is syntactically the empty BDT" |
| Memoizing emptiness results | Used, with invalidation of results built on wrong assumptions about recursive types |
| Hash-consing | Tried for all layers; "does not help", memo-table lookups cost more than the sharing saves |
| Naive subtyping | Up to 37x and 68.5x slower on two corpora |
| Simplifying tallying solutions | Without it, solution sets were "6 to 10 times larger" and overloaded functions with 10 or more arrows timed out |

The paper also compares its library with the original CDuce implementation on three corpora.

### Luau: Semantic Subtyping as a Fallback

*Roblox's Luau shows the engineering compromise: try cheap syntactic subtyping first and normalize to the semantic form only when that fails.*

Luau's approach is to "first rewrite types to be normalized, then check subtyping on normalized types". Normalizing everywhere was too slow, so the checker runs syntactic subtyping first and normalizes only on failure; because checking is "NP-hard to be precise" (graph coloring reduces to it), it caches types and reports "Code Too Complex" when the cache grows too large ([Luau, Oct 2022](https://luau.org/news/2022-10-31-luau-semantic-subtyping/)).

Luau's negation-types RFC limits `~T` to *testable* types (singletons, primitives, classes, and unions or intersections of those), because tables and functions cannot be tested at run time and so their negations never arise from refinements; generic negations like `<T>(T) -> ~T` are not allowed ([Luau RFC](https://rfcs.luau.org/negation-types.html)).

### ty, TypeScript, Typed Racket and Ballerina

*Most mainstream checkers have unions; fewer have first-class intersections; almost none expose negation.*

- **ty (Python, Astral).** "ty has first-class support for intersection types", and `A & B`, `~A` and `A & ~B` are understood in annotations; `ty_extensions.Intersection[A, B]` and `ty_extensions.Not[A]` spell them at run time ([ty docs](https://docs.astral.sh/ty/features/type-system/)).
- **TypeScript.** Unions and narrowing, with `never` for "a state which shouldn't exist" and exhaustiveness checks by assigning to `never` ([TS handbook](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)). There is no negation type, so the `else` branch is computed by removing union members rather than by complement.
- **Typed Racket.** Unions with `U` and occurrence typing: after `(string? x)` fails on `(U String (Listof Any))`, `x` "must have type (Listof Any) by process of elimination" ([TR guide](https://docs.racket-lang.org/ts-guide/occurrence-typing.html)).
- **Ballerina.** A structurally typed language whose spec defines subtyping semantically over shapes ([spec draft, 2020](https://ballerina.io/spec/lang/draft/v2020-09-22)).

### Boolean-Algebraic Subtyping: A Different Route

*MLstruct keeps union, intersection and negation as a Boolean algebra but drops some set-theoretic laws to get principal type inference.*

Parreaux and Chau's MLstruct combines first-class unions and intersections with ML-style principal inference by "making sure they form a Boolean algebra" and adding a few nonstandard but sound subtyping rules ([OOPSLA 2022](http://home.cse.ust.hk/~parreaux/publication/oopsla22a/)). Their POPL 2026 follow-up gives Boolean-algebraic subtyping a semantic soundness proof via five Boolean homomorphisms, a new decision procedure that is still exponential in the worst case, and a proof that subtyping is NP-hard even without recursive types ([POPL 2026](http://home.cse.ust.hk/~parreaux/publication/popl26/)). The trade-off: principal types and no backtracking in exchange for a subtyping relation that does not always match set inclusion.

### Comparison

| System | Unions | Intersections | Negation | Subtyping | Function types in connectives |
|---|---|---|---|---|---|
| CDuce | Yes | Yes | Yes | Semantic | Yes (overloading) |
| Elixir 1.20 | `or` | `and` | `not` | Semantic, lazy BDDs | Yes (inferred, strong arrows) |
| Luau | Yes | Yes | Testable types only | Syntactic first, semantic fallback | Intersections of functions |
| ty | Yes | Yes | Yes (`~A`) | Set-based narrowing | Not covered in its docs |
| TypeScript | Yes | Yes | No | Syntactic rules | Overload signatures |
| Typed Racket | Yes (`U`) | Not covered in the guide cited | No; occurrence typing refines unions | Syntactic | Not covered in the guide cited |
| MLstruct | Yes | Yes | Yes | Boolean-algebraic | Yes |

The ty, TypeScript and Typed Racket rows on function types summarize the docs cited above at the level they describe; details beyond those pages were not checked.

---

## ***Where It Is Now***

---

*As of December 2026 the theory is settled; the action is in shipping it at scale (Elixir), choosing how much of it to expose (Luau, ty) and making it fast (BDD engineering, OOPSLA 2026).*

- **Elixir 1.20 (June 3, 2026)** performs "type inference and gradually type check every Elixir program, without introducing type annotations", types guards, `case` clauses and the tuple and map standard library, and improves compile times again. Type signatures wait on the team being "satisfied with the type system performance", plus efficient recursive and parametric types; typed structs come first ([release post](https://elixir-lang.org/blog/2026/06/03/elixir-v1-20-0-released)).
- **Elixir's BDD work (Dec 2025 to Mar 2026)** turned exponential compile times in 1.19 release candidates into checks faster than 1.18 ([Lazier BDDs](https://elixir-lang.org/blog/2025/12/02/lazier-bdds-for-set-theoretic-types/)).
- **Implementation research (OOPSLA 2026).** Laurent and Nguyễn's *Implementing Set-Theoretic Types* is the reference on representation, simplification and tallying, and states that semantic subtyping is in $2^{O(n)}$; it notes Elixir does not yet support recursive types or type variables ([arXiv 2611.09927](https://arxiv.org/pdf/2611.09927)).
- **Python.** ty is in beta with intersections and negations; the typing spec's set-of-values definitions give other checkers the same vocabulary, though only ty exposes `&` and `~` (see [[Type Systems and Inference]] for ty's and Pyrefly's status).
- **Luau.** Semantic subtyping in normalized form, negation limited to testable types; the new type solver reached general release in November 2025 (see [[Gradual Typing]]).
- **Theory.** Boolean-algebraic subtyping got its semantic account at POPL 2026; Castagna's survey (arXiv v4, March 2024) remains the best single introduction.

---

## ***Trade-offs & Open Problems***

---

*Precision costs time and readability. The open questions are how to keep checks fast on real code, how to show huge types to people, and how far polymorphism and recursion can go in production.*

| Benefit | Cost |
|---|---|
| Exact types for overloading, type tests and patterns | Subtyping is NP-hard; $2^{O(n)}$ in type size |
| No missing laws (distributivity, De Morgan) | Types can grow huge without simplification |
| Dead-branch and exhaustiveness checks fall out of emptiness | Error messages must print normalized types people did not write ([[Type Error Localization]]) |
| Negation makes strong arrows and safe erasure possible | Negation of structural and generic types is hard to explain; Luau restricts it |
| One algorithm for everything | Polymorphic inference needs tallying, which can produce many solutions |

Open problems:
- **Performance at scale.** Elixir gates type signatures on performance; Luau caps work with "Code Too Complex". Which representation is best for which workload (lazy BDDs, BDTs with simplification, hash-consing) is still being measured.
- **Recursive and parametric types in production.** Elixir lists both as prerequisites for signatures.
- **Explaining types.** A normalized type like `list[Item] & ~Item` is precise but not what the user wrote. How to print and simplify types for humans is open ([[Compiler Diagnostics Design]] is queued).
- **Semantic vs Boolean-algebraic.** MLstruct trades some set-theoretic laws for principal inference; whether one design can have both is open.
- **Lazy languages.** Values that may diverge break the "types are sets of values" reading; the paper *Semantic subtyping for non-strict languages* is one approach ([arXiv 1810.05555](https://arxiv.org/pdf/1810.05555); not read for this note).

---

## ***Resources***

---

*Start with Castagna's survey, then the gentle introduction for the algorithm. For engineering, read the Elixir BDD post and Laurent and Nguyễn.*

**Foundations**
- Giuseppe Castagna, [Programming with union, intersection, and negation types](https://arxiv.org/abs/2111.03354) (essay; arXiv v4, March 2024; DOI 10.1007/978-3-031-34518-0_12).
- Giuseppe Castagna, Alain Frisch, [A Gentle Introduction to Semantic Subtyping, PPDP 2005](https://www.irif.fr/~gc/papers/icalp-ppdp05.pdf).
- Alain Frisch, Giuseppe Castagna, Véronique Benzaken, [Semantic subtyping: dealing set-theoretically with function, union, intersection, and negation types, JACM 55(4), 2008](https://www.irif.fr/~gc/papers/semantic_subtyping.pdf).
- Giuseppe Castagna, Kim Nguyễn, Zhiwu Xu, Hyeonseung Im, Sergueï Lenglet, Luca Padovani, [Polymorphic Functions with Set-Theoretic Types, Part 1 (POPL 2014; DOI 10.1145/2535838.2535840)](https://usr.lmf.cnrs.fr/~kn/files/popl2014.pdf).
- Nils Gesbert, Pierre Genevès, Nabil Layaïda, [Parametric Polymorphism and Semantic Subtyping: the Logical Connection (ICFP 2011 preprint)](https://wam-guernesey.inrialpes.fr/publications/2011/icfp11.pdf).
- Giuseppe Castagna, Victor Lanvin, Tommaso Petrucciani, Jeremy G. Siek, [Gradual Typing: A New Perspective, POPL 2019](https://www.irif.fr/~gc/papers/popl19.pdf).

**Implementation**
- Mickaël Laurent, Kim Nguyễn, [Implementing Set-Theoretic Types, OOPSLA 2026 (PACMPL 10, OOPSLA2)](https://arxiv.org/pdf/2611.09927).
- José Valim, Guillaume Duboc, [Lazier Binary Decision Diagrams for set-theoretic types (Dec 2025)](https://elixir-lang.org/blog/2025/12/02/lazier-bdds-for-set-theoretic-types/).
- [Semantic Subtyping in Luau (Oct 2022)](https://luau.org/news/2022-10-31-luau-semantic-subtyping/); [Luau RFC: Negation types](https://rfcs.luau.org/negation-types.html).

**Elixir**
- Giuseppe Castagna, Guillaume Duboc, José Valim, [The Design Principles of the Elixir Type System, Programming 8(2), 2024](https://programming-journal.org/2024/8/4/).
- Giuseppe Castagna, Guillaume Duboc, [Guard Analysis and Safe Erasure Gradual Typing: a Type System for Elixir](https://arxiv.org/pdf/2408.14345).
- José Valim, [Strong arrows: a new approach to gradual typing (2023)](https://elixir-lang.org/blog/2023/09/20/strong-arrows-gradual-typing/); [Elixir v1.20 released (June 2026)](https://elixir-lang.org/blog/2026/06/03/elixir-v1-20-0-released).

**Other languages**
- [ty type system docs](https://docs.astral.sh/ty/features/type-system/); [Python typing spec, type system concepts](https://typing.python.org/en/latest/spec/concepts.html).
- [TypeScript handbook: Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html); [Typed Racket guide: Occurrence Typing](https://docs.racket-lang.org/ts-guide/occurrence-typing.html); [Ballerina language spec draft (Sept 2020)](https://ballerina.io/spec/lang/draft/v2020-09-22).
- Lionel Parreaux, Chun Yin Chau, [MLstruct, OOPSLA 2022](http://home.cse.ust.hk/~parreaux/publication/oopsla22a/); Chun Yin Chau, Lionel Parreaux, [The Simple Essence of Boolean-Algebraic Subtyping, POPL 2026](http://home.cse.ust.hk/~parreaux/publication/popl26/).

---

## ***Related Notes***

---

*Where set-theoretic types connect to the rest of the vault.*

- [[Type Systems and Inference]]: the static systems these extend; tallying plays the role of unification.
- [[Gradual Typing]]: Elixir's safe erasure and the POPL 2019 set-theoretic reading of `?`.
- [[Higher-Order Contracts]]: the run-time checks that strong arrows let Elixir skip.
- [[Occurrence Typing and Narrowing]]: how branches refine types, the flow analysis behind `T & t` and `T & ~t`.
- [[Subtype Checking]]: the run-time side of nominal subtyping, a much cheaper question than semantic inclusion.
- [[Bidirectional Type Checking]]: where checking against an intersection of arrows happens.
- [[Pattern Matching Compilation]] and [[Coverage Checking with Guards and GADTs]]: patterns as sets of values, exhaustiveness as emptiness.
- [[Regular Expression Engines]]: regular tree types generalize regular languages, and XDuce/CDuce types come from that line.
- [[Binary Decision Diagrams]]: ROBDDs, ZDDs and how lazy BDDs and BDTs fit the family.
- [[Logic Equivalence Checking]]: BDDs, the same data structure Elixir and CDuce use for types.
- [[Dataflow Analysis]]: where narrowing information flows.
- [[Type Error Localization]] and [[Compiler Diagnostics Design]] (planned): showing normalized types to people.
