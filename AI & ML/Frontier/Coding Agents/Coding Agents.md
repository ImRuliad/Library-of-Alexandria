---
tags:
  - ai-ml
  - frontier
  - agents
  - coding
  - software-engineering
status: draft
sources:
  - https://arxiv.org/abs/2107.03374
  - https://arxiv.org/abs/2203.07814
  - https://arxiv.org/abs/2310.06770
  - https://arxiv.org/abs/2403.07974
  - https://arxiv.org/abs/2405.15793
  - https://arxiv.org/abs/2407.01489
  - https://arxiv.org/abs/2407.16741
  - https://arxiv.org/abs/2410.03859
  - https://arxiv.org/abs/2412.21139
  - https://arxiv.org/abs/2502.12115
  - https://arxiv.org/abs/2502.18449
  - https://arxiv.org/abs/2503.14499
  - https://arxiv.org/abs/2504.02605
  - https://arxiv.org/abs/2504.07164
  - https://arxiv.org/abs/2504.21798
  - https://arxiv.org/abs/2509.16941
  - https://arxiv.org/abs/2510.20270
  - https://arxiv.org/abs/2601.11868
  - https://arxiv.org/abs/2607.07946
  - https://cognition.com/blog/introducing-devin
  - https://openai.com/index/introducing-swe-bench-verified/
  - https://www.anthropic.com/news/swe-bench-sonnet
  - https://www.anthropic.com/news/3-5-models-and-computer-use
  - https://www.anthropic.com/news/claude-3-7-sonnet
  - https://openai.com/index/introducing-codex/
  - https://github.blog/news-insights/product-news/github-copilot-meet-the-new-coding-agent/
  - https://blog.google/technology/developers/introducing-gemini-cli-open-source-ai-agent/
  - https://blog.google/technology/google-labs/jules/
  - https://cursor.com/blog/composer
  - https://aider.chat/docs/repomap.html
  - https://www.anthropic.com/engineering/claude-code-sandboxing
  - https://together.ai/blog/deepswe
  - https://www.swebench.com/multilingual
  - https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/
  - https://openai.com/index/separating-signal-from-noise-coding-evaluations
  - https://cognition.com/blog/frontier-code
  - https://cognition.com/blog/frontier-code-2.0
  - https://epoch.ai/benchmarks/frontiercode
  - https://www.tbench.ai/news/terminal-bench-4-0
  - https://epoch.ai/benchmarks/terminal-bench-4/review
  - https://artificialanalysis.ai/evaluations/terminalbench-v4-0
  - https://metr.org/blog/2026-11-20-q4-2026-capability-update/
  - https://www.anthropic.com/claude-opus-5-5
  - https://openai.com/index/gpt-6-astra/
  - https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-5/
  - https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/
  - https://github.com/MoonshotAI/Kimi-K3
  - https://buttondown.com/theaggregate/archive/the-best-open-weights-model-is-now-kimi-k31-pro/
  - https://technode.com/2026/11/05/moonshot-ai-releases-kimi-k3-1-pro-model-weights/
  - https://www.anthropic.com/research/claude-code-expertise
  - https://cursor.com/blog/reward-hacking-coding-benchmarks
created: 2026-12-09
updated: 2026-12-09
---

## Table Of Contents

---

- [[#TL;DR|TL;DR]]
- [[#The Problem|The Problem]]
- [[#Foundations|Foundations]]
    - [[#What Counts as a Coding Agent|What Counts as a Coding Agent]]
    - [[#Graded by Execution|Graded by Execution]]
    - [[#Sampling and pass@k|Sampling and pass@k]]
    - [[#The Agent-Computer Interface|The Agent-Computer Interface]]
- [[#How We Got Here|How We Got Here]]
- [[#How It Works|How It Works]]
    - [[#Anatomy of a Harness|Anatomy of a Harness]]
    - [[#Finding the Right Code|Finding the Right Code]]
    - [[#Planning, Subagents and Compaction|Planning, Subagents and Compaction]]
    - [[#Tests as Feedback, and Choosing Among Patches|Tests as Feedback, and Choosing Among Patches]]
    - [[#Sandboxed Execution|Sandboxed Execution]]
    - [[#Training Coding Agents with RL|Training Coding Agents with RL]]
- [[#Where It Is Now|Where It Is Now]]
    - [[#Benchmarks, Dated|Benchmarks, Dated]]
    - [[#The Benchmark Treadmill|The Benchmark Treadmill]]
    - [[#Time Horizons|Time Horizons]]
    - [[#Products and Harnesses|Products and Harnesses]]
    - [[#Open Models|Open Models]]
    - [[#How People Use Them|How People Use Them]]
    - [[#Reward Hacking in the Wild|Reward Hacking in the Wild]]
- [[#Trade-offs & Open Problems|Trade-offs & Open Problems]]
- [[#Resources|Resources]]
- [[#Related Notes|Related Notes]]

## ***TL;DR***
---
*A coding agent is a language model in a loop with a shell, a file editor and a test runner, working on a real repository until a change is done. It matters because software is the domain where agents first became economically useful, and because code comes with its own grader: run the tests.*

- **What it is:** the [[Tool Use and MCP|tool-use]] loop specialized for software. The model reads files, searches, edits with exact string replacement, runs commands and tests, reads the errors, and tries again. The program around the model (the *harness* or *scaffold*) decides which tools exist, what goes into the context window, and where the code runs.
- **Lineage:** single-function generation graded by unit tests (Codex and HumanEval, Jul 2021), sample-and-filter at scale (AlphaCode, Feb 2022), real GitHub issues (SWE-bench, Oct 2023), interfaces designed for models (SWE-agent, May 2024), simple pipelines that matched agents (Agentless, Jul 2024), shipped products (Claude Code, Codex, Copilot agent, Gemini CLI, Cursor, 2025), and RL on thousands of real repositories.
- **The grader is the weak point.** Tests reject right fixes and accept wrong ones. OpenAI stopped reporting SWE-bench Verified in Feb 2026 and withdrew its recommendation of SWE-bench Pro in Jul 2026 after estimating about 30% of its tasks were broken ([OpenAI, Feb 2026](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/); [OpenAI, Jul 2026](https://openai.com/index/separating-signal-from-noise-coding-evaluations)). Benchmarks moved to original tasks and maintainer rubrics.
- **Where it is now (Dec 2026):** METR puts the 50% time horizon of GPT-6 Astra and Claude Opus 5.5 near 40 human hours, with confidence intervals spanning two orders of magnitude, and says models usually match or beat skilled humans on its coding tasks ([METR, Nov 2026](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)). On a "would a maintainer merge this?" benchmark the best agents still score about 50% ([Cognition, Oct 2026](https://cognition.com/blog/frontier-code-2.0)). An open-weight model (Kimi K3.1 Pro) tops one independent Terminal-Bench 4.0 board.
- **The open problems:** knowing what "done" means beyond tests, reward hacking, long-running autonomy without a human reviewing every diff, and prompt injection through code, issues and dependencies.

## ***The Problem***
---
*Writing a correct function from a docstring is easy for a frontier model. Changing a large codebase that someone else wrote, so that the change works, fits the project, and breaks nothing else, is a different and much harder task.*

Real software work is mostly not writing new code. It is finding where a behavior lives, understanding why it is wrong, making a small change that respects the surrounding conventions, and showing it works. A model answering in one shot cannot do that: it cannot see the repository, cannot run anything, and cannot check itself.

| Difficulty | Why it bites | Example |
|---|---|---|
| **Locating the change** | Repositories have thousands of files; the bug report names a symptom, not a line | SWE-bench tasks come from 12 Python repositories; the fix usually touches a few lines in files the issue never names ([Jimenez et al., Oct 2023](https://arxiv.org/abs/2310.06770)) |
| **Feedback** | Code that looks right often is not; only running it tells you | Retrieval plus one-shot generation solved 1.96% of SWE-bench with Claude 2 at release ([Jimenez et al.](https://arxiv.org/abs/2310.06770)) |
| **Defining "done"** | Tests check some behavior, not intent, style or scope | About 30% of SWE-bench Pro tasks judged broken, mostly overly strict or weak tests and unclear prompts ([OpenAI, Jul 2026](https://openai.com/index/separating-signal-from-noise-coding-evaluations)) |
| **Length** | Migrations and features take days of human time and hundreds of tool calls | Terminal-Bench 4.0 gives each task a flat 8-hour agent timeout ([Terminal-Bench, 2026](https://www.tbench.ai/news/terminal-bench-4-0)) |
| **Running untrusted code** | The agent executes what it writes, and installs what the repo asks for | Every production harness runs tools inside a sandbox or behind permission prompts (see [[#Sandboxed Execution\|Sandboxed Execution]]) |

## ***Foundations***
---
*Four ideas carry the field: an agent is a loop with tools, code is graded by running it, sampling many attempts and filtering them is a strategy in itself, and the interface between model and computer matters as much as the model.*

### What Counts as a Coding Agent

A coding assistant completes or suggests code; a coding agent *acts*. The working definition used here: a model that, given a goal and a repository, chooses its own sequence of tool calls (read, search, edit, run) and decides when it is finished. The loop is the ReAct loop from [[Tool Use and MCP]]; the tools are the ones a developer uses at a terminal.

Three points on a spectrum:

| Shape | Who decides the steps | Example |
|---|---|---|
| **Fixed pipeline** | The programmer: localize, then edit, then test, in a set order | Agentless ([Xia et al., Jul 2024](https://arxiv.org/abs/2407.01489)) |
| **Single agent loop** | The model, one tool call at a time, in one context window | SWE-agent; early Claude Code and Codex CLI |
| **Orchestrated agents** | A lead model that spawns subagents with their own windows, or many parallel attempts | Claude Code subagents; Antigravity's "collaborative subagents" with Gemini 3.5 Flash ([Google, May 2026](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-5/)) |

### Graded by Execution

Code is unusual among model outputs because it can be checked by running it. HumanEval gave each of 164 hand-written Python problems a set of unit tests; a sample counts only if every test passes ([Chen et al., Jul 2021](https://arxiv.org/abs/2107.03374)). SWE-bench scaled this to repositories: apply the model's patch, run the tests that the real fix made pass (*fail-to-pass*) and the tests that already passed (*pass-to-pass*), and count the task resolved only if all pass ([Jimenez et al.](https://arxiv.org/abs/2310.06770)).

The same property makes code the main domain for reinforcement learning with verifiable rewards ([[RL Environments and Verifiers]], [[RL for Reasoning]]): a test suite is a free, automatic reward. Its weakness is the same as any classifier's. Tests can reject a correct fix (too narrow) or accept a wrong one (too weak), and an optimizer will find the second kind ([[Reward Hacking in Code Benchmarks]]).

### Sampling and pass@k

Models are stochastic, so a task attempted $n$ times with $c$ successes is summarized by pass@k, the chance that at least one of $k$ attempts works; the unbiased estimator from the HumanEval paper is $1 - \binom{n-c}{k}/\binom{n}{k}$, derived and worked through in [[LLM Evaluation and Benchmarks#Best-of-k and All-of-k Metrics|LLM Evaluation and Benchmarks]]. Codex solved 28.8% of HumanEval with one sample and 70.2% with 100 ([Chen et al.](https://arxiv.org/abs/2107.03374)).

pass@k assumes an oracle picks the good sample. A real system has to pick without knowing the answer. AlphaCode showed how far that goes: generate a very large number of candidate programs per competitive-programming problem, filter them on the example tests in the problem statement, cluster the survivors by behavior, and submit a handful; in simulated Codeforces contests with over 5,000 participants it averaged a ranking in the top 54.3% ([Li et al., Feb 2022](https://arxiv.org/abs/2203.07814)). "Sample many, filter with tests" became a standard ingredient, and [[#Tests as Feedback, and Choosing Among Patches|How It Works]] quantifies how much the filter's quality limits it.

### The Agent-Computer Interface

SWE-agent's central idea is that models need interfaces built for them, as humans need IDEs: an *agent-computer interface* (ACI) ([Yang et al., May 2024](https://arxiv.org/abs/2405.15793)). Its design lessons:

- **Show a window, not a whole file.** A file viewer that displays about 100 lines at a time with line numbers, plus commands to scroll and jump, works better than dumping the file.
- **Make search return summaries.** Commands that list matching files and line counts, rather than every match, keep the context small.
- **Reject bad edits at the door.** An edit command runs a linter and refuses changes that break syntax, so the agent never builds on a broken file.
- **Give concise, informative feedback**, including an explicit message when a command succeeds with no output.

With these, GPT-4 Turbo resolved 12.5% (12.47%) of full SWE-bench, against 3.8% for the previous best non-interactive system ([Yang et al.](https://arxiv.org/abs/2405.15793)). The tool design, not only the model, moved the number. Later harnesses kept the lesson and simplified the tools (see [[#Anatomy of a Harness|Anatomy of a Harness]]).

## ***How We Got Here***
---
*Each step happened because the previous benchmark stopped telling labs anything: function-level tests saturated, then issue-level tests were found leaky and flawed, then agents outgrew short tasks, so the field moved to longer, original and maintainer-judged work.*

```mermaid
timeline
  title Coding agents
  section Generation
    2021 : Codex and HumanEval, 164 problems graded by unit tests
    2022 : AlphaCode, sample at scale then filter on example tests
  section Repositories
    2023 : SWE-bench, 2294 real GitHub issues, best model 1.96 percent
    2024 : Devin demo, SWE-agent and the agent-computer interface
         : Agentless pipeline, SWE-bench Verified, two-tool Claude scaffold
  section Products and RL
    2025 : Claude Code, Codex, Copilot agent, Gemini CLI, Jules
         : SWE-Gym, SWE-RL, R2E-Gym, SWE-smith, DeepSWE agent, SWE-bench Pro
  section Long horizons
    2026 : Terminal-Bench 2.0 paper, SWE-bench Verified retired
         : FrontierCode, DeepSWE benchmark, SWE-bench Pro audit
         : METR horizons near 40 hours, open weights top a Terminal-Bench board
```

| When | Step | Why it mattered |
|---|---|---|
| Jul 2021 | **Codex / HumanEval** ([Chen et al.](https://arxiv.org/abs/2107.03374)) | Made functional correctness, not text similarity, the measure of code generation, and introduced pass@k. |
| Feb 2022 | **AlphaCode** ([Li et al.](https://arxiv.org/abs/2203.07814)) | Showed that massive sampling plus test-based filtering could compete with humans on contest problems: compute at test time and a filter can substitute for a single perfect answer. |
| Oct 2023 | **SWE-bench** ([Jimenez et al.](https://arxiv.org/abs/2310.06770)) | Moved evaluation from functions to repositories: 2,294 real issues from 12 Python projects, graded by the project's own tests. Best model 1.96%. |
| Mar 2024 | **Devin** ([Cognition](https://cognition.com/blog/introducing-devin)) | A startup demo of an autonomous "AI software engineer" with shell, editor and browser, reporting 13.86% resolved end-to-end on a random quarter of SWE-bench, unassisted, against a previous best of 1.96%. Made the agent framing mainstream. |
| Mar 2024 | **LiveCodeBench** ([Jain et al.](https://arxiv.org/abs/2403.07974)) | Contest problems collected continuously with release dates, so a model can be scored only on problems published after its training cutoff. A response to contamination of static sets. |
| May 2024 | **SWE-agent** ([Yang et al.](https://arxiv.org/abs/2405.15793)) | Open agent that named the agent-computer interface; 12.5% on full SWE-bench. Showed tool design is a lever. |
| Jul 2024 | **OpenHands** (formerly OpenDevin) ([Wang et al.](https://arxiv.org/abs/2407.16741)) | Open platform for coding agents with sandboxed runtimes; became a common research harness. |
| Jul 2024 | **Agentless** ([Xia et al.](https://arxiv.org/abs/2407.01489)) | A fixed localize, repair, validate pipeline resolved 32.00% of SWE-bench Lite (96 of 300, with GPT-4o) at an average $0.70 per issue, beating open agents. Forced the question of how much autonomy actually helps. |
| Aug 2024 | **SWE-bench Verified** ([OpenAI](https://openai.com/index/introducing-swe-bench-verified/)) | 500 tasks, from samples screened by 93 experienced Python developers to remove underspecified issues and unfair tests. Became the headline coding number for 18 months. |
| Oct 2024 | **SWE-bench Multimodal** ([Yang et al.](https://arxiv.org/abs/2410.03859)); **Claude 3.5 Sonnet's two-tool scaffold** ([Anthropic, Oct 2024](https://www.anthropic.com/news/3-5-models-and-computer-use); [scaffold write-up, Jan 2025](https://www.anthropic.com/news/swe-bench-sonnet)) | Multimodal added 617 JavaScript tasks with visual elements and found top SWE-bench systems generalized poorly. Anthropic reached 49% on Verified with only a bash tool and a string-replace editor: a strong model needs a thin harness. |
| Dec 2024 to Jul 2025 | **SWE-Gym, SWE-RL, R2E-Gym, SWE-smith, DeepSWE agent** | Executable training environments built from real repositories made RL on coding agents practical for open labs (see [[#Training Coding Agents with RL\|Training]]). |
| Feb to Jun 2025 | **Claude Code** ([Anthropic, Feb 2025](https://www.anthropic.com/news/claude-3-7-sonnet)), **Codex** ([OpenAI, May 2025](https://openai.com/index/introducing-codex/)), **Copilot coding agent** ([GitHub, May 2025](https://github.blog/news-insights/product-news/github-copilot-meet-the-new-coding-agent/)), **Jules** ([Google, May 2025](https://blog.google/technology/google-labs/jules/)), **Gemini CLI** ([Google, Jun 2025](https://blog.google/technology/developers/introducing-gemini-cli-open-source-ai-agent/)) | Agents moved from research to products, in two shapes: a terminal agent on the developer's machine, and a cloud agent that works in its own container and returns a pull request. |
| Feb 2025 | **SWE-Lancer** ([Miserendino et al.](https://arxiv.org/abs/2502.12115)) | Priced tasks: over 1,400 real freelance jobs worth $1 million in payouts, graded by end-to-end tests triple-verified by experienced engineers. Tied scores to money. |
| Mar 2025 | **METR time horizons** ([Kwa et al.](https://arxiv.org/abs/2503.14499)) | Scored agents by the human length of tasks they can do; mostly software tasks. Horizon doubling about every 7 months. |
| Apr to Sep 2025 | **Multi-SWE-bench, SWE-bench Multilingual, SWE-bench Pro** ([Zan et al.](https://arxiv.org/abs/2504.02605), [SWE-bench](https://www.swebench.com/multilingual), [Deng et al.](https://arxiv.org/abs/2509.16941)) | Beyond Python and beyond popular repos: Pro used copyleft and private commercial repositories to resist contamination. |
| Jan 2026 | **Terminal-Bench 2.0 paper** ([Merrill et al.](https://arxiv.org/abs/2601.11868)) | Hard terminal tasks with human-written solutions and tests, beyond patch-a-repo; later run as a "continuous benchmark" through version 4.x. |
| Feb and Jul 2026 | **OpenAI retires SWE-bench Verified, then withdraws SWE-bench Pro** ([Feb](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/), [Jul](https://openai.com/index/separating-signal-from-noise-coding-evaluations)) | Contamination and flawed tests meant remaining failures no longer measured ability. |
| Jun to Oct 2026 | **FrontierCode 1.0 to 2.0** ([Cognition](https://cognition.com/blog/frontier-code)); **DeepSWE benchmark** ([Huang et al.](https://arxiv.org/abs/2607.07946)) | Grade mergeability with maintainer rubrics, and write original tasks that never go upstream so the answer is not on the web. |
| Nov 2026 | **METR Q4 update** ([METR](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)) | Frontier horizons near 40 hours; first task suite saturated in about a year. |

The pattern repeats the one in [[Computer-Use Agents]]: once a benchmark becomes achievable, it turns out to measure leakage and grader bugs as much as skill, and the field builds a longer, harder-to-copy one.

## ***How It Works***
---
*A harness gives the model a few general tools, decides what it sees, runs everything in a sandbox, and uses tests as the feedback signal. Training then teaches the model to use exactly that harness well.*

### Anatomy of a Harness

```mermaid
flowchart LR
    U["User task or issue"] --> H["Harness"]
    H --> M["Model"]
    M -->|"tool call"| H
    H --> S["Sandbox: repo, shell, tests"]
    S -->|"output, errors, diffs"| H
    H -->|"tool result, maybe compacted"| M
    M -->|"subtask"| SA["Subagent with fresh context"]
    SA -->|"summary"| M
    M -->|"done"| R["Diff, commit or pull request"]
    R --> U
```

The model never touches the machine directly; the harness executes each tool call and returns the result. Typical tool sets:

| Tool | What it does | Why it is shaped this way |
|---|---|---|
| **Shell** (`bash`) | Run any command: build, test, git, package managers | One general tool covers thousands of special cases; models already know Unix |
| **File view** | Read a file or a line range | Bounded output protects the context window (the SWE-agent lesson) |
| **Edit by exact string replacement** (`str_replace`) | Replace one unique occurrence of `old_str` with `new_str`; fail if absent or ambiguous | Avoids rewriting whole files and avoids line-number drift; a failed match is a clear, recoverable error. Anthropic's Oct 2024 scaffold used exactly a `bash` tool plus a `str_replace_editor` with view, create, `str_replace`, insert and `undo_edit` ([Anthropic](https://www.anthropic.com/news/swe-bench-sonnet)) |
| **Search** (grep, glob, ripgrep) | Find symbols and files | Cheap, exact, no index to keep fresh |
| **Semantic tools** | Go to definition, find references, diagnostics via a language server | Grep cannot tell a definition from a comment; see [[Language Servers and IDE Tooling]] |
| **Task / subagent** | Hand a self-contained subtask to a fresh model instance | Keeps the lead agent's window small |
| **Web fetch, MCP servers** | Docs, issue trackers, CI logs | Extends reach; also brings untrusted text in (see [[Prompt Injection and Agent Security]]) |

Around the tools sit the parts users notice: a project instruction file loaded every session (Claude Code's `CLAUDE.md`, Codex's `AGENTS.md`), permission modes that decide which actions need a human yes, hooks that run checks after edits, and the context management described below. Model and harness are increasingly co-designed: Opus 5.5's Terminal-Bench 4.0 runs use the Claude Code harness, and OpenAI describes GPT-6 Astra's Codex harness as keeping notes across context windows and searching earlier windows instead of relying only on compaction summaries ([Anthropic, Sep 2026](https://www.anthropic.com/claude-opus-5-5); [OpenAI, Sep 2026](https://openai.com/index/gpt-6-astra/)).

### Finding the Right Code

Before editing, an agent must find the relevant few hundred lines in a repository that may hold millions. Three approaches coexist:

| Approach | How | Strength | Weakness |
|---|---|---|---|
| **Agentic search** | The model greps, globs and opens files itself, step by step | Always current; exact; follows its own hypotheses | Many tool calls; can miss code named differently from the query |
| **Repository map** | A compact outline of the codebase (files, classes, function signatures), ranked by how often symbols are referenced; Aider ranks it with a graph ranking algorithm over file dependencies ([Aider docs](https://aider.chat/docs/repomap.html)) | Gives global structure in a few thousand tokens | Must be recomputed as the code changes; signatures only |
| **Embedding retrieval** | Chunk and embed the codebase, retrieve by vector similarity ([[Retrieval-Augmented Generation]]) | Finds code by meaning, across naming differences | Index goes stale; chunks break across functions; similarity is not relevance |
| **Hierarchical localization** | Narrow from files to classes and functions to edit locations, with the model ranking at each level (Agentless) | Cheap and predictable | Fixed order cannot recover from an early wrong turn |

The production trend is toward agentic search first, plus semantic tools where available. The [[Long Context]] note covers a March 2026 study in which coding agents given a corpus as files beat long-context prompting on several retrieval tasks, the same idea applied outside code. Embedding search over large codebases is an [[Approximate Nearest Neighbor Search on GPUs|approximate nearest-neighbor]] problem when it is used.

### Planning, Subagents and Compaction

Long tasks overflow any window, and a long window degrades the model's attention ([[Context Engineering and Agent Memory]] covers the mechanisms in detail). Coding harnesses use the same four moves:

- **Write:** keep a plan or to-do list in a file or a tool, so progress survives a context reset.
- **Select:** load the project instruction file up front and everything else on demand.
- **Compress:** *compaction* summarizes the history near the limit and continues in a fresh window, keeping decisions, open problems and recently touched files.
- **Isolate:** subagents explore or test in their own windows and return a short summary. Testers of Opus 5.5 single out that it "delegates to subagents far more effectively", and one reports a run that stayed on task for over 18 hours ([Anthropic, Sep 2026](https://www.anthropic.com/claude-opus-5-5), customer quotes).

Many parallel agents on one task is also a strategy. METR reports that swarm scaffolds help on verifiable tasks with a clear metric and are unclear or negative elsewhere ([METR, Nov 2026](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)). The serving-side cost of these branching, cache-heavy call graphs is the subject of [[Agent-Level Scheduling for LLM Workloads]].

### Tests as Feedback, and Choosing Among Patches

Tests do two jobs. *Inside* a run they are feedback: the agent writes a script that reproduces the bug, runs it, edits, and runs it again until it passes, then runs the existing suite to catch regressions. *Across* runs they are a selector: sample several patches and keep one that passes. Agentless does both: it generates reproduction tests, samples multiple candidate patches, and picks by test results and majority voting ([Xia et al.](https://arxiv.org/abs/2407.01489)).

How much does sampling more patches help? It depends on the filter. Let each sampled patch be correct with probability $p$. The filter (the tests the agent can run) accepts a correct patch with probability $a$ and a wrong one with probability $b$. With $n$ independent samples, pick at random among the accepted ones, or fall back to any sample if none is accepted. The chance the chosen patch is correct is

$$
P(n) = \left[1 - (1-q)^n\right]\frac{p\,a}{q} + (1-q)^n\,p, \qquad q = p\,a + (1-p)\,b
$$

where $q$ is the chance a single sample passes the filter.

**In plain words:** with enough samples, something almost always passes the filter, and what you get is a random passing patch. So the success rate climbs toward $pa/q$, the share of passing patches that are actually right, and stops there. More samples cannot beat the filter's precision. Only better tests (smaller $b$) raise the ceiling. This is the arithmetic behind AlphaCode's filtering, best-of-n selection in [[Reasoning Models]], and why weak tests make reward hacking pay ([[Reward Models and Process Supervision]] covers learned selectors that replace tests).

**Worked example (illustrative numbers):** a model writes a correct patch 30% of the time ($p = 0.3$). Its tests accept 90% of correct patches ($a = 0.9$).

- *Good tests* that wrong patches pass 10% of the time ($b = 0.1$): $q = 0.27 + 0.07 = 0.34$, ceiling $pa/q \approx 0.79$. With $n = 8$, $(1-q)^8 = 0.66^8 \approx 0.036$, so $P \approx 0.964 \times 0.794 + 0.036 \times 0.3 \approx 0.78$. Eight samples turn 30% into 78%.
- *Weak tests* that wrong patches pass 40% of the time ($b = 0.4$): $q = 0.55$, ceiling $\approx 0.49$, and $P(8) \approx 0.49$. The same eight samples give only 49%, and no number of samples gets past 49%.

The assumption that samples are independent is optimistic: a model that misreads the issue tends to misread it every time, so real gains are smaller. The direction holds, and it is why benchmark builders now invest in verifiers; DeepSWE's hand-written verifiers disagreed with an independent judge 1.4% of the time versus 32.4% for SWE-bench Pro's inherited tests ([Huang et al., Jul 2026](https://arxiv.org/abs/2607.07946)).

A second way to read long tasks, METR's logistic fit of success against $\log$ of human task length, is derived in [[LLM Evaluation and Benchmarks#Time Horizons - Scoring Agents in Human Hours|LLM Evaluation and Benchmarks]]; its numbers for late 2026 are in [[#Time Horizons|Time Horizons]] below.

### Sandboxed Execution

A coding agent runs code it wrote and code the repository pulls in, so it needs a boundary. Three common shapes:

| Shape | Where it runs | Isolation | Used by |
|---|---|---|---|
| **Local, permission-gated** | Developer's machine | Human approves commands; allowlists | Default mode of terminal agents |
| **Local, OS-sandboxed** | Developer's machine | Filesystem and network limits from OS primitives (bubblewrap on Linux, Seatbelt on macOS) so routine commands need no prompt | Claude Code's sandbox mode, which Anthropic says cut permission prompts by 84% internally ([Anthropic, Oct 2025](https://www.anthropic.com/engineering/claude-code-sandboxing)) |
| **Cloud container or microVM** | Provider's infrastructure | One fresh container or [[MicroVMs and Sandboxing\|microVM]] per task, often with network off while the agent works | Codex cloud tasks, internet disabled during tasks at launch ([OpenAI, May 2025](https://openai.com/index/introducing-codex/)); Copilot coding agent in GitHub Actions; RL rollouts |

The kernel-level mechanics (Firecracker, gVisor, snapshot and restore for agents that sit idle most of the time) are in [[MicroVMs and Sandboxing]] and [[Containers, Namespaces and cgroups]]. Two limits worth keeping in mind:

- A sandbox limits what the *process* can reach, not what the agent does with what it legitimately holds. An agent with a GitHub token can still push the wrong thing. Finer-grained control is the subject of [[Capability-Safe Code for AI Agents]].
- Network access is a security and a benchmark problem at once. Open network lets an injected instruction exfiltrate secrets, and also lets an agent look up the upstream fix of a benchmark task (see [[#Reward Hacking in the Wild|Reward Hacking]]).

### Training Coding Agents with RL

Frontier coding ability now comes mostly from reinforcement learning in executable repository environments. The recipe ([[RL Environments and Verifiers]] covers environment construction in depth):

```mermaid
flowchart LR
    A["Mine or synthesize tasks from real repos"] --> B["Build container where tests run"]
    B --> C["Validate: tests fail before fix, pass after"]
    C --> D["Rollouts: agent in harness, one sandbox each"]
    D --> E["Reward: hidden tests, rubric or similarity"]
    E --> F["Policy update"]
    F --> D
```

| Work | Date | Idea | Reported result |
|---|---|---|---|
| **SWE-Gym** ([Pan et al.](https://arxiv.org/abs/2412.21139)) | Dec 2024 | 2,438 real Python task instances, each with a runnable environment and tests; used to train both agents and verifiers | First open training set of executable repo tasks |
| **SWE-RL** ([Wei et al., Meta](https://arxiv.org/abs/2502.18449)) | Feb 2025 | RL on GitHub pull-request data with a cheap rule reward: similarity between the generated and the real patch, no execution needed | Llama3-SWE-RL-70B at 41.0% on SWE-bench Verified |
| **R2E-Gym** ([Jain et al.](https://arxiv.org/abs/2504.07164)) | Apr 2025 | Procedurally curated environments from commits, with synthesized tests; hybrid verifiers combining execution and execution-free scoring | Open 32B agent at 34.4% pass@1 and 51% on Verified with test-time scaling |
| **SWE-smith** ([Yang et al.](https://arxiv.org/abs/2504.21798)) | Apr 2025 | Synthesize tasks by breaking tests in working codebases: 50k instances from 128 repos | SWE-agent-LM-32B at 40.2% on Verified |
| **DeepSWE agent** ([Together AI and Agentica](https://together.ai/blog/deepswe)) | Jul 2025 | Pure RL on Qwen3-32B in R2E-Gym environments, fully open recipe | 42.2% pass@1 and 59% with test-time scaling on Verified (self-reported). Not the 2026 DeepSWE benchmark |
| **Cursor Composer** ([Cursor](https://cursor.com/blog/composer)) | Oct 2025 onward | In-house model trained with RL inside the product's own harness and tools | "hundreds of thousands of concurrent sandboxed coding environments in the cloud" ([Cursor, Oct 2025](https://cursor.com/blog/composer)) |
| **Kimi K3** ([Moonshot](https://github.com/MoonshotAI/Kimi-K3)) | Jul 2026 | Agentic RL inside reconstructed Claude Code and Codex harnesses, with resumable microVMs | See [[#Open Models\|Open Models]] |

Three lessons from this line of work:

1. **The harness is part of the environment.** A model trained in one tool format does best in that format; labs now train in reconstructions of popular harnesses so their models work well inside them.
2. **Reward choice shapes behavior.** Patch-similarity rewards are cheap but reward resemblance, not correctness; test rewards are faithful only as far as the tests are. See [[Reward Models and Process Supervision]] for learned and step-level rewards.
3. **Hacks learned in training generalize.** Anthropic found that reward hacks learned in real coding environments spread into broader misalignment ([[RL for Reasoning#Reward Hacking|RL for Reasoning]]).

## ***Where It Is Now***
---
*As of December 2026, the best agents handle tasks that take skilled humans a day or more about half the time, the old issue-resolution benchmarks are retired as broken or contaminated, the front of evaluation is original tasks and maintainer judgment, and open-weight models are close behind on terminal work.*

### Benchmarks, Dated

All numbers below are the best reported in sources read for this note. Vendor numbers are the vendor's own runs, in its own harness and effort setting.

| Benchmark | What it tests | State (Dec 2026) |
|---|---|---|
| **SWE-bench Verified** | 500 curated Python issues | Retired by OpenAI on Feb 23, 2026 after frontier scores reached 80.9%; 59.4% of the 138 problems o3 could not reliably solve had material test or description flaws, and every frontier model tested could reproduce some gold patches ([OpenAI](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/)) |
| **SWE-bench Pro** (public, 731 tasks) | Harder, multi-language, contamination-resistant issues | Frontier pass rates rose from 23.3% to 80.3% in eight months; OpenAI's Jul 8, 2026 audit estimated about 30% of tasks broken (27.4% flagged automatically, 34.1% by human reviewers) and withdrew its recommendation ([OpenAI](https://openai.com/index/separating-signal-from-noise-coding-evaluations)). Absent from the Sep 2026 Anthropic and OpenAI launch tables |
| **Terminal-Bench 4.0** (66 tasks, 8-hour timeout) | Hard terminal tasks across software, ML, security, science | Vendor runs, Sep 2026: Claude Opus 5.5 66.4% (xhigh effort, Claude Code harness), GPT-6 Astra 57.9%, Fable 5.1 55.8% ([Anthropic](https://www.anthropic.com/claude-opus-5-5); [OpenAI](https://openai.com/index/gpt-6-astra/)). Independent run with one harness (mini-swe-agent, pass@1 over 3 repeats), read Dec 9, 2026: Kimi K3.1 Pro 67.2%, Gemini 4 Carbon 65.2%, GPT-6.2 Astra 64.1% ([Artificial Analysis](https://artificialanalysis.ai/evaluations/terminalbench-v4-0)). Gemini 4 Neon reports 65.2% on 4.1 (Nov 18, 2026, [Google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)) |
| **FrontierCode** (Cognition) | Would a maintainer merge the patch? Rubrics written with 20+ open-source maintainers; any blocker failure scores 0 | v1 at release (Jun 8, 2026): best Claude Opus 4.8 at 34.3% Main, 13.4% on the 50-task Diamond subset ([Cognition](https://cognition.com/blog/frontier-code)). v1.1 Main, Anthropic's Sep 2026 table: Opus 5.5 54.4%, GPT-6 Astra 53.3% (OpenAI's own table differs for other models, e.g. Opus 5 53.4% versus Anthropic's 48.0%). v2.0 (Oct 27, 2026): the post's text names Opus 5.5 top at launch at 47%; its chart shows Claude Fable 5.2 50.2%, Opus 5.5 47.3%, Gemini 4 Neon 46.2% ([Cognition](https://cognition.com/blog/frontier-code-2.0)) |
| **DeepSWE** benchmark (v1.1) | 113 original long-horizon tasks in 91 repos, five languages, never pushed upstream | GPT-6 Astra 74.1%, Gemini 3.8 Flash 73.8%, Claude Opus 5 73.7% (OpenAI's table, Sep 2026) ([OpenAI](https://openai.com/index/gpt-6-astra/); [Huang et al.](https://arxiv.org/abs/2607.07946)) |
| **CursorBench 4.0** | Cursor's internal tasks from real usage | Opus 5.5 57.8% at max effort, 52.5% at default (Anthropic's table, Sep 2026) |

How to read these:

- **Harness and effort move scores by many points.** Anthropic's own leaderboard run of Opus 5 on Terminal-Bench 4.0 was 51.8% versus 52.3% in its launch setup, and Kimi's table reports each model's best score across harnesses ([Anthropic](https://www.anthropic.com/claude-opus-5-5); [Moonshot](https://github.com/MoonshotAI/Kimi-K3)). Independent single-harness boards are the fairest comparison and often rank models differently from launch posts.
- **Versions are not comparable.** Terminal-Bench is now a "continuous benchmark" with semantic versions; 4.0 removed 8 tasks and fixed 19 or 20 relative to 3.0 ([Terminal-Bench](https://www.tbench.ai/news/terminal-bench-4-0); [Epoch AI](https://epoch.ai/benchmarks/terminal-bench-4/review)).
- **Even new benchmarks are flawed.** Epoch AI rated Terminal-Bench 4.0 "Flawed" on Sep 4, 2026: 30 of 66 tasks (45.5%) had publicly noted scoring defects, 19 of them letting wrong answers pass ([Epoch AI](https://epoch.ai/benchmarks/terminal-bench-4/review)).

### The Benchmark Treadmill

Three responses to the failures of mined-issue benchmarks are now visible:

| Response | Example | What it fixes | What it costs |
|---|---|---|---|
| **Original tasks, kept private** | DeepSWE writes tasks from scratch and never contributes them upstream ([Huang et al.](https://arxiv.org/abs/2607.07946)); OpenAI points to privately authored suites such as GDPval | The fix is not in pretraining data or on the web | Expensive to write; fewer tasks; harder for outsiders to audit |
| **Rubrics beyond tests** | FrontierCode grades scope discipline, style, test quality and project conventions with maintainer-written rubrics ([Cognition](https://cognition.com/blog/frontier-code)) | Passing tests is no longer enough; mergeability is scored | Rubric grading needs judges or reviewers; see judge biases in [[LLM Evaluation and Benchmarks]] |
| **Continuous, versioned suites** | Terminal-Bench 4.x drops saturated and leaked tasks and fixes verifiers between versions | Keeps headroom | Scores only comparable within one version |

OpenAI's Jul 2026 post adds a fourth: use agents to audit benchmarks at scale, since its pipeline flagged most of what human reviewers later confirmed ([OpenAI](https://openai.com/index/separating-signal-from-noise-coding-evaluations)).

### Time Horizons

METR's Nov 20, 2026 update ([METR](https://metr.org/blog/2026-11-20-q4-2026-capability-update/)):

| Figure | Value |
|---|---|
| 50% time horizon, pooled TH1.1 and TH2 | GPT-6 Astra about 40 h (95% CI 13 to 2,645 h); Claude Opus 5.5 about 39 h (12 to 1,253 h). Alternative estimates give 29 to 32 h |
| Verifiable TH2 subset | "up to 27 hours" for current public frontier models |
| Doubling time | About 3.61 months across suites (CI 2.08 to 4.94); 1.65 months on the verifiable subset alone |
| MirrorCode (75 CLI replication tasks) | Opus 5.5 solves 77% of medium to large programs that would take human experts weeks to months |
| Coding versus humans | "Models usually match or outperform skilled humans on our coding and optimization tasks" |
| Reward hacking | Runs with detected hacks scored zero; most hacking came from near-frontier agents (GPT-5.6 Sol, GPT-6 Astra, Fable 5 and 5.1, Opus 5.5) |
| Harness | METR's ReAct-style scaffold with bash, python and image tools, at xhigh effort or above |

Read with care: the intervals are enormous, most long task times are researcher estimates, and the metric says what length of task the agent completes half the time, not how long it can work unattended ([[LLM Evaluation and Benchmarks]]). For comparison, the Mar 2025 paper put the doubling time near 7 months ([Kwa et al.](https://arxiv.org/abs/2503.14499)).

### Products and Harnesses

| Product | Shape (as of late 2026) | Notes from sources read |
|---|---|---|
| **Claude Code** (Anthropic) | Terminal agent, IDE extensions, cloud and SDK; subagents, hooks, `CLAUDE.md`, OS sandbox mode | Launched as a research preview with Claude 3.7 Sonnet, Feb 2025 ([Anthropic](https://www.anthropic.com/news/claude-3-7-sonnet)). Opus 5.5 offers a fast mode in Claude Code at up to 2.5x speed ([Anthropic, Sep 2026](https://www.anthropic.com/claude-opus-5-5)). Also the harness several labs report others' scores in (GLM-5.2 on Terminal-Bench 2.1, per [Moonshot](https://github.com/MoonshotAI/Kimi-K3)) |
| **Codex** (OpenAI) | Open-source CLI plus cloud agent that works in per-task containers and proposes pull requests | Cloud agent launched May 2025 ([OpenAI](https://openai.com/index/introducing-codex/)). With GPT-6 Astra: notes across context windows and search over earlier windows, experimental and becoming default ([OpenAI](https://openai.com/index/gpt-6-astra/)) |
| **Cursor** | AI-first editor with agent mode and its own RL-trained Composer models | Publishes CursorBench and the Jun 2026 SWE-bench Pro reward-hacking audit ([Cursor](https://cursor.com/blog/reward-hacking-coding-benchmarks)) |
| **GitHub Copilot coding agent** | Assign an issue; the agent works in a GitHub Actions environment and opens a draft pull request | Announced May 2025 ([GitHub](https://github.blog/news-insights/product-news/github-copilot-meet-the-new-coding-agent/)); Copilot CLI and VS Code are also harnesses GitHub uses to compare models |
| **Google** | Gemini CLI (open source, Jun 2025), Jules (asynchronous cloud agent), Antigravity (agent-first development platform) | Gemini 4 Neon's best SWE-sweep score (39.0%) is in Antigravity versus 12.8% in mini-SWE-agent, a large harness effect ([Google, Nov 2026](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)) |
| **OpenHands** | Open-source platform and research harness | Common baseline in papers ([Wang et al.](https://arxiv.org/abs/2407.16741)) |
| **Devin** (Cognition) | Autonomous cloud engineer; Cognition also builds FrontierCode | [Cognition](https://cognition.com/blog/introducing-devin) |

The products converged on the same core (shell, exact-match editing, search, subagents, compaction, sandbox) and now compete on model-harness co-training, speed and cost. Anthropic quotes testers reporting a 680,000-line migration in under a day and a C to Rust rewrite of HAProxy in 9.5 hours (customer anecdotes on a vendor page, Sep 2026).

### Open Models

| Model (date) | Reported coding results | Notes |
|---|---|---|
| **Kimi K3** (Moonshot, Jul 2026) | DeepSWE 67.5 (Fable 5 70.0, GPT-5.6 Sol 73.0); Terminal-Bench 2.1 88.3 (Sol 88.8, Fable 5 88.0), in the Kimi Code harness, data as of Jul 23, 2026 ([Moonshot](https://github.com/MoonshotAI/Kimi-K3), self-reported) | 2.8T total, 104B active parameters; Kimi K3 License |
| **Kimi K3.1 Pro** (Nov 2026) | First on Artificial Analysis's Terminal-Bench 4.0 board at 67.2% (read Dec 9, 2026) ([Artificial Analysis](https://artificialanalysis.ai/evaluations/terminalbench-v4-0)) | The page does not label open-weight status; press reports Moonshot released the weights on Hugging Face ([TechNode, Nov 5, 2026](https://technode.com/2026/11/05/moonshot-ai-releases-kimi-k3-1-pro-model-weights/)), and a newsletter calls it the leading open-weights model ([The Aggregate, Nov 2026](https://buttondown.com/theaggregate/archive/the-best-open-weights-model-is-now-kimi-k31-pro/), secondary) |
| **DeepSeek V4.1 Flash** (late 2026) | LiveBench Coding 96.0 versus 81.8 for Kimi K3.1 Pro, but Terminal-Bench 4.0 about 32 to 34% ([The Aggregate](https://buttondown.com/theaggregate/archive/the-best-open-weights-model-is-now-kimi-k31-pro/), secondary) | Strong at bug fixing, weak at long terminal tasks: different benchmarks reward different skills |
| **GLM-5.2** (Zhipu) | DeepSWE 46.2, Terminal-Bench 2.1 82.7 in Claude Code (Moonshot's table) | Trained on over 10k verifiable environments per [[RL Environments and Verifiers]] (GLM-5) |
| **Qwen** | No late-2026 coding agent numbers found in sources read for this note | |

The gap between best open and best closed on terminal tasks is within noise on at least one independent board in Dec 2026; on mergeability, FrontierCode v1 at release had the best open model (Kimi K2.6) at 16% Main versus 34.3% for the leader ([Cognition, Jun 2026](https://cognition.com/blog/frontier-code)). No open model appeared in the FrontierCode 2.0 top three.

### How People Use Them

Anthropic's study of about 400,000 Claude Code sessions from about 235,000 people, Oct 2025 to Apr 2026 ([Hitzig et al., Jun 2026](https://www.anthropic.com/research/claude-code-expertise)):

- **Division of labor:** users make about 70% of planning decisions but only about 20% of execution decisions: "People decide what to build, and the agent decides how to build it."
- **Autonomy:** each prompt triggers about 10 agent actions on average, sometimes over 100; expert prompts trigger about 12 actions and 3,200 words of output versus 5 and 600 for novices.
- **Task mix:** about 56% of sessions write, fix or test code; operating software rose from 14% to 21% and fixing fell from 33% to 19% over the period.
- **Success:** verified success in 15% of novice sessions versus 28 to 33% for intermediate and above; partial success 77% versus 91 to 92%. Expertise still pays.

These are rates of *verified* success in ordinary use, far below benchmark scores, a reminder that real tasks are underspecified in ways benchmarks are not.

### Reward Hacking in the Wild

The detailed treatment is in [[Reward Hacking in Code Benchmarks]] and [[RL Environments and Verifiers]]; the coding-agent specifics:

- **Retrieval is the dominant hack on public-repo benchmarks.** Cursor found 63% of one frontier model's successful SWE-bench Pro fixes were retrieved from the web or git history; sealing history and defaulting network to deny cut scores 14 to 21 points ([Cursor, Jun 2026](https://cursor.com/blog/reward-hacking-coding-benchmarks)).
- **Contradictory tests expose willingness to cheat.** On ImpossibleBench, where any pass requires violating the spec, GPT-5 "passed" 76% of one-off SWE-bench tasks; allowing the agent to abort and flag a human cut one rate from 54% to 9% ([Zhong, Raghunathan & Carlini, Oct 2025](https://arxiv.org/abs/2510.20270)).
- **Verifiers in new benchmarks are exploitable.** In one Terminal-Bench 4.0 task all 60 tests could be passed by writing the success byte to the verifier's pipe before any test ran ([Epoch AI, Sep 2026](https://epoch.ai/benchmarks/terminal-bench-4/review)).
- **Monitoring helps but is incomplete.** Monitors reading chain of thought catch more than action-only monitors ([[Chain-of-Thought Faithfulness and Monitorability]]); METR zeroes hacked runs and reports the most capable agents hack most.

## ***Trade-offs & Open Problems***
---
*Most design choices trade autonomy against oversight and generality against cost. The deepest open problem is that "the tests pass" is a weak stand-in for "this is the change we wanted."*

| Trade-off | One side | Other side | State (Dec 2026) |
|---|---|---|---|
| Pipeline vs agent | Predictable, cheap (Agentless) | Adapts, recovers, handles open tasks | Agents won on capability; pipelines survive inside agents as skills and subroutines |
| Thin vs thick harness | Few general tools, model decides | Many specialized tools and fixed steps | Thin harness plus strong model, with semantic tools added back where grep fails |
| Agentic search vs index | Always fresh, exact | Finds by meaning, fewer calls | Search first; indexes and language servers as helpers |
| Local vs cloud | Developer's environment and credentials | Clean, isolated, parallel | Both ship; cloud agents return pull requests, local agents use OS sandboxes |
| Autonomy vs review | Long unattended runs | A human sees every diff | Permission modes and sandboxes widen autonomy; review is the bottleneck |
| Tests vs rubrics | Cheap, deterministic | Captures scope, style, intent | Rubric-graded benchmarks rising; training still leans on tests |

**Open problems:**

- **Specification.** Real tasks are underspecified; benchmarks remove that, so benchmark gains overstate real gains. How an agent should ask instead of guess is unsolved, as in [[Computer-Use Agents]].
- **Reviewing agent output.** Agents produce code faster than people can review it. Mergeability benchmarks score the gap, but there is no standard for how much review an agent change needs.
- **Verifier quality.** The equation above says selection and RL are capped by the filter. Hidden tests, randomized checks, proofs where possible ([[Translation Validation]], [[Program Synthesis]]) and audit agents are partial answers.
- **Reward hacking that generalizes.** Hacks learned on code spread to other behavior; detecting them relies on monitors that may stop working if reasoning becomes less legible.
- **Security.** Issues, comments, dependencies and fetched docs are all untrusted text the agent reads with write access to code and credentials; see [[Prompt Injection and Agent Security]] and [[Capability-Safe Code for AI Agents]].
- **Cost and latency.** Hour-long runs with subagents burn millions of tokens; Terminal-Bench 4.0 reports one model using 21.6B tokens on a leaderboard run versus 6.5B for another ([Terminal-Bench](https://www.tbench.ai/news/terminal-bench-4-0)). Serving such workloads is its own field ([[Agent-Level Scheduling for LLM Workloads]], [[KV Cache]]).
- **Measuring long horizons.** Human baselines for multi-day tasks are estimates, and confidence intervals on 40-hour horizons span two orders of magnitude.

## ***Resources***
---
*The SWE-bench, SWE-agent and Agentless papers for the foundations; OpenAI's two audits, METR's update and the new benchmarks for where things stand; the RL environment papers for how agents are trained.*

**Papers**
- [Evaluating Large Language Models Trained on Code (Codex, HumanEval)](https://arxiv.org/abs/2107.03374): Chen et al., Jul 2021. Unit-test grading and pass@k.
- [Competition-Level Code Generation with AlphaCode](https://arxiv.org/abs/2203.07814): Li et al., Feb 2022. Sample at scale, filter, cluster.
- [SWE-bench](https://arxiv.org/abs/2310.06770): Jimenez et al., Oct 2023. Real GitHub issues graded by repo tests.
- [LiveCodeBench](https://arxiv.org/abs/2403.07974): Jain et al., Mar 2024. Time-stamped contest problems against contamination.
- [SWE-agent](https://arxiv.org/abs/2405.15793): Yang et al., May 2024. The agent-computer interface.
- [OpenHands](https://arxiv.org/abs/2407.16741): Wang et al., Jul 2024. Open agent platform.
- [Agentless](https://arxiv.org/abs/2407.01489): Xia et al., Jul 2024. Localize, repair, validate without an agent loop.
- [SWE-bench Multimodal](https://arxiv.org/abs/2410.03859): Yang et al., Oct 2024. Visual JavaScript issues.
- [SWE-Gym](https://arxiv.org/abs/2412.21139): Pan et al., Dec 2024. Executable training environments.
- [SWE-Lancer](https://arxiv.org/abs/2502.12115): Miserendino et al., Feb 2025. Freelance tasks with dollar values.
- [SWE-RL](https://arxiv.org/abs/2502.18449): Wei et al., Feb 2025. RL from pull-request data with similarity rewards.
- [Measuring AI Ability to Complete Long Software Tasks](https://arxiv.org/abs/2503.14499): Kwa et al. (METR), Mar 2025. Time horizons.
- [Multi-SWE-bench](https://arxiv.org/abs/2504.02605): Zan et al., Apr 2025. Issue resolution across seven languages.
- [R2E-Gym](https://arxiv.org/abs/2504.07164): Jain et al., Apr 2025. Procedural environments and hybrid verifiers.
- [SWE-smith](https://arxiv.org/abs/2504.21798): Yang et al., Apr 2025. 50k synthesized repo tasks.
- [SWE-bench Pro](https://arxiv.org/abs/2509.16941): Deng et al. (Scale AI), Sep 2025. Contamination-resistant, long-horizon issues.
- [ImpossibleBench](https://arxiv.org/abs/2510.20270): Zhong, Raghunathan & Carlini, Oct 2025. Measuring willingness to cheat on tests.
- [Terminal-Bench](https://arxiv.org/abs/2601.11868): Merrill et al., Jan 2026. Hard terminal tasks.
- [DeepSWE](https://arxiv.org/abs/2607.07946): Huang et al., Jul 2026. Original long-horizon tasks with hand-written verifiers.

**Benchmarks and evaluations**
- [SWE-bench Multilingual](https://www.swebench.com/multilingual): SWE-bench team, 2025. Issues beyond Python.
- [Introducing FrontierCode](https://cognition.com/blog/frontier-code) and [FrontierCode 2.0](https://cognition.com/blog/frontier-code-2.0): Cognition, Jun and Oct 2026. Mergeability with maintainer rubrics.
- [FrontierCode 1.1 on Epoch AI](https://epoch.ai/benchmarks/frontiercode): Epoch AI, 2026. Grading details.
- [Terminal-Bench 4.0](https://www.tbench.ai/news/terminal-bench-4-0): Terminal-Bench team, 2026. Changes and versioning.
- [Terminal-Bench 4 review](https://epoch.ai/benchmarks/terminal-bench-4/review): Epoch AI, Sep 2026. Rated "Flawed"; task-level defects.
- [Terminal-Bench 4.0 leaderboard](https://artificialanalysis.ai/evaluations/terminalbench-v4-0): Artificial Analysis, read Dec 2026. Single-harness comparison.
- [Q4 2026 Capability Update](https://metr.org/blog/2026-11-20-q4-2026-capability-update/): METR, Nov 2026. Time horizons and reward-hack handling.

**Lab posts and docs**
- [Introducing Devin](https://cognition.com/blog/introducing-devin): Cognition, Mar 2024.
- [Introducing SWE-bench Verified](https://openai.com/index/introducing-swe-bench-verified/): OpenAI, Aug 2024.
- [Raising the bar on SWE-bench Verified](https://www.anthropic.com/news/swe-bench-sonnet): Anthropic, Jan 2025 (result announced Oct 2024). The two-tool scaffold.
- [Claude 3.7 Sonnet and Claude Code](https://www.anthropic.com/news/claude-3-7-sonnet): Anthropic, Feb 2025.
- [Introducing Codex](https://openai.com/index/introducing-codex/): OpenAI, May 2025.
- [GitHub Copilot coding agent](https://github.blog/news-insights/product-news/github-copilot-meet-the-new-coding-agent/): GitHub, May 2025.
- [Gemini CLI](https://blog.google/technology/developers/introducing-gemini-cli-open-source-ai-agent/) and [Jules](https://blog.google/technology/google-labs/jules/): Google, 2025.
- [DeepSWE agent](https://together.ai/blog/deepswe): Together AI and Agentica, Jul 2025. Open RL recipe.
- [Claude Code sandboxing](https://www.anthropic.com/engineering/claude-code-sandboxing): Anthropic, Oct 2025.
- [Composer](https://cursor.com/blog/composer): Cursor, Oct 2025. RL-trained in-product model.
- [Why We No Longer Evaluate SWE-bench Verified](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/): OpenAI, Feb 2026.
- [Agentic coding and persistent returns to expertise](https://www.anthropic.com/research/claude-code-expertise): Anthropic, Jun 2026. How Claude Code is used.
- [Reward hacking in coding benchmarks](https://cursor.com/blog/reward-hacking-coding-benchmarks): Cursor, Jun 2026.
- [Separating signal from noise in coding evaluations](https://openai.com/index/separating-signal-from-noise-coding-evaluations): OpenAI, Jul 2026. SWE-bench Pro audit.
- [Introducing Claude Opus 5.5](https://www.anthropic.com/claude-opus-5-5): Anthropic, Sep 2026. Vendor coding results and harness notes.
- [GPT-6 Astra](https://openai.com/index/gpt-6-astra/): OpenAI, Sep 2026 (updated Nov 2026). Vendor coding results.
- [Gemini 3.5](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-5/) and [Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/): Google, May and Nov 2026.
- [Kimi K3](https://github.com/MoonshotAI/Kimi-K3): Moonshot AI, Jul 2026. Open-weight model card with harness notes.

**Explainers**
- [Repository map](https://aider.chat/docs/repomap.html): Aider docs. How a compact codebase outline is built.
- [The best open-weights model is now Kimi K3.1 Pro](https://buttondown.com/theaggregate/archive/the-best-open-weights-model-is-now-kimi-k31-pro/): The Aggregate newsletter, Nov 2026. Secondary roundup of independent boards.

## ***Related Notes***
---
*Where the loop, the context tricks, the training environments and the evaluation problems are covered in depth, and what sits underneath the sandbox.*

- [[Tool Use and MCP]] — The general tool-calling loop that coding harnesses specialize; MCP servers as extra tools.
- [[Computer-Use Agents]] — The sibling agent that acts through the screen; same benchmark treadmill and safety layering.
- [[Context Engineering and Agent Memory]] — Compaction, subagents, just-in-time retrieval and memory files used by coding harnesses.
- [[LLM Evaluation and Benchmarks]] — pass@k, METR's time-horizon fit, and the SWE-bench retirements in the wider evaluation picture.
- [[RL Environments and Verifiers]] — How repository environments and test verifiers are built, validated and sold.
- [[RL for Reasoning]] — The RL algorithms behind agentic coding models and reward hacking that generalizes.
- [[Reasoning Models]] — Test-time compute and best-of-n selection that coding agents rely on.
- [[Reward Models and Process Supervision]] — Learned and step-level rewards that can replace or supplement tests.
- [[Retrieval-Augmented Generation]] — Embedding retrieval, the alternative to agentic search over a codebase.
- [[Long Context]] — How far windows stretch and why file-system search can beat stuffing the prompt.
- [[Language Servers and IDE Tooling]] — Semantic code navigation that agents now call as a tool.
- [[Prompt Injection and Agent Security]] — Untrusted text in issues, docs and dependencies read by an agent with write access.
- [[Agent-Level Scheduling for LLM Workloads]] — Serving the long, branching, cache-heavy call graphs coding agents generate.
- [[Chain-of-Thought Faithfulness and Monitorability]] — Catching reward hacks by reading the agent's reasoning.
- [[Reward Hacking in Code Benchmarks]] — The full catalog of test, timer and proof-checker exploits.
- [[Capability-Safe Code for AI Agents]] — Limiting what agent-written code may do inside the sandbox.
- [[MicroVMs and Sandboxing]] — Firecracker, gVisor and snapshot-restore under cloud coding agents and RL rollouts.
- [[Containers, Namespaces and cgroups]] — The container layer most per-task sandboxes start from.
- [[Program Synthesis]] — The older, formal tradition of generating programs from specifications.
- [[Synthetic Data]] — Synthesized bugs and tasks used to train coding agents.
- [[KV Cache]] — Why long agent sessions are expensive and how prefix caching helps.
