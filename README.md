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

## What this is / isn't

A set of original, proposed workflows extrapolated from public streams, not a transcript, benchmark, orchestration runtime, or official xQc project. The skill files do not create tools or grant permissions. Some of these techniques are established engineering practices rediscovered in a different setting. Test them against your own baseline; do not confuse novelty or token consumption with results.

## Inspiration

- [Public coverage of the vibe-coding streams](https://gamer2go.com/news/xqc-is-building-a-roblox-game-with-claude-as-his-ai-workers-go-viral/) — sketches, voice input, shortcuts, voice-cloning idea, agent testing.
- [Stream clip: Claude and ChatGPT working together](https://www.youtube.com/watch?v=MAjejS3xpPk) — cross-model collaboration.
- [Stream clip: switching the lead model](https://www.youtube.com/watch?v=6PB11HC_pzA) — model handoff.
- [Karpathy-inspired skills](https://github.com/multica-ai/andrej-karpathy-skills) — the format and the joke, not copied instructions.
- [Agent Skills specification](https://agentskills.io/specification) — packaging format.

No affiliation with or endorsement by xQc, Andrej Karpathy, or any model provider. Headings are original parody, not verbatim quotes.

## License

MIT for the original repository content. See [LICENSE](LICENSE).
