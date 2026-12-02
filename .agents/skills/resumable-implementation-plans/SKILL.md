---
name: resumable-implementation-plans
description: Create or maintain a living Markdown implementation plan that survives thread restarts, compaction, or overnight runs without losing detailed user decisions, scope boundaries, or task progress.
---

# Resumable Implementation Plans

Write a living implementation plan that any fresh thread can resume safely without re-reading the conversation. The plan is an executable contract to keep long or multi-turn work on goal, interruptible, and verifiable.

## Ground the plan in evidence and user intent

- **Inspect the codebase first:** read the repo's `AGENTS.md`, existing plans, entry points, tests, and build/validation commands. Never claim an API, command, or file exists without checking.
- **Preserve nuance from user input:** never collapse a detailed Q&A or grill session into a generic 20-line summary. Capture concrete user decisions, constraints, ordering preferences, caveats ("later", "only if", "without"), and explicit non-goals verbatim or faithfully paraphrased so later turns do not drift or forget them.
- **Track direction changes:** when the user changes a decision, update the plan and note what superseded the earlier choice so a fresh agent does not re-introduce the old assumption.
- **Prevent rabbit holes:** make scope, non-goals, and concrete stopping criteria explicit so autonomous or overnight runs finish the intended goal instead of hill-climbing endlessly on side quests.

## Recommended plan shape

Include only the sections that add real value for the task:

```markdown
# <Plan title>

**Status:** Active | Paused | Complete
**Primary root:** `<repo path or branch>`
**Last updated:** YYYY-MM-DD

## Status markers
- `[ ]` Not started
- `[~]` In progress
- `[x]` Complete
- `[!]` Blocked (include exact blocker, last evidence, and unblock condition)
```

1. **Purpose and scope** — observable outcome, explicit in-scope items, and explicit out-of-scope boundaries.
2. **Confirmed decisions and constraints** — user decisions from Q&A, non-negotiable invariants, compatibility/privacy rules, and established foundation not being reopened.
3. **Open questions** — only material unknowns that change architecture, public behavior, or acceptance; make sensible reversible assumptions for low-impact details and label them clearly.
4. **References** — key source paths, commands, related repos, or docs (`teamy-docs` chapters).
5. **Phases and work items** — ordered by dependencies in small, independently verifiable slices.
6. **Overall completion criteria** — release-level checks that prove the full goal is met (plus key risks/mitigations if non-trivial).

## Work-item format

Put status directly in each work item's heading and keep completion evidence beside the item (do not append a separate chronological work log):

````markdown
### [ ] 1.1 <verb-led, bounded outcome>

**Work:**
- Concrete modules/behavior to change and invariants to preserve.

**Validation:**
```pwsh
<exact command for this repo>
```

**Completion criteria:** <observable condition proving this slice works>
````

When starting or finishing an item, add **Completion notes** directly beneath its heading with durable evidence: design choices made, modified paths, commit IDs if relevant, exact commands run and outcomes, and any follow-ups or intentional limits. Avoid vague notes like "done" or "tests pass".

For multi-target or cross-version work, include a compact target acceptance matrix (target, support status, required validation, evidence) so skipped or excluded targets stay explicit.

## Validation and tooling expectations

- Choose the smallest test that proves the claimed layer (unit test for pure logic, integration/CLI test for boundary wiring, real runtime check for discovery/UI).
- If a repeated build or validation command is unexpectedly slow, notice and address the bottleneck instead of blindly looping it; for Teamy-authored tooling, bake duration expectations directly into the tool per `teamy-docs/src/teamystyle.md` and `performance-analysis.md`.

## Before handoff or declaring ready

1. Reread the user's messages once carefully to confirm no requested requirement, qualifier, or non-goal was dropped, weakened, or silently contradicted.
2. Confirm every phase has concrete validation and observable completion criteria.
3. Verify that a fresh agent reading only the plan file can tell what is complete, what is blocked, and the exact next safe action.
