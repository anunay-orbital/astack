---
name: flow-map
description: Draw a system, project or process as one visual map - lanes for each owner, steps joined by arrows, a color for how far each step has got - so the user sees where it stands and what blocks it. Use when the user asks for a flow map, a visual tracker or whiteboard, "where are we overall", or to break something down visually, and to update a map made this way.
---

# Flow Map

One page that answers three questions at a glance: how does this work end to
end, how far along is each step, and what is in the way?

The picture comes first. Words are labels on it.

## 1. Check the evidence

Read the sources before drawing: the spec or plan, the code, open and merged
PRs, deploys, the tracker. Notes and earlier reports go stale, so check each
status against its live source.

- `live` means running in production, not merged. Check that the deploy
  finished.
- Say who it is live for. Something built but switched off gets `mark: 1`.
- "Not started" means you looked and found no branch, PR or code. Say where you
  looked. If you couldn't look, write "Not checked" in the step's note.
- When the plan and the code disagree, show the code and tell the user.

For something that isn't software, or has no progress to track, keep the same
map and rename the statuses to fit, such as Works, Slow, Broken.

## 2. Break it down

1. **Lanes** are who or what owns each step: apps, teams, people. Two to six.
   Put lanes that hand over to each other side by side.
2. **Rows** are the stages, in the order they happen, one word each: Submit,
   Review, Pay. Four to eight. Put changes, pauses and failures in rows after
   the main path.
3. **Steps** are one action by one owner, named with a verb: "Save the
   request". Aim for 10 to 25. If two parts of a step have different statuses,
   split it. If one missing piece covers several steps, show it on each one, so
   its size is visible.
4. **Wires** join each step to the next, in the same row or the next row down.
   Give a loop back a short note instead of a long arrow.
5. **Headline** is the finding, not the topic: "Customers can ask for a refund.
   Nobody can approve one yet."
6. **Next** is what unblocks the most, first, with an owner on each. At most
   five.
7. **Around the flow** holds related work that isn't a step.

## 3. Build it

Copy `assets/template.html` (beside this file) and edit only the `BOARD` block
at the top of its script. It explains each field. Also change the `<title>`
and the `claude:search` description. Replace all the sample data.

Leave the layout and colors alone unless the user asks. Each status keeps one
color, and every card also says its status in words.

## 4. Look at it

Open it in a browser about 1280px wide, 720px wide and at phone width. Fix
these before showing it:

- an arrow that runs through a card (reorder the lanes or split the row)
- text that is cut off, or a title longer than two lines
- a headline or "next" list that no longer matches the counts

## 5. Hand it over

Publish it as an artifact if you can, private to the user. Otherwise give them
the HTML file. A map names people and unfinished work, so don't put it anywhere
public.

Reply with the link, the one-sentence finding, the counts, and what needs the
user. Don't describe the page.

## Updating a map

Find the page the user already has and publish over it, so the link stays the
same. Check every status again, not only the one they mention. Then update
`asOf`, the headline and the next list along with the steps.
