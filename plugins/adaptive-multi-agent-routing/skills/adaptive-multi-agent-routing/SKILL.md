---
name: adaptive-multi-agent-routing
description: "Use only for explicit requests to split work, or when at least two independent workstreams can run concurrently, be checked separately, and save meaningful time or supply an independent check. Skip routine questions, single changes, serial work, and requests to work alone."
---

# On-demand task routing

## Decide whether to split

Respect a request to work alone. For a requested split, identify the safe independent parts. If none exist, explain the dependency briefly and proceed directly. Invoking this skill does not require creating parallel work.

For an unrequested split, require all of the following:

- At least two workstreams have enough information to start now. One may stay with the lead.
- Each has a distinct result and a concrete way to check it.
- Writes have separate owners. Shared inputs can be read concurrently.
- The expected time saved or value of an independent check outweighs coordination and review.

When a condition fails, continue directly. Task length, file count, a new chat, and a change of topic alone never justify a split.

## Delegate only the independent parts

- Keep scope, design tradeoffs, authorization, integration, and final acceptance with the lead. Follow the current environment's delegation limits and the user's choices.
- Give each participant its objective, allowed inputs, write boundary, constraints, expected output, and verification method. Share only the context it needs.
- Keep dependent steps in order. Assign one owner to a shared interface or mutable resource. Keep publication, destructive steps, and live equipment operations with the lead under the user's authorization.
- Use available capacity only when useful. If parallel work is unavailable or a dependency changes, continue locally with the remaining work.

## Integrate and verify

Inspect the evidence, reconcile differences, and validate the combined result through the normal entry point. Report the outcome, important tradeoffs, and any verification gap. Include coordination details only when requested or when they affect the outcome.

## Examples

- Answer a terminal command question or fix one label directly.
- Agree on a shared interface before changing two dependent consumers.
- Compare independent implementations in separate repositories in parallel when each can return its own evidence and the lead can verify the comparison.
