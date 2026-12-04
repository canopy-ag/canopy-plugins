---
description: "Check that the assistant is connected to Canopy as the grower, read-only. Finds the Canopy customer connector, walks the grower through signing in if needed, and confirms which organization and what the connection can reach. Makes no changes."
---

# /canopy-connect

Confirm the assistant can reach the grower's Canopy organization. Load
[`grower-io`](../skills/grower-io/SKILL.md) first. Nothing here writes to
Canopy.

## 1. Find the connector

Look for the Canopy tools (`mcp__plugin_canopy-grower_canopy__*`, or a Canopy
connector the grower added in their assistant's settings).

If none are there: the plugin is not enabled, or the assistant needs a
restart after installing it. If the grower's assistant does not use plugins,
they can add the connector by hand with the address
`https://connect.canopy.ag/mcp`. The guide is at <https://canopy.ag/connect>.

## 2. Sign in

If the assistant offers **Connect** or **Authenticate**, the grower uses it and
signs in on Canopy's page with the account they already use for the Canopy
app, then approves what the assistant asks for. Never ask for their password
or a code in the conversation.

If sign-in does not finish, Canopy's page says why. Pass that on in one line.
If their organization has not been given access yet, the guide says how to ask
for it.

## 3. Prove it works

Make two read-only calls:

1. `ping`, to show the connector answers.
2. One small read of the grower's own data, such as `list_crews` or
   `list_locations`.

## 4. Report

Three lines at most:

- Connected, or what stopped it.
- The organization's name as Canopy returned it, and one fact read from it
  ("3 crews, 2 sites").
- What to try next: `/labor-week` or `/labor-plan`.

Do not list every tool. If the grower asks what the connection can do, answer
from the tools present and point to <https://canopy.ag/connect>.
