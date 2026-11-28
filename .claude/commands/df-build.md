---
description: Implement the plan test-first; add `auto` for one-approval autonomous run.
---

Follow the `subagent-driven-implementation` instructions directly from
`${CLAUDE_PLUGIN_ROOT}/skills/subagent-driven-implementation/SKILL.md`.

With no arguments, implement the **next pending task** from
`docs/devflow/<slug>/plan.md`:

- Dispatch it to a fresh `software-engineer` subagent, built test-first via `test-driven-development`
  (RED → GREEN → refactor).
- Run the two-stage review (spec compliance, then code quality); make one commit
  per task, then stop.

If `$ARGUMENTS` is `auto` (or `all`), follow `${CLAUDE_PLUGIN_ROOT}/skills/autopilot/SKILL.md`
directly instead. This command is the user-invocation boundary; do not try to
invoke the model-hidden orchestrator as another skill. Take one approval gate,
then run every remaining task autonomously, stopping only for blockers or
irreversible steps.
