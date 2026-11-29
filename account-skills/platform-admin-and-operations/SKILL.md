---
name: "platform-admin-and-operations"
description: "Use when managing Claude workspaces, API and Admin keys, usage and cost reporting, rate and spend limits, models and pricing, or official Anthropic SDKs and the ant CLI."
---

# Claude Admin and Operations

Manage Claude **workspaces**, **API keys** (including Admin keys), **usage and cost reporting**, **rate and spend limits**, **models**, and official **SDKs / the ant CLI**. Use this skill for org setup, key scoping, 429s vs. spend caps, analytics queries, and client versioning.

**Before quoting any number** (price, limit, cap, cap date, lag, version), fetch the matching page under Sources and use what it says now. The figures below are a snapshot to orient you, not an answer; if the live page disagrees, the live page wins and you say so.

## Workspaces

Workspaces separate projects, environments, or teams under one org’s billing. Every org has a **Default Workspace** that cannot be renamed, archived, or deleted. IDs use the `wrkspc_` prefix. Default cap: **1,000** workspaces per org (archived workspaces and the Default Workspace do *not* count); creating past the cap is a 400 `Workspace limit reached`.

Apart from org-level Admin calls, **every request runs in exactly one workspace** and can only see that workspace’s resources (including Files API objects).

- **Workspace key** (legacy, no owner): always that workspace.
- **Personal** or **service account** key: a single-workspace key always runs there; an unscoped key uses the `anthropic-workspace-id` request header (the identity must have access).
- On GCP (Anthropic managed) and Claude Platform on AWS, those key types don’t apply—the request names the workspace via the cloud IAM model.

Responses include `anthropic-workspace-id`. List Workspaces includes Default only with `include_default=true`. The current Usage and Cost Analytics API reports Default under its `wrkspc_` ID; the *legacy* Usage and Cost API shows `workspace_id: null` for it.

When a member first signs in to Claude Code with a Console account, a **Claude Code** workspace is created and they are added to it (keeps that traffic separate).

## Authentication and keys

Inference keys are created at `platform.claude.com/settings/keys`. Send `Authorization: Bearer <key>` (or legacy `x-api-key`). The SDK reads `ANTHROPIC_API_KEY`.

Prefer **identity-backed** keys:

| Type | Acts as | Stops when |
| --- | --- | --- |
| Personal | You | You lose org (or workspace) access. Archived keys are not restored if you are re-invited. |
| Service account | That service account | The account is archived, or it loses the scoped workspace. |
| Workspace (legacy) | No identity | The key expires/is disabled or the workspace is archived, even if the creator leaves. |

Use a personal key for tools only you run. For CI/production, have an admin create a **service account** so the workload has its own identity—don’t share a personal key. Set an expiration when creating a key.

**Workload Identity Federation:** the workload presents an IdP JWT (AWS IAM, Google Cloud, GitHub Actions, K8s, Entra, Okta, …), exchanges it at `POST /v1/oauth/token` for a short-lived Claude access token; the SDK refreshes it. No long-lived `sk-ant-api...` in the environment. Trust is only as strong as the IdP (and any static secret that can mint IdP tokens).

**App Attest:** genuine iOS/macOS app installs get a workspace-scoped token, **1-hour** expiry, **Messages API only**.

**Admin keys** are separate and are *not* for Messages. Console orgs: `sk-ant-admin01-...` at `platform.claude.com/settings/admin-keys` (org **admin** role; full access to Admin, Usage and Cost Analytics, Compliance Activity Feed, Rate Limits, legacy Usage and Cost, etc.). Enterprise (claude.ai): often `sk-ant-api01-...` with selected scopes. Shown once—store in a secrets manager. On GCP Anthropic-managed or Claude Platform on AWS, use those platforms’ credentials instead. A Console admin key created while Safety Cases is enabled can also read flagged messages; limit who can hold it.

## Usage and cost reporting

Use the **Usage and Cost Analytics API** (current). The older Usage and Cost API is legacy. Authenticate with an Admin key (or cloud credentials where applicable).

Rows have `starting_at` / `ending_at`, a `group` object, and `usage` or `cost`. `group_by[]` accepts up to **five** dimensions (ungrouped dimensions are `null`). Optional `time_bucket_width`: `1m`, `1h`, or `1d` (UTC). Default order is by metric, largest first; for a time series set `order_by=time`. Filters use repeated list params (OR within a filter, AND across filters, up to 100 values). The `actor` dimension is the user, service account, federated cloud principal, or (for legacy workspace keys) the key itself. WIF and Console requests have `api_key_id: null`.

`data_refreshed_at` is the snapshot time (identical across pages). Typical lag is within **4 hours**, up to **24 hours**. Values can be revised until about **7 days after month end**. For stable compares, set `ending_at` at or before a previously seen refresh time; for final totals, query months that ended at least 7 days ago.

## Rate and spend limits

Limits are org-level, **usage-tier** based (Evaluation → Start / Build / Scale → Custom), and use a **token bucket** (continuous refill, not a fixed window). Bursts can 429 even if the per-minute average looks fine (e.g. 60 RPM may be enforced as 1 rps). Check current numbers on `platform.claude.com/usage/limits` (GCP Anthropic-managed and Claude Platform on AWS show “Custom tier” there regardless of usage tier). Limits are maxima, not guarantees.

**Monthly spend caps** (Start $500, Build $1,000, Scale $200,000 USD; Custom has no cap). You can set a lower org spend limit in the Console. Hitting the cap pauses API use until **00:00 UTC on the 1st of the next month** (or a tier increase). That 429 is `rate_limit_error` with **no** `retry-after`; on Messages, `error.details.error_code` is `enforced_spend_limit_reached`. SDK retries will keep failing until access resumes.

**Messages API** limits: RPM, ITPM, and OTPM per model class. Default ITPM counts only **uncached** input: `input_tokens` (after the last breakpoint) + `cache_creation_input_tokens`. **`cache_read_input_tokens` do not count**, so caching raises effective throughput. OTPM uses actual generated tokens, not `max_tokens`. Sharp usage jumps can also 429 (**ramp limits**).

Separate limits: Message Batches (shared across models; also a processing-queue depth and max requests per batch, e.g. 100,000 per batch on Start/Build); Managed Agents creates **300 rpm**, reads **1,200 rpm**; Files API ~500 rpm (own page); fast mode (`speed: "fast"`) has dedicated limits on listed models.

You can set **lower per-workspace** spend and rate limits; unused workspace capacity remains available to others, but the **org limit always wins**. Default-workspace spend limits are unavailable on GCP Anthropic-managed and Claude Platform on AWS, and may not cover Console playground, Managed Agents, or Claude Code/Desktop in the default workspace (the *org* spend limit still applies). Read/set workspace limits via the Rate Limits API.

Honor `retry-after` when present. Useful headers: `anthropic-ratelimit-requests|tokens|input-tokens|output-tokens-limit|remaining|reset` (token remaining values are rounded to the nearest thousand; reset is RFC 3339). Priority Tier has additional `anthropic-priority-*` headers.

## Models, pricing, SDKs, CLI

Query `/v1/models` (or the SDK) for `max_input_tokens`, `max_tokens`, `line` (e.g. both Opus 4.5 and 4.6 report `opus`; don’t parse `id`), and `capabilities`—including `thinking.types.disabled` / `between_tools`, `server_tools.web_search` / `code_execution` (at least one version), and top-level `code_execution` (programmatic tool calling from the sandbox, which can be false even when the server tool is supported, e.g. Haiku 4.5). Org settings can still block a supported tool.

**Pricing** (confirm on the live pricing page before quoting): Message Batches are **50% off** input and output; cache writes are **1.25×** (5-minute) or **2×** (1-hour) base input, and hits are typically **0.1×**; tools, long context, fast mode, data residency, and Managed Agents (tokens **and** session runtime) have their own line items. Cache discounts can stack with batch pricing. Don’t ship hardcoded model dollar rates from memory.

Official clients: **ant CLI**, plus SDKs for Python, TypeScript, C#, Go, Java, PHP, and Ruby. Each major SDK version pins one API version (see the `2026-10-21` migration guide). Current package versions are published at `https://platform.claude.com/docs/sdk-versions.json`. The `ant` CLI does **not** support Amazon Bedrock.

## Checklist

- [ ] Prefer service-account or WIF credentials for automation; scoped keys or `anthropic-workspace-id` for isolation
- [ ] Keep Admin keys (`sk-ant-admin01-…`) out of inference paths; store them in a secrets manager
- [ ] Isolate tenants and Files API data by workspace (remember the 1,000-workspace default cap)
- [ ] Monitor spend caps vs. rate-limit 429s (`enforced_spend_limit_reached` vs. `retry-after`)
- [ ] Cache stable prefixes to stretch ITPM; confirm with cache usage fields
- [ ] Use Usage and Cost Analytics (not the legacy API); treat data as incomplete until `data_refreshed_at` and month-end lag
- [ ] Discover thinking/tool support via the Models API; pin SDK major versions to an API version

## Pitfalls

- Sharing a personal key in CI (breaks when that person leaves)
- Treating a workspace spend limit as covering Console, Managed Agents, or Claude Code in the Default Workspace
- Retrying a spend-cap 429 (no `retry-after`; retries cannot succeed until the cap resets or the tier is raised)
- Counting cache-read tokens against ITPM, or assuming `input_tokens` is the full prompt
- Inferring model family from the ID instead of `line`
- Using an Admin key on Messages, or a Messages key on Admin/analytics endpoints

## Sources

- https://platform.claude.com/docs/en/manage-claude/workspaces.md
- https://platform.claude.com/docs/en/manage-claude/authentication.md
- https://platform.claude.com/docs/en/manage-claude/admin-api-keys.md
- https://platform.claude.com/docs/en/manage-claude/usage-cost-analytics-api.md
- https://platform.claude.com/docs/en/api/rate-limits.md
- https://platform.claude.com/docs/en/about-claude/pricing.md
- https://platform.claude.com/docs/en/models/overview.md
- https://platform.claude.com/docs/en/cli-sdks-libraries/overview.md