---
name: "computer-and-browser-use"
description: "Use when building or debugging Anthropic computer use or browser use toolsets, SDK drivers, safety and permissions, and sequential agent execution loops."
---

# Computer and Browser Use

Run Anthropic’s **computer use** and **browser use** toolsets: declare a toolset, loop on member `tool_use` calls, execute them in *your* environment, and return results until Claude answers in text. Use this skill for desktop/browser agent loops, batch-action handling, permissions, and the official SDK toolsets.

**Before quoting a toolset type, token count, or limit**, fetch the matching page under Sources and use what it says now; the figures below are a snapshot and the live page wins.

## The agent loop (both toolsets)

1. Add the toolset to `tools` and send a user prompt that needs a desktop or browser.
2. Claude returns one or more member `tool_use` blocks (`stop_reason: "tool_use"`). Each block’s `name` is the member (`screenshot`, `left_click`, `navigate`, …), with `toolset_name` of `"computer"` or `"browser"` and **no** `action` field.
3. Run every block **in order** (later actions usually depend on earlier ones). Return one `tool_result` per `tool_use_id` in a single user message, **echoing the same `toolset_name`**. Omitting it, or leaving any block unanswered, is an `invalid_request_error`.
4. Repeat until Claude returns text, or you hit your iteration cap.

A multi-member turn is a **batch action** (same shape as parallel tool use, but **sequential**). On the first failure: return the normal result for successes, `is_error: true` plus a description for the failed call, and `is_error: true` with the toolset’s prescribed halt text for every later block (do not run them). If a human must confirm consequential actions, check **before each block**—a batch can finish a multi-step action in one turn.

Computer results: images for `screenshot` and `zoom`; short text such as `OK` is enough for other members (`cursor_position` returns coordinates as text). Optionally attach a trailing screenshot on the last result if the batch didn’t end with one. Browser results: text (accessibility trees, page text, status) or an image for `screenshot`. Cap `read_page` output (docs: 50,000 characters) and say so in the text so Claude can narrow with `depth` or `ref`.

Current toolset types: `computer_toolset_20260801` and `browser_toolset_20260801`. A reference computer-use environment and loop live in Anthropic’s `computer-use-demo` quickstart. Prefer a model listed as supporting the toolset; enable `thinking.display: "summarized"` when debugging clicks (these models omit thinking text by default).

**Screenshots and zoom images** you send back as `tool_result` are **rejected** if they exceed the model’s vision limits—they are not auto-downscaled. Resize before returning (see vision coordinates).

## Computer use

Claude does not attach to your desktop. Your app translates member calls into actions on a sandboxed environment (typical reference stack: Xvfb, a lightweight Linux desktop, Firefox/LibreOffice, and an agent loop), often inside Docker.

**Security (do this even with Anthropic’s classifiers):**

- Dedicated VM/container, minimal privileges.
- No login credentials or other sensitive data in the environment.
- Allowlist internet egress.
- Human confirmation for real-world consequences (cookies, payments, terms of service).
- Instructed webpage/image content can conflict with your prompt (prompt injection). Classifiers scan tool returns (e.g. screenshots) and steer Claude to check the source; this is not ideal for fully unattended use—contact support to opt out, but keep the precautions. Inform end users and get consent before enabling computer use in a product.

Limitations include higher latency than a human at the keyboard, approximate click coordinates, weaker reliability on niche or multi-app tasks, scrolling/spreadsheet quirks, and limited account-creation / social impersonation. Prefer background gathering or automated testing in trusted environments.

## Browser use

Same loop, against a browser you host. Core members include navigate, read_page / find, click / type / key, screenshot, tab helpers, and optional members you enable in `configs`. Targets are either an accessibility `ref` from `read_page`/`find` or a viewport coordinate. Track tabs with `browser_state` when you have more than one.

**Security:** treat the browser as untrusted content and an egress path. The SDK’s “run the toolset safely” guidance: write a **URL policy** for `navigate` (allowlist hosts; raise `ToolError` to refuse—this is *not* a network control), intercept requests in the driver, put egress policy on the container, confine uploads/downloads, gate consequential members, and isolate the browser host. A `file:` URL can read the browser host; a `javascript:` URL can run script even when `javascript_exec` is off—egress rules do not stop either. Hosted/remote browsers still need your policy.

Declaring `browser_toolset_20260801` with default members adds about **6,600** input tokens (about 6,670 on Sonnet 5, about 6,610 on other supported models). Enabling all optional members adds ~880; disabling members with `configs` reduces the count. Screenshots/zoom are billed as image input; trees and page text as input tokens. The live browser, downloads, and uploads stay in *your* environment. The tool is ZDR-eligible; returned screenshots/text follow standard retention (or your ZDR arrangement).

## SDK toolsets

The official SDK can run a **driver** for browser use (and a computer toolset driver): provider-supplied drivers, custom drivers, hooks, streaming start of calls, and `url_policy`. You can use **both toolsets in one request**. Computer SDK notes: scale coordinates and image sizes to the model’s vision tier; validate inputs; apply the same isolation rules. A URL policy is an example, not a finished production control—you own making it safe.

## Checklist

- [ ] Correct toolset type and a model that supports it
- [ ] Loop until text or a max iteration; answer *every* member call with matching `toolset_name`
- [ ] Run batch actions in order; halt later calls on first failure with the documented error text
- [ ] Resize screenshot/zoom results yourself; optionally force `oversized_image: error` on other images
- [ ] Sandbox the desktop/browser; allowlist egress; confirm consequential actions
- [ ] Browser: URL policy + network egress controls; block or specially handle `file:` and `javascript:`
- [ ] Set `display: "summarized"` when debugging mis-clicks

## Pitfalls

- Executing a batch in parallel, or stopping after the first `tool_use` block
- Forgetting `toolset_name` on results
- Sending oversized screenshots back (validation error, not auto-resize)
- Letting the model reach the open internet or credentials
- Treating a URL policy as a substitute for container egress rules
- Assuming computer-use latency is interactive-human-speed

## Sources

- https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool.md
- https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool.md
- https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-sdk.md