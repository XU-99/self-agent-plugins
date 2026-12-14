# Personal plugins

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

In the plugin manager, register `XU-99/self-agent-plugins` from GitHub at `main`, then install `adaptive-multi-agent-routing@personal`. For a local checkout, register the repository root as a local marketplace instead.

For a terminal installation, use these subcommands with the installed client:

```text
plugin marketplace add XU-99/self-agent-plugins --ref main
plugin add adaptive-multi-agent-routing@personal
```

To refresh an existing installation, use `plugin marketplace upgrade personal`, then `plugin add adaptive-multi-agent-routing@personal`. Check the installed version in a new session.

## Optional guidance

The skill description supports automatic selection. Remove any unconditional startup instructions in personal or project guidance. For an explicit policy, keep this instruction in one place:

> Use `$adaptive-multi-agent-routing` only when I ask to split work, or when at least two independently verifiable workstreams can proceed in parallel with clear benefit. Handle direct questions, small edits, and dependent steps directly. Honor requests to work alone.
