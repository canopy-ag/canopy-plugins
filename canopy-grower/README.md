# Canopy for growers

Ask your AI assistant about your own operation in plain language, and let it
help you plan labor from your own Canopy records.

This plugin connects your assistant to your Canopy organization through the
Canopy connector, and adds labor planning on top: how last week's labor went
against your farm's own standards, and how many people the coming weeks need.

## Before you start

- A Canopy account in an organization that has been given connector access.
  To ask for access, email [hello@canopy.ag](mailto:hello@canopy.ag).
- An assistant that supports plugins, such as Claude Code or the Claude
  desktop app.

## Install

```text
/plugin marketplace add canopy-ag/canopy-plugins
/plugin install canopy-grower@canopy
```

Then run `/canopy-connect`. Your assistant opens a Canopy sign-in page: sign in
with the account you already use for the Canopy app and approve what the
assistant asks for. Your password is never given to the assistant.

If your assistant does not use plugins, you can still connect it to Canopy.
See [canopy.ag/connect](https://canopy.ag/connect).

## What you can ask

| Command | What it does |
|---|---|
| `/canopy-connect` | Checks that your assistant is connected, and to which organization. Changes nothing. |
| `/labor-week` | Last week's hours, where they went, and any work that ran faster or slower than your standard. |
| `/labor-plan` | How many people the coming weeks need, against the people on your crews. Ask "what if" to try a different volume, rate or crew size. |
| `/labor-case` | Builds the case for a labor spend: which weeks and kinds of work are short, what temps, overtime, moving people or a faster crew would cost on your own wage figures, and a one-page summary to take to the owner. |

You can also just ask, for example "how many hours did spacing take last
week?", "how many people do we need in March?" or "should we hire temps or pay
overtime for spring potting?".

## What it will and will not do

- It sees only your own organization, and only what your role in Canopy lets
  you see.
- It shows you anything it is about to record, such as labor hours, and waits
  for your yes. It asks before deleting anything, every time.
- It never starts or stops irrigation or changes valves, relays or pumps.
  Equipment stays under the controls in the Canopy app.
- Every number it gives you comes from your Canopy records. When something is
  not recorded, it says so rather than guessing.

## Turning it off

Remove the plugin, or disconnect Canopy in your assistant. It takes effect
immediately.

## Privacy

Canopy's [privacy policy](https://canopy.ag/privacy) and
[terms](https://canopy.ag/terms) cover the connector, as they do the rest of
Canopy. For help, write to [hello@canopy.ag](mailto:hello@canopy.ag).

**State posture:** Stateless. Reads your Canopy organization through the Canopy
connector, writes only what you approve, and keeps no data of its own.
