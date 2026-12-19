---
name: close-the-loop
description: Finish the paperwork after a PR merges or a task resolves - tracker, the thread the work came from, and the knowledge base. Use after merging, when the user says "close the loop", or as the last step of full-send, takeover and catch-up.
---

# Close the Loop

Work is not done when the PR merges. It is done when everyone who asked can
see the result. Read the user's tstack settings first (`SETTINGS.md` at the
plugin root) and do only the steps they configure.

1. **Tracker:** Update the linked issue with what shipped (PR link) and
   whether it is live. Close it only when the settings' `tracker` bar is met,
   for example a proof comment from production data. If only part shipped, say
   what is left and keep it open or split the rest into a new issue.
2. **Source thread:** If the task started from a chat or issue link, reply in
   that same thread with the status: what changed, the PR, and whether it is
   live. Mark it resolved the way the settings say. Write it as the user and
   keep it to two or three sentences. If the settings don't allow this send,
   draft it in your report instead.
3. **Knowledge base:** Write the decisions, root cause and any lesson as short
   linked notes where the settings' `knowledge_base` says. One fact per note.
   Update an existing note rather than adding a duplicate.
4. **Clean up:** Delete branches and uploads you made only for proof (for
   example a screenshots branch). Stop processes this task started, by their
   recorded handle.

If a step fails because a tool or credential is broken, finish the others and
name the failed step in one line of the report. Never work around a missing
permission silently.
