---
name: labor-spend-case
description: "How to help a production manager justify a labor spend (seasonal hires, temps, overtime, or a change in how the work is done) from the farm's own Canopy labor plan. Finds the weeks and departments that are short, prices the ways to cover them with the manager's own wage figures, compares them side by side, and writes a one-page case the manager can take to the owner. Use when someone asks how many people to hire for the season, whether to use temps or overtime, what the spring will cost in labor, what a faster crew is worth, or how to make the case for more labor budget. Stands on grower-io and labor-planning; never invents a wage, a rate or a headcount."
---

# labor-spend-case

Single responsibility: **turn the farm's own labor plan into a spend decision a
production manager can defend.** Load the `grower-io` and `labor-planning`
skills first; their rules hold for every step here.

The case always has the same shape: **the gap** (which weeks, which kind of
work, how many hours and people), **the ways to cover it** (each with its hours
and its cost), and **the pick** (with what it rests on). Canopy supplies the
hours. The manager supplies the money.

## 1. Check the plan can answer

The labor plan counts demand from the work plan only. Read these first and say
plainly what is missing before you go further:

| Read | What it needs to show | If it does not |
|---|---|---|
| `list_work_plan_lines` | The season's work: each line with its dates, volume and rate, or its hours | The plan reads zero. Offer to build the lines with the manager (step 1a) |
| `list_crews` | Each crew's size, hours a week and department | Crews with no department are counted together as one group |
| `list_crew_headcount_ranges` | Seasonal hires already planned | Without them, the plan assumes every crew keeps its usual size all season |
| `list_work_types` and the farm's labor standards | A rate for each kind of volume work | Lines with no rate cannot be sized; ask for the rate or use a typed one |

### 1a. Building the work plan with the manager

If the work plan is empty or thin, build it together, one line per kind of
seasonal work: what it is, which zones or blocks, which crew, which weeks, how
many units each time (containers, flats, trees) and how fast the crew does it.
Use the farm's own labor standards where they exist; otherwise ask the manager
for the rate and say it is theirs. Send each line with `dryRun: true` first,
show the projected hours, and create it only on the manager's yes. A line, a
crew or a headcount range is a write: show it and wait.

## 2. Find the gap, by department

Read the season with `get_labor_plan` (or `preview_labor_plan` for a view the
manager has not saved), and **look at it by department** (`overBasis:
department`, `groupBy: department`).

Say why in one line: the farm-wide view adds every crew's hours together, so
an idle field crew in February can hide a potting line that is seven people
short all spring. If the manager moves people between crews freely, the
farm-wide view is the right one; ask which is true on their farm before you
call a week short.

Answer with:

- The weeks that are short, grouped into runs ("Feb 1 to Apr 30"), not one
  line per week.
- For each run: the department, hours short a week, people short a week, and
  the busiest week.
- The total hours short over the season.
- Where the spare hours are in the same weeks, by department.

Present the weeks as a small table. Round people up.

The plan answers one line per week, which is enough to find the short runs.
To see which crews have the spare hours, or the work behind a short run, ask
again for only those few weeks with `detail: full`. Do not ask for the whole
season in full: the answer gets too long to use.

## 3. Get the manager's money figures

Canopy's plan is hours, never money. Ask the manager for the figures the case
needs, all at once, and label every one as theirs in everything you write:

- Base hourly wage for the crew in question.
- What a loaded hour costs (payroll taxes, workers' comp, benefits), as a
  percentage on top of wage or as a loaded hourly figure.
- The overtime multiplier they pay (often time and a half; their state's rules
  decide).
- What a temporary worker costs an hour all in: agency bill rate, or the
  farm's own seasonal or visa-program cost including housing and travel.
- Optionally, what Canopy itself costs them for the season, if they want the
  case to net it out.

If they do not have a figure, leave that option unpriced and say so. Never
fill a wage, a markup or a benchmark from anywhere else.

## 4. Lay out the ways to cover it

Use `compare_labor_scenarios` (up to three at once; it saves nothing) so every
option comes from the same plan. The usual options:

| Option | How to model it |
|---|---|
| Hire temps or seasonal workers | `headcountChanges` on the short crew for the short weeks |
| Grow a crew by a share | `crewPercentChanges` ("15% more crew, March to June") |
| Move people from a crew with spare hours | Read the farm-wide view for the same weeks; the spare department's hours are the cover |
| Overtime | `hoursPerWeekPerPerson` (for example 50), or the short hours priced at the overtime multiplier |
| Work faster | `ratePercent` in `departmentOverrides`, for a new tool, a better layout or a bonus scheme |
| Move the work | `seasonShiftWeeks` on a department or line, where the crop allows it |

Two things to get right:

- **Date ranges count calendar days.** Crew hours are spread over all seven
  days of a week, so a hire that ends on a Friday counts as five sevenths of
  that week. End ranges on a Sunday when the people work the whole week.
- **Recheck after each change.** A scenario that covers potting may leave
  loading one person short. Read `departmentsShort` for every option, not only
  the department you were fixing.

## 5. Price each option

For each option, in one line each:

- **Hours added or saved** over the short weeks, from the scenario.
- **Cost:** those hours times the manager's figure for that kind of hour
  (temp hour, overtime hour, loaded hour). Show the working: "3,164 hours at
  your $20.80 temp rate is $65,800".
- **Weeks still short** after the option, and by how many people.
- **Cost per unit** where it helps: the option's hours divided by the units
  the plan's `makeup` shows for that work (`detail: full`, a few weeks at a
  time), times the hourly figure ("about 35 cents a container potted").

Moving people from a crew with spare hours costs no new wages, but say what it
gives up: the work that crew would otherwise do, and the training or travel it
needs. Do not price that as zero without saying so.

## 6. Write the case

One page the manager can hand on, in this order:

1. **The ask** in one sentence: "Approve 7 temporary potters Feb 1 to Apr 30,
   about $66,000."
2. **The gap:** the short runs from step 2, with the busiest week.
3. **The options:** a table of each option, its cost, and the weeks still
   short.
4. **The pick and why:** cheapest option that leaves no week short, or the
   manager's own reason if they have one.
5. **What it rests on:** the work plan's volumes and rates (and whether each
   rate is a farm standard or a typed number), the crews' sizes, and each money
   figure, marked as the manager's.
6. **How to check it in season:** record actual hours and units on the crews'
   phones or in the weekly grid, and compare each week against the plan; the
   rate the crews actually reach is what the next case should use.

Offer to save the chosen option as a named scenario (`save_labor_scenario`) so
the owner can see it in Canopy. Saving is a write: name it with the manager,
show it, and save on their yes. Applying it (saving plan settings or adding
headcount ranges) is a separate write, each shown first.

## Never

- Quote a wage, an overtime rule, a temp rate, a benchmark or another farm's
  figure that the manager did not give in this conversation.
- Call the plan a budget. It is the work the plan describes, at the rates it
  holds; say so when the case relies on it.
- Hide a short department behind the farm-wide total, or a short week behind
  a season total.
- Promise savings. Say what each option costs on the manager's figures and
  what it leaves short.
