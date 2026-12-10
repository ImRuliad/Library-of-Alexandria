---
aliases:
  - GPU Power Management
  - Power Smoothing
  - GPU DVFS
  - Power Capping
  - GPU Thermals
tags:
  - gpu-programming
  - hardware
  - power
  - thermals
  - dvfs
  - datacenter
status: complete
sources:
  - https://docs.nvidia.com/deploy/nvidia-smi
  - https://man.archlinux.org/man/extra/nvidia-utils/nvidia-smi.1.en
  - https://docs.nvidia.com/deploy/nvml-api/group__nvmlPowerSmoothing.html
  - https://docs.nvidia.com/deploy/nvml-api/api/group__nvmlClocksEventReasons.html
  - https://docs.nvidia.com/deploy/xid-errors/analyzing-xid-catalog.html
  - https://docs.nvidia.com/datacenter/dcgm/latest/reference/diagnostics/plugins/pulse-test.html
  - https://docs.nvidia.com/multi-node-nvlink-systems/multi-node-tuning-guide/power-thermals.html
  - https://developer.nvidia.com/blog/how-new-gb300-nvl72-features-provide-steady-power-for-ai
  - https://developer.nvidia.com/blog/optimize-data-center-efficiency-for-ai-and-hpc-workloads-with-power-profiles/
  - https://developer.nvidia.com/blog/building-the-800-vdc-ecosystem-for-efficient-scalable-ai-factories
  - https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/
  - https://blogs.nvidia.com/blog/ai-infra-summit-vera-rubin-dsx-energy-efficiencies-tokens-per-watt-ai-factories/
  - https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/tesla-product-literature/gpu-boost-tesla-k40-app-note.pdf
  - https://arxiv.org/html/2508.14318v1
  - https://arxiv.org/pdf/2604.15522
  - https://arxiv.org/html/2605.24461
  - https://arxiv.org/pdf/2407.21783
  - https://cloud.google.com/blog/topics/systems/mitigating-power-and-thermal-fluctuations-in-ml-infrastructure
  - https://arxiv.org/html/2312.02741v3
  - https://arxiv.org/html/2312.06902v3
  - https://www.arxiv.org/pdf/1610.01784
  - https://www.thonking.ai/p/strangely-matrix-multiplications
  - https://rocm.docs.amd.com/projects/amdsmi/en/latest/conceptual/gpu-violations.html
created: 2026-11-28
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Where the Watts Go|Where the Watts Go]]
    - [[#DVFS: The Control Loop Behind Every Clock|DVFS: The Control Loop Behind Every Clock]]
    - [[#Power Limits and What They Measure|Power Limits and What They Measure]]
    - [[#Thermal Limits|Thermal Limits]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Reading Why a GPU Slowed Down|Reading Why a GPU Slowed Down]]
    - [[#Power Capping as an Efficiency Knob|Power Capping as an Efficiency Knob]]
    - [[#Workload Power Profiles|Workload Power Profiles]]
    - [[#Why Synchronized Training Swings the Grid|Why Synchronized Training Swings the Grid]]
    - [[#Power Smoothing on the GPU|Power Smoothing on the GPU]]
    - [[#Energy Storage, Power Cap and Power Burn in the Rack|Energy Storage, Power Cap and Power Burn in the Rack]]
    - [[#The Layered Defense|The Layered Defense]]
    - [[#Health, Lifetime and Testing: Xid 162 to 165 and the Pulse Test|Health, Lifetime and Testing: Xid 162 to 165 and the Pulse Test]]
    - [[#AMD Equivalents|AMD Equivalents]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A modern datacenter GPU is power-limited before it is compute-limited: its clock is set many times a second by a controller that trades speed for watts and degrees. At cluster scale the same physics becomes a grid problem, because thousands of GPUs in one training job speed up and stall together, and the industry now answers with power smoothing in the GPU, capacitors in the rack and batteries at the site.*

- **One GPU.** Clocks are set by DVFS (dynamic voltage and frequency scaling): the chip boosts while under its power and thermal limits and pulls the clock down when it hits one. `nvidia-smi` reports which limit is active as a *clocks event reason* such as SW Power Cap or HW Thermal Slowdown ([nvidia-smi docs](https://docs.nvidia.com/deploy/nvidia-smi)). Matmul speed even depends on the data's values, because switching bits costs watts ([Horace He](https://www.thonking.ai/p/strangely-matrix-multiplications)).
- **Power capping is a knob, not just a limit.** Meta runs 83K GB200s at 960 W to 1,020 W instead of the 1,200 W TDP: at 1,000 W per-GPU performance drops about 5% while power falls 16.7%, and cluster throughput *rises* 9% because more GPUs fit in the same megawatts ([Meta, arXiv 2605.24461](https://arxiv.org/html/2605.24461)).
- **Many GPUs.** Synchronized training alternates compute (near TDP) and communication (near idle), so a big job swings "tens or hundreds of megawatts", with energy concentrated at 0.2 to 3 Hz, a band that can excite grid resonances ([Microsoft, OpenAI and NVIDIA, arXiv 2508.14318](https://arxiv.org/html/2508.14318v1)).
- **The fixes, by layer.** GB200 firmware *power smoothing* sets ramp rates in W/s, a minimum power floor (up to 90% of TDP) and a stop delay; GB300 power shelves add 65 J per GPU of capacitor storage plus a power cap at start and a hardware *power burner* at stop, cutting peak grid demand 30% on a Megatron run ([NVIDIA, GB300 blog](https://developer.nvidia.com/blog/how-new-gb300-nvl72-features-provide-steady-power-for-ai)); batteries at rack and site handle the slow swings.
- **Now (Nov 2026):** Vera Rubin power supplies use state-of-charge "Intelligent Power Smoothing", which NVIDIA says uses about 10% less average power than the previous smoothing approach and cuts 50 ms peak power by about 20% ([NVIDIA Rubin blog, Jul 2026](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/)); DSX MaxLPS and DSX Flex push power management up to the whole factory and the grid ([NVIDIA, Sep 2026](https://blogs.nvidia.com/blog/ai-infra-summit-vera-rubin-dsx-energy-efficiencies-tokens-per-watt-ai-factories/)); smoothing circuitry wears out, and Xid 164/165 report its lifetime ([Xid Catalog](https://docs.nvidia.com/deploy/xid-errors/analyzing-xid-catalog.html)).

## ***The Problem***
---
*Power is now the binding limit on GPU performance at every scale: on the chip it sets the clock, in the rack it sets how many GPUs fit, and at the site it sets whether the grid will accept the load. Each scale also has a dynamic problem, because GPU power changes fast and, in training, all at once.*

| Scale | The limit | What goes wrong | Evidence |
|---|---|---|---|
| **One kernel** | Board power limit and temperature | The clock drops mid-run, so the same kernel times differently with input data, warmth and neighbors | A100 8192³ matmul: 295 TFLOPS on zeros, 257 on random normal data at a 330 W limit ([Horace He](https://www.thonking.ai/p/strangely-matrix-multiplications)) |
| **One job** | Each GPU's own DVFS state | A thermally throttled GPU becomes a straggler that every other rank waits for | Llama 3 405B saw "a diurnal 1-2% throughput variation" from mid-day temperatures "impacting GPU dynamic voltage and frequency scaling" ([Llama 3](https://arxiv.org/pdf/2407.21783)) |
| **One rack or hall** | Breakers, busways and PSUs sized for peak | Provisioning for TDP strands power that is never drawn; provisioning below TDP risks trips | An RPP may tolerate 10% overdraw for 17 minutes "but trips in 60 seconds at 40%" ([Meta](https://arxiv.org/html/2605.24461)) |
| **One site** | Grid interconnect and ramp rates | Synchronized swings of tens of MW stress generators and can excite resonances | "instant fluctuations of power consumption across the data center on the order of tens of megawatts" ([Llama 3](https://arxiv.org/pdf/2407.21783)); generation can take "one minute to 90 minutes" to respond to ramps ([NVIDIA](https://developer.nvidia.com/blog/how-new-gb300-nvl72-features-provide-steady-power-for-ai)) |

Two features make GPUs harder than CPUs here. First, density: NVIDIA says rack power density rose 3.4x from Hopper to Blackwell while GPU TDP rose 75% ([NVIDIA 800 VDC blog](https://developer.nvidia.com/blog/building-the-800-vdc-ecosystem-for-efficient-scalable-ai-factories)). Second, correlation: a traditional cluster runs "tens of thousands of workloads" with "uncorrelated power profiles" that average out, while one ML job can occupy whole clusters and move as one ([Google Cloud](https://cloud.google.com/blog/topics/systems/mitigating-power-and-thermal-fluctuations-in-ml-infrastructure)).

## ***Foundations***
---
*Four ideas carry the rest: where a chip's power goes, how DVFS turns a power or thermal limit into a clock, which power a limit actually measures, and which temperatures trigger which response.*

### Where the Watts Go

Chip power splits into a *static* part (leakage, roughly what the GPU draws idle and hot) and a *dynamic* part spent every time a transistor switches ([Mei et al.](https://www.arxiv.org/pdf/1610.01784)):

$$
P_{\text{dynamic}} = a \, C \, V^2 f
$$

*In words: dynamic power is the fraction of the chip that is switching ($a$), times how much charge each switch moves ($C$), times the supply voltage squared, times the clock frequency.* Static power "is also contributing considerably" on modern chips (same source), and leakage grows with temperature, which is one reason a hot GPU throttles harder.

Two consequences matter for programmers:

- **Voltage is the lever.** Higher clocks need higher voltage. If voltage scaled in proportion to frequency, dynamic power would scale roughly as $f^3$. *Worked example:* drop the clock 10% and the cubic rule predicts $0.9^3 \approx 0.73$, about 27% less dynamic power for at most 10% less speed. Real GPUs save less than that: measured voltage-frequency curves are sublinear on Fermi and Maxwell ([Mei et al.](https://www.arxiv.org/pdf/1610.01784)), and static power does not shrink with the clock. Meta's measured GB200 numbers below (5% slower for 16.7% less power) are the honest version of the same curve.
- **Data values matter.** $a$ depends on how many bits flip. Horace He models GPU power as roughly clock × transistor flips per clock: zeros flip few bits, so under the same cap the clock stays higher ([Horace He](https://www.thonking.ai/p/strangely-matrix-multiplications)). This is why [[Benchmarking GPU Kernels Correctly]] insists on stating the input distribution.

### DVFS: The Control Loop Behind Every Clock

The GPU firmware runs a feedback loop: measure power and temperature, compare against limits, and pick the highest voltage-frequency point that keeps both under their limits. When nothing limits it, the GPU boosts; when something does, `nvidia-smi` names the reason ([nvidia-smi docs](https://docs.nvidia.com/deploy/nvidia-smi), [NVML clocks event reasons](https://docs.nvidia.com/deploy/nvml-api/api/group__nvmlClocksEventReasons.html)):

| Clocks event reason | What it means | Typical cause |
|---|---|---|
| **SW Power Cap** | "SW Power Scaling algorithm is reducing the clocks below requested clocks" | Draw reached the power limit; normal under heavy load |
| **SW Thermal Slowdown** | "SW Thermal capping algorithm is reducing clocks below requested clocks" | GPU above its max operating temperature |
| **HW Thermal Slowdown** | Clocks cut "by a factor of 2 or more due to temperature being too high" | Cooling failure, blocked airflow, coolant problem |
| **HW Power Brake** | "External Power Brake Assertion is triggered (e.g. by the system power supply)" | The platform pulled the brake, e.g. a PSU fault or overload |
| **Sync Boost** | GPU is in a sync boost group; all boost to the group's minimum possible clocks | Deliberate: keep a set of GPUs in lockstep |
| **GPU Idle, Applications Clocks Setting, Board Limit, Reliability** | Idle, a user clock setting, or a board or reliability policy | Configuration, not trouble |

The software reasons (SW Power Cap, SW Thermal) are gentle and continuous. The hardware reasons (HW Thermal, HW Power Brake) are emergency cuts of 2x or more and usually mean something is wrong with the machine, not the kernel; [[GPU Fault Tolerance in Production]] covers how monitoring turns them into node health decisions.

### Power Limits and What They Measure

"The power limit" is several numbers ([nvidia-smi docs](https://docs.nvidia.com/deploy/nvidia-smi)):

| Term | Meaning |
|---|---|
| **Default / Min / Max power limit** | The factory ceiling and the range `nvidia-smi -pl` may set it to |
| **Requested / Current ceiling** | What software asked for vs what is enforced now |
| **Scope** (`-sc`) | `0/GPU`, `1/TOTAL_MODULE` or `2/GPU_BASE`; total module scope is "Recommended on Grace Hopper and Grace Blackwell", where a CPU and GPU share one module budget ([[Coherent CPU-GPU Superchips]]) |
| **TMP** | Total Module Power: the whole module's draw, the quantity power smoothing regulates |
| **EDPp** | A multiplier on the electrical design point peak, "meant for system administrators and cannot be configured via NVML or nvidia-smi" |

**Sampling matters as much as the limit.** On A100 the `nvidia-smi` power reading averages the last 25 ms every 100 ms, so "75% of the information is not being captured"; on H100 the *instant* reading does the same, while the default and *average* readings are a 1 s running average; on GH200 the GPU reading covers 20 ms of each 100 ms. Readings were off by about ±5% (about ±30 W on a 700 W GPU), and naive single-run energy measurements erred "up to 70%" ([Yang, Adámek & Armour](https://arxiv.org/html/2312.02741v3)). [[GPU Energy Measurement and Telemetry]] covers how to measure energy despite this. Newer GPUs report both an instantaneous and a one-second average board power ([nvidia-smi docs](https://docs.nvidia.com/deploy/nvidia-smi)). Fleet operators see the same bias at rack scale: Meta found PSU readings "systematically overestimate true rack power consumption" and calibrated to the 70th percentile of PSU samples per minute ([Meta](https://arxiv.org/html/2605.24461)).

### Thermal Limits

Each GPU publishes a ladder of temperatures ([nvidia-smi docs](https://docs.nvidia.com/deploy/nvidia-smi)):

| Threshold | Response |
|---|---|
| **GPU Max Operating Temp** | Software starts optimizing (lowering) clocks: SW Thermal Slowdown |
| **GPU Slowdown Temp** | Hardware cuts clocks to cool: HW Thermal Slowdown |
| **GPU Shutdown Temp** | The GPU shuts down |
| **Memory max operating temp** | Software lowers memory clocks; HBM has its own thermal limit |
| **T.Limit** | Where supported, thresholds are reported relative to it; "A T.Limit temperature of 0 C or lower indicates that the GPU may optimize its clock based on thermal conditions" |

Temperature also swings with load. Google measured chip hotspot temperature fluctuations of about 20 °C on TPUs before mitigation (about 10 °C after), and warns that such cycles drive "warpage, changes to thermal interface material property, and electromigration" ([Google Cloud](https://cloud.google.com/blog/topics/systems/mitigating-power-and-thermal-fluctuations-in-ml-infrastructure)). So power smoothing is a reliability measure for the chip as well as for the grid.

## ***How We Got Here***
---
*GPU power management went from fixed clocks, to boost clocks that use spare headroom, to power capping as a fleet efficiency tool, and finally to hardware that deliberately wastes or stores energy so the grid never sees a training step.*

```mermaid
timeline
    title GPU power management, from boost clocks to grid-aware racks
    2013-2014 : Tesla K40 GPU Boost : user-selected boost clocks, deterministic for lockstep clusters
    2017-2020 : Volta to Ampere : -lgc clock locking, power limits as an admin knob
    2022-2024 : H100 at 700 W : power-limited matmuls, Zeus and Perseus cut training energy with clock control
    Jul 2024 : Llama 3 paper : tens-of-MW swings from synchronized training made public
    Feb 2025 : Google : compiler-based power shaping halves TPU swings
    2025 : GB200 power smoothing : ramp rates, minimum floor, stop delay in firmware
    Jul-Aug 2025 : GB300 power shelves : 65 J per GPU capacitors, power cap, power burner, joint stabilization paper
    Dec 2025 : B200 workload power profiles : Max-Q and Max-P presets
    Jul-Sep 2026 : Vera Rubin : state-of-charge Intelligent Power Smoothing, DSX MaxLPS and Flex
```

- **Boost with determinism (2013-2014).** On the Tesla K40, GPU Boost let users pick 810 or 875 MHz over the 745 MHz base when the board had power and thermal headroom; autoboost was off by default because the base clock is "well suited for workloads that may be running on multiple GPUs and require all GPUs to run in lockstep" ([NVIDIA K40 app note](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/tesla-product-literature/gpu-boost-tesla-k40-app-note.pdf)). That lockstep worry is the seed of today's problem.
- **DVFS for energy (2010s).** Studies found GPU DVFS cut energy on many workloads, e.g. "an average of 20% reduction of energy consumption with only 4% of performance loss" on Fermi, though lowering memory clocks could *waste* energy ([Mei et al.](https://www.arxiv.org/pdf/1610.01784)).
- **Power-limited training (2022-2024).** Horace He argued that "matmuls on the H100 are primarily not compute or bandwidth limited, they are power limited" ([Horace He](https://www.thonking.ai/p/strangely-matrix-multiplications)). Perseus (SOSP '24) slowed the computations that were off a pipeline's critical path and cut per-iteration energy "by up to 30% with negligible or no slowdown", generalizing the single-GPU Zeus ([Chung et al.](https://arxiv.org/html/2312.06902v3)); [[Energy-Aware Training - Frequency and Power Planning]] covers both.
- **The grid notices (2024-2025).** Meta's Llama 3 paper reported tens-of-MW fluctuations ([Llama 3](https://arxiv.org/pdf/2407.21783)); Google described compiler-based power shaping on TPUs that cut fluctuation magnitude "by nearly 50%" at "<1% performance impact" ([Google Cloud](https://cloud.google.com/blog/topics/systems/mitigating-power-and-thermal-fluctuations-in-ml-infrastructure)); Microsoft, OpenAI and NVIDIA published the stabilization paper that defined the GPU, rack and site layers used below ([arXiv 2508.14318](https://arxiv.org/html/2508.14318v1)).
- **Hardware answers (2025-2026).** GB200 firmware smoothing, GB300 storage PSUs, Max-Q/Max-P profiles, then Vera Rubin's state-of-charge smoothing (see [[#Where It Is Now|Where It Is Now]]).

## ***How It Works***
---
*Read the throttle reason first, then decide whether the job needs more speed (cool it, raise the limit), more efficiency (cap it), or less swing (smooth it). The last one is a stack of mechanisms at the GPU, rack and site, each covering a different timescale.*

### Reading Why a GPU Slowed Down

The fastest diagnosis is to log clocks, power, temperature and the active event reasons together while the job runs:

```bash
nvidia-smi --query-gpu=index,clocks.sm,power.draw.instant,power.draw.average,power.limit,temperature.gpu,clocks_event_reasons.active \
           --format=csv -lms 200
```

- `--query-gpu=...` picks the fields: GPU index, current SM clock, instantaneous and one-second average board power, the power limit, GPU temperature, and a bitmask of active clocks event reasons. (Older drivers name the last field `clocks_throttle_reasons.active`; check `nvidia-smi --help-query-gpu` on your driver.)
- `--format=csv` prints one line per GPU per sample, easy to load into a dataframe.
- `-lms 200` repeats every 200 ms. Remember that the reported power is itself a windowed average, so very short spikes will not show ([Yang et al.](https://arxiv.org/html/2312.02741v3)).

How to read the result:

| Pattern | Diagnosis | Action |
|---|---|---|
| Power pinned at the limit, SW Power Cap set, temperature fine | Power-limited, the normal state for big GEMMs | Accept it, or trade a cap for efficiency (next section) |
| Clock falling as temperature climbs, SW Thermal set | Cooling cannot keep up | Check airflow or coolant; compare against neighbors |
| Sudden halving of clock, HW Thermal or HW Power Brake set | Platform emergency | Treat as a node health event ([[GPU Fault Tolerance in Production]]) |
| One GPU of eight always slower | A straggler that gates the whole job | Check its event reasons and temperature; see [[Gray and Fail-Slow Failures]] |

For timing work, either lock clocks (`nvidia-smi -lgc min,max`, Volta and later, root) or run at the product power limit and record clocks, power and temperature, as [[Benchmarking GPU Kernels Correctly]] details.

### Power Capping as an Efficiency Knob

Running every GPU at TDP wastes energy at the top of the voltage curve and forces the facility to provision for a peak it rarely sees. Meta's 150 MW GB200 site is the best public worked case ([Meta, arXiv 2605.24461](https://arxiv.org/html/2605.24461)):

```mermaid
xychart-beta
    title "GB200 power limit vs per-GPU performance and power (Meta, 1,200 W = 100)"
    x-axis ["1200 W", "1000 W", "900 W"]
    y-axis "Percent of 1,200 W value" 60 --> 105
    bar [100, 95, 88]
    line [100, 83.3, 75]
```

*Bars: per-GPU performance. Line: per-GPU power.* At 1,000 W, performance drops about 5% while power falls 16.7%; at 900 W, 12% and 25%. Because more GPUs fit in the same megawatts, *cluster* throughput improves 9% at 1,000 W and 6% at 900 W relative to 1,200 W.

**Worked example: energy per training step.** Energy is power times time, $E = P \cdot t$, and time per step scales as $1/\text{performance}$:

$$
\frac{E_{1000\,\text{W}}}{E_{1200\,\text{W}}} = \frac{P_{1000}/P_{1200}}{\text{perf}_{1000}/\text{perf}_{1200}} = \frac{0.833}{0.95} \approx 0.877
$$

*In words: each step costs about 12% less energy at 1,000 W, and takes about 5% longer.* Meta provisioned racks at 960 W per GPU (80% of TDP), then raised the operating limit to 1,020 W once calibrated telemetry showed headroom, for an estimated 2% to 3% more performance.

### Workload Power Profiles

Tuning power limits, GPC clocks and memory clocks by hand is fiddly, so NVIDIA ships presets ([NVIDIA, Dec 2025](https://developer.nvidia.com/blog/optimize-data-center-efficiency-for-ai-and-hpc-workloads-with-power-profiles/), [GB200 NVL tuning guide](https://docs.nvidia.com/multi-node-nvlink-systems/multi-node-tuning-guide/power-thermals.html)):

| Profile family | Goal | Reported B200 result |
|---|---|---|
| **Max-Q** (e.g. MAX-Q-Training, inference profiles) | Energy efficiency | Training profiles: 1% slower for 5% datacenter power savings; inference profiles: 3% for 8%; up to 15% savings for at most 3% loss overall |
| **Max-P** | Performance when power is not the constraint | 2% to 3% more performance at the same power for power-limited apps |
| *Plain frequency scaling (baseline)* | | 10% slower for 5% savings |

Profiles set knobs such as TGP, GPC clocks and memory clocks; an arbitrator resolves conflicts between requested profiles and reports what it enforced. They are set through Slurm (`sbatch --power-profile`), `nvidia-smi power-profiles`, DCGM, Base Command Manager, or out of band via Redfish ([NVIDIA](https://developer.nvidia.com/blog/optimize-data-center-efficiency-for-ai-and-hpc-workloads-with-power-profiles/), [nvidia-smi docs](https://docs.nvidia.com/deploy/nvidia-smi)). The point of the profile table is that a tuned profile beats a blunt clock cut: 1% loss for 5% savings instead of 10% for 5%.

### Why Synchronized Training Swings the Grid

A data-parallel training step is compute (forward and backward GEMMs near TDP), then communication (gradient all-reduce, GPUs near idle), then repeat. Every rank does this at the same moment.

```mermaid
sequenceDiagram
    participant G as 50,000 GPUs
    participant F as Facility feed
    participant U as Utility grid
    G->>F: Compute phase, about 700 W each (35 MW)
    G->>F: All-reduce or checkpoint wait, about 140 W each (7 MW)
    F->>U: 28 MW step down within milliseconds
    G->>F: Next compute phase (35 MW)
    F->>U: 28 MW step up, repeating at 0.2 to 3 Hz
    Note over U: Generators ramp over minutes, and repeated steps can excite resonances
```

The numbers are EasyRider's H100 example: a 700 W to 140 W swing, so a 50,000-GPU job drops from 35 MW to 7 MW ([Jensen et al., Stanford](https://arxiv.org/pdf/2604.15522)). The stabilization paper's production traces show "FFT energy concentrated between 0.2–3 Hz"; grid-resonant ranges it cites span about 0.16 Hz to above 60 Hz, and a sample utility spec caps spectral energy in a 0.1 to 20 Hz band ([arXiv 2508.14318](https://arxiv.org/html/2508.14318v1)). Starting, stopping and checkpointing a job cause the largest single steps ([Llama 3](https://arxiv.org/pdf/2407.21783), [Google Cloud](https://cloud.google.com/blog/topics/systems/mitigating-power-and-thermal-fluctuations-in-ml-infrastructure)).

Two software-only remedies exist. Google's TPU compiler watches for sync flags and rebalances compute-block activity around them ([Google Cloud](https://cloud.google.com/blog/topics/systems/mitigating-power-and-thermal-fluctuations-in-ml-infrastructure)). The stabilization paper's *Firefly* runs filler GEMMs through MPS when the main job's activity drops, holding up to 100% of TDP at under 5% overhead, at the cost of host coordination and shared failure domains ([arXiv 2508.14318](https://arxiv.org/html/2508.14318v1), [[MIG and MPS - Sharing a GPU]]).

### Power Smoothing on the GPU

GB200 added firmware power smoothing: a per-GPU profile, set in band by the developer or out of band by the operator, that the GPU's own power controller enforces from hardware counters, so engage and disengage latency is small ([arXiv 2508.14318](https://arxiv.org/html/2508.14318v1)). It has three ideas:

- **Ramp-rate limits** in watts per second, up and down, so the GPU never changes power faster than the grid tolerates.
- **A minimum power floor** while work runs: if the real workload would drop below it, the GPU burns power to stay at the floor.
- **A stop delay** (hysteresis) before ramping down when no real work runs, so a short communication phase never looks like the end of the job.

NVML exposes this as up to five preset profiles with eight parameters each, changeable by root ([NVML Power Smoothing](https://docs.nvidia.com/deploy/nvml-api/group__nvmlPowerSmoothing.html)):

| Index | Parameter | Unit | Plain meaning |
|---|---|---|---|
| 0 | `PERCENT_TMP_FLOOR` | 0 to 100% | The floor, as a percentage (TMP is Total Module Power in nvidia-smi's terms) |
| 1 | `RAMP_UP_RATE` | W/s | Fastest allowed rise |
| 2 | `RAMP_DOWN_RATE` | W/s | Fastest allowed fall |
| 3 | `RAMP_DOWN_HYSTERESIS` | ms | Wait before ramping down |
| 4 | `SECONDARY_POWER_FLOOR` | W | A second, lower floor |
| 5-7 | `PRIMARY_FLOOR_ACT_WIN_MULT`, `PRIMARY_FLOOR_TAR_WIN_MULT`, `PRIMARY_FLOOR_ACT_OFFSET` | multiplier, multiplier, W | When the primary floor engages and what it targets |

The APIs (`nvmlDevicePowerSmoothingSetState`, `...ActivatePresetProfile`, `...UpdatePresetProfileParam`) are "For Blackwell or newer fully supported devices"; on the command line it is `nvidia-smi power-smoothing`, which also shows "Admin Overrides" that "preempt the values of the currently active preset profile" ([nvidia-smi docs](https://docs.nvidia.com/deploy/nvidia-smi)).

**The cost is real energy.** GB200 allows "a maximum MPF of 90% of TDP", and the paper's authors still count "at least 20% of the TDP as the dynamic range" left over; in a simulated training waveform a high floor cost "a total energy overhead of 10.5%" ([arXiv 2508.14318](https://arxiv.org/html/2508.14318v1)). *Worked example:* on a 100 MW job, 10.5% is 10.5 MW burned to keep the waveform flat, the output of a small power plant spent on nothing. That is why floors are the backstop, not the whole answer.

### Energy Storage, Power Cap and Power Burn in the Rack

Storing energy is cheaper than burning it, if the swing is short. GB300 NVL72 power shelves split the job into three phases ([NVIDIA GB300 blog](https://developer.nvidia.com/blog/how-new-gb300-nvl72-features-provide-steady-power-for-ai)):

```mermaid
flowchart LR
    subgraph Start["Job start"]
        A["Power cap: GPU maximum power raised gradually at a grid-safe ramp rate"]
    end
    subgraph Steady["Steady state"]
        B["Electrolytic capacitors in the PSUs: charge in low-power phases, discharge in compute peaks (65 J per GPU)"]
    end
    subgraph Stop["Job end or long stall"]
        C["Power burner: holds constant draw while waiting; disengages instantly if work resumes; otherwise tapers at a grid-safe rate"]
    end
    A --> B --> C
```

- About half of each GB300 PSU's volume is capacitors, giving "65 joules/GPU of energy storage"; the storage only shapes what the grid sees and never feeds energy back.
- Operators set GPU-active floor power, GPU-idle floor power, idle time before ramp-down and ramp-down rate with `nvidia-smi` or Redfish.
- On a Megatron training run, peak grid demand fell "by 30%" compared with a GB200 power shelf on the same rack, and AC input fluctuations were "largely eliminated".

**Worked example: how long does 65 J last?** Ride-through time is stored energy over the power gap it must fill:

$$
t = \frac{E_{\text{stored}}}{\Delta P}
$$

*In words: a capacitor bank covers a gap for as long as its joules last at that gap's wattage.* If a GPU drops from about 1,200 W to about 300 W during a collective, the gap is about 900 W, so $t = 65 / 900 \approx 0.072$ s, about 72 ms. Across a 72-GPU rack that is $72 \times 65 \approx 4.7$ kJ. This is why capacitors handle millisecond spikes and short collectives (EasyRider characterizes the GB300 mitigation as covering transients of about 60 ms or less), while job starts, stops and long checkpoints need the power cap, the burner or batteries ([Jensen et al.](https://arxiv.org/pdf/2604.15522)).

### The Layered Defense

No single mechanism covers every timescale, so the 2025 stabilization paper proposed "a combination of the solutions": GPU smoothing for ramp specs and storage shortfalls, rack-level storage for the bulk, with the two sharing state-of-charge information, plus fast FFT-based telemetry as a backstop ([arXiv 2508.14318](https://arxiv.org/html/2508.14318v1)). NVIDIA's 800 VDC roadmap adopts the same split: capacitors and supercapacitors near racks for milliseconds to seconds, facility battery energy storage systems (BESS) at the utility interconnect for seconds to minutes ([NVIDIA 800 VDC blog](https://developer.nvidia.com/blog/building-the-800-vdc-ecosystem-for-efficient-scalable-ai-factories)).

```mermaid
block-beta
    columns 4
    L["Layer"] T["Timescale it covers"] M["Mechanism"] C["Cost"]
    G1["GPU firmware"] G2["ms to s"] G3["Ramp rates, floor, stop delay"] G4["Burned energy (up to ~10% at high floors)"]
    R1["Rack PSU"] R2["up to ~tens of ms"] R3["Capacitors (65 J per GPU on GB300)"] R4["PSU volume, wear"]
    B1["Rack battery"] B2["s to tens of s"] B3["Battery plus filter (EasyRider prototype)"] B4["About $0.35/W, battery life"]
    S1["Site BESS"] S2["s to min"] S3["Battery at the interconnect"] S4["Capital; transients still cross the hall"]
    F1["Job and scheduler"] F2["s to hours"] F3["Compiler shaping, profiles, pause or shed jobs"] F4["Throughput"]
```

EasyRider (Stanford, 2026) is the clearest public design for the rack-battery row: a passive LC filter for fast transients plus a LiFePO4 battery under closed-loop control, keeping rack ramps within ±10% of rated power per second, at an estimated $0.35/W, "less than 1.25% of the rack cost" for a GB200 rack. In its comparison, software power burn "consumes 19% more total energy" than the rack plus EasyRider, and site BESS "does not stop rack transients from propagating through the internal power distribution" ([Jensen et al.](https://arxiv.org/pdf/2604.15522)). Its 40 MW cluster result is a projection from one 10 kW prototype, not a deployment.

### Health, Lifetime and Testing: Xid 162 to 165 and the Pulse Test

Smoothing hardware is a consumable. The stabilization paper notes that "The GB200 solution includes a built-in lifetime counter because its durability is limited" ([arXiv 2508.14318](https://arxiv.org/html/2508.14318v1)), and the driver reports its state as Xids ([NVIDIA Xid Catalog](https://docs.nvidia.com/deploy/xid-errors/analyzing-xid-catalog.html)):

| Xid | Name | Meaning | What to do (catalog notes) |
|---|---|---|---|
| **162** | PSHC_REENGAGED | Power Smoothing HW Circuitry capability reengaged | Nothing; informational |
| **163** | PSHC_DISENGAGED | Capability disengaged | No reset needed; fix the underlying thermal events to keep smoothing; if disabled by a timeout, reload the driver or reset the GPU |
| **164** | PSHC_LOW_LIFETIME | Low lifetime reached | Monitor swings; plan GPU replacement if you need smoothing |
| **165** | PSHC_ZERO_LIFETIME | Lifetime exhausted | The driver disables smoothing and swings return; confirm the facility can absorb them, or replace the GPU |

The practical consequence: a facility that relies on GPU smoothing must track Xid 164 across the fleet, because a rack of exhausted GPUs silently reverts to raw swings.

To test the *delivery* side, DCGM's r4 diagnostics include a **pulse test** that "checks whether the board and platform power-delivery system can handle rapid changes in GPU power and current demand", using patterns "verified with oscilloscopes to produce worst-case power transients" (60 s per pattern by default; run on an idle system). A pass "is not a general certification of the platform power supply", and a workload error "can be consistent with power-delivery instability but does not identify its cause by itself" ([DCGM Pulse Test](https://docs.nvidia.com/datacenter/dcgm/latest/reference/diagnostics/plugins/pulse-test.html)). The targeted power plugin in r3 holds a GPU at a set power instead; both sit in the triage ladder in [[GPU Fault Tolerance in Production]].

### AMD Equivalents

AMD Instinct GPUs report the same story as *violations* through `amd-smi metric --violation` or `amdsmi_get_violation_status()` on MI300 series and newer, sampled every 100 ms ([AMD SMI GPU violations](https://rocm.docs.amd.com/projects/amdsmi/en/latest/conceptual/gpu-violations.html)):

| AMD violation | NVIDIA analogue |
|---|---|
| PPT (package power tracking, "PVIOL") | SW Power Cap |
| Socket thermal ("TVIOL") | SW Thermal Slowdown |
| PROCHOT, "emergency thermal throttling at critical temperature" | HW Thermal Slowdown |
| VR thermal, HBM thermal | Voltage regulator and memory temperature limits |
| Per-XCP/XCC "GFX clock below host limit" (power, thermal, total) | Per-partition view of the same, useful with partitioned MI300 modes |

Each comes as an accumulating counter, an active flag and a percentage of the sampling period spent in violation. MI100 and MI200 use older `throttle_status` bitmasks instead. See [[ROCm and HIP]] for the wider stack.

## ***Where It Is Now***
---
*As of November 2026: power is managed as a fleet resource from the chip to the grid. Vera Rubin builds state-of-charge smoothing into its power supplies, NVIDIA's factory software trades GPU power for GPU count, operators like Meta run GB200s well below TDP on purpose, and researchers are moving smoothing out of the GPU and into rack batteries.*

- **Vera Rubin power supplies (Jul 2026).** NVIDIA describes "state-of-charge (SoC) Intelligent Power Smoothing" integrated "with energy storage" at rack level: capacitors cover spikes and fill idle-time valleys, cutting average power by about 10% versus the previous generation's smoothing approach and 50 ms peak power by about 20%; the rack also has "dynamic rack-scale power steering" and 45 °C liquid cooling ([NVIDIA Rubin blog](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/)). The 10% figure is the energy that state-of-charge control no longer burns, which is the floor cost described above.
- **Factory-level power (Sep 2026).** DSX MaxLPS claims "up to 1.4x more tokens per megawatt" and "Up to 40% more GPUs within the same site-power envelope"; Lambda ran 19 nodes in the budget of 16 full-power nodes for 24% more tokens per second. DSX Flex, demonstrated with Emerald AI at Silicon Valley Power, takes demand-response and pricing signals and pauses lower-priority jobs ([NVIDIA AI Infra Summit blog](https://blogs.nvidia.com/blog/ai-infra-summit-vera-rubin-dsx-energy-efficiencies-tokens-per-watt-ai-factories/)). These are vendor numbers from vendor tests.
- **Operators cap on purpose (Oct 2026).** Meta's 83K-GPU GB200 cluster was provisioned at 960 W per GPU (80% of TDP) and runs at 1,020 W after telemetry calibration; it found static imbalance strands 5% to 10% of power ([Meta](https://arxiv.org/html/2605.24461)).
- **Profiles are production features.** Max-Q and Max-P workload profiles ship for B200 and GB200 through Slurm, DCGM, nvidia-smi and Redfish, with NVIDIA Mission Control integrating them with building systems ([NVIDIA](https://developer.nvidia.com/blog/optimize-data-center-efficiency-for-ai-and-hpc-workloads-with-power-profiles/)).
- **Monitoring caught up.** The Xid catalog lists power smoothing Xids 162 to 165, and DCGM's r4 run includes the pulse test ([Xid Catalog](https://docs.nvidia.com/deploy/xid-errors/analyzing-xid-catalog.html), [DCGM Pulse Test](https://docs.nvidia.com/datacenter/dcgm/latest/reference/diagnostics/plugins/pulse-test.html)).
- **Research frontier.** Rack batteries with hardware control loops (EasyRider), energy-aware frequency planning for pipelines (Perseus, see [[Energy-Aware Training - Frequency and Power Planning]]), and calls for less synchronous training so the swings shrink at the source ([Jensen et al.](https://arxiv.org/pdf/2604.15522), [Chung et al.](https://arxiv.org/html/2312.06902v3), [arXiv 2508.14318](https://arxiv.org/html/2508.14318v1)).
- **The power delivery itself is changing.** NVIDIA's 800 VDC architecture, aimed at racks above 1 MW, is meant partly to make storage easier to place at the right point in the chain ([NVIDIA 800 VDC blog](https://developer.nvidia.com/blog/building-the-800-vdc-ecosystem-for-efficient-scalable-ai-factories)).

## ***Trade-offs & Open Problems***
---
*Every mechanism buys stability or efficiency with something else: performance, wasted energy, money, wear or repeatability. The deepest fix, making training less synchronous, is also the hardest.*

| Tension | Trade-off | Notes |
|---|---|---|
| **Speed vs efficiency** | Higher clocks cost disproportionate power | 5% slower for 16.7% less power on GB200 ([Meta](https://arxiv.org/html/2605.24461)); the right cap depends on whether GPUs or megawatts are scarce |
| **Burn vs store** | Floors and burners waste energy; storage costs money and space | 10.5% energy overhead from a high floor ([arXiv 2508.14318](https://arxiv.org/html/2508.14318v1)) vs about $0.35/W for rack batteries ([EasyRider](https://arxiv.org/pdf/2604.15522)) |
| **Smoothing wears out** | Hardware smoothing has a lifetime counter | Xid 164/165: when it runs out, swings return ([Xid Catalog](https://docs.nvidia.com/deploy/xid-errors/analyzing-xid-catalog.html)) |
| **Repeatable vs realistic benchmarks** | Locked clocks give stable numbers; product power limits give real ones | Data values alone moved an A100 matmul 15% ([Horace He](https://www.thonking.ai/p/strangely-matrix-multiplications)); see [[Benchmarking GPU Kernels Correctly]] |
| **Telemetry fidelity** | Cheap on-board sensors undersample and mis-scale | 25 ms of every 100 ms on A100 and on H100's instant reading; ±5% error ([Yang et al.](https://arxiv.org/html/2312.02741v3)); PSU readings overestimate ([Meta](https://arxiv.org/html/2605.24461)) |
| **Provision for peak vs average** | Peak provisioning strands power; average provisioning needs smoothing and fast capping | Breakers trip on sustained overdraw within a minute at 40% ([Meta](https://arxiv.org/html/2605.24461)) |
| **Thermal stragglers** | Hot GPUs clock lower and gate synchronous jobs | Diurnal 1% to 2% throughput swings on Llama 3 405B ([Llama 3](https://arxiv.org/pdf/2407.21783)) |
| **Coordination across layers** | GPU, rack storage and site must share state of charge | No interoperable standard yet; the paper calls on OCP to build one ([arXiv 2508.14318](https://arxiv.org/html/2508.14318v1)) |

Open problems: training algorithms that are less synchronous so swings shrink at the source; utility ramp and resonance specs that are actually published; standard interfaces between GPU smoothing, rack storage and site BESS; telemetry fast and accurate enough to act on in milliseconds; and smoothing hardware whose lifetime outlasts the GPU.

## ***Resources***
---
*Start with NVIDIA's GB300 power blog and the Microsoft/OpenAI/NVIDIA stabilization paper for the cluster problem, the nvidia-smi and NVML docs for the controls, and Horace He's post for why power shows up in kernel benchmarks.*

**The cluster problem and its fixes**
- [Power Stabilization for AI Training Datacenters](https://arxiv.org/html/2508.14318v1): Choukse et al., Microsoft, OpenAI and NVIDIA, Aug 2025. Swing magnitudes and frequencies, Firefly, GB200 smoothing, rack storage, recommendations.
- [How New GB300 NVL72 Features Provide Steady Power for AI](https://developer.nvidia.com/blog/how-new-gb300-nvl72-features-provide-steady-power-for-ai): NVIDIA, Jul 2025 (updated Aug 2025). Power cap, 65 J/GPU capacitors, power burner, 30% peak reduction.
- [EasyRider: Mitigating Power Transients in Datacenter-Scale Training Workloads](https://arxiv.org/pdf/2604.15522): Jensen et al., Stanford, 2026. Rack battery plus LC filter; compares burn, capacitors and BESS.
- [Balance of power](https://cloud.google.com/blog/topics/systems/mitigating-power-and-thermal-fluctuations-in-ml-infrastructure): Google, Feb 2025. Compiler-based power shaping on TPUs and thermal cycling.
- [The Llama 3 Herd of Models, §3.3.4](https://arxiv.org/pdf/2407.21783): tens-of-MW swings and diurnal DVFS effects.
- [Building the 800 VDC Ecosystem](https://developer.nvidia.com/blog/building-the-800-vdc-ecosystem-for-efficient-scalable-ai-factories): NVIDIA, Oct 2025. Multi-timescale storage and rack density trends.

**Fleet operation**
- [Provisioning to Runtime Optimization of a 100 MW-Scale AI Cluster](https://arxiv.org/html/2605.24461): Meta, v3 Oct 2026. GB200 power limits, breaker tolerances, telemetry calibration.
- [Optimize Data Center Efficiency with Power Profiles](https://developer.nvidia.com/blog/optimize-data-center-efficiency-for-ai-and-hpc-workloads-with-power-profiles/): NVIDIA, Dec 2025. Max-Q and Max-P results on B200.
- [Inside NVIDIA Rubin GPU Architecture](https://developer.nvidia.com/blog/inside-nvidia-rubin-gpu-architecture-powering-the-era-of-agentic-ai/) and [AI Infra Summit: Vera Rubin and DSX](https://blogs.nvidia.com/blog/ai-infra-summit-vera-rubin-dsx-energy-efficiencies-tokens-per-watt-ai-factories/): NVIDIA, Jul and Sep 2026.

**Controls and monitoring**
- [nvidia-smi documentation](https://docs.nvidia.com/deploy/nvidia-smi): power limits and scope, TMP, EDPp, clocks event reasons, thermal thresholds, power-smoothing and power-profiles subcommands.
- [NVML Power Smoothing API](https://docs.nvidia.com/deploy/nvml-api/group__nvmlPowerSmoothing.html) and [NVML clocks event reasons](https://docs.nvidia.com/deploy/nvml-api/api/group__nvmlClocksEventReasons.html).
- [Xid Catalog](https://docs.nvidia.com/deploy/xid-errors/analyzing-xid-catalog.html): Xids 162 to 165.
- [DCGM Pulse Test](https://docs.nvidia.com/datacenter/dcgm/latest/reference/diagnostics/plugins/pulse-test.html).
- [AMD SMI GPU violations](https://rocm.docs.amd.com/projects/amdsmi/en/latest/conceptual/gpu-violations.html).
- [Part-time Power Measurements: nvidia-smi's Lack of Attention](https://arxiv.org/html/2312.02741v3): Yang, Adámek & Armour, Oxford. How to measure GPU energy without being fooled.

**Foundations and energy research**
- [Strangely, Matrix Multiplications on GPUs Run Faster When Given "Predictable" Data](https://www.thonking.ai/p/strangely-matrix-multiplications): Horace He. Dynamic power made visible.
- [A Survey and Measurement Study of GPU DVFS on Energy Conservation](https://www.arxiv.org/pdf/1610.01784): Mei et al. The power equation and measured DVFS savings.
- [Perseus: Reducing Energy Bloat in Large Model Training](https://arxiv.org/html/2312.06902v3): Chung et al., SOSP '24.
- [GPU Boost on Tesla K40](https://www.nvidia.com/content/dam/en-zz/Solutions/Data-Center/tesla-product-literature/gpu-boost-tesla-k40-app-note.pdf): NVIDIA app note. Where boost clocks and the lockstep concern started.

## ***Related Notes***
---
*Power touches the chip (architecture and kernels), the measurement (benchmarking and profiling), the node (health and sharing) and the cluster (training and infrastructure).*

- [[Blackwell Architecture]] — The GPUs at 1,000 to 1,400 W where power smoothing arrived.
- [[Coherent CPU-GPU Superchips]] — Grace modules where CPU and GPU share one module power budget.
- [[Tensor Cores]] — The units whose switching sets most of a GEMM's power.
- [[Low-Precision Formats - FP8, FP4 and MX]] — Fewer bits per operation is also fewer watts per operation.
- [[Roofline Model and Arithmetic Intensity]] — The model assumes a fixed clock; power limits move the compute roof.
- [[Benchmarking GPU Kernels Correctly]] — Fixed frequency vs fixed power, and data-dependent power.
- [[GPU Energy Measurement and Telemetry]] — Sensor windows, energy counters, boundaries and joules per token.
- [[Energy-Aware Training - Frequency and Power Planning]] — Zeus, Perseus and cluster power limits: choosing clocks and caps for training.
- [[Profiling with Nsight Compute and Nsight Systems]] — Nsight Compute locks clocks by default; Nsight Systems can sample GPU metrics over a run.
- [[GPU Fault Tolerance in Production]] — Xids, DCGM watches and diagnostics, including the pulse test.
- [[MIG and MPS - Sharing a GPU]] — MPS is how Firefly runs filler work beside a training job.
- [[Multi-GPU Communication - NVLink and NCCL]] — The communication phases that create the power valleys.
- [[GPU Architecture Basics]] — Where SMs, memory and the power controller sit.
- [[ROCm and HIP]] — AMD's stack and its SMI tooling.
- [[GPU Cluster Infrastructure]] — Power, cooling and grid limits around whole training clusters.
- [[Gray and Fail-Slow Failures]] — Throttled GPUs as stragglers that slow a lockstep job.
- [[Distributed Training]] — The synchronous parallelism that makes power swing together.
- [[Cluster Scheduling]] — Power-aware placement, capping and pausing jobs on demand.
- [[AI Accelerators]] — Power and efficiency across GPU and non-GPU accelerators.
