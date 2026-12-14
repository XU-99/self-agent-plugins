# Personal plugins

## Engineering workflow

The [personal rules](rules/AGENTS.md) cover task scope, branch naming, commits, and merge requests. The seven skills below share six [engineering references](plugins/engineering-workflow/skills/develop-review/references) for naming, architecture, configuration, formatting, versions, and project differences. The guidance is in Chinese.

| Skill | Use it for |
| --- | --- |
| [develop-review](plugins/engineering-workflow/skills/develop-review/SKILL.md) | Planning, implementation, refactoring, and code review |
| [panel-design](plugins/engineering-workflow/skills/panel-design/SKILL.md) | Qt panels, web tools, interaction states, and layout checks |
| [test-design](plugins/engineering-workflow/skills/test-design/SKILL.md) | Regression cases, acceptance criteria, and coverage |
| [trace-fault](plugins/engineering-workflow/skills/trace-fault/SKILL.md) | Tracing failures from input to observed behavior |
| [build-deploy](plugins/engineering-workflow/skills/build-deploy/SKILL.md) | Building, packaging, deployment, and recovery |
| [technical-research](plugins/engineering-workflow/skills/technical-research/SKILL.md) | Checking sources and comparing technical options |
| [write-handoff](plugins/engineering-workflow/skills/write-handoff/SKILL.md) | Terminal commands, procedures, and handoff notes |

## On-demand task routing

Use parallel work for independent tasks that can be checked separately. A direct request to split work also activates the decision. Short questions, isolated fixes, and dependent steps stay with the lead. A request to work alone takes priority.

| Request | Expected behavior |
| --- | --- |
| Give me the update command | Answer directly |
| Change one label and check the result | Edit and check in order |
| Review a long migration that depends on an undecided interface | Resolve the interface first |
| Check two unrelated modules and compare the findings | Split the checks if the benefit justifies the overhead |
| Work through both modules yourself | Keep the work with one owner |

The lead owns scope, authorization, integration, and verification. Each parallel workstream needs a bounded result, evidence, and a distinct write area. Availability and workload determine the split.

## Installation

Register `XU-99/self-agent-plugins` from GitHub at `main` in the plugin manager, or register a local checkout as a marketplace. The two plugins can be installed independently. Skip the engineering plugin if the same seven skills are already installed in your personal skills directory.

For a terminal installation, run these subcommands with the installed client. Register the marketplace once and choose the plugins you need.

```text
plugin marketplace add XU-99/self-agent-plugins --ref main
plugin add engineering-workflow@personal
plugin add adaptive-multi-agent-routing@personal
```

To refresh the marketplace, use `plugin marketplace upgrade personal`, then repeat the relevant `plugin add` command. Check the skills in a new session.

### Personal rules

Plugin installation leaves your global instructions untouched. To use the same defaults across projects, review [rules/AGENTS.md](rules/AGENTS.md), back up your personal `AGENTS.md`, and merge the relevant sections once. The full rules refer to both plugins. Remove any older instruction that starts parallel work on every task.

Keep project names, internal paths, build commands, and deployment settings in the corresponding local workspace. The [project checklist](plugins/engineering-workflow/skills/develop-review/references/projects.md) describes what to verify in each scenario.
