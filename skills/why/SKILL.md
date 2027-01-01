---
name: why
description: Answer why code or a behavior is this way from the historical record — introducing commits, later changes, PR/MR discussion, review comments, and Slack threads when a Slack MCP is available. Cite authors. Mark inferences. Say what the record does not answer. Use when the user asks why something was built this way, when it changed, who decided, or the rationale behind a flag, threshold, API, or workaround. Use how / parallel-exploring for runtime behavior.
---

# Why

Answer from the **record**, not from reading the code and guessing motive. Code identifies *what* to search. Commits, PR/MR discussion, review comments, and Slack threads (when available) answer *why*, *when*, and *what changed*.

Apply `concise-english` to the write-up (STE-flavored mode). Quotes, author names, dates, SHAs, and links stay unchanged.

**Hard rules**

- **Read-only.** Do not edit code, open PRs, or post in Slack.
- **Cite or mark.** Every claim is a citation (author, date, link or SHA) or an explicit **inference**.
- **Gaps are findings.** If the record does not say why, say so. Do not fill the gap from the code's current shape.
- External services (GitHub, Slack, Linear): MCP tools only. No raw HTTP. `gh` is allowed as the GitHub fallback already used in `fix-mr-review-points`.

Pair with **`how`** for *how it works now*. Use **`parallel-exploring`** when the question spans several layers at once. This skill is motivation and change history.

## 1. Scope the target

Name the target in one line: file, symbol, flag, threshold, API, workaround, or behavior.

If the ask is ambiguous, state your interpretation and continue. The user can redirect.

Identify search keys from the code (read only to name them): symbol names, flag keys, file paths, error strings, ticket ids in comments.

## 2. Fan out (parallel, read-only)

Launch all applicable investigators in **one message**. Each gets the target, search keys, and repo root. No chat history. `readonly: true`. Prefer `explore` for git history; `generalPurpose` when the worker needs GitHub or Slack MCP.

| Worker | Does | Skip when |
|--------|------|-----------|
| **Git trail** | Introducing commit + later commits that changed the same keys (`git log -S`, `git log -L`, `git log --follow`, `git blame -L` on the hotspot). For each: SHA, author, date, subject, files, PR/MR number if the message has one. | Never. Git is the base record. |
| **PR/MR discussion** | For each linked PR/MR: title, body, author, merged date, issue links, review comments, issue comments. Quote the sentences that state motive, trade-off, or rollback. | Git trail found no PR/MR numbers **and** GitHub MCP/`gh` both fail. Then say "PR discussion unavailable" and continue. |
| **Slack** | Search threads for the target name, flag key, PR/MR number, and distinctive error string. Quote authors, dates, permalinks. | No Slack MCP in this session. One line: `Slack: not available`. Do not stop the rest of the skill. |

Optional: if the question is a domain decision (threshold, contract, workflow) and Forgetful is configured, also launch `forgetful-memory-retriever`. Label those hits **memory**, not record.

### Git trail — what to collect

1. **Introduce**: first commit that added the symbol/file/behavior.
2. **Later material changes**: commits that changed the same keys, newest last. Skip drive-by formatting.
3. Cap at the commits that actually moved the target. Do not dump `git log` of the whole file.

Useful forms (adapt paths and ranges):

```bash
git log -S '<symbol>' --oneline -- <path>
git log -L :<function>:<path>
git log --follow --oneline -- <path>
git blame -L <start>,<end> <path>
```

### PR/MR discussion — source contract

Use the first source that works:

1. **GitHub plugin/MCP** — read tools for PR body, issue comments, and review comments. Read the tool schema first.
2. **`gh` CLI** (authenticated) — `gh pr view NUMBER --comments` and the review-thread GraphQL in `fix-mr-review-points` (same skills directory). Include resolved threads: rationale often sits in a resolved discussion.

If both fail, continue with commit messages only. Do not invent comments.

Parse `owner/repo` from `git remote get-url origin` when the user did not pass a URL.

### Slack — if available

1. List MCP tools. If none match Slack (name or description contains Slack), skip with `Slack: not available`.
2. Read the search/read tool schema, then search. Do not curl Slack.
3. Prefer threads that predate or surround the introducing commit's date.
4. Quote; do not paraphrase a decision as if it were yours.

## 3. Verify before writing

- Open the cited commit or comment and check the quote still says that.
- Drop a hit that is the same name in a different subsystem.
- Merge duplicates (same PR quoted by git and by Slack).

## 4. Write-up

Lead with the answer. Then the trail. Then gaps.

```markdown
## Answer
<2-5 sentences. What changed, when, who, and the stated reason. Inferences tagged.>

## Trail
- <YYYY-MM-DD> <author> <SHA or PR/MR link>: "<quote or commit subject>"
- <YYYY-MM-DD> <author> <Slack permalink>: "<quote>"

## Inferences
- <claim> — inferred from <citation>. Not stated in the record.

## Record does not answer
- <question the sources leave open>
```

Omit an empty section. If the trail is one commit with no discussion, the Answer is that commit's message plus `Record does not answer: motive beyond the subject line`.

**Chat:** the write-up. No code changes. Offer `/grill-me` or a plan only if the user asked what to do next.
