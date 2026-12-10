---
tags:
  - ai-ml
  - frontier
  - agents
  - computer-use
  - gui-agents
status: draft
sources:
  - https://proceedings.mlr.press/v70/shi17a.html
  - https://arxiv.org/abs/2307.13854
  - https://arxiv.org/abs/2310.11441
  - https://arxiv.org/abs/2401.10935
  - https://arxiv.org/abs/2404.07972
  - https://arxiv.org/abs/2501.12326
  - https://arxiv.org/abs/2504.07981
  - https://arxiv.org/abs/2506.16042
  - https://arxiv.org/abs/2508.09123
  - https://arxiv.org/abs/2509.02544
  - https://arxiv.org/abs/2604.17817
  - https://arxiv.org/abs/2605.00551
  - https://arxiv.org/abs/2606.05233
  - https://arxiv.org/abs/2606.29537
  - https://www.anthropic.com/news/3-5-models-and-computer-use
  - https://anthropic.com/news/developing-computer-use
  - https://openai.com/index/computer-using-agent/
  - https://www.anthropic.com/research/prompt-injection-defenses
  - https://openai.com/index/hardening-atlas-against-prompt-injection/
  - https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-computer-use-gemini-3-5-flash/
  - https://claude.com/resources/articles/claude-in-chrome-generally-available
  - https://www.anthropic.com/claude-opus-5-5
  - https://openai.com/index/gpt-6-astra/
  - https://openai.com/index/advancing-computer-use-with-ironclad/
  - https://deploymentsafety.openai.com/gpt-6-astra/prompt-injection
  - https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool
  - https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool
  - https://developers.openai.com/api/docs/guides/tools-computer-use
  - https://osworld-v1.xlang.ai/
  - https://osworld-v2.xlang.ai/
  - https://epoch.ai/benchmarks/osworld-2
  - https://github.com/xlang-ai/OpenCUA
  - https://github.com/meituan/EvoCUA
  - https://presenc.ai/research/osworld-computer-use-leaderboard-2026
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#The Observe-Act Loop|The Observe-Act Loop]]
    - [[#Grounding, From Words to Pixels|Grounding, From Words to Pixels]]
    - [[#Screenshots, Accessibility Trees and Marks|Screenshots, Accessibility Trees and Marks]]
    - [[#Action Spaces|Action Spaces]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#One Step of a Production Agent|One Step of a Production Agent]]
    - [[#Coordinates and Screen Scaling|Coordinates and Screen Scaling]]
    - [[#Scoring Long Tasks|Scoring Long Tasks]]
    - [[#How Native Agents Are Trained|How Native Agents Are Trained]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#Benchmarks, Dated|Benchmarks, Dated]]
    - [[#What the Platforms Ship|What the Platforms Ship]]
    - [[#Open Models|Open Models]]
    - [[#Speed and Cost|Speed and Cost]]
    - [[#Prompt Injection and Safety|Prompt Injection and Safety]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A computer-use agent is a model that operates software the way a person does: it looks at the screen, decides on a click or keystroke, and repeats. It matters because most software has no API, and by late 2026 frontier models beat the human baseline on the original desktop benchmark while still failing most hour-long tasks.*

- **What it is:** a loop of observe (screenshot, accessibility tree or both), think, act (mouse, keyboard, or a reference to a page element), run inside a virtual machine or browser the application controls. It is [[Tool Use and MCP|tool use]] where the tool is the whole screen.
- **The core skill is grounding:** turning "click Save" into the right pixel. Early models could not do it from screenshots alone (5.8% best screenshot-only success on OSWorld in Apr 2024), so agents leaned on accessibility trees and on-screen marks. Models trained to count pixels removed that crutch ([Anthropic, Oct 2024](https://anthropic.com/news/developing-computer-use)).
- **Lineage:** World of Bits (2017), WebArena and Set-of-Mark (2023), OSWorld (2024), Claude computer use (Oct 2024), OpenAI's CUA and ByteDance's UI-TARS (Jan 2025), OSWorld-Verified (Jul 2025), OSWorld 2.0 (Jun 2026).
- **Where it is now (Dec 2026):** on OSWorld 2.0's 108 long workflows (median human time 1.6 hours), Claude Opus 5.5 reports 81.8% of checkpoints met ([Anthropic, Sep 2026](https://www.anthropic.com/claude-opus-5-5)), but full-task completion is still under half. Computer use is now a built-in tool of mainline models (Gemini 3.5 Flash, GPT-6 Astra, Claude 5.5), and browser agents are generally available.
- **The open problem is safety:** every page the agent reads can carry instructions. Measured attack success has fallen from double digits to near zero in vendor browser tests, but OpenAI calls prompt injection "unlikely to ever be fully 'solved'" ([OpenAI, Dec 2025](https://openai.com/index/hardening-atlas-against-prompt-injection/)).

## ***The Problem***
---
*Most of the software people use every day has no API an agent can call. The graphical interface is the one interface every program has, so an agent that can use it can use anything, at the cost of slow, error-prone, attackable perception.*

[[Tool Use and MCP|Tool use]] works when someone has written a tool: a JSON schema, an MCP server, an endpoint. Most work happens in software where nobody has: desktop apps, internal web portals, legacy enterprise systems, spreadsheets, design tools. A person handles all of them with the same eyes and hands. A computer-use agent tries to do the same.

Four things make this hard:

| Difficulty | Why it bites | Example |
|---|---|---|
| **Perception** | The agent must find a 20-pixel icon on a 1920 by 1080 screen from a description | ScreenSpot-Pro's best model at release found the right element 18.9% of the time in professional apps ([Li et al., Apr 2025](https://arxiv.org/abs/2504.07981)) |
| **Long horizons** | Real tasks take hundreds of actions; one wrong click can derail the rest | OSWorld 2.0 tasks take about 318 tool calls for a frontier model versus about 30 in OSWorld 1.0 ([Yuan et al., Jun 2026](https://arxiv.org/abs/2606.29537)) |
| **Hidden state** | What matters is often off-screen: a setting in another dialog, a value in another file | OSWorld 2.0 finds agents struggle most when the task depends on state they must infer ([Yuan et al.](https://arxiv.org/abs/2606.29537)) |
| **Untrusted input** | Every pixel on screen may come from a stranger, and text there can read like an instruction | Anthropic named prompt injection as the main security concern at launch ([Anthropic, Oct 2024](https://anthropic.com/news/developing-computer-use)) |

## ***Foundations***
---
*Four ideas carry the field: the observe-act loop, grounding instructions to screen locations, the choice of what the agent "sees", and the choice of how it acts.*

### The Observe-Act Loop

The agent and the computer take turns. At step $t$ the agent gets an observation $o_t$ (a screenshot, a text description of the interface, or both), the task, and its history. It emits an action $a_t$. The environment executes it and returns $o_{t+1}$. This is the same loop as [[Tool Use and MCP|tool use]] and ReAct, with two differences: the observation is mostly an image, and the environment is only partly visible, so the agent must remember what it saw in earlier screens.

World of Bits (Shi, Karpathy et al., ICML 2017) set this up first for the web: agents "complete tasks on the Internet by performing low-level keyboard and mouse actions," trained with behavioral cloning and reinforcement learning ([PMLR](https://proceedings.mlr.press/v70/shi17a.html)). The models of the time could only handle small synthetic pages. What changed by 2024 was the policy, not the loop: a [[Multimodal Models|vision-language model]] could now read the screen.

### Grounding, From Words to Pixels

*Grounding* means mapping an intention ("the Save button") to a concrete target (pixel $(812, 44)$ or element `button "Save"`). The OSWorld authors found it was the main reason agents failed in 2024, alongside missing knowledge of how apps work ([Xie et al., Apr 2024](https://arxiv.org/abs/2404.07972)).

- **SeeClick** (Jan 2024) pre-trained a model specifically on screenshot-to-location data and built **ScreenSpot**, a grounding benchmark across mobile, desktop and web. Its key finding: better grounding scores track better scores on full agent tasks ([Cheng et al.](https://arxiv.org/abs/2401.10935)).
- **ScreenSpot-Pro** (Apr 2025) made it harder: high-resolution screenshots from 23 professional applications across five industries and three operating systems, where targets are tiny. Best model at release: 18.9%. A cascaded visual search (zoom into likely regions, then pick) reached 48.1% without retraining ([Li et al.](https://arxiv.org/abs/2504.07981)).
- **Pixel counting.** Anthropic's account of training Claude for computer use: "Training Claude to count pixels accurately was critical." The model reads the screenshot and outputs how far to move the cursor ([Anthropic, Oct 2024](https://anthropic.com/news/developing-computer-use)).

By Sep 2026 OpenAI reports GPT-6 Astra at 92.7% on ScreenSpot-Pro without tools and Claude Fable 5 at 87.3% ([OpenAI](https://openai.com/index/gpt-6-astra/)): grounding on static screenshots is close to solved for frontier models, and the hard part has moved to long tasks. The deeper story (benchmarks, output heads, zoom search and RL for grounding) is in [[GUI Grounding]].

### Screenshots, Accessibility Trees and Marks

*What the agent observes decides what it can see, how much each step costs, and what can be faked. No single view wins on every axis.*

| Observation | What it is | Strength | Weakness |
|---|---|---|---|
| **Screenshot** | Raw pixels of the screen | Works for any app, sees icons, charts, canvas and video | Needs strong grounding; images cost many tokens; misses brief events between screenshots |
| **Accessibility tree** | The text tree the OS or browser exposes for screen readers: each element's role, name, state, position | Exact element names and states; compact for simple pages; actions can target elements directly | Often incomplete (developers skip accessibility labels); can be huge; says nothing about visual layout |
| **Screenshot + tree** | Both together | Text for precision, pixels for what the tree misses | Most tokens per step |
| **Set-of-Mark (SoM)** | Screenshot with numbered boxes drawn over detected elements; the model answers "click 14" | Turns pixel grounding into picking a number | Boxes can misalign on dense high-resolution screens; cannot express a point between boxes |

The evidence over time:

- **OSWorld, Apr 2024** (15-step limit, 1920 by 1080 screens): screenshot-only agents topped out at 5.80% (Gemini-Pro-Vision); accessibility-tree-only GPT-4 reached 12.24%; screenshot plus tree GPT-4V 12.17%; Set-of-Mark GPT-4V 11.77%. The authors note raw trees can run to "tens of thousands of tokens" and had to be filtered, and that SoM *hurt* GPT-4V relative to screenshot plus tree on high-resolution screens ([Xie et al.](https://arxiv.org/abs/2404.07972)).
- **Oct 2024 onward:** screenshot-only models overtook tree-based ones once trained for grounding: Claude 3.5 Sonnet 14.9% screenshot-only, then UI-TARS 24.6% and OpenAI's CUA 38.1% from pixels alone (see [[#How We Got Here|How We Got Here]]).
- **Accessibility text did not go away.** On Android, a 2026 study found text-only "screentext" nearly matched screenshot plus text (GPT-4o 26.7% versus 32.0%) at roughly 25 times lower model cost, and is less invasive because it needs no screen recording ([Zhang et al., Apr 2026](https://arxiv.org/abs/2604.17817)). Compressing desktop trees cut input tokens to 22% of the original and raised OSWorld success by 5.1 points ([Takeshita et al., May 2026](https://arxiv.org/abs/2605.00551)).
- **Today's browser tools use both.** Anthropic's browser toolset returns the accessibility tree with element references (`button "Search" [ref_4]`) and also offers screenshots and zoom; its docs recommend references where the tree is usable, since a tree read usually costs fewer input tokens than a screenshot, and screenshots for canvas, video and layout ([Claude docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool)). The desktop toolset, where no reliable tree exists, still works from screenshots and coordinates alone.

In plain terms: pixels are universal, trees are cheap and exact when they exist, and production agents pick per environment.

### Action Spaces

| Action space | How the agent acts | Used by |
|---|---|---|
| **Coordinates** | `left_click(812, 44)`, `type("hello")`, `key("ctrl+s")`, `scroll`, `drag` | Desktop computer use (Claude, OpenAI CUA, Gemini, UI-TARS) |
| **Element references** | `left_click(ref_4)`, `form_input(ref_3, "...")` | Browser agents reading the accessibility tree |
| **Code** | The model writes a script (for example Playwright or `pyautogui`) that drives the interface | OpenAI now recommends GPT-6 Astra with code execution, with the screenshot `computer` tool kept "as an alternative" ([OpenAI docs](https://developers.openai.com/api/docs/guides/tools-computer-use)) |
| **Hybrid** | GUI actions plus terminal and file system | UI-TARS-2's training environment "integrates file systems and terminals" ([Wang et al., Sep 2025](https://arxiv.org/abs/2509.02544)) |

The trend runs from "act only like a human" toward "act like a human only where nothing better exists": the same agent calls an API or writes code when it can and clicks when it must. That is the same economy that drives programmatic tool calling in [[Tool Use and MCP]].

## ***How We Got Here***
---
*Web research environments came first, then multimodal models made pixel-level control possible, then benchmarks forced realism and RL at scale pushed scores past the human baseline on short tasks.*

```mermaid
timeline
  title Computer-use agents
  section Web research
    2017 : World of Bits, keyboard and mouse agents on cached web pages
    2023 : WebArena, self-contained websites, GPT-4 at 14.41 percent
         : Set-of-Mark prompting for GPT-4V
  section Grounding and benchmarks
    2024 : SeeClick and ScreenSpot, grounding pre-training
         : OSWorld, 369 real desktop tasks, best model 12.24 percent
         : Claude 3.5 Sonnet computer use beta, 14.9 percent from screenshots
  section Native agents
    2025 : UI-TARS and OpenAI CUA, end-to-end pixel agents
         : ScreenSpot-Pro, OSWorld-Verified
         : UI-TARS-2 and OpenCUA, multi-turn RL and open data
  section Long horizons
    2026 : EvoCUA, open 32B model at 56.7 percent
         : OSWorld 2.0, 108 workflows, most over an hour for a skilled human
         : Computer use built into Gemini, GPT and Claude mainline models
```

| When | Step | Why it mattered |
|---|---|---|
| 2017 | **World of Bits / MiniWoB** ([Shi et al.](https://proceedings.mlr.press/v70/shi17a.html)) | Framed web tasks as RL with human-like keyboard and mouse actions and cached pages for reproducibility. |
| Jul 2023 | **WebArena** ([Zhou et al.](https://arxiv.org/abs/2307.13854)) | Realistic, self-contained sites (shopping, forum, code hosting, content management). Best GPT-4 agent 14.41% versus 78.24% for humans: a clear gap to close. |
| Oct 2023 | **Set-of-Mark** ([Yang et al.](https://arxiv.org/abs/2310.11441)) | Showed a visual prompt (numbered marks over segmented regions) could give GPT-4V zero-shot grounding; quickly adopted for screens. |
| Jan 2024 | **SeeClick / ScreenSpot** ([Cheng et al.](https://arxiv.org/abs/2401.10935)) | Made grounding its own training target and benchmark. |
| Apr 2024 | **OSWorld** ([Xie et al.](https://arxiv.org/abs/2404.07972)) | 369 tasks in real Ubuntu (plus 43 Windows) VMs with execution-based checkers. Humans over 72.36%, best model 12.24%. Became the field's main scoreboard. |
| Oct 22, 2024 | **Claude computer use** ([Anthropic](https://www.anthropic.com/news/3-5-models-and-computer-use)) | First frontier model shipped for general desktop control, as a public beta API. 14.9% screenshot-only on OSWorld (22.0% with more steps), roughly double the next system; Anthropic called it "cumbersome and error-prone." |
| Jan 21, 2025 | **UI-TARS** ([Qin et al.](https://arxiv.org/abs/2501.12326)) | Open, end-to-end "native" agent from screenshots only, trained on reflective traces from hundreds of VMs. OSWorld 24.6 at 50 steps. |
| Jan 23, 2025 | **OpenAI CUA / Operator** ([OpenAI](https://openai.com/index/computer-using-agent/)) | GPT-4o vision plus RL-trained reasoning. OSWorld 38.1% (prior best 22.0%), WebArena 58.1%, WebVoyager 87.0%. Shipped with confirmations, takeover and an injection monitor. |
| Apr 2025 | **ScreenSpot-Pro** ([Li et al.](https://arxiv.org/abs/2504.07981)) | Showed grounding in professional, high-resolution apps was far from solved (18.9%). |
| Jul 28, 2025 | **OSWorld-Verified** ([OSWorld site](https://osworld-v1.xlang.ai/)) | Fixed community-reported task bugs, moved evaluation to AWS (about an hour per run), and split verified from self-reported results. |
| Aug to Sep 2025 | **OpenCUA, UI-TARS-2** ([Wang et al.](https://arxiv.org/abs/2508.09123), [Wang et al.](https://arxiv.org/abs/2509.02544)) | Open data (22.6K human-annotated tasks) and multi-turn RL at scale; open models reached the 45 to 48% range. |
| Nov to Dec 2025 | **Injection defenses published** ([Anthropic](https://www.anthropic.com/research/prompt-injection-defenses), [OpenAI](https://openai.com/index/hardening-atlas-against-prompt-injection/)) | Browser agents moved to consumers, so labs reported attack success rates and RL-trained attackers. |
| Jun 2026 | **OSWorld 2.0** ([Yuan et al.](https://arxiv.org/abs/2606.29537)); **Gemini 3.5 Flash computer use** ([Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-computer-use-gemini-3-5-flash/)) | Benchmark moved to hour-scale workflows once OSWorld-Verified passed the human baseline; computer use became a built-in tool of a mainline model rather than a separate one. |
| Aug to Sep 2026 | **Claude in Chrome GA, GPT-6 Astra, Claude Opus 5.5** | Autonomous browser agents on every paid Claude plan; frontier launches lead with OSWorld 2.0 scores. |

The reason for each step was the same: once a benchmark's tasks became achievable, the field built a longer, more realistic one, and the gap moved from "can it click" to "can it finish real work."

## ***How It Works***
---
*An application runs the screen; the model only reads observations and proposes actions. Getting coordinates, scoring and training right is most of the engineering.*

### One Step of a Production Agent

```mermaid
sequenceDiagram
    participant U as User
    participant H as Harness (app)
    participant M as Model
    participant E as VM or browser
    U->>H: Task, e.g. rename the Q3 files
    H->>M: Task + tool definitions
    loop until done or step limit
        M->>H: tool_use, e.g. screenshot
        H->>E: capture screen
        E-->>H: image (and accessibility tree)
        H-->>M: tool_result
        Note over H,M: injection classifiers scan the result
        M->>H: tool_use, e.g. left_click(812, 44)
        H->>H: policy check, ask user if consequential
        H->>E: execute click
    end
    M-->>H: final message
    H-->>U: result
```

The model never touches the machine. The harness (the application) owns the VM or browser, runs every action, and is where safety checks sit: Anthropic's docs tell developers to run each action in order, stop a batch at the first failure, and require human confirmation for purchases, accepting terms and similar steps, checked before each action in a batch runs, because one batch can complete a multistep action in a single turn ([Claude docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool)).

Anthropic's current desktop toolset (`computer_toolset_20260801`) gives the model 17 actions: `screenshot` and `zoom`; left, right, middle, double and triple click; drag, mouse move, mouse down and up; `scroll`; `type`, `key` and `hold_key`; `wait`; and `cursor_position` ([Claude docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool)). `zoom` returns an upscaled crop of a region, the tool form of ScreenSpot-Pro's lesson that small targets need a closer look.

### Coordinates and Screen Scaling

Models see a resized screenshot, so the harness must map the model's coordinates back to the real screen. With scale factor $s$ (resized width over real width):

$$
x_{\text{screen}} = \frac{x_{\text{model}}}{s}, \qquad y_{\text{screen}} = \frac{y_{\text{model}}}{s}
$$

**In plain words:** if you showed the model a picture half the size, every coordinate it gives you must be doubled before you click.

**Small example (illustrative numbers):** a 2560 by 1440 display is downscaled to 1280 by 720 ($s = 0.5$). The model answers `left_click(640, 52)`. The harness clicks at $(1280, 104)$. Forget the division and the click lands in the top-left quarter of the screen. On macOS Retina displays a second factor of 2 (device pixel ratio) applies.

Current limits: Claude Opus 4.7 and later accept screenshots up to 2,576 pixels on the long edge and about 3.75 megapixels; Anthropic still recommends 1024 by 768 or 1280 by 720 for general desktop work and nothing above 1920 by 1080 ([Claude docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool)). Smaller screens mean fewer tokens and bigger targets per pixel; larger ones fit more on screen but make each element harder to hit.

### Scoring Long Tasks

OSWorld 1.0 scored each task pass or fail with a script that checks the final state of the machine. OSWorld 2.0 tasks are long enough that pass/fail alone hides progress, so each task carries about 27 weighted checkpoints and two scores are reported ([Epoch AI](https://epoch.ai/benchmarks/osworld-2), [Yuan et al.](https://arxiv.org/abs/2606.29537)):

$$
\text{partial} = \frac{\sum_i w_i \, c_i}{\sum_i w_i}, \qquad \text{binary} = \prod_i c_i
$$

where $c_i$ is 1 if checkpoint $i$ passed and 0 otherwise, and $w_i$ is its weight.

**In plain words:** *partial* is the weighted share of checkpoints met; *binary* is 1 only if every checkpoint is met. Averaged over tasks, partial measures how far agents get, binary how often they finish.

**Small example (illustrative numbers):** a task has four checkpoints with weights 1, 1, 2, 1. The agent passes the first three and misses the last. Partial $= (1+1+2)/5 = 0.8$; binary $= 0$. This is why a model can post 81.8% partial while finishing well under half of tasks.

A second piece of arithmetic explains why long tasks are hard. If each of $n$ steps independently succeeded with probability $p$ and any error were fatal, the task would succeed with probability $p^n$: at $p = 0.99$ and $n = 300$, that is $0.99^{300} \approx 0.05$. Real agents notice and undo many mistakes, so they do better than this bound, but it shows why recovery, not per-click accuracy, is the skill that long benchmarks reward. The same logic is behind τ-bench's pass^k in [[Tool Use and MCP]] and the time-horizon metric in [[LLM Evaluation and Benchmarks]].

### How Native Agents Are Trained

Two designs coexist:

- **Modular:** a planner model decides what to do in words, and a separate grounding model (or Set-of-Mark labels) turns that into a location. Easy to build on any strong model; errors compound at the hand-off. ScreenSpot-Pro's cascaded search is an example ([Li et al.](https://arxiv.org/abs/2504.07981)).
- **Native (end-to-end):** one vision-language model takes screenshots and emits actions directly. UI-TARS defined the recipe: unify the action space across platforms, train on large screenshot corpora for perception, add "system-2" reasoning (task decomposition, reflection), and iteratively collect and refine traces from hundreds of virtual machines ([Qin et al.](https://arxiv.org/abs/2501.12326)).

The data and training story since then:

| Ingredient | What it is | Example |
|---|---|---|
| **Human demonstrations** | People perform tasks while a recorder logs screens and actions | OpenCUA's AgentNet: 22.6K tasks, 200+ apps and sites, Windows, macOS and Ubuntu ([OpenCUA](https://github.com/xlang-ai/OpenCUA)) |
| **Reflective chain of thought** | Each step's reasoning is rewritten to reflect on the last action, justify this one and predict the next state | OpenCUA reports that models trained this way scale better with data and generalize to unseen apps |
| **Multi-turn RL** | Agents act in many VMs; a checker rewards finished tasks | UI-TARS-2's stabilized multi-turn RL framework and data flywheel ([Wang et al.](https://arxiv.org/abs/2509.02544)); OpenAI's CUA pairs GPT-4o vision with RL-trained reasoning ([OpenAI](https://openai.com/index/computer-using-agent/)) |
| **Synthetic environments and tasks** | Replicas of apps and generated tasks with verifiers | OpenAI's Oct 2026 Ironclad partnership built synthetic contracting tasks in hosted environments for RL ([OpenAI](https://openai.com/index/advancing-computer-use-with-ironclad/)); see [[RL Environments and Verifiers]] for the "UI gym" market and [[Synthetic Data]] |

Anthropic's early account is a useful reminder that generalization does a lot of the work: Claude was trained on "simple software such as a calculator and a text editor," with no internet access, and transferred to much wider tasks ([Anthropic, Oct 2024](https://anthropic.com/news/developing-computer-use)). The underlying model's general reasoning ([[Reasoning Models]], [[RL for Reasoning]]) and vision ([[Multimodal Models]]) carry most of the capability; computer-use training teaches the interface.

## ***Where It Is Now***
---
*As of Dec 2026, short desktop tasks are effectively solved by frontier agents, hour-long workflows are the frontier, computer use ships inside mainline models, and prompt injection is managed rather than solved.*

### Benchmarks, Dated

| Benchmark | What it tests | State (Dec 2026) |
|---|---|---|
| **OSWorld-Verified** | 369 desktop tasks, about 30 tool calls each, human 72.36% | Top entries are past the human baseline: an independent tracker lists 90.19% (Intelligence-Indeed Agent, Jul 2026) and 85.96% (Claude Fable 5, Aug 2026) as of Oct 1, 2026 ([Presenc tracker](https://presenc.ai/research/osworld-computer-use-leaderboard-2026)). The official board did not load for this run, so these are second-hand. |
| **OSWorld 2.0** | 108 long workflows, median human 1.6 hours, 69.6% over an hour, 500-step budget, partial and binary scores | At release (Jun 2026): best Claude Opus 4.8 at 20.6% binary, 54.8% partial; GPT-5.5 about 13 to 14% binary ([Yuan et al.](https://arxiv.org/abs/2606.29537), [OSWorld 2.0 site](https://osworld-v2.xlang.ai/)). Sep 2026 vendor runs on release v2.1: Claude Opus 5.5 81.8% partial, Fable 5.1 80.7%, Opus 5 74.0% ([Anthropic](https://www.anthropic.com/claude-opus-5-5)). OpenAI reports GPT-6 Astra 72.6% partial on the offline subset of release v2026.08.08, versus 70.2% for Opus 5 ([OpenAI](https://openai.com/index/gpt-6-astra/)). |
| **ScreenSpot-Pro** | Grounding in pro apps | From 18.9% (Apr 2025) to 92.7% (GPT-6 Astra) and 87.3% (Claude Fable 5), per OpenAI's Sep 2026 table ([OpenAI](https://openai.com/index/gpt-6-astra/)) |
| **WebArena** | Self-hosted web tasks, human 78.24% | Was 58.1% for CUA in Jan 2025; not reported in the 2026 launch posts read for this note |
| **Agents' Last Exam** | Professional tasks in real software | GPT-6 Astra 59.3%, Claude Opus 5 55.5% (OpenAI's table, Sep 2026) |

How to read these numbers:

- **Partial and binary are different questions.** A headline OSWorld 2.0 number is usually partial. Anthropic's page reports only partial; the tracker above cites 48.7% binary for Opus 5.5 from coverage of its system card, which this run did not confirm.
- **Releases are not comparable.** OSWorld 2.0's August release changed 45 tasks (14 against reward hacking), and the same Opus 5 configuration reportedly went from 31.43% to 44.33% binary between releases with no model change ([Presenc tracker](https://presenc.ai/research/osworld-computer-use-leaderboard-2026), second-hand). OpenAI's figure uses an offline subset. Treat cross-vendor comparisons as rough.
- **Vendor settings differ:** effort level, step budget, batched tools and safeguards all move scores. Anthropic notes its numbers ran with production safeguards on, which "likely reduces" them.

### What the Platforms Ship

| Vendor | Product (date) | Shape |
|---|---|---|
| **Anthropic** | Computer use toolset `computer_toolset_20260801` and browser toolset `browser_toolset_20260801`; Claude in Chrome generally available on all paid plans (Aug 26, 2026) | Desktop: screenshots and coordinates, 17 actions, zoom. Browser: accessibility-tree references plus screenshots, 27 default actions, tabs, about 6,600 input tokens of tool definitions. Chrome agent acts autonomously with a per-action classifier and injection probes ([Claude docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool), [Anthropic](https://claude.com/resources/articles/claude-in-chrome-generally-available)) |
| **OpenAI** | GPT-6 Astra (Sep 2026), computer use in ChatGPT, Codex and the API | Docs recommend code execution with GPT-6 Astra; the screenshot `computer` tool remains supported. Safety checks pause the task in ChatGPT and stop it in the API ([OpenAI docs](https://developers.openai.com/api/docs/guides/tools-computer-use), [OpenAI](https://openai.com/index/gpt-6-astra/)) |
| **Google** | Computer use built into Gemini 3.5 Flash (Jun 24, 2026) | Previously a separate Gemini 2.5 computer use model; now a built-in tool across browser, mobile and desktop, with optional confirmation for irreversible actions and auto-stop on detected injection ([Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-computer-use-gemini-3-5-flash/)) |

The direction: computer use is no longer a separate model or a research preview. It is one tool among many in a general agent, used when no API, MCP server or script will do.

### Open Models

- **EvoCUA** (Meituan LongCat, Jan 2026): 32B model at 56.7% on OSWorld at 50 steps and an 8B model at 46.1%; 56.48% on WindowsAgentArena (Mar 2026). Its README claims the top open-source spot ([EvoCUA](https://github.com/meituan/EvoCUA), self-reported).
- **OpenCUA** (XLANG, Aug 2025; vLLM support Jan 2026): 72B at 45.0% on OSWorld-Verified at 100 steps, ranked #1 on the board on Oct 3, 2025, with the AgentNet dataset released ([OpenCUA](https://github.com/xlang-ai/OpenCUA)).
- **UI-TARS-2** (ByteDance, Sep 2025): 47.5 on OSWorld, 73.3 on AndroidWorld, 88.2 on Online-Mind2Web ([Wang et al.](https://arxiv.org/abs/2509.02544)).

The best open score here (56.7%, Jan 2026) is still below the 72.36% human baseline that frontier agents have passed on OSWorld-Verified, and none of the open releases reports OSWorld 2.0 numbers in the sources read for this note.

### Speed and Cost

Computer-use agents are slow:

- **Steps:** on OSWorld-Human, a version of OSWorld with human-determined trajectories, the best of 16 agents took 2.7 to 4.3 times more steps than needed. Planning, reflection and self-judging model calls "account for most of the overall latency," and later steps take about three times longer than early ones as context grows ([Abhyankar et al., Jun 2025, v2 May 2026](https://arxiv.org/abs/2506.16042)).
- **Wall-clock:** OpenAI reports GPT-6 Astra at about 40 minutes per OSWorld 2.0 task versus about 75 for GPT-5.6 Sol, from demonstration runs ([OpenAI](https://openai.com/index/gpt-6-astra/)). The median human takes about 1.6 hours, but the agent figure includes failed attempts, so it is not a like-for-like comparison.
- **Tokens:** every screenshot is an image input. This is why trees and references are preferred where they work, why the [[KV Cache]] and prompt caching matter for long trajectories, and why [[Context Engineering and Agent Memory|context management]] (dropping old screenshots, summarizing) is standard in agent harnesses.

### Prompt Injection and Safety

*An agent that reads the web and acts with the user's logins turns every page into a possible attacker. Labs now publish attack success rates, and the numbers have fallen sharply, but every vendor says the problem is not solved.*

**The threat.** Text or images on a page, in an email or in a document can carry instructions. OpenAI's example from its automated red teaming: an email planted in the user's inbox told the agent to send a resignation letter to the user's CEO; when the user later asked for an out-of-office reply, the agent read the email and followed it ([OpenAI, Dec 2025](https://openai.com/index/hardening-atlas-against-prompt-injection/)). This is the screen-level version of tool poisoning in [[Tool Use and MCP]]; attack classes, defense layers and cross-surface evidence are covered in [[Prompt Injection and Agent Security]].

**Measured attack success, as published:**

| Source (date) | Setting | Result |
|---|---|---|
| Anthropic (Nov 24, 2025) | Adaptive best-of-N attacker, Claude for Chrome, 100 attempts per environment | Opus 4.5: 8.0% model only, 1.4% with improved safeguards; Sonnet 4.5: 13.8% to 1.9% ([Anthropic](https://www.anthropic.com/research/prompt-injection-defenses)) |
| Anthropic (Aug 26, 2026) | Claude in Chrome launch evaluation | Opus 5 3.8% before extra safeguards; Sonnet 5, Opus 5 and Mythos 5 0% with probes and classifier; Fable 5 0.3% ([Anthropic](https://claude.com/resources/articles/claude-in-chrome-generally-available)). Opus 4.5 scores 16.7% here even with Nov 2025 safeguards, so this attack set is much harder than the Nov 2025 one; do not compare across the two. |
| OpenAI (Sep 3, 2026) | Gray Swan indirect injection arena, 1,810 attacks across coding, tool use and computer use, 15 attempts per scenario | GPT-6 Astra 8.5% versus GPT-5.6 Sol 27.0% ([OpenAI system card](https://deploymentsafety.openai.com/gpt-6-astra/prompt-injection)) |
| Saban (Jun 2026, single author) | 793 browser episodes, hand-written attacks, Claude Sonnet 4.6 and GPT-5.4 | 0 of 140 multi-step browser attacks succeeded on frontier models, yet the same weights fell to malicious coding-agent "skill" files at up to 100% best-method success. Audit: "four of the six audited papers" pair a retired target model with unreleased attack strings ([Saban](https://arxiv.org/abs/2606.05233)) |

**How the defenses are layered** (common to Anthropic, OpenAI and Google):

1. **Training:** RL on simulated pages with embedded injections, rewarding the model for ignoring them; OpenAI trains an RL *attacker* that tests candidate injections against a simulator before committing, and feeds what it finds back into adversarial training.
2. **Classifiers and probes** on everything entering the context, and a per-action check that blocks actions that don't match the user's request (Claude in Chrome).
3. **Product limits:** confirmation before purchases, sending messages, accepting terms; logged-out or allowlisted browsing; human takeover for passwords and CAPTCHAs; enterprise domain allowlists.
4. **Environment isolation:** fresh browser profiles or VMs with minimal privileges, no credentials in screenshots, network allowlists ([Claude docs](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool), [OpenAI docs](https://developers.openai.com/api/docs/guides/tools-computer-use)); see [[MicroVMs and Sandboxing]].

What the labs say about the end state: Anthropic, "No browser agent is immune to prompt injection," and a 1% rate "still represents meaningful risk"; OpenAI, "unlikely to ever be fully 'solved'." The Saban results suggest browser robustness now lives in model weights but has not transferred to every agent surface.

## ***Trade-offs & Open Problems***
---
*Each design choice trades generality against cost, speed and safety, and the hardest remaining problems are long-horizon reliability and untrusted input.*

| Trade-off | One side | Other side | State (Dec 2026) |
|---|---|---|---|
| Screenshots vs trees | Universal, sees visuals | Cheaper, exact, less invasive | Hybrid: trees and references in browsers, pixels on the desktop |
| GUI vs code or API | Works with any app | Faster, cheaper, more reliable, easier to audit | OpenAI's docs now lead with code execution; GUI is the fallback |
| End-to-end vs modular | One model, no hand-off errors | Swap in better planners or grounders | Frontier and leading open models are end-to-end |
| Autonomy vs confirmation | Fewer interruptions | Human sees consequential actions | Products auto-approve "safe" actions with a classifier and confirm the rest |
| Benchmark realism vs reproducibility | Live sites and long tasks | Fixed VMs, stable checkers | OSWorld 2.0 releases changed scores; red-team results often unreproducible |

**Open problems:**
- **Long-horizon reliability.** Agents lose track of constraints, miss information that arrives mid-task, guess instead of asking the user, and skip verification ([Yuan et al.](https://arxiv.org/abs/2606.29537)). Full completion of hour-long workflows is still under half for the best agents.
- **Knowing when to ask.** Guessing instead of asking is listed as a failure mode; the right amount of user check-in is unsolved and product-specific.
- **Efficiency.** Several times more steps than humans, and most time spent in the model's own planning calls ([Abhyankar et al.](https://arxiv.org/abs/2506.16042)).
- **Prompt injection** has no deterministic fix; robustness varies by surface (browser versus coding skills) and by attacker strength.
- **Evaluation hygiene.** Checkers get reward-hacked and patched, vendors run different releases and subsets, and attack strings go unreleased; see [[LLM Evaluation and Benchmarks]] and [[RL Environments and Verifiers]].
- **Privacy.** Screenshots capture everything on screen; text views ask for less access ([Zhang et al.](https://arxiv.org/abs/2604.17817)).
- **Monitoring.** A reviewer reading an agent's trace sees hundreds of clicks; how to oversee that is an open question shared with [[Chain-of-Thought Faithfulness and Monitorability]].

## ***Resources***
---
*Papers for the foundations, benchmark sites for the scoreboard, lab posts and docs for what ships, and safety posts and papers for the threat picture.*

**Papers**
- [World of Bits](https://proceedings.mlr.press/v70/shi17a.html): Shi, Karpathy et al., ICML 2017. Keyboard-and-mouse web agents.
- [WebArena](https://arxiv.org/abs/2307.13854): Zhou et al., Jul 2023. Self-contained realistic websites.
- [Set-of-Mark Prompting](https://arxiv.org/abs/2310.11441): Yang et al., Oct 2023. Visual marks for grounding.
- [SeeClick](https://arxiv.org/abs/2401.10935): Cheng et al., Jan 2024. Grounding pre-training and ScreenSpot.
- [OSWorld](https://arxiv.org/abs/2404.07972): Xie et al., Apr 2024. Real desktop VMs; observation-type comparison.
- [UI-TARS](https://arxiv.org/abs/2501.12326): Qin et al., Jan 2025. Native end-to-end GUI agent.
- [ScreenSpot-Pro](https://arxiv.org/abs/2504.07981): Li et al., Apr 2025. High-resolution professional grounding.
- [OSWorld-Human](https://arxiv.org/abs/2506.16042): Abhyankar et al., Jun 2025 (v2 May 2026). Agent efficiency.
- [OpenCUA](https://arxiv.org/abs/2508.09123): Wang et al., Aug 2025. Open data, models and reflective CoT.
- [UI-TARS-2](https://arxiv.org/abs/2509.02544): Wang et al., Sep 2025. Multi-turn RL for GUI agents.
- [Screentext vs Screenshots](https://arxiv.org/abs/2604.17817): Zhang et al., Apr 2026. Android text versus image observations.
- [A11y-Compressor](https://arxiv.org/abs/2605.00551): Takeshita et al., May 2026. Compact accessibility trees.
- [Domain-Conditioned Safety in Frontier CUAs](https://arxiv.org/abs/2606.05233): Saban, Jun 2026. Single author; browser versus coding injection and a reproducibility audit.
- [OSWorld 2.0](https://arxiv.org/abs/2606.29537): Yuan et al., Jun 2026. Long-horizon workflows.

**Benchmarks**
- [OSWorld / OSWorld-Verified](https://osworld-v1.xlang.ai/) and [OSWorld 2.0](https://osworld-v2.xlang.ai/): XLANG Lab.
- [OSWorld 2.0 on Epoch AI](https://epoch.ai/benchmarks/osworld-2): scoring and step budget.
- [OSWorld leaderboard tracker](https://presenc.ai/research/osworld-computer-use-leaderboard-2026): Presenc AI, Oct 2026. Secondary; used where the official board would not load.

**Lab posts and docs**
- [Introducing computer use](https://www.anthropic.com/news/3-5-models-and-computer-use) and [Developing a computer use model](https://anthropic.com/news/developing-computer-use): Anthropic, Oct 2024.
- [Computer-Using Agent](https://openai.com/index/computer-using-agent/): OpenAI, Jan 2025.
- [Introducing computer use in Gemini 3.5 Flash](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-computer-use-gemini-3-5-flash/): Google, Jun 2026.
- [Claude in Chrome is generally available](https://claude.com/resources/articles/claude-in-chrome-generally-available): Anthropic, Aug 2026.
- [GPT-6 Astra](https://openai.com/index/gpt-6-astra/) and [Advancing computer use with Ironclad](https://openai.com/index/advancing-computer-use-with-ironclad/): OpenAI, Sep and Oct 2026.
- [Introducing Claude Opus 5.5](https://www.anthropic.com/claude-opus-5-5): Anthropic, Sep 2026.
- [Computer use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool) and [Browser use tool](https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool): Claude docs, current Dec 2026.
- [Computer use guide](https://developers.openai.com/api/docs/guides/tools-computer-use): OpenAI docs, current Dec 2026.
- Repos: [OpenCUA](https://github.com/xlang-ai/OpenCUA), [EvoCUA](https://github.com/meituan/EvoCUA).

**Safety**
- [Mitigating prompt injections in browser use](https://www.anthropic.com/research/prompt-injection-defenses): Anthropic, Nov 2025.
- [Continuously hardening ChatGPT Atlas against prompt injection](https://openai.com/index/hardening-atlas-against-prompt-injection/): OpenAI, Dec 2025.
- [GPT-6 Astra system card, prompt injection](https://deploymentsafety.openai.com/gpt-6-astra/prompt-injection): OpenAI, Sep 2026.

## ***Related Notes***
---
*Where the screen-reading models come from, how agents call tools and manage context, how they are trained and judged, and how their environments are contained.*

- [[Tool Use and MCP]] — The general tool-calling loop; computer use is the tool of last resort when no API or MCP server exists, and tool poisoning is its text-only cousin.
- [[Multimodal Models]] — The vision-language models that read screenshots; native multimodal agents.
- [[Context Engineering and Agent Memory]] — Managing hundreds of screenshots and observations across long trajectories.
- [[LLM Evaluation and Benchmarks]] — OSWorld in the wider benchmark picture, time horizons and saturation.
- [[RL Environments and Verifiers]] — UI gyms, app replicas and checkers used to train computer-use agents.
- [[RL for Reasoning]] — The RL recipes behind multi-turn agent training.
- [[Reasoning Models]] — Planning and reflection between actions.
- [[Synthetic Data]] — Generated tasks and trajectories for GUI training.
- [[Chain-of-Thought Faithfulness and Monitorability]] — Overseeing what an agent does across many steps.
- [[KV Cache]] — Why long, image-heavy trajectories are expensive and how caching helps.
- [[MicroVMs and Sandboxing]] — The isolation layer under agent VMs and browsers.
- [[Capability-Safe Code for AI Agents]] — Containing agents that act through code instead of clicks.
- [[GUI Grounding]] — The perception step on its own: benchmarks, coordinate outputs, zoom search and RL with point-in-box rewards.
- [[Coding Agents]] — The sibling agent that acts through code and a terminal instead of clicks.
- [[Prompt Injection and Agent Security]] — The full threat model behind the browser numbers here: attack surfaces, defense layers, adaptive attackers and why robustness differs by surface.
