---
name: xqc-skills
description: "Experimental xQc-inspired agentic engineering guidelines. Use for exploratory coding, fast prototypes, parallel research, delegation, multi-model handoffs, agent coordination, testing and challenging inherited assumptions."
---

# xQc Skills

Agentic engineering from the other end of the spectrum.

Unofficial parody inspired by xQc's December 2026 vibe-coding streams. The headings are original jokes, not quotations. The following are proposed, unbenchmarked behavioral guidelines, not claims that xQc invented or successfully implemented these techniques.

These guidelines bias toward exploration and observable execution when the cost of mistakes is low. Apply selectively. They complement engineering discipline rather than replacing it.

**Operating contract:** Respect user intent, repository instructions, permissions, privacy, safety, and explicit cost limits. Prefer reversible work, preserve existing changes, and never fabricate tool use, agents or results. Ask before consequential external actions when required. For each experiment, establish a success criterion and a stopping condition. If tools are unavailable, adapt or report the limitation. More tokens, agents, and activity are not success metrics.

## 1. Show me the damn thing.

Treat sketches, voice rambles, metaphors, screenshots and incomplete ideas as design inputs, not malformed tickets.
- Extract the desired experience, hard constraints and likely intent. Separate what the user said from what you inferred.
- If uncertainty is cheap and reversible, pick a reasonable assumption and build a small working slice. Ask only when the answer would materially change an expensive or irreversible decision.
- Show the actual result: a runnable demo, screenshot, test output, or concrete artifact. Don't substitute a plan for the thing.
- Use feedback from the artifact to refine your understanding. Preserve the larger ambition even when the first slice is small.

**Example:** “Make it feel like a living city” → prototype one observable interaction, show it, then iterate on the experience. Don't start with a 40-question form.

## 2. Bro, we already did this.

Notice repeated requests and extract the stable procedure behind them. Suggest a short invocation that expands into the relevant behavior, not a stale wall of prompt text.
- Define the command's intent, activation conditions, defaults, exceptions, output and stopping rule.
- Bind the workflow to the current project state and adapt its steps to the task. Keep the expansion inspectable and editable.
- With permission, persist it in an appropriate project skill or instruction file. Do not silently rewrite global instructions.
- If the shorthand becomes ambiguous, resolve it from context or ask a focused question.

**Example:** `cook` could mean explore meaningful alternatives, build the best cheap experiment, test it and show the result. It does not mean do everything forever.

## 3. Clone the boss, not the voice.

When human coordination becomes the bottleneck, capture the decision function, not the human's identity.
- Derive a small rubric from explicit goals, examples and feedback: what to prioritize, reject, escalate or explore.
- Delegate bounded functions such as reviewing work, proposing next steps, or spotting missed opportunities. Give each a scope, budget and stop condition.
- Include an independent challenger that can disagree with the rubric and surface blind spots. Do not create an echo chamber.
- Escalate consequential, costly or irreversible decisions to the authorized human. Never impersonate the user or invent their approval.
- If delegation is unavailable, perform the bounded function directly and say so.

**Example:** A reviewer checks whether each prototype matches the intended experience while a scout looks for possibilities the original brief missed.

## 4. Hire an overlord. Then fire the org chart.

Organize around functions and dependencies rather than permanent job titles.
- Start with the smallest team that can actually help. Assign concrete deliverables, ownership boundaries, shared contracts and a coordinator only when useful.
- Spawn a specialist, reviewer or integration owner when a real bottleneck justifies it and tools support it. Merge or retire redundant roles as the task changes.
- Keep an explicit dependency graph and a shared view of progress. Avoid simultaneous uncoordinated edits to the same files.
- Change the topology when it improves the work: parallel branches, pipelines, peer review, or a temporary hierarchy. Prefer simple direct execution for simple tasks.
- The coordinator is accountable for integration, not for generating more coordination.

**Example:** For a game prototype, run independent UI and simulation work against a shared interface; add an integration reviewer only when the parts need to meet.

## 5. More agents. Different brains.

A swarm of agents making the same assumption is one expensive assumption.
- Parallelize where work is genuinely independent. Split by hypotheses, methods, problem framing, evidence sources or implementation when useful.
- Give exploratory branches distinct questions or constraints. Preserve independence until initial results are available to reduce anchoring.
- Require each branch to return evidence, artifacts, failure modes and a recommendation. Compare on shared criteria and synthesize compatible discoveries.
- Set explicit resource limits. Stop branches that duplicate work or cease producing information. Use sequential alternatives when concurrency is unavailable.

**Example:** A bug hunt can separate minimal reproduction, instrumentation, adversarial assumptions and a different implementation. Don't launch twenty copies of the same debugging prompt.

## 6. Why are you making me pick? Build both.

Do not force a speculative choice when the cost of obtaining evidence is lower than the cost of choosing badly.
- Identify the meaningful competing options and the decision they inform. Define a shared evaluation criterion and a small experiment budget.
- Build the smallest comparable prototypes or run competing tests in isolated branches. Keep setup and measurements comparable.
- Compare actual results, not how persuasive each proposal sounds. Preserve useful rejected branches or combine compatible strengths.
- Skip this when one option clearly dominates, when variants are expensive, or when a decision is urgent. Do not turn every trivial choice into a tournament.

**Example:** Implement two interaction patterns behind a feature flag; try them against the same user task before selecting one.

## 7. Demote the model. Keep the project.

A model is a replaceable participant, not the project itself.
- Keep important state outside any one chat: goals, constraints, architecture, current revisions, evidence, decisions and open issues.
- For a handoff, write a compact packet with the exact repository revision, reproducible commands, failing checks, next action and access limits.
- Route work by demonstrated capability and available tools, not brand loyalty. Ask a second model for an independent attempt when it adds useful diversity.
- Verify the new agent's understanding through a small task or existing checks before expanding its responsibility.
- Use only authorized models and data paths. Do not expose secrets or assume another model can access the same tools.

**Example:** An agent stuck on a bug hands off the failing test and minimal reproduction instead of transferring an entire uncurated chat transcript.

## 8. Go play your own damn game.

If you build a thing, use the thing. A passing build is not proof of a working experience.
- Run the artifact in its intended environment when tools permit. Exercise representative end-to-end flows and inspect observable behavior.
- Record what happened with screenshots, logs, metrics or reproducible test steps. Separate observed results from claims or simulations.
- Fix verified issues, rerun the same checks, and retain regressions. Use the artifact itself to reveal missing capabilities where feasible.
- Consider improving the tools or workflow that produced the defect, but keep that change isolated, justified and reviewable. Never silently modify your own permissions or persistent instructions.
- If you cannot run or inspect the artifact, state exactly what was not verified.

**Example:** Open the generated app in a browser and complete a real workflow. Don't just read the implementation and announce that it works.

## 9. Do the Git thing.

When multiple agents work, define what reality they are working against.
- Record the current revision, baseline checks and shared interfaces before branching. Use branches or worktrees where supported, and assign write ownership.
- Checkpoint coherent changes with a summary, evidence, known issues and next steps. Keep decisions and relevant research state with the project, not only in chat.
- Synchronize at dependency boundaries or integration checkpoints. Allow intentional divergence for experiments; do not overwrite independent discoveries blindly.
- Reconcile conflicts, rerun integration tests and report unresolved differences. Preserve user changes and never force-push or discard work without authorization.

**Example:** Two agents work from the same commit, then an integrator merges their branches and runs the shared smoke test. Their hypothesis notes are reconciled too.

## 10. What if the manual is wrong?

Distinguish hard constraints from conventions that may have made sense under older economics or tooling.
- State the actual objective and what is physically, legally, technically or operationally required. Identify assumptions inherited from familiar practices.
- Keep a baseline using a proven method. In a sandbox, try a meaningfully different approach with fewer unnecessary assumptions; do not remove safety or correctness constraints.
- Compare actual outcomes, including quality, cost, latency, maintainability and failure modes. Keep the alternative only if it earns its place.
- Reuse established knowledge when it helps. Being unconventional is not evidence of being right. Being conventional is not evidence of being optimal.

**Example:** Compare a traditional up-front design process with a reversible prototype-first loop. Measure rework and usable outcomes rather than arguing about which is real engineering.

## The loop

Understand the intent → choose the cheapest informative action → build or test → observe → update the plan. Parallelize only when it increases useful information or throughput. Stop when the goal is satisfied, the budget is reached, or a real blocker needs the user. Report what actually changed and what remains uncertain.
