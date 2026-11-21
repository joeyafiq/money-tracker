---
name: Money Tracker
description: A calm pay-cycle budget for the phone in your hand.
colors:
  ringgit-green: "#2f6b4f"
  ringgit-green-dark: "#5fa883"
  on-green: "#ffffff"
  on-green-dark: "#0e1512"
  ember: "#a84d26"
  ember-dark: "#e08a5c"
  ember-wash: "#f6e6dc"
  ember-wash-dark: "#2e211a"
  ledger-paper: "#f6f4ee"
  ledger-paper-dark: "#121714"
  page-white: "#ffffff"
  page-white-dark: "#1a211c"
  tray: "#eeede6"
  tray-dark: "#222a24"
  ink: "#1c2b24"
  ink-dark: "#edf1ee"
  sage-muted: "#5f6d66"
  sage-muted-dark: "#93a39a"
  rule-line: "#dfdbce"
  rule-line-dark: "#2b342e"
  cat-food: "#e0915a"
  cat-transport: "#5b9bd5"
  cat-bills: "#9b7fd1"
  cat-essentials: "#4fb3a9"
  cat-fun: "#d9739a"
  cat-investment: "#6ba586"
  cat-other: "#9a9a8f"
typography:
  display:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "54px"
    fontWeight: 700
    lineHeight: 1.04
    letterSpacing: "-0.035em"
    fontFeature: "\"tnum\" 1"
  headline:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "28px"
    fontWeight: 700
    letterSpacing: "-0.02em"
  title:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "16px"
    fontWeight: 700
  body:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.4
    fontFeature: "\"tnum\" 1"
  label:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "12.5px"
    fontWeight: 600
  keypad:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "24px"
    fontWeight: 600
rounded:
  sm: "8px"
  md: "12px"
  lg: "14px"
  save: "16px"
  xl: "18px"
  sheet: "24px"
  pill: "20px"
  round: "50%"
spacing:
  xs: "6px"
  sm: "8px"
  md: "12px"
  lg: "16px"
  gutter: "18px"
components:
  button-primary:
    backgroundColor: "{colors.ringgit-green}"
    textColor: "{colors.on-green}"
    rounded: "{rounded.sm}"
    padding: "10px 14px"
  button-save:
    backgroundColor: "{colors.ringgit-green}"
    textColor: "{colors.on-green}"
    rounded: "{rounded.save}"
    padding: "15px"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.sage-muted}"
    rounded: "{rounded.sm}"
    padding: "10px 12px"
  card:
    backgroundColor: "{colors.page-white}"
    rounded: "{rounded.xl}"
    padding: "16px"
  field:
    backgroundColor: "{colors.tray}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    padding: "11px 13px"
  chip:
    backgroundColor: "{colors.tray}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
    padding: "9px 12px 9px 10px"
  chip-selected:
    backgroundColor: "{colors.page-white}"
    textColor: "{colors.ink}"
    rounded: "{rounded.lg}"
  keypad-key:
    backgroundColor: "{colors.tray}"
    textColor: "{colors.ink}"
    typography: "{typography.keypad}"
    rounded: "{rounded.lg}"
    height: "52px"
  add-button:
    backgroundColor: "{colors.ringgit-green}"
    textColor: "{colors.on-green}"
    rounded: "{rounded.xl}"
    size: "54px"
  tab:
    textColor: "{colors.sage-muted}"
  tab-active:
    textColor: "{colors.ringgit-green}"
---

# Design System: Money Tracker

## Overview

**Creative North Star: "The Calm Ledger"**

Money Tracker should feel like a well-kept money book that never raises its voice. One number leads every screen: what you can still spend today, set large in the system face with tabular digits. Everything around it is quiet: soft paper backgrounds, borderless white pages laid on top, a single green that means "this is your money, it is fine", and one ember tone that only appears when something needs attention.

The interface is dense enough for daily logging but never busy. Sections sit on tonal layers rather than boxes and lines; depth is reserved for the few things that float above the page (the tab bar, the add sheet, the add button, toasts). Motion is short and functional: a sheet that slides up once and stays, an amount that pulses on each keypress, a check that pops when yesterday came in under budget.

Light and dark are equal citizens. The owner uses dark mode daily, so every token has a dark value tuned for it, not inverted from light.

**Key Characteristics:**
- One hero number per screen; supporting figures stay smaller and muted.
- Tonal layering over borders: paper, then white page, then tray for inputs and keys.
- One accent (Ringgit Green) for money that is fine and for every primary action; Ember only for over-budget, overdue and destructive states.
- Category colours are data, used on icons, tiles, bars and dots, never on chrome.
- Line icons (1.7px stroke, rounded caps) in place of emoji.

## Colors

A green-biased neutral ledger with one confident money green and a single warm warning tone.

### Primary
- **Ringgit Green** (light `{colors.ringgit-green}`, dark `{colors.ringgit-green-dark}`): the only action colour. Primary buttons, the Save button, the add button in the tab bar, the active tab, selected switches, "under pace" and "within budget" states, and the fill of progress bars. Text on it uses On-Green.

### Secondary
- **Ember** (light `{colors.ember}`, dark `{colors.ember-dark}`): over budget, overdue, over limit, delete. Its wash (**Ember Wash**) backs the due-reminder card. Good news (the streak, spending less than last cycle) is Ringgit Green; owing money that is not yet late, and spending more than last cycle, stay neutral.

### Neutral
- **Ledger Paper** (`{colors.ledger-paper}` / `{colors.ledger-paper-dark}`): the page background behind everything.
- **Page White** (`{colors.page-white}` / `{colors.page-white-dark}`): cards, the sheet, selected chips and segments.
- **Tray** (`{colors.tray}` / `{colors.tray-dark}`): inputs, keypad keys, unselected chips, segment track, empty heatmap days.
- **Ink** (`{colors.ink}` / `{colors.ink-dark}`): primary text and the hero number.
- **Sage Muted** (`{colors.sage-muted}` / `{colors.sage-muted-dark}`): labels, secondary figures, inactive tabs, the "RM" prefix.
- **Rule Line** (`{colors.rule-line}` / `{colors.rule-line-dark}`): hairline dividers between rows and the tab bar's top edge.

### Category palette
Seven fixed hues, one per spending category: Food & Drink `{colors.cat-food}`, Transport `{colors.cat-transport}`, Bills `{colors.cat-bills}`, Essentials `{colors.cat-essentials}`, Fun `{colors.cat-fun}`, Investment `{colors.cat-investment}`, Other `{colors.cat-other}`. They colour the category icon, its tile (the hue at 16% over the surface), category bars and chips. The same values work in both themes.

### Named Rules
**The One Green Rule.** Ringgit Green is the only colour that says "act" or "fine". No second accent, no gradients on controls.

**The Ember Means Trouble Rule.** Ember appears only when money is over, late or about to be deleted. If nothing is wrong, the screen has no Ember on it.

**The Categories Are Data Rule.** Category hues never colour buttons, headers or backgrounds; they mark which category a number belongs to.

## Typography

**Display Font:** the system UI face (SF Pro on iPhone), with Segoe UI and Roboto as fallbacks.
**Body Font:** the same system face.

**Character:** one native family at different weights and sizes, so the app reads like part of the phone. Every money figure uses tabular digits so columns of ringgit line up.

### Hierarchy
- **Display** (700, 54px, line-height 1.04, -0.035em): the hero "left to spend today" number and the sheet's amount. The "RM" before it is set at 24px, 600, in Sage Muted. Shrinks to 42px for amounts longer than eight characters.
- **Headline** (700, 28px, -0.02em): screen titles (History, Money, Settings) and the welcome card.
- **Title** (700, 16px): card titles, sheet title (17px), day titles (14.5px).
- **Body** (400, 14px, 1.4): row text, hero subline, sheet hints. Rows use 13.5 to 15px.
- **Label** (600, 12.5px): stat labels, chips, toasts and tab labels (10.5px, 500).
- **Keypad** (600, 24px): the sheet's number keys.

### Named Rules
**The 16px Floor Rule.** Every input renders at 16px or larger, or iOS Safari zooms the page on focus.

**The Tabular Money Rule.** Anything that shows ringgit uses tabular figures.

## Layout

A single phone-width column (max 560px) with an 18px side gutter that also respects the phone's safe areas. The page itself never scrolls: a full-screen scroller holds the content so the tab bar, the add sheet and toasts stay pinned to the screen inside the claude.ai viewer. Bottom padding of 96px plus the safe area keeps the last card clear of the tab bar.

Four screens (Today, History, Money, Settings) sit side by side in the DOM and are shown one at a time by the tab bar. Today reads top to bottom: date and payday countdown, the hero number, pace bar, streak, due reminders, weekly recap, then the cycle's days grouped by week. Spacing steps are 6, 8, 12 and 16px, with 10 to 14px between stacked cards.

## Elevation & Depth

Flat by default. Surfaces separate by tone (paper, white page, tray), not by shadow or border. Shadows exist only on things that float over the page.

### Shadow Vocabulary
- **Sheet lift** (`box-shadow: 0 -10px 40px rgba(0,0,0,.18)`): the add-expense sheet over the dimmed page.
- **Green glow** (`box-shadow: 0 6px 18px color-mix(in srgb, var(--accent) 35%, transparent)`): the add button in the tab bar.
- **Toast lift** (`box-shadow: 0 6px 20px rgba(0,0,0,.3)`): toasts and the confirm dialog.
- **Segment nub** (`box-shadow: 0 1px 3px rgba(0,0,0,.12)`): the selected half of a segmented control.

The tab bar has no shadow; it uses a translucent surface with an 18px backdrop blur and a hairline top border.

### Named Rules
**The Only Floaters Cast Shadows Rule.** If it scrolls with the page, it has no shadow.

## Shapes

Soft and sure: generous, consistent rounding with no sharp corners anywhere. Small controls (buttons, inputs) at 8px, fields and segments at 12px, chips and keypad keys at 14px, cards and the add button at 18px, the sheet's top corners at 24px. Pills (badges, streak chip, small toggles) use 20px; icon buttons and avatars are fully round. Borders are rare: a hairline under list rows, a dashed outline on "+ Add expense" and future heatmap days, and a 1.5px current-colour outline on the selected category chip.

## Components

### Buttons
- **Shape:** gently rounded (8px); the sheet's Save button 16px.
- **Primary:** Ringgit Green fill, On-Green text, 600 weight, 10px 14px padding; full width in forms.
- **Save (sheet):** the primary button at 16px text with 15px padding; its label carries the amount ("Save RM10.30") and it stays disabled at 35% opacity until an amount exists.
- **Ghost:** transparent with a Rule Line border and Sage Muted text, for secondary actions ("New cycle", "+ Add expense").
- **Press:** every button scales to 0.96 for 100ms. No hover-only affordances; this is a touch app.

### Chips
- **Style:** Tray background, Ink label, category icon in its hue, 14px radius, scroll horizontally in one row.
- **Selected:** Page White background with a 1.5px border in the category's hue.
- **Suggested:** same chip with a dashed border, for one-tap suggestions learned from history.

### Cards / Containers
- **Corner Style:** 18px.
- **Background:** Page White on Ledger Paper.
- **Shadow Strategy:** none (see Elevation).
- **Border:** none.
- **Internal Padding:** 16px. Rows inside are separated by Rule Line hairlines.

### Inputs / Fields
- **Style:** borderless Tray fill, 12px radius, 11px 13px padding, 16px text. Money fields are bank-style: digits fill from the right and the dot is never typed.
- **Focus:** a 2px Ringgit Green outline.

### Navigation
- **Tab bar:** fixed to the bottom, translucent page colour with backdrop blur and a hairline top. Five slots: Today, History, the add button, Money, Settings. Tabs are a 22px line icon over a 10.5px label in Sage Muted; the active tab turns Ringgit Green.
- **Add button:** a 54px Ringgit Green rounded square (18px) with a 26px plus and the green glow.

### Add-Expense Sheet (signature)
The one place money comes in. Slides up from the bottom over a dimmed page (350ms, `cubic-bezier(.2,.9,.2,1)`) and locks the page behind it. Top to bottom: grabber, title and close button, the display-size amount with its "until payday" line, a Today/Yesterday segment beside the time chip, the category chip row, shortcut and suggestion chips, "Note and more", the 3 by 4 keypad (52px Tray keys, 24px digits; 00 and delete as quiet text keys), and the Save button. The iOS keyboard never opens for the amount.

### Hero Number (signature)
"Left to spend today" in Body Sage Muted, the Display figure with a muted "RM", then a subline in Body with key figures in Ink. Turns Ember with "Over budget today" when negative. A 6px Tray track below shows spending against an even-pace marker.

### Day Heatmap
A 7-column grid of square, 10px-rounded day cells. Empty days are Tray; light days take 22% green, days within budget 68% green, days over budget 55% Ember with an Ink dot, so the state never rests on colour alone; each cell names its date, amount and state for screen readers. Future days are dashed outlines; today gets a 2px Ink outline.

## Do's and Don'ts

### Do:
- **Do** lead every screen with the one number that matters and keep everything else smaller and muted.
- **Do** separate surfaces by tone (Ledger Paper, Page White, Tray) before reaching for a border or shadow.
- **Do** use Ringgit Green for every primary action and every "fine" state, and nothing else for those jobs.
- **Do** give every token a tuned dark value; dark mode is the daily default.
- **Do** keep inputs at 16px and touch targets at 34px or larger.
- **Do** use line icons from the inline sprite, coloured by category where a category is meant.

### Don't:
- **Don't** use emoji in the interface.
- **Don't** put Ember on anything that is not over, late or being deleted.
- **Don't** colour chrome (buttons, headers, backgrounds) with category hues.
- **Don't** add shadows to anything that scrolls with the page.
- **Don't** open the iOS keyboard for an amount; money comes from the sheet's keypad.
- **Don't** use `position: fixed` against the page body or `window` scrolling; the app scrolls inside its own scroller.
