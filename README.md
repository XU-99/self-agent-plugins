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

## Expert team

The [expert-team skill](plugins/expert-team/skills/expert-team/SKILL.md) gives one lead seven engineering specialties to choose from. Use it for a requested expert consultation, a difficult domain decision, a fault spanning several layers, or an independent technical review. The lead selects only the roles needed, assigns ownership, and verifies the combined result. Each specialist starts at `xhigh` unless the lead identifies a specific problem that warrants `ultra`.

| Specialist | Decisions |
| --- | --- |
| [Motion control](plugins/expert-team/skills/expert-team/references/motion.md) | Kinematics, dynamics, trajectories, and teleoperation |
| [Instruments and transmission](plugins/expert-team/skills/expert-team/references/instrument.md) | Mechanical coupling, engagement, backlash, and calibration |
| [Software architecture](plugins/expert-team/skills/expert-team/references/architecture.md) | Module ownership, state transitions, recovery, and deployment |
| [Communication and real-time systems](plugins/expert-team/skills/expert-team/references/communication.md) | End-to-end data flow, synchronization, scheduling, and latency |
| [Embedded systems and hardware](plugins/expert-team/skills/expert-team/references/embedded.md) | Electronics, sensors, drives, and firmware |
| [Interface design and development](plugins/expert-team/skills/expert-team/references/interface.md) | Operator workflows, Qt and web implementation, and visual checks |
| [Diagnostics and verification](plugins/expert-team/skills/expert-team/references/verification.md) | Failure analysis, counterexamples, and regression evidence |

## On-demand task routing

Use [adaptive-multi-agent-routing](plugins/adaptive-multi-agent-routing/skills/adaptive-multi-agent-routing/SKILL.md) for ordinary work that can be split and checked independently. A direct request to split work also activates the decision. When expert judgment and parallel work are both needed, let `$expert-team` coordinate the whole task. A request to work alone takes priority.

| Request | Expected behavior |
| --- | --- |
| Give me the update command | Answer directly |
| Change one label and check the result | Edit and check in order |
| Review a long migration that depends on an undecided interface | Resolve the interface first |
| Check two unrelated modules and compare the findings | Split the checks if the benefit justifies the overhead |
| Diagnose jitter across a fieldbus and a control loop | Let the expert team trace timing and control evidence together |
| Work through both modules yourself | Keep the work with one owner |

The lead owns scope, authorization, integration, and verification. Each parallel workstream needs a bounded result, evidence, and a distinct write area. Availability and workload determine the split.

## Installation

Register `XU-99/self-agent-plugins` from GitHub at `main` in the plugin manager, or register a local checkout as a marketplace. The three plugins can be installed independently. Skip the engineering plugin if the same seven skills are already installed in your personal skills directory.

For a terminal installation, run these subcommands with the installed client. Register the marketplace once and choose the plugins you need.

```text
plugin marketplace add XU-99/self-agent-plugins --ref main
plugin add engineering-workflow@personal
plugin add adaptive-multi-agent-routing@personal
plugin add expert-team@personal
```

To refresh the marketplace, use `plugin marketplace upgrade personal`, then repeat the relevant `plugin add` command. Check the skills in a new session.

### Personal rules

Plugin installation leaves your global instructions untouched. To use the same defaults across projects, review [rules/AGENTS.md](rules/AGENTS.md), back up your personal `AGENTS.md`, and merge the relevant sections once. The full rules refer to all three plugins. Replace older routing instructions to keep one decision per task.

Keep project names, internal paths, build commands, and deployment settings in the corresponding local workspace. The [project checklist](plugins/engineering-workflow/skills/develop-review/references/projects.md) describes what to verify in each scenario.
