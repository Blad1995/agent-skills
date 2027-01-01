# Interrogate (grill-me subskill)

Adversaries try to **break** the branch diff. A finding survives only when the **main agent reruns** a command and the output shows the failure. Report. Do not fix.

Goldfish stay read-only opinion. This pass is the proof gate for **Logic & Correctness** (and hidden-blast risks that have a cheap run). Structure, YAGNI, naming, and requirements stay on goldfish.

Used only from `review-my-code` / `/grill-me`. No slash command.

## When

- After goldfish resolve (§1a), before the safety fact (§1c).
- Small diffs (in-session, ~50 lines): the **main agent** is the sole adversary. Do not spawn.
- Larger diffs: spawn **3** `generalPurpose` adversaries in one message. Not `readonly: true` — they must run commands. They must not edit production code, commit, or push.

## Frame

Intent is the spec file already written to `tmp/review-spec-<slug>.md`. If that file says there is no spec, intent is the diff plus commit subjects.

Each adversary gets: diff path, spec path, repo root. No chat history. No goldfish findings (do not bias them).

## Fan out

Prefer a **git worktree** per adversary so parallel runs do not collide. Copy uncommitted changes into the worktree. If `git worktree add` fails, give each adversary `/tmp/interrogate-<n>/` for repro scripts and forbid writes under the repo.

Brief (same for every adversary):

```
Break this change. Prove each finding with a run against the real code
(a failing test, a repro script, or command output that shows the wrong
behavior). Keep repros in your worktree or /tmp. Do not edit production
code. Do not commit.

Report each finding as:
- Title: 3-8 words
- Scope: file:line
- Command: the exact command
- Output: the failure it printed
- Expected: what the spec/intent requires
- How it breaks intent: one sentence

Leave out anything you did not run: style, naming, structure, and risks
that need a future change to matter. "No findings" is valid.
```

Retry a failed adversary once. If it fails again, count it `not run`. Never treat `not run` as "no findings".

## Verify (main agent)

Rerun each claimed command yourself. Keep a finding only when:

1. The output shows the failure, and
2. That failure breaks the spec/intent.

Drop the rest. Merge findings that share a root cause.

Goldfish **Logic & Correctness** items with no surviving interrogate proof are **Unproven**: they are not Errors. List them in one **Dropped (unproven)** line. A run that **disproves** the change (proven break) is an Error; bucket via `severity.md`.

## Cleanup

Remove worktrees you created (`git worktree remove`). Leave `/tmp` repros; do not commit them.

## What to hand back to §3

- Proven breaks: normal findings (title, `file:line`, Why, Fix), with `Proof: <command>` on the Why line.
- `Interrogate: <n> proven, <n> dropped, <n> not run`.
