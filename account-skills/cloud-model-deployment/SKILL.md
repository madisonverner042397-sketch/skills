---
name: "cloud-model-deployment"
description: "Use when deploying Claude on Amazon Bedrock (mantle or runtime), Google Cloud Vertex AI (Anthropic-managed or Google-managed), or Microsoft Foundry, or setting up the MCP connector and MCP tunnels."
---

# Claude Cloud Deployment

Run Claude on **Amazon Bedrock** (mantle vs. runtime), **Google Cloud** (Anthropic-managed vs. Google-managed), and **Microsoft Foundry**, and connect tools with the **MCP connector** or **MCP tunnels**. Use this skill when choosing a cloud path, wiring auth/SDKs, or exposing remote/private MCP servers.

**Before quoting a model ID, endpoint, price premium, or feature-support claim**, fetch the matching page under Sources and use what it says now. Cloud offerings change often; the details below orient you, and the live page wins if they disagree.

## Amazon Bedrock

Two endpoints, different APIs:

| | **bedrock-mantle** (current Messages path) | **bedrock-runtime** (legacy) |
| --- | --- | --- |
| API | Messages API at `/anthropic/v1/messages` | `InvokeModel` and `Converse` |
| Shape | Same request body as the Claude API (standard SSE) | Bedrock-native request/response |
| Host | `https://bedrock-mantle.{region}.api.aws/anthropic/v1/messages` | `bedrock-runtime` in the AWS region |
| SDK | `AnthropicBedrockMantle` (region via arg or `AWS_REGION` / `AWS_DEFAULT_REGION`) | AWS / Anthropic Bedrock runtime clients |
| `ant` CLI | **Not supported** — use cURL or an SDK | See the runtime guide |

Mantle model IDs look like `anthropic.claude-opus-5-5`. Send `anthropic-version` (examples use `2026-10-21`). Auth, most secure first: (1) **Bedrock service role** (admin provisions; caller needs `iam:PassRole`); (2) **IAM assumed roles** (≤12h; permission `bedrock-mantle:CreateInference` on allowed model ARNs); (3) **Bearer tokens** (Amazon Bedrock API keys)—least preferred; need `CallWithBearerToken` + `CreateInference`. Short-term tokens last up to 12 hours or the parent AWS session; long-term last until expiry (or never, if none is set). For the SDK, `AWS_BEARER_TOKEN_BEDROCK` wins over the default AWS credential chain.

Mantle runs on AWS-managed infrastructure with **zero operator access** (Anthropic personnel cannot access inference hosts). Some models are open to all Bedrock customers; others need a model-access request. **Global** endpoints dynamically route (no pricing premium); **regional** endpoints stay in one region and carry a **10%** pricing premium (use a US/EU/JP/AU inference profile to stay in a geography). “In-region only” regions allow direct single-region routing without a profile.

Mantle does **not** support: URL or Files API image/document sources (base64 only; 5 MB/image), server tools (code execution, web search/fetch, advisor), Agent Skills, MCP connector, programmatic tool calling, Message Batches, Models/Admin/Compliance/Usage APIs, Managed Agents, or server-side `fallbacks` (use client-side fallback). Images and PDFs on both Bedrock endpoints are base64-only.

For Marketplace-billed, Anthropic-operated AWS, see Claude Platform on AWS (out of scope here).

## Google Cloud

Two offerings, both billed on the Google Cloud bill and both using Google credentials (separate IAM):

| | **Anthropic managed** | **Google managed** (Agent Platform) |
| --- | --- | --- |
| Who operates the API | Anthropic (Claude API) | Google |
| Host / path | `claude.googleapis.com` … `/invoke/v1/messages` (workspace ID in the URL) | `aiplatform.googleapis.com` (or US/EU `.rep.` / `{region}-aiplatform`) `.../publishers/anthropic/models/{model}:rawPredict` |
| Streaming | `"stream": true` in the body | Separate `:streamRawPredict` |
| Request | `model` in the body; `anthropic-version` header | `model` in the URL; `anthropic_version` in the body |
| Pre-4.6 model IDs | Claude API ID, e.g. `claude-haiku-4-5-20251001` | Same ID with `@` before the date, e.g. `claude-haiku-4-5@20251001` |
| 4.6+ model IDs | Claude API IDs on **both** offerings | |
| SDK client | Name contains `GoogleCloud` (`AnthropicGoogleCloud`, etc.) | Name contains `Vertex` (`AnthropicVertex`, etc.) |
| IAM | `roles/claude.admin` / `user` / `viewer` | Agent Platform roles |
| Console | Claude Console (`platform.claude.com`) via Google Cloud | Google Cloud / Model Garden |
| Rate limits | Anthropic | Google Cloud |
| Org | A new Anthropic org is created for the project | None |
| Enable | Offering-specific setup | `aiplatform.googleapis.com` |

Google-managed vision/PDF: **base64 only**, 5 MB/image. If you currently call `api.anthropic.com` with an API key, that is neither offering. Don’t mix the two SDK clients.

## Microsoft Foundry

Endpoint shape: `https://{resource}.services.ai.azure.com/anthropic/v1/*`. Auth: Foundry **API key** (`api-key` or `x-api-key`; env `ANTHROPIC_FOUNDRY_API_KEY` plus `ANTHROPIC_FOUNDRY_RESOURCE` *or* `ANTHROPIC_FOUNDRY_BASE_URL`) or **Entra ID** tokens. Mythos models require Entra ID. `resource` and `base_url` are mutually exclusive.

Two hosting options, chosen at deployment:

| | **Hosted on Azure** | **Hosted on Anthropic** |
| --- | --- | --- |
| Where inference runs | Anthropic-operated, on Azure infra | Anthropic infra |
| Models | A subset of Opus / Sonnet / Haiku | All Claude models offered on Foundry |
| Deployment types | Global Standard, US Data Zone Standard | Global Standard |
| Use when | Most workloads | Models or features only available on Anthropic hosting (e.g. Files API `file_id`) |

Azure-hosted: prompts/completions and safety-flagged retained content stay on Azure; operational data without prompts may be stored at Anthropic. Anthropic is an independent processor; Foundry customers are subject to Anthropic’s data-use terms.

## MCP connector vs. MCP tunnels

**MCP connector** (Messages API): point `mcp_servers` at a *reachable* remote MCP server so Claude can call its tools in the same request. Use it for officially hosted or internet-reachable MCP servers, pin the tool list when you need a stable cache/prefix (beta), and configure auth per the connector guide. Not available on Bedrock mantle.

**MCP tunnels** (research preview, Claude API): expose *private* MCP servers that Anthropic cannot reach directly. You run a proxy plus `cloudflared`; Anthropic connects only after you register a CA certificate. Inner TLS is terminated with *your* cert, so Cloudflare cannot read payloads (it does see connection metadata: egress IP, host fingerprint, etc.). Treat the **tunnel token and TLS private keys** as high-value secrets—together they could impersonate the proxy. Preview is as-is (no uptime/support/continuity commitment; third-party transport). Console-created tunnels are **not** connectors in claude.ai. Also in research preview for Managed Agents (separate access form).

## Checklist

- [ ] Pick one path: mantle vs. runtime; Anthropic-managed vs. Vertex-style; Foundry Azure vs. Anthropic hosting
- [ ] Use the matching SDK client and model ID punctuation (`anthropic.` prefix, `@` vs `-` dates)
- [ ] Prefer short-lived cloud credentials (service role / IAM / ADC / Entra) over long-lived bearer keys
- [ ] Confirm feature availability (Files API, server tools, batches, MCP) *on that offering*
- [ ] For private MCP: tunnels + locked-down certs/tokens; for public MCP: connector + pinned tool list

## Pitfalls

- Calling mantle URLs with runtime clients (or `AnthropicGoogleCloud` vs `AnthropicVertex`)
- Assuming URL / Files API image sources work on Bedrock or Google-managed GCP
- Using regional Bedrock endpoints without budgeting the 10% premium
- Expecting `ant` to hit Amazon Bedrock
- Putting `file_id` on a Foundry deployment hosted on Azure
- Treating MCP tunnels as a GA, SLA-backed product

## Sources

- https://platform.claude.com/docs/en/build-with-claude/claude-in-amazon-bedrock.md
- https://platform.claude.com/docs/en/build-with-claude/claude-on-amazon-bedrock-legacy.md
- https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/overview.md
- https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/anthropic-managed.md
- https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/google-managed.md
- https://platform.claude.com/docs/en/build-with-claude/claude-in-microsoft-foundry.md
- https://platform.claude.com/docs/en/agents-and-tools/mcp-connector.md
- https://platform.claude.com/docs/en/agents-and-tools/mcp-tunnels/overview.md