# Self Agent Plugins

Personal Codex plugins maintained by XU-99.

## Included plugin

### Adaptive Multi-Agent Routing

The bundled skill asks the current main model to understand the complete task first, then delegates only independent and verifiable work when parallel execution has a clear benefit. The main model remains responsible for architecture, risk decisions, integration, testing, and the final answer.

Subagent routing is capability-aware:

- Terra is the default for bounded but non-trivial investigation, implementation, testing, and documentation.
- Luna is preferred for high-volume, mechanical, easily verified work when the current host exposes it.
- Spark is preferred for small, explicit, low-risk changes when the current host exposes it.
- A Sol subagent is reserved for difficult independent judgment or high-risk cross-checking.

Subagents use their highest or second-highest supported reasoning level. Sol uses `max` or `xhigh`, never `ultra`. The skill never invents unavailable model identifiers.

## Install from GitHub

```bash
codex plugin marketplace add XU-99/self-agent-plugins --ref main
codex plugin add adaptive-multi-agent-routing@personal
```

Start a new Codex task after installation so the plugin is loaded.

## Test the local checkout

```bash
codex plugin marketplace add /home/lucas-chen/self-agent-plugins
codex plugin add adaptive-multi-agent-routing@personal
```

The repository marketplace is defined in `.agents/plugins/marketplace.json`. The plugin itself is under `plugins/adaptive-multi-agent-routing`.

## Make routing run at every task start

A skill is reusable workflow logic; installation alone does not mechanically force every unrelated task to invoke it. To make routing a durable personal default, keep the following rule in the host-level `~/.codex/AGENTS.md`:

```md
- 每个新任务开始时，先使用 `$adaptive-multi-agent-routing`，让当前主模型完整理解目标、约束、风险和验收标准，再决定是否拆分。
```

This host already has that global rule. Do not duplicate the same rule in project-level files unless the project intentionally needs a stricter override.
