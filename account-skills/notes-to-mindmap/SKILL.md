---
name: "notes-to-mindmap"
description: "Turn messy notes, voice dumps, transcripts or articles into a Mermaid mind map with clustered themes, open questions and next actions."
---

# Notes to Mindmap

Turn messy brain dumps, voice transcripts, articles, or scattered notes into a clean visual mind map and structured outline, giving an instant "rough notes to whiteboard" view without a separate diagramming app.

## When to use

- Turning a rough brain dump, voice note, or meeting transcript into an organized map
- Visualising the structure of an article, book chapter, or research topic
- Breaking a big goal or messy project into clear themes, branches, and next actions

Don't use for linear step-by-step procedures (use `one-pager-and-sop-builder` in SOP mode or a checklist) or precise technical architecture diagrams (use a dedicated diagramming tool).

## Workflow

### 1. Cluster the raw input
- Read the notes and pull out **1 central topic** (short, 2–5 words).
- Group related points into **3 to 6 top-level branches**. Avoid 10+ tiny top-level branches; merge overlapping ones.
- Under each branch, keep **2 to 5 concise leaf nodes** (max ~6 words per node so the map stays readable on a phone screen).
- Separate **ideas/facts** from **open questions** and **next actions**. Put actions or open questions in their own branch if there are more than two.

### 2. Render the visual mind map
Output a clean fenced `mermaid` `mindmap` block:

```mermaid
mindmap
  root((Central Topic))
    Theme 1
      Key point A
      Key point B
    Theme 2
      Key point C
      Key point D
    Open Questions
      Question 1
    Next Actions
      Concrete step 1
```

Rules for clean Mermaid mindmaps:
- Avoid unescaped parentheses, brackets, or colons inside node labels (they can break Mermaid parsing).
- Keep depth to **3 levels max** (Root → Theme → Leaf) unless the user asks for a deep dive.

### 3. Add a compact scannable outline
Below the diagram, give a tight bulleted outline matching the exact same branches, adding 1 short phrase of context only where a node label alone would lose important detail.

### 4. Offer the natural next conversion
End with one line offering to turn any single branch into:
- a one-pager or action plan,
- Cornell study notes, or
- a deeper sub-map.

## Habits
- Preserve the user's real ideas and wording. Never invent facts that weren't in their notes.
- Flag duplicates or contradictions in the raw notes under **Open Questions** rather than silently dropping them.
- Keep the default output compact enough to read comfortably on a phone.