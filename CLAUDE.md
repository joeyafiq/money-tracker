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
  monthNum, history: [{label, startDate, numDays, income, carriedIn, spent, endingBalance,
                       days?: [{date, entries}]}],   // days only on cycles archived after Nov 2026
  current: {
    startAmt, startDate, endDate, numDays, carriedIn, manualExtra,
    extraIncome: [{note, amt, date}],
    categoryTargets: {cat: amt}, savingsTarget, savingsCarried,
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
- **Money fields are bank-style:** `type="text" inputmode="numeric" data-money`. A capture-phase `input` listener runs `centsFormat()`, so 1030 shows 10.30 (no dot typed). Prefill them with `moneyStr(n)`, not the raw number. New RM fields need `data-money` too.
- **`render()` rebuilds everything** on each change. Open weeks, open add-forms, the "More stats" toggle, the limits toggle and scroll position are saved and restored explicitly. Anything new that the user opens/expands must be preserved the same way.
- **`const` before use:** a `const` referenced inside the startup `normalize()` IIFE must be declared above it (TDZ broke the whole page once).
- Budget per day = (available − `reserved(m)`) ÷ days, where `reserved` = savingsTarget + savingsCarried. Unspent/overspent rolls into the next day as a carry chip.
- Savings accumulate: on a new cycle, what was actually kept of last cycle's reserve (`min(leftover, reserved(prev))`) becomes the new `savingsCarried`, so it never turns into daily budget.
- The first `render()` is wrapped in try/catch so the loading skeleton always goes away; `normalize()` backfills `history`, `monthNum`, `days` for partial restore files.
- Debt instalment due dates clamp day 29–31 to the month's last day.
- Adding an entry goes through `logEntry()` (Save button and RM quick pills): it handles the Today/Yesterday pills on today's form and the "Paid for someone" box, which also pushes an `owed` debt.
- `allEntries()` = current + archived history entries; it feeds search, note suggestions (`<datalist id="itemSuggest">`) and "vs last" in By category. `renderDue/Suggest/Search` run at the end of `render()`.
- Old Malay category/time labels are migrated to English by `migrateLabels()` on load.

## How to verify a change

Open `test.html` over http next to `index.html`: it loads the app in an iframe and checks the pure money/date/CSV functions (no data written). Add a case there when you touch that logic. For UI changes, render it in a phone-sized headless browser (393×860, dark and light), seed `localStorage` with sample state, click through the flow, and check `pageerror` is empty. Look at screenshots, not just the code.

## Open ideas (not built)

- Cloud sync via Supabase (anon key + RLS + magic-link auth); needs GitHub Pages first.

CSV export is built (More & History → Export): current cycle's entries only, since `history` keeps totals, not entries. File saving for both backup and CSV goes through `saveFile()`.
