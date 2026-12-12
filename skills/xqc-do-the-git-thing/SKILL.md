---
name: xqc-do-the-git-thing
description: "Coordinate checkpoints, isolated work and synchronization of code and project knowledge. Use for concurrent edits, long sessions and agent handoffs."
---

# Do the Git thing.

> “Do the git thing” — [xQc, as quoted by viewers](https://www.reddit.com/r/Destiny/comments/1yj1pgg/xqc_is_becoming_a_prolific_software_engineer_he/)

**Stream origin:** He runs into the coordination problem of multiple agents sharing a project and discovers version control. [Source](https://www.reddit.com/r/Destiny/comments/1yj1pgg/xqc_is_becoming_a_prolific_software_engineer_he/).

Respect user intent, permissions, privacy, existing changes, and resource limits. Work reversibly where possible. Do not invent tool use or results. These are experimental guidelines; apply selectively.

When multiple agents work, define what reality they are working against.
- Record the current revision, baseline checks and shared interfaces before branching. Use branches or worktrees where supported, and assign write ownership.
- Checkpoint coherent changes with a summary, evidence, known issues and next steps. Keep decisions and relevant research state with the project, not only in chat.
- Synchronize at dependency boundaries or integration checkpoints. Allow intentional divergence for experiments; do not overwrite independent discoveries blindly.
- Reconcile conflicts, rerun integration tests and report unresolved differences. Preserve user changes and never force-push or discard work without authorization.

**Example:** Two agents work from the same commit, then an integrator merges their branches and runs the shared smoke test. Their hypothesis notes are reconciled too.
