---
name: sharpen
description: Make a task deeper, not bigger, then rewrite the prompt. Use when the user runs /sharpen.
disable-model-invocation: true
---

# Sharpen

Do **not** do the task. Rewrite the prompt so a later agent does the professional version of it, not a larger one.

Apply `concise-english` (STE-flavored) to the rewritten prompt.

## Before rewriting

Answer these four, from the user's words and the files in front of you:

1. What a top professional in this field would do here that the user did not ask for.
2. The rawest material that person would start from, instead of a digest.
3. The specific methods and tools they would use.
4. What, other than you or the user, would show the result is right.

## Rewrite

Write a prompt that asks for exactly that.

- Prototype any choice an experiment can settle, and recommend from what was observed.
- Leave product and preference choices that no experiment can settle for the user.
- Do not add scope the four answers did not earn.

**Chat:** the four answers, then the rewritten prompt in a fenced block the user can paste. No code changes.
