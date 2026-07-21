## What I asked Claude
"Look at the three repeated tasks in the README. Sort each as a skill or an
agent, with one line of why. Then build one of them."

## The sort

1. **Clean & summarize the dataset** → **Skill**
   Why: it's the same fixed sequence of steps every time (drop empty rows,
   recompute totals, rank top 3, flag outliers, write the summary) — no
   judgment calls about *what to do next*, just careful execution of known
   steps.

2. **Build the weekly bar chart** → **Skill**
   Why: same reasoning — a fixed, repeatable transformation from cleaned
   numbers to a chart. It doesn't decide anything; it executes.

3. **Produce the full report pack (clean → chart → write-up → email,
   deciding as it goes)** → **Agent**
   Why: this one has to sequence the other two skills, decide what counts
   as "unusual" for this week's numbers, decide what the one-line takeaway
   should say, and decide whether something's off enough to hold the email
   rather than send it — real decisions with real consequences, not a
   fixed script.

## What was built
`agents/report-pack-agent.md` — the one genuine agent from the three, since
it's the only one that has to make judgment calls rather than follow a
fixed sequence.
