---
name: "close-stale-prs"
description: "Set up or customize a GitHub Actions workflow that automatically closes stale pull requests with failed checks. Use when adding daily PR cleanup, adapting the TheAlgorithms/Java close-failed-prs.yml, or handling inactive PRs with workflow failures."
---

# Close Stale PRs — GitHub Actions Cleanup Workflow

Use this skill to create or adapt a scheduled workflow that closes open pull requests older than a cutoff that have failed checks/workflows and no meaningful recent activity.

## When to Use
- User asks to auto-close stale or failed PRs
- Customize cutoff days, main branch names, or closing conditions
- Review or update an existing close-failed-prs workflow
- Adapt the reference workflow from TheAlgorithms/Java

## Reference file
`TheAlgorithms/Java` → `.github/workflows/close-failed-prs.yml`. Fetch the live file before adapting (`gh api repos/TheAlgorithms/Java/contents/.github/workflows/close-failed-prs.yml` or WebFetch on the raw URL); the github-script logic is substantial, so copy it rather than rewriting from memory.

## Workflow
1. Check if a similar close-stale workflow already exists.
2. If creating new: copy the reference and adjust:
   - Schedule cron (default daily at 03:00 UTC)
   - Cutoff days (default 14)
   - Main branch names (`['main', 'master']`)
   - Comment message on close
3. Required permissions: `contents: read`, `issues: write`, `pull-requests: write`.
4. Uses `actions/github-script@v9` with `GITHUB_TOKEN`.
5. Logic skips recent PRs, ignores pure merge-from-main commits, and only closes when checks/workflows exist, have failures, and are fully completed with no meaningful activity.

## Key Points from Reference Workflow
- Triggers: daily schedule + workflow_dispatch
- Single job using github-script
- Lists open PRs sorted by update time
- Filters for meaningful commits after cutoff
- Checks both check runs and workflow runs for failures + completion
- Comments then closes matching PRs

## Customization Notes
- Change `cutoffDays` for different inactivity windows.
- Update `mainBranches` array if your default branch differs.
- Modify the comment body as needed.
- The script handles pagination and basic error cases per PR.

## Related
For build/test workflows see `java-maven-ci`. For formatting checks see `clang-format-lint`. For general inactivity cleanup see `stale-issues-prs`.