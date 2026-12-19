---
tags:
  - gpu-programming
  - libraries
  - code-generation
  - chemical-kinetics
  - combustion
  - atmospheric-chemistry
  - jacobian
  - automatic-differentiation
  - register-pressure
  - fp32
aliases:
  - Chemistry Code Generators
  - Kinetics Code Generation
  - CEPTR
  - pyJac
  - KinetiX
  - Mechanism Code Generation
status: complete
sources:
  - https://pelephysics.readthedocs.io/en/stable/Ceptr.html
  - https://pelephysics.readthedocs.io/en/latest/QSS.html
  - https://arxiv.org/html/2405.05974v2
  - https://ar5iv.arxiv.org/html/1605.03262
  - https://arxiv.org/html/1809.01029
  - https://www.arxiv.org/pdf/1809.01029
  - https://arxiv.org/html/2411.02640v2
  - https://arxiv.org/html/2510.10005v3
  - https://arxiv.org/pdf/2503.24286
  - https://comp-physics.group/papers/cisneros-cpc-25.pdf
  - https://www.osti.gov/servlets/purl/1881665/
  - https://arxiv.org/pdf/2610.28917
  - https://gmd.copernicus.org/articles/10/3679/2017/gmd-10-3679-2017.pdf
  - https://egusphere.copernicus.org/preprints/2026/egusphere-2026-2389/egusphere-2026-2389-manuscript-version7.pdf
  - https://docs.nvidia.com/cuda/archive/13.2.2/cuda-math-api/cuda_math_api/group__CUDA__MATH__INTRINSIC__SINGLE.html
  - https://gmd.copernicus.org/articles/19/1281/2026/gmd-19-1281-2026.pdf
  - https://ar5iv.labs.arxiv.org/html/1607.03884
  - https://www.nvidia.com/en-eu/data-center/h200/
created: 2026-12-18
updated: 2026-12-19
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What a Mechanism Computes|What a Mechanism Computes]]
    - [[#Why Generate Code Instead of Interpreting|Why Generate Code Instead of Interpreting]]
    - [[#Four Ways to Get a Jacobian|Four Ways to Get a Jacobian]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Generator Pipeline|The Generator Pipeline]]
    - [[#Generated Rate Code, Line by Line|Generated Rate Code, Line by Line]]
    - [[#Worked Example - Counting Exponentials in GRI-Mech 3.0|Worked Example: Counting Exponentials in GRI-Mech 3.0]]
    - [[#Worked Example - When the Rate Kernel Spills|Worked Example: When the Rate Kernel Spills]]
    - [[#Analytic Jacobians and Their Sparsity|Analytic Jacobians and Their Sparsity]]
    - [[#QSS Species and the Code-Size Problem|QSS Species and the Code-Size Problem]]
    - [[#FP32 Rate Evaluation|FP32 Rate Evaluation]]
    - [[#Generated Linear Algebra|Generated Linear Algebra]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A chemistry code generator reads a reaction mechanism (species, reactions, rate parameters) and writes source code specialized to that one mechanism: straight-line functions for reaction rates, production rates, thermodynamics and often the analytic Jacobian. On GPUs this turns an interpreter full of table lookups and branches into code the compiler can fold, unroll and keep in registers, and the hard parts become register pressure, code size and how many `exp` calls remain.*

- **What gets generated.** Production rates (the right-hand side of the stiff ODE) in every tool; thermodynamic and transport properties in most; analytic Jacobians in pyJac, CEPTR, ChemGen and KROME-X; Jacobians by automatic differentiation in TChem (Sacado) and Pyrometheus (JAX). KinetiX, the fastest published GPU rate generator, had no Jacobian as of its Feb 2025 paper ([pyJac](https://ar5iv.arxiv.org/html/1605.03262), [QSS Jacobian paper](https://arxiv.org/html/2405.05974v2), [ChemGen](https://arxiv.org/html/2510.10005v3), [KROME-X](https://arxiv.org/pdf/2610.28917), [TChem](https://www.osti.gov/servlets/purl/1881665/), [Pyrometheus](https://arxiv.org/pdf/2503.24286), [KinetiX](https://arxiv.org/html/2411.02640v2)).
- **Analytic beats finite differences, and the gap grows with size.** ChemGen's analytic Jacobian was 9.5× faster than finite differences on GRI-Mech 3.0 (53 species) and 19.3× on FFCM-2 (96 species); pyJac-v2's sparse GPU Jacobian was 3.8 to 17.6× faster ([ChemGen](https://arxiv.org/html/2510.10005v3), [pyJac-v2](https://arxiv.org/html/1809.01029)).
- **Exponentials are the arithmetic cost.** Every Arrhenius rate needs an `exp`, every reverse rate an equilibrium constant. KinetiX cut the reverse-rate exponentials for a 129-species ethanol mechanism from 1,180 to 129 by computing one exponential per species and multiplying ([KinetiX](https://arxiv.org/html/2411.02640v2)).
- **Registers are the GPU limit.** Fully unrolled rate code for GRI-Mech 3.0 keeps 178 doubles live, and "even with the maximum number of registers available per thread (255), 404 bytes of data are spilled"; for ethanol 2,288 bytes spill ([KinetiX](https://arxiv.org/html/2411.02640v2), [[Register Pressure and Spilling]]).
- **Code size is the other limit.** A symbolic Jacobian for a reduced mechanism with quasi-steady-state (QSS) species is 2.9 MB of source with common-subexpression elimination and did not finish generating (65 GB+) without it ([QSS Jacobian paper](https://arxiv.org/html/2405.05974v2)).
- **It pays at scale.** On Frontier-class MI250X nodes, PeleLMeX with CEPTR's symbolic QSS Jacobian and a dense MAGMA solve took 44 s per step against 80 s with GMRES, and ran stably where the GMRES runs did not ([QSS Jacobian paper](https://arxiv.org/html/2405.05974v2)).

## ***The Problem***
---
*Reacting-flow and atmospheric codes spend most of their time integrating chemistry, and that integration repeatedly evaluates the same few functions for millions of cells. A general-purpose kinetics library pays for its generality on every call; a GPU pays more than a CPU, because indirect loads, branches and dynamic loops all cost registers and divergence.*

A general kinetics library such as Cantera stores a mechanism as data: arrays of reaction types, stoichiometric coefficients and rate parameters. Evaluating rates means looping over reactions, branching on each reaction's type (plain Arrhenius, third-body, falloff, pressure-log), and gathering species concentrations through index arrays. That is fine on one CPU core. On a GPU, where one thread usually handles one cell ([[Batched Stiff Chemistry Integration on GPUs]]):

- **Branches by reaction type diverge only if threads disagree**, and they do not here (every cell runs the same mechanism), but the generic loop still pays index loads and keeps parameter tables in memory instead of folding them into instructions ([[Constant Memory and the Constant Caches]], [[Read-Only Data Cache and Load Cache Hints]]).
- **Mechanism sparsity is invisible to a generic loop.** A reaction touches two to four species; a generic Jacobian treats all $n^2$ entries alike.
- **The Jacobian dominates implicit solvers.** A stiff integrator needs $\partial f / \partial y$ for its Newton iterations. Finite differences cost $n + 1$ right-hand-side evaluations and on GPUs "greatly decreased integrator performance due to thread divergence" ([Curtis et al.](https://ar5iv.labs.arxiv.org/html/1607.03884)).
- **Hand-coding is not an option.** Mechanisms run from 9 species (hydrogen) to hundreds (the 655-species networks in astrochemistry), change often, and are distributed as Chemkin or Cantera YAML files.

So every serious GPU chemistry stack includes a generator that turns the mechanism file into mechanism-specific code before compilation.

## ***Foundations***
---
*Three ideas carry the note: what the generated functions compute (mass-action rates with Arrhenius constants), why specialization helps (constants fold, loops unroll, sparsity becomes code), and the four ways to obtain a Jacobian.*

### What a Mechanism Computes

For reaction $j$ with forward and reverse rate constants $k_{f,j}$, $k_{r,j}$ and molar concentrations $C_k$, the rate of progress and the production rate of species $k$ are

$$
q_j = k_{f,j} \prod_k C_k^{\nu'_{kj}} - k_{r,j} \prod_k C_k^{\nu''_{kj}}, \qquad \dot\omega_k = \sum_j (\nu''_{kj} - \nu'_{kj})\, q_j
$$

*In words: each reaction runs forward at a rate proportional to the product of its reactant concentrations and backward in proportion to its products; a species is made or used by every reaction it appears in, weighted by how many molecules it gains or loses.* The $\nu$ are small integers, so the products are a few multiplications.

The forward constant is the modified Arrhenius form, and generators evaluate it in log space:

$$
k_f = A\,T^{\beta} e^{-E_a/(RT)} = \exp\!\left(\ln A + \beta \ln T - \frac{E_a}{R}\cdot\frac{1}{T}\right)
$$

*In words: the rate constant grows with temperature through a power law and an activation barrier; taking logs turns a `pow` and an `exp` into one `exp`, with $\ln A$ and $E_a/R$ computed once when the code is generated and $\ln T$ shared by every reaction.* ChemGen precomputes $\ln T$ this way, and pyJac, CEPTR and KROME-X precompute the constant parts of exponent arguments ([ChemGen](https://arxiv.org/html/2510.10005v3), [QSS Jacobian paper](https://arxiv.org/html/2405.05974v2), [KROME-X](https://arxiv.org/pdf/2610.28917)).

The reverse constant comes from equilibrium, $k_r = k_f / K_c$, with

$$
K_c = \exp\!\left(-\sum_k \nu_{kj}\,\frac{g_k(T)}{RT}\right)\left(\frac{p_{\text{atm}}}{RT}\right)^{\sum_k \nu_{kj}}
$$

*In words: the equilibrium constant depends on how much Gibbs free energy the reaction releases; $g_k/RT$ for every species comes from a short polynomial in $T$ (NASA-7 fits), and the pressure factor disappears when the reaction does not change the number of molecules.* This is the expensive half: naive code computes one `exp` per reversible reaction.

Falloff (Lindemann, Troe, SRI) and pressure-log (PLOG) reactions add more `exp` and `log` calls; third-body reactions add a weighted sum of all concentrations ([pyJac](https://ar5iv.arxiv.org/html/1605.03262), [ChemGen](https://arxiv.org/html/2510.10005v3)).

### Why Generate Code Instead of Interpreting

Generating code is [[Function Specialization]] taken to its limit: the mechanism is known before compilation, so it becomes part of the program ([[Multi-Stage Programming]], [[Partial Evaluation and Self-Specializing Interpreters]]). What that buys on a GPU:

| Interpreted (generic library) | Generated (mechanism-specific) |
|---|---|
| Loop over reactions with a `switch` on type | One block of straight-line code per reaction |
| $A$, $\beta$, $E_a$ loaded from arrays | $\ln A$, $\beta$, $E_a/R$ become immediate constants in the instruction stream |
| `pow(T, beta)` for every reaction | Integer $\beta$ becomes multiplications; $\beta = 0, E_a = 0$ becomes a constant |
| Third-body sums over all species | Only species with non-default efficiencies get a term |
| Dense or generic-sparse Jacobian | Only structurally non-zero entries are written, each as an expression |
| Concentrations gathered through index arrays | Concentrations are named scalars the compiler can keep in registers |

Each row is a feature of at least one published generator: integer powers expanded by KROME-X, ChemGen and KinetiX; third-body defaults skipped by ChemGen; sparse straight-line Jacobians in pyJac and CEPTR ([KROME-X](https://arxiv.org/pdf/2610.28917), [ChemGen](https://arxiv.org/html/2510.10005v3), [KinetiX](https://arxiv.org/html/2411.02640v2), [pyJac](https://ar5iv.arxiv.org/html/1605.03262)).

The cost is that each mechanism needs its own compile, and large mechanisms make large functions ([[Instruction Cache and Code Size on GPUs]]).

### Four Ways to Get a Jacobian

| Method | How | Cost per Jacobian | Who uses it |
|---|---|---|---|
| Finite differences | Perturb each component, re-evaluate $f$ | $n+1$ evaluations of $f$; branches on perturbation size | CVODE default; TChem option (forward, central, Richardson) |
| Symbolic | Differentiate expressions with a CAS (SymPy, SymEngine), then simplify and eliminate common subexpressions | One generated function; code size can explode | CEPTR (QSS mechanisms), KROME-X |
| Hand-structured analytic | Generator applies known derivative formulas per reaction type and the chain rule | One generated function; sparse by construction | pyJac, ChemGen ("mechanical differentiation") |
| Automatic differentiation | Forward-mode AD types (Sacado) or a tracing framework (JAX) differentiate the rate code itself | A small multiple of one $f$ evaluation, touching only related species | TChem, Pyrometheus |

Sources: [TChem](https://www.osti.gov/servlets/purl/1881665/) ("SACADO-based Jacobians are faster (as expected) – updates based on chain rules for related species only"), [PelePhysics QSS docs](https://pelephysics.readthedocs.io/en/latest/QSS.html), [ChemGen](https://arxiv.org/html/2510.10005v3) ("The mechanical differentiation approach is both efficient and more readable than symbolic differentiation"), [Pyrometheus](https://arxiv.org/pdf/2503.24286).

## ***How We Got Here***
---
*Atmospheric chemistry had code generators first; combustion generators grew up with GPU chemistry in the 2010s; the 2020s split into performance-portable generators (Kokkos, OCCA, array-agnostic Python) and generators that ship with their own integrator.*

```mermaid
timeline
    title Chemistry code generation and GPUs
    Pre-GPU : KPP generates Fortran and C solvers with sparse Jacobians for atmospheric chemistry
    2016-17 : pyJac v1 - analytic Jacobians in C and CUDA : KPP output translated to CUDA for EMAC
    2018 : pyJac-v2 - loopy-generated OpenCL, sparse Jacobians, SIMD and SIMT layouts
    2021 : TChem v2 - Kokkos batches with Sacado AD Jacobians
    2024 : CEPTR symbolic Jacobian for QSS mechanisms on Frontier
    2025 : KinetiX - OCCA kernels on H100 and MI250X : Pyrometheus - array-agnostic, JAX AD : ChemGen - generated rates plus integrators
    2026 : KROME-X - generated rates, Jacobian and sparse LU tables : FP32 KPP kernels in EMAC
```

| When | What | Why it mattered |
|---|---|---|
| Before GPUs | KPP (Kinetic PreProcessor) "automatically generates FORTRAN and C code" for chemical ODEs and exploits Jacobian sparsity | The template every later generator follows ([Alvanos & Christoudias](https://gmd.copernicus.org/articles/10/3679/2017/gmd-10-3679-2017.pdf)) |
| 2016–17 | pyJac v1 generates rates and analytic Jacobians for C and CUDA, checked against AD to within 0.001%, 3 to 7.5× faster than first-order finite differences and 1.1 to 2.2× faster than TChem | First open analytic-Jacobian generator with a GPU target ([pyJac](https://ar5iv.arxiv.org/html/1605.03262)) |
| 2017 | A Python source-to-source parser turns KPP's Fortran into a CUDA Rosenbrock solver, one cell per thread; 155 species and 310 reactions need about 50 KB of stack per cell; 20.4× kernel speedup on a P100 | Showed that generated code ports by translation, and that per-thread state is the limit ([Alvanos & Christoudias](https://gmd.copernicus.org/articles/10/3679/2017/gmd-10-3679-2017.pdf)) |
| 2018 | pyJac-v2 switches from fully unrolled code to loops generated with loo.py, because static generation caused "large files, long compile times, and compiler failures"; adds sparse Jacobians and SIMD/SIMT data layouts | Code size became a design constraint ([pyJac-v2](https://arxiv.org/html/1809.01029)) |
| 2021 | TChem v2 runs batches with Kokkos and differentiates rates with Sacado; it parses mechanisms at run time rather than generating code | AD as an alternative to generation ([TChem](https://www.osti.gov/servlets/purl/1881665/)) |
| Sep 2024 | NREL's symbolic QSS Jacobian in CEPTR: SymPy plus CEPTR's own chain rule, CSE, memory options | Made analytic Jacobians practical for reduced mechanisms at exascale ([QSS Jacobian paper](https://arxiv.org/html/2405.05974v2)) |
| Nov 2024 – Feb 2025 | KinetiX (ETH Zürich) generates rate, thermo and transport kernels compiled through OCCA for CUDA and HIP | GPU-specific rewriting of exponentials and unrolling ([KinetiX](https://arxiv.org/html/2411.02640v2)) |
| Mar 2025 | Pyrometheus: symbolic expression trees emitted as array-agnostic Python, C++ or Fortran; JAX for AD; Fortran with OpenACC for MFC | One generator for NumPy, JAX, lazy GPU arrays and Fortran ([Pyrometheus](https://arxiv.org/pdf/2503.24286), CPC 2025 [version](https://comp-physics.group/papers/cisneros-cpc-25.pdf)) |
| Oct 2025 | ChemGen (NRL and Stanford) generates rates, analytic Jacobians and several implicit integrators in C++ with Kokkos-ready "decorators" | Generator and integrator in one package ([ChemGen](https://arxiv.org/html/2510.10005v3)) |
| Oct 2026 | KROME-X generates rates, RHS, symbolic Jacobian and sparse-LU factor tables from a `.knet` file, all compile-time constants | Generation extended to the linear solver ([KROME-X](https://arxiv.org/pdf/2610.28917)) |

## ***How It Works***
---
*Every generator follows the same pipeline: parse and check the mechanism, transform it (reorder, reduce, find sparsity, eliminate common subexpressions), and emit code in a style the target compiler can optimize. The GPU-specific work is in the transforms and the emit style.*

### The Generator Pipeline

```mermaid
flowchart LR
    A[Mechanism file<br/>Chemkin or Cantera YAML<br/>or .knet] --> B[Parse and check<br/>mass, charge, element balance]
    B --> C[Intermediate representation<br/>typed reactions, symbols]
    C --> D[Transforms<br/>group by type, fold constants<br/>QSS elimination, sparsity<br/>CSE, species ordering]
    D --> E[Emit source<br/>C++, CUDA, HIP, Fortran<br/>or array-agnostic Python]
    E --> F[Compile<br/>nvcc, hipcc ahead of time<br/>or OCCA and NVRTC at run time]
    F --> G[Link into the ODE integrator<br/>CVODE, Rosenbrock, BDF]
```

What each step looks like in practice:

- **Input.** CEPTR converts Cantera YAML (Chemkin files go through Cantera's `ck2yaml` first) into C++ mechanism files for PelePhysics; KinetiX and ChemGen also read Cantera files; KROME-X reads its own declarative `.knet` format ([CEPTR docs](https://pelephysics.readthedocs.io/en/stable/Ceptr.html), [KinetiX](https://arxiv.org/html/2411.02640v2), [ChemGen](https://arxiv.org/html/2510.10005v3), [KROME-X](https://arxiv.org/pdf/2610.28917)).
- **Checks.** KROME-X's parser "checks conservation of mass, charge, and nuclei in every reaction" and its test suite compares 31 networks against an independent Python evaluation and checks analytic Jacobians against finite differences ([KROME-X](https://arxiv.org/pdf/2610.28917), [[Correctness Checking for Generated Kernels]]).
- **Transforms.** KinetiX reorders the mechanism and groups reactions by type; KROME-X splits rates into those that depend only on temperature (computed once per call) and the rest, and compiles out unconfigured processes ([KinetiX](https://arxiv.org/html/2411.02640v2), [KROME-X](https://arxiv.org/pdf/2610.28917)).
- **Emit style.** KROME-X emits "C++17 written in a C-like style" with no exceptions, virtual functions or dynamic containers, so the same code compiles as CUDA and HIP; ChemGen lets a configuration file add `KOKKOS_INLINE_FUNCTION` and swap container types; Pyrometheus emits code that "processes array-valued expressions but does not specify their semantics", so NumPy, JAX or a lazy GPU array library decides how to run it ([KROME-X](https://arxiv.org/pdf/2610.28917), [ChemGen](https://arxiv.org/html/2510.10005v3), [Pyrometheus](https://arxiv.org/pdf/2503.24286), [[Performance Portability Layers - Kokkos, RAJA and C++ stdpar]]).
- **Compile.** KinetiX calls its generated routines from kernels built with OCCA, which compiles at run time ([KinetiX](https://arxiv.org/html/2411.02640v2), [[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches]]).

### Generated Rate Code, Line by Line

The shape of generated rate code for one cell per thread (illustrative: three made-up reactions with round-number constants, not any tool's output):

```cpp
__device__ void production_rates(double T, double Ctot,                    // Ctot: sum of all C[k]
                                 const double* __restrict__ C,             // C[k]: species k
                                 const double* __restrict__ eg,            // eg[k] = exp(-g_k/RT)
                                 double* __restrict__ wdot) {
  const double lnT = log(T), invT = 1.0 / T;
  // R1: H + O2 <=> O + OH   (A, beta, Ea folded at generation time)
  const double kf1 = exp(30.0 - 0.4 * lnT - 8000.0 * invT);
  const double kr1 = kf1 * (eg[H] * eg[O2]) / (eg[O] * eg[OH]);           // no pressure term: 2 -> 2
  const double q1  = kf1 * C[H] * C[O2] - kr1 * C[O] * C[OH];
  // R2: O + H2 <=> H + OH   (beta = 2, Ea = 0 here: no exp at all)
  const double kf2 = 5.0e4 * T * T;
  const double q2  = kf2 * C[O] * C[H2] - kf2 * (eg[O] * eg[H2]) / (eg[H] * eg[OH]) * C[H] * C[OH];
  // R3: H + O + M -> OH + M   (third body; written irreversible here for brevity)
  const double M   = Ctot + 1.5 * C[H2] + 11.0 * C[H2O];   // only non-default efficiencies appear
  const double q3  = M * (4.0e15 * invT) * C[H] * C[O];    // beta = -1, Ea = 0: a multiply
  wdot[H]  = -q1 + q2 - q3;   wdot[O2] = -q1;   wdot[O] = q1 - q2 - q3;
  wdot[OH] =  q1 + q2 + q3;   wdot[H2] = -q2;
}
```

- `lnT`, `invT`: one `log` and one division shared by every reaction in the mechanism.
- `kf1 = exp(30.0 - 0.4*lnT - 8000.0*invT)`: the Arrhenius form in log space; $\ln A$ and $E_a/R$ are literals, so this is two fused multiply-adds and one `exp`.
- `kr1 = kf1 * (eg[H]*eg[O2]) / (eg[O]*eg[OH])`: the reverse rate without its own `exp`. If $e_k = \exp(-g_k/RT)$ is computed once per species, then $1/K_c = \prod_k e_k^{-\nu_k}$ is a product of those values. This is the idea behind KinetiX's reverse-rate rewrite ([KinetiX](https://arxiv.org/html/2411.02640v2)); the "combined into a single fraction" detail is also theirs.
- `kf2 = 5.0e4 * T * T`: the special case KinetiX, ChemGen and KROME-X all detect, where $E_a = 0$ and $\beta$ is an integer, so the rate constant is a polynomial in $T$.
- `4.0e15 * invT`: the same special case with $\beta = -1$, so even a negative integer power costs one multiply by the shared `invT`.
- `M = Ctot + 1.5*C[H2] + 11.0*C[H2O]`: the third-body concentration written as the total plus corrections, so only species whose efficiency differs from 1 cost anything (ChemGen's default-efficiency rule).
- `wdot[...]`: the stoichiometric sums written out; each species gets exactly the reactions it appears in, which is mechanism sparsity turned into code.

Every intermediate is a named scalar, so the compiler can schedule them freely. The catch is that it also tries to keep all of them in registers.

### Worked Example - Counting Exponentials in GRI-Mech 3.0

GRI-Mech 3.0 has 53 species and 325 reactions ([KinetiX](https://arxiv.org/html/2411.02640v2)). Counting transcendental calls for forward constants (this note's arithmetic, treating every reaction as plain Arrhenius):

| Form | Per reaction | Whole mechanism |
|---|---|---|
| `A * pow(T, b) * exp(-Ea/(R*T))` | `pow` (itself a `log` and an `exp` inside) plus `exp` | ≈ 650 `exp` + 325 `log` |
| `exp(lnA + b*lnT - (Ea/R)*invT)` | one `exp` | 325 `exp` + 1 `log` |
| Same, minus integer-$\beta$, $E_a = 0$ reactions | zero for those | fewer still |

*Reading it: the log-space rewrite halves the exponentials and removes almost all logarithms before any GPU-specific trick.*

The reverse side is where per-species reuse matters. On the 129-species, 1,231-reaction ethanol mechanism, KinetiX reports ([KinetiX](https://arxiv.org/html/2411.02640v2)):

| Exponentials | Before | CPU code | GPU code |
|---|---|---|---|
| Forward rates | 1,268 | 650 | 650 (914 after the trivial-exponent cases, then 264 more reused from the adjacent reaction) |
| Reverse rates | 1,180 | 129 | 129 |

*Reading it: 129 reverse-rate exponentials for 129 species is exactly one $\exp(-g_k/RT)$ per species, after which every equilibrium constant is a product. Both versions end at 650 forward exponentials. The CPU code gets there by grouping and storing rate constants; the GPU code computes each reaction's progress rate separately to limit live variables and gets the same reuse by placing reactions with matching β and $E_a$ next to each other, so a rate constant is reused by the reaction "computed immediately afterwards" instead of being stored ([[Register-Aware Scheduling of Generated Straight-Line Code]]).*

### Worked Example - When the Rate Kernel Spills

A thread may use at most 255 32-bit registers ([[Register Pressure and Spilling]]), which is

$$
255 \times 4\ \text{B} = 1{,}020\ \text{B} \approx 127\ \text{FP64 values}.
$$

*In words: a thread can hold about 127 doubles in registers, minus whatever addresses and loop counters it also needs.*

KinetiX counted live FP64 values in its unrolled GPU rate kernels ([KinetiX](https://arxiv.org/html/2411.02640v2)):

| Mechanism | Species / reactions | Live doubles | Over the ≈127 budget | Spilled (measured) |
|---|---|---|---|---|
| H2 | 9 / 21 | 46 | none | none |
| GRI-Mech 3.0 | 53 / 325 | 178 | ≈ 51 doubles ≈ 408 B | 404 B |
| Ethanol | 129 / 1,231 | 401 | ≈ 274 doubles ≈ 2,192 B | 2,288 B |

*Reading it: the simple subtraction (this note's) lands within a few percent of the measured spills, so for unrolled rate code "live species plus live intermediates versus 127" is a usable first estimate. For ethanol the spill is larger than the cell's own state, and the transport kernel "becomes global-memory-bound on both GPUs" (paper's summary).*

This is why GPU-oriented generators order and group work to shorten live ranges rather than maximize reuse ([[Register-Aware Scheduling of Generated Straight-Line Code]]), and why pyJac-v2 went back to loops ([pyJac-v2](https://arxiv.org/html/1809.01029)). Spilled values go to local memory, cached in L1 and L2, so the damage depends on how many cells are resident ([[Occupancy and Latency Hiding]], [[GPU Memory Hierarchy]]).

### Analytic Jacobians and Their Sparsity

Differentiating $\dot\omega_k$ with respect to $C_i$ gives, for each reaction, a handful of terms: $\partial q_j / \partial C_i$ is non-zero only when species $i$ is a reactant or product of $j$ (or a third body). Third-body and falloff reactions couple to every species with a non-zero efficiency, and temperature couples to everything, which is why chemistry Jacobians are less sparse than their reactions suggest.

Densities measured by pyJac-v2 for the exact Jacobian ([pyJac-v2](https://arxiv.org/html/1809.01029)):

| Mechanism | Density |
|---|---|
| H2/CO | 71.4% |
| GRI-Mech 3.0 | 56.7% |
| USC-Mech II | 28.2% |
| iC5H11OH (isopentanol) | 11.5% |

*Reading it: small mechanisms are nearly dense, so sparse storage only pays from roughly 100 species up. Large ones are sparse enough that a dense matrix wastes most of its memory: pyJac-v2 notes that "storing the dense matrix for a single thermochemical state takes over 1 MB of data, so 50,000 states requires over 50 GB".*

How much faster analytic is than finite differences:

| Source | Setting | Analytic vs finite difference |
|---|---|---|
| pyJac v1 | CPU, single thread, 13 to 360 species | 3 to 7.5× |
| pyJac-v2 | GPU (Tesla C2075, K40m), sparse | 3.81 to 17.60× |
| ChemGen | CPU, GRI-Mech 3.0 / UCSD / FFCM-2 | 9.52× / 9.61× / 19.28× |
| CEPTR symbolic QSS | CPU, three reduced mechanisms | 1.35 to 1.99× |

Sources: [pyJac](https://ar5iv.arxiv.org/html/1605.03262), [pyJac-v2](https://arxiv.org/html/1809.01029), [ChemGen](https://arxiv.org/html/2510.10005v3), [QSS Jacobian paper](https://arxiv.org/html/2405.05974v2). pyJac-v2's abstract swaps the dense and sparse ranges relative to its body text; the table follows the body.

*Worked example: a finite-difference Jacobian for GRI-Mech 3.0 with temperature as a state variable needs $53 + 1 = 54$ extra right-hand-side evaluations. ChemGen's measured 9.5× means its analytic Jacobian costs about as much as $54 / 9.5 \approx 6$ right-hand-side evaluations (this note's division). For FFCM-2's 96 species the same reading gives $97 / 19.3 \approx 5$: the analytic cost grows roughly like one RHS, the finite-difference cost like $n$ RHS, so the ratio grows with $n$.*

The CEPTR ratios are smaller because QSS Jacobians carry the extra chain-rule term below and because CEPTR still differences the temperature row ([PelePhysics QSS docs](https://pelephysics.readthedocs.io/en/latest/QSS.html)).

### QSS Species and the Code-Size Problem

Reduced mechanisms remove fast intermediate species by assuming they are in quasi-steady state ($dC/dt \approx 0$). Their concentrations then come from a small linear system in the other species, $A\,C_{\text{QSS}} = b$, and the flow solver never transports them ([PelePhysics QSS docs](https://pelephysics.readthedocs.io/en/latest/QSS.html), [QSS Jacobian paper](https://arxiv.org/html/2405.05974v2)). Two complications:

- **Quadratic coupling.** When two QSS species meet in one reaction the system is non-linear. CEPTR offers three ways to linearize it (shrink the QSS set, drop both directions of the offending reaction, or drop one direction, the default); on 343 n-dodecane ignition cases, dropping one direction gave 8.97% ignition-delay error against 0.848% for species linearization ([QSS Jacobian paper](https://arxiv.org/html/2405.05974v2)).
- **The Jacobian needs the chain rule through QSS species.** $\partial \dot\omega_i / \partial C_j$ must include $\sum_k (\partial \dot\omega_i / \partial C_k)(\partial C_k / \partial C_j)$ for QSS species $k$. Leaving that term out gave 8.3% to 72.1% Frobenius error in the Jacobian and "typically gives wrong ignition profiles unless very small timesteps are used" ([QSS Jacobian paper](https://arxiv.org/html/2405.05974v2), [PelePhysics QSS docs](https://pelephysics.readthedocs.io/en/latest/QSS.html)).

CEPTR solves the QSS dependency graph in order (strongly connected components by Tarjan's algorithm), records expressions with SymPy and SymEngine, applies its own chain rule (about 10× faster than SymPy's), and differentiates the temperature row by finite differences ([QSS Jacobian paper](https://arxiv.org/html/2405.05974v2), [PelePhysics QSS docs](https://pelephysics.readthedocs.io/en/latest/QSS.html)). Without common-subexpression elimination ([[Classic Optimizations]]) the output explodes:

| Reduced mechanism | With CSE | Without CSE |
|---|---|---|
| 13-4-CH4 | 375 KB (2,327 subexpressions) | 98 MB |
| 35-18-N-C12H26 | 2.9 MB (16,487 subexpressions) | 65 GB+, did not finish |
| 55-33-N-C7H16 | 5.8 MB (10,960 subexpressions) | 1.5 GB |

Source: [QSS Jacobian paper](https://arxiv.org/html/2405.05974v2). Without these treatments "compilation typically failed on HPC clusters".

*Worked example (this note's): the dodecane Jacobian stores 16,487 precomputed scalars, "nearly 13 times more than the number of entries" in the Jacobian. In FP64 that is $16{,}487 \times 8 \approx 132$ KB per cell, about 129 times a thread's 1,020-byte register budget. On a GPU those temporaries can only live in local memory, which is why CEPTR's `gpu` output format inlines intermediates instead of storing them, and why it offers minimum-operation-count thresholds (5 to 10× fewer stored subexpressions) and subexpression recycling (about 45% fewer)* ([PelePhysics QSS docs](https://pelephysics.readthedocs.io/en/latest/QSS.html), [QSS Jacobian paper](https://arxiv.org/html/2405.05974v2)).

CSE trades recomputation for storage: one shared product used three times saves two multiplications and costs one stored value. On a CPU that is nearly always right; on a GPU thread the storage is the scarce resource, so the generator's threshold for "worth storing" moves up.

### FP32 Rate Evaluation

Data-center GPUs run FP32 on CUDA cores at about twice the FP64 rate (an H200 lists 67 TFLOPS FP32 against 34 TFLOPS FP64, [NVIDIA](https://www.nvidia.com/en-eu/data-center/h200/)), and FP32 has hardware-approximate intrinsics such as `__expf` ("fast approximate base $e$ exponential") ([CUDA Math API](https://docs.nvidia.com/cuda/archive/13.2.2/cuda-math-api/cuda_math_api/group__CUDA__MATH__INTRINSIC__SINGLE.html)). What has been measured:

- **KinetiX** reports production-rate throughput up to 242 GRXN/s (billion reactions per second) in FP32 on the H100 and 274 on the MI250X, but presents FP32 only briefly; its comparisons are FP64 ([KinetiX](https://arxiv.org/html/2411.02640v2)).
- **EMAC/MEDINA (2026)** runs KPP-generated Rosenbrock kernels in FP32 on A100s: 42–45% faster kernels, about 30% faster chemistry in production, species mass differences below 0.004% ([Sophocleous et al.](https://egusphere.copernicus.org/preprints/2026/egusphere-2026-2389/egusphere-2026-2389-manuscript-version7.pdf)).

The hazard is range, not precision. *Worked example (this note's): a reaction with $A = 10^{13}$ and $E_a = 100$ kcal/mol at 300 K has $\ln A - E_a/(RT) = 29.9 - 167.8 = -137.9$, so $k_f \approx 10^{-60}$: zero in FP32 (smallest subnormal about $1.4\times10^{-45}$), fine in FP64.* Underflowing a negligible rate to zero is harmless. Overflow is not: computing $K_c$ for a reaction releasing 100 kcal/mol at 300 K gives $e^{167.8} \approx 10^{73}$, infinite in FP32 (largest about $3.4\times10^{38}$), and a product such as $e_{a} \cdot e_{b}$ where one factor overflows and the other underflows gives `inf * 0 = NaN`. The per-species product trick that saves exponentials is exactly the form that can do this, so an FP32 generator must keep exponents combined in log space where the range matters, or clamp ([[Rounding-Error Analysis for GPU Kernels]], [[Low-Precision Formats - FP8, FP4 and MX]]).

### Generated Linear Algebra

The newest step is generating the solver as well as the function. KROME-X's generator "orders species by minimum degree", computes fill-in, writes the LU factor structure as constant tables, and the integrator factorizes without pivoting ("a zero pivot counts as a failed step"); it switches to this sparse path automatically when it needs "less than 10% of the floating-point operations" of dense LU ([KROME-X](https://arxiv.org/pdf/2610.28917)). The same idea underlies cuSolverRf-style refactorization and [[Batched Sparse Direct Solvers on GPUs]] and [[Level-Scheduled Sparse LU Inside One Thread Block]].

KROME-X also shows a generation trick for coupled aggregates: dependence on aggregate densities becomes a low-rank term $J_{ij} = \partial f_i/\partial n_j|_a + \sum_k (\partial f_i/\partial q_k)\, w_{kj}$, cutting the rate evaluations per Jacobian of a 655-species network "from about 1300 to about 4" ([KROME-X](https://arxiv.org/pdf/2610.28917)).

## ***Where It Is Now***
---
*As of December 2026 there is no single winner: CEPTR is the production generator inside the exascale combustion stack, KinetiX holds the best published GPU rate throughput but lacks Jacobians, Pyrometheus and ChemGen push portability and integrated solvers, and KROME-X brings generated Jacobians and sparse LU to astrochemistry.*

| Tool | Input | Generates | Jacobian | GPU path | Latest public result |
|---|---|---|---|---|---|
| CEPTR (PelePhysics, NREL/LBNL) | Cantera YAML | C++ rates, thermo, transport, QSS closure | Analytic; symbolic for QSS (`--qss_symbolic_jacobian`) | AMReX on CUDA and HIP; analytic Jacobian with `magma_direct` (CUDA, HIP) and `sparse_direct` (CUDA) | PeleLMeX on MI250X: 44 s/step vs 80 s with GMRES, stable to 5 ms |
| pyJac / pyJac-v2 | Chemkin, Cantera | C, CUDA (v1); OpenCL, C via loo.py (v2) | Analytic, sparse | CUDA (v1), OpenCL (v2) | 2018 GPU results on Fermi/Kepler; no newer release found in this run |
| KinetiX (ETH Zürich) | Cantera YAML | C++ rates, thermo, mixture-averaged transport | None yet (planned, with QSS) | OCCA: CUDA H100, HIP MI250X | Up to 1.7× CEPTR on GPU, 2.6× on CPU, 2.4× Cantera |
| TChem / TChem-atm (Sandia) | Chemkin, Cantera (parsed at run time) | Not generated: data-driven kernels | Sacado AD, or finite differences | Kokkos teams | TChem-atm v2.0.0 tuned on H100 and MI250X (2026) |
| Pyrometheus (UIUC, Georgia Tech) | Cantera | Array-agnostic Python, C++, Fortran | JAX AD | Lazy arrays via Pytato/loo.py; OpenACC Fortran in MFC | 6.04 TFLOP/s for source terms in MFC; 8.86 ns per point on a 1024² grid |
| ChemGen (NRL, Stanford) | Cantera | C++ rates, thermo, analytic Jacobian, integrators | "Mechanical differentiation" | Kokkos decorators; no GPU benchmark published | ≈4× over OpenFOAM's seulex on CPU |
| KROME-X | `.knet` | C++17 rates, RHS, Jacobian, sparse-LU tables, embedded tables | Symbolic, low-rank aggregate terms | Kokkos/CUDA, HIP compiled | One-thread-per-cell BDF on A100 |
| KPP (+ CUDA translation) | KPP language | Fortran, C; CUDA via source-to-source | Sparse analytic | Per-thread Rosenbrock | FP32 kernels in EMAC on A100 (2026) |

Sources: [CEPTR docs](https://pelephysics.readthedocs.io/en/stable/Ceptr.html), [PelePhysics QSS docs](https://pelephysics.readthedocs.io/en/latest/QSS.html), [QSS Jacobian paper](https://arxiv.org/html/2405.05974v2), [pyJac-v2](https://arxiv.org/html/1809.01029), [KinetiX](https://arxiv.org/html/2411.02640v2), [TChem](https://www.osti.gov/servlets/purl/1881665/), [TChem-atm](https://gmd.copernicus.org/articles/19/1281/2026/gmd-19-1281-2026.pdf), [Pyrometheus](https://arxiv.org/pdf/2503.24286), [ChemGen](https://arxiv.org/html/2510.10005v3), [KROME-X](https://arxiv.org/pdf/2610.28917), [Alvanos & Christoudias](https://gmd.copernicus.org/articles/10/3679/2017/gmd-10-3679-2017.pdf), [Sophocleous et al.](https://egusphere.copernicus.org/preprints/2026/egusphere-2026-2389/egusphere-2026-2389-manuscript-version7.pdf).

What stands out at the end of 2026:

- **Jacobian generation is where the payoff is.** The largest measured win in this list is not faster rates but a better Jacobian enabling a direct solve: the PeleLMeX case ran 1.8× faster per step than QSS with GMRES and, unlike it, did not go unstable ([QSS Jacobian paper](https://arxiv.org/html/2405.05974v2)).
- **Rate kernels are close to their limits on small mechanisms.** Pyrometheus's MFC source terms reached 6.04 TFLOP/s, "close to the double-precision peak"; with A100 prefetching its hydrogen kernel reached 69.5% of peak ([Pyrometheus](https://arxiv.org/pdf/2503.24286)). The open work is large mechanisms, where spilling decides speed ([KinetiX](https://arxiv.org/html/2411.02640v2)).
- **Performance portability is the default.** Every generator released since 2024 targets both NVIDIA and AMD, through Kokkos, OCCA, AMReX or array abstractions; none is CUDA-only ([[ROCm and HIP]]).
- **Reduced precision is arriving in atmospheric chemistry first**, through KPP-generated kernels, not in combustion generators ([Sophocleous et al.](https://egusphere.copernicus.org/preprints/2026/egusphere-2026-2389/egusphere-2026-2389-manuscript-version7.pdf)).

## ***Trade-offs & Open Problems***
---
*Generation trades generality, compile time and code size for speed. The unsolved questions are how to keep large mechanisms out of local memory, how far to trust FP32, and whether AD can match hand-structured Jacobians on GPUs.*

- **Unroll or loop.** Fully unrolled code gives the compiler every constant but grows with the mechanism; pyJac v1's unrolled output caused "compiler failures", and its successor uses loops over reaction-type tables ([pyJac-v2](https://arxiv.org/html/1809.01029)). Large straight-line kernels can also outgrow the instruction cache ([[Instruction Cache and Code Size on GPUs]]). No published generator chooses between the two per reaction group automatically.
- **Storing vs recomputing subexpressions.** CSE that is right for a CPU can push a GPU thread's working set into local memory; CEPTR exposes this as user knobs (`hformat`, operation-count thresholds) rather than a cost model ([PelePhysics QSS docs](https://pelephysics.readthedocs.io/en/latest/QSS.html)).
- **Exponential count vs live range.** Reusing exponentials saves arithmetic but can keep more values live. KinetiX avoids the trade on the GPU by ordering reactions with matching parameters next to each other, so its GPU code reaches the same 650 forward exponentials as its CPU code without a stored table; the general version of the trick is in [[Register-Aware Scheduling of Generated Straight-Line Code]] ([KinetiX](https://arxiv.org/html/2411.02640v2)).
- **One thread or several per cell.** All the generators above assume one cell per thread; a large mechanism spread over a warp or block ([[Block-per-Cell Implicit Integrators on GPUs]]) would need generated code that splits reactions across threads and reduces production rates ([[Segmented Reductions and Sorts on GPUs]], [[Warp-Cooperative Rate Evaluation for Large Mechanisms]]). pyJac-v2 generated this "deep vectorization", but its deep code needed FP64 atomics that the Intel and NVIDIA OpenCL runtimes lacked, so it ran only on POCL, a CPU runtime where neither deep nor shallow code got any speedup; it was never measured on a GPU ([pyJac-v2](https://www.arxiv.org/pdf/1809.01029)).
- **FP32 safety.** Range overflow in equilibrium constants (worked above) is the predictable failure. The 2026 EMAC result shows FP32 works for that atmospheric mechanism; no combustion generator has published an FP32 validation across ignition ([Sophocleous et al.](https://egusphere.copernicus.org/preprints/2026/egusphere-2026-2389/egusphere-2026-2389-manuscript-version7.pdf)).
- **AD vs generated Jacobians on GPUs.** TChem and Pyrometheus rely on AD; this run found no head-to-head GPU benchmark of AD Jacobians against generated analytic ones on the same mechanism.
- **Temperature derivatives.** CEPTR still differences the temperature row ([PelePhysics QSS docs](https://pelephysics.readthedocs.io/en/latest/QSS.html)), and KROME-X differences tabulated rates ([KROME-X](https://arxiv.org/pdf/2610.28917)), so "analytic" Jacobians are often partly numerical.
- **Compile time per mechanism.** Every mechanism change means a regeneration and a recompile; run-time compilation (OCCA, NVRTC) hides this for users but moves it into job start-up ([[Kernel Cache Prewarming and Shipping JIT Caches]]). Compile times are not reported by KinetiX or KROME-X.
- **Verification.** Generated code is checked against Cantera states (KinetiX), AD (pyJac), finite differences (KROME-X, CEPTR) or an independent Python evaluation (KROME-X); there is no shared test suite across generators ([[Correctness Checking for Generated Kernels]]).

## ***Resources***
---
*Start with the KinetiX paper for GPU-specific rate optimizations and the QSS Jacobian paper for symbolic Jacobians at scale; pyJac-v2 is the best discussion of data layouts and sparse Jacobians.*

- Danciu & Frouzakis, "KinetiX: A performance portable code generator for chemical kinetics and transport properties", ETH Zürich, v2 Feb 2025 ([arXiv 2411.02640](https://arxiv.org/html/2411.02640v2)).
- Hassanaly et al., "Symbolic construction of the chemical Jacobian of quasi-steady state (QSS) chemistries for Exascale computing platforms", NREL, Sep 2024 ([arXiv 2405.05974](https://arxiv.org/html/2405.05974v2)).
- [CEPTR documentation](https://pelephysics.readthedocs.io/en/stable/Ceptr.html) and [PelePhysics QSS documentation](https://pelephysics.readthedocs.io/en/latest/QSS.html).
- Niemeyer, Curtis & Sung, "pyJac: analytical Jacobian generator for chemical kinetics", Comput. Phys. Commun. ([arXiv 1605.03262](https://ar5iv.arxiv.org/html/1605.03262)).
- Curtis, Niemeyer & Sung, "Using SIMD and SIMT vectorization to evaluate sparse chemical kinetic Jacobian matrices and thermochemical source terms" ([arXiv 1809.01029](https://arxiv.org/html/1809.01029)).
- Cisneros-Garibay et al., "Pyrometheus: Symbolic abstractions for XPU and automatically differentiated computation of combustion kinetics and thermodynamics" ([arXiv 2503.24286](https://arxiv.org/pdf/2503.24286); [CPC 2025](https://comp-physics.group/papers/cisneros-cpc-25.pdf)).
- Johnson et al., "ChemGen: Code Generation for Multispecies Chemically Reacting Flow Simulations" ([arXiv 2510.10005](https://arxiv.org/html/2510.10005v3)).
- Diaz-Ibarra et al., TChem v2 (Sandia, SAND2021-6265C) ([OSTI](https://www.osti.gov/servlets/purl/1881665/)).
- Lupi, Grassi & Bovino, "KROME-X", Oct 2026 ([arXiv 2610.28917](https://arxiv.org/pdf/2610.28917)).
- Alvanos & Christoudias, "GPU-accelerated atmospheric chemical kinetics in the ECHAM/MESSy (EMAC) Earth system model", GMD 10, 2017 ([PDF](https://gmd.copernicus.org/articles/10/3679/2017/gmd-10-3679-2017.pdf)).
- Sophocleous et al., FP32 chemical kinetics in EMAC, EGUsphere 2026 ([PDF](https://egusphere.copernicus.org/preprints/2026/egusphere-2026-2389/egusphere-2026-2389-manuscript-version7.pdf)).
- [CUDA Math API, single-precision intrinsics](https://docs.nvidia.com/cuda/archive/13.2.2/cuda-math-api/cuda_math_api/group__CUDA__MATH__INTRINSIC__SINGLE.html).

## ***Related Notes***
---
*The chemistry and ODE notes are where the generated code runs; the register, code-size and compilation notes explain its costs.*

- [[Batched Stiff Chemistry Integration on GPUs]] — The integrators that call the generated rates and Jacobians.
- [[Block-per-Cell Implicit Integrators on GPUs]] — Spreading one cell over a warp or block.
- [[Batched Adaptive ODE Solvers on GPUs]] — Batching strategies for any ODE.
- [[Register Pressure and Spilling]] — Why large mechanisms spill.
- [[Register-Aware Scheduling of Generated Straight-Line Code]] — Ordering, rematerialization and kernel splitting to keep generated code in registers.
- [[Instruction Cache and Code Size on GPUs]] — When unrolled generated code outgrows the cache.
- [[Occupancy and Latency Hiding]] — Registers per thread versus resident cells.
- [[GPU Memory Hierarchy]] — Where spilled values and tables live.
- [[Constant Memory and the Constant Caches]] — Folded parameters vs parameter tables.
- [[Read-Only Data Cache and Load Cache Hints]] — Mechanism tables read by every thread.
- [[Memory Coalescing]] — Per-cell vs interleaved concentration layouts.
- [[Runtime Compilation Toolchain - NVRTC, nvJitLink and Kernel Caches]] — OCCA-style run-time compilation.
- [[Kernel Cache Prewarming and Shipping JIT Caches]] — Hiding per-mechanism compiles.
- [[Query Compilation and JIT on GPUs]] — The same specialize-then-compile idea for databases.
- [[Performance Portability Layers - Kokkos, RAJA and C++ stdpar]] — Kokkos targets of ChemGen, TChem and KROME-X.
- [[ROCm and HIP]] — The AMD half of every portable generator.
- [[Numba and CuPy]] — Python-side GPU code generation.
- [[Correctness Checking for Generated Kernels]] — Testing generated code against references.
- [[Rounding-Error Analysis for GPU Kernels]] — Precision of generated rate code.
- [[Low-Precision Formats - FP8, FP4 and MX]] — FP32 and below: range vs precision.
- [[Sparse Linear Algebra on GPUs]] — Sparse Jacobian storage.
- [[Batched Small-Matrix Linear Algebra]] — Dense per-cell Newton solves.
- [[Krylov Solvers on GPUs]] — GMRES, the alternative to a generated Jacobian.
- [[Segmented Reductions and Sorts on GPUs]] — Summing reaction contributions by species.
- [[Warp-Cooperative Rate Evaluation for Large Mechanisms]] — Splitting one cell's reactions across a warp when one thread runs out of registers.
- [[Function Specialization]] — The compiler view of mechanism-specific code.
- [[Multi-Stage Programming]] — Generating code from data known before run time.
- [[Partial Evaluation and Self-Specializing Interpreters]] — Specializing an interpreter on its input.
- [[Classic Optimizations]] — Common-subexpression elimination and constant folding.
- [[Batched Sparse Direct Solvers on GPUs]] — cuDSS uniform batches, cuSolverRf-style refactorization and generated static-pivot LU.
- [[Level-Scheduled Sparse LU Inside One Thread Block]] — Generated static-pivot factorization split by elimination level across one block.
