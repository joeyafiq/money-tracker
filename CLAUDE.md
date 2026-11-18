# Money Tracker — context for Claude Code

Hatim's personal budget tracker. Single file (`index.html`), no build step, no dependencies. Used daily on his iPhone as a home-screen web app. Data lives in the browser's `localStorage` only.

Hatim prefers short replies, casual Malay/English mix is fine. He tests on iPhone (Safari) in dark mode.

## Where it runs

- **Live copy:** a claude.ai artifact (`https://claude.ai/artifact/X2UTVGJYcqxeFwbv2mRz6z`). That host blocks `alert()`, `confirm()`, `prompt()`, `window.open` and outbound `fetch`. That is why the app uses its own toast (`toast()`) and modal (`showConfirm()`) — never reintroduce `alert`/`confirm`.
- **Repo:** `joeyafiq/money-tracker` (this folder). Plan is to host on GitHub Pages later. Moving host = new origin = empty `localStorage`, so users must Backup on the old URL and Restore on the new one.
- Backup uses the artifact `downloads` capability when `window.claude` exists, otherwise falls back to a normal `<a download>`.

## Data model (`localStorage` key `duit_tracker_v2`)

```
state = {
  monthNum, history: [{label, startDate, numDays, income, carriedIn, spent, endingBalance}],
  current: {
    startAmt, startDate, endDate, numDays, carriedIn, manualExtra,
    extraIncome: [{note, amt, date}],
    categoryTargets: {cat: amt}, savingsTarget,
    days: [{date: 'YYYY-MM-DD', entries: [{cat, masa, item, amt}]}]
  },
  templates: [{cat, masa, item, amt}],
  recurring: [{id, cat, item, amt}],
  debts: [{id, dir:'owe'|'owed', name, amt, note, date, paid, paidDate,
           n?, perAmt?, dueDay?, payments?: [{date, amt}]}],
  lastCat, lastMasa, lastBackupDate
}
```

Keys keep the old `duit_*` names on purpose — renaming them would wipe existing users' data.

## Rules learned the hard way

- **Dates:** always `YYYY-MM-DD` strings, compared as strings. Convert with `ymd()`. Never `toISOString()` — Malaysia is UTC+8, so it shifts dates back a day. This bug existed and was fixed.
- **Days are keyed by `date`**, not array position. `resizeDays()` rebuilds the list from the date range and keeps entries by date.
- **A cycle's calendar days are never deleted.** The ✕ on a day clears its entries. The only day that can be hidden is the last future day revealed early with "+" (`manualExtra`).
- **Escape user text** with `esc()` before putting it in `innerHTML`.
- **Inputs must be 16px** or iOS Safari zooms on focus.
- **`render()` rebuilds everything** on each change. Open weeks, open add-forms, the "More stats" toggle, the limits toggle and scroll position are saved and restored explicitly. Anything new that the user opens/expands must be preserved the same way.
- **`const` before use:** a `const` referenced inside the startup `normalize()` IIFE must be declared above it (TDZ broke the whole page once).
- Budget per day = (available − savingsTarget) ÷ days. Unspent/overspent rolls into the next day as a carry chip.
- Debt instalment due dates clamp day 29–31 to the month's last day.
- Old Malay category/time labels are migrated to English by `migrateLabels()` on load.

## How to verify a change

There are no tests. Render it in a phone-sized headless browser (393×860, dark and light), seed `localStorage` with sample state, click through the flow, and check `pageerror` is empty. Look at screenshots, not just the code.

## Open ideas (not built)

- Cloud sync via Supabase (anon key + RLS + magic-link auth); needs GitHub Pages first.

CSV export is built (More & History → Export): current cycle's entries only, since `history` keeps totals, not entries. File saving for both backup and CSV goes through `saveFile()`.
