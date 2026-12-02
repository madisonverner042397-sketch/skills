---
name: "pr-to-green"
description: "Drive a GitHub PR to merge-ready: fix failing CI checks, work through AI review-bot threads (Qodo, CodeRabbit), then verify. Use for 'drive this PR to green' or 'make this merge-ready'."
---

# PR to Green

Adapted from grok-skills (MIT, author Oleg Koval). Requires git and an authenticated `gh` CLI.

Goal: every required CI check green, every active review bot's threads addressed, zero unresolved threads.

## Inputs
- PR number (optional): detect from the current branch if not given.
- Max total iterations (default 10) across all phases.
- Optionally skip a bot (Qodo or CodeRabbit).

## Phase 1: Make sure the PR exists
```bash
gh pr view --json number,headRefName,state
```
If there's no open PR, draft a title and description from the diff and confirm with the user before opening it.

## Phase 2: Fix CI
List failing checks:
```bash
gh pr checks --json name,state,conclusion \
  --jq '.[] | select(.conclusion != "success" and .conclusion != "skipped")'
```
For each failure: read the logs (`gh run view <run-id> --log-failed`), reproduce locally when possible, fix the root cause, commit, push, and re-check. Repeat until green or until a blocker needs a human (secrets, permissions, flaky infra). Don't start review loops while CI is red: bot feedback shifts after fixes land.

## Phase 3: Detect review bots
```bash
gh api repos/{owner}/{repo}/pulls/<PR>/reviews \
  --jq '[.[] | select(.user.login == "qodo-code-review[bot]")] | length'
gh api repos/{owner}/{repo}/pulls/<PR>/reviews \
  --jq '[.[] | select(.user.login == "coderabbitai[bot]")] | length'
```
If neither has reviewed, ask the user before posting a nudge comment (`@coderabbitai review`, `@qodo-code-review review`), then poll every ~15s for up to ~5 min. No response: continue and note it in the report.

## Phase 4: Review-bot loops
Run one bot at a time to completion: Qodo first (stricter must-fix findings), then CodeRabbit.
For each unresolved thread: read the finding (including any "Prompt for AI Agents" block), judge whether it's correct, apply the fix or explain why not, reply on the thread, resolve it, push, then wait for the bot's next review. If a bot is rate-limited, record it and move on.

## Phase 5: Verify
```bash
gh pr checks --json name,state,conclusion \
  --jq '[.[] | select(.conclusion != "success" and .conclusion != "skipped")] | length'

gh api graphql -f query='
  query($owner: String!, $repo: String!, $number: Int!) {
    repository(owner: $owner, name: $repo) {
      pullRequest(number: $number) {
        reviewThreads(first: 100) { nodes { isResolved } }
      }
    }
  }' -f owner="{owner}" -f repo="{repo}" -F number=<PR> \
  --jq '.data.repository.pullRequest.reviewThreads.nodes | map(select(.isResolved == false)) | length'
```
If either count is above 0, say exactly what remains. Never claim green when it isn't.

## Report
```
CI:          ✓ green (2 fix iterations)
Qodo:        ✓ 4 fixed, 0 unresolved
CodeRabbit:  ⚠ rate-limited, 1 open
Status:      partial — human review needed
```

## Safety
- Never force-push to main/master, skip hooks, or merge without the user's go-ahead.
- Don't post PR comments on the user's behalf without asking.