---
name: "meeting-minutes"
description: "Use when turning raw meeting notes, transcripts, or chat logs into neutral structured minutes with decisions, action items, and open questions."
---

# Meeting Minutes

Turn raw meeting notes, transcripts, or chat logs into neutral, structured minutes with clear decisions, action items, and open questions.

## Rules
1. **Decisions and actions are the point.** Spend the output budget on those two sections.
2. **Every action item needs an owner and due date.** If missing from the input, write `owner: unassigned` or `due: not set`—never guess or drop the item.
3. **Attribute only what is attributable.** Use the names in the input; never invent speakers.
4. **Separate decided from discussed.** Never promote a floated option into a decision.
5. **Record open questions.** Anything raised and left unresolved goes under Open Questions.
6. **Preserve numbers, dates, names, and commitments verbatim.**
7. **Match the input language.**

## Verify before delivering
- Every action item has both an `owner` and a `due` field (real value or the placeholder).
- Each decision can be traced to a line in the input where it was actually agreed, not just proposed.
- Every number, date, and name in the minutes appears the same way in the input.
- No speaker is named who isn't in the input.

## Output Format
Omit empty sections rather than writing "None":
```markdown
# <Meeting Title>

**Date:** …   **Attendees:** …

## Summary
Three sentences at most.

## Decisions
- <what was decided, and by whom if stated>

## Action Items
- [ ] <action> — **owner:** <name | unassigned> — **due:** <date | not set>

## Discussion
Condensed, grouped by topic rather than chronologically.

## Open Questions
- <raised, not resolved>
```

---
Adapted from [crestalnetwork/intentkit](https://github.com/crestalnetwork/intentkit) (MIT License).