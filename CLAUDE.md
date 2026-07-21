# CLAUDE.md — Weekly Sales Summary

## About this project
We turn each week's raw sales export into one clean summary report — the same shape, every week.

## Conventions / rules
- Raw data arrives every **Tuesday** morning in `data/`.
- ⚠️ **Open question:** the report is now said to go out **Monday** (for the
  Monday leadership call) — but that's before Tuesday's data arrives. This
  needs a human to confirm which day is actually correct; don't assume.
- Always write the summary using the **v2 template** — adds a
  "week-over-week change" line at the top (switched after the March mix-up).
- Currency is USD; round to whole numbers.
- Drop empty rows before doing any totals.
- Database/pipeline access is self-serve (Sarah, who used to own it, left
  the team in March).
- Keep the summary to one page.

## House format for the summary
1. Headline number (total sales)
2. Top 3 products
3. Anything unusual (outliers)
4. One-line takeaway
