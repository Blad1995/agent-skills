# grill-me

Review the current branch's changes against `master` for errors, improvements, and alignment with the task.

Always follow the **`review-my-code`** skill, specifically:

1. **Gather context** — run `git diff master...HEAD` (or the repo's base branch); save diff + spec to `tmp/` for reviewers.
2. **Check the task** — verify changes match the task designator or link to plan/feature description; if none is given or found, ask the user once.
3. **Review** — 3 parallel fresh-context reviewers per `goldfish.md` (correctness and contract, structure and YAGNI, requirements compliance; in-session if diff < ~50 lines); main agent dedupes, verifies, resolves (FIX / CONTEST / ESCALATE / DECLINE), and buckets via `severity.md` (precedence: correctness > simplicity > stability > performance; decision tree; contract check).
4. **Interrogate** — follow `review-my-code/interrogate.md`. Adversaries try to break the diff. Logic & Correctness Errors survive only when the main agent reruns a command that shows the failure. Small diffs: main agent is the sole adversary.
5. **Safety fact** — name the one claim the change is safe because of (breakage grep misses, not the caller list). For a small diff, run a command that proves it or mark **Unproven**.
6. **Output** — `Verdict:` line, **Safety fact** / **Proof** / **Cleared** / **Interrogate** counts, then summary table (`Errors` | `Things to improve` | `Nice to have`), then detailed sections with matching bold short titles and `Why:` / `Fix:` per item. Flag comments that restate the code; keep comments that explain what the code does not show.

**Usage:** `/grill-me`, `/grill-me ABC-123`, or `/grill-me path/to/feature.plan.md`
