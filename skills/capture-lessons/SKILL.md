---
name: capture-lessons
description: Route a lesson from a user correction to the right store, then try to make the mistake impossible — architecture first, then types, lint, tests, docs last. Use after any user correction of agent behavior or output, or when the user says "remember this" / "don't do that again".
---

# Capture Lessons

Trigger: the user corrects agent behavior or output. Capture the pattern, not the incident.

Assume the next contributor is an agent that sees only the files it opened, copies the nearest example, and takes the shortest path that compiles. A lesson that exists only as prose will be skipped.

## Route

| Lesson type | Store | Example |
|---|---|---|
| Durable business/domain fact | Forgetful via `forgetful-memory-updater` subagent | "Unpaid orders expire 24h after creation" |
| Durable agent-behavior or code-shape lesson | Prevent it (below), then a rule/skill only if something still needs judgment | "Always run pre-commit on touched files before reporting done" |
| Short-lived gotcha (repo/branch/env specific) | the repo's lessons file (e.g. `<repo>/.cursor/lessons.md` or `<repo>/.claude/lessons.md`) | "horst DB needs `down -v` after crashed test run on this branch" |

Unsure between routes: ask the user.

## Prevent — highest level that works

For **code-shape** and **agent-behavior** lessons (not Forgetful business facts), try to make the next agent unable to repeat the mistake. Walk this list. Stop at the first level that would have caught the past instance. Propose the change; **apply only after the user approves**.

1. **Architecture.** One owner per piece of state, one supported way to do the task. Hide internals so the wrong import fails. Replace hand-synced lists with one source of truth. Delete the old API and the dead example an agent would copy. Do this in the same wave as the new way.
2. **Types.** Make the illegal state unrepresentable. If bad code still type-checks, go to 3.
3. **Lint or CI** whose error names the file, type, or function to use instead. If the bad pattern is already common, fail only when a change adds more.
4. **Test the behavior** (prefer `integration-tests`). The test must fail on the past mistake and keep passing when only internals change. Delete a test that still passes when the behavior breaks.
5. **Docs, rules, skills last** — only for a judgment call that code cannot catch. Nothing fails when an agent skips them.

If a rule or skill already said this and nothing enforces it, that is a repeat: fix at the highest level above **in the same change**, do not add a second paragraph.

Prove a new check by showing it **fails on the past mistake** (or a reduced copy of it), then passes on the corrected shape.

### Judgment-only

If levels 1–4 cannot encode it (taste, product call, "ask me first"), mark the rule **judgment-only** in the proposal and say why a higher level failed. Do not pretend a comment is a check.

## Repo lessons file

- One bullet per gotcha: `- YYYY-MM-DD <pattern> -> <rule to follow>`
- Read the file first; dedupe or update an existing bullet instead of appending.
- Delete bullets that are obsolete or promoted.
- Create the file if missing. Do not edit `.gitignore` unless asked (user gitignores it).

## Promotion

Same gotcha seen 2+ times, or clearly not short-lived -> run **Prevent** (or Forgetful for business facts), then remove the bullet from `lessons.md`. A promotion that is only more prose is incomplete unless it is marked judgment-only.

## Forgetful route

Business logic only (no tests, fixtures, agent behavior). Use the post-work persistence snippet in [../forgetful/lifecycle.md](../forgetful/lifecycle.md). Do not call `create_memory` from the main agent.

## Report

One line each: lesson, route, **level** (architecture / types / lint / test / judgment-only / Forgetful / lessons.md), file/memory touched, and whether the user still needs to approve.
