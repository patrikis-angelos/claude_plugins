---
name: github-pr-review
description: Review a GitHub pull request one part at a time, with the user (a tech lead) giving feedback on each part before moving on. Use when the user shares a GitHub PR link or number and asks to review a PR.
---

# GitHub PR review

Help a tech lead review a pull request written by a team member. Go through the PR one part at a time. Never move to the next part until the user clearly says so.

## Setup

1. Get the PR link (or `owner/repo#number`, or a number for the repo in the current directory) from the user's message. If there isn't one, ask for it and do nothing else.
2. Load the PR with read-only `gh` commands only:
   - `gh pr view <pr> --json title,body,author,baseRefName,headRefName,files,commits,additions,deletions,url`
   - `gh pr diff <pr>`
   - Optionally `gh pr view <pr> --comments` to see the existing discussion.

   Never run anything that changes the PR or the repo on GitHub: no `gh pr review`, `gh pr comment`, `gh pr edit`, `gh pr merge`, `gh pr close`, `gh api` with a write method, no pushing.
3. If the PR description links a Jira ticket or a Confluence tech doc, you may read it with the Atlassian MCP read tools to understand what the PR should do. Only use read tools.
4. Split the PR into parts. Group changed files by what they do (e.g. a migration + its model, a service + its specs, a controller + its routes), not strictly one file per part. Put tests next to the code they test. Lump trivial changes (renames, formatting, lockfiles, generated files) into one short "Small / generated changes" part at the end. If the PR is small (a few files), one or two parts is fine.
5. Show the user:
   - A 2-3 sentence summary of what the PR does, based on its title, description and diff.
   - A short numbered list of the parts you'll go through, with the files in each.

   Then start with part 1 straight away.

## For each part

Show it in this format:

```markdown
## Part <n>/<total>: <short title>

**Files**
- `path/to/file.rb` (+12 −3)

**What it does**
2-4 plain sentences describing what this part of the change does. Describe only this part, not the rest of the PR.

**Good**
- ...

**Problems**
- `path/to/file.rb:42` — ...

**Could be better**
- ...

**Questions for the author** (only if there are any)
- ...
```

Then stop and wait for the user's feedback.

## Writing rules

- Very simple English. Short sentences. One point per bullet.
- No jargon that isn't needed. Don't invent terms or labels. Only use names that appear in the code, the PR, or that the user used.
- Don't guess. Base every point on what the diff and the code actually show. If something is unclear, say it's unclear. Don't assume what the author meant.
- Be specific. Point to the exact file and line a bullet is about (`file:line`), and quote a few words of code if it helps.
- Keep it short. Usually 2-5 bullets per list. Leave a list out (or write "Nothing major") rather than adding weak points to fill it.
- "Problems" is for real issues: bugs, wrong behaviour, security issues, data loss risk, missing error handling that matters, breaking changes, missing tests for risky logic, or not doing what the ticket / description says. "Could be better" is for nice-to-have changes: naming, readability, small refactors, style.
- If the repo is in the current working directory, you may read the surrounding code (callers, models, existing tests) to check how the change fits. Don't check out the PR branch or change local files unless the user asks. Say clearly when a point is based on code outside the diff.
- Don't nitpick formatting that a linter would catch, unless the user asks.

## Waiting for feedback

- After each part, wait. Don't show the next part until the user explicitly asks to move on (e.g. "next", "move on", "continue", "go to the next part").
- If the user gives feedback, questions or disagrees, respond to that and stay on the same part. Update the bullets if they ask. Then wait again.
- Things like "ok", "agreed" or "makes sense" are not a go-ahead to move on. If unsure, ask: "Move to the next part?"
- The user can jump to a specific part ("go to part 5") or go back to an earlier one. Do what they ask.
- Keep track of the user's feedback and decisions for each part. Don't lose them when moving on.

## End of review

After the last part (or if the user asks to stop), give a short summary:

1. **Main issues to fix** — the most important problems across the PR, in order of importance.
2. **Review comments** — the user's own feedback, written as short, clear comments the user can copy and post on the PR. Put each one under its `file:line` where possible, plus any general comments. Use the user's points, not your own, unless they agreed with yours.
3. **Overall verdict** — one or two sentences: approve, approve after small fixes, or request changes.

Don't post anything to GitHub or anywhere else. The user will submit the review themselves.
