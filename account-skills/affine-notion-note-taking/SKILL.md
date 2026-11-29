---
name: "affine-notion-note-taking"
description: "Capture and organize notes clearly in AFFiNE or Notion: a capture template, cleanup into a structured note, tags and links, ready-to-paste Markdown. Use for taking or tidying notes."
---

# Note-Taking in AFFiNE or Notion

Turn raw input (typed thoughts, a voice dump, a pasted article, meeting scraps) into a clean note the user can paste into AFFiNE or Notion.

## Ask only if it changes the result
- Which app (AFFiNE, Notion, or either)? Default: plain Markdown that pastes into both.
- What is the note for (reference, action, study)? Default: infer from content.

## Note structure
```markdown
# <Specific title: topic + context, e.g. "Lease renewal call with landlord, Nov 2026">
Date: YYYY-MM-DD · Source: <where it came from> · Tags: #tag1 #tag2

## Summary
2-3 sentences: the point of this note.

## Key points
- One idea per bullet, in the source's order or grouped by theme

## Actions
- [ ] Verb-first task (owner, due date if known)

## Questions / follow-ups
- Open item

## Related
- Links to other notes
```
Drop empty sections rather than padding them.

## Cleanup rules
- Keep the user's facts and wording where it matters; remove filler and repetition.
- Split notes that cover two unrelated topics.
- Never invent dates, numbers, names or decisions; mark gaps as `[?]`.
- Pull every action into **Actions** so tasks don't hide in prose.

## Putting it in the app
- **AFFiNE:** create a doc and paste the Markdown (headings, lists and checkboxes convert). Add tags in the doc's info panel; link related docs by typing `@` and the doc name. For a daily log, use the Journal if your version has it.
- **Notion:** create a page and paste; Markdown converts on paste. Link pages with `@` or `[[`. If notes live in a Notes database, put Date, Source and Tags in properties instead of the body.

## Check before handing over
- Title is specific enough to find later by search.
- Summary makes sense without reading the rest.
- Every action has a verb; unknowns are marked, not guessed.