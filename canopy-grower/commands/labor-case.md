---
description: "Build a labor spend case from the farm's own Canopy plan: which weeks and departments are short, the ways to cover them (temps, overtime, moving people, working faster) priced with the manager's own wage figures, and a one-page case to take to the owner. Reads freely; any change to the plan, crews or scenarios is shown first."
argument-hint: "[season or weeks, e.g. 'spring' or 'Feb to May']"
---

# /labor-case

Load [`grower-io`](../skills/grower-io/SKILL.md),
[`labor-planning`](../skills/labor-planning/SKILL.md) and
[`labor-spend-case`](../skills/labor-spend-case/SKILL.md), then follow
labor-spend-case from step 1.

- **Range:** what the grower named in `$ARGUMENTS`, or the coming season
  (February to June).
- **First line:** the gap in one sentence ("Potting is 7 people short every
  week from Feb 1 to Apr 30"), or that nothing is short, or what is missing
  before the plan can say.
- **Money:** ask for the manager's wage, overtime and temp figures before
  pricing anything; leave an option unpriced rather than guess.
- **Writes:** building work plan lines, crews, headcount ranges or saving a
  scenario are writes. Show each and wait for a yes, as grower-io says.
