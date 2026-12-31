# writing-plans

Create a comprehensive implementation plan for a multi-step feature **before writing code**.

Always follow the **`writing-plans`** skill, specifically:

1. **Lock decisions** — read a `/brainstorm` brief if present (`tmp/brief-*.md` or passed path); explore with cheap `explore` subagents (`parallel-exploring`); walk the decision catalog until every item is decided or deferred; ask auto-revise vs write without critics **before any plan file**.
2. **Classify scope** — small (refactor/restructure) vs large (new feature / significant logic change / stacked MRs); format and Forgetful usage depend on this.
3. **Large scope only** — launch `forgetful-memory-retriever` before writing files (never in Ask mode — MCP calls are blocked there; skip and defer to Agent mode); filter Forgetful candidates to create/update/skip; list only create/update; put `update-forgetful-memory` on the main plan.
4. **Write files** only after Step 0 is complete. One MR: one `.plan.md`. Stacked: main index + one sub-plan per MR (`stacking.md`). If auto-revise: write drafts, follow `review-plan`, apply FIX, record accepted trade-offs.
5. Never include commit steps unless the user explicitly asks.

**Usage:** `/writing-plans <request>` or `/writing-plans tmp/brief-<date>-<slug>.md`
