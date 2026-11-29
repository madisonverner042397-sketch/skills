---
name: "structured-outputs-and-citations"
description: "Produce schema-valid JSON with Claude structured outputs (output_config.format / json_schema) and ground answers in exact source passages with the Citations API. Use when you need parseable JSON, guaranteed tool-argument types with strict: true, or document Q&A that must show supporting quotes — and when those two features collide, because citations and structured outputs cannot be combined."
---

# Structured Outputs & Citations

Get schema-valid JSON from Claude, or ground answers in exact source passages with the Citations API. Use this skill when you need parseable JSON (extraction, routing, classifiers, tool-like function results), `output_config.format` / `json_schema`, `strict` tool inputs, or document Q&A that must show supporting quotes. Also use it when those two features collide — they are incompatible.

## Structured outputs

Without constrained decoding, JSON can be malformed, miss required fields, or use the wrong types. Structured outputs compile your schema into a grammar so the text content block is valid JSON matching the schema.

```python
response = client.messages.create(
    model="claude-opus-5-5",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Extract the contact from this email: ..."}],
    output_config={
        "format": {
            "type": "json_schema",
            "schema": {
                "type": "object",
                "properties": {
                    "name": {"type": "string"},
                    "email": {"type": "string", "format": "email"},
                },
                "required": ["name", "email"],
                "additionalProperties": False,
            },
        }
    },
)
# Parse the text block; SDKs can also bind a Pydantic / Zod type.
```

In Python SDK v1+, a raw dict passed as `output_format={...}` raises `TypeError` — use `output_config`. Passing a Pydantic model to `parse()` / `stream()` still works (the SDK sends `output_config`). No beta header is required.

Works with: Message Batches (50% off), token counting (no grammar compile), streaming, and `strict: true` tools in the same request.

**Incompatible with:** Citations (`output_config.format` + citations enabled → 400) and message prefilling.

### Schema rules (shared with strict tool use)

**Supported:** object/array/string/integer/number/boolean/null; `enum`/`const` (scalars only); `anyOf`/`allOf` with limits; `$ref` / `$defs`; `default`; `required`; `additionalProperties: false` (must be false for objects); string formats (`date-time`, `email`, `uri`, `uuid`, …); `minItems` of 0 or 1; reasonably simple regex.

**Not supported:** recursive schemas; `oneOf` (use `anyOf`); `not`; `anyOf` mixed with `type`/`properties` in the same schema object; conflicting `allOf`; complex enum values; external `$ref`; numeric constraints (`minimum`, `maximum`, `multipleOf`); `minLength`/`maxLength`; array constraints beyond `minItems` 0 or 1. Unsupported features → 400.

### Performance and hidden costs

- First use of a schema pays **grammar compile** latency; compiled grammars cache **24 hours** from last use.
- Cache invalidates if the JSON schema *structure* or the *set of tools* changes. Changing only `name` or `description` does not.
- The API injects a system prompt describing the format (small input-token bump). Changing `output_config.format` invalidates the **prompt cache** for that thread.

### Complexity limits (per request, combined across all strict tools + JSON output schemas)

| Limit | Value |
| --- | --- |
| Tools with `strict: true` | 20 |
| Optional (non-`required`) parameters | 24 |
| Parameters with `anyOf` or type unions | 16 |

Exceeding internal grammar-size limits returns 400 “Schema is too complex for compilation.” Compile timeout is 180 seconds. To simplify: mark only critical tools strict, make parameters required, flatten nested optionals, or split tools across requests/subagents.

### When the JSON may still be invalid

Always inspect `stop_reason`:

- `"refusal"` (HTTP 200, billed): safety refusal takes precedence; output may not match the schema. A property that asks for hidden chain-of-thought can cause `reasoning_extraction` — ask for a short explanation instead.
- `"max_tokens"`: truncated output may be invalid JSON — retry with a higher cap.

String `enum`/`const` capitalization is **not** guaranteed (often the first letter after a space). Compare case-insensitively; do not rely on enums that differ only by case.

## Citations

Enable `citations: {"enabled": true}` on each document block. A request cannot mix cited and non-cited documents. Claude can cite text, not images (including images inside PDFs).

The API chunks sources so Claude can point at a passage:

| Document type | Chunking | Location in the citation |
| --- | --- | --- |
| Plain text | Sentences (automatic) | `char_location`: 0-indexed char range, exclusive end |
| PDF | Extracted text, sentence-chunked | `page_location`: 1-indexed page range, exclusive end |
| Custom content | Your blocks, no further chunking | `content_block_location`: 0-indexed block range, exclusive end |

`document_index` is 0-indexed across **all** document blocks in the request (every message). `title` and `context` are sent to the model but are **not** citable — use `context` for metadata (length-limited `title` is a poor place for it).

The response may split into multiple `text` blocks; cited blocks carry a `citations` array (`cited_text`, `document_index`, `document_title`, plus the location). `cited_text` is a convenience field and **does not count** toward output tokens, or toward input tokens when you echo it later.

Token cost: a small input bump (system prompt + chunking). Cache the **top-level document** with `cache_control`; do not try to cache citation sub-blocks.

**Choosing a type:** default sentence chunking is right for ordinary prose. For bullet lists, transcripts, or RAG: one RAG chunk per plain-text document if you want sentence-level cites *inside* the chunk; use custom content if you want the chunk cited as a whole (or to control chunking yourself).

Works with prompt caching, token counting, and batches.

### Structured data *with* citations (workaround)

Because citations + `output_config.format` is a 400, prompt for one line per field and parse in your code:

```
Extract these fields: grass_color, sky_color.
Answer with one line per field in the form "field: value", and cite the document for each line.
After the colon, write only the value, with no explanation or quotation.
```

Do **not** say “return only JSON, no other text” — the call succeeds but citations often vanish. Parse `text` blocks in order, split on the first colon, and require each field to have a value **and** at least one citation (the API does not guarantee either).

## When to use which

| Need | Use |
| --- | --- |
| Guaranteed JSON for a parser | Structured outputs (`output_config.format`) |
| Guaranteed tool argument types | `strict: true` on the tool (same schema limits) |
| User-visible sources / audit trail | Citations |
| Both schema and sources | Line-oriented cited output, then parse — not both APIs at once |

## Checklist

- [ ] Objects set `additionalProperties: false` and list `required`
- [ ] Schema stays within supported JSON Schema and complexity limits
- [ ] Client handles `refusal` and `max_tokens` before parsing JSON
- [ ] Enum comparisons are case-insensitive
- [ ] Citations are enabled on every document or on none
- [ ] Documents are cached at the top-level block; citation sub-blocks are not
- [ ] Structured outputs and citations are never combined on one request
- [ ] First-schema / first-strict-tool latency is expected (grammar compile)

## Pitfalls

- Passing a raw schema dict as deprecated `output_format` in Python v1+
- Prefilling a structured-output request
- Asking a schema field for the model's hidden reasoning
- Mixing cited and non-cited documents
- Expecting images or PDF figures to be citable
- Treating `cited_text` as a billable token field, or as a guarantee of correctness

## Sources

- https://platform.claude.com/docs/en/build-with-claude/structured-outputs.md
- https://platform.claude.com/docs/en/build-with-claude/citations.md