# astack settings

The skills are generic. Your team's rules live in your own global
`CLAUDE.md` or `AGENTS.md`, under a `## astack settings` heading, so you can
update the skills without losing them. Skills read that section first. A key
you leave out falls back to the default shown.

| Key | What it decides | Default |
|---|---|---|
| `review_bots` | Bots whose review on the head commit gates "ready" (login substrings). Passed to `pr-wait --bots`. | `greptile, macroscope` |
| `review_request` | How to ask the gating reviewer for a review (a PR comment, a chat message). | none: wait for it to run on its own |
| `reviewer_reask` | Minutes with no review on the head before asking again. | `60` |
| `auto_merge` | When `babysit-pr` may merge without being told: `never`, or `approved-and-green`. `ask_first` still wins. | `never` |
| `merge_method` | `merge`, `squash` or `rebase`. | the repo's normal method |
| `merge_windows` | Paths that may merge only at certain hours (UTC). | none |
| `ask_first` | Changes that always wait for the user's typed go, even under `full-send`. | prod deploys, data deletion |
| `draft_first` | Open PRs as drafts and mark them ready when done. | `false` |
| `pr_first_line` | Line that opens every PR description. | none |
| `tracker` | Where work is tracked and how an item is closed. | none |
| `knowledge_base` | Where decisions and lessons are written after a milestone. | none |
| `source_thread` | What to do in the chat thread a task started from. | nothing |
| `report_style` | How results are reported to you. | short, recommendation first |

## Example

```markdown
## astack settings
- review_bots: my-review-app
- review_request: PR comment "@my-review-app review"
- reviewer_reask: 60
- auto_merge: approved-and-green
- merge_method: merge
- merge_windows: services/dialer/** only 02:00-12:00 UTC
- ask_first: migrations, prod deploys, prod data writes, infra, feature-flag rollouts, money
- pr_first_line: "@me · <link to the thread this came from>"
- tracker: Linear. Every PR links an issue. Close only with a "Proof:" comment from prod data, not on merge.
- knowledge_base: write decisions and lessons to my notes tool at each milestone, not to session memory
- source_thread: if the task started from a Slack link, reply there with the status and react with a check mark when resolved
- report_style: plain English, short, one numbered "what needs me" list with a recommendation on each
```

Reading code, CI, issues, chat and read-only data never needs permission in
any astack skill. Put anything that must always be asked in `ask_first`.
