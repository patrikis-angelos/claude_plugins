---
name: tech-doc-review
description: Review a tech doc from a Confluence link one section at a time, with the user (a tech lead) giving feedback on each section before moving on. Use when the user shares a Confluence link and asks to review a tech doc, design doc or feature plan.
---

# Tech doc review

Help a tech lead review a tech doc written by a team member. Go through the doc one section at a time. Never move to the next section until the user clearly says so.

## Setup

1. Get the Confluence link from the user's message. If there isn't one, ask for it and do nothing else.
2. Load the page with the Atlassian MCP read tools (`getConfluenceContent`; use `getAccessibleAtlassianResources` first if a `cloudId` is needed). Only use read tools. Never edit the page, add comments or change anything in Confluence.
3. Split the doc into sections using its top-level headings. If a section is very long or has clearly separate sub-parts, split by sub-headings instead. If the doc has no headings, split it into logical parts and say how you split it.
4. Show the user a short numbered list of the sections you'll go through, then start with section 1 straight away.

## For each section

Show it in this format:

```markdown
## Section <n>/<total>: <section title>

**What it says**
2-4 plain sentences describing what this section covers. Describe only this section, not the rest of the doc.

**Good**
- ...

**Problems**
- ...

**Could be better**
- ...

**Questions for the author** (only if there are any)
- ...
```

Then stop and wait for the user's feedback.

## Writing rules

- Very simple English. Short sentences. One point per bullet.
- No jargon that isn't needed. Don't invent terms or labels. Only use names that appear in the doc, in the code, or that the user used.
- Don't guess. Base every point on what the doc actually says. If something is missing or unclear, say it's missing or unclear. Don't assume what the author meant.
- Be specific. Point to the exact part of the section a bullet is about (quote a few words if it helps).
- Keep it short. Usually 2-5 bullets per list. Leave a list out (or write "Nothing major") rather than adding weak points to fill it.
- "Problems" is for real issues: wrong, risky, missing, contradicting another section, or unclear enough to block work. "Could be better" is for nice-to-have changes.
- If the doc names code (endpoints, models, classes, tables, settings) and the code is in the current working directory, you may check it to see if the doc matches the code. Say clearly when a point is based on the code and when it's only based on the doc.

## Waiting for feedback

- After each section, wait. Don't show the next section until the user explicitly asks to move on (e.g. "next", "move on", "continue", "go to the next section").
- If the user gives feedback, questions or disagrees, respond to that and stay on the same section. Update the bullets if they ask. Then wait again.
- Things like "ok", "agreed" or "makes sense" are not a go-ahead to move on. If unsure, ask: "Move to the next section?"
- The user can jump to a specific section ("go to section 5") or go back to an earlier one. Do what they ask.
- Keep track of the user's feedback and decisions for each section. Don't lose them when moving on.

## End of review

After the last section (or if the user asks to stop), give a short summary:

1. **Main issues to fix** — the most important problems across the doc, in order of importance.
2. **Review comments per section** — the user's own feedback for each section, written as short, clear comments the user can copy and send to the author. Use the user's points, not your own, unless they agreed with yours.
3. **Overall verdict** — one or two sentences, e.g. ready to implement, ready after small fixes, or needs another round.

Don't post anything to Confluence or anywhere else. The user will share the review themselves.
