---
name: "affine-notion-visual-organization"
description: "Structure information visually with canvases, cards and diagrams in AFFiNE or Notion: pick the right visual (canvas, board, gallery, flowchart) and lay it out. Use for organizing info visually."
---

# Visual Organization in AFFiNE or Notion

Pick the visual form that matches the shape of the information, then lay it out.

## Match the visual to the information
| The information is... | Use | AFFiNE | Notion |
|---|---|---|---|
| Items moving through stages | Board | Database Kanban view | Board view |
| A process or decision path | Flowchart | Mermaid block, or connectors in Edgeless | Mermaid code block |
| Ideas around a center | Mind map | Mermaid / Edgeless | Mermaid / toggles |
| Spatial or loose relationships | Canvas | Edgeless mode | Not available natively |
| Things you recognize by image | Gallery | Gallery view if your version has it | Gallery view |
| Events over time | Timeline | Mermaid `timeline` or `gantt` | Timeline view |
| Comparison | Table | Database Table view | Table |

## Layout principles
- One visual answers one question; state it as the title.
- Group related items and leave space between groups.
- Use color for one meaning only (e.g. status), with a small legend.
- Read order: left to right or top to bottom for sequences.
- Under ~30 items per view; split or filter beyond that.

## AFFiNE Edgeless specifics
- Same content works as a document (Page mode) and on the canvas (Edgeless mode).
- Use frames to group areas; frames can also serve as presentation slides.
- Embed existing docs as cards on the canvas instead of retyping them.
- Connectors between notes show relationships; label them when the relationship isn't obvious.

## Deliverables
Give the user what they can paste: Mermaid code (flowchart, mindmap, timeline, gantt), CSV for boards and galleries, or a layout plan for Edgeless ("left column: inputs; center: process; right: outputs; frame each").

## Rules
- Don't make a diagram when a short list is clearer.
- Validate Mermaid syntax before handing it over.