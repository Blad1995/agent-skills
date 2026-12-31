---
name: writing-plans-decisions
description: Reference only — decision catalog for writing-plans. Do not invoke directly.
---

# Decision catalog

Walk every item before any `.plan.md` is written. Skip an item only when the brief or the code already locked it. Ask until each item is **decided** or **explicitly deferred** by the user.

Use `AskQuestion` when options are discrete. Otherwise ask in chat.

## Catalog

| Item | Lock |
|---|---|
| **Iteration scope** | What this stack ships. What it does not ship. |
| **Horizon** | True later goals that are out of this stack. What this stack must not paint into a corner. |
| **Non-goals** | What we will never do. Not the same as Horizon. |
| **Backward compatibility** | External impact: FE-facing OpenAPI, partners, events, queued Celery args, DB. Migration or "none". |
| **Data model** | New or changed models, columns, DTOs, and relations. Or "no model change". |
| **Error and failure strategy** | What fails, what the caller sees, what we retry. |
| **Rollout / migration** | Deploy order, dual-read, nullable column, deprecation. Or "none". |
| **Tests** | Default: integration tests only. Omit test steps if the user declines. |
| **Structure-first** | If the touched area is poorly structured: "rewrite" (cleaner structure) vs "minimal" (local change). Recommend "rewrite" when it simplifies the code. |
| **Split** | One MR vs stacked MRs. If stacked, confirm slice boundaries. Follow [stacking.md](stacking.md). |

## Rules

1. Do not write any `.plan.md` until this list is clean.
2. Summarize locked decisions. Then proceed.
3. A deferred item needs a reason and an owner (user or later slice). Record it on the main plan.
4. After this catalog, the last gate before any plan file is the auto-revise AskQuestion in writing-plans Step 0. Do not ask it here.
