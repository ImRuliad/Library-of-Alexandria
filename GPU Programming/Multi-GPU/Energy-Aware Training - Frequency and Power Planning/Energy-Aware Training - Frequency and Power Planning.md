---
aliases:
  - Energy-Aware Training
  - Energy Bloat
  - GPU Frequency Planning
  - Perseus
  - Zeus Power Limit Optimizer
tags:
  - gpu-programming
  - multi-gpu
  - power
  - energy
  - dvfs
  - pipeline-parallelism
  - training
status: complete
sources:
  - https://www.usenix.org/conference/nsdi23/presentation/you
  - https://arxiv.org/pdf/2208.06102
  - https://www.usenix.org/conference/atc23/presentation/choi
  - https://arxiv.org/html/2312.06902v3
  - https://pytorch.org/blog/zeus/
  - https://github.com/ml-energy/zeus
  - https://homes.cs.washington.edu/~patelp1/papers/llmpower-asplos24.pdf
  - https://arxiv.org/html/2605.24461v2
  - https://arxiv.org/html/2609.24205v1
  - https://arxiv.org/html/2611.05748
  - https://arxiv.org/pdf/2609.11542
  - https://arxiv.org/abs/2608.11226
  - https://arxiv.org/html/2509.10371v1
  - https://docs.nvidia.com/deploy/nvml-api/api/group__nvmlDeviceCommands.html
  - https://developer.nvidia.com/blog/optimize-data-center-efficiency-for-ai-and-hpc-workloads-with-power-profiles/
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Energy Is Power Times Time, and Both Move With the Clock|Energy Is Power Times Time, and Both Move With the Clock]]
    - [[#Two Knobs - Power Limits and Locked Clocks|Two Knobs - Power Limits and Locked Clocks]]
    - [[#Critical Paths and Slack|Critical Paths and Slack]]
    - [[#Intrinsic and Extrinsic Energy Bloat|Intrinsic and Extrinsic Energy Bloat]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#One Job, One Knob - Zeus and the Energy-Time Cost|One Job, One Knob - Zeus and the Energy-Time Cost]]
    - [[#Per-Stage Frequency Plans in Pipeline Parallelism|Per-Stage Frequency Plans in Pipeline Parallelism]]
    - [[#The Perseus Algorithm - From Profile to Frequency Plan|The Perseus Algorithm - From Profile to Frequency Plan]]
    - [[#Stragglers and Extrinsic Bloat|Stragglers and Extrinsic Bloat]]
    - [[#Setting Clocks and Limits From Code|Setting Clocks and Limits From Code]]
    - [[#Phase-Aware Tuning Beyond Pipelines|Phase-Aware Tuning Beyond Pipelines]]
    - [[#Power-Capped Clusters - Trading GPU Count for Watts|Power-Capped Clusters - Trading GPU Count for Watts]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A training job wastes energy wherever a GPU runs faster than anything waits for it: stages off a pipeline's critical path, ranks waiting for a straggler, or GPUs pushed to the top of their voltage curve. Energy-aware training finds that slack and spends it as lower clocks or lower power limits, ideally with no loss of throughput.*

- **Energy bloat is the energy you can remove with no slowdown.** Perseus (SOSP '24) splits it into *intrinsic* bloat, from unequal pipeline stages, and *extrinsic* bloat, from data-parallel pipelines that finish early and wait for a straggler. Planning a GPU frequency for every forward and backward computation cut per-iteration energy "by up to 30% with negligible or no slowdown" ([Chung et al.](https://arxiv.org/html/2312.06902v3)).
- **Single jobs have a sweet spot below maximum power.** Zeus (NSDI '23) jointly picks batch size and GPU power limit; on V100 it cut energy-to-accuracy by 15.3% to 75.8%, with power-limit tuning alone worth 3.0% to 31.5% ([You et al.](https://arxiv.org/pdf/2208.06102)).
- **Whole clusters trade watts for GPU count.** Under a fixed site budget, Meta found GB200s at 1,000 W lose about 5% per-GPU performance for 16.7% less power, so more GPUs fit and cluster throughput rises 9% versus 1,200 W ([Meta](https://arxiv.org/html/2605.24461v2)).
- **The knobs are plain NVML calls.** `nvmlDeviceSetPowerManagementLimit` (milliwatts) and `nvmlDeviceSetGpuLockedClocks` (MHz, Volta and newer) both need root and reset on reboot or driver reload ([NVML](https://docs.nvidia.com/deploy/nvml-api/api/group__nvmlDeviceCommands.html)).
- **Now (Dec 2026):** Zeus ships both a power-limit optimizer and Perseus as a pipeline frequency optimizer ([PyTorch blog](https://pytorch.org/blog/zeus/)); NVIDIA's Max-Q training profiles report 1% slowdown for 5% datacenter power savings on B200 ([NVIDIA](https://developer.nvidia.com/blog/optimize-data-center-efficiency-for-ai-and-hpc-workloads-with-power-profiles/)); 2026 work extends per-phase clock control to data loading stalls, RL post-training on H100 and GB200, and power-flexible H200 clusters ([PAFT](https://arxiv.org/html/2609.24205v1), [EE-RL](https://arxiv.org/html/2611.05748), [PFI](https://arxiv.org/pdf/2609.11542)).

## ***The Problem***
---
*Large training jobs run every GPU at full speed by default, but a synchronous job only goes as fast as its slowest path. Everything faster than that path burns energy and then waits.*

A training iteration is a graph of computations with dependencies. In pipeline parallelism the model is cut into stages, and the cuts are never perfectly even; in data parallelism several pipelines must finish before the gradient all-reduce. Both create GPUs that finish early and idle.

| Where the waste comes from | What it looks like | Why default settings waste it |
|---|---|---|
| **Unequal pipeline stages** | A short stage finishes its forward pass and waits for a longer neighbor | It ran at full clock to reach a wait sooner |
| **A straggler pipeline** | One data-parallel replica is slow (thermal throttling, a bad link, slow I/O); the others idle at the all-reduce | Every other GPU raced to a barrier |
| **The top of the voltage curve** | The last few hundred MHz cost far more power than they return in speed | Boost clocks chase maximum speed, not joules |
| **Slow input or host work** | GPUs idle between iterations waiting for data loading or preprocessing | The GPU part still runs at full clock |
| **Power swings** | Training draws near TDP in compute and far less in communication, in lockstep across thousands of GPUs | The facility must provision for the peak ([[GPU Power, Thermals and Power Smoothing]]) |

The scale makes this matter. Microsoft measured training clusters peaking at 97% of provisioned power, leaving "a very small headroom (about 3%)" for oversubscription versus about 21% for inference ([Patel et al., ASPLOS '24](https://homes.cs.washington.edu/~patelp1/papers/llmpower-asplos24.pdf)). Power, not GPUs, is now the scarce input at large sites ([Meta](https://arxiv.org/html/2605.24461v2), [[GPU Cluster Infrastructure]]).

## ***Foundations***
---
*Four ideas carry the rest: why energy can fall when the clock falls, the two ways to lower it, why only the critical path needs full speed, and the two kinds of waste that come from not knowing where the critical path is.*

### Energy Is Power Times Time, and Both Move With the Clock

$$
E = \bar{P} \cdot t, \qquad P_{\text{dyn}} \approx a\,C\,V^2 f
$$

*In words: energy is average power times time. Dynamic power grows with the clock $f$ and with the square of the supply voltage $V$, and higher clocks need higher voltage, so power rises much faster than speed near the top of the curve* ([[GPU Power, Thermals and Power Smoothing]] has the full equation).

Lowering the clock does two things at once: power falls (good) and the work takes longer (bad, because static power and the rest of the server keep drawing for the extra time). The product is U-shaped, so there is a **minimum-energy frequency** below the maximum but above the minimum. Zeus found that none of four GPU generations it tested (P100, V100, RTX6000, A40) is fully power proportional, and that drawing maximum power yields diminishing returns ([You et al.](https://arxiv.org/pdf/2208.06102)).

**Worked example (Meta's GB200 numbers).** At a 1,000 W limit versus 1,200 W, per-GPU performance falls about 5% and power about 16.7% ([Meta](https://arxiv.org/html/2605.24461v2)). Energy per step is power over performance:

$$
\frac{E_{1000}}{E_{1200}} = \frac{0.833}{0.95} \approx 0.877
$$

*In words: each step costs about 12% less energy and takes about 5% longer.* Whether that trade is worth it depends on what is scarce, time or power, which is exactly the choice Zeus and cluster planners formalize below.

### Two Knobs - Power Limits and Locked Clocks

| Knob | What it sets | Behavior | NVML call |
|---|---|---|---|
| **Power limit** (power cap) | A ceiling on board power; DVFS picks whatever clock fits | Clock floats with the workload; light phases keep their speed | `nvmlDeviceSetPowerManagementLimit`, milliwatts, Kepler and newer ([NVML](https://docs.nvidia.com/deploy/nvml-api/api/group__nvmlDeviceCommands.html)) |
| **Locked GPU clocks** | A min/max range for the SM (graphics) clock | Predictable speed, so a planner can reason about time | `nvmlDeviceSetGpuLockedClocks`, MHz, Volta and newer (same source) |
| **Locked memory clocks** | A min/max range for the memory clock | Rarely helps training; lowering memory clocks can waste energy | `nvmlDeviceSetMemoryLockedClocks`, MHz, Ampere and newer (same source) |

The two main knobs behave differently. On a DGX A100, Microsoft found both cut peak server power "by up to 20%", but power capping kept troughs high and was better at damping swings, while frequency locking lowered overall consumption and was better for reclaiming power on demand; frequency capping cut peak server power 22% for a 10% performance hit on Flan-T5 and GPT-NeoX ([Patel et al.](https://homes.cs.washington.edu/~patelp1/papers/llmpower-asplos24.pdf)). On H200, a power cap lowers the SM clock but leaves the memory clock alone, so memory-bound jobs lose less throughput under the same cap than compute-bound ones ([Colangelo et al.](https://arxiv.org/pdf/2609.11542)).

Rule of thumb: **power limits** suit coarse, whole-job or whole-cluster budgets (Zeus, Meta); **locked clocks** suit fine-grained plans where a scheduler needs to know how long each piece of work will take (EnvPipe, Perseus, PAFT).

### Critical Paths and Slack

An iteration is a directed acyclic graph (DAG): nodes are forward and backward computations on each stage, edges are data dependencies (activations forward, gradients backward). The **critical path** is the longest chain through the graph; its length is the iteration time. Any computation off that path has **slack**: it can take longer without delaying the iteration. Slack is free energy savings, because a slower clock on that node lowers its power while the iteration time stays the same.

The subtlety is that the critical path is a property of the whole schedule, not of a single stage. In 1F1B and GPipe schedules, warm-up, steady state and cool-down phases interleave, and a node can be critical in one phase and slack in another. Perseus showed that guessing "the last stage is the bottleneck" is right only with probability $1/N$ for $N$ stages ([Chung et al.](https://arxiv.org/html/2312.06902v3)).

### Intrinsic and Extrinsic Energy Bloat

Perseus defines energy bloat as "the portion of energy consumption that can be removed without slowdown" ([Chung et al.](https://arxiv.org/html/2312.06902v3)):

| Bloat | Cause | Inside or across pipelines | Fix |
|---|---|---|---|
| **Intrinsic** | "computation imbalance" across pipeline stages | Inside one pipeline | Slow non-critical computations until they just meet the critical path |
| **Extrinsic** | One data-parallel pipeline is a straggler; the rest wait at the synchronization point | Across pipelines | Slow every non-straggler pipeline down to the straggler's pace, but never past its minimum-energy point |

## ***How We Got Here***
---
*The field moved from studying whether GPU DVFS saves energy at all, to tuning one knob per job, to planning a frequency for every computation in a pipeline, to treating the whole cluster's power budget as a design variable.*

```mermaid
timeline
    title Energy-aware training
    2010s : GPU DVFS studies : about 20% energy saved for 4% slowdown on Fermi
    2023 : Zeus (NSDI) : batch size plus power limit per job
         : EnvPipe (ATC) : lower SM clock into pipeline bubbles
    2024 : Characterizing LLM power (ASPLOS) : training clusters peak at 97% of provisioned power
         : Perseus (SOSP) : time-energy frontier and per-computation frequency plans
    2025 : NVIDIA power profiles : Max-Q training presets in Slurm
         : MICRO thermal study : hot rear GPUs throttle in HGX H200
    2026 : Meta 100 MW GB200 : provision at 960 W, Dimmer dynamic capping
         : PAFT, EE-RL, PFI : phase-aware clocks, RL post-training, power-flexible jobs
```

- **DVFS for energy (2010s).** Studies on Fermi-era GPUs found DVFS could cut energy about 20% for about 4% performance loss, though lowering memory clocks could waste energy ([[GPU Power, Thermals and Power Smoothing]]).
- **Zeus (2023).** You, Chung and Chowdhury (Michigan) framed GPU energy as a tunable cost and searched batch size with a bandit while profiling power limits just in time ([NSDI '23](https://www.usenix.org/conference/nsdi23/presentation/you)).
- **EnvPipe (2023).** Choi et al. (KAIST, Ajou, UNIST) reordered pipeline units so bubbles follow them, then lowered SM frequency to stretch work into the bubbles: up to 25.2% savings on 4 GPUs and 28.4% on 16, with under 1% slowdown ([USENIX ATC '23](https://www.usenix.org/conference/atc23/presentation/choi)).
- **Perseus (2024).** Chung, Gu, Jang and colleagues generalized beyond EnvPipe's point solution: compute the whole iteration time versus energy frontier once, then pick a point on it as stragglers come and go ([SOSP '24](https://arxiv.org/html/2312.06902v3)).
- **Cluster power as the constraint (2024-2026).** Microsoft's characterization showed training leaves almost no power headroom ([Patel et al.](https://homes.cs.washington.edu/~patelp1/papers/llmpower-asplos24.pdf)); Meta then sized a 150 MW GB200 site around a below-TDP operating point and built dynamic capping on top ([Meta](https://arxiv.org/html/2605.24461v2)).

## ***How It Works***
---
*Every method follows the same loop: measure time and energy per unit of work at several settings, decide how much slack each unit has, and pick the cheapest setting that keeps the critical path intact. They differ in the unit (job, stage, computation, phase, cluster) and the knob (power limit or clock).*

### One Job, One Knob - Zeus and the Energy-Time Cost

Zeus asks the user how much they value energy against time and turns that into one number to minimize ([You et al.](https://arxiv.org/pdf/2208.06102)):

$$
C(b, p;\eta) = \eta \cdot \text{ETA}(b,p) + (1-\eta)\cdot \text{MAXPOWER}\cdot \text{TTA}(b,p)
$$

*In words: cost is a weighted sum of energy-to-accuracy (ETA) and time-to-accuracy (TTA), with time converted to joules by multiplying by the GPU's maximum power limit, so both terms share a unit.* Here $b$ is batch size, $p$ the power limit, $\eta = 1$ means "only energy matters" and $\eta = 0$ "only time matters"; $\text{ETA} = \text{TTA} \times \text{AvgPower}$.

**Worked example.** Take MAXPOWER = 300 W (a V100 SXM2's top limit). Setting A reaches accuracy in 10 h at an average 280 W (ETA 2.8 kWh); setting B, a lower power limit, takes 11 h at 220 W (ETA 2.42 kWh).

| | $\eta = 0.5$ | $\eta = 0.2$ |
|---|---|---|
| A | $0.5(2.8) + 0.5(0.3 \times 10) = 2.90$ kWh | $0.2(2.8) + 0.8(3.0) = 2.96$ kWh |
| B | $0.5(2.42) + 0.5(0.3 \times 11) = 2.86$ kWh | $0.2(2.42) + 0.8(3.3) = 3.12$ kWh |

*In words: a user who weighs energy and time equally should take the lower power limit; a user who cares mostly about time should not.* The numbers are illustrative; the method is the paper's.

How Zeus searches:

- **Power limit, just in time.** During the first epoch at a new batch size it slices the epoch at iteration boundaries, tries a different power limit per slice (about five seconds each gave stable readings), and keeps the one with the lowest per-epoch cost.
- **Batch size, as a bandit.** Each batch size is an arm; Gaussian Thompson sampling picks which to run next, pruning sizes that miss the target accuracy and stopping runs whose cost passes $\beta = 2$ times the best seen.
- **Results.** On V100 across six workloads, ETA fell 15.3% to 75.8% versus maximum power and the default batch size; power-limit tuning alone gave 3.0% to 31.5%, batch size alone 3.4% to 65.0% ([You et al.](https://arxiv.org/pdf/2208.06102)).

Today the power-limit half is a few lines in the Zeus library, with selectable objectives such as `MaxSlowdownConstraint(factor=1.1)` ("Minimize energy while tolerating at most 10% slowdown") ([PyTorch blog](https://pytorch.org/blog/zeus/)):

```python
from zeus.monitor import ZeusMonitor
from zeus.optimizer.power_limit import GlobalPowerLimitOptimizer, MaxSlowdownConstraint

monitor = ZeusMonitor(gpu_indices=[0, 1, 2, 3])
plo = GlobalPowerLimitOptimizer(monitor, MaxSlowdownConstraint(factor=1.1))

for epoch in range(100):
    plo.on_epoch_begin()
    for x, y in train_dataloader:
        plo.on_step_begin()
        loss = criterion(y, model(x)); loss.backward(); optim.step()
        plo.on_step_end()
    plo.on_epoch_end()
```

- **Lines 1-2:** import the energy monitor (which reads NVML's energy counter, see [[GPU Energy Measurement and Telemetry]]) and the optimizer.
- **Line 4:** watch four GPUs.
- **Line 5:** one power limit for all four GPUs, chosen to minimize energy with at most 10% slowdown.
- **Lines 7-13:** the training loop tells the optimizer where epochs and steps begin and end; it profiles limits during early steps and then applies the winner.

Zeus picks one setting for the whole job. That cannot exploit the fact that, inside one iteration, some GPUs are busy on the critical path while others are not.

### Per-Stage Frequency Plans in Pipeline Parallelism

In a pipeline, each microbatch's forward and backward pass on each stage is a box on a timeline. Uneven stages leave gaps between boxes on the lighter stages. EnvPipe and Perseus both slow the boxes that sit before a gap so they end just as the gap would have ended ([EnvPipe](https://www.usenix.org/conference/atc23/presentation/choi), [PyTorch blog](https://pytorch.org/blog/zeus/)).

**Idealized worked example.** Suppose stage 2 of a 4-stage pipeline needs 12 ms per microbatch forward pass and stage 4 needs 9 ms, both at a 1,410 MHz SM clock (the A100's boost clock), and suppose stage 4's forward boxes are off the critical path in steady state. If compute time scaled as $1/f$, stage 4 could run at

$$
f = 1410 \times \frac{9}{12} \approx 1058 \text{ MHz}
$$

*In words: stretch 9 ms of work to fill 12 ms by running at three quarters of the clock.* Two things make reality messier, and they are why Perseus measures instead of assuming: time does not scale exactly as $1/f$ (memory-bound parts barely slow down), and whether a box is critical changes across warm-up, steady state and cool-down. Perseus also maps each planned time to "the slowest frequency that still runs no slower than planned", since GPUs offer discrete clock steps (15 MHz on A100, per [PAFT](https://arxiv.org/html/2609.24205v1)).

Measured gains from planning per computation (intrinsic bloat only, testbed, [Chung et al.](https://arxiv.org/html/2312.06902v3)):

```mermaid
xychart-beta
    title "Perseus energy savings, intrinsic only, A40, 8 stages (%)"
    x-axis ["GPT-3 2.7B", "BERT 1.3B", "T5 3B", "Bloom 3B", "Wide-ResNet 1.5B"]
    y-axis "Energy saved (%)" 0 --> 30
    bar [21.1, 15.7, 28.5, 22.4, 20.4]
```

The matching slowdowns were 0.0% to 0.2%. On A100 with 4 stages, savings were smaller (3.2% to 13.2%) with up to 2.3% slowdown, and Perseus realized about 74% (A100) and 89% (A40) of the savings that minimum-energy frequencies would allow. In emulation at GPT-3 175B scale on A100, intrinsic-only savings were 15.2% at 12 microbatches and 13.3% at 96 (same source).

### The Perseus Algorithm - From Profile to Frequency Plan

```mermaid
flowchart LR
    subgraph Client["Per-rank client (framework-specific)"]
        P["Profile each computation type<br/>at each frequency, high to low"]
        S["Set SM clock per computation<br/>via NVML, asynchronously"]
    end
    subgraph Server["Cluster-wide server"]
        F["Fit time-energy curve<br/>a·e^(bt)+c per computation"]
        C["Build frontier: start at T*,<br/>shorten by τ via min s-t cuts"]
        L["Lookup table: iteration time T' -> plan"]
    end
    P --> F --> C --> L --> S
    X["Straggler notice<br/>(id, delay, degree)"] --> L
```

1. **Profile online.** During the first tens of iterations, the client times each forward and backward computation type and reads its energy at each SM frequency, from highest to lowest, for about five iterations each, stopping once lower frequencies are strictly worse. It also profiles $P_{\text{blocking}}$, the power a GPU draws while blocked on communication, once per GPU model ([Chung et al.](https://arxiv.org/html/2312.06902v3)).
2. **Relax to continuous curves.** With discrete frequencies the exact problem is NP-hard (the paper's Theorem 4.1), so each computation's measurements are fit to $a\,e^{bt} + c$.
3. **Walk the frontier with graph cuts.** Start from the minimum-energy schedule (iteration time $T^*$). Repeatedly shorten the iteration by a unit $\tau$ (1 ms in the experiments): drop non-critical nodes, then find a minimum s-t cut on the critical sub-DAG with energy slopes as capacities (Edmonds-Karp max-flow). The nodes in the cut are the cheapest set to speed up. Stop at $T_{\min}$, everything at maximum clock.
4. **Serve plans by lookup.** The server caches one frequency plan per iteration time; the client applies the plan with `controller.set_speed(type)` before each computation.

Cost: profiling added about 13 minutes of training time on average for A100 workloads, the optimizer about 6.5 minutes (up to 15.7 for Bloom 3B), and only 87 s for GPT-3 175B on 8,192 GPUs, because only one data-parallel pipeline needs optimizing (same source).

### Stragglers and Extrinsic Bloat

If one pipeline is slow, its iteration time $T'$ sets everyone's pace. Perseus picks each non-straggler's target time as

$$
T_{\text{opt}} = \min(T^*,\, T')
$$

*In words: slow down to match the straggler, but never past your own minimum-energy point, because going slower than $T^*$ costs more energy, not less* ([Chung et al.](https://arxiv.org/html/2312.06902v3)).

**Worked example.** A pipeline has $T_{\min} = 1.00$ s and $T^* = 1.25$ s.

| Straggler time $T'$ | $T_{\text{opt}}$ | What the healthy pipelines do |
|---|---|---|
| No straggler (1.00 s) | 1.00 s | Run the intrinsic-only plan at full speed |
| 1.20 s | 1.20 s | Slow down just enough to arrive with the straggler |
| 1.50 s | 1.25 s | Slow only to $T^*$; wait the remaining 0.25 s at blocking power |

With $T'/T = 1.2$ on A100 GPT-3 1.3B, intrinsic plus extrinsic savings reached about 15.5%, versus 8.3% for EnvPipe. Perseus assumes stragglers are known in advance and persistent (thermal or power throttling, I/O bottlenecks), not transient (same source). Detecting such stragglers is its own field ([[Gray and Fail-Slow Failures]]), and thermal placement matters: in HGX H200 nodes rear GPUs ran hotter and throttled more, and a node power fault made GPUs "more than 4× slower" ([Go et al., MICRO '25](https://arxiv.org/html/2509.10371v1)).

### Setting Clocks and Limits From Code

Every system above ends in the same few NVML calls ([NVML](https://docs.nvidia.com/deploy/nvml-api/api/group__nvmlDeviceCommands.html)):

```python
import pynvml
pynvml.nvmlInit()
h = pynvml.nvmlDeviceGetHandleByIndex(0)
pynvml.nvmlDeviceSetPowerManagementLimit(h, 250_000)   # 250 W cap
pynvml.nvmlDeviceSetGpuLockedClocks(h, 1050, 1050)     # pin SM clock
# ... run the slack-heavy computation ...
pynvml.nvmlDeviceResetGpuLockedClocks(h)               # back to default
```

- **Lines 1-3:** load NVML and get a handle to GPU 0.
- **Line 4:** cap board power at 250 W; the unit is milliwatts.
- **Line 5:** lock the SM clock to 1,050 MHz by giving the same minimum and maximum; Volta or newer.
- **Line 7:** release the lock so DVFS boosts normally again.

Three practical constraints shape real designs:

- **Privilege.** All setters "require root/admin permissions", and settings vanish on reboot or driver reload, so production systems run a privileged daemon per node (same source).
- **Switching latency.** Average frequency switches took 8.4 ms on A100, 32 ms on GH200 and 121 ms on V100, with some pairs ranging "from a few microseconds to seconds" ([PAFT](https://arxiv.org/html/2609.24205v1)). Perseus therefore sets clocks asynchronously, and per-computation plans only pay off when computations last much longer than a switch.
- **Shared nodes.** Clocks and limits are per GPU, not per process, so a plan conflicts with other tenants under [[MIG and MPS - Sharing a GPU]].

### Phase-Aware Tuning Beyond Pipelines

The same slack idea applies wherever some phase waits on another:

| System | Unit of planning | Where the slack comes from | Reported result |
|---|---|---|---|
| **PAFT** (2026) | Per GPU, per phase (load, preprocess and H2D, forward, backward, optimizer, sync) | Slow data loading, CPU preprocessing, computation imbalance, sync stalls | Up to 46% energy saved, 4% average overhead, on 4x A100 ([PAFT](https://arxiv.org/html/2609.24205v1)) |
| **EE-RL** (NVIDIA, Nov 2026) | One clock for rollout generation, one for training | RL alternates generation and training, which stress GPUs differently | Up to 28.2% less energy per valid training token in H100 and GB200 sweeps; online controller up to 16.9% with under 2% throughput loss ([EE-RL](https://arxiv.org/html/2611.05748)) |
| **RL power controller** (Jul 2026) | Generation concurrency inside GRPO | Adjusts the workload, not the clock, to hold a power budget | 87.2% fewer budget violations at 72B on A100s ([Curcio](https://arxiv.org/abs/2608.11226)) |

PAFT inserts timing probes into the training script and NCCL, builds a baseline at maximum frequency, and lowers clocks on GPUs that would stall anyway, within a slowdown threshold (default 5%). Against Zeus and GEEPAFS, which averaged 13% overhead, it reported lower overhead and better energy-delay product ([PAFT](https://arxiv.org/html/2609.24205v1)). Communication phases are the other obvious target, and overlapping compute with communication ([[Compute-Communication Overlap for Tensor Parallelism]]) shrinks that slack while raising peak temperature ([Go et al.](https://arxiv.org/html/2509.10371v1)).

### Power-Capped Clusters - Trading GPU Count for Watts

At site scale the question flips: with a fixed number of megawatts, what per-GPU limit maximizes total throughput? Meta's model ([Meta](https://arxiv.org/html/2605.24461v2)):

$$
g(p) = \frac{1}{\delta}\left(p + \frac{P_{\text{fix}}}{n_r} + P_{\text{net}}\right), \quad N(p) = \min\!\left(\left\lfloor \frac{P_{\text{total}}}{g(p)} \right\rfloor, N_{\max}\right), \quad T(p) = N(p)\, f(p)
$$

*In words: each GPU costs its own power limit plus its share of the rack's fixed power and the network, inflated by a derating factor $\delta \approx 0.90$. Divide the site's power by that to get how many GPUs fit, then multiply by per-GPU performance $f(p)$. Throughput is site power times performance per watt.*

| Per-GPU limit (GB200) | Per-GPU performance | Per-GPU power | Cluster throughput |
|---|---|---|---|
| 1,200 W | baseline | baseline | baseline |
| 1,000 W | -5% | -16.7% | +9% |
| 900 W | -12% | -25% | +6% |

**Worked example: why +9%, not +14%?** Performance per watt of the GPU alone improves $0.95/0.833 \approx 1.14$, but each GPU also carries non-GPU power that does not shrink with the cap. If the non-GPU share per GPU is $X$, the throughput ratio is $0.95 \times (1200 + X)/(1000 + X)$. Setting that to 1.09 and solving gives $X \approx 360$ W. *In words: the paper's numbers imply roughly 360 W of host, network and rack overhead per GPU, which dilutes the gain.* (That $X$ is a back-calculation from the table, not a figure the paper states.)

In practice Meta provisioned at 960 W (80% of TDP), a scenario its Table 4 sizes at 86K GPUs versus 74K at 1,200 W for "around 11% increase in the cluster throughput"; about 83K were deployed, and calibrated telemetry later let the operating limit rise to 1,020 W for 2% to 3% more performance. Its **Dimmer** system caps dynamically: when a power device nears 97% of its limit, averaged over seven seconds, it lowers GPU power gradually across every rack under that device, lowest-priority (smallest) jobs first, and holds the cap for a timer period (six extra minutes in one case) before restoring 1,020 W ([Meta](https://arxiv.org/html/2605.24461v2)).

Jobs differ in how gracefully they take a cap. A 2026 study of 131 H200 training runs defined a Power Flexibility Index (fractional power cut over fractional throughput loss): values ranged from 1.10 to 2.67, with group medians of 2.10 for MoE fine-tuning, 1.43 for MoE pretraining and 1.27 for dense jobs, so a cluster under a power cut should squeeze the flexible jobs first ([Colangelo et al.](https://arxiv.org/pdf/2609.11542)).

## ***Where It Is Now***
---
*As of December 2026, per-job power limits are a library call and vendor presets, per-computation pipeline plans exist in open source but have been evaluated mainly on A100-class GPUs, and the most active work is at the two ends: phase-aware clocks inside new workloads such as RL, and power-flexible scheduling across whole sites.*

| Layer | State (Dec 2026) | Source |
|---|---|---|
| **Single job** | Zeus `GlobalPowerLimitOptimizer` with Time, Energy, ZeusCost and MaxSlowdownConstraint objectives; HuggingFace Trainer callback | [PyTorch blog](https://pytorch.org/blog/zeus/) |
| **Pipeline** | Perseus available as Zeus's pipeline frequency optimizer; published evaluation on A100 and A40, emulation to 8,192 A100s; authors expect larger gains on H100 but did not test it | [Zeus repo](https://github.com/ml-energy/zeus), [Chung et al.](https://arxiv.org/html/2312.06902v3) |
| **Vendor presets** | NVIDIA Max-Q training profiles: 1% slower for 5% datacenter power savings on B200, versus plain frequency scaling's 10% for 5%; set via Slurm `--power-profile`, `nvidia-smi`, DCGM or Redfish | [NVIDIA](https://developer.nvidia.com/blog/optimize-data-center-efficiency-for-ai-and-hpc-workloads-with-power-profiles/) |
| **Phase-aware** | PAFT (A100) and EE-RL (H100, GB200) show 17% to 46% savings with single-digit overhead in their settings | [PAFT](https://arxiv.org/html/2609.24205v1), [EE-RL](https://arxiv.org/html/2611.05748) |
| **Cluster** | Meta runs about 83K GB200s with a below-TDP operating point and Dimmer; job power elasticity is being measured on H200 for power-flexible sites | [Meta](https://arxiv.org/html/2605.24461v2), [Colangelo et al.](https://arxiv.org/pdf/2609.11542) |

Two things have changed the framing since Perseus. First, Blackwell's firmware power smoothing and power floors deliberately *burn* energy to keep grid draw flat ([[GPU Power, Thermals and Power Smoothing]]), which works against slack-based savings during communication valleys. Second, operators increasingly care about throughput per megawatt rather than joules per job, so the same frequency curves feed provisioning decisions as much as per-job tuning.

## ***Trade-offs & Open Problems***
---
*Every saving here is bought with a measurement, a model or a small risk of slowdown, and the methods that work best assume the job is steady and predictable.*

| Trade-off | Detail |
|---|---|
| **Profiling cost vs accuracy** | Perseus spends minutes profiling and planning; PAFT's authors call offline profiling unsuited to volatile environments; online search costs some throughput while it explores ([PAFT](https://arxiv.org/html/2609.24205v1), [EE-RL](https://arxiv.org/html/2611.05748)) |
| **Granularity vs switching latency** | Per-computation plans need switches far faster than the computations; 32 ms on GH200 is longer than many microbatch boxes |
| **Known vs transient stragglers** | Perseus handles persistent stragglers announced in advance; transient slowdowns are not targeted ([Chung et al.](https://arxiv.org/html/2312.06902v3)) |
| **Energy vs power swings** | Lowering clocks in valleys saves energy but deepens power swings that grids dislike; power floors flatten swings by spending energy ([Patel et al.](https://homes.cs.washington.edu/~patelp1/papers/llmpower-asplos24.pdf), [[GPU Power, Thermals and Power Smoothing]]) |
| **Savings shrink at scale** | With more pipelines under strong scaling, each has fewer microbatches and percentage savings fall; intrinsic savings vary by model (3.2% for Wide-ResNet on A100) ([Chung et al.](https://arxiv.org/html/2312.06902v3)) |
| **Root and shared GPUs** | Clock and limit setters need root and are per device, which fits dedicated training nodes, not shared clusters |
| **Measurement error** | Every method rests on GPU power sensors with known windows and lags ([[GPU Energy Measurement and Telemetry]]); Perseus's emulator underestimated savings by about 19% to 22% because it assumed constant blocking power |

Open problems:

- **Newer parallelism shapes.** Published frontier algorithms cover pipeline DAGs (GPipe, 1F1B); for general DAGs "the maximum number of points on the frontier can be exponential" ([Chung et al.](https://arxiv.org/html/2312.06902v3)). Interleaved schedules, MoE expert parallelism and context parallelism are less studied.
- **Thermal coupling.** Hot GPUs become stragglers; the MICRO '25 study argues for using cooler GPUs more aggressively rather than throttling everyone to the hottest ([Go et al.](https://arxiv.org/html/2509.10371v1)).
- **Power-flexible scheduling.** Predicting a job's tolerance to caps from telemetry is still weak: a linear model on DRAM copy activity reaches leave-one-out $R^2 = 0.52$ but only $0.25$ when a whole group of jobs is held out ([Colangelo et al.](https://arxiv.org/pdf/2609.11542)).
- **Joint planning.** Frequency plans, power smoothing floors, batch size and parallelism layout are all tuned separately today.

## ***Resources***
---
*Start with the Perseus paper (it explains bloat, the frontier and stragglers), then Zeus for single-job tuning, then Meta's paper for the cluster view.*

**Core papers**
- [Perseus: Reducing Energy Bloat in Large Model Training](https://arxiv.org/html/2312.06902v3): Chung et al., SOSP '24. Intrinsic and extrinsic bloat, the time-energy frontier, the graph-cut algorithm.
- [Zeus: Understanding and Optimizing GPU Energy Consumption of DNN Training](https://www.usenix.org/conference/nsdi23/presentation/you) ([arXiv](https://arxiv.org/pdf/2208.06102)): You, Chung and Chowdhury, NSDI '23. The energy-time cost and joint batch size and power limit search.
- [EnvPipe: Performance-preserving DNN Training Framework for Saving Energy](https://www.usenix.org/conference/atc23/presentation/choi): Choi et al., USENIX ATC '23. Lowering SM clocks into pipeline bubbles.

**Recent work (2025-2026)**
- [A principled approach for energy-efficient training via phase-aware GPU frequency tuning (PAFT)](https://arxiv.org/html/2609.24205v1): Braga et al., 2026. Per-phase clocks and frequency-switching latency.
- [Energy-Efficient Reinforcement Learning for Large Language Models](https://arxiv.org/html/2611.05748): Sharma, Vegesna and Zhang (NVIDIA), Nov 2026. Separate rollout and training clocks on H100 and GB200.
- [Characterizing Job Power Elasticity for Power-Flexible AI Training](https://arxiv.org/pdf/2609.11542): Colangelo et al., Sep 2026. The Power Flexibility Index on H200.
- [Cutting AI Datacenter Energy with Reinforcement Learning](https://arxiv.org/abs/2608.11226): Curcio, Jul 2026. Workload-side power control for GRPO.
- [Characterizing the Efficiency of Distributed Training: A Power, Performance, and Thermal Perspective](https://arxiv.org/html/2509.10371v1): Go et al., MICRO '25. Parallelism, thermals and throttling on H100, H200 and MI250.

**Cluster scale**
- [Provisioning to Runtime Optimization of a 100 MW-Scale AI Cluster](https://arxiv.org/html/2605.24461v2): Meta, 2026. Power-limit sizing model, 960 W provisioning, Dimmer.
- [Characterizing Power Management Opportunities for LLMs in the Cloud](https://homes.cs.washington.edu/~patelp1/papers/llmpower-asplos24.pdf): Patel et al., ASPLOS '24. Training power swings, capping vs frequency locking, oversubscription headroom.

**Tools and APIs**
- [Zeus](https://github.com/ml-energy/zeus) and its [PyTorch blog introduction](https://pytorch.org/blog/zeus/): power-limit and pipeline frequency optimizers.
- [NVML device commands](https://docs.nvidia.com/deploy/nvml-api/api/group__nvmlDeviceCommands.html): power limits and locked clocks.
- [NVIDIA workload power profiles](https://developer.nvidia.com/blog/optimize-data-center-efficiency-for-ai-and-hpc-workloads-with-power-profiles/): Max-Q and Max-P presets.

## ***Related Notes***
---
*Frequency planning sits on top of the power physics and the measurement tools, inside the parallel training schedule, and under the cluster's power budget.*

- [[GPU Power, Thermals and Power Smoothing]] — DVFS, power limits, profiles and smoothing: the physics and firmware these plans steer.
- [[GPU Energy Measurement and Telemetry]] — Energy counters, sensor windows and boundaries that every planner measures with.
- [[Benchmarking GPU Kernels Correctly]] — Locked clocks versus fixed power when timing work.
- [[Multi-GPU Communication - NVLink and NCCL]] — The collectives where GPUs block and slack appears.
- [[Compute-Communication Overlap for Tensor Parallelism]] — Overlap shrinks communication slack and raises peak power.
- [[MIG and MPS - Sharing a GPU]] — Per-device clocks conflict with shared GPUs.
- [[GPU Fault Tolerance in Production]] — Throttling reasons and node health that create stragglers.
- [[Analytical GPU Performance Models]] — Predicting time at a given clock instead of measuring it.
- [[Blackwell Architecture]] — GB200 power limits and firmware smoothing.
- [[Distributed Training]] — Pipeline, data and tensor parallelism and their schedules.
- [[Mixture of Experts]] — The MoE jobs that tolerate power caps best.
- [[Gray and Fail-Slow Failures]] — Detecting the persistent stragglers that create extrinsic bloat.
- [[GPU Cluster Infrastructure]] — Power provisioning and cooling around training clusters.
- [[Cluster Scheduling]] — Power-aware placement and capping across jobs.
- [[Multi-Datacenter Training]] — Spreading training across sites when one site's power runs out.
- [[Thermal Management and Power Capping]] — The CPU and operating-system side of power caps.
- [[Power Management]] — DVFS and idle states from the operating system's view.
