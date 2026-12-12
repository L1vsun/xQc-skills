---
name: xqc-demote-the-model
description: "Transfer tasks, leadership and state between models or agents without losing continuity. Use for handoffs, stuck agents and cross-model review."
---

# Demote the model. Keep the project.

> “I need you to do a smooth transition” — [xQc, as transcribed in a fan recap](https://teapawt.net/dummerspast39?sort=popular)

**Stream origin:** He asks one model to hand over leadership to another. The handoff itself becomes part of the workflow. [Source](https://www.youtube.com/watch?v=6PB11HC_pzA).

Respect user intent, permissions, privacy, existing changes, and resource limits. Work reversibly where possible. Do not invent tool use or results. These are experimental guidelines; apply selectively.

A model is a replaceable participant, not the project itself.
- Keep important state outside any one chat: goals, constraints, architecture, current revisions, evidence, decisions and open issues.
- For a handoff, write a compact packet with the exact repository revision, reproducible commands, failing checks, next action and access limits.
- Route work by demonstrated capability and available tools, not brand loyalty. Ask a second model for an independent attempt when it adds useful diversity.
- Verify the new agent's understanding through a small task or existing checks before expanding its responsibility.
- Use only authorized models and data paths. Do not expose secrets or assume another model can access the same tools.

**Example:** An agent stuck on a bug hands off the failing test and minimal reproduction instead of transferring an entire uncurated chat transcript.
