---
name: writing-plans-stacking
description: Reference only — main plan plus one sub-plan per MR. Do not invoke directly.
---

# Stacked plans

One main plan. One sub-plan per intended MR. Use this format when the user picks stacked MRs. One-MR work stays a single `.plan.md` with no `stack:` key and no sub-dir.

This skill does not open MRs or create branches. Each sub-plan is one intended MR.

## Layout

Resolve the plan root the same way as today (`.cursor/plans/` or `.claude/plans/`):

```
<plans>/<slug>.plan.md              # main (index)
<plans>/<slug>/01-<slice>.plan.md   # MR 1
<plans>/<slug>/02-<slice>.plan.md   # MR 2 (base: slice-1)
```

## Main plan

Index only. No implementation tasks in the body.

Contains:

- **Goal:** this stack
- **Horizon:** later goals. What this stack must not paint into a corner
- **Non-goals:** never
- Locked decisions
- Architecture + mermaid (large scope)
- Stack order
- Forgetful candidates (create / update only)
- Whole-feature accepted trade-offs

### Frontmatter

```yaml
---
name: [Feature Name]
overview: [One sentence]
stack:
  - id: slice-1
    path: .cursor/plans/<slug>/01-api.plan.md
  - id: slice-2
    path: .cursor/plans/<slug>/02-worker.plan.md
    base: slice-1
todos:
  - id: slice-1
    content: Implement 01-api (MR 1)
    status: pending
  - id: slice-2
    content: Implement 02-worker (MR 2)
    status: pending
  - id: update-forgetful-memory
    content: Persist verified feature decisions to Forgetful MCP via forgetful-memory-updater
    status: pending
isProject: false
---
```

Omit `update-forgetful-memory` for small scope.

`base:` names the stack id this slice builds on. Omit it when the slice can merge without a prior slice. `executing-plans` still runs stack entries in list order.

## Sub-plan

One intended MR. Implementation tasks live only here.

Contains:

- **Parent:** path to the main plan
- **Horizon:** one-line pointer to the parent (do not copy the list)
- **This MR:** one sentence
- Data model, files, tasks, verification for this slice
- Slice-only accepted trade-offs

Each sub-plan must leave the repo green without later slices (lint passes, existing tests pass). No task in this slice depends on a later slice to import or run.

### Frontmatter

```yaml
---
name: [Slice Name]
overview: [One sentence]
parent: .cursor/plans/<slug>.plan.md
todos:
  - id: task-1
    content: [First implementation task]
    status: pending
isProject: false
---
```

Do not put `update-forgetful-memory` on a sub-plan unless this slice has its own verified facts to persist when implemented alone. The main plan owns the feature-level memory todo.

## executing-plans

See the `executing-plans` skill:

- Invoke the main file: spawn `plan-slice-implementer` per pending stack entry, in order.
- Invoke a sub-plan file: run that file only (current todo dispatch).
