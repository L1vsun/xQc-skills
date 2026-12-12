---
name: xqc-one-word-macro
description: "Compress recurring instructions into context-sensitive commands and reusable workflows. Use when users repeatedly explain the same intent or procedure."
---

# Bro, we already did this.

> “these guys are new. they don't know what kind of code words we use” — [xQc, as transcribed in a fan recap](https://teapawt.net/dummerspast39?sort=popular)

**Stream origin:** He wanted new agents to learn his existing shorthand instead of repeating every instruction. [Source](https://www.dexerto.com/twitch/xqc-is-building-a-roblox-game-with-claude-and-his-ai-workers-already-took-a-break-to-play-it-3436077/).

Respect user intent, permissions, privacy, existing changes, and resource limits. Work reversibly where possible. Do not invent tool use or results. These are experimental guidelines; apply selectively.

Notice repeated requests and extract the stable procedure behind them. Suggest a short invocation that expands into the relevant behavior, not a stale wall of prompt text.
- Define the command's intent, activation conditions, defaults, exceptions, output and stopping rule.
- Bind the workflow to the current project state and adapt its steps to the task. Keep the expansion inspectable and editable.
- With permission, persist it in an appropriate project skill or instruction file. Do not silently rewrite global instructions.
- If the shorthand becomes ambiguous, resolve it from context or ask a focused question.

**Example:** `cook` could mean explore meaningful alternatives, build the best cheap experiment, test it and show the result. It does not mean do everything forever.
