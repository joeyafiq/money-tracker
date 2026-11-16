# Money Tracker

A single-file budget tracker for one pay cycle at a time. No build step, no server, no account — open `index.html` and it runs.

Built for the common case: you get paid, you have X ringgit until the next pay date, and you want to know what you can spend today without running out.

## What it does

**Daily budget that rolls over.** The cycle's money is split across its days. Save RM5 today and tomorrow's budget goes up by RM5; overspend and tomorrow tightens. Each day shows `spent / base budget` with the carry-over as a separate chip, so you can see where it came from.

**Savings target.** Set an amount to keep by the end of the cycle and it's reserved up front — the daily budget is worked out from what's left after it.

**Entries.** Log by category (Food & Drink, Transport, Bills, Essentials, Fun, Investment, Other) and time of day. Edit or delete any entry in place. Quick Add saves repeat purchases as one-tap shortcuts.

**Debts.** One-off or instalments. For instalments, set the number of payments or just the monthly amount and it works out the rest. Pay early, pay a custom amount, or undo. Due dates advance monthly and clamp to the last day in short months.

**Recurring bills.** Fixed monthly costs get added to a new cycle automatically.

**Cycles carry over.** Starting a new cycle archives the current one and carries the leftover into the next, so the balance is cumulative rather than resetting.

**Backup and restore.** Export the whole state as JSON, import it back. An import can be undone, and a banner nags after a week without a backup.

## Install on a phone

Open the page in Safari (iOS) or Chrome (Android) and use **Add to Home Screen**. It then opens full-screen with its own icon.

Append `#log` to the URL for a second shortcut that opens straight to today's entry field, keyboard up.

## Data

Everything lives in the browser's `localStorage` on the device — nothing is sent anywhere, and there is no sync between devices. Clearing site data wipes it, so use the backup button and keep the JSON somewhere safe.

## Development

There is no toolchain. `index.html` holds the markup, styles and logic; `icon180.png` is the home-screen icon. Edit the file and reload.

Some things worth knowing before changing the code:

- Dates are plain `YYYY-MM-DD` strings compared lexically. All conversions go through `ymd()` and never `toISOString()` — the latter shifts a day in timezones east of UTC.
- Days are keyed by their own `date` field, not by position, so deleting one doesn't shift the rest.
- `render()` rebuilds the day list on every change; open accordions, open forms and scroll position are preserved explicitly across it.
- Old Malay category labels are migrated to the English ones on load.
