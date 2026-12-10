---
aliases:
  - GPU Energy Measurement
  - GPU Power Telemetry
  - Joules per Token
  - NVML Energy Counter
tags:
  - gpu-programming
  - tools
  - power
  - energy
  - telemetry
  - benchmarking
status: complete
sources:
  - https://arxiv.org/html/2312.02741v3
  - https://userweb.cs.txstate.edu/~mb92/papers/gpgpu14.pdf
  - https://docs.nvidia.com/deploy/nvidia-smi
  - https://docs.nvidia.com/deploy/nvml-api/api/group__nvmlDeviceQueries.html
  - https://docs.nvidia.com/deploy/nvml-api/api/group__nvmlFieldValueEnums.html
  - https://docs.nvidia.com/datacenter/dcgm/latest/reference/field-identifiers.html
  - https://forums.developer.nvidia.com/t/value-from-nvmldevicegettotalenergyconsumption-seems-to-be-off-by-a-factor/336318
  - https://rocm.docs.amd.com/projects/amdsmi/en/latest/doxygen/docBin/html/group__tagPowerQuery.html
  - https://arxiv.org/html/2412.12426v2
  - https://arxiv.org/pdf/2504.17883
  - https://arxiv.org/html/2505.06371v2
  - https://arxiv.org/html/2601.22076v2
  - https://github.com/ml-energy/zeus
  - https://pytorch.org/blog/zeus/
  - https://buttondown.com/ml-energy/archive/engineering-thermally-stable-gpu-energy-profiling
  - https://henrycgbaker.github.io/llenergymeasure/explanation/methodology/energy-measurement
  - https://arxiv.org/html/2410.12032v2
  - https://arxiv.org/html/2508.15734v1
  - https://arxiv.org/html/2605.24461
  - https://arxiv.org/html/2609.29707v1
  - https://arxiv.org/pdf/2412.17830
created: 2026-12-10
updated: 2026-12-10
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#Power, Energy and the Integral|Power, Energy and the Integral]]
    - [[#The Measurement Boundary|The Measurement Boundary]]
    - [[#Sampling, Averaging Windows and Duty Cycle|Sampling, Averaging Windows and Duty Cycle]]
    - [[#Absolute Versus Marginal Energy|Absolute Versus Marginal Energy]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#The Telemetry Stack, Chip to Facility|The Telemetry Stack, Chip to Facility]]
    - [[#What nvidia-smi and NVML Actually Report|What nvidia-smi and NVML Actually Report]]
    - [[#Reading the Energy Counter Around a Workload|Reading the Energy Counter Around a Workload]]
    - [[#A Measurement Recipe That Survives Undersampling|A Measurement Recipe That Survives Undersampling]]
    - [[#Kernel-Level Power: Correcting Lag and Stitching Runs|Kernel-Level Power: Correcting Lag and Stitching Runs]]
    - [[#Measuring Joules per Token Correctly|Measuring Joules per Token Correctly]]
    - [[#Fleet Telemetry: DCGM, BMCs, PSUs and Calibration|Fleet Telemetry: DCGM, BMCs, PSUs and Calibration]]
    - [[#AMD Equivalents|AMD Equivalents]]
- [[#Where It Is Now|Where It Is Now]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*Every GPU energy number is a power sensor's reading, averaged over some window, sampled some fraction of the time, integrated over some interval and drawn around some boundary. Get any of those four wrong and the number can be off by tens of percent while looking perfectly precise.*

- **The on-board sensor undersamples.** On A100, nvidia-smi's power reading averages only 25 ms of every 100 ms; on H100 the *instant* reading does the same, while the default and *average* readings average over 1 second. Naive energy figures built on these readings erred by up to 70%, and the sensor itself is only good to roughly ±5% ([Yang, Adámek & Armour](https://arxiv.org/html/2312.02741v3)).
- **Prefer the energy counter, and still check it.** NVML keeps a cumulative energy counter in millijoules since the driver loaded (`nvmlDeviceGetTotalEnergyConsumption`); reading it before and after a workload avoids your own polling and integration error ([NVML](https://docs.nvidia.com/deploy/nvml-api/api/group__nvmlDeviceQueries.html)), which is what Zeus and the ML.ENERGY Benchmark do ([Zeus](https://github.com/ml-energy/zeus)). NVIDIA does not document how the counter samples, and at least one user report shows it disagreeing with power × time ([NVIDIA forums](https://forums.developer.nvidia.com/t/value-from-nvmldevicegettotalenergyconsumption-seems-to-be-off-by-a-factor/336318)).
- **The boundary decides the answer.** Google's median Gemini text prompt costs 0.24 Wh when host CPU and DRAM, idle reserve machines and datacenter overhead are counted, but 0.10 Wh counting only active accelerators in the best datacenters ([Google, arXiv 2508.15734](https://arxiv.org/html/2508.15734v1)). On an agentic-coding server, GPU-only telemetry missed about 44% of system energy ([Luo et al., arXiv 2609.29707](https://arxiv.org/html/2609.29707v1)).
- **Joules per token is a steady-state number.** Measure energy and tokens over the window where the server runs at its configured batch size, then divide ([ML.ENERGY Benchmark](https://arxiv.org/html/2505.06371v2)). Batch size alone moves it 3 to 5x ([Where Do the Joules Go?](https://arxiv.org/html/2601.22076v2)), and TDP-based estimates overstate it by up to 4.1x ([ML.ENERGY Benchmark](https://arxiv.org/html/2505.06371v2)).
- **Now (Dec 2026):** nvidia-smi reports GPU, module (Hopper and newer datacenter parts) and GPU-memory power, each as instant and 1 s average ([nvidia-smi docs](https://docs.nvidia.com/deploy/nvidia-smi)); DCGM has moved to whole-joule energy fields (field 1611) ([DCGM fields](https://docs.nvidia.com/datacenter/dcgm/latest/reference/field-identifiers.html)); Meta calibrates rack PSU telemetry to the 70th percentile of each minute's samples ([Meta, arXiv 2605.24461](https://arxiv.org/html/2605.24461)); and the ML.ENERGY leaderboard v3 measures inference energy on H100 and B200 ([Zeus repo](https://github.com/ml-energy/zeus)).

## ***The Problem***
---
*Energy is now a design metric for kernels, serving systems and whole clusters, but the instruments most people use were built to show a rough power number on a dashboard, not to account for joules. Each common shortcut fails in a predictable way.*

| Shortcut | Why it fails | How big the error gets |
|---|---|---|
| **Multiply TDP by runtime** | GPUs rarely sit at TDP; memory-bound and lightly batched work draws far less | "nearly always an overestimation", worst case 4.1x (CodeGemma 2B on H100) ([ML.ENERGY Benchmark](https://arxiv.org/html/2505.06371v2)) |
| **Poll `nvidia-smi` and integrate** | The reading is a windowed average that covers only part of each update period, so short phases are missed or counted wrongly | Up to 70% on short workloads; about 39% average before correction ([Yang et al.](https://arxiv.org/html/2312.02741v3)) |
| **Time one short kernel** | The sensor lags and keeps reading high after the kernel ends | On a K20, 3.25 J of real kernel energy came with 119 J of lagging "tail" ([Burtscher et al.](https://userweb.cs.txstate.edu/~mb92/papers/gpgpu14.pdf)) |
| **Count only the GPU** | Host CPUs, DRAM, fans, power conversion and idle capacity also burn energy for the same work | GPU-only telemetry missed about 44% of system energy for an agent workload ([Luo et al.](https://arxiv.org/html/2609.29707v1)) |
| **Trust rack PSU readings** | PSUs are tuned to overestimate so the rack stays safely under budget | Meta found PSU readings consistently above oscilloscope and panel-meter ground truth and had to calibrate ([Meta](https://arxiv.org/html/2605.24461)) |
| **Report energy per token from a benchmark at batch 1** | Static power is paid regardless of work, so low utilization inflates energy per token | 3 to 5x swings from batch size alone ([Where Do the Joules Go?](https://arxiv.org/html/2601.22076v2)) |

The stakes have grown. Operators provision megawatts from these readings ([[GPU Power, Thermals and Power Smoothing]]), papers compare GPUs and serving systems by joules per token, and kernel autotuners now optimize for energy as well as time ([PowerSensor3](https://arxiv.org/pdf/2504.17883)).

## ***Foundations***
---
*Four ideas carry the rest: energy is the integral of power, every reading has a boundary, every sensor has a window and a duty cycle, and "how much energy did this work cost" has two honest answers depending on whether idle power counts.*

### Power, Energy and the Integral

Power $P(t)$ is a rate in watts; energy $E$ in joules is power accumulated over time:

$$
E = \int_{t_0}^{t_1} P(t)\, dt \;\approx\; \sum_{i} P_i \,\Delta t_i
$$

*In words: energy is the area under the power curve between start and end. With discrete samples you add up each sample's power times the time it stands for.* The approximation is only as good as the assumption that each sample $P_i$ represents its whole interval $\Delta t_i$. Burtscher et al. found the K20's sample spacing varied from 0.266 ms to 130 ms, and assuming a constant interval instead of the real timestamps gave 1,205 J instead of 1,066 J, a 13% error ([Burtscher et al.](https://userweb.cs.txstate.edu/~mb92/papers/gpgpu14.pdf)).

**Worked example.** A kernel loop runs 10 s on an H100 at an average 650 W: $E = 650 \times 10 = 6{,}500$ J, or 1.8 Wh (1 Wh = 3,600 J). A ±5% sensor error alone is ±325 J, before any sampling error.

### The Measurement Boundary

"GPU power" can mean any of several boundaries, and each larger one includes things the smaller ones miss:

| Boundary | What it includes | Typical instrument |
|---|---|---|
| **GPU board** | The GPU package, HBM and board circuitry | NVML power and energy counter, nvidia-smi "GPU Power Readings" ([nvidia-smi docs](https://docs.nvidia.com/deploy/nvidia-smi)) |
| **GPU memory** | HBM subsystem alone | nvidia-smi "GPU Memory Power Readings" |
| **Module** | "GPU + supported NVIDIA CPU + other components", on Hopper and newer datacenter parts | nvidia-smi "Module Power Readings"; see [[Coherent CPU-GPU Superchips]] |
| **Node** | GPUs, host CPUs, DRAM, NICs, fans, VRM and PSU losses | BMC via IPMI or Redfish, CPU RAPL counters ([[Thermal Management and Power Capping]]) |
| **Rack** | All nodes plus switches and PSU conversion | PSU telemetry, rack PDU |
| **Hall or site** | Racks plus cooling and power-distribution overhead | Panel meters (DCIM), PUE |

Two rules follow. Name the boundary next to every number. And never add readings from nested boundaries: socket-level counters can already include things a separate reading also counts ([Beginner's Guide](https://arxiv.org/pdf/2412.17830)).

### Sampling, Averaging Windows and Duty Cycle

An on-board sensor does not report instantaneous power. It reports an average over a window $w$, refreshed every update period $T$. The fraction of time the readings actually cover is the duty cycle:

$$
D = \frac{w}{T}
$$

*In words: if the sensor averages the last 25 ms but only refreshes every 100 ms, it sees a quarter of what happened.* Yang et al. measured these windows across more than 70 GPUs and 12 generations ([Yang et al.](https://arxiv.org/html/2312.02741v3)):

| GPU family | Window $w$ / update period $T$ | Duty cycle |
|---|---|---|
| Volta, Pascal (e.g. GTX 1080 Ti) | 10 ms / 20 ms | 50% |
| Turing | 100 ms / 100 ms | 100% |
| A100 (all drivers tested) | 25 ms / 100 ms | 25% |
| H100, `instant` reading | 25 ms / 100 ms | 25% |
| H100, default and `average` readings | 1 s running average | continuous, but slow to respond |
| Other Ampere and Ada (most drivers) | 1 s running average | continuous, but slow |
| GH200 | GPU 20 ms and CPU 10 ms of each 100 ms | 20% GPU, 10% CPU |

**Worked example.** A100 duty cycle: $D = 25/100 = 0.25$, so 75% of activity is never observed. A phase that lasts 30 ms may fall entirely inside the 75 ms blind spot or be counted as if it lasted the full 100 ms, so its energy is either missing or roughly tripled. Only many repetitions with random phase make the errors average out.

A long window has the opposite problem: it smooths. A 1 s running average responds to a step in power as "a linear growth over 1 second" ([Yang et al.](https://arxiv.org/html/2312.02741v3)), so the first second of any workload reads low and the second after it ends reads high.

### Absolute Versus Marginal Energy

A GPU draws power even when idle, so "the energy of this job" has two definitions ([Beginner's Guide](https://arxiv.org/pdf/2412.17830)):

$$
E_{\text{marginal}} = E_{\text{measured}} - P_{\text{idle}} \cdot t
$$

*In words: absolute energy is everything the meter saw; marginal energy subtracts what the device would have burned doing nothing for the same time.* Absolute energy is what the facility pays for and is the right number for capacity planning. Marginal energy isolates the work, useful for comparing kernels, but it hides the fact that idle time is not free. The guide's advice is to report both. Tools that subtract a baseline measure idle power first (one common default is 30 s of idle sampling) ([LLenergyMeasure methodology](https://henrycgbaker.github.io/llenergymeasure/explanation/methodology/energy-measurement)).

## ***How We Got Here***
---
*Measurement went from external meters on workstation cards, to trusting the on-board sensor, to discovering how badly that sensor undersamples, and finally to boundary-aware methods for joules per token and calibrated fleet telemetry.*

```mermaid
timeline
    title Measuring GPU energy, from K20 sensors to calibrated fleets
    2014 : Burtscher et al. : K20 sensor lags like a charging capacitor, correction formula
    Volta era : NVML energy counter : cumulative mJ since driver load, tools read it instead of polling
    Dec 2023-Dec 2024 : Yang, Adamek and Armour : 25 percent duty cycle on A100 and H100, up to 70 percent energy error
    Oct 2024 : MLPerf Power paper : analyzer-based wall power for inference, cluster telemetry for training
    2024-2025 : Zeus and ML.ENERGY Benchmark : steady-state joules per token, TDP estimates up to 4.1x too high
    Apr 2025 : PowerSensor3 : open 20 kHz external sensor for PCIe cards
    Aug 2025 : Google Gemini footprint : 0.24 Wh full boundary vs 0.10 Wh accelerator-only
    Dec 2025-Jan 2026 : ML.ENERGY leaderboard v3 : 46 models on H100 and B200
    2026 : Meta P70 calibration and agent profiling : PSU telemetry calibrated, GPU-only misses 44 percent
```

- **Sensors that lag (2014).** Burtscher, Zecena and Zong showed the K20's built-in sensor behaved like a capacitor charging and discharging, produced a long "tail" after each kernel, and really refreshed at about 66.7 Hz. They modeled the lag with a constant $C \approx 0.84$ s and published a correction ([Burtscher et al.](https://userweb.cs.txstate.edu/~mb92/papers/gpgpu14.pdf)).
- **Counters replace polling.** NVML added a cumulative energy counter, "Total energy consumption for the GPU in mJ since the driver was last reloaded" ([NVML field values](https://docs.nvidia.com/deploy/nvml-api/api/group__nvmlFieldValueEnums.html)). Tools such as Zeus read it on Volta and newer GPUs and fall back to polling power on older ones ([LLenergyMeasure methodology](https://henrycgbaker.github.io/llenergymeasure/explanation/methodology/energy-measurement)).
- **Undersampling exposed (2023-2024).** Yang, Adámek and Armour's study across 70+ GPUs found the averaging windows above, a roughly ±5% proportional sensor error rather than NVIDIA's stated ±5 W, and a recipe that cut average energy error from 39.27% to 4.89% ([Yang et al.](https://arxiv.org/html/2312.02741v3)).
- **Benchmarks with energy (2024-2025).** MLPerf Power measures inference systems with SPEC-approved external analyzers through PTDaemon and training clusters with their own out-of-band telemetry ([MLPerf Power](https://arxiv.org/html/2410.12032v2)); the ML.ENERGY Benchmark (NeurIPS 2025 Datasets and Benchmarks spotlight, per the [Zeus repo](https://github.com/ml-energy/zeus)) standardized steady-state energy per token for 40 models ([ML.ENERGY Benchmark](https://arxiv.org/html/2505.06371v2)).
- **Boundaries made explicit (2025-2026).** Google published a full-boundary per-prompt figure ([arXiv 2508.15734](https://arxiv.org/html/2508.15734v1)); Meta calibrated rack PSU telemetry against panel meters to raise GPU power limits safely ([Meta](https://arxiv.org/html/2605.24461)); and system-level studies showed how much GPU-only telemetry leaves out ([Luo et al.](https://arxiv.org/html/2609.29707v1)).

## ***How It Works***
---
*Pick the boundary first, then the instrument that matches it, then a protocol that defeats that instrument's window and lag. For per-token or per-request numbers, measure only the steady state and divide by the work done in it.*

### The Telemetry Stack, Chip to Facility

```mermaid
flowchart BT
    subgraph Chip["GPU board"]
        S["On-board power sensor: windowed average, about +-5 percent"]
        C["NVML energy counter: mJ since driver load"]
    end
    subgraph Node["Node"]
        N["nvidia-smi and NVML: GPU, module and memory power"]
        R["CPU RAPL and DRAM counters"]
        B["BMC: IPMI or Redfish system power, about 1 Hz"]
    end
    subgraph Fleet["Rack and fleet"]
        D["DCGM and dcgm-exporter: per-GPU fields to Prometheus"]
        P["PSU telemetry: 100 ms RMS, 1 s running average"]
        M["Panel meters (DCIM) and oscilloscopes: ground truth"]
    end
    S --> C --> N --> D
    R --> B
    P --> M
```

Each layer averages the one below it and adds its own window. That is why a fleet dashboard can show smooth 1 s power while the GPUs underneath swing by hundreds of watts in tens of milliseconds ([[GPU Power, Thermals and Power Smoothing]]). The PSU path figures are Meta's GB200 racks: a metering IC computes RMS power every 100 ms and a DSP applies a 1 s running average before logging every few seconds ([Meta](https://arxiv.org/html/2605.24461)).

### What nvidia-smi and NVML Actually Report

nvidia-smi now groups power into three families, each with an average and an instantaneous value ([nvidia-smi docs](https://docs.nvidia.com/deploy/nvidia-smi)):

| Reading | nvidia-smi definition | Support |
|---|---|---|
| GPU Average Power Draw | "The average power draw for the entire board for the last second" | Ampere (except GA100) and newer |
| GPU Instantaneous Power Draw | "The last measured power draw for the entire board" | |
| Module Average / Instantaneous | Same, for "GPU + supported NVIDIA CPU + other components" | Hopper and newer datacenter products |
| GPU Memory Average / Instantaneous | Same, for "the GPU memory subsystem" | |

NVML exposes the same quantities through field values and calls ([NVML field values](https://docs.nvidia.com/deploy/nvml-api/api/group__nvmlFieldValueEnums.html), [NVML device queries](https://docs.nvidia.com/deploy/nvml-api/api/group__nvmlDeviceQueries.html)):

| NVML | Unit | Notes |
|---|---|---|
| `nvmlDeviceGetPowerUsage` / `NVML_FI_DEV_POWER_AVERAGE` | mW | Board power, averaged |
| `NVML_FI_DEV_POWER_INSTANT` | mW | "Current GPU power, supported on all architectures" |
| `nvmlDeviceGetTotalEnergyConsumption` / `NVML_FI_DEV_TOTAL_ENERGY_CONSUMPTION` | mJ | Cumulative since driver reload; resets with the driver |

Two cautions. "Instantaneous" means the latest windowed sample, not a true instant: on H100 it is the 25 ms window ([Yang et al.](https://arxiv.org/html/2312.02741v3)). And the energy counter's internal sampling is not documented. On an RTX 6000 Ada, one user saw counter differences of 70 J to 100 J per 5 s at idle where power × time gave about 160 J, a 1.6 to 2.3x gap, and a second user saw the same; the thread has no NVIDIA answer ([NVIDIA forums](https://forums.developer.nvidia.com/t/value-from-nvmldevicegettotalenergyconsumption-seems-to-be-off-by-a-factor/336318)). Cross-check the counter against integrated power on your own GPU model before trusting it.

### Reading the Energy Counter Around a Workload

The simplest correct measurement brackets the work with two counter reads, after making sure the GPU has really finished:

```python
import pynvml, torch, time

pynvml.nvmlInit()
h = pynvml.nvmlDeviceGetHandleByIndex(0)

torch.cuda.synchronize()
e0 = pynvml.nvmlDeviceGetTotalEnergyConsumption(h)   # mJ
t0 = time.perf_counter()

for _ in range(iters):
    run_workload()

torch.cuda.synchronize()
t1 = time.perf_counter()
e1 = pynvml.nvmlDeviceGetTotalEnergyConsumption(h)

joules = (e1 - e0) / 1000.0
print(f"{joules:.1f} J, {joules / (t1 - t0):.1f} W average, {joules / iters:.3f} J per iteration")
```

- `nvmlInit` and `nvmlDeviceGetHandleByIndex(0)` open NVML and pick GPU 0. With several GPUs, read every GPU the job uses and add them.
- The first `torch.cuda.synchronize()` waits for earlier queued work, so none of it lands inside the window ([[Streams, Events and Async Execution]]).
- `nvmlDeviceGetTotalEnergyConsumption` returns millijoules since the driver loaded, so only the difference matters.
- The loop runs the workload `iters` times. Make the window long, at least several seconds, so the sensor's window and lag are small next to it.
- The second synchronize ensures the GPU is done before the second read; without it the counter stops while kernels are still running.
- Dividing by 1,000 gives joules; dividing by elapsed time gives average power, a sanity check against the expected range for the GPU.

Zeus wraps the same idea as named, nestable measurement windows (`monitor.begin_window("epoch")` ... `monitor.end_window("epoch")`) with "typically single digit milliseconds" of overhead, and also covers CPU, DRAM, AMD GPUs, Apple Silicon and Jetson ([PyTorch blog](https://pytorch.org/blog/zeus/), [Zeus repo](https://github.com/ml-energy/zeus)).

Two things this snippet does not fix: the GPU's temperature, which raises power for the same computation ("The higher the temperature, the higher power and energy for the same computation"), so back-to-back trials drift unless you warm up and cool down consistently ([ML.ENERGY newsletter, Mar 2026](https://buttondown.com/ml-energy/archive/engineering-thermally-stable-gpu-energy-profiling)); and the sensor's ±5% proportional error ([Yang et al.](https://arxiv.org/html/2312.02741v3)).

### A Measurement Recipe That Survives Undersampling

When you must use polled power, for example on older GPUs or to see a power trace, Yang et al.'s recipe cut energy error from 39.27% to 4.89% on average ([Yang et al.](https://arxiv.org/html/2312.02741v3)):

```mermaid
flowchart LR
    A["Repeat the workload 32 times or for at least 5 s"] --> B["If the window is short, insert 8 evenly spaced controlled delays"]
    B --> C["Run 4 separate trials with a random delay between them"]
    C --> D["Discard the rise-time part: e.g. first 100 ms on A100, first 1,250 ms with a 1 s average"]
    D --> E["Shift the trace to line up with GPU activity"]
    E --> F["Optional: apply the per-GPU gain and offset correction"]
```

- **Repetition and random delays** make each part of the kernel land in the sensor's visible 25% about equally often, so the undersampling averages out.
- **Discarding the rise** removes the period when a 1 s average is still climbing toward the true value.
- **Gain and offset correction** fixes the proportional sensor error, which the authors say reduces it "to nearly zero" for that card. It needs an external reference measurement per GPU, so most users skip it and report ±5%.

This is the energy counterpart of [[Benchmarking GPU Kernels Correctly]]: control warm-up, repeat, randomize phase, and report the distribution.

### Kernel-Level Power: Correcting Lag and Stitching Runs

For a power *profile* inside one kernel, the on-board sensor is too slow, so researchers either correct it, stitch many runs together, or add external hardware.

**Correcting lag.** Burtscher et al. treat the sensor as a capacitor that charges toward the true power, and recover it from the slope of the readings ([Burtscher et al.](https://userweb.cs.txstate.edu/~mb92/papers/gpgpu14.pdf)):

$$
P_{\text{true}}(t_i) = P_{\text{meas}}(t_i) + C\,\frac{P_{\text{meas}}(t_{i+1}) - P_{\text{meas}}(t_{i-1})}{t_{i+1} - t_{i-1}}
$$

*In words: when the reading is rising, the true power is higher than the reading by an amount proportional to how fast it rises; when it is falling, lower.* With $C \approx 0.84$ s on a K20c, a reading climbing at 50 W/s means the true power is about $0.84 \times 50 = 42$ W above the reading. After correction, doubling a kernel's runtime doubled its energy as it should. The constant is specific to that sensor; on a K20x the raw and corrected energies differed by only 1% (680 J vs 687 J).

**Stitching runs.** AMD's FinGraV, on MI300X with an internal 1 ms power logger, runs a kernel hundreds of times with random delays, keeps only "golden runs" from the most common execution-time bin, aligns CPU and GPU clocks, and stitches the samples into one profile. It found that treating the first few executions as representative can be off by up to 36%, and that kernels shorter than the logger's window can be off by as much as 80% ([FinGraV](https://arxiv.org/html/2412.12426v2)). Short kernels also inherit power from whatever ran before them, so they must be measured in isolation.

**External sensors.** PowerSensor3 puts Hall-effect current sensors on a modified PCIe riser and the 8-pin power cables, samples at 20 kHz and is open hardware. On an RTX 4000 Ada it caught dips between execution phases that NVML's readings missed, and cut a Kernel Tuner energy-tuning run from an estimated 7,394 s to 2,274 s because each configuration no longer had to run long enough for the slow sensor ([PowerSensor3](https://arxiv.org/pdf/2504.17883)). See [[GEMM Autotuning and Kernel Selection]] and [[GPU Microbenchmarking]].

### Measuring Joules per Token Correctly

For LLM serving, the unit of work is a token, but tokens from different requests share every batch. The ML.ENERGY Benchmark's definitions ([ML.ENERGY Benchmark](https://arxiv.org/html/2505.06371v2)):

$$
\frac{E}{\text{token}} = \frac{E_{\text{steady}}}{N_{\text{tokens, steady}}}
\qquad
\frac{E}{\text{request}} = \frac{E}{\text{token}} \times \overline{N}_{\text{output tokens per request}}
$$

*In words: measure energy and generated tokens only while the server runs at its maximum configured batch size, divide, then multiply by the average output length to get a per-request figure.* Ramp-up and ramp-down are excluded because they run at smaller batches and amortize static power worse. Per-request energy cannot be observed directly, because "Iteration-level batching makes one request's energy depend on the other requests served alongside it."

What moves the number, from the v3 analysis across 46 models and 1,858 configurations on H100 and B200 ([Where Do the Joules Go?](https://arxiv.org/html/2601.22076v2)):

| Factor | Effect |
|---|---|
| Batch size | 3 to 5x lower energy per token at larger batches |
| Output length | Problem-solving responses averaged 4,625 J vs 184 J for chat, about 25x, mostly from 10x more tokens |
| Precision | FP8 cost a median 30% *more* than BF16 at batch 8 to 16, but won 11 of 12 comparisons at batch 65 to 256 ([[Low-Precision Formats - FP8, FP4 and MX]]) |
| More GPUs | Usually more energy at the same batch, unless the extra memory unlocks a bigger batch (68% lower minimum energy for GPT OSS 120B on two H100s) |
| GPU generation | B200 won 88% of LLM comparisons at matched latency, median 35% less energy |

**Worked example: the boundary on a real server.** Luo et al. served a 27B model on two RTX PRO 6000 Blackwell GPUs and measured GPUs (NVML energy counters at 10 Hz), CPU and DRAM (RAPL) and the whole box (IPMI). At 16 requests/s the GPUs drew 802 W in total for 1,494 tokens/s, and system energy was 920 mJ per token ([Luo et al.](https://arxiv.org/html/2609.29707v1)):

$$
\frac{E_{\text{GPU}}}{\text{token}} = \frac{802\ \text{W}}{1{,}494\ \text{tok/s}} \approx 0.54\ \text{J/token}
\qquad\text{vs}\qquad
0.92\ \text{J/token for the system}
$$

*In words: counting only the GPUs would report about 41% less energy per token than the server actually used.* For the agentic-coding workload, where GPUs idle at about 150 W while the CPUs run shell commands and tests, the gap was about 44%, and energy per output token was about 63x that of saturated serving.

The same boundary question appears at datacenter scale. Google's median Gemini Apps text prompt (May 2025) breaks down as active accelerators 0.14 Wh (58%), host CPU and DRAM 0.06 Wh (25%), idle reserve machines 0.02 Wh (10%) and datacenter overhead 0.02 Wh (8%), for 0.24 Wh. Counting only active accelerators in the most efficient datacenters gives 0.10 Wh, 2.4x less ([arXiv 2508.15734](https://arxiv.org/html/2508.15734v1)).

A good joules-per-token report therefore states: the boundary (GPU, node or facility), the instrument, the steady-state window, batch size and concurrency, latency target, precision, input and output lengths, GPU model and power limit. See [[LLM Serving]] for how batching and scheduling set those knobs.

### Fleet Telemetry: DCGM, BMCs, PSUs and Calibration

In a cluster, per-GPU telemetry flows through DCGM, usually exported to Prometheus by dcgm-exporter. The current field set ([DCGM field identifiers](https://docs.nvidia.com/datacenter/dcgm/latest/reference/field-identifiers.html)):

| ID | Field | Unit and meaning |
|---|---|---|
| 155 | `DCGM_FI_DEV_BOARD_POWER_WATTS` | "Power usage for the device in Watts" |
| 157 | `DCGM_FI_DEV_BOARD_POWER_RAW_WATTS` | "Current instantaneous power usage of the device in Watts" |
| 156 | `DCGM_FI_DEV_TOTAL_ENERGY_CONSUMPTION` | mJ since driver reload; now deprecated in favor of 1611 |
| 1611 | `DCGM_FI_DEV_GPU_ENERGY_JOULES_TOTAL` | "Cumulative whole joules since the driver was last reloaded" |
| 1133 | `DCGM_FI_DEV_MODULE_POWER_WATTS` | "Module current power usage" |
| 1132 | `DCGM_FI_DEV_SYSIO_POWER_WATTS` | "SoC current power usage" |
| 164 | `DCGM_FI_DEV_BOARD_POWER_LIMIT_ENFORCED_WATTS` | "Effective power limit that the driver enforces after taking into account all limiters" |
| 165-167 | `..._POWER_PROFILE_REQUESTED/ENFORCED/SUPPORTED_MASK` | Workload power profiles, Blackwell and newer |
| 1617 | `DCGM_FI_DEV_GPU_POWER_THROTTLE_SECONDS_TOTAL` | Cumulative seconds power-throttled; replaces field 240 |

Older dashboards use the earlier names for the same IDs. For energy accounting, scrape the cumulative counter and take differences (a Prometheus `increase()` over the job's lifetime), rather than averaging sampled watts; counters survive scrape gaps, sampled watts do not. Note the reset on driver reload, which [[GPU Fault Tolerance in Production]] remediation can trigger.

Above the GPU, Meta's GB200 experience shows why rack telemetry needs calibration. PSU readings "consistently overestimate[] power usage to ensure safe operation within the power budget". Meta compared them with an oscilloscope on one rack's AC input and with DCIM panel meters that aggregate several racks, and found that the 70th percentile of each minute's PSU samples "closely matches the DCIM sensor values". With P70 as the standard aggregation, it raised the GPU power limit from the provisioned 960 W to 1,020 W for about 2% to 3% more performance within the same budget ([Meta](https://arxiv.org/html/2605.24461)). The general lesson: calibrate the cheap, everywhere sensor against a scarce, accurate one, then pick the statistic that matches.

### AMD Equivalents

AMD SMI exposes `amdsmi_get_energy_count`, an "energy accumulator counter" returned with its resolution in microjoules and a 1 ns timestamp. It is "not supported on virtual machine guest", so cloud VMs may have no counter at all ([AMD SMI power queries](https://rocm.docs.amd.com/projects/amdsmi/en/latest/doxygen/docBin/html/group__tagPowerQuery.html)). On a Radeon PRO W7700, AMD SMI readings closely matched PowerSensor3 ([PowerSensor3](https://arxiv.org/pdf/2504.17883)). See [[ROCm and HIP]] for the wider stack and [[GPU Power, Thermals and Power Smoothing]] for AMD's throttle "violation" counters.

## ***Where It Is Now***
---
*As of December 2026: the tools are good enough to measure energy honestly, but only if you know their windows and boundaries. Vendors have added more power domains, benchmarks report steady-state energy per token on Blackwell, and operators calibrate their telemetry instead of trusting it.*

- **More power domains in the driver.** nvidia-smi now reports GPU board, module and GPU-memory power, each as a 1 s average and an instantaneous value ([nvidia-smi docs](https://docs.nvidia.com/deploy/nvidia-smi)).
- **DCGM moved to explicit units.** Energy is now field 1611 in whole joules, with the millijoule field 156 deprecated; power-profile masks and throttle-seconds counters are first-class fields ([DCGM field identifiers](https://docs.nvidia.com/datacenter/dcgm/latest/reference/field-identifiers.html)).
- **Benchmarks on Blackwell.** The ML.ENERGY leaderboard v3 (Dec 2025) and its "Where Do the Joules Go?" analysis (Jan 2026) cover 46 models on H100 and B200 with Zeus; Zeus added CPU, DRAM, AMD, Apple Silicon and Jetson support in 2025 and a thermally stable profiler in 2026 ([Zeus repo](https://github.com/ml-energy/zeus), [Where Do the Joules Go?](https://arxiv.org/html/2601.22076v2), [ML.ENERGY newsletter](https://buttondown.com/ml-energy/archive/engineering-thermally-stable-gpu-energy-profiling)).
- **System boundaries are spreading.** Studies of agentic workloads (Aug 2026) measure GPU, CPU, DRAM and whole-node power together and find GPU-only numbers miss 41% to 45% of energy ([Luo et al.](https://arxiv.org/html/2609.29707v1)); Google's per-prompt methodology counts idle capacity and PUE ([arXiv 2508.15734](https://arxiv.org/html/2508.15734v1)).
- **Fleets calibrate.** Meta's P70-of-PSU-samples calibration against panel meters (paper v3, Oct 2026) is the clearest public example of turning telemetry into a safe power limit ([Meta](https://arxiv.org/html/2605.24461)).
- **Open problems in tooling.** The NVML energy counter's sampling remains undocumented, and user reports of it disagreeing with power × time are unanswered ([NVIDIA forums](https://forums.developer.nvidia.com/t/value-from-nvmldevicegettotalenergyconsumption-seems-to-be-off-by-a-factor/336318)); external sensors such as PowerSensor3 are the reference for kernel-level work ([PowerSensor3](https://arxiv.org/pdf/2504.17883)).

## ***Trade-offs & Open Problems***
---
*Every instrument trades resolution, coverage, accuracy and cost against each other, and the choice of boundary is a choice about what question you are answering.*

| Tension | Trade-off | Notes |
|---|---|---|
| **On-board vs external sensors** | On-board is free and everywhere but slow and ±5%; external is fast and calibrated but needs hardware per GPU | PowerSensor3 at 20 kHz vs NVML refreshing at about 10 Hz ([PowerSensor3](https://arxiv.org/pdf/2504.17883)) |
| **Counter vs polling** | A counter removes integration error but hides its own sampling; polling shows the trace but adds error | Undocumented counter behavior ([NVIDIA forums](https://forums.developer.nvidia.com/t/value-from-nvmldevicegettotalenergyconsumption-seems-to-be-off-by-a-factor/336318)) |
| **Short window vs long window** | Short windows respond fast but miss time; long windows cover everything but smear transitions | 25 ms of 100 ms vs 1 s running average on H100 ([Yang et al.](https://arxiv.org/html/2312.02741v3)) |
| **Narrow vs wide boundary** | GPU-only isolates the kernel; system or facility boundaries tell you what the work really costs | 0.10 vs 0.24 Wh per prompt ([Google](https://arxiv.org/html/2508.15734v1)) |
| **Absolute vs marginal** | Subtracting idle isolates work but hides the cost of low utilization | Report both ([Beginner's Guide](https://arxiv.org/pdf/2412.17830)) |
| **Steady state vs real traffic** | Steady-state numbers are comparable; real traffic includes ramps, idle gaps and tool calls | 63x energy per token for agentic work vs saturated serving ([Luo et al.](https://arxiv.org/html/2609.29707v1)) |
| **Safety vs accuracy in rack telemetry** | PSUs overestimate on purpose; calibration recovers headroom but needs ground truth | P70 calibration ([Meta](https://arxiv.org/html/2605.24461)) |
| **Temperature** | Hot GPUs draw more for the same work, so trial order changes results | ([ML.ENERGY newsletter](https://buttondown.com/ml-energy/archive/engineering-thermally-stable-gpu-energy-profiling)) |

Open problems: documented, high-rate energy counters on every GPU; a standard boundary and reporting format for joules per token (MLPerf Power covers benchmarks, not production serving); per-tenant energy on shared GPUs under [[MIG and MPS - Sharing a GPU]], where one board sensor serves many jobs; energy accounting in cloud VMs where counters may be hidden; and attributing energy to individual requests inside a continuously batched server.

## ***Resources***
---
*Read Yang et al. first for why on-board readings mislead, the ML.ENERGY Benchmark for how to measure inference energy, and Google's and Meta's papers for what changes at datacenter scale.*

**How on-board sensors behave**
- [Part-time Power Measurements: nvidia-smi's Lack of Attention](https://arxiv.org/html/2312.02741v3): Yang, Adámek and Armour, Oxford, v3 Dec 2024. Windows and duty cycles across 70+ GPUs, error sizes, and the measurement recipe.
- [Measuring GPU Power with the K20 Built-in Sensor](https://userweb.cs.txstate.edu/~mb92/papers/gpgpu14.pdf): Burtscher, Zecena and Zong, GPGPU-7, 2014. Lag, tail energy and the capacitor correction.
- [FinGraV](https://arxiv.org/html/2412.12426v2): Singhania, Aga and Ibrahim, AMD. Fine-grain power profiles on MI300X.
- [PowerSensor3](https://arxiv.org/pdf/2504.17883): van der Vlugt et al., ASTRON and partners, Apr 2025. Open 20 kHz external sensor and comparisons with NVML and AMD SMI.

**APIs and fields**
- [nvidia-smi documentation](https://docs.nvidia.com/deploy/nvidia-smi): GPU, module and memory power readings.
- [NVML device queries](https://docs.nvidia.com/deploy/nvml-api/api/group__nvmlDeviceQueries.html) and [NVML field values](https://docs.nvidia.com/deploy/nvml-api/api/group__nvmlFieldValueEnums.html): power usage and the energy counter.
- [DCGM field identifiers](https://docs.nvidia.com/datacenter/dcgm/latest/reference/field-identifiers.html): energy, power, power-profile and throttle fields.
- [AMD SMI power queries](https://rocm.docs.amd.com/projects/amdsmi/en/latest/doxygen/docBin/html/group__tagPowerQuery.html): the AMD energy accumulator.

**Energy per token and benchmarks**
- [The ML.ENERGY Benchmark](https://arxiv.org/html/2505.06371v2): Chung et al., v2 Oct 2025. Steady-state definitions and automated optimization.
- [Where Do the Joules Go?](https://arxiv.org/html/2601.22076v2): Chung et al., Jan 2026. What drives inference energy on H100 and B200.
- [Zeus](https://github.com/ml-energy/zeus) and its [PyTorch blog introduction](https://pytorch.org/blog/zeus/): the measurement library.
- [MLPerf Power](https://arxiv.org/html/2410.12032v2): MLCommons, analyzer-based methodology and 1,841 results.
- [Where Does the Energy Go? Profiling LLM Agent Inference on Blackwell GPUs](https://arxiv.org/html/2609.29707v1): Luo et al., HKUST (Guangzhou), Aug 2026. GPU, CPU, DRAM and system energy for agents.

**Datacenter scale**
- [Google's Gemini inference footprint paper (arXiv 2508.15734)](https://arxiv.org/html/2508.15734v1): Google, Aug 2025. Full-boundary per-prompt energy and the 33x year-over-year drop.
- [Provisioning to Runtime Optimization of a 100 MW-Scale AI Cluster](https://arxiv.org/html/2605.24461): Meta, v3 Oct 2026. PSU telemetry calibration.
- [A Beginner's Guide to Power and Energy Measurement and Estimation](https://arxiv.org/pdf/2412.17830): Intel and NREL. Boundaries, absolute vs marginal, reporting.

## ***Related Notes***
---
*Energy measurement sits between the hardware that draws the power, the benchmarks that time the work, and the serving and cluster systems that pay for it.*

- [[GPU Power, Thermals and Power Smoothing]] — DVFS, power limits and smoothing: what the sensors are measuring.
- [[Benchmarking GPU Kernels Correctly]] — The timing counterpart: warm-up, clocks, repetition and distributions.
- [[GPU Microbenchmarking]] — Isolating hardware behavior, now including power.
- [[Profiling with Nsight Compute and Nsight Systems]] — Time-based profiling that energy traces complement.
- [[GEMM Autotuning and Kernel Selection]] — Autotuning for energy needs fast sensors.
- [[Streams, Events and Async Execution]] — Why you synchronize before reading a counter.
- [[Coherent CPU-GPU Superchips]] — Module power on Grace Hopper and Grace Blackwell.
- [[Blackwell Architecture]] — B200 energy results and GPU-memory power readings.
- [[Low-Precision Formats - FP8, FP4 and MX]] — When lower precision saves energy and when it does not.
- [[MIG and MPS - Sharing a GPU]] — One sensor, many tenants.
- [[GPU Fault Tolerance in Production]] — DCGM, driver reloads and fleet health.
- [[ROCm and HIP]] — AMD's SMI energy counter.
- [[Energy-Aware Training - Frequency and Power Planning]] — Using these measurements to choose clocks and power limits for training.
- [[LLM Serving]] — Batching and scheduling that set energy per token.
- [[GPU Cluster Infrastructure]] — Power provisioning around GPU clusters.
- [[Thermal Management and Power Capping]] — RAPL and the OS powercap framework for CPUs.
- [[Power Management]] — The operating system's side of power.
