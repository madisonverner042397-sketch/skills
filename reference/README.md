# Reference material

Outside material kept for reference. Nothing here is a skill, and nothing here
is installed or published.

## `agent-skills-spec/`

The Agent Skills format repository, uploaded on 2026-11-29. Apache 2.0.

It holds the spec itself (`docs/specification.mdx`, the authoritative one),
the documentation site around it, and `skills-ref/`, a small Python reference
validator the upstream README marks as a demonstration, not a production SDK.

Worth knowing:

- This repository already has a copy of the spec at
  [`../spec/agent-skills-spec.md`](../spec/agent-skills-spec.md). The upload is
  the fuller source, so if the two disagree, `agent-skills-spec/docs/` wins.
- `agent-skills-spec/CLAUDE.md` and `AGENTS.md` are upstream's own agent
  instructions for working on the spec. They are kept as uploaded, so an agent
  working inside that folder may pick them up. They are not instructions for
  this repository.
- `skills-ref/` was not installed or run here. It is third-party code, and
  validating our own skills does not need it.
