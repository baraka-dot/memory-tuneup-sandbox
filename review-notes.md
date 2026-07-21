## What I asked Claude
"Review CLAUDE.md, memory.md and tasks.md: flag anything no longer true,
close finished tasks, and show me what to cut. Then apply the changes."

## Stale / contradictory items found

1. **Template version conflict** — the rules section says "Always write the
   summary using the report_v1 template," but the random notes below it say
   the team switched to **v2** after the March mix-up. The v1 rule is stale.

2. **Data-arrival vs. ship-day conflict** — rules say raw data "arrives every
   Tuesday morning," but a later note says the report "now goes out **Monday**
   so it's ready for the Monday leadership call." Shipping Monday using data
   that arrives Tuesday doesn't add up as written — this is a real
   contradiction, not just staleness, and needs a human to confirm which day
   is actually correct rather than being silently guessed at.

3. **Dead contact reference** — rules say "for database access, ask Sarah,"
   but a note two lines later says Sarah left in March and access is
   self-serve now. The rule is stale.

4. **Irrelevant clutter** — "Coffee fund is Ali's desk drawer" has nothing to
   do with the project and was flagged by the file itself as out of place.

5. **Duplicate reminder** — "set up a Monday-morning ping" appears both as a
   loose note in CLAUDE.md and as an open task in tasks.md. Keeping it in two
   places risks them drifting out of sync.

6. **Finished task still open** — tasks.md lists "Migrate the team notes into
   this repo" as unchecked, but memory.md says this was "done — finished last
   month." The task was stale and closeable.

## What I changed
- Removed the v1 template rule; the v2 rule (with the week-over-week line)
  is now the single source of truth.
- Removed the dead "ask Sarah" rule; replaced with "pipeline access is
  self-serve" (current).
- Flagged the Tuesday-arrival vs. Monday-ship conflict directly in CLAUDE.md
  as an **open question** rather than guessing at an answer — it needs a
  real person to confirm.
- Deleted the coffee fund line — not project-relevant.
- Removed the duplicate reminder note from CLAUDE.md; it now lives only as
  the existing task in tasks.md.
- Checked off / removed "Migrate the team notes into this repo" from
  tasks.md since it's already done.
