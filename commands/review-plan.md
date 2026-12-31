# review-plan

Review a `.plan.md` with fresh-context reviewers before implementation. Do not edit product code.

Always follow the **`review-plan`** skill.

**Usage:** `/review-plan @<slug>.plan.md` (any plan path works; optional: `brief=tmp/brief-*.md`)

1. **Inputs** — plan path (required; ask if missing), optional brief path. If the plan has `stack:`, include every child path.
2. **Reviewers** — follow `review-plan` (3 goldfish: Comprehension, Critic / zoom-out, Implementation readiness).
3. **Resolve** — FIX / CONTEST / ESCALATE / DECLINE per `review-my-code/goldfish.md`.
4. **Gate** — `AskQuestion`: apply all FIX edits / go item by item / continue without changes.
5. **Accepted trade-offs** — write DECLINE and user-confirmed ignores onto the plan.
6. **Re-review** — offer one re-run. Remaining findings become accepted trade-offs.
