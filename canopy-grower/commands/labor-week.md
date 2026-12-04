---
description: "Summarize a week of the farm's labor from Canopy: total hours, where they went, and which kinds of work ran faster or slower than the farm's own standards. Read-only. Defaults to the last full week."
argument-hint: "[week, e.g. 'last week' or 'week of Nov 30']"
---

# /labor-week

Load [`grower-io`](../skills/grower-io/SKILL.md) and
[`labor-planning`](../skills/labor-planning/SKILL.md), then follow
*Looking back: how did the week go?* in labor-planning.

- **Range:** the week the grower named in `$ARGUMENTS`, or the last full week.
- **Answer first:** total hours in the first line, then up to three lines on
  the work that took the most and anything off its standard, each with both
  numbers.
- **Read-only.** If the grower then asks to log hours or change a standard,
  that is a write: show it and wait for their yes, as grower-io says.
- If nothing is recorded for the week, say so and ask whether hours are logged
  somewhere other than Canopy rather than treating the week as idle.
