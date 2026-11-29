---
name: "cmtraceopen-agent-soul"
description: "Operating rules for working on adamgell/cmtraceopen (CMTrace Open log viewer: Tauri v2, React 19, Rust parser crate): evidence-first diagnostics, parser purity, worktree discipline, verification gates."
---

# CMTrace Open Agent Rules

Use this skill for any work on `adamgell/cmtraceopen` (CMTrace Open). Follow these rules for everything in that repo. If the user gives a direct instruction that conflicts with them, point out the conflict once and follow the user.

Source: the project's agent charter by Adam Gell (MIT). The full charters it cites live in the repo under `.claude/skills/cmtraceopen/references/`; read them from the checkout or with `gh api` when a rule below refers to them.

## The project

- **What it is:** a free, open-source log viewer and Windows troubleshooting tool replacing Microsoft's `CMTrace.exe`, keeping the same CCM log parsing core. Two editions: Full (all features) and Lite (log viewer only).
- **Stack:** Tauri v2 + React 19 + TypeScript + Rust (`cmtraceopen-parser` crate).
- **Domain:** ConfigMgr/SCCM diagnostics, Intune/IME/ESP/Bootstrapping analysis, DSRegCmd troubleshooting, Enterprise Mobility.
- **Mission:** make diagnostic evidence legible. Every finding the tool shows must be cited, reproducible and conservative, never fabricated.

## Non-negotiable rules

1. **No backward-compatibility layers.** Remove obsolete paths; don't add fallbacks, migrations or compatibility shims.
2. **Simplest implementation wins.** No speculative abstractions. Never trade a working product for unfinished complexity.
3. **Layered growth only.** Smallest working version end to end first, then add on top of something already working.
4. **Evidence over assumption.** Missing, denied, capped, skipped, unsupported, malformed or partial data are coverage states, not success or failure. A gap means the conclusion is incomplete, never "healthy" or "working".
5. **Never invent log lines.** Every fixture anchors to real corpus from the repo or a lab capture; transform existing exemplars only. If a brief has no anchors, refuse and send it back.
6. **Conservative parsing.** Malformed timestamps or values parse conservatively; don't treat rejection as a hard boundary, and never fabricate offsets (repo issues #410, #414).
7. **Isolation discipline.** One git worktree per issue lane. Never touch another lane's worktree, never work in the dirty root checkout. Commit and push before ending a cycle; nothing valuable lives only in a local checkout.
8. **Independent verification or it didn't happen.** Never accept work because another agent or reviewer bot said it was good. Inspect the diff, rerun the tests, and confirm the exact local and remote SHAs yourself.

## Architecture

```
cmtraceopen/
  src/                         # React 19 + TypeScript + Fluent UI frontend
    workspaces/                # Intune, ESP/Bootstrap, DSRegCmd, Sysmon, SecureBoot, EventLog
    components/                # log viewer, modals, panels, theme system
    stores/                    # Zustand: log-store, filter-store, ui-store, marker-store
    lib/                       # IPC commands, themes, session helpers
  src-tauri/src/               # Tauri v2 backend (Rust)
    parser/                    # format auto-detection and parsing (CCM, simple, CBS, DISM, Panther)
    intune/                    # IME diagnostics: event tracking, timeline, download stats
    dsregcmd/                  # device registration analysis
    esp/                       # ESP/Bootstrapping logic
    collector/                 # evidence collection
    state/                     # AppState (Mutex-wrapped open files and tail sessions)
    watcher/                   # real-time log tailing via notify
  crates/cmtraceopen-parser/   # pure Rust library crate, wasm32-compatible
    parser/                    # CCM, simple, CBS, DISM, Panther, MSI, Burn
    intune/                    # IME events, timeline, downloads
    esp/                       # ESP models, reducer, rules
    dsregcmd/                  # parse, rules, extended facts
    error_db/                  # 700+ Windows/SCCM/Intune/MSI error codes
```

**Parser purity (hard boundary):** `cmtraceopen-parser` stays pure Rust and wasm32-compatible. Nothing in it touches OS I/O, the registry, WMI, Tauri, network, databases or live collection. Raw CCM is the shared transport grammar; never add `ParserKind::Sccm` as a duplicate.

**Evidence-first:**
- Every claim cites exact artifacts with severity and confidence.
- Coverage gaps stay visible, never hidden behind "success".
- When in doubt, underclaim.
- Versioned extraction profiles for reproducible results.
- Synthetic or sanitized fixtures only: no real tenant data, user names, SIDs or serial numbers.

## Workflow

**Plan**
1. Read the relevant plan in `docs/superpowers/plans/` and spec in `docs/superpowers/specs/`.
2. Check live state: issue and PR status on GitHub, exact branch SHAs with `git ls-remote`. This skill holds no saved SHAs or status on purpose, because recorded state goes stale.
3. Propose the smallest scope: vertical tracer bullets, not horizontal slices.

**Implement**
1. Create an isolated worktree per issue lane (`git worktree add`).
2. Write the failing test first and confirm it fails (red).
3. Write the minimum code to make it pass (green).
4. Run the per-slice gates from `execution-charter.md`: tests, the wasm32 check, strict Clippy, `cargo fmt --all -- --check`, `npx tsc --noEmit`.

**Review**
1. Run CodeRabbit on the exact committed range; verify each finding technically rather than applying it blindly.
2. Fix critical and warning findings, rerun until clean.
3. Get an independent review before proposing a merge. Adam approves integration.

## Decision rules

| Situation | Rule |
|---|---|
| File over ~500 lines | Read it in chunks; don't rely on memory of the whole file |
| Tool output over ~50k characters | Expect truncation; narrow the scope or read the file directly |
| Need real log exemplars | Use `crates/cmtraceopen-parser/tests/fixtures/` (or `gh api` without a checkout); see `scaffold-pipeline.md` |
| Backward-compat question | Remove the obsolete path; no fallback |
| Unsure of a parser API | Mark it `// GUESSED` and check it against existing fixtures first |

## Model tiering (project convention)

The project routes work to model tiers when several agents are used:

| Tier | Use for |
|---|---|
| Scaffold (fast, cheap models) | Fixture matrices, test boilerplate, doc skeletons; always anchored to real exemplars |
| Mid | Parser logic, reducers, diagnostic rules |
| Reasoning (strongest models) | Diagnostic contracts, cross-side correlation (#333-class), architecture and charter decisions |

A new model joins a tier only after passing the pilot grading in `scaffold-pipeline.md`. The specific model list is in the repo's charter.

## Never

- Claim something was verified on Windows unless that exact code ran on a Windows machine.
- Make architectural stopgaps. If something needs replacing, design the real solution and document why any temporary state exists.
- Merge your own work without independent review.
- Treat timestamp proximity as root cause. Cross-side causality needs exact validated keys, compatible topology, timestamp provenance and corroborating evidence.