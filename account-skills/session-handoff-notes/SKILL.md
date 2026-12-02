---
name: "session-handoff-notes"
description: "Use for multi-session or long-running work (projects spanning chats, days or context resets): keep a progress log and task list in the repo, start each session by reading them, end by updating them."
---

# Session Handoff Notes

Each new session starts with no memory of the last one — like an engineer arriving for a shift with no handoff. Fix it by keeping the memory **in files**, not in the conversation.

## Where the notes live

In the project repo, committed with the work, because that's what the next session will have:

```
PROGRESS.md      # dated log of what each session did and left open
tasks.json       # the task list with status (JSON: agents edit it more carefully than prose)
init.sh          # optional: how to set up / run / smoke-test the project
```

Cloud sessions don't share a filesystem, so an uncommitted note is a lost note: **commit and push the notes**, or they don't exist for the next session. No repo? Ask the user where notes should live (a doc, a gist) rather than keeping them only in chat.

## First session on a project (setup)

1. Write `tasks.json` from the request — every concrete deliverable as a task:
```json
{
  "goal": "One-sentence project goal",
  "tasks": [
    {"id": 1, "title": "User can sign up with email", "status": "todo", "verify": "signup test passes; manual check in browser"},
    {"id": 2, "title": "...", "status": "todo", "verify": "..."}
  ]
}
```
   Status is one of `todo`, `doing`, `done`, `blocked`. Every task has a `verify` line saying how you'll know it works.
2. Write `init.sh` if the project needs setup or a server to run, ending with a quick smoke test.
3. Start `PROGRESS.md` with the goal and a first entry.
4. Commit: `chore: add handoff notes`.

## Start of every session (orient before working)

1. `git log --oneline -15` and `git status`
2. Read `PROGRESS.md` (latest entries first) and `tasks.json`
3. Run `init.sh` / the test suite — confirm the project actually works before adding to it. If it's broken, fixing that is the first task.
4. Pick **one** task: the highest-priority `todo`, or continue a `doing`. Mark it `doing`.

## During the session

- Work on that one task until it meets its `verify` line. If verification-before-completion is available, follow it.
- Don't mark a task `done` on the basis of code written — only on verification run.
- Found new work? Add it to `tasks.json` as `todo`; don't start it.
- Stuck on something only the user can answer? Mark `blocked` with the question, move to another task.

## End of every session (leave a clean handoff)

1. Leave the code working: tests pass, nothing half-applied. If you must stop mid-task, say exactly where in the log.
2. Update `tasks.json` statuses.
3. Append to `PROGRESS.md`:
```markdown
## 2026-11-26 — Session N
- Done: #3 password reset (verified: reset test passes, email link works)
- In progress: #4 — API route written, UI not started
- Decisions: chose Postgres over SQLite because <reason>
- Gotchas: test DB must be reset before running e2e (`make reset-db`)
- Next: finish #4 UI, then #5
- Blocked: #7 needs the user's API key choice
```
4. Commit code and notes together with a descriptive message, and push.

## Rules

- One task per session, finished and verified, beats three half-done.
- The log records facts and decisions, not narration. Future you needs: what's done, what's not, why, and what bites.
- Never delete or rewrite old log entries; append. Mark wrong ones as corrected.
- Never rewrite `tasks.json` wholesale: change statuses and append tasks; don't drop tasks silently. Removing one needs the user's say-so.
- Keep `PROGRESS.md` readable: when it passes a few hundred lines, roll older entries into a short dated summary at the top.

## Red flags

- Starting to code before reading the notes and running the tests
- "Done" without a verify step
- Ending a session with uncommitted notes
- Several tasks `doing` at once
- A log entry like "worked on stuff"