---
name: how
description: Explain how a subsystem works now — architecture, runtime flow, ownership, and where new code should live. Spawn one read-only explainer and present its mental model. Use when the user asks how X works, where something should live, which package owns it, or wants a walkthrough before changing it. Use why for motivation and change history. Use parallel-exploring when onboarding across several layers at once.
---

# How

Explain **how it works now**. One read-only explainer writes a mental model a senior engineer can start from. You present that model.

Apply `concise-english` to the write-up (STE-flavored mode). Paths, symbols, and command names stay unchanged.

**Hard rules**

- **Read-only.** Do not edit code.
- **One explainer.** Do not walk the tree in the main thread. Spawn one `generalPurpose` subagent with `readonly: true`.
- **Present, do not rewrite.** Light edits for conversation context are fine. Do not replace the explainer's model with your own.

| Need | Use |
|------|-----|
| How this subsystem works; where new code should live | **this skill** |
| Why it was built this way, when it changed, who decided | **`why`** |
| Onboarding across frontend, backend, infra, shared at once | **`parallel-exploring`** |

If the question names several disconnected areas, run `parallel-exploring` first, then write one How write-up from those reports. Do not spawn one explainer per file.

## 1. Scope

Name the subsystem in one line.

If the ask is ambiguous, state your interpretation and continue. The user can redirect.

## 2. Explain (one subagent)

Spawn **one** `generalPurpose` subagent, `readonly: true`, in a single message. Pass the user's question, the repo root, and this brief:

```
You are writing an architectural explanation for a senior engineer unfamiliar
with this area. Read-only. Explore the codebase and write a mental model they
can start work from.

Question: <user question>
Repo: <repo root>

Write these sections. Cite file:line for every concrete claim. If a section
has nothing, omit it.

## Overview
What this is, what consumes it, what it does at runtime. 3-6 sentences.

## Key concepts
Named types, modules, flags, and invariants. One short paragraph or bullet
each.

## How it works
Runtime flow from the entry point to the result. Call order, data shape,
failure paths. Sequence, not a file list.

## Where things live
Package or module ownership. Where a new caller, a new variant, or a new
test should go. What does not belong here.

## Gotchas
Surprises a first change would hit: hidden side effects, dual paths,
feature flags, "do not call X from Y".
```

If the explainer fails, retry once. If it fails again, say `explainer not run` and answer in-session from a short read. Never treat a failed explainer as "nothing to see".

## 3. Present

Show the explainer's write-up.

- Fix only: names the user already uses, broken markdown, an extra sentence of chat context.
- Do not add a second architecture. If you disagree, add a short **Note** after the write-up with evidence (`file:line`), not a rewrite.
- A flow with 4+ nodes that markdown mangles: also produce one artifact via `html-diagrams`. Chat still shows the write-up.

**Chat:** the write-up. No code changes. Offer `/why` on the same target if the user then asks for motive.
