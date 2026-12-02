---
name: "guided-skill-demo"
description: "Use when the user wants a hands-on, step-by-step walkthrough of a skill, workflow or tool, with the agent doing each step alongside them and checking in."
---

# Guided Skill Demo

A live walkthrough where you actually do the work, one step at a time, and the user follows, asks questions and steers. It is not a narrated pretend run.

## Before step 1: setup check

- Find out what device the user is on (check memory first). On a phone: give tap paths, avoid steps that need a laptop, and keep each message to one screen.
- List what the demo needs (accounts, files, tools) and confirm what they have.
- Pick a sample input. Use a real one from the user if possible, otherwise a small realistic example.
- Create a task list with one item per step so they can see progress.

## Each step (one per message)

```
Step N of M: <short title>
Why: <one line>
I'm doing: <the action, then actually run it>
You do: <tap/type instructions, or "nothing, just watch">
You should see: <expected result>
Check: <one short question, or "say next">
```

- Wait for the user before moving on, unless they say "run the rest".
- Accept these controls at any point: **next**, **skip**, **explain more**, **go back**, **run the rest**, **stop**.
- If a step fails, show the real error and the fix. Recovering from errors is part of the lesson.
- Never claim a step worked unless you saw it work.

## Finish

1. Recap in 3 lines what was produced, and deliver the file or artifact.
2. Give a reusable prompt they can paste next time to run the whole thing in one go.
3. List the 2-3 most common mistakes.
4. Offer to save the walkthrough as a doc they can follow on their own later.