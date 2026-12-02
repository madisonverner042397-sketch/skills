---
name: "pre-ship-gate"
description: "Go/no-go checklist before and right after a deploy: CI green on the exact commit, safe migrations, config present, rollback ready, then verify the live revision is right and healthy."
---

# Pre-Ship Gate

A short, strict gate. Every item is either checked with evidence or explicitly waived by the user.

## Before deploy

**Code**
- [ ] On the intended commit; `git status` clean; branch up to date with main
- [ ] CI green on that exact commit (not an earlier one)
- [ ] Full test suite passes locally or in CI; no skipped tests that matter
- [ ] Build artifact produced from that commit (record its version/SHA/image digest)
- [ ] `what-could-break` run on risky changes

**Data**
- [ ] Migrations reviewed: backward compatible with the currently running code (add before use, remove after); long-running locks avoided on big tables
- [ ] Backup or point-in-time recovery confirmed for affected stores
- [ ] Data backfills scripted, idempotent, and tested on a copy

**Config**
- [ ] New env vars / secrets / feature flags exist in the target environment (names checked, values not printed)
- [ ] Flags default to off for risky features
- [ ] Third-party quotas, webhooks, DNS, certificates ready

**Rollback**
- [ ] Rollback method known and tested (previous image/tag, revert commit, flag off)
- [ ] Migrations either reversible or safe to leave in place on rollback

**People**
- [ ] Owner on hand during and after the deploy
- [ ] Not deploying into a freeze window or right before everyone's offline, unless agreed

## Deploy
Deploying is an external, high-impact action: get explicit go-ahead first (see `hitl-approver`). Use the project's normal pipeline; don't hand-deploy around it.

## After deploy (verify the live revision)
- [ ] The running version matches the artifact you meant to ship (check `/version` or health endpoint, image digest, or release tag in the platform)
- [ ] Health checks green; error rate and latency at or near baseline for 10-15 minutes
- [ ] Smoke test the changed path end to end (with `webapp-testing` for UI)
- [ ] Logs free of new errors; background jobs and queues draining
- [ ] Feature flag rollout plan followed (percentage steps)

## Verdict
- **GO**: all items checked or waived by the user
- **NO-GO**: list each blocking item and what would clear it

Report the verdict first, then the checklist with evidence, then the deployed version identifier and the rollback command.