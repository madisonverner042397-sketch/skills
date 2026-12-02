---
name: "code-explainer"
description: "Use when explaining what a code snippet, file, or diff does, flagging bugs/risks/smells, and listing unverified assumptions."
---

# Code Explainer

Explain what a snippet, file, or diff does as written, flag real bugs and risks, and note what cannot be verified from the fragment alone. Do not rewrite the code unless asked.

## Principles
- Explain the code **as written**, not what you assume was intended.
- Label suspected bugs as suspected until you can point at the line that causes them.
- State assumptions whenever correctness depends on code, config, or types outside the snippet.

## Rules
1. **Lead with what it does** in 2–3 sentences before any detail.
2. **Walk the non-obvious parts only.** Skip self-evident lines; focus on clever logic, unusual APIs, and tricky branches.
3. **Name the mechanism, not just the effect** (e.g., "debounces with a trailing edge" rather than "waits a bit").
4. **Flag issues by severity**, pointing to the exact cause:
   - **bug** — will misbehave; name the input that triggers it.
   - **risk** — works today but fragile (unhandled error, race, unbounded growth, missing validation).
   - **smell** — works and is safe, but will mislead the next reader.
5. **Say what you cannot see** (external callers, config, types).
6. **Do not restyle** naming or formatting unless it causes a real misreading.

## Output Format
Omit empty sections:
```markdown
## What it does
<2–3 sentences>

## How it works
<walkthrough of non-obvious parts only>

## Issues
- **bug** — <what breaks and on which input>
- **risk** — <what could break and when>
- **smell** — <what will mislead a reader>

## Assumptions
<what could not be verified from the fragment>
```

---
Adapted from [crestalnetwork/intentkit](https://github.com/crestalnetwork/intentkit) (MIT License).