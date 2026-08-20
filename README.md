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

Before each subagent is spawned, the main model announces the exact model and reasoning-effort arguments it will pass. The subagent then reports its directly verifiable, runtime-visible identity and effort once in its first response; unavailable values are reported as `not exposed` and are never inferred or guessed.

## Install from GitHub

```bash
codex plugin marketplace add XU-99/self-agent-plugins --ref main
codex plugin add adaptive-multi-agent-routing@personal
```

Start a new Codex task after installation so the plugin is loaded.

## Test the local checkout

Set `LOCAL_MARKETPLACE_PATH` to the directory containing your local clone, then register the repository:

```bash
codex plugin marketplace add "$LOCAL_MARKETPLACE_PATH/self-agent-plugins"
codex plugin add adaptive-multi-agent-routing@personal
```

The repository marketplace is defined in `.agents/plugins/marketplace.json`. The plugin itself is under `plugins/adaptive-multi-agent-routing`.

## Make routing run at every task start

A skill is reusable workflow logic; installation alone does not mechanically force every unrelated task to invoke it. To make routing a durable personal default, add the following rule to the host-level `~/.codex/AGENTS.md`:

```md
- At the start of every new task, first use `$adaptive-multi-agent-routing` so the current main model fully understands the goal, constraints, risks, and acceptance criteria before deciding whether to delegate.
```

Do not duplicate the same rule in project-level files unless the project intentionally needs a stricter override.
