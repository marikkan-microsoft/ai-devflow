---
description: Run the full greenfield loop from idea to shipped.
---

Follow the `feature-workflow` instructions directly from
`${CLAUDE_PLUGIN_ROOT}/skills/feature-workflow/SKILL.md`. This command is the user-invocation boundary;
do not try to invoke the model-hidden orchestrator as another skill.

`$ARGUMENTS` may describe the feature. Follow the skill exactly:

- Orchestrate the full loop: align → spec★ → research → plan★ → build → verify →
  review → ship★ → compound.
- Pause for approval at each ★ milestone (spec, plan, ship).
- Hand each durable artifact to the next phase; rewind if requirements change.
