---
name: "generate-directory-md"
description: "Set up or customize GitHub Actions workflows that auto-generate a DIRECTORY.md tree of source files and open a PR. Use when adding directory documentation, or adapting the TheAlgorithms/Java update-directorymd.yml."
---

# Generate Directory Markdown — Auto-Updating Tree

Use this skill to create or adapt workflows that generate a `DIRECTORY.md` listing of project source files and open a pull request with the update.

## When to Use
- User asks to auto-generate a directory tree markdown file
- Customize the scanned path, file extensions, or PR details
- Review or update an existing directory generator workflow
- Adapt the reference from TheAlgorithms/Java

## Reference file
`TheAlgorithms/Java` → `.github/workflows/update-directorymd.yml`. Fetch the live file before adapting (`gh api repos/TheAlgorithms/Java/contents/.github/workflows/update-directorymd.yml` or WebFetch on the raw URL).

## Workflow
1. Check if a directory generator workflow already exists.
2. If creating new: copy the reference and adjust:
   - Triggers (push to master + workflow_dispatch)
   - Scanned path (default `src`)
   - Extensions (default `.java`)
   - Whether to show extensions
   - Branch name, PR title/body, and base branch
3. Requires `contents: write` and `pull-requests: write`.
4. Uses `DenizAltunkapan/directory-tree-generator@v2` then commits and opens a PR via `peter-evans/create-pull-request@v8`.
5. Needs a `REPO_SCOPED_TOKEN` secret (a PAT) for the PR creation step, since checkout uses `persist-credentials: false` and PRs opened with the default `GITHUB_TOKEN` don't trigger other workflows.

## Key Points from Reference Workflow
- Runs on push to master and manual dispatch
- Generates tree for `src/**/*.java` (extensions hidden)
- Commits `DIRECTORY.md` if changed, then opens a PR from `update-directory` branch

## Customization Notes
- Change `path` and `extensions` for other layouts or languages.
- Update the token secret name if different.
- Adjust the PR branch/title/body as needed.

## Related
For other automation see `stale-issues-prs` and `close-stale-prs`.