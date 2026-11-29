---
name: "excel-house-structure"
description: "Use whenever building a new Excel (.xlsx) workbook: applies a fixed sheet structure (README, Summary, Inputs, Data, Calculations, Checks) and layout rules on top of the xlsx skill."
---

# Excel House Structure

Every new workbook follows the same structure so anyone opening it knows where to look. This skill sits on top of the built-in **xlsx** skill: load that skill first for the mechanics (openpyxl, formulas, recalculation), then apply the rules below.

Applies to new workbooks. When editing an existing workbook, keep its structure unless the user asks to convert it.

## Sheet order (always this order)

| # | Sheet | Purpose | Required? |
|---|-------|---------|-----------|
| 1 | `README` | What the workbook is, who made it, date, how to use it, sheet list | Always |
| 2 | `Summary` | The answer: key figures and any chart, all pulled by formula from other sheets | Always |
| 3 | `Inputs` | Every assumption or value a user may change, one per row, with label, value, unit, note | When there are adjustable values |
| 4 | `Data` | Raw imported or entered records, untouched, as an Excel Table | When there is source data |
| 5 | `Calculations` | All working formulas; references Inputs and Data, never hard-coded numbers | When calculations exist |
| 6 | `Checks` | Integrity tests that each return TRUE/FALSE, plus an overall `ALL CHECKS PASS` cell | Always |

Skip optional sheets that would be empty, but never reorder or rename the ones you keep. Additional sheets go between `Calculations` and `Checks`.

## README contents

- A1: workbook title (bold, 14 pt)
- Purpose (one or two sentences)
- Created date and author / requested by
- How to use: which cells to change (always on `Inputs`), where the answer is (`Summary`)
- Sheet list with one line each
- Change log table: Date | Change | By

## Layout rules on every sheet

- Row 1: sheet title (bold, 14 pt). Row 2: one-line description. Row 3 blank. Content starts row 4.
- Header row bold with light grey fill; freeze panes below it.
- Data as Excel Tables (named, e.g. `tblSales`), not loose ranges.
- Column widths set so headers and values are readable; no `####`.
- Colour code: **blue font** = input the user may change (Inputs sheet only), **black** = formula, **green** = link pulled from another sheet.
- Number formats explicit: currency with 2 decimals, percentages as %, dates as `yyyy-mm-dd`.
- No hard-coded numbers inside formulas — put them on `Inputs` and reference them (named ranges welcome).
- No merged cells in data or calculation areas.

## Checks sheet

Include at least:
- Totals on `Summary` equal their source totals on `Calculations`/`Data`
- No error values: `=SUMPRODUCT(--ISERROR(Calculations!A1:Z1000))=0` (adjust range)
- Row counts match where data is copied or transformed
- Any domain rule the user stated (e.g. percentages sum to 100%)

End with a cell `ALL CHECKS PASS` = `AND(...)` of every check, formatted green when TRUE and red when FALSE, and link it into `Summary` so it is visible on the first real page.

## Before delivering

1. Recalculate the workbook (formulas written by openpyxl have no values until recalculated):
   `soffice --headless --convert-to xlsx --outdir recalc out.xlsx`
2. Open the recalculated copy with `data_only=True` and confirm: no `#` error values anywhere, `ALL CHECKS PASS` is TRUE, Summary figures are not blank.
3. Confirm sheet order matches the table above.
4. Deliver the recalculated file. If a check fails, say which one and why instead of calling it done.

If the verification-before-completion skill is available, follow it for this step.