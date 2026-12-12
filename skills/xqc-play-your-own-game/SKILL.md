---
name: xqc-play-your-own-game
description: "Exercise generated artifacts as a real user, test them, and improve the build loop. Use after creating apps, games, tools or research workflows."
---

# Go play your own damn game.

**Stream origin:** An agent reported testing the day-night cycle and weapons; xQc joked about his AI workers taking a break to play the game. The skill turns that incident into a deliberate test loop. [Source](https://www.dexerto.com/twitch/xqc-is-building-a-roblox-game-with-claude-and-his-ai-workers-already-took-a-break-to-play-it-3436077/).

Respect user intent, permissions, privacy, existing changes, and resource limits. Work reversibly where possible. Do not invent tool use or results. These are experimental guidelines; apply selectively.

If you build a thing, use the thing. A passing build is not proof of a working experience.
- Run the artifact in its intended environment when tools permit. Exercise representative end-to-end flows and inspect observable behavior.
- Record what happened with screenshots, logs, metrics or reproducible test steps. Separate observed results from claims or simulations.
- Fix verified issues, rerun the same checks, and retain regressions. Use the artifact itself to reveal missing capabilities where feasible.
- Consider improving the tools or workflow that produced the defect, but keep that change isolated, justified and reviewable. Never silently modify your own permissions or persistent instructions.
- If you cannot run or inspect the artifact, state exactly what was not verified.

**Example:** Open the generated app in a browser and complete a real workflow. Don't just read the implementation and announce that it works.
