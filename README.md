# astack

Agent skills for taking a change from idea to merged PR. A fork of
[Theo Browne's tstack](https://github.com/t3dotgg/tstack), packaged as a Claude
Code plugin and tuned through a settings block in your own `CLAUDE.md`. They
work in Claude Code and Codex. Some use [T3 Code](https://github.com/pingdotgg/t3code)
features when they are available and fall back to native tools when they are
not.
## Skills

| Skill | Say | What it does |
|---|---|---|
| `full-send` | "full send" | Takes a change to a merged PR with nobody watching: proves it, reviews it, files it, babysits it, merges it. |
| `full-stop` | "full stop" | Same as `full-send`, but stops when the PR is ready for you to merge. |
| `model-council` | "model council" | Gets review from three models from different providers, and loops until they agree. |
| `sol-loop` | "sol loop" | Reviews a change with GPT Sol in a loop until both agents agree. |
| `file-pr` | "file a PR" | Files a short PR that leads with the problem, not an inventory of changes. |
| `takeover` | "take over" | Finishes someone else's PR, branch, or agent thread, and keeps their credit. |
| `babysit-pr` | "babysit" | Watches a PR through CI and review bots, and fixes the real findings. |
| `modernize` | "modernize" | Rebases an old PR and decides if it should still exist. |
| `catch-up` | "catch up" | Gets you back into an old thread: drops and cleans up obsolete work, or modernizes it and summarizes where it stands. |
| `leaving-pr-comments` | (automatic) | Formats comments that an agent posts on your behalf. |
| `close-the-loop` | "close the loop" | After a merge: updates the tracker, replies in the thread the work came from, writes lessons down, cleans up. |
| `what-needs-me` | "what needs me" | One numbered list of what waits on you, checked against live state, with a recommendation on each. |
| `flow-map` | "flow map" | Draws a system or project as one page: a lane per owner, arrows between steps, and a color for how far each step has got. |
| `deslop-ui` | "deslop" (also automatic on UI work) | Removes AI slop from UI: less text, fewer borders, better layout. |

Some skills call others. Install the ones they need too:

- `full-send` uses `sol-loop`, `file-pr`, `babysit-pr`, and `close-the-loop`.
- `full-stop` uses `full-send`.
- `takeover` uses `modernize`, `file-pr`, `babysit-pr`, `close-the-loop`, and `leaving-pr-comments`.
- `file-pr`, `babysit-pr`, `modernize`, and `catch-up` use `leaving-pr-comments`.

## Install

As a Claude Code plugin (all skills, kept up to date):

```bash
claude plugin marketplace add anunay-orbital/astack
claude plugin install astack@anunay-astack
```

In a session, the same is `/plugin marketplace add anunay-orbital/astack`
then `/plugin install astack@anunay-astack`. Plugin skills are namespaced, for
example `/astack:full-send`. Update with `claude plugin marketplace update
anunay-astack`.

Or copy the skills by hand:

```bash
git clone https://github.com/anunay-orbital/astack
cp -R astack/skills/* ~/.claude/skills/   # Claude Code
cp -R astack/skills/* ~/.codex/skills/    # Codex
```

## Requirements

- An authenticated [GitHub CLI](https://cli.github.com) (`gh`).
- `python3` for `babysit-pr`'s `pr-wait` script.
- `council` and `sol-loop` need subagents on other providers' models. T3 Code
  does this with `delegate_task`. Otherwise you need a harness that can run
  those models.

## Make them yours

These are starting points. Put your team's rules (which review bot gates a
merge, merge method and windows, what always needs your go, where work is
tracked) in a `## astack settings` block in your `CLAUDE.md` or `AGENTS.md`.
The skills read it first. [SETTINGS.md](SETTINGS.md) lists the keys and an
example. Keep company details there, not in this public repo.

## License

[MIT](LICENSE), except `deslop-ui`, which is copied unchanged from
[gwevans/skills](https://github.com/gwevans/skills/tree/bccaa78faec6bbc4ea8eb2b726323bed6b570739/skills/deslop-ui)
and belongs to its author. That repo has no license file.
