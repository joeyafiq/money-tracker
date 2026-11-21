# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

- **Today:** one person, the owner, logging every expense on an iPhone through the day. Opened from the home screen (Safari, dark mode) as a claude.ai artifact. Paid once per cycle and wants to know, at any moment, how much can still be spent today without running short before the next pay.
- **Later (confirmed intent):** a public app for other people in Malaysia with the same job: salaried people who live payday to payday and track spending in ringgit. Not built for multiple users yet.

## Product Purpose

Money Tracker turns one pay cycle's money into a daily allowance and keeps it honest as you spend. Success is answering "what can I spend today?" at a glance, logging an expense in a few seconds, and reaching payday without running out, with savings intact.

## Positioning

Budgeting runs on the **pay cycle** (payday to next payday), not the calendar month. The cycle's money, minus savings set aside, is split into a **daily budget that rolls over**: spend less today and tomorrow's budget grows; overspend and it shrinks. Leftover money carries into the next cycle, and savings stay reserved instead of leaking back into spending money.

## Operating Context

- Used many times a day on a phone, often one-handed and in a hurry (after a meal, after a ride).
- Currency is ringgit (RM). Dates follow Malaysia time (UTC+8). Everyday entries are local: nasi lemak, Grab, roti canai, phone bills.
- A cycle starts on payday and ends the day before the next pay. Bills that repeat each month are added at the start of a cycle.
- Debts are part of daily life: instalments owed (car, purchases) and money owed back by friends after paying for them.

## Capabilities and Constraints

- **Built:** pay-cycle setup, daily budget with rollover, savings target and savings carried from past cycles, expense logging by category and time of day, quick shortcuts and suggestions from history, Today/Yesterday logging, moving entries between days, swipe to delete or repeat, recurring bills, extra income, category limits, debts (one-off and instalments, owed and owed-to-me), due reminders, weekly recap, streak, history search, day-by-day heatmap, comparison with last cycle, CSV export, backup/restore, and cloud save to the viewer's claude.ai account.
- **Technical:** a single `index.html` with no build step and no dependencies. Hosted as a claude.ai artifact, which blocks `alert()`, `confirm()`, `prompt()`, `window.open` and outbound `fetch`. Data lives in the browser's `localStorage` and, on claude.ai, in the viewer's private artifact storage.
- **Language:** the interface is in English.
- **Undecided:** where the public version will be hosted (GitHub Pages is the current idea), how other people would sign in and sync (Supabase is the current idea), and anything about pricing or monetization.

## Brand Commitments

- Name: **Money Tracker**.
- Home-screen icon: `icon180.png`.
- Interface copy in plain English.

## Evidence on Hand

- Real usage by the owner only. No other users, testimonials, reviews, press or metrics exist; future work must not invent any.
- `README.md` describes the features and the daily-budget mechanism.

## Product Principles

1. **Today's number first.** Every screen starts from what can be spent today; detail comes after.
2. **Logging takes seconds.** An expense must be faster to log than to forget.
3. **Never lose money data.** Saving is automatic, changes are undoable, and a newer copy is never overwritten by an older one.
4. **Honest money math.** Savings stay reserved, carry-over is visible, and nothing hides a shortfall.
5. **Built for the phone in one hand.** Large targets, no fiddly input, no zooming.
