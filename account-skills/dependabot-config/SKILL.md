---
name: "dependabot-config"
description: "Set up or customize Dependabot configuration for automated dependency updates. Use when adding dependabot.yml, configuring package ecosystems, schedules, or cooldowns, or adapting the TheAlgorithms/Java dependabot.yml."
---

# Dependabot Config — Automated Dependency Updates

Use this skill to create or adapt `.github/dependabot.yml` for keeping dependencies current.

## When to Use
- User asks to enable Dependabot
- Customize ecosystems (Maven, GitHub Actions, Docker, etc.), schedules, or cooldowns
- Review or update an existing dependabot.yml
- Adapt the reference config from TheAlgorithms/Java

## Reference file
`TheAlgorithms/Java` → `.github/dependabot.yml`. Fetch the live file before adapting (`gh api repos/TheAlgorithms/Java/contents/.github/dependabot.yml` or WebFetch on the raw URL).

## Workflow
1. Check if `.github/dependabot.yml` already exists.
2. If creating new: copy the reference and adjust:
   - `package-ecosystem` entries (maven, github-actions, docker, npm, etc.)
   - `directory` for each ecosystem
   - `schedule.interval` (daily, weekly, monthly)
   - `cooldown.default-days` to avoid noisy PRs
3. Place the file at `.github/dependabot.yml`.
4. Dependabot will open PRs automatically according to the schedule.

## Key Points from Reference Config
- Version 2 format
- Docker: weekly, 7-day cooldown
- GitHub Actions: daily, 7-day cooldown (scoped to `/.github/workflows/`)
- Maven: daily, 7-day cooldown (root directory)

## Customization Notes
- Add or remove ecosystems as needed.
- Tighten or loosen schedules and cooldowns.
- Add `groups`, `ignore`, `labels`, or `reviewers` for finer control.
- The reference file in the repo ends with a literal `...`; the shown entries are the complete intent.

## Related
For security scanning of the resulting code see `codeql-java`. For CI that consumes the updated dependencies see `java-maven-ci`.