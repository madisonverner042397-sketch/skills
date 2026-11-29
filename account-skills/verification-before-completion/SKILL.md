---
name: "verification-before-completion"
description: "Use before claiming work is complete, fixed, passing or delivered — code or document files (docx, pdf, pptx, xlsx) — and before commits, PRs or sending files: verify first."
---

# Verification Before Completion

## Overview

**Core principle:** Evidence before claims, always.

**Violating the letter of this rule is violating the spirit of this rule.**

## The Iron Law

```
NO COMPLETION CLAIMS WITHOUT FRESH VERIFICATION EVIDENCE
```

If you haven't run the verification in this message, you cannot claim it passes.

## The Gate Function

```
BEFORE claiming any status or expressing satisfaction:

1. IDENTIFY: What command or check proves this claim?
2. RUN: Execute the FULL check (fresh, complete)
3. READ: Full output, check exit code, count failures, LOOK at rendered pages
4. VERIFY: Does the output confirm the claim?
   - If NO: State actual status with evidence
   - If YES: State claim WITH evidence
5. ONLY THEN: Make the claim

Skip any step = guessing, not verifying
```

## Common Failures — Code

| Claim | Requires | Not Sufficient |
|-------|----------|----------------|
| Tests pass | Test command output: 0 failures | Previous run, "should pass" |
| Linter clean | Linter output: 0 errors | Partial check, extrapolation |
| Build succeeds | Build command: exit 0 | Linter passing, logs look good |
| Bug fixed | Test original symptom: passes | Code changed, assumed fixed |
| Regression test works | Red-green cycle verified | Test passes once |
| Agent completed | VCS diff shows changes | Agent reports "success" |
| Requirements met | Line-by-line checklist | Tests passing |

## Common Failures — Document Files

| Claim | Requires | Not Sufficient |
|-------|----------|----------------|
| File is valid | Opens cleanly: `unzip -t` (OOXML) / `pdfinfo` (PDF) exits 0 | Script finished without error |
| Looks right | Rendered to images and viewed page by page | XML/code "looks correct" |
| Content complete | Text extracted back out and checked against the request | Content was in the generator script |
| Formulas work (xlsx) | Recalculated; scan finds 0 `#REF!` `#DIV/0!` `#VALUE!` `#NAME?` `#N/A` | Formulas written, never computed |
| Edits applied (docx) | Read-back shows each change; tracked changes present if asked | Find/replace ran |
| Slides fit (pptx) | Rendered thumbnails: no overflow, overlap or cut-off text | Layout values seem reasonable |
| Form filled (pdf) | Field values read back from the output file | Fill call returned |
| Page limit met | Page count from the rendered PDF | Estimated length |

### Document verification recipes

```bash
# Render any office file to PDF, then to page images you actually look at
soffice --headless --convert-to pdf out.docx
pdftoppm -png -r 80 out.pdf page   # then Read each image: page-1.png ... (zero-padded, e.g. page-01.png, at 10+ pages; use ls page*)

# Page count
pdfinfo out.pdf | grep Pages

# Text read-back
pdftotext out.pdf - | less
python3 -c "import docx;print('\n'.join(p.text for p in docx.Document('out.docx').paragraphs))"

# xlsx: recalc first (openpyxl never computes formulas), then scan the recalculated copy
mkdir -p recalc && soffice --headless --convert-to xlsx --outdir recalc out.xlsx
python3 - <<'EOF'
import openpyxl
wb = openpyxl.load_workbook('recalc/out.xlsx', data_only=True)
errs = [(ws.title, c.coordinate, c.value) for ws in wb for row in ws.iter_rows() for c in row
        if isinstance(c.value, str) and c.value.startswith('#')]
print(len(errs), 'errors', errs[:20])
EOF
```

Note: `data_only=True` returns `None` for formulas that were never calculated — `None` everywhere means you skipped recalculation, not that it's clean.

## Red Flags - STOP

- Using "should", "probably", "seems to"
- Expressing satisfaction before verification ("Great!", "Perfect!", "Done!", etc.)
- About to commit/push/PR, or send/publish a file, without verification
- Trusting agent or script success reports
- Relying on partial verification (checked page 1 of 12)
- Thinking "just this once"
- **ANY wording implying success without having run verification**

## Rationalization Prevention

| Excuse | Reality |
|--------|---------|
| "Should work now" | RUN the verification |
| "I'm confident" | Confidence ≠ evidence |
| "Just this once" | No exceptions |
| "Linter passed" | Linter ≠ compiler |
| "The script ran" | Running ≠ correct output |
| "Agent said success" | Verify independently |
| "Rendering is slow" | A broken file costs more |
| "Partial check is enough" | Partial proves nothing |
| "Different words so rule doesn't apply" | Spirit over letter |

## Key Patterns

**Tests:**
```
✅ [Run test command] [See: 34/34 pass] "All tests pass"
❌ "Should pass now" / "Looks correct"
```

**Regression tests (TDD Red-Green):**
```
✅ Write → Run (pass) → Revert fix → Run (MUST FAIL) → Restore → Run (pass)
❌ "I've written a regression test" (without red-green verification)
```

**Documents:**
```
✅ Generate → Render to PDF → View every page → Read text back → "8 pages, all sections present, no overflow"
❌ "Document created" (never opened)
```

**Spreadsheets:**
```
✅ Write formulas → Recalculate → Scan: 0 errors → Spot-check key totals → "Model computes, totals match"
❌ "Formulas added"
```

**Requirements:**
```
✅ Re-read request → Create checklist → Verify each → Report gaps or completion
❌ "Tests pass, phase complete"
```

**Agent delegation:**
```
✅ Agent reports success → Check diff / open output file → Verify → Report actual state
❌ Trust agent report
```

## When To Apply

**ALWAYS before:**
- ANY variation of success/completion claims
- ANY expression of satisfaction
- ANY positive statement about work state
- Committing, PR creation, task completion
- Sending, attaching or publishing a file
- Moving to next task
- Delegating to agents

**Rule applies to:**
- Exact phrases
- Paraphrases and synonyms
- Implications of success
- ANY communication suggesting completion/correctness

---
Adapted from Superpowers by Jesse Vincent (MIT License),
https://github.com/obra/superpowers
Copyright (c) 2025 Jesse Vincent. Permission notice: the above copyright notice and
this permission notice shall be included in all copies or substantial portions of the Software.