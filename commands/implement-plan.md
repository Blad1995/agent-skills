# implement-plan

Execute a written implementation plan step-by-step.

Always follow the **`executing-plans`** skill, specifically:

1. **Resolve the plan** — from a `@*.plan.md` attachment, explicit path, or your client's plan UI.
2. **Pick invoke mode** — frontmatter `stack:` → main file: spawn `plan-slice-implementer` per pending sub-plan, in order. No `stack:` → that file only: delegate each non-trivial todo to `plan-task-implementer`.
3. **Review first** — raise concerns before coding; do not start on `main`/`master` without consent. Read Horizon (do not implement it) and Accepted trade-offs (do not re-litigate). For large plans with no `tmp/plan-review-*-<slug>.md` and no auto-revise, suggest `/review-plan` first (do not block if the user declines).
4. **Sync todos** — todo tool ids must match plan frontmatter `todos[].id` (one item per todo); update plan file `status: completed` as each task (or slice) finishes.
5. **Coordinate, don't implement** — main agent verifies, syncs plan, runs strategic track.
6. **Execute in order** — follow markdown body steps per todo; confirm with user before optional tests.
7. **Verify each todo** — mark completed only after plan-listed checks + lint on touched files pass; log deviations under `## Deviations` in the plan; stop if a step breaks an unlisted external consumer.
8. **`update-forgetful-memory`** — on the main plan after all slices (or on a sub-plan only if it lists slice-specific facts). Delegate to `forgetful-memory-updater`. Do not write memory from the main agent.
9. **Finish** — self-review own diff with `severity.md`, fix Errors; summarize changes + strategic suggestions; offer next steps; never commit unless the user asks.

**Usage:** `/implement-plan @my_feature.plan.md` (main or sub-plan; any `*.plan.md` path works)
