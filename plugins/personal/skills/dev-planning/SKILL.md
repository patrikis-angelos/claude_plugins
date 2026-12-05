---
name: dev-planning
description: Plan a new feature with the user and build its tech doc step by step. Use when the user wants to plan, scope or write a tech doc for a feature.
---

# Dev planning

Build a feature tech doc together with the user, one step at a time.

## Flow

1. Start by asking the user for a short overview of the feature: what it does, who it's for, and why it's needed. Ask nothing else until you have this.
2. Create the doc at `apatrikis/features/<feature_name>.md` with a title and an `## Overview` section written from the answer.
3. Fill in the rest of the doc a little at a time. After each step, show what you added and ask the next question. Never write the whole doc in one go.
4. Before writing, read the relevant code so the doc points to real endpoints, models, classes and patterns.
5. When the plan is clear enough, add the `## Action items` section (rules below) and keep it in sync as the plan changes.

## Writing rules (whole doc)

- Plain, easy-to-read language. Short sentences, no filler, no repetition.
- No confusing or invented terminology. Only use names that exist in the code or that the user used. Don't coin labels for things.
- Don't guess. If something is unknown or unclear, ask the user instead of filling it in.

## Action items section

- Place it right after the overview/verdict, before the detailed sections.
- It must make sense to someone who hasn't read the rest of the doc. Don't refer to other sections, options or terms defined elsewhere.
- Keep it technical: name endpoints, params, response fields, models, settings and classes. Don't include file paths or line numbers.
- Keep each item short and easy to understand. One idea per item.
- Only include things to do. No "no change needed", rejected alternatives or background.
- Group the items. Each group title is itself an action at a bigger scale, e.g. "Create endpoint `GET /v1/traveler/app_version_check`" or "Add a CRM page to manage app versions". Don't use topic labels like "Endpoint" or "Config".
- Use this format:

```markdown
## Action items

1. **Create endpoint `GET /v1/example`**
   - a. First concrete step.
   - b. Second concrete step.

2. **Add a CRM page to manage examples**
   - a. First concrete step.
   - b. Second concrete step.
```
