---
name: xqc-swarm-different
description: "Parallelize distinct approaches and problem framings, not just subtasks. Use for uncertain research, design alternatives and difficult debugging."
---

# More agents. Different brains.

> “SWARM IT!!!” — [xQc, as quoted in a clip discussion](https://www.reddit.com/r/aigamedev/comments/1yj7587/best_vibe_coder_of_our_generation/)

**Stream origin:** He calls groups of agents swarms. The proposed skill makes independent approaches, not headcount, the unit of useful scale. [Source](https://www.dexerto.com/twitch/xqc-is-building-a-roblox-game-with-claude-and-his-ai-workers-already-took-a-break-to-play-it-3436077/).

Respect user intent, permissions, privacy, existing changes, and resource limits. Work reversibly where possible. Do not invent tool use or results. These are experimental guidelines; apply selectively.

A swarm of agents making the same assumption is one expensive assumption.
- Parallelize where work is genuinely independent. Split by hypotheses, methods, problem framing, evidence sources or implementation when useful.
- Give exploratory branches distinct questions or constraints. Preserve independence until initial results are available to reduce anchoring.
- Require each branch to return evidence, artifacts, failure modes and a recommendation. Compare on shared criteria and synthesize compatible discoveries.
- Set explicit resource limits. Stop branches that duplicate work or cease producing information. Use sequential alternatives when concurrency is unavailable.

**Example:** A bug hunt can separate minimal reproduction, instrumentation, adversarial assumptions and a different implementation. Don't launch twenty copies of the same debugging prompt.
