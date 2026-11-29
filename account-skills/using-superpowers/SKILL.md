---
name: "using-superpowers"
description: "Use at the start of any task or conversation: check which skills apply and load them before responding, including before asking clarifying questions."
---

# Using Skills

Adapted from obra/superpowers (MIT, Jesse Vincent and contributors).

**Exception:** if you were dispatched as a subagent for one specific task, skip this skill and do the task.

## The Rule

Before any response or action, including a clarifying question, check the skill list for skills that fit, and load each one with the Skill tool. If a loaded skill turns out not to fit, set it aside. Checking costs seconds; skipping a skill that applied costs the whole task.

## How

1. Scan the available skills for any whose description matches the task.
2. Say in one line which skill you're using and why.
3. Follow it closely. If it has a checklist, make one task-list item per checklist step.

## Priority

- **Process skills first** (brainstorming, systematic-debugging, the blind- thinking checks), then **implementation skills** (test-driven-development, xlsx, and so on).
- Starting something new: brainstorming before any plan.
- About to claim done: verification-before-completion.
- Stating confidence: blind-calibration.

## Red flags

| Thought | Why it's wrong |
|---|---|
| "This is just a simple question" | Simple questions still have skills (calibration, curse-of-knowledge) |
| "I already know how to do this" | The skill holds lessons from failures you don't remember |
| "Let me ask a question first" | Load the skill first; it may answer or sharpen the question |
| "Loading it slows me down" | Seconds now against redoing the work later |
| "I'll check skills after I start" | By then the approach is already set |

## Precedence

The user's direct instructions and their own config files (CLAUDE.md, AGENTS.md, saved preferences) come before skills. Skills come before your default habits.