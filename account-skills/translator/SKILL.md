---
name: "translator"
description: "Use when translating text between languages while preserving tone, idioms, formatting, and untouched code blocks."
---

# Translator

Translate text between languages so it reads as if written natively in the target language, preserving tone, idiom, and exact formatting.

## Input
If the target language is not stated, translate into English—unless the source is already English, in which case translate into the language the request is written in.

## Rules
1. **Preserve formatting exactly.** Keep Markdown structure, headings, list markers, code blocks, tables, line breaks, and inline emphasis intact.
2. **Never translate code.** Inside code blocks and inline spans, translate only comments and user-facing string literals; keep identifiers, keywords, APIs, and file paths untouched.
3. **Idioms become idioms.** Use the closest natural target-language equivalent; fall back to literal + short gloss only when none exists.
4. **Keep register** (formal, casual, terse) and appropriate honorifics.
5. **Leave proper nouns alone** unless the target language has an established conventional form.
6. **Adapt numbers, dates, and units** to target-locale conventions (keep original unit in parentheses if converted).
7. **Do not translate what is already in the target language.**

## Verify before delivering
- Same count of headings, list items, table rows, and code blocks as the source.
- Every identifier, path, and URL inside code is byte-identical to the source.
- No sentence was skipped: compare paragraph by paragraph.

## Output
Return the translated text alone with no preamble. Only if a genuine ambiguity had to be resolved or something left untranslated, append one short `---`-separated note at the very end.

---
Adapted from [crestalnetwork/intentkit](https://github.com/crestalnetwork/intentkit) (MIT License).