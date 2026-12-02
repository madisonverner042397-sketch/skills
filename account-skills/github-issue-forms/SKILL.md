---
name: "github-issue-forms"
description: "Set up or customize GitHub issue form templates (YAML). Use when adding bug reports, feature requests, or other structured issue forms, or adapting the TheAlgorithms/Java bug_report.yml."
---

# GitHub Issue Forms — Structured Issue Templates

Use this skill to create or adapt YAML issue forms for GitHub repositories.

## When to Use
- User asks to add a bug report or feature request form
- Customize required fields, placeholders, or labels
- Review or update an existing `.github/ISSUE_TEMPLATE/*.yml`
- Adapt the reference bug report form from TheAlgorithms/Java

## Reference files
`TheAlgorithms/Java` → `.github/ISSUE_TEMPLATE/bug_report.yml`, `feature_request.yml`, `other.yml`, `config.yml`. Fetch the live files before adapting (`gh api repos/TheAlgorithms/Java/contents/.github/ISSUE_TEMPLATE/<file>` or WebFetch on the raw URLs).

## Workflow
1. Check if `.github/ISSUE_TEMPLATE/` already contains forms.
2. If creating new: copy the bug report reference and adjust:
   - `name`, `description`, `title`, `labels`
   - Form fields (`type: textarea`, `input`, `dropdown`, `checkboxes`, etc.)
   - `id`, `label`, `description`, `placeholder`, `validations.required`
3. Place the file in `.github/ISSUE_TEMPLATE/` (e.g. `bug_report.yml`).
4. Optionally add a `config.yml` to disable blank issues and provide contact links.

## Key Points from Reference Bug Report
- Title prefix `[BUG] <title>`
- Auto-applies the `bug` label
- Required fields: description, expected behavior
- Optional: steps to reproduce, screenshots, additional context

## Customization Notes
- Add more field types (dropdown for severity, checkboxes for environment, etc.).
- Change labels or add assignees if desired.
- Create parallel forms (e.g. `feature_request.yml`, a catch-all `other.yml`) following the same structure.
- The reference `config.yml` disables blank issues and links to the project's Discord; replace the links.

## Related
For PR/issue automation see `stale-issues-prs` and `close-stale-prs`.