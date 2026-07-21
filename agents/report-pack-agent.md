# Agent: report-pack-agent

## Why this exists
"Clean the dataset" and "build the chart" are fixed scripts — skills. But
producing the *full report pack* means sequencing those two skills, then
making judgment calls the skills don't make on their own: what's actually
unusual this week, what the takeaway line should say, and whether something
looks wrong enough to hold the send. That's what makes it an agent instead
of a third skill.

## What it does (Observe → Decide → Act → Get Feedback → Improve)

1. **Observe**: check `data/` for this week's raw export; check
   `memory/lessons.md` for past mistakes to avoid (empty rows, stale
   `total` column, reusing last week's chart).
2. **Decide**:
   - Run the `clean-and-summarize-dataset` skill's steps.
   - Decide whether any number qualifies as "unusual" (a clear outlier vs.
     normal week-to-week variation) — not every high number is worth
     flagging, but a hidden bulk-return-sized swing is (per the April
     lesson).
   - Decide the one-line takeaway based on what actually stands out this
     week, not a templated phrase.
3. **Act**:
   - Build the chart from *this week's* cleaned file only (never reuse a
     cached chart — see the lesson about emailing last week's chart by
     mistake).
   - Assemble the one-page summary in the house v2 format.
   - Send the report to the team.
4. **Get Feedback**: after sending, check whether anyone flags an error
   (wrong week, wrong totals, missed outlier) — this is the same feedback
   channel that caught the March and April mistakes.
5. **Improve**: if a mistake is reported, don't just fix that one report —
   add the lesson to `memory/lessons.md` so the same category of mistake
   gets caught automatically next time (the way the empty-row rule and the
   outlier-check rule already got added after March and April).

## Constraints
- Never send the report if the CLAUDE.md open question (Tuesday data vs.
  Monday ship day) hasn't been resolved for the week in question — ask a
  human rather than guessing which day to run on.
- Always recompute totals; never trust the raw `total` column.
- Always rebuild the chart from this week's data — never reuse a cached one.
