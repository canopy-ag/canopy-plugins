---
description: "Work out how many people the coming weeks need from the farm's own Canopy plan, forecast or planned tasks, and compare it with the crews' headcount. Read-only; can rerun with a changed volume, rate or crew size to show what would change."
argument-hint: "[how far ahead, e.g. 'next 4 weeks' or 'spring']"
---

# /labor-plan

Load [`grower-io`](../skills/grower-io/SKILL.md) and
[`labor-planning`](../skills/labor-planning/SKILL.md), then follow
*Looking ahead: how many people do we need?* in labor-planning.

- **Horizon:** what the grower named in `$ARGUMENTS`, or the next four weeks.
- **Source first:** say in the first line where the answer comes from: Canopy's
  labor plan, its forecast (with when it was run), or an estimate built from
  planned tasks and the farm's rates.
- **Shape:** one line per week with people needed against people on the crews,
  and the short or over weeks called out.
- **What if:** when the grower changes a number, rerun and show both versions
  side by side. Save nothing unless they ask; saving is a write.
