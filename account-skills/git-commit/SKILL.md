---
name: "git-commit"
description: "Create a git commit with a Conventional Commits message generated from the diff, with sensible staging. Use when asked to commit changes, create a commit, or '/commit'."
---

# Git Commit with Conventional Commits

Adapted from grok-skills (MIT, author Oleg Koval).

Analyze the actual diff to choose the type, scope and message.

## Format
```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

## Types
| Type | Purpose |
|---|---|
| feat | New feature |
| fix | Bug fix |
| docs | Documentation only |
| style | Formatting (no logic) |
| refactor | Neither feature nor fix |
| perf | Performance |
| test | Tests |
| build | Build system / dependencies |
| ci | CI config |
| chore | Maintenance |
| revert | Revert a commit |

Breaking changes: `feat!: ...` or a `BREAKING CHANGE: ...` footer.

## Workflow
1. **Analyze**
   ```bash
   git status --porcelain
   git diff --staged   # if something is staged
   git diff            # otherwise
   ```
2. **Stage** if needed: specific paths (`git add path/to/file`), grouping one logical change per commit. Never commit secrets (.env, credentials.json, private keys).
3. **Write the message**: type, scope (the module/area touched), and an imperative, present-tense description under 72 characters. Add a body for the why when it isn't obvious; reference issues (`Closes #123`).
4. **Commit**
   ```bash
   git commit -m "$(cat <<'EOF'
   <type>(<scope>): <description>

   <body>
   EOF
   )"
   ```

## Safety
- Never change git config.
- No destructive commands (--force, reset --hard) unless explicitly asked.
- Don't skip hooks (--no-verify) unless asked.
- Never force-push to main/master.
- If a hook fails, fix the issue and make a new commit rather than amending.