# xQc Skills

> What happens when you rediscover software engineering on stream?

A set of behavioral guidelines for AI agents, inspired by xQc's vibe-coding experiments. A spiritual shitpost that might actually be useful.

Karpathy-inspired skills teach agents to avoid common engineering mistakes. This unofficial parody explores a complementary question: what if the agentic workflow itself is the thing worth experimenting on?

**10 skills. No dependencies. No framework. Just Markdown.**

## Install

### Any model

Download [XQC.md](XQC.md), attach it to your chat, or paste it into your agent's context with:

```text
Read XQC.md. Apply these guidelines to our work when relevant,
subject to existing project instructions and permissions.
```

### Claude Code / Codex

Clone or download this repository. From its root, choose the all-in-one skill OR individual skills (not both). To install for a project, replace the example path with the actual project path:

```sh
# Claude Code (all-in-one)
mkdir -p /path/to/project/.claude/skills
cp -R all-in-one/xqc-skills /path/to/project/.claude/skills/

# Codex (all-in-one)
mkdir -p /path/to/project/.agents/skills
cp -R all-in-one/xqc-skills /path/to/project/.agents/skills/
```

For individual skills, copy selected directories from `skills/` into the corresponding skills folder instead. Reload the agent if it does not discover the new skill immediately. You can also append the contents of `XQC.md` to an existing `CLAUDE.md` or `AGENTS.md` after reviewing for conflicts; do not overwrite existing instructions.

## The skills

| Skill | What it does |
|---|---|
| [Show me the damn thing.](skills/xqc-show-me-the-thing/SKILL.md) | Turn rough ideas into working prototypes instead of demanding a complete specification. |
| [Bro, we already did this.](skills/xqc-one-word-macro/SKILL.md) | Compress recurring instructions into context-sensitive commands and reusable workflows. |
| [Clone the boss, not the voice.](skills/xqc-clone-the-boss/SKILL.md) | Delegate recurring coordination, evaluation and opportunity-discovery functions to bounded agents. |
| [Hire an overlord. Then fire the org chart.](skills/xqc-hire-an-overlord/SKILL.md) | Create and adapt temporary agent teams around actual bottlenecks. |
| [More agents. Different brains.](skills/xqc-swarm-different/SKILL.md) | Parallelize distinct approaches and problem framings, not just subtasks. |
| [Why are you making me pick? Build both.](skills/xqc-build-both/SKILL.md) | Prototype multiple reversible alternatives before committing when information is cheap. |
| [Demote the model. Keep the project.](skills/xqc-demote-the-model/SKILL.md) | Transfer tasks, leadership and state between models or agents without losing continuity. |
| [Go play your own damn game.](skills/xqc-play-your-own-game/SKILL.md) | Exercise generated artifacts as a real user, test them, and improve the build loop. |
| [Do the Git thing.](skills/xqc-do-the-git-thing/SKILL.md) | Coordinate checkpoints, isolated work and synchronization of code and project knowledge. |
| [What if the manual is wrong?](skills/xqc-forget-the-manual/SKILL.md) | Challenge inherited assumptions and test alternative workflows under changed constraints. |

## Stream origins

Quotes below are context, not agent commands. Where exact wording is unavailable, the incident is described instead.

### 1. Show me the damn thing.

> “HOLY COOK! NOT BAD! THAT IS HUGE!” — [xQc, as quoted in a Dec 9 clip post](https://www.xitter.gq/xQc_dailyy/status/2130650859587727577)

**Stream origin:** He uses sketches and rough spoken requests, then evaluates the playable result. [Source](https://www.dexerto.com/twitch/xqc-is-building-a-roblox-game-with-claude-and-his-ai-workers-already-took-a-break-to-play-it-3436077/).

### 2. Bro, we already did this.

> “these guys are new. they don't know what kind of code words we use” — [xQc, as transcribed in a fan recap](https://teapawt.net/dummerspast39?sort=popular)

**Stream origin:** He wanted new agents to learn his existing shorthand instead of repeating every instruction. [Source](https://www.dexerto.com/twitch/xqc-is-building-a-roblox-game-with-claude-and-his-ai-workers-already-took-a-break-to-play-it-3436077/).

### 3. Clone the boss, not the voice.

**Stream origin:** He floated cloning his voice so copies of himself could prompt Claude in other chats. The skill generalizes the idea into delegation of decision functions, not voice impersonation. [Source](https://www.dexerto.com/twitch/xqc-is-building-a-roblox-game-with-claude-and-his-ai-workers-already-took-a-break-to-play-it-3436077/).

### 4. Hire an overlord. Then fire the org chart.

> “i want to be like the guy in star wars who opens the pod bay and sends an army of robots out” — [xQc, as recalled by a viewer (wording not audio-verified)](https://www.reddit.com/r/Destiny/comments/1yj1pgg/xqc_is_becoming_a_prolific_software_engineer_he/)

**Stream origin:** He describes agent coordination through familiar organizational and fictional metaphors. The skill extrapolates toward adaptable teams. [Source](https://www.dexerto.com/twitch/xqc-is-building-a-roblox-game-with-claude-and-his-ai-workers-already-took-a-break-to-play-it-3436077/).

### 5. More agents. Different brains.

> “SWARM IT!!!” — [xQc, as quoted in a clip discussion](https://www.reddit.com/r/aigamedev/comments/1yj7587/best_vibe_coder_of_our_generation/)

**Stream origin:** He calls groups of agents swarms. The proposed skill makes independent approaches, not headcount, the unit of useful scale. [Source](https://www.dexerto.com/twitch/xqc-is-building-a-roblox-game-with-claude-and-his-ai-workers-already-took-a-break-to-play-it-3436077/).

### 6. Why are you making me pick? Build both.

**Stream origin:** He reportedly set up a blind comparison between models for generated assets. The skill extends this into building and testing competing alternatives. [Source](https://teapawt.net/dummerspast39?sort=popular).

### 7. Demote the model. Keep the project.

> “I need you to do a smooth transition” — [xQc, as transcribed in a fan recap](https://teapawt.net/dummerspast39?sort=popular)

**Stream origin:** He asks one model to hand over leadership to another. The handoff itself becomes part of the workflow. [Source](https://www.youtube.com/watch?v=6PB11HC_pzA).

### 8. Go play your own damn game.

**Stream origin:** An agent reported testing the day-night cycle and weapons; xQc joked about his AI workers taking a break to play the game. The skill turns that incident into a deliberate test loop. [Source](https://www.dexerto.com/twitch/xqc-is-building-a-roblox-game-with-claude-and-his-ai-workers-already-took-a-break-to-play-it-3436077/).

### 9. Do the Git thing.

> “Do the git thing” — [xQc, as quoted by viewers](https://www.reddit.com/r/Destiny/comments/1yj1pgg/xqc_is_becoming_a_prolific_software_engineer_he/)

**Stream origin:** He runs into the coordination problem of multiple agents sharing a project and discovers version control. [Source](https://www.reddit.com/r/Destiny/comments/1yj1pgg/xqc_is_becoming_a_prolific_software_engineer_he/).

### 10. What if the manual is wrong?

**Stream origin:** He encounters engineering practices through the problems he is trying to solve, rather than starting with a conventional workflow. This skill is an extrapolation, not a claim that abandoning established practices is better. [Source](https://www.reddit.com/r/Destiny/comments/1yj1pgg/xqc_is_becoming_a_prolific_software_engineer_he/).

## What this is / isn't

A set of original, proposed workflows extrapolated from public streams, not a transcript, benchmark, orchestration runtime, or official xQc project. The skill files do not create tools or grant permissions. Some of these techniques are established engineering practices rediscovered in a different setting. Test them against your own baseline; do not confuse novelty or token consumption with results.

## Inspiration

- [Public coverage of the vibe-coding streams](https://gamer2go.com/news/xqc-is-building-a-roblox-game-with-claude-as-his-ai-workers-go-viral/) — sketches, voice input, shortcuts, voice-cloning idea, agent testing.
- [Stream clip: Claude and ChatGPT working together](https://www.youtube.com/watch?v=MAjejS3xpPk) — cross-model collaboration.
- [Stream clip: switching the lead model](https://www.youtube.com/watch?v=6PB11HC_pzA) — model handoff.
- [Karpathy-inspired skills](https://github.com/multica-ai/andrej-karpathy-skills) — the format and the joke, not copied instructions.
- [Agent Skills specification](https://agentskills.io/specification) — packaging format.

No affiliation with or endorsement by xQc, Andrej Karpathy, or any model provider. Headings are original parody. Stream quotes are attributed to published clip posts or viewer recaps, not independently audio-verified transcripts. Unverified wording is paraphrased instead.

## License

MIT for the original repository content only; attributed third-party quotations are excluded. See [LICENSE](LICENSE).
