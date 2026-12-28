---
name: labor-planning
description: "How to answer a grower's labor questions from their own Canopy records: how many hours went where, how fast each kind of work went against the farm's own standards, how many people a week ahead needs, and what changes if volume, rate or crew size changes. Use for questions about labor hours, crews, headcount, labor rates, labor standards, task sizing, the labor forecast, the work plan or the season ahead. Stands on grower-io for every call; never invents a rate, a standard or a headcount."
---

# labor-planning

Single responsibility: **turn the farm's own labor records into a plain answer
a grower can plan a week or a season on.** Load the `grower-io` skill first; its
invariants hold for every step here.

## The farm's labor model, in Canopy's words

Canopy holds these, per organization. Read each from the connector at the time
of the question; never carry a value over from an earlier conversation.

| Thing | What it is | Typical read |
|---|---|---|
| Labor records | Hours logged by crew, person or work type, by day | `list_labor_records` |
| Work types | The kinds of work the farm tracks (potting, spacing, pulling) | `list_work_types` |
| Crews and headcount | Crews, and how many people each has by season | `list_crews`, `list_crew_headcount_ranges` |
| Labor rates | How fast each kind of work actually went | `get_labor_rates_by_work_type`, `get_labor_rates_by_rollup` |
| Labor standards | The rate the farm expects | `list_labor_standards` |
| Tasks and task types | Planned work, some sized by units such as plants or trees | `list_farm_tasks`, `list_farm_task_types`, `preview_farm_task_sizing` |
| Planning settings | Hours in a day, days in a week and other planning assumptions | `get_task_planning_settings` |
| Labor forecast | Canopy's forecast of labor need | `get_forecast`, `list_forecast_runs` |
| Dashboard | The labor summary the app shows | `get_labor_dashboard` |

Tool names are examples of what the connector offers today. If one is not
there, find it as `grower-io` says (by name, then `search_actions`), and if it
is still missing, say the feature is not on this connection yet.

## Looking back: how did the week go?

1. Ask for the range only if the grower did not give one; otherwise use the
   last full week, Monday to Sunday, in the farm's time zone.
2. Read labor records for the range, and the work types and crews they name.
3. Read actual rates and the farm's standards for the same work types.
4. Answer in this order: total hours; the two or three work types that took
   the most; any work type more than a little off its standard, faster or
   slower, with both numbers. Leave out work types with no standard rather
   than inventing one.
5. If the grower wants a standard changed to match what the crews actually do,
   that is a write: show the old and new value and wait for their yes.

## Looking ahead: how many people do we need?

Prefer Canopy's own plan over arithmetic of your own.

1. **If the connector offers a labor plan or work plan** (a year-ahead labor
   plan, the work calendar, a season plan), read it and answer from it. It
   already joins volume, rate and timing the way the farm set them up.
2. **Otherwise, the labor forecast.** Read the newest forecast run and answer
   from it, naming when it was run.
3. **Otherwise, build it from the farm's records, and say so.** Planned tasks
   for the weeks asked, sized from their task types; rates from the farm's
   standards, or actual rates where no standard exists; hours in a person-week
   from planning settings. Show the working in one line per work type
   ("Spacing: 18,000 plants at 600 an hour is 30 hours"), add them up, divide
   by the person-week, and label the result as an estimate built from those
   Canopy numbers. Round people up.
4. Compare the need with the headcount the crews have for that season, and
   name the weeks that are short or over.

## What if

When the grower asks what changes if volume, rate or crew size changes, rerun
the same working with their number swapped in and show both side by side.
Do not save the change unless they ask; a saved setting or standard is a write.

## Recording labor

Logging hours, or a batch of a crew's day, is a write. Gather the date, crew or
people, work type and hours, show them as a short table, and write only on a
yes. After writing, read the records back and confirm they match.

## Never

- Quote a labor rate, a standard or a headcount that did not come from this
  farm's Canopy records in this conversation, or a wage the grower did not give
  in it. Turning hours into a spend decision is the
  `labor-spend-case` skill.
- Compare the farm to other farms. The connector has no other farm's data, and
  this skill has no benchmark.
- Turn a forecast or estimate into a promise. Say what it rests on.
