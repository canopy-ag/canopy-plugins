---
name: grower-io
description: "The contract for working with a grower's own Canopy data through the Canopy customer connector (https://connect.canopy.ag/mcp). Use before any Canopy question or change: finding the connector's tools, signing in, reading the farm's records, recording work, and what the connector never does. Covers: where the tools come from (the Canopy plugin's connector or one the grower added in their assistant's settings), the one-organization rule, reads versus writes versus deletes, how to find a tool that is not listed by name, the equipment boundary, and how to answer when a tool or a permission is missing."
---

# grower-io

Single responsibility: **reach the grower's own Canopy records safely, and say
plainly what came from Canopy.** Every other Canopy skill and command stands on
this one.

## Invariants

1. **Canopy is the record.** Every number, name, crew, zone or date in an
   answer comes from a Canopy tool call made in this conversation. Never fill
   a gap from memory, from an earlier conversation, or from a typical farm.
   When Canopy does not have it, say so.
2. **One organization: the grower's own.** The connector serves only the
   organization the grower signed in to, within their role. Never pass another
   organization's name or id, and never offer to look at another farm.
3. **Reads are free; writes are shown first; deletes are confirmed each time.**
   Before any tool that creates or changes a record (a task, a labor entry, a
   crew, a work type, a setting), show the grower exactly what will be written
   and wait for their yes. A delete names the exact record and waits for a yes
   to that record alone. A yes covers what was shown and nothing more.
4. **Never operate equipment.** Starting, stopping, pausing or skipping
   irrigation, and changing valves, relays or pumps, are not offered on the
   customer connector by design. If the grower asks, say that equipment stays
   under the controls in the Canopy app. Do not look for a way around it.
5. **Nothing leaves.** Do not copy the farm's records into files, notes or
   other tools unless the grower asks for that exact thing.

## Where the tools come from

The connector is the same whichever way it was added:

- **With the Canopy plugin:** tools appear as `mcp__plugin_canopy-grower_canopy__<tool>`.
- **Added by hand** in the assistant's settings (in Claude: Settings, then
  Connectors, then Add custom connector, with the address
  `https://connect.canopy.ag/mcp`): tools appear under the name the grower
  gave it.

Use whichever is present. If both are, use one and say which. If neither is,
ask the grower to connect Canopy in their assistant's settings; with the plugin,
`/canopy-connect` walks them through it.

## Signing in

The grower signs in on Canopy's own page, with the account they already use
for the Canopy app, and approves what the assistant asks for. Never ask for a
password, a code or a key in the conversation. If a call answers that the
connection needs signing in again, ask the grower to reconnect in their
assistant, then carry on.

## Finding a tool

Tool names are the connector's, and they grow as Canopy ships. Look up what is offered at the time rather than assuming:

1. **By name.** Look for a tool whose name says what you need
   (`list_labor_records`, `get_weather_forecast`).
2. **Through the catalog.** If no tool has that name, the connector's
   `search_actions` finds a Canopy action by what it does, and
   `execute_read_action` / `execute_write_action` run it. The same write and
   delete rules apply to these.
3. **Not there.** If neither finds it, the feature is not on the grower's
   connection yet. Say that in one line and offer what is there. Do not
   approximate it with arithmetic of your own and present the result as
   Canopy's.

## When a call fails

| What comes back | What it means | What to say |
|---|---|---|
| A sign-in or authorization error | The connection lapsed | Ask the grower to reconnect in their assistant |
| A permission refusal | Their role does not include this | Name what was refused; their Canopy admin can change roles |
| A feature switched off | Not turned on for their organization | Say so; their Canopy contact can ask for it |
| Empty results | Nothing recorded for that range | Say nothing is recorded; never treat an error as empty |
| Anything else | A Canopy problem | Say it failed and offer to file it with the Canopy team through the connector's request tool, after checking the wording with the grower |

## Reporting a problem or asking for a feature

The connector can file a bug, a feature request or a question with the Canopy
team. Draft the wording, show it, and file it only on the grower's yes. Quote
back the reference it returns.

## Where help lives

The grower's guide to connecting is on Canopy's own site:
<https://canopy.ag/connect>. Point to it rather than restating it.
