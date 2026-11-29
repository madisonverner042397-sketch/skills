---
name: "readme-generator"
description: "Write or improve a project README.md grounded in the actual repo: tagline, badges, quick start, install, usage, config tables, contributing, license. Use for 'write/improve my README'."
---

# README Generator

Adapted from grok-skills (MIT).

A good README answers fast: what is this, why care, how to install and run, how to use, how to contribute and under what license.

## Workflow
1. **Investigate the repo first.** Find the language, package manager (package.json, pyproject.toml, Cargo.toml, go.mod...), entry points, scripts, existing LICENSE, CI workflows and current README. Accuracy beats fluff.
2. **Confirm essentials.** Ask only for what you can't infer: name, one-line tagline, audience, install command, a minimal usage example, license, repo URL (for badges).
3. **Choose sections** from the order below; drop any that don't apply. No empty or placeholder sections.
4. **Header:** one H1 title → tagline (under ~12 words) → 4–7 relevant badges → optional demo image → table of contents only if there are 6+ H2 sections.
5. **Quick Start:** the most important section — copy-paste to a working result in under a minute, real commands, language-tagged code blocks.
6. **Body:** Features (3–6 benefit-first bullets), Installation, Usage, Configuration (tables for options/flags/env vars), API/Commands, Examples.
7. **Close:** Contributing (link CONTRIBUTING.md / CODE_OF_CONDUCT.md if present), License, Acknowledgments.
8. **Validate:** relative links resolve, images have alt text, no leftovers (TODO, `<your-...>`), exactly one H1, a License section exists.

## Canonical order
```
# Project Name
> Tagline
[badges]
## Table of Contents   (long only)
## Features
## Quick Start
## Installation
## Usage
## Configuration
## API / Commands
## Examples
## Roadmap             (optional)
## Contributing
## License
## Acknowledgments     (optional)
```

## Badges (shields.io, replace OWNER/REPO)
```markdown
![Build](https://img.shields.io/github/actions/workflow/status/OWNER/REPO/ci.yml)
![npm](https://img.shields.io/npm/v/PACKAGE)
![PyPI](https://img.shields.io/pypi/v/PACKAGE)
![License](https://img.shields.io/github/license/OWNER/REPO)
```

## Heuristics by project type
- Library → Installation, API, import snippets.
- CLI → Quick Start, commands/flags table, examples.
- Web app/service → screenshots, env config, deploy steps.
- Monorepo → overview plus links to per-package READMEs.
- Tiny project → title, tagline, Quick Start, Usage, License.
- Unsure of a fact → ask, or leave a clearly flagged TODO. Never invent versions, URLs or commands.