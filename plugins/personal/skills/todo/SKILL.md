---
name: todo
description: Keep a personal todo list of short items, each with a title, priority, effort (estimated from the linked Jira/Confluence/GitHub item if not given) and an optional work item link, and suggest what to work on next. Use when the user runs /todo, or asks to see, add, remove or pick a todo.
argument-hint: "[add <title> [url] [p1] [30m] | remove <number or text> | edit <number> [p1] [30m] | next]"
---

# Todo

A short personal todo list kept in `~/.claude/personal-todos.md`.

## File format

One todo per line, nothing else in the file:

```
- [p1] [5m] <title> | <url>
- [p2] [~2h] <title>
```

- **Priority**: `p1`, `p2`, `p3`... Lower number = more important. Default is `p2`.
- **Effort** (always there): a duration like `5m`, `30m`, `2h`, `1d`. A leading `~` (e.g. `~30m`) means it's your estimate, not the user's.
- **Url** (optional).

Always keep the file sorted by priority (p1 first). Within the same priority, keep the order items were added. So the line order in the file is the numbered order the user sees.

If the file doesn't exist, the list is empty. Create the file the first time something is added.

## Commands

Read the arguments (`$ARGUMENTS`) and do one of the following.

### No arguments: list

Read the file and show the todos as a numbered list:

```
1. [p1 · 5m] Fix booking refund edge case — https://company.atlassian.net/browse/TRV-123
2. [p1 · 1d] Payments retry rework — https://company.atlassian.net/wiki/spaces/...
3. [p2 · ~10m] Reply to Nikos about deploy
```

If the list is empty, say "No pending todos." Nothing more.

### `add <title> [url] [pN] [effort]`

- Pick out from the words, in any order: a url (starts with `http`), a priority (`p1`, `p2`...), an effort (`5m`, `30m`, `2h`, `1d`...). Everything else is the title.
- If the user gives only a Jira key (like `TRV-123`) and no url, keep it in the title and look the issue up (see "Reading the work item"). Don't make up a url.
- If the user gives a url but no title, make the title from the work item's own title.
- Keep titles very short (around 3-8 words). If the given title is long, shorten it yourself and keep the meaning. Don't ask.
- No priority given: use `p2`.
- No effort given: estimate it yourself (see "Estimating effort"). Store it with a `~` (e.g. `~30m`). Don't ask.
- Every item must have an effort.
- Don't add duplicates (same url, or same title): if it's already there, say so.
- Insert it at the end of its priority group and write the file.
- Reply in one line, e.g. `Added: 2. [p1 · ~30m] Fix booking refund edge case (effort estimated, change with edit 2 1h)`. Leave out the bracket note if the user gave the effort.

### Reading the work item

When adding an item with a url or Jira key and no effort (or no title), read the work item first. Read-only only:

- **Jira** (url or key): `getJiraIssue`. Use summary, description, issue type, subtasks, linked issues, and the original estimate / time tracking if it's set.
- **Confluence**: `getConfluenceContent`. Note the doc's length and whether the task is to read/review it or to write it.
- **GitHub PR or issue**: read-only `gh` only, e.g. `gh pr view <url> --json title,body,additions,deletions,changedFiles` or `gh issue view <url> --json title,body`.
- **Any other url**: don't fetch it. Estimate from the title.

If a lookup fails or isn't allowed, don't retry more than once. Estimate from the title and carry on.

### Estimating effort

Round to one of `5m`, `15m`, `30m`, `1h`, `2h`, `4h`, `1d`, `2d`, `1w`. Rough guide:

- **Jira original estimate set**: use it.
- **Jira ticket**: judge from the description and scope (bug vs story, how many subtasks, acceptance criteria). Story points are not hours: only use them as a hint.
- **Confluence doc to review/read**: about 5 minutes per page of text (around 500 words), plus time for comments if it's a review. A short page ~15m, a long tech doc ~1h-2h.
- **Confluence doc to write**: much longer than reading: judge from what it needs to cover.
- **PR review**: by size: under ~50 changed lines ~15m, ~50-300 ~30m-1h, ~300-1000 ~2h, more ~4h+.
- **No link or nothing to read**: judge from the title. "reply", "approve", "send", "ping" are usually 5m-15m.

### `remove <number or text>` (also `done`, `rm`, `delete`)

- A number removes that item from the numbered list.
- Text removes the item whose title or url contains it (case-insensitive). If more than one matches, show the matches and ask which one. If none match, say so.
- Several numbers (e.g. `remove 2 4`) remove all of them.
- Reply in one line, e.g. `Removed: Fix booking refund edge case`, then show the updated list.

### `edit <number> [pN] [effort] [new title] [url]`

Change only the parts given. An effort given here is the user's, so store it without `~`. Re-sort the file if the priority changed. Reply in one line with the updated item.

### `next`

Suggest one todo to work on now.

1. **Main pick**: the first item in the list (highest priority, earliest added).
2. **Quick win**: the first item in the list with effort of 15 minutes or less (estimated `~` efforts count too).
3. If there is a quick win and it isn't the main pick, suggest the quick win first: it takes minutes and gets something off the list. Then say the main pick comes after.
4. Otherwise suggest the main pick.

If an old item has no effort (added before this rule), read its link and estimate it the same way as `add`, write the `~` effort to the file, and use it.

Reply short, e.g.:

```
Next: 4. [p3 · ~5m] Reply to Nikos about deploy — quick win, about 5 minutes (estimated).
Then: 1. [p1 · 1d] Payments retry rework — https://...
```

If the list is empty, say "No pending todos."

### Anything else

If the arguments aren't one of the above but clearly mean add (e.g. `/todo review PR 452 https://github.com/...`), treat them as `add`. If unclear, show the commands in one line and do nothing.

## Rules

- Only write to `~/.claude/personal-todos.md`.
- Jira, Confluence and GitHub are read-only for this skill: never create, edit, comment on, transition or review anything there.
- Don't fetch urls other than Jira, Confluence and GitHub. Never request staging, demo, production or other environment urls.
- Keep replies short. No extra commentary.
