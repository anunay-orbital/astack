---
name: what-needs-me
description: Tell the user what is waiting on them, as one numbered list they can answer by number. Use when the user asks "what needs me", "what's waiting on me", or at the end of a long unattended run.
---

# What Needs Me

The user should be able to answer the whole list in one message, by number.

## Before listing anything, check it yourself

Memory and old reports go stale. For each candidate item, read its live state
first: the PR (state, `merged_by`, reviews on the head, checks), the issue, the
thread, the config. Drop anything already done, merged, answered or no longer
true. Drop anything an astack skill or the settings already let you do: do it
instead. Never ask the user to check something you can read.

## Format

- First line: how many things need them, and the nearest deadline. Say so if
  nothing does.
- One numbered line per item: what it is, the one fact that decides it, and
  your recommendation. Include any earlier ruling of theirs that bears on it, so
  they don't need more context.
- Nearest deadline first. At most seven items; group the rest in one line.
- Plain words. No logs, no file:line, no tool names.

Example:

```
2 things need you, one before 17:30.

1. PR #412 adds a database migration. Reviewer approved, CI green. I recommend merging after 17:30, outside the busy window. Reply "1 go".
2. Issue ENG-88 looks fixed by PR #398 (merged Monday), but production still shows 3 timeouts a day. I recommend keeping it open one more week. Reply "2 keep" or "2 close".
```

When they answer, act on each number without asking again.
