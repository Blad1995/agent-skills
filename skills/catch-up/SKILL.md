---
name: catch-up
description: Catch the user up on what changed in this chat since their last message, in plain words, with every item waiting on them decidable from the reply alone. Use when the user runs /catch-up or asks to catch up on this chat.
disable-model-invocation: true
---

# Catch up

Catch the user up on what changed in **this chat** since the last message **they** wrote before `/catch-up`. Help them understand each change, not only where it stands. Then list every call waiting on them so they can decide from this reply alone.

Assume they remember their last message and nothing after it. Notifications, tool results, and subagent reports are not their messages.

Apply `concise-english` (STE-flavored). Speak as one person catching up another. Say what changed for the user, not how you did it. "The tests pass", not "CI is green". Leave out hashes, file paths, commands, and counts unless they need one to act. Name each PR, branch, or agent the way they already know it.

This skill is **not** `/handoff` (`tmp/handoff-*.md` for a fresh agent) and **not** `html-diagrams` recap (repo/branch mental model).

## Hard rules

- **Read-only.** Do not edit code, start an app or job, or post anything. Visuals only from what this chat already produced.
- **Do not invent a call.** Work you can still do yourself is not an action item.
- **Do not cut items** to stay under a word count. The reply grows with the number of calls.
- Never mark something done that still waits on them.

## 1. Gather

Collect, since that last user message:

- Your work in this chat
- Subagent reports
- Messages from anyone else in the thread
- Current state of each PR, CI run, or agent this chat touched

Check each number you will show against the fact it comes from. Say so when you correct one.

An **action item** is a call only they can take: a product choice, an approval, an irreversible action, or access you lack. Include any still waiting, even one raised before their last message.

For each item collect: link, what it changes for users, evidence for your pick, risk, your pick. Write `unknown` for a fact the call needs that you do not have.

## 2. Write the reply

Spend words on the calls, not the story. Keep what happened under 100 words, not counting pictures, and shorter when less happened. Leave out work that changed nothing for them. Give each item about 30 words.

1. **Open** with one short sentence that names what waits on them, or says nothing does. If nothing happened and nothing waits, say so and stop.
2. **What happened** — pictures first (screenshots and videos this chat already captured; then a diagram if it explains a change). Then one short bullet per thing they asked for: what came of it, and whether it is done, still running, failed, or not checked. Each line must stay true when read alone. Under that, at most three short lines that change what they know. Then one line naming work left that you can still do yourself.
3. **Action items** — ask the call they own (merge, approve, pick) and give your pick. A step you would take first goes in your pick, as does anything irreversible.

Fit the shape to the call:

- **One item:** one bullet — the call, your pick, what it changes for users, evidence, risk.
- **Several items, same call:** the call and pick once, then each item (link, name, what it changes, evidence, risk), riskiest first. Name an item's pick only where it differs.
- **Call between options:** every option the work weighed, each with what it gets them and what it costs. Those costs are the risk. When screenshots show the options, put gain and cost under each screenshot.

Give each item's risk even when it is low (`Low risk: only the colors change.`). Say what waiting costs only when it is more than delay (deadline, lost data).

## 3. Visuals

A visual is a picture: a screenshot or video this chat already has, or a Mermaid diagram. A markdown table is not a visual.

Draw when a picture is clearer than sentences: how a design works, a PR stack with each PR's state, before/after of a fix, options side by side. Never draw a status list, an action-item list, or boxes with nothing connecting them. Never give a fact twice, in text or across visuals.

Keep each visual small: at most six boxes, at most eight words in each. Labels in plain words they would say.

Embed screenshots and videos inline when the change is visible, not only as links. If a visible change has none, mark its summary line `No screenshot yet` and say what changed on screen. Draw only from facts you have. Never invent a number. Never draw a screen you did not capture.

A flow with 4+ nodes that Mermaid would mangle: also produce one `html-diagrams` recap if they ask for a standalone file. Chat still shows the catch-up reply.

**Chat:** the reply above. No code changes. No handoff file unless they ask for `/handoff`.
