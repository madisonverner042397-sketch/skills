---
name: "blind-johari-window"
description: "Use when assessing self-knowledge, team dynamics, strengths and weaknesses, 'how do others see this', or confidence about yourself formed without outside input (Johari Window)."
---

# Blind Johari Window

Joseph Luft and Harrington Ingham (1955): knowledge about a person, project or codebase splits on two axes, known/unknown to self and known/unknown to others:

| | Known to self | Unknown to self |
|---|---|---|
| **Known to others** | Open (Arena) | **Blind spot** |
| **Unknown to others** | Hidden (Facade) | Unknown |

**The Blind quadrant only shrinks one way: feedback from others.** Introspection can't move it. The Unknown quadrant shrinks only through new shared experience (trying things neither side has seen).

## When to use
- Self-assessments: "am I good at X", "is my code readable", "is this design clear"
- Team friction where each side is sure the other is the problem
- Any confidence about how one's work lands with others, formed without asking them

## Procedure
1. **Map all four quadrants** for the target, with at least one concrete entry each. An empty Blind quadrant means nobody was asked, not that it is empty.
2. **Name the feedback sources** that could shrink the Blind quadrant: the user, a reviewer, tests, analytics, a second model.
3. **Consult the cheapest source** before finalizing the assessment.
4. **For the Unknown quadrant,** name one experiment that would expose new territory.

## For an AI agent
"Others" means the user, tests, runtime output, logs, a second reviewer. Any claim about how output will be received (readable, clear, useful) sits in the Blind quadrant until an outside source confirms it.

## Common mistakes
- Filling Blind with guesses about what others think. That's the Open quadrant in disguise; Blind entries must come from others.
- Treating disclosure (shrinking Hidden) as the fix when the problem is Blind. Talking more is not learning more.
- Asking only people who share your context; they share your blind spots too (see `blind-curse-of-knowledge`).