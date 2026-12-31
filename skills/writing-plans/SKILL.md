---
name: writing-plans
description: Create implementation plans for multi-step tasks before writing code. Lock every decision, explore with cheap subagents, keep horizon goals, optionally auto-revise with goldfish, filter Forgetful candidates, and split large work into a main plan plus one sub-plan per MR. Use when the user asks for an implementation plan, feature plan, or runs /writing-plans.
---

# Writing Plans

Apply the `concise-english` skill to all plan prose (STE-flavored mode).

Pair with **`executing-plans`** for implementation. Write plans in the format `executing-plans` expects (YAML frontmatter `todos` + markdown body). Mention in the plan that it should be executed with `/implement-plan`.

> Conflict rule: rules already in this skill override the Linus-derived sections below (Data model first, External impact, Structure-first option, Bisectable tasks, Rejected alternatives, Risk / rollback).

Precedence when choosing an approach: **correctness > simplicity / good structure > overall stability > performance** (see `review-my-code/severity.md`, same skills directory). Performance only matters when the task asks for it.

Create a comprehensive implementation plan **before writing code**. Assume the engineer has zero context — document files to touch, code to write, and how to verify.

**Do not write any `.plan.md` until Step 0 is complete**, including the auto-revise question.

## Delegation (do not re-implement)

| Phase | Delegate to | Purpose |
|---|---|---|
| Code exploration | Skill `parallel-exploring` | Cheap/fast `explore` subagents. Main agent synthesizes |
| Decision catalog | [decisions.md](decisions.md) | Lock every item before any plan file |
| Stack format | [stacking.md](stacking.md) | Main plan + one sub-plan per MR |
| Plan critic | Skill `review-plan` | Goldfish review. Auto-revise when the user picks it |
| Pre-plan retrieval | Subagent `forgetful-memory-retriever` | Surface relevant memories without bloating main context |
| Graph exploration | Skill `forgetful` ([explore.md](../forgetful/explore.md)) | When recall is fragmented (retriever escalates) |
| Retrieval mechanics | Skill `forgetful` ([memory.md](../forgetful/memory.md)) | `query_memory` / `get_memory` (subagent only) |
| Candidate filter | Skill `forgetful` ([lifecycle.md](../forgetful/lifecycle.md)) | Plan-time create / update / skip. Do not persist |
| Post-implementation persistence | Subagent `forgetful-memory-updater` | Create/update/link/obsolete/entity after feature is verified |
| Entity modelling | Skill `forgetful` ([entities.md](../forgetful/entities.md)) | Model services/components at capture time (updater) |
| Cleanup mechanics | Skill `forgetful` ([hygiene.md](../forgetful/hygiene.md)) | Dedupe, obsolescence, linking (subagent only) |
| Lifecycle rules | Skill `forgetful` ([lifecycle.md](../forgetful/lifecycle.md)) | When to engage / skip Forgetful |

## Example-data delegation

When the plan needs real DB examples (sample rows, table/column verification, edge-case data), delegate to a subagent (e.g. `generalPurpose`) instead of querying MCP/DB from the main agent. Ask it for a compact Summary/Data/Notes digest that keeps main context brief.

```
Task(
  subagent_type="generalPurpose",
  prompt="Gather examples for planning: <tables/domain>. Need: <columns, filters, sample size>. Purpose: <plan task that uses the data>.",
  run_in_background=true
)
```

Use gathered examples in plan tasks (e.g. realistic fixtures, edge-case rows, verified column names) and cite them as the source.

---

## Step 0: Lock decisions (mandatory)

**Do not write any `.plan.md` until every catalog item is decided or explicitly deferred.**

1. Parse the user's request. If a brainstorm brief exists (path passed, or latest `tmp/brief-*.md` matching the feature), read it first. Carry **Goals**, **Later** (as Horizon), **Non-goals**, and **Key decisions**. Reuse "Alternatives weighed" as **Rejected alternatives**. Treat open questions as catalog items. If the brief still uses a combined "Goals / Non-goals" heading, split Later from Non-goals before you proceed.
2. Explore via the `parallel-exploring` skill (cheap/fast `explore` subagents). Synthesize. Do not deep-read the tree from the main agent. For one focused question, use Grep.
3. Walk [decisions.md](decisions.md). Ask until every item is decided or explicitly deferred. Use `AskQuestion` when options are discrete.
4. Summarize locked decisions. Then proceed.
5. **Last gate, still before any plan file.** `AskQuestion`:
   - Auto-revise after critics
   - Write without critic revision (`/review-plan` still exists)

Only after this step, classify scope and write files.

---

## Step 1: Classify scope

Determine plan size before choosing format:

| Scope | Examples | Full header + Mermaid | Forgetful memory |
|---|---|---|---|
| **Small** | Refactor, rename, restructure, move files, narrow bugfix | Not required | Skip unless durable domain knowledge changes |
| **Large** | New feature, new workflow, cross-module change, significant logic change | Required | Retrieve before plan; post-implementation section in plan |

When unsure, treat as **large**. Stacked MRs are **large**.

---

## Step 2: Retrieve domain memory (large scope only)

For **new features** or **bigger changes to existing logic**, retrieve before writing the plan files.

Skip for small refactors/restructuring unless the task touches unfamiliar domain knowledge.

**Never launch the retriever in Ask mode** — MCP calls are blocked there and retrieval always fails (`None retrieved`). In Ask mode, skip this step, note the deferral to Agent mode, and plan without memory.

Launch the retriever as soon as scope looks large. It may run in parallel with Step 0 exploration:

```
Task(
  subagent_type="forgetful-memory-retriever",
  model="chico",
  prompt="Feature: <name>. Goal: <goal>. Repo: <owner/repo>. Surface memories relevant to <domain/components/files/services>. Use multiple query angles; escalate to graph exploration if fragmented. Return digest: memory IDs, entity IDs, titles, key facts, gaps.",
  run_in_background=true
)
```

1. While retrieval runs, continue the decision catalog.
2. When the digest returns, incorporate it into planning:
   - Cite relevant memory IDs and facts that affect design.
   - Note **gaps** — candidates for the Step 4 filter.
3. If retrieval finds nothing relevant, state that explicitly and continue.

---

## Step 3: Write the plan

If the user picked **auto-revise**, write **draft** files. Goldfish need paths. The draft is not final until the `review-plan` skill finishes.

If the user picked **write without critic revision**, write final files. Do not spawn critics in this command.

Save to the repo's plan location when it uses plan files (e.g. `.cursor/plans/<feature_slug>.plan.md` or `.claude/plans/`).

If Split is stacked MRs, follow [stacking.md](stacking.md): main index + one sub-plan per MR. Implementation tasks live only in sub-plans. If Split is one MR, write a single `.plan.md` (no `stack:` key, no sub-dir).

### Plan document header (large scope only)

```
# [Feature Name] Implementation Plan

**Goal:** [this stack / this MR]
**Horizon:** [later goals; what this stack must not paint into a corner]
**Non-goals:** [never]
**Architecture:** [2-3 sentences]
**Architecture Diagram:** (mermaid graph TD)
**Tech Stack:** [Key technologies]
**Relevant Forgetful memories:** [IDs and one-line facts from Step 2, or "None found" / "Skipped — small scope"]
```

Sub-plans: set **Parent** to the main plan path. Set **Horizon** to a one-line pointer to the parent. Do not copy the full list. Add **This MR:** one sentence.

For **small** one-MR plans, a short title and bullet list of steps is enough. No Mermaid diagram required.

### Design sections (Linus-derived)

Put these before the tasks (on the plan that owns them: main for whole-feature, sub-plan for slice-local):

- **Locked decisions:** every catalog item, decided or deferred with reason.
- **Data model first** (all scopes when models change): list new or changed domain models, DB columns, DTOs, and their relations. Tasks derive from this list. Prefer a model change that removes special-case branches over adding branches.
- **External impact** (large scope only): changes visible to FE, partners, events, or queued Celery messages, plus the migration strategy (nullable column, dual-read, deprecation). Internal rewrites need no compatibility plan; write "None" when nothing external changes.
- **Rejected alternatives** (large scope; 1-3 bullets): each with one-line "why not". Rank by correctness, then simplicity, then stability. Mention performance only if the task asks for it.
- **Risk / rollback** (when migrations or behavior changes exist): what can go wrong and how to revert.

**Optional visual plan (large scope):** if the user wants a standalone visual artifact, also render the plan with the `html-diagrams` skill via its `modes/plan.md` mode (offline HTML, `~/.agent/diagrams/`). The markdown plan stays the source of truth; keep its Mermaid diagram.

### Task structure

Break into bite-sized, independent tasks. Use this template per task:

```markdown
### Task N: [Component Name]

**Files:**
- Create: `exact/path/to/file.py`
- Modify: `exact/path/to/existing.py:123-145`
- Test: `test/integration/exact/path/to/test.py` (optional)

- [ ] **Step 1: Write the implementation**
(include exact code snippets when they clarify non-obvious changes)

- [ ] **Step 2: (Optional) Write tests**
(only if user agreed in Step 0; prefer integration tests)

- [ ] **Step 3: (Optional) Run tests to verify**
Run: `pytest test/integration/path/test.py::test_name -v`
Expected: PASS
```

### Strict rules

- Never include commit steps unless the user explicitly asks.
- Include a Mermaid diagram only for **large** scope plans.
- Include code snippets where they reduce ambiguity.
- **No placeholders:** Every step must contain actionable content. Never write "TBD", "TODO", "implement later", "add error handling" without showing the code, or "similar to Task N".
- **Bisectable tasks (Linus-derived):** each task leaves the repo green (lint passes, existing tests pass). No task depends on a later task to import or run. Each sub-plan leaves the repo green without later slices.
- **Verification per task:** each task names a verification command (lint, targeted test, or manual check).

## Layering rules (apply when designing tasks)

1. **Handlers adapt, workflows compute.** Map domain results to response DTOs at the external boundary (handler/edge). Workflows and services return domain data, never API DTOs.
2. **Domain stays domain-shaped.** Storage paths, IDs, money, etc. keep their domain form until the boundary adapts them for the client.
3. **No `dict[str, …]` as a data model.** Use typed models (per repo convention). Lists of primitives on fields are fine; keyed bags passed between layers are not.
4. **Prefer existing domain models over raw ORM entities.** ORM/persistence objects stay behind persistence helpers; workflows consume domain models.
5. **Load the aggregate once.** Load it (with correct options) at the boundary and pass the graph down — don't do void existence checks then re-query by id.
6. **Compose nested results.** Parent-level results compose per-child outputs; don't re-flatten sources into a second ad-hoc bag.
7. **KISS on concurrency.** Sequential external calls until measured latency proves parallelism is needed.

Plans should structure tasks so these boundaries hold (e.g. separate handler/adaptation steps from workflow/domain steps).

### Plan frontmatter (when using plan files, `*.plan.md`)

One-MR (no `stack:`):

```yaml
---
name: [Feature Name]
overview: [One sentence]
todos:
  - id: task-1
    content: [First implementation task]
    status: pending
  - id: update-forgetful-memory
    content: Persist verified feature decisions to Forgetful MCP via forgetful-memory-updater
    status: pending
isProject: false
---
```

Add `update-forgetful-memory` only for **large** scope. Omit it for small-scope plans.

Stacked main + sub-plan frontmatter: [stacking.md](stacking.md).

---

## Step 4: Forgetful candidates (large scope only)

For **new features** or **bigger changes to existing logic**, end the plan (the main plan, if stacked) with a **Forgetful Memory (post-implementation)** section.

Filter every candidate with [lifecycle.md](../forgetful/lifecycle.md) (plan-time create / update / skip) and [SKILL.md](../forgetful/SKILL.md) (what belongs / what must not). Use the Step 2 digest.

List only **create** and **update** in the plan. Include skip items nowhere in the plan body.

The section:

1. States memory should be updated **after** implementation is verified (not during planning).
2. Lists create/update candidates: decisions/invariants from the plan + gaps from Step 2 that passed the filter. Each update names the existing memory ID.
3. References delegation to `forgetful-memory-updater`, hygiene and entities via the `forgetful` skill (`hygiene.md`, `entities.md`) when memories concern modelled systems.
4. Includes provenance: `source_repo`, `source_files`, `source_url`, `confidence`.
5. Requires re-running `query_memory` after persistence to verify discoverability.

The main plan owns `update-forgetful-memory`. A sub-plan gets that todo only when it lists slice-specific facts to persist if implemented alone.

Post-implementation invocation:

```
Task(
  subagent_type="forgetful-memory-updater",
  prompt="Feature <name> shipped. Verified facts:\n- <fact>\nSources: <files/PR URL>. Dedupe; route type; create/update atomic entries; link related and entities; mark obsolete if needed."
)
```

Do **not** call `create_memory` from the main agent during planning.

Skip this section entirely for small refactors/restructuring.

---

## Step 5: Auto-revise (only if chosen in Step 0)

Follow the `review-plan` skill in **writing-plans auto-revise** mode:

1. Draft files already exist from Step 3.
2. Spawn goldfish. Resolve. Apply every FIX.
3. Write accepted trade-offs onto the owning plan file.
4. Offer one re-review. Remaining findings become accepted trade-offs.
5. Draft files are now final.

If the user picked **write without critic revision**, skip this step. `/review-plan` remains available.

---

## Self-review checklist

Before finishing, verify:

- [ ] Decision catalog walked; every item decided or explicitly deferred; summary given
- [ ] Cheap `explore` subagents used for codebase exploration (or Grep for one focused question)
- [ ] Auto-revise asked **before** any plan file; path followed
- [ ] Horizon and Non-goals present on large / stacked plans
- [ ] User was asked whether tests should be included (integration tests recommended)
- [ ] Scope classified as small or large; format matches
- [ ] Split followed: one file, or main + one sub-plan per MR per `stacking.md`
- [ ] For large scope: `forgetful-memory-retriever` launched and memories cited (or none found)
- [ ] For large scope: Mermaid diagram and **Forgetful Memory** section present
- [ ] For large scope: Forgetful candidates filtered to create/update; skips omitted
- [ ] For large scope: `update-forgetful-memory` todo on the main plan (when using plan files)
- [ ] No placeholders; code snippets included where needed
- [ ] No commit steps unless user requested them
- [ ] Data model listed first when models change
- [ ] For large scope: External impact, Rejected alternatives present
- [ ] Risk / rollback present when migrations or behavior changes exist
- [ ] Plan mentions execution via `executing-plans` / `/implement-plan`
- [ ] Every task has a verification command and leaves the repo green
- [ ] Each sub-plan leaves the repo green without later slices
- [ ] No special-case branch that a model change would remove
- [ ] If a brief was used: every place where the plan contradicts a brief decision is listed (quote both) and the user decided each one. Do not silently align either side — the plan may be right because it read more code.
- [ ] If auto-revise: `review-plan` ran; accepted trade-offs written. If not: `/review-plan` still available
