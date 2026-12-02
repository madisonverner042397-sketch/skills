---
name: "csv-analyzer"
description: "Analyze, clean, and chart CSV files: top N by a column, missing values, labeled charts. Use when the user refers to a .csv or .tsv file or CSV data by name or path."
---

# CSV Analyzer

## Scope
- Handles: .csv and .tsv files: ranking, missing values, cleaning, bar/line charts.
- Not for: Excel workbooks (.xlsx), databases, or PDFs. Tell the user and stop.
- If the file won't parse cleanly (wrong delimiter, junk rows above the header), say what you found before guessing.

## Paths
- `INPUT_FILE` is the user's CSV. Use the path they gave; if they only named it ("customers.csv in my downloads"), look for it and confirm the path you found.
- Write every output (charts, cleaned files, summaries) to the current working directory, never into this skill's folder.
- Name outputs after the input: `sales_2025_top3.png`, `customers_cleaned.csv`.

## Step 1: Inspect before analyzing
Load the file and look at it before doing anything else:

```python
import pandas as pd
df = pd.read_csv(INPUT_FILE, sep=None, engine="python")  # sniffs , ; \t |
print(df.shape); print(df.dtypes); print(df.head())
```

Identify the columns the request needs (e.g. which column is "revenue", which is "month"). If more than one column could fit, pick the most plausible and say which one you used.

## Step 2a: Top N + chart
Use when the user asks for the top/bottom N rows by some value, with or without a chart.

```python
import matplotlib
matplotlib.use("Agg")
import matplotlib.pyplot as plt

top = df.nlargest(N, VALUE_COL).copy()

# Time-period labels go in time order, never alphabetical.
# Set the order explicitly; don't rely on the library's default sort.
def as_time(s):
    for fmt in ("%B", "%b"):  # "March", "Mar"
        parsed = pd.to_datetime(s.astype(str).str.strip(), format=fmt, errors="coerce")
        if parsed.notna().all():
            return parsed
    parsed = pd.to_datetime(s, errors="coerce", format="mixed")  # "2025-03", dates
    return parsed if parsed.notna().all() else None

t = as_time(top[LABEL_COL])
top = top.assign(_t=t).sort_values("_t") if t is not None else top.sort_values(VALUE_COL, ascending=False)

fig, ax = plt.subplots(figsize=(7, 4.5))
bars = ax.bar(top[LABEL_COL].astype(str), top[VALUE_COL])
ax.bar_label(bars, labels=[f"{v:,.0f}" for v in top[VALUE_COL]], padding=3)
ax.set_xlabel(X_LABEL)   # e.g. "Month"         (always label both axes)
ax.set_ylabel(Y_LABEL)   # e.g. "Revenue ($)"   (include units)
ax.yaxis.set_major_formatter(matplotlib.ticker.StrMethodFormatter("{x:,.0f}"))
ax.set_title(f"Top {N} {LABEL_COL.title()}s by {VALUE_COL.title()}")
ax.spines[["top", "right"]].set_visible(False)
fig.tight_layout()
fig.savefig(OUTPUT_PNG, dpi=150)
```

Checklist before you finish:
- Both axes labeled, with units on the value axis.
- Value printed on each bar.
- Time periods in calendar order; non-time labels sorted highest to lowest.
- Exactly N bars.

In your reply, list the N items and their values in text as well, so the answer can be checked without opening the image.

## Step 2b: Missing values + cleaning
Use when the user asks about missing, blank, or bad values in a column.

```python
df = pd.read_csv(INPUT_FILE, sep=None, engine="python", dtype=str, keep_default_na=False)
col = df[COLUMN].str.strip()
placeholders = {"", "na", "n/a", "null", "none", "-", "nan"}
missing = col.str.lower().isin(placeholders)

cleaned = df.copy()
cleaned[COLUMN] = col.where(~missing, "")   # trim whitespace, blank out placeholders
cleaned.to_csv(f"{STEM}_cleaned.csv", index=False)
df[missing].to_csv(f"{STEM}_missing_{COLUMN}.csv", index=False)
```

Rules:
- Count blanks and placeholder values ("N/A", "null", "-") as missing. Report the count and the share of rows.
- Never invent values, and don't drop rows unless the user asks. Keep every row in the cleaned file, and list the affected rows in the separate `_missing_` file.
- For email columns, also count non-blank values with no "@" as malformed. Report them separately from missing, and don't change them.

In your reply, give the count up front ("12 of 340 rows (3.5%) had no email"), then name both output files.

## Step 3: Report
- Lead with the answer (the top N, or the missing count).
- Name each output file you wrote.
- Mention any judgment call you made: which column you used, how you treated placeholders, how you sorted.