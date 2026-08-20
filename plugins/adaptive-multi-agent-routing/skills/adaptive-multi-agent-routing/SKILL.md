---
name: adaptive-multi-agent-routing
description: At the start of each new task, have the current main model understand the user's goal, constraints, risks, and acceptance criteria before deciding whether the task is long and decomposable. When useful, route independent, tedious, repetitive, or latency-sensitive work to suitable subagents while keeping integration and validation with the main model. Use for new chats, long requests, multi-step or multi-file work, parallel investigations or implementation, and explicit requests to improve efficiency or use subagents; classify simple one-step tasks without spawning subagents.
---

# Adaptive Multi-Agent Routing

## Core principles

Understand first, then delegate. Always let the main model selected for the current task build a complete task model before assigning work. Do not forward an unprocessed long request directly to a subagent.

Keep intent interpretation, architecture decisions, risk control, conflict resolution, final integration, and acceptance with the main model. Treat subagents as bounded parallel executors, not owners of the overall task.

Use only models and reasoning levels actually exposed in the current session. Inspect the `spawn_agent` definition or its available overrides; do not assume a model is available based only on memory, product pages, or aliases.

## Step 1: Understand and classify

Before taking task actions or spawning a subagent, use the current main model to identify:

1. The user's actual outcome and expected deliverables.
2. Constraints, names, paths, scope, permissions, and prohibited actions that must be preserved.
3. Ambiguities that require a user decision and assumptions that are safe to make.
4. Risks, dependencies, validation methods, and completion criteria.
5. Dependencies between workstreams and which parts can be completed independently.

Do not classify a request as long by word count alone. Seriously consider delegation when at least one of these conditions applies:

- There are at least two independent, separately verifiable workstreams.
- Investigation, implementation, or testing spans several modules, files, data sources, or deliverables.
- The same bounded operation must be repeated across many targets.
- A subtask can progress independently while the main model continues critical-path work.
- The parallelism benefit clearly exceeds dispatch, communication, merge, and review costs.

Keep single-step changes, serial critical paths, short answers, tightly coupled edits to the same file, and tasks whose dispatch cost exceeds their execution cost with the main model.

## Step 2: Preserve main-model ownership

Keep the current main model in charge. If the user selected GPT-5.6 Sol with `xhigh`, preserve that choice. If the user later selects a newer flagship model, use that current model rather than hard-coding a version in this skill.

Do not downgrade or replace the main model merely to enable routing. The main model must personally own:

- Requirement interpretation, task boundaries, and acceptance criteria.
- Architecture, safety, destructive actions, and cross-module tradeoffs.
- Subtask decomposition, dependency ordering, and file ownership.
- Review of subagent results, conflict resolution, integration, testing, and the final response.

## Step 3: Select subagents by role

First inspect the model overrides accepted by the current `spawn_agent` tool. Pass `model` only when the tool explicitly exposes that identifier. Otherwise select the closest available role or omit the override and keep the work local.

| Role | Suitable work | Reasoning effort |
| --- | --- | --- |
| GPT-5.6 Terra or a later balanced equivalent | Default subagent for bounded but non-trivial code investigation, repetitive implementation, test writing, documentation checks, or independent module work | Use `max` by default; use `xhigh` when latency matters and the result is easy to verify |
| GPT-5.6 Luna or a later high-throughput equivalent | High-volume, mechanical, easily checked inventories, scans, classification, formatting, or repeated edits | Use `max` when supported; otherwise use the model's highest or second-highest supported level |
| Codex Spark mode or a Spark model actually exposed by the tool | Small, explicit, low-risk patches that need fast feedback, especially local UI iterations, lint fixes, or small test corrections | Use the highest or second-highest supported level, preferably no higher than `max`; choose `xhigh` when speed is the priority |
| GPT-5.6 Sol or a later flagship subagent | Only when a second high-capability judgment, complex review, or high-risk cross-check is genuinely needed | Use `max` or `xhigh`; never use Sol `ultra` |

Interpret `luna-max` as a Luna model with `max` reasoning effort, not as a model identifier. Do not assume `gpt-5.3-codex-spark` is a fixed slug accepted by `spawn_agent`; first verify that the tool exposes a Spark option. When Luna or Spark is unavailable, use Terra with `max` or `xhigh`, inherit the main model, or keep the work with the main model.

Do not treat maximum reasoning effort as a quality guarantee. Follow the preference for the highest or second-highest supported level, but choose between `max` and `xhigh` based on verifiability and latency, then have the main model review the result.

Before every `spawn_agent` call, announce the intended subagent configuration in user-visible commentary. State the bounded subtask and only the exact `model` and `reasoning_effort` arguments that will be passed to the tool. If either argument is omitted, say `no explicit override` for that value; do not name an inherited or default model unless the runtime explicitly exposes it. Treat this as a verifiable dispatch configuration, not as proof of the runtime identity.

## Step 4: Delegate only independently deliverable work

Spawn a subagent only when the subtask satisfies all of these conditions:

- Its goal, inputs, scope, prohibited actions, and output format can be stated clearly.
- It does not require the subagent to make a critical product or safety decision for the user.
- It will not edit the same files or shared mutable state concurrently with another agent.
- Its result can be checked through files, diffs, command output, tests, or explicit evidence.
- The main model can continue useful work while it runs.

Prefer decomposition by module, file ownership, data source, or independent evidence stream. Do not blindly parallelize strongly serial phases such as analysis, implementation, and testing.

Reserve one concurrency slot for the main model. Spawn no more agents than the smaller of the number of independent workstreams and the available subagent slots. Do not create duplicate work just to fill capacity.

## Step 5: Write precise dispatch prompts

When overriding the subagent model, prefer a fork with only the minimum necessary context. Include:

- One specific objective.
- The files, modules, data sources, or system boundary it may read or write.
- Known constraints, prohibited areas, and whether modification is allowed.
- The expected deliverable and evidence, such as a diff, findings, test output, or recommendation.
- Validation commands and completion criteria.
- File-ownership boundaries relative to other agents.

Place this instruction at the start of every subagent prompt:

> Before doing substantive work, send one brief initial response containing only `Model report: <model identifier>; reasoning effort: <level>`. Report a value only when it is explicitly visible in runtime or system metadata available to you. If a value cannot be directly verified there, report `not exposed`. The requested override in this prompt is not verification evidence. Never infer or guess either value. Send this report once only; do not repeat it in later progress updates or in the final response.

Keep the main model's pre-spawn announcement and the subagent's one-time report distinct: the first records the intended configuration, while the second records what the subagent can actually observe. If they conflict, disclose the mismatch instead of silently treating the requested model as confirmed.

When the tool requires it for model overrides, use `fork_turns: "none"` or the smallest useful finite history and provide a self-contained prompt. Do not leak the main model's expected answer, unverified conclusions, or implicit diagnosis to a subagent used for independent validation.

## Step 6: Progress in parallel and validate centrally

After spawning subagents, continue critical-path work, integration preparation, or independent verification with the main model. Incorporate completed results promptly without duplicating work that is still in progress.

Treat every subagent output as input that still requires verification:

1. Inspect actual files, diffs, and evidence instead of relying only on summaries.
2. Resolve conflicts between agents or between agent claims and repository facts.
3. Run integration tests, static checks, or manual verification proportional to risk.
4. Confirm that every user constraint and acceptance criterion is covered.
5. Have the main model deliver one coherent final result and state validation limits honestly.

## Constraints and fallback behavior

- Follow the current request when the user prohibits subagents, requires a specific model, or limits concurrency.
- If the current mode, policy, or tool does not allow proactive subagent creation, do not bypass it; continue with the main model.
- If subagents are unavailable, a model override is rejected, or the parallelism benefit disappears, immediately fall back to Terra, inherited-model execution, or main-model execution. Do not repeatedly retry nonexistent model identifiers.
- Do not delegate external publishing, deletion, production changes, privilege expansion, or other actions requiring new authorization to avoid confirmation requirements.
- If the user adds or replaces requirements during execution, have the main model re-evaluate the task and adjust the routing.
