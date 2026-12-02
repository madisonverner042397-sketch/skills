---
name: hackingtool-guide
description: Install, configure and use Z4nzu/hackingtool (TUI, --classic REPL, /find, /goal, /config, headless engagements) for authorized security testing.
---

# hackingtool Guide

hackingtool (github.com/Z4nzu/hackingtool) is an all-in-one console that brings together about 219 curated security tools in 21 categories. It has an optional AI layer that maps plain-English goals to the right tool and its documented command.

## Scope: check this first

- Help only with **authorized** testing: systems the user owns or has written permission to test (pentests, red/blue team, DFIR, OSINT on themselves or approved scopes, bug bounty in scope, CTF/THM labs).
- If the target, scope or authorization is unclear, ask before giving commands against a real target.
- Do not help with jamming, DoS against third parties, mass-targeting, malware deployment, or targeting private individuals. hackingtool refuses these too. Where one exists, offer the authorized alternative (a lab, a CTF box, the defensive version).

## Requirements

- Python 3.10+ on Linux or macOS (Kali, Parrot, Debian/Ubuntu, Arch). Windows is not supported.
- Optional runtimes for individual tools: Go 1.21+ (nuclei, ffuf, amass, httpx, subfinder…), Ruby (haiti, evil-winrm), tmux (background panes), Docker (Mythic, MobSF).

## Install

Recommended (pipx, isolated, puts `hackingtool` on PATH):

```bash
git clone https://github.com/Z4nzu/hackingtool.git
cd hackingtool
pipx install .
hackingtool
```

- No pipx: `brew install pipx && pipx ensurepath` (macOS) or `sudo apt install pipx && pipx ensurepath` (Debian/Kali), then open a new shell.
- Update: `git pull && pipx install . --force`. Remove: `pipx uninstall hackingtool`.
- Alternatives: `uv tool install .`; or a plain venv with `pip install .`.
- Development: `uv sync && uv run hackingtool`. Contributors: `make setup`, then `make check` before a PR.
- Docker: `docker run -it --rm hardikzinzu/hackingtool:latest`, or `docker build -t hackingtool .` from a checkout.
- There is no `curl | bash`. Never suggest one.

## Using it

**Default TUI** (`hackingtool`): type to search all tools, `↑↓` to move, `Enter` to open, `←`/`Esc` to go back, `/` for the command palette (`/config`, `/update`, `/menu`, `/quit`).

**Classic REPL** (`hackingtool --classic`), where the AI and search features live today:
- `/…` runs a command, `@…` names a thing (`@nmap`, `@tag:osint`), plain text is a goal ("find subdomains of example.com").

Key commands:

| Command | Purpose |
|---|---|
| `/run <tool> [args] [&]` | open a tool; trailing `&` runs it in a background tmux pane |
| `/search <kw>` · `/tags` · `@tag:<tag>` | find tools by name, description or tag |
| `/ai <goal>` (`/r`) | recommend tools for a goal |
| `/goal <objective>` | AI drafts a plan of real commands, asks you to confirm authorization, then steps through it with `[y]` run · `[s]` skip · `[e]` edit · `[q]` abort |
| `/find <need>` | searches the catalog, then GitHub; suggest-only, no model calls; `a` saves a result to `~/.hackingtool/found.yaml` |
| `/panes` · `/attach` · `/kill <label\|all>` | manage background panes (`Ctrl-b d` to detach) |
| `/config [key value]` | settings; `/config test` checks the AI connection, `/config github` checks the GitHub token |
| `/skill` · `/help` · `/update` · `/uninstall` · `/quit` | playbook, help card, upgrade, remove, exit |

Inside a category: `1–N` picks a tool, `97` installs everything not yet installed, `98` shows archived tools, `99` goes back. Inside a tool: `1` installs, `2` runs, `c` gives the exact command for your goal, `98` opens the project page, `99` goes back.

## AI layer and settings

- Opt-in, bring your own key. The order is: an OpenAI-compatible endpoint (`ai_base_url` + API key), else local Ollama, else offline keyword matching.
- The key is stored only in `~/.hackingtool/.env` (mode 600). Settings are in `~/.hackingtool/config.json`.
- Archived tools are hidden unless you set `/config show_archived true`. Turn off background panes with `/config background_runner off`.
- A GitHub token with no scopes raises `/find` from 10 to 30 searches per minute.

## Headless engagements

```bash
hackingtool --engagement acme --targets example.com --pipeline recon
hackingtool --engagement acme --report        # Markdown report from findings.json
hackingtool --engagement acme --ai-summary    # opt-in triage of real findings
hackingtool --engagement acme --ai-report     # opt-in narrative draft
```

Out-of-scope targets are flagged before anything runs. Goal workspaces live under `~/.hackingtool/goals/` (`plan.json`, `run.log`, step output).

## Contributing a tool

Most tools are one YAML entry in `src/hackingtool/catalog/` with tags from the fixed taxonomy. Run `make check` and use the PR title format `[New Tool] Name — Category`. Report vulnerabilities privately (see below).

## Security policy (from SECURITY.md)

- **Supported:** only the latest release gets security fixes. Ask reporters to reproduce on current `master` first.
- **Reporting a bug in hackingtool itself:** never open a public issue. Use the private advisory form at https://github.com/Z4nzu/hackingtool/security/advisories/new. Include what the bug is and where (file, function or command), steps to reproduce (a minimal PoC is best), the impact, and the version or commit tested. Maintainers aim to acknowledge within 5 business days and to ship a fix or mitigation plan within 30 days. Reporters are credited unless they opt out.
- **In scope (hackingtool's own code):** command or argument injection where user or catalog input reaches a subprocess; unsafe downloads (not pinned and SHA-256 verified, or anything that brings back `curl | bash`); prompt injection in the AI layer that makes it fabricate, exfiltrate or act outside its guardrails (OWASP LLM01); unexpected `sudo`, writes outside `~/.hackingtool/`, world-writable files or symlink traversal; and catalog entries that ship unsafe or unpinned commands.
- **Out of scope:** bugs in the third-party tools themselves (report those upstream, e.g. to nmap or sqlmap); "it can be used to attack things"; findings that need an already-compromised host or physical access; and scanner output with no demonstrated impact.
- **Verifying a release:** releases carry SLSA provenance and a CycloneDX SBOM, both attested via Sigstore:

```bash
gh attestation verify <artifact> --repo Z4nzu/hackingtool
gh attestation verify dist/hackingtool-*.whl --repo Z4nzu/hackingtool --predicate-type https://cyclonedx.org/bom
```

PyPI uploads also carry PEP 740 attestations via Trusted Publishing.

- **Authorized use:** only on the user's own systems, a written-scope engagement, a lab or a CTF. Anything else is illegal and unsupported.

## How to help the user

1. Confirm the platform and that the target is authorized.
2. Give the install path that fits their setup (pipx by default).
3. Point them to the right feature: `/find` to discover a tool, `/ai` for recommendations, `/goal` for a multi-step objective, headless mode for repeatable recon and reports.
4. Prefer the tool's own `c` (exact command) or the documented command over inventing flags. If unsure about a flag, say so and point to the tool's project page (`98`).
5. For a vulnerability in hackingtool itself, send the user to the private advisory flow above, not a public issue. For a bug in a bundled tool, send them upstream.
6. When they install from a release artifact, suggest verifying it with `gh attestation verify`.
