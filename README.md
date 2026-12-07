# ACA Transfers Tracker

Live floor board for the **As Cool As (ACA)** campaign. One HTML file, no build step,
no dependencies beyond Google Fonts.

Client rule it enforces: **1 transfer per agent per hour**, or ACA logs out the agent
and the user code they are signed in on.

## What it shows

- **Floor map** — PC14→PC08 down the left row, PC07→PC01 down the right, TL at the bottom.
  Each seat shows the agent name, the login code, the running total, the buffer or deficit,
  and an hour-by-hour strip.
- **Agent ranking** — credit follows the person across seat swaps.
- **User ranking** — credit stays with the login code, which is what ACA actually logs out.
- **Hour countdown** — amber inside the alarm window, red inside 5 minutes.

## Colour rule

Compared against `hour_number x transfers_required_per_hour`:

| cumulative transfers | state  | meaning |
|---------------------|--------|---------|
| more than required  | green  | has a buffer |
| exactly required    | yellow | met it, nothing in hand |
| less than required  | red    | logout risk |

So 4 transfers banked in hour 1 holds green through hour 3, turns yellow in hour 4,
red in hour 5.

## Alarm

When a seat is red and the hour has 15 minutes or less left, a siren repeats and the
card pulses. Each screen presses **Alarm armed** once — browsers block sound until a
click. The dropdown beside it sets scope: the TL watches the whole floor, an agent
picks their own PC.

## The connected sheet

The ACA form responses sheet is already wired in as the default, so every screen
picks it up with nothing to configure:

| setting | value |
|---|---|
| columns | `Timestamp` (0), `Agent name` (1), `User` (2) |
| transfers per row | 1 — the form has no count column |
| date order | Day/Month/Year |
| poll interval | 60s |
| endpoint | `gviz/tq?tqx=out:csv`, which sends `Cache-Control: no-store` |

A row keeps **both** identities as submitted: the login code it was sent on and the
name that sent it. Agents regularly work a code that is not their own, so the user
board counts by code (what ACA logs out) and the agent board counts by name — the same
row can land in different positions on the two boards, which is correct.

To point it at a different sheet, Settings → **Live Google Sheet** → paste either link:

- the normal sheet link (`.../spreadsheets/d/<ID>/edit#gid=0`), or
- a *publish to web* CSV link.

A normal link is rewritten to Google's `gviz` CSV endpoint, which is **not cached** and
reflects a form submission within seconds. A *publish to web* link can lag up to five
minutes, so prefer the normal link. The sheet must be viewable by anyone with the link.

Columns are detected on the first successful read (timestamp / agent or user / count)
and can be corrected by index in the same panel. Rows outside the shift window, or
carrying a name or code not on the roster, are skipped.

> **This only works on an ordinary web host.** Claude artifacts run under a Content
> Security Policy that blocks `fetch` to every external host, so the published-artifact
> copy falls back to the **Import sheet** paste box. The code is identical; only the host
> differs.

## Hosting on GitHub Pages

The repository must be **public** for Pages on a free plan.

1. Settings → Danger Zone → Change visibility → Public
2. Settings → Pages → Source: *Deploy from a branch* → `main` / `/ (root)` → Save
3. Open `https://<user>.github.io/as-cool-as/`

## Storage

Roster, shift window and sheet settings persist in the browser (`localStorage`) on the
Pages copy, and in shared artifact storage on the Claude copy. With the sheet connected,
the sheet is the source of truth and every screen converges on it; the `+` buttons on
each seat are local adjustments on the Pages copy.

## Shift window

Defaults to **16:30 → 01:30 Cairo**, which is 9 hours, so the end-of-day target computes
to 9 per agent. Set the end time to **00:30** in Settings for an 8-transfer day.
Shift start, end, transfers required per hour and the alarm threshold are all editable.
