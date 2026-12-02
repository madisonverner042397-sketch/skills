---
name: "vision-pdf-and-files-api"
description: "Use when sending images or PDFs to Claude, working with bounding-box coordinates after resize, using the Files API, or choosing between server-side code execution and the client-side bash tool."
---

# Vision, PDF, and Files API

Send images and PDFs to Claude, map bounding-box coordinates correctly, reuse uploads via the Files API, and choose between Anthropic’s **server-side code execution** tool and the **client-side bash** tool.

## Images

Provide `image` blocks from one of: **base64**, a **URL**, or a Files API **`file_id`**. Amazon Bedrock and Claude Models on Google Cloud (Google managed) support **base64 only**. Prefer **image-then-text**. For multi-turn or many images, upload once and reference `file_id` so you don’t resend raw bytes every turn.

Formats: JPEG, PNG, GIF, WebP. Animations are unsupported (first frame only). Max dimensions 8000×8000 px. Counts: 20 images/message on claude.ai; **100**/request on 200k-context models, **600**/request otherwise. If a request has **more than 20** image blocks (including earlier turns and `tool_result` screenshots; on Bedrock / Google-managed, PDF document blocks count too), a stricter per-image limit applies—stay at or under **3,000 px** on each side or keep ≤20 blocks. Per-image size: 10 MB base64 on the Claude API and Google-managed GCP; **5 MB** on Amazon Bedrock. Request size can hit 128 MB on the first-party API before the image count does.

Visual tokens: `⌈width/28⌉ × ⌈height/28⌉`. Tiers:

| Tier | Models | Max long edge | Max visual tokens |
| --- | --- | --- | --- |
| High-resolution | Claude 4.7 and later | 2,576 px | 4,784 |
| Standard | All other models | 1,568 px | 1,568 |

Oversized images are **downscaled** (except computer/browser `tool_result` screenshots, which are **rejected**—resize those yourself). High-res can cost ~3× the tokens of the same image on standard tier; downsample if you don’t need the fidelity.

**Limitations:** no naming people; approximate coordinates and counts; mistakes on low-quality, rotated, or <200 px images; cannot reliably detect AI-generated images; no explicit/disallowed content; not a diagnostic medical tool. Always verify high-stakes reads.

## Coordinates and bounding boxes

Claude returns **absolute pixel coordinates of the image it processes after resize**, then pads width/height up to a multiple of 28 on the bottom and right. **Always rescale using the *resized* (unpadded) size**, not the padded size. The token budget—not just the edge limit—often triggers resize (e.g. a 1075×1520 A4 scan is under 1,568 px on both sides but is resized on the standard tier). A 1920×1080 screenshot becomes 1456×819 on standard, not 1568×882.

Most reliable: **pre-resize** with the docs’ `resized_size()` helper (`max_edge=1568`, `max_tokens=1568` on standard; `2576` / `4784` on high-res). To catch silent drift, set `transformations: {"oversized_image": "error"}` on an image block (default is `"downsize"`). A 400 names the largest fitting size; token counting honors this for **embedded** images only (URL/`file_id` are checked at Messages time). This setting does not bypass the 8,000 px or many-image hard limits, and `document` (PDF) blocks do not accept it. If you cannot pre-resize, map Claude’s coordinates back through the same helper; this does **not** apply to PDF page images.

## PDFs

Send a `document` block as URL, base64, or `file_id`. Bedrock / Google-managed: base64 only. Foundry `file_id` needs a Hosted-on-Anthropic deployment. Limits: 128 MB request on the first-party API; **600 pages**/request (**100** if the context window is under 1M tokens); standard unencrypted PDFs only. Each page is rasterized + extracted text. Cost ≈ 1,500–3,000 text tokens/page plus ≤ **1,568 visual tokens**/page (pages are fitted to the *standard* tier). Dense PDFs can exhaust context before the page cap. Place the PDF before the question; use logical PDF page numbers; cache repeated analysis; split or downsample when needed.

## Files API

Create-once, use-many: `POST /v1/files` → `file_id`, then reference it. Download files created by skills or code execution. Map MIME type to the right block: PDF/text → `document`; images → `image`; datasets for the sandbox → `container_upload`. Platforms: Claude API, Claude Platform on AWS, GCP (Anthropic managed), Foundry (hosted on Anthropic). **Not ZDR-eligible.**

**Isolation:** files are workspace-scoped, *not* per user or conversation. Any key in that workspace can read any file. Never accept a `file_id` from an untrusted user. For multitenant apps, use one workspace per tenant (default cap **1,000** workspaces/org). Limits: **500 MB**/file, **1 TB**/org. Files are immutable; delete and re-upload to change content. Optional `expires_in_seconds` at upload only: 3,600 (1 hour) to 7,776,000 (90 days). After `expires_at`, content GET is 404 and Messages references fail; metadata remains up to 30 days. Expiration is not guaranteed immediate physical deletion. CRUD is free; content used in Messages is billed as input. File endpoints: ~**500 rpm** (contact sales to raise).

The current Files API needs no beta header; migrate off `files-api-2025-04-14` / the SDK beta namespace if still on it.

## Server-side code execution vs. client-side bash

**Code execution** (`code_execution_20250825` or later, no beta header required) is a *server* tool: the API runs Python/Bash in a sandboxed container (Python 3.11, Linux x86_64, 5 GiB RAM / 5 GiB disk / 1 CPU, **no internet**, preinstalled scientific/file libraries only). You do not send `tool_result` unless a *client* tool was also called in the same turn. Upload inputs with `container_upload`; download generated files via the Files API. Reuse a container by sending its ID back (expires **30 days**; checkpointed after ~5 minutes idle). `pause_turn` means continue the same turn **and** pass the container ID or you lose files. Versions: `20250825` (bash + files); `20260120` adds REPL persistence + programmatic tool calling (not on Haiku 4.5); `20260521` documents the 90s per-cell wall clock. Current web search/fetch require `20260120+`. Pricing when *not* paired with those web tools: billed by execution time, **5-minute minimum**, **1,550 free hours**/org/month, then **$0.05/hour/container**; preloading files bills time even if the tool is never called. Container data retained up to 30 days; **not ZDR-eligible**. Platforms match the Files API set.

**Bash tool** (`bash_20250124`, name must be `bash`, schema-less) is *client-side*: Claude returns `command` (or `restart: true`); **your app** runs it in a persistent shell and returns stdout/stderr. Isolate the session (container/VM, least privilege), allowlist commands, `ulimit`, log, and redact secrets. No interactive or GUI commands; truncate large output yourself (the API will reject an oversized request, not trim it). Definition overhead: 325 input tokens on Claude 4.7+ / Mythos Preview, 244 on 4.6 and earlier, plus output. State is **not** shared with the code-execution sandbox if both are enabled—prompt Claude to distinguish them.

## Checklist

- [ ] Image-then-text; `file_id` for reused or multi-turn images
- [ ] Stay under count, 8,000 px, per-image MB, and the 20-image 3,000 px rule
- [ ] For click/box workflows: pre-resize to the correct tier and/or set `"oversized_image": "error"`; rescale from unpadded size
- [ ] PDFs unencrypted; split dense docs; cache repeated prompts
- [ ] Never accept untrusted `file_id`s; isolate tenants by workspace; set `expires_in_seconds` when appropriate
- [ ] Code execution for sandboxed analysis; bash tool only in an isolated environment you control

## Pitfalls

- Using URL/`file_id` image or PDF sources on Bedrock or Google-managed GCP
- Mapping coordinates to the original or *padded* image after a silent server resize
- Assuming computer/browser screenshots are auto-downscaled (they error instead)
- Trusting Files API expiration as a security deletion control
- Expecting to `pip install` inside code execution (no network)
- Sharing bash-session and code-execution state

## Sources

- https://platform.claude.com/docs/en/build-with-claude/vision.md
- https://platform.claude.com/docs/en/build-with-claude/vision-coordinates.md
- https://platform.claude.com/docs/en/build-with-claude/pdf-support.md
- https://platform.claude.com/docs/en/build-with-claude/files.md
- https://platform.claude.com/docs/en/agents-and-tools/tool-use/code-execution-tool.md
- https://platform.claude.com/docs/en/agents-and-tools/tool-use/bash-tool.md