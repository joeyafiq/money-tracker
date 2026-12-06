# Money Tracker — context for Claude Code

Hatim's personal budget tracker. Single file (`index.html`), no build step, no dependencies. Used daily on his iPhone as a home-screen web app. Data lives in the browser's `localStorage` only.

Hatim prefers short replies, casual Malay/English mix is fine. He tests on iPhone (Safari) in dark mode.

## Where it runs

- **Live copy:** a claude.ai artifact (`https://claude.ai/artifact/X2UTVGJYcqxeFwbv2mRz6z`). That host blocks `alert()`, `confirm()`, `prompt()`, `window.open` and outbound `fetch`. That is why the app uses its own toast (`toast()`) and modal (`showConfirm()`) — never reintroduce `alert`/`confirm`.
- **Repo:** `joeyafiq/money-tracker` (this folder). Plan is to host on GitHub Pages later. Moving host = new origin = empty `localStorage`, so users must Backup on the old URL and Restore on the new one.
- Backup uses the artifact `downloads` capability when `window.claude` exists, otherwise falls back to a normal `<a download>`.
- **Cloud save** (artifact capabilities `db` + `user`, declared on publish together with `downloads`): every `saveState()` stamps `state.savedAt` and, 1.2 s after the last change, writes the whole state to the viewer's private doc `data/users/<id>/state` (history without `days`); each past cycle's `days` go once to `.../state/cycles/c<N>`. On load `cloudStart()` reads first and never writes before reading: the account copy wins if it is newer or this device was never stamped (the device copy is kept in the Undo-restore slot), otherwise this device pushes. A live `onSnapshot` picks up saves from another device. Off claude.ai (GitHub Pages) it stays device-only. Use `saveLocal()` for writes that must not count as a change (normalize, label migration, the yesterday card).

## Data model (`localStorage` key `duit_tracker_v2`)

```
state = {
  monthNum, history: [{label, startDate, numDays, income, carriedIn, spent, endingBalance,
                       days?: [{date, entries}]}],   // days only on cycles archived after Nov 2026
  current: {
    startAmt, startDate, endDate, numDays, carriedIn, manualExtra,
    extraIncome: [{note, amt, date, debtId?}],   // debtId: income from a "paid for someone" debt being paid back
    categoryTargets: {cat: amt}, savingsTarget, savingsCarried,
    savingsMoves?: [{date, amt}],               // "Move to savings" during the cycle
    days: [{date: 'YYYY-MM-DD', entries: [{cat, masa, item, amt}]}]
  },
  templates: [{cat, masa, item, amt}],
  recurring: [{id, cat, item, amt, dueDay?}],   // dueDay 1-31: reminder on Today, paid once an entry has its name
  debts: [{id, dir:'owe'|'owed', name, amt, note, date, paid, paidDate,
           n?, perAmt?, dueDay?, payments?: [{date, amt}]}],
  lastCat, lastMasa, lastBackupDate,
  savedAt?,          // ms of the last real change; newest copy wins between devices
  lastCelebrated?,   // yesterday's date once its "under budget" card has shown
  swipeTipDone?,     // true once a swipe was used; hides the swipe hint on today's card
  streakCelebrated?, // last streak milestone cheered (7, 14, 30); back to 0 when the run breaks
  recapSeen?         // Monday of the week whose recap card was closed
}
```

Keys keep the old `duit_*` names on purpose — renaming them would wipe existing users' data.

## Rules learned the hard way

- **Dates:** always `YYYY-MM-DD` strings, compared as strings. Convert with `ymd()`. Never `toISOString()` — Malaysia is UTC+8, so it shifts dates back a day. This bug existed and was fixed.
- **Days are keyed by `date`**, not array position. `resizeDays()` rebuilds the list from the date range and keeps entries by date.
- **A cycle's calendar days are never deleted.** The ✕ on a day clears its entries. The only day that can be hidden is the last future day revealed early with "+" (`manualExtra`).
- **Escape user text** with `esc()` before putting it in `innerHTML`.
- **Inputs must be 16px** or iOS Safari zooms on focus. Number, date and money inputs share one style: borderless Tray, 48px, 12px radius. Date inputs also need `appearance:none; min-width:0` and a left-aligned `::-webkit-date-and-time-value`, or iOS Safari makes them wider than the card (invisible in Chrome).
- **Money fields are bank-style:** `type="text" inputmode="numeric" data-money`. A capture-phase `input` listener runs `centsFormat()`, so 1030 shows 10.30 (no dot typed). Prefill them with `moneyStr(n)`, not the raw number. New RM fields need `data-money` too.
- **`render()` rebuilds everything** on each change. Open weeks, the "More stats" toggle, the limits toggle and scroll position are saved and restored explicitly. Anything new that the user opens/expands must be preserved the same way.
- **`const` before use:** a `const` referenced inside the startup `normalize()` IIFE must be declared above it (TDZ broke the whole page once).
- **Payday starts the next cycle:** `endDate` is the day the next pay comes in, and it is NOT a day of this cycle. `numDays = cycleDays(start, endDate)` (start up to the day before payday); every count goes through `cycleDays`. The cycle has ended once `today >= endDate`; a new cycle defaults to starting on `endDate`. Cycles saved before this rule keep their payday day only while it holds entries (`normalize`).
- Budget per day = (available − `reserved(m)`) ÷ days, where `reserved` = savingsTarget + savingsCarried. Unspent/overspent rolls into the next day as a carry chip.
- **One per-day figure:** "a day until payday" is always `perDayAfter(spendable left, days incl. today, 0)`, shown with that exact wording in the hero, the sheet and More stats. `heroMode()` makes it the hero when today's carry is over 3× the daily budget (then "left today" becomes the subline); the slab holds one figure per line (number, one subline, at most one action, then "Spending pace" with its state); the hero, sheet and recap numbers use `ui-rounded` (SF Pro Rounded on iPhone), and `countHero()` counts the hero from its last value to the new one (0.45s, same hero kind only, skipped on first load and with reduced motion, a timeout sets the final value if frames pause); "left until payday" and "saved in total" live in More stats; otherwise the hero is "Left to spend today". Today's card badge reads "RMx spent · RMy left" (or "over"), the same "left today" as the hero; other days read "RMx of RMy" (base + carry), weeks "RMx spent of RMy"; never "pace", "base" or bare "+N". The Today eyebrow counts "N days left incl. today · payday Wed" (`cycleCountdown`), the same days the per-day figure divides by. More stats calls the base "Starting daily budget"; By category says "RMx more/less than last".
- Savings accumulate: on a new cycle, what was actually kept of last cycle's reserve (`min(leftover, reserved(prev))`) becomes the new `savingsCarried`, so it never turns into daily budget.
- **Move to savings:** when today's carry is at least one day's budget, the hero offers "Move RMx to savings" (`surplusOffer`, whole ringgit). It is not offered while an instalment is overdue (`anyOverdue()`), the amount leaves room for instalments due before payday (`dueBeforePayday()`, carry minus those), and a line under it says so (or that it keeps the money out of daily spending) and that it can be undone. It pushes `{date, amt}` to `savingsMoves` (undo toast). `plannedReserve(m)` (target + carried) sets the daily budget; `reserved(m)` adds the moves, so they leave "left until payday", show as saved, and carry into the next cycle. In the carry chain a move comes off `carryAllowance` on its date, so the daily budget never changes.
- The first `render()` is wrapped in try/catch so the loading skeleton always goes away; `normalize()` backfills `history`, `monthNum`, `days` for partial restore files.
- Debt instalment due dates clamp day 29–31 to the month's last day.
- **Scrolling:** `html`/`body` never scroll; `#scroller` (fixed, full screen) does. The claude.ai viewer can grow its frame to the page height, which would pin `position:fixed` things (tab bar, sheet, toasts) to the bottom of the content. Use `$('#scroller').scrollTop`, never `window.scrollTo`/`scrollY`. In a frame, `fitVisibleFrame()` watches a full-height probe with IntersectionObserver and sets `--hide-t`/`--hide-b` (how much of the frame is off screen, e.g. under the Claude app header); `#scroller`, the tab bar, sheet and toast sit on those edges. New fixed things must use them too.
- **Today order:** eyebrow, hero (`#summaryCard`), streak, due reminders, **today's card in `#todayBox`** (`#todayCard`: full accent ring, lift, larger accent "Today" title, accent-wash badge; no tint or side stripe), weekly recap, then the cycle list (`#days`, every other day, weeks closed by default). Day-card handlers are wired on the Today `section`, not `#days`, so they cover both containers. No weekend tint.
- **Layout:** four screens (`<section data-screen="today|history|money|settings">`) switched by the bottom tab bar via `showTab()`. All element ids the JS uses are kept; sections are only hidden, never re-rendered.
- **Adding an entry** happens only in the bottom sheet (`#sheet`): the tab bar's + opens it for today (with a Today/Yesterday switch), a day card's "+ Add expense" opens it for that day. The amount comes from the sheet's own keypad (`keyCents()` → `sheetCents`), never the iOS keyboard, so nothing jumps; only the note field opens the keyboard, and the keypad hides while it is focused. `html.sheet-open` locks the page behind. `logEntry()` saves to `sheetTarget()`; "Paid for someone" also pushes an `owed` debt; a shortcut chip saves in one tap. Time defaults from the clock (`masaNow()`) and shows as three segments (`#sMasa`: sunrise, sun, moon; the chosen one adds its name; tapping it again means "Any time"). All 7 categories sit in a 4-column grid of tiles (`#sCats`), never a sideways scroll. `#log` in the URL opens the sheet on load. **Editing uses the same sheet:** tapping an entry row (the whole name area, a role=button with an aria-label) calls `openSheet(date, j)`: title "Edit expense", amount prefilled on the keypad, a date picker (`#sDate`, this cycle up to today) instead of Today/Yesterday, no quick chips or paid-for-someone, "Save changes" (`saveEdit`, undoable, moves the entry if the day changed) and "Delete this expense" (`delEntry`, undoable). Rows have no ✎/✕ buttons; swipe still deletes or repeats.
- **Every money write is undoable:** a save from the sheet toasts "Undo" (removes the entry and its paid-for-someone debt); a quick chip saves in one tap only when no amount is typed, otherwise it fills category and note; "Start new cycle" shows what carries over in a `showConfirm(..., 'go')` (green button) and toasts Undo (restores the whole previous state). The new-cycle form defaults its start to the current `endDate` (the known payday) and the next pay to `addMonthStr(start, 1)`; `newCycleSummary()` lists Pay, Carried in (incl. savings kept) and Bills on separate lines, and a start before the known payday leads with "This ends Cycle N X days before your next pay" and an Ember "Start early" button. In edit mode the sheet's "until payday" preview uses `sheetEditChange()` (new minus original), not the full amount. Settings money fields use `saveSoon()` (600 ms, flushed when the app is hidden). The sheet makes `#scroller` and the tab bar `inert`, takes focus, and returns it on close. A swipe acts only on `pointerup`; `pointercancel`, `lostpointercapture`, window blur and a second finger cancel it.
- Marking a "paid for someone" debt as paid adds its amount back as Extra Income (tagged with `debtId`); unmarking removes it. Plain loans never touch the budget.
- **Bills and limits on Today:** recurring bills with a `dueDay` get a due card (`recurDueDate`, 29-31 clamp) within 3 days with a "Log it" button (`payRecur`, undoable); a bill counts as paid once this cycle has an entry with its name (`recurPaid`). Unpaid bills and instalments due before payday are held back from the save offer (`recurBeforePayday` + `dueBeforePayday`) and an overdue bill hides it (`anyOverdue`). Categories at 80%+ of their limit show a Kunyit chip in `#limitList` (Sambal when over); tapping it opens Money.
- **Payday forecast:** the pace line's state is `paydayForecast()` (past days' average for the rest of the cycle, today only for what it has not spent yet): "On pace to keep RMx" (Pandan) or "On pace to run RMx short" (Sambal); before one full day it falls back to On track / over plan.
- **Payday story:** once `today >= endDate` the slab becomes the cycle's summary (left over to spend as the hero, Spent, Kept as savings, Days under budget, Most on) with a "Start Cycle N" pill (`#startNextBtn`). There is no separate "Cycle ended" banner.
- **Lively Today:** `#weekDots` under the eyebrow is a full-width week strip: weekday letter over a 38px date circle (`weekDots()`: Pandan wash under / Sambal wash over the starting daily budget, today ringed in Dakwat, future outlined, days outside the cycle faded; aria-label spells it out). Past days and today are buttons: `jumpToDay()` opens that day's week in the cycle list, scrolls `#scroller` to the card (cards carry `data-day`) and flashes its ring. Today's card has a thin `catBar()` under the badge: today's spending split by category colour, biggest first. The category of the expense just saved (`freshKey`) grows in (`span.new`). Streak milestones 7/14/30 cheer once each and pulse the flame (`state.streakCelebrated`). An empty today card says "Nothing yet today." plus a line for the time of day.
- **Good-news moments** go through `cheer(html)` (check pop, gone after 6s): yesterday under budget, and "RMx saved" after Move to savings (hidden again on Undo).
- **Smart Today** (all read existing data, no new money logic): `budgetCtx` is filled by `render()` (spendable left, days to payday incl. today, base daily budget) and used by the sheet's "until payday" line (`perDayAfter`), the heatmap and the yesterday card. Sheet one-tap chips = shortcuts + `suggestFor()` (notes seen twice in 45 days, this time of day first). Today shows payday countdown, a streak chip (2+ days), a Monday recap card (`weekSummary`), and a one-off "yesterday under budget" card (`celebrateYesterday`). History has a day-by-day heatmap (`heatLevel`).
- **Swipe** an entry left to delete (undo toast), right to log it again today. Rows carry `data-key`; a capture-phase click guard stops the tap that ends a swipe from opening the editor.
- **Settings is a 3-step setup:** 1 Your pay (`#startAmt`), 2 Your dates (`#startDate` and `#endDate` side by side, `#daysNote` says how many days to spend), 3 Savings (optional). `#carryNote` holds `setupSummary()`: pay + left over + extra = total, minus savings = to spend, and the starting daily budget. Keep it in sync with the money model.
- **First run** (`isFresh()`: no end date, no pay, no history): Today shows a welcome card with pay, next payday and savings instead of the summary. It uses the same labels as Settings. No backup reminder until there is data; + before setup points at the welcome card.
- **Colour roles (DESIGN.md "Dompet Tenang", black and white):** Dakwat (`--accent`) only means act / you are here: add button, Save, primary buttons, active tab pill, today's ring; one Dakwat fill per screen, so selected pills and the per-debt Pay use `--accent-wash`. Pandan (`--good`) = fine (under budget, streak, savings, progress fills, pace bar). Kunyit (`--caution`) = soon: a limit at 80%+, an instalment due within 3 days (`.due`, debt meta), the last day of the cycle (`#todayEyebrow.last`), "Start early" (`showConfirm(..., 'caution')`). Sambal (`--warn`) = over budget, over limit, overdue (`.due.late`), delete. The hero sits in `.slab`, which re-points `--ink/--muted/--good/--warn/--surface-2` to on-slab values. Every text pair passes 4.5:1 in both themes (values in DESIGN.md). Buttons are pills (48px primary, 52px Save, 44px soft on Tray); radii only 8/12/16/20/28/full; font sizes only 12/13/15/17/28/48/56 plus 16 (inputs), 24 (RM prefix), 44/40 (long amounts). Heatmap states also carry a dot (over) and an aria-label with date, amount and state.
- **Icons** are inline SVG `<symbol>`s at the top of `<body>`; `catIcon(c)` / `catTile(c)` return them in the category colour. No emoji and no text glyphs (▶ ✕ ✓ ↩) in the UI: chevrons, close, check and undo come from the sprite, and every icon-only button has an aria-label. Icons mean one thing each: ✕ (`i-x`) only closes or hides, the bin (`i-bin`) removes or clears. Small round controls (`.del`, `.del-x`, `.hdr-btn`, `.icon-btn`, `.paybtn`) get an invisible 44px touch area from `::before`; wide buttons, pills, week rows and entry names have `min-height:44px`. `<option>` text can't hold SVG, so selects show plain names.
- `allEntries()` = current + archived history entries; it feeds search, note suggestions (`<datalist id="itemSuggest">`) and "vs last" in By category. `renderDue/Suggest/Search` run at the end of `render()`.
- Old Malay category/time labels are migrated to English by `migrateLabels()` on load.

## How to verify a change

Open `test.html` over http next to `index.html`: it loads the app in an iframe and checks the pure money/date/CSV functions (no data written). Add a case there when you touch that logic. For UI changes, render it in a phone-sized headless browser (393×860, dark and light), seed `localStorage` with sample state, click through the flow, and check `pageerror` is empty. Look at screenshots, not just the code.

## Open ideas (not built)

- Cloud sync via Supabase (anon key + RLS + magic-link auth); needs GitHub Pages first.

CSV export is built (More & History → Export): current cycle's entries only, since `history` keeps totals, not entries. File saving for both backup and CSV goes through `saveFile()`.

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

Rules:
- When graphify-out/graph.json exists, run `graphify query "<question>"` before your first grep, search or source-file read for a codebase question, and put this rule in every subagent prompt that explores code. Read raw files only for lines the graph or an earlier read already located. Use `graphify path "<A>" "<B>"` for relationships and `graphify explain "<concept>"` for focused concepts. When the answer is under a Markdown heading, `graphify section "<heading>"` prints that section's text, so the .md need not be opened. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `graphify update .` to keep the graph current (AST-only, no API cost).
- A committed graphify-out/graph.json is rewritten whole on every build, so a large diff to it in a pull request is expected. Do not flag it as churn or suggest skipping the graph rebuild or its hooks.
