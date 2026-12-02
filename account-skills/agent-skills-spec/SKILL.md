---
name: "agent-skills-spec"
description: "Create, review or validate a skill folder and SKILL.md against the open Agent Skills spec (agentskills.io), or edit that site's Mintlify docs source."
---

# Agent Skills Specification

Reference for the open Agent Skills format (originally developed by Anthropic, now an open standard). Adapted from the agentskills.io documentation, licensed CC BY 4.0 — https://github.com/agentskills/agentskills. Modified (condensed) from the original.

## What a skill is

A folder containing a `SKILL.md` file (YAML frontmatter + Markdown instructions), optionally bundling scripts, references and assets. Agents load skills by progressive disclosure:

1. **Discovery** — only `name` + `description` load at startup (~100 tokens per skill).
2. **Activation** — when a task matches the description, the full `SKILL.md` body loads (keep under ~5000 tokens).
3. **Execution** — the agent follows the instructions, loading bundled files only as needed.

## Directory structure

```
skill-name/
├── SKILL.md          # Required: metadata + instructions
├── scripts/          # Optional: executable code
├── references/       # Optional: documentation loaded on demand
├── assets/           # Optional: templates, images, data files
└── ...               # Any other files
```

## Frontmatter fields

| Field | Required | Constraints |
|---|---|---|
| `name` | Yes | 1–64 chars; lowercase `a-z`, `0-9`, hyphens only; no leading/trailing hyphen; no `--`; must match the parent folder name |
| `description` | Yes | 1–1024 chars, non-empty; says what the skill does AND when to use it, with trigger keywords |
| `license` | No | Short license name or a reference to a bundled license file |
| `compatibility` | No | 1–500 chars; only if there are real environment requirements (product, packages, network) |
| `metadata` | No | Map of string keys to string values (e.g. `author`, `version: "1.0"`); use distinctive key names |
| `allowed-tools` | No | Experimental; space-separated pre-approved tools, e.g. `Bash(git:*) Bash(jq:*) Read` |

Minimal valid file:

```markdown
---
name: skill-name
description: What this skill does and when to use it.
---
```

Name examples — valid: `pdf-processing`, `data-analysis`, `code-review`. Invalid: `PDF-Processing` (uppercase), `-pdf` (leading hyphen), `pdf--processing` (double hyphen).

Description — good: "Extracts text and tables from PDF files, fills PDF forms, and merges multiple PDFs. Use when working with PDF documents or when the user mentions PDFs, forms, or document extraction." Poor: "Helps with PDFs."

## Body content

No format restrictions. Recommended: step-by-step instructions, input/output examples, common edge cases. The whole body loads on activation, so:

- Keep `SKILL.md` under 500 lines; move detail into `references/`.
- Reference files with relative paths from the skill root (`references/REFERENCE.md`, `scripts/extract.py`).
- Keep references one level deep — avoid chains of files pointing to files.
- Keep each reference file focused and small.

## Optional directories

- `scripts/` — self-contained or with documented dependencies; helpful error messages; handle edge cases. Python, Bash and JavaScript are common; support depends on the agent.
- `references/` — e.g. `REFERENCE.md`, `FORMS.md`, domain files like `finance.md`.
- `assets/` — templates, diagrams, lookup tables, schemas.

## Reviewing a skill — checklist

1. `SKILL.md` exists at the folder root and starts with YAML frontmatter.
2. `name` passes every rule above and equals the folder name.
3. `description` is ≤1024 chars and states both what and when, with concrete keywords.
4. Optional fields, if present, meet their limits (`compatibility` ≤500; `metadata` values are strings — quote numbers like `"1.0"`).
5. Body ≤500 lines; long material split into referenced files one level deep.
6. All referenced paths exist and are relative.
7. If available, run the reference validator: `skills-ref validate ./my-skill` (from https://github.com/agentskills/agentskills/tree/main/skills-ref).

Report each failure with the rule it breaks and a corrected version.

## Editing the agentskills.io docs site

The site source is a Mintlify project (repo: github.com/agentskills/agentskills, docs folder).

- Config is `docs.json` (theme `mint`, grey palette, `/favicon.svg`, Discord banner, GitHub navbar link).
- Navigation pages: `home`, `specification`, `clients`; group "For skill creators" (`skill-creation/quickstart`, `best-practices`, `optimizing-descriptions`, `evaluating-skills`, `using-scripts`); group "For client implementors" (`client-implementation/adding-skills-support`). Redirects: `/integrate-skills` → `/client-implementation/adding-skills-support`, `/what-are-skills` → `/`.
- `home.mdx` and `clients.mdx` import `/snippets/clients.jsx`, `/snippets/LogoCarousel.jsx`, `/snippets/ClientShowcase.jsx` — those must exist for a build.
- `style.css` sets JetBrains Mono for code, styles h5/h6, adds automatic section numbering on any page containing an element with id `enable-section-numbers`, and defines the `.logo-carousel` scrolling animation (disabled under reduced motion).
- Preview locally with `npx mint dev` in the folder containing `docs.json` (http://localhost:3000). Pushing to the default branch deploys to production.
- Content is CC BY 4.0: keep attribution when reusing it.