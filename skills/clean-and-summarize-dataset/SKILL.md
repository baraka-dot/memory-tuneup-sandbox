---
name: clean-and-summarize-dataset
description: Use every week when a new raw sales export lands in data/week-NN-raw.csv and needs to become the weekly summary report. Also use any time someone asks to "clean the data," "recompute totals," or "summarize this week's numbers."
---

# Clean & Summarize Dataset

## When to use it
Every week, right after the raw export lands in `data/week-NN-raw.csv`, before
writing or sending the summary report.

## Steps
1. Load the CSV and drop any fully empty rows (a blank row has thrown off
   totals before — always do this first).
2. Recompute the `total` column yourself as `units × unit_price` — don't
   trust the export's `total` value, since it's often blank or stale.
3. Compute the headline number: sum of all recomputed totals, rounded to a
   whole USD number.
4. Rank products by total and take the top 3.
5. Scan for anything unusual — a number far outside the rest (e.g. a returned
   bulk order) — and flag it explicitly rather than letting it hide inside
   the headline number.
6. Write the one-page summary in the house v2 template: headline number →
   top 3 products → anything unusual → one-line takeaway.

## Example
Given `data/week-42-raw.csv`:
```
product,units,unit_price,total
Notebook,120,2.5,300
Pen,400,0.5,
Stapler,,4.0,
Desk Lamp,15,18.0,270
,,,
Marker,60,1.2,72
Whiteboard,3,45.0,
Sticky Notes,250,1.0,250
```
- Drop the fully empty row.
- Recompute totals: Notebook 300, Pen 200, Stapler → units missing, exclude
  or flag as bad data, Desk Lamp 270, Marker 72, Whiteboard 135, Sticky
  Notes 250.
- Headline: sum of valid totals = 1,227.
- Top 3: Notebook (300), Whiteboard (135) — wait, Desk Lamp (270) actually
  ranks above Whiteboard, so top 3 = Notebook (300), Desk Lamp (270), Sticky
  Notes (250).
- Unusual: Stapler has a unit price but no unit count — flag as incomplete
  data needing a follow-up, don't silently drop it from context.
- Takeaway: "Notebook led the week; Stapler's row needs a data fix before
  next week's export."
