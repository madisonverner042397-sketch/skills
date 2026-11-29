---
name: "what-could-break"
description: "Find what a code change could break outside its own diff: callers, implementers, configs, stored data, APIs, migrations, tests and docs. Use before merging, reviewing a refactor, or 'what could this break?'."
---

# What Could Break

A diff shows what changed, not what depends on it. This skill traces the blast radius.

## 1. List what changed, as symbols and contracts
From `git diff <base>...HEAD` (or the PR), extract:
- Renamed, removed or re-signatured functions, methods, classes, exports
- Changed return types, error types, nullability, default values, side effects
- Changed DB schema, columns, indexes, enums
- Changed config keys, env vars, CLI flags, feature flags
- Changed API routes, request/response shapes, status codes, event/message payloads
- Changed file formats, cache keys, serialized structures
- Dependency version bumps

## 2. Find every dependent
```bash
git grep -n "oldName\b"                     # direct references, incl. strings
git grep -n "'oldName'\|\"oldName\""         # dynamic access, reflection, configs
git grep -n "OLD_ENV_VAR\|old.config.key"
```
Also check, as relevant:
- Subclasses / interface implementations / mocks of a changed type
- Other services or repos that consume the API or events (search org code if available)
- Frontend code calling a changed endpoint
- Infrastructure: Dockerfiles, CI workflows, Helm/Terraform, cron jobs referencing changed names or env vars
- Data already stored: old rows, cached values, queued messages, files on disk in the old format
- Public packages: anyone importing a changed export (semver impact)
- Docs, README, OpenAPI specs, runbooks

## 3. Classify each dependent

| Dependent | How it uses the change | Breaks? | Evidence |
|---|---|---|---|
| `billing/invoice.py:88` | calls `get_total()` expecting int | Yes: now returns Decimal | read the code |

"Breaks?" is Yes / Maybe / No. Maybe means you couldn't confirm; say what would confirm it.

## 4. Look for the quiet failures
- Behavior changes with the same signature (rounding, ordering, timezone, encoding, case sensitivity)
- Old data meeting new code, and new data meeting old code during a rolling deploy
- Removed error handling or a changed exception type that callers catch
- Concurrency: a function that's now async, or newly shared state
- Performance: a query now inside a loop, an index no longer used

## 5. Verify
Run the full test suite, not just the changed module's tests. For each Yes/Maybe without a covering test, either write one or flag it.

## Report
Lead with the count of confirmed breaks and maybes. Then the table, the quiet-failure notes, and specific fixes (update caller, add compatibility shim, migration, deploy order).