---
name: "skill-builder"
description: "Build, review or fix a skill folder (SKILL.md plus frontmatter) using Anthropic's skill-building guide. Use when asked to create a skill, write a SKILL.md, or debug triggering."
---

# Skill Builder

Build skills that trigger reliably and get followed. Based on The Complete Guide to Building Skills for Claude (Jan 2026).

## Critical rules (check every time)
- File is named exactly `SKILL.md` (case-sensitive).
- Folder and `name` are kebab-case: no spaces, capitals or underscores. `name` matches the folder.
- `name` must not contain "claude" or "anthropic".
- Frontmatter sits between `---` delimiters. No `<` or `>` anywhere in it.
- `description` is under 1024 characters and says BOTH what the skill does AND when to use it.
- No README.md inside the skill folder. Docs go in SKILL.md or `references/`.

## Workflow

### Step 1: Define use cases
Get 2-3 concrete use cases from the user. For each one: the trigger phrase, the steps, the tools needed (built-in or MCP) and the result. If the user is vague, ask about these points before you write anything.

Pick a category:
1. Document or asset creation: style guides, templates, quality checklists.
2. Workflow automation: ordered steps with validation gates.
3. MCP enhancement: sequenced tool calls, domain expertise, handling of MCP errors.

### Step 2: Plan the folder
```
skill-name/
├── SKILL.md       # required
├── scripts/       # optional: code that runs
├── references/    # optional: docs loaded when needed
└── assets/        # optional: templates, fonts, icons
```
Use progressive disclosure. Frontmatter is always loaded, the SKILL.md body loads when the skill is relevant, and files in `references/` load only when needed. Keep SKILL.md under about 5,000 words.

### Step 3: Write the description
Formula: [What it does] + [When to use it] + [Key capabilities].
- Include phrases users would actually say, and file types where relevant.
- If there's a risk of over-triggering, add "Do NOT use for X (use Y instead)".
- Bad: "Helps with projects." Good: "Manages Linear sprint planning and ticket creation. Use when user mentions 'sprint', 'Linear tasks', or asks to 'create tickets'."

### Step 4: Write the body
Template:
```
# Skill Name
## Instructions
### Step 1: ...   (concrete commands, expected output)
## Examples
User says: "..."  Actions: ...  Result: ...
## Troubleshooting
Error: ...  Cause: ...  Solution: ...
```
- Be specific: write "Run `python scripts/validate.py --input {file}`", not "validate the data".
- Put critical instructions at the top under `## Critical`. Use bullet points and numbered lists.
- Point to bundled files by path and say when to read them.
- For validation that must not fail, bundle a script, because code behaves the same every time.

Patterns to choose from: sequential orchestration (ordered steps, dependencies, rollback); multi-MCP coordination (separate phases, pass data between them); iterative refinement (validate, fix, repeat until good enough); context-aware tool selection (a decision tree that explains the choice); domain intelligence (compliance checks before action, plus an audit trail).

Optional frontmatter fields: `license`, `compatibility` (1-500 characters), `allowed-tools`, `metadata` (author, version, mcp-server).

### Step 5: Propose tests
Give the user:
- Trigger tests: 3+ obvious queries, 3+ paraphrased queries, and 3+ unrelated queries that should NOT trigger the skill.
- Functional tests: Given / When / Then cases, including edge cases and error cases.
- A baseline comparison: messages, failed calls and tokens, with and without the skill.

### Step 6: Final check
Go through the critical rules again, then confirm that the skill has examples, error handling and clearly linked references.

## Reviewing or debugging an existing skill
- Upload error "Could not find SKILL.md": the file name is wrong.
- "Invalid frontmatter": a delimiter is missing or a quote isn't closed.
- "Invalid skill name": the name has spaces or capitals.
- Never triggers: the description is too generic or has no trigger phrases or file types. Ask "When would you use the X skill?" and compare the answer with the description.
- Triggers too often: add negative triggers, narrow the scope, be more specific.
- Loads but isn't followed: shorten the instructions, move critical points to the top, replace vague words with explicit checks, move bulk content to `references/`.
- MCP calls fail: check the connection, auth and exact tool names (they're case-sensitive), and test the MCP without the skill.
- Slow or degraded: SKILL.md is too large, or too many skills (20-50+) are enabled at once.

## Iterate on a single task first
Before you generalize, get one hard task working end to end in conversation. Then turn the approach that worked into the skill.