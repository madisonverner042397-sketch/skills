---
name: "github-repo-automation"
description: "Set up GitHub repo housekeeping: stale issue/PR cleanup, auto-closing failed PRs, Dependabot config, auto-generated DIRECTORY.md, and YAML issue forms, modeled on TheAlgorithms/Java."
---

# GitHub Repo Automation

Create or adapt repository housekeeping configs and workflows, using the public `TheAlgorithms/Java` repo's `.github/` directory as the reference. Covers: stale issues/PRs, closing PRs with failed checks, Dependabot, DIRECTORY.md generation, and issue forms.

## Getting the reference files
Fetch the live file from `TheAlgorithms/Java` before adapting (`gh api repos/TheAlgorithms/Java/contents/.github/<path>` or WebFetch on the raw URL). Paths are given per section. Prefer the action versions the live file pins over the ones noted here.

## General workflow
1. Check whether an equivalent workflow/config already exists in the target repo.
2. Fetch the reference, copy it in, and adjust per the notes below.
3. Keep top-level `permissions: contents: read`; grant `issues: write` / `pull-requests: write` only on the jobs that need them.
4. Pin action versions.

---

## 1. Stale issues and PRs — `.github/workflows/stale.yml`
**Use when:** auto-marking and closing inactive issues/PRs with `actions/stale`.

Reference shape:
- Daily schedule (00:00 UTC)
- `actions/stale@v11.0.0`
- `days-before-stale: 30`, `days-before-close: 7`
- Separate stale/close messages for issues vs PRs; messages point users to the project's Discord
- Exempt label: `dont-close`
- Job permissions: `issues: write`, `pull-requests: write`

Adjust: day thresholds, message text (replace community links), exempt labels.

## 2. Close stale PRs with failed checks — `.github/workflows/close-failed-prs.yml`
**Use when:** daily cleanup of old PRs whose checks are failing and that have no meaningful activity.

Reference shape:
- Triggers: daily schedule (03:00 UTC) + `workflow_dispatch`
- Single job using `actions/github-script@v9` with `GITHUB_TOKEN`
- Permissions: `contents: read`, `issues: write`, `pull-requests: write`
- Logic: lists open PRs sorted by update time; skips PRs newer than `cutoffDays` (default 14); ignores pure merge-from-main commits when judging activity; checks both check runs and workflow runs; closes only when checks exist, have failures, are fully completed, and there's no meaningful activity after the cutoff; comments before closing; handles pagination and per-PR errors

Adjust: `cutoffDays`, `mainBranches` (default `['main', 'master']`), the closing comment body.

## 3. Dependabot — `.github/dependabot.yml`
**Use when:** enabling automated dependency updates.

Reference shape (version 2):
- `docker`: weekly, 7-day cooldown
- `github-actions`: daily, 7-day cooldown, directory `/.github/workflows/`
- `maven`: daily, 7-day cooldown, root directory
- The upstream file ends with a literal `...`; the shown entries are the complete intent

Adjust: add/remove `package-ecosystem` entries (npm, pip, gradle, etc.), `directory`, `schedule.interval`, `cooldown.default-days`; add `groups`, `ignore`, `labels`, or `reviewers` for finer control. Cooldowns are the main lever against noisy PRs.

## 4. Auto-generated DIRECTORY.md — `.github/workflows/update-directorymd.yml`
**Use when:** keeping a markdown tree of source files up to date via PR.

Reference shape:
- Triggers: push to `master` + `workflow_dispatch`
- `DenizAltunkapan/directory-tree-generator@v2` scans `src` for `.java` files (extensions hidden) and writes `DIRECTORY.md`
- If changed, commits and opens a PR from branch `update-directory` via `peter-evans/create-pull-request@v8`
- Permissions: `contents: write`, `pull-requests: write`
- Checkout uses `persist-credentials: false`; PR creation needs a `REPO_SCOPED_TOKEN` secret (a PAT, since `GITHUB_TOKEN`-created PRs don't trigger other workflows)

Adjust: scanned `path` and `extensions`, whether to show extensions, token secret name, PR branch/title/body/base.

## 5. Issue forms — `.github/ISSUE_TEMPLATE/*.yml`
**Use when:** adding structured bug report / feature request / other issue forms.

Reference files: `bug_report.yml`, `feature_request.yml`, `other.yml`, `config.yml`.

Bug report shape:
- Title prefix `[BUG] <title>`, auto-label `bug`
- Required: description, expected behavior
- Optional: steps to reproduce, screenshots, additional context

`config.yml` disables blank issues and provides contact links (upstream links to Discord).

Adjust: `name`, `description`, `title`, `labels`, assignees; field types (`textarea`, `input`, `dropdown` for severity, `checkboxes` for environment); `validations.required`. Create parallel forms following the same structure.

---

## Related
For CI and code-quality workflows (Maven build, CodeQL, Infer, clang-format, structure checks) see the `java-ci-quality-workflows` skill.