---
name: "stale-issues-prs"
description: "Set up or customize GitHub Actions workflows that mark and close stale issues and pull requests. Use when adding automatic inactivity cleanup, or adapting the TheAlgorithms/Java stale.yml."
---

# Stale Issues and PRs — GitHub Actions Cleanup

Use this skill to create or adapt workflows that automatically mark and close inactive issues and pull requests using `actions/stale`.

## When to Use
- User asks to auto-close stale issues or PRs
- Customize inactivity thresholds, messages, or exempt labels
- Review or update an existing stale workflow
- Adapt the reference workflow from TheAlgorithms/Java

## Reference file
`TheAlgorithms/Java` → `.github/workflows/stale.yml`. Fetch the live file before adapting (`gh api repos/TheAlgorithms/Java/contents/.github/workflows/stale.yml` or WebFetch on the raw URL).

## Workflow
1. Check if a stale workflow already exists.
2. If creating new: copy the reference and adjust:
   - Schedule cron (default daily at 00:00 UTC)
   - `days-before-stale` (default 30) and `days-before-close` (default 7)
   - Stale and close messages for issues and PRs
   - Exempt labels (`dont-close` by default)
3. Job-level permissions need `issues: write` and `pull-requests: write`.
4. Top-level permissions can stay `contents: read`.
5. Uses `actions/stale@v11.0.0` (at time of writing).

## Key Points from Reference Workflow
- Daily schedule
- Separate messages for issues vs PRs
- Exempts anything labeled `dont-close`
- 30 days until marked stale, then 7 more days until closed
- Points users to Discord for help

## Customization Notes
- Change the day thresholds for different inactivity windows.
- Update message text (including any community links).
- Add more exempt labels if needed.

## Related
For closing PRs that specifically have failed checks, see `close-stale-prs`.