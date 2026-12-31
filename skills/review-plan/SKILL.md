---
name: review-plan
description: Review a .plan.md with fresh-context goldfish before implementation. Apply FIX edits. Record accepted trade-offs. Use when the user runs /review-plan, asks to review a plan, or writing-plans auto-revise is selected.
---

# Review Plan

Review a `.plan.md` with fresh-context reviewers. Do not edit product code.

Apply `concise-english` to the report (STE-flavored).

Follow [goldfish.md](../review-my-code/goldfish.md) for spawn, preamble, and resolve (FIX / CONTEST / ESCALATE / DECLINE).

Two callers:

| Caller | After resolve |
|---|---|
| **`/review-plan`** | Ask: apply all FIX / go item by item / continue without changes |
| **writing-plans auto-revise** | Apply every FIX. Do not ask again. The user already chose auto-revise |

## Step 1: Inputs

1. Plan path (required). Ask if missing.
2. Optional brief path.
3. Repo root.

If the plan frontmatter has `stack:`, also load every child path. Reviewers receive the main file plus all sub-plans.

## Step 2: Reviewers

Launch 3 parallel goldfish. Each gets: plan path(s), brief path if any, repo root, and its lens.

| Lens | Questions |
|---|---|
| **Comprehension** | Write in own words: "What this plan proposes" and "How the existing system works, per this plan" (2-5 sentences each). A section you cannot paraphrase is a Blocker. Flag project-specific terms that are neither defined nor linked. Do not flag general engineering terms. |
| **Critic / zoom-out** | YAGNI and speculative abstractions. Reinvented code (`rg` for existing equivalents). Symptom patch instead of root cause. Unmitigated risks. Edge cases and failure modes the plan omits. External consumers (OpenAPI, events, queued Celery args, migrations) without a migration path. Check the self-review checklist in the `writing-plans` skill. |
| **Implementation readiness** | Per task: "do I know exactly what to code, where, and how?" Flag decisions left to the implementer (API signature, error strategy, data model). Flag missing verification commands. Flag references to files/symbols that do not exist unless marked Create. Flag tasks that do not leave the repo green (depend on a later task). For a stack, each sub-plan must stay green without later slices. |

Do not add a fourth lens. Edge cases belong in Critic.

## Step 3: Resolve

Deduplicate. Classify FIX / CONTEST / ESCALATE / DECLINE per `goldfish.md`.

## Step 4: Report

Write `<repo root>/tmp/plan-review-<YYYY-MM-DD>-<slug>.md`:

- Reviewer status table
- Comprehension paraphrase verbatim
- Findings ordered Blocker -> Major -> Nit, each with class, justification, and proposed edit
- Accepted trade-offs copied from Step 6 (or empty)

In chat: report path, then ESCALATE items (they need user knowledge), then severity counts. Do not paste the report.

## Step 5: Apply

**`/review-plan`:** `AskQuestion`: apply all FIX edits to the plan / go item by item / continue without changes.

**writing-plans auto-revise:** apply every FIX to the plan file(s). Skip this AskQuestion.

ESCALATE: ask the user. Do not edit until they answer.

CONTEST: cite the evidence. No edit.

## Step 6: Accepted trade-offs

Write DECLINE items and user-confirmed ignores onto the owning plan file:

```markdown
## Accepted trade-offs
- <finding title> — ignore because <reason>
```

Whole-feature items go on the main plan. Slice-only items go on that sub-plan.

Do not re-raise these later. `executing-plans` and `review-my-code` skip them.

## Step 7: Re-review

After applying fixes, offer one re-run of the reviewers. Max 1 re-review. Remaining findings become accepted trade-offs on the plan and in the report.
