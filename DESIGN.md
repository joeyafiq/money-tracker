---
name: Money Tracker
description: A quiet pay-cycle purse for the phone in your hand, in mangosteen, coconut cream and pandan.
colors:
  manggis: "#6d2e5b"
  manggis-dark: "#e3a8d0"
  on-manggis: "#ffffff"
  on-manggis-dark: "#2a0f22"
  manggis-wash: "#f3e6ee"
  manggis-wash-dark: "#3a2234"
  slab: "#3b1832"
  slab-dark: "#2a1a26"
  on-slab: "#f7f3ec"
  on-slab-muted: "#d9c7d3"
  on-slab-muted-dark: "#b8a7b3"
  santan: "#f7f3ec"
  santan-dark: "#121012"
  kertas: "#ffffff"
  kertas-dark: "#1c181b"
  tray: "#efe9df"
  tray-dark: "#262126"
  ink: "#24181f"
  ink-dark: "#f3eef1"
  muted: "#6b6168"
  muted-dark: "#a69ba3"
  rule: "#e4ddd2"
  rule-dark: "#2f292e"
  pandan: "#287347"
  pandan-dark: "#6cc28f"
  pandan-wash: "#e3f2e8"
  pandan-wash-dark: "#1d2e23"
  kunyit: "#8a5a00"
  kunyit-dark: "#f0c060"
  kunyit-wash: "#fbefd6"
  kunyit-wash-dark: "#33281a"
  sambal: "#b3261e"
  sambal-dark: "#f08a80"
  sambal-wash: "#f9e3e0"
  sambal-wash-dark: "#3a1c1a"
  cat-food: "#e0915a"
  cat-transport: "#5b9bd5"
  cat-bills: "#8f86d8"
  cat-essentials: "#4fb3a9"
  cat-fun: "#e07fa6"
  cat-investment: "#6ba586"
  cat-other: "#9a948f"
typography:
  hero:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "56px"
    fontWeight: 800
    lineHeight: 1.0
    letterSpacing: "-0.04em"
    fontFeature: "\"tnum\" 1"
  amount:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "48px"
    fontWeight: 800
    lineHeight: 1.0
    letterSpacing: "-0.035em"
    fontFeature: "\"tnum\" 1"
  headline:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "28px"
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "-0.02em"
  title:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "17px"
    fontWeight: 700
    lineHeight: 1.3
    letterSpacing: "-0.01em"
  body:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.45
    fontFeature: "\"tnum\" 1"
  body-sm:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "13px"
    fontWeight: 400
    lineHeight: 1.4
    fontFeature: "\"tnum\" 1"
  label:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "12px"
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: "0.01em"
  keypad:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "26px"
    fontWeight: 600
    fontFeature: "\"tnum\" 1"
  hero-long:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "44px"
    fontWeight: 800
    lineHeight: 1.0
    fontFeature: "\"tnum\" 1"
  amount-long:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "40px"
    fontWeight: 800
    lineHeight: 1.0
    fontFeature: "\"tnum\" 1"
  currency:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "24px"
    fontWeight: 600
  input:
    fontFamily: "-apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "16px"
    fontWeight: 400
rounded:
  sm: "8px"
  md: "12px"
  lg: "16px"
  xl: "20px"
  sheet: "28px"
  full: "9999px"
spacing:
  xs: "4px"
  sm: "8px"
  md: "12px"
  lg: "16px"
  xl: "20px"
  2xl: "24px"
  3xl: "32px"
  gutter: "16px"
components:
  hero-slab:
    backgroundColor: "{colors.slab}"
    textColor: "{colors.on-slab}"
    typography: "{typography.hero}"
    rounded: "{rounded.xl}"
    padding: "20px"
  button-primary:
    backgroundColor: "{colors.manggis}"
    textColor: "{colors.on-manggis}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    height: "48px"
    padding: "0 20px"
  button-save:
    backgroundColor: "{colors.manggis}"
    textColor: "{colors.on-manggis}"
    rounded: "{rounded.full}"
    height: "52px"
  button-on-slab:
    backgroundColor: "{colors.on-slab}"
    textColor: "{colors.slab}"
    rounded: "{rounded.full}"
    height: "44px"
    padding: "0 16px"
  button-soft:
    backgroundColor: "{colors.tray}"
    textColor: "{colors.ink}"
    rounded: "{rounded.full}"
    height: "44px"
    padding: "0 16px"
  card:
    backgroundColor: "{colors.kertas}"
    textColor: "{colors.ink}"
    rounded: "{rounded.xl}"
    padding: "16px"
  card-today:
    backgroundColor: "{colors.kertas}"
    borderColor: "{colors.manggis}"
    rounded: "{rounded.xl}"
    padding: "16px"
  field:
    backgroundColor: "{colors.tray}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    height: "48px"
    padding: "0 14px"
  category-tile:
    backgroundColor: "{colors.tray}"
    textColor: "{colors.ink}"
    rounded: "{rounded.md}"
    height: "60px"
  status-pill-good:
    backgroundColor: "{colors.pandan-wash}"
    textColor: "{colors.pandan}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  status-pill-caution:
    backgroundColor: "{colors.kunyit-wash}"
    textColor: "{colors.kunyit}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  status-pill-bad:
    backgroundColor: "{colors.sambal-wash}"
    textColor: "{colors.sambal}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: "4px 10px"
  keypad-key:
    backgroundColor: "{colors.tray}"
    textColor: "{colors.ink}"
    typography: "{typography.keypad}"
    rounded: "{rounded.lg}"
    height: "52px"
  add-button:
    backgroundColor: "{colors.manggis}"
    textColor: "{colors.on-manggis}"
    rounded: "{rounded.full}"
    size: "56px"
  tab:
    textColor: "{colors.muted}"
  tab-active:
    backgroundColor: "{colors.manggis-wash}"
    textColor: "{colors.manggis}"
    rounded: "{rounded.full}"
---

# Design System: Money Tracker

## Overview

**Creative North Star: "Dompet Tenang" (the quiet purse)**

Money Tracker is a small, well-made purse you open many times a day. It answers one question, how much can I spend today, and answers it on one dark statement slab at the top of the screen, in a heavy number you can read at arm's length. Everything below the slab is calm coconut-cream paper with white cards, and colour only appears when it has something to say.

The identity is Malaysian without being a costume. **Manggis** (mangosteen purple) is the brand: the add button, the Save button, the active tab, the ring on today's card. It never means good or bad, only "act here" or "you are here". **Pandan** says money is fine, **Kunyit** (turmeric) says look soon, **Sambal** says something is over, late or being removed. **Santan** (coconut cream) and **Kertas** (paper white) carry everything else.

Light and dark are equal. The owner uses dark mode daily, so every colour has a dark value chosen for it, not inverted from light.

**Key Characteristics:**
- One statement slab per screen. On Today it holds the hero number; elsewhere the screen title does that job and there is no slab.
- The brand colour is a stamp, not a theme: at most one Manggis fill per viewport (the add button counts), plus small marks such as the active tab and today's ring.
- Good, caution and bad each have their own colour family with a wash for pills. None of them is the brand colour.
- Heavy display, quiet body: the hero number is 800 weight and tight; everything else is the system face at 400 to 700.
- Pill-shaped buttons at 44 to 52px; 20px cards; no shadows on anything that scrolls.

## What this borrows, and what it leaves

From **Wise**:
- **Brand ≠ success.** Wise keeps its green for actions and has a separate positive green. Here Manggis is for actions and Pandan for "fine", which fixes the old system where one green meant both.
- **A full semantic family with washes** (positive, warning, negative, each with a pale background and deep text) becomes Pandan, Kunyit and Sambal status pills. Kunyit is new: a caution step that the app did not have (near a limit, bill due soon, last day of the cycle).
- **The polarity-flipped dark card** becomes the hero slab: a deep plum card with cream text in light mode, the one loud surface on the screen.
- **Surface contrast as elevation** (white cards on a tinted canvas) stays the main way to separate things.
- **A very heavy display weight** for the single number that matters.

From **Revolut**:
- **Pill buttons at 48px**, inputs at 48px or taller, touch targets never under 44px.
- **No drop shadows on cards.** Depth comes from luminance steps; in dark mode there are only two dark steps above the canvas (Kertas and Tray), plus the slab.
- **The brand is scarce,** a deliberate stamp; if two Manggis fills are on screen at once, one should drop to a soft button.
- **The light button on the dark slab** is the loudest action (Revolut's white pill on black), used for the slab's one action, "Move RMx to savings".
- **A wide accent palette that lives only in icons**, which matches the category colours being data, never chrome.
- **Small positive tracking on 12px labels** for crisp, mechanical small text; tight negative tracking on the hero.

Left behind on purpose: Wise's lime and Revolut's cobalt violet (not this app's colours), their proprietary display fonts (the app uses the phone's own face and works offline), marketing-scale type (70 to 136px), full-bleed photo bands, true-black canvas (the dark canvas keeps a faint plum warmth), and their multi-column layouts. This is a one-hand phone tool, not a landing page.

## Colors

### Brand
- **Manggis** (light `{colors.manggis}`, dark `{colors.manggis-dark}`): the add button, Save, primary buttons, the active tab's pill, the 1.5px ring around today's card, focus rings, selected switches. Text on it uses On-Manggis. Its wash (**Manggis Wash**) backs the active tab and selected segments.

### Statement
- **Slab** (light `{colors.slab}`, dark `{colors.slab-dark}`): the hero card on Today. In light mode it is the only dark surface on the page; in dark mode it is a plum-tinted step above Kertas. Text on it is **On-Slab** (`{colors.on-slab}`) with **On-Slab Muted** for the label and subline.

### Semantic
- **Pandan** (light `{colors.pandan}`, dark `{colors.pandan-dark}`, wash `{colors.pandan-wash}` / `{colors.pandan-wash-dark}`): under budget, on track, the streak, money moved to savings, spending less than last cycle, heatmap days within budget, progress fills.
- **Kunyit** (light `{colors.kunyit}`, dark `{colors.kunyit-dark}`, wash `{colors.kunyit-wash}` / `{colors.kunyit-wash-dark}`): a category at 80% or more of its limit, an instalment due within three days, the last day of the cycle, starting a cycle early.
- **Sambal** (light `{colors.sambal}`, dark `{colors.sambal-dark}`, wash `{colors.sambal-wash}` / `{colors.sambal-wash-dark}`): over budget, over a limit, overdue, delete and clear.

### Neutral
- **Santan** (`{colors.santan}` / `{colors.santan-dark}`): the page behind everything.
- **Kertas** (`{colors.kertas}` / `{colors.kertas-dark}`): cards, the sheet, selected chips.
- **Tray** (`{colors.tray}` / `{colors.tray-dark}`): inputs, keypad keys, category tiles, soft buttons, segment tracks, empty heatmap days.
- **Ink** (`{colors.ink}` / `{colors.ink-dark}`): primary text, a warm plum-black.
- **Muted** (`{colors.muted}` / `{colors.muted-dark}`): labels, secondary figures, inactive tabs, the "RM" prefix, placeholders.
- **Rule** (`{colors.rule}` / `{colors.rule-dark}`): hairlines between rows and the tab bar's top edge.

### Category palette
Seven fixed hues, one per category: Food & Drink `{colors.cat-food}`, Transport `{colors.cat-transport}`, Bills `{colors.cat-bills}`, Essentials `{colors.cat-essentials}`, Fun `{colors.cat-fun}`, Investment `{colors.cat-investment}`, Other `{colors.cat-other}`. They colour the category icon, its tile (the hue at 16% over the surface), bars and the selected tile's outline. Bills moved slightly bluer and Fun slightly warmer so neither reads as Manggis.

### Contrast
Every text pairing passes WCAG AA (4.5:1). Checked values: Ink on Santan 15.5, Muted on Santan 5.4 and on Tray 4.9, Manggis text on Santan 8.7, On-Manggis 9.6, On-Slab 13.9, On-Slab Muted 9.6, Pandan on its wash 5.0, Kunyit on its wash 5.2, Sambal on its wash 5.3. Dark: Ink 16.5, Muted on Kertas 6.6 and on Tray 5.9, Manggis on Kertas 9.0, Pandan 8.2, Kunyit 10.4, Sambal 7.2, each on its dark wash above 6.3.

### Named Rules
**The Stamp Rule.** Manggis marks where to act or where you are. One Manggis fill per viewport; it never means "good" or "bad".

**The Three Signals Rule.** Pandan for fine, Kunyit for soon, Sambal for over. If nothing is late, over or close, the screen has no Kunyit or Sambal on it.

**The Categories Are Data Rule.** Category hues mark which category a number belongs to. They never colour buttons, headers or backgrounds.

## Typography

**Font:** the phone's own system face (SF Pro on iPhone), with Segoe UI and Roboto as fallbacks. No web fonts: the app must load instantly and work offline.

**Character:** one native family. The hero number is heavy (800) and tight; the rest is calm. Every money figure uses tabular digits so columns of ringgit line up.

### Hierarchy
- **Hero** (800, 56px, line-height 1.0, -0.04em): the number on the slab. "RM" before it at 24px, 600, in On-Slab Muted. Drops to 44px when the amount is longer than eight characters.
- **Amount** (800, 48px, -0.035em): the sheet's typed amount.
- **Headline** (700, 28px, -0.02em): screen titles (History, Money, Settings) and the welcome card.
- **Title** (700, 17px, -0.01em): card titles, the sheet title, "Today" on today's card (in Manggis). Other days' titles use 15px.
- **Body** (400, 15px, 1.45): row names, the hero subline, sheet hints.
- **Body small** (400, 13px, 1.4): row meta (category and time), stat values' notes, captions.
- **Label** (600, 12px, +0.01em): stat labels, pills, badges, tab labels, chip labels.
- **Keypad** (600, 26px): the sheet's number keys.

The ramp is 12, 13, 15, 17, 28, 48 and 56px, plus four fixed jobs: 16px for every input (the iOS floor), 24px for the "RM" prefix, and 44 / 40px for hero and sheet amounts longer than eight characters.

### Named Rules
**The 16px Floor Rule.** Every input renders at 16px or larger, or iOS Safari zooms the page on focus.

**The Tabular Money Rule.** Anything that shows ringgit uses tabular figures.

**The One Heavy Number Rule.** Only the hero and the sheet amount use 800. Nothing else on a screen competes with them.

## Layout

A single phone-width column (max 560px) with a 16px side gutter that respects the safe areas. The page itself never scrolls: a full-screen scroller holds the content, and the tab bar, sheet and toasts sit on the visible edges of the frame. Bottom padding of 96px plus the safe area keeps the last card clear of the tab bar.

Spacing runs on a 4px base: 4, 8, 12, 16, 20, 24, 32. Cards stack 12px apart; sections inside a screen are separated by 24px; card padding is 16px; the slab's is 20px.

Today reads top to bottom: date and "N days left incl. today · payday Wed", the hero slab (number, subline, pace bar, the save offer), streak and due pills, today's card, the weekly recap, then the cycle's other days grouped by week.

## Elevation & Depth

Flat by default. Surfaces separate by tone: Santan, then Kertas, then Tray. The slab is the only strong contrast. Shadows exist only on things that float over the page, and they are always neutral (no coloured glows).

### Shadow Vocabulary
- **Sheet lift** (`0 -10px 40px rgba(0,0,0,.18)`): the add sheet over the dimmed page.
- **Floater** (`0 8px 24px -12px rgba(0,0,0,.45)`): the add button, toasts, the confirm dialog, today's card.
- **Segment nub** (`0 1px 3px rgba(0,0,0,.12)`): the selected segment.

The tab bar uses a translucent Kertas with an 18px backdrop blur and a Rule hairline on top, no shadow.

### Named Rules
**The Only Floaters Cast Shadows Rule.** If it scrolls with the page, it has no shadow (today's card is the one exception, a soft lift that marks it as the card you act on).

## Shapes

Soft and sure. Buttons, pills, the add button and segment tracks are full pills. Inputs, category tiles and segments are 12px; keypad keys 16px; cards and the slab 20px; the sheet's top corners 28px. Borders are rare: Rule hairlines under list rows, a dashed outline on "+ Add expense" and future heatmap days, the 1.5px Manggis ring on today's card, and a 1.5px category-hue outline on the selected category tile. Never a stripe down one side of a card.

## Components

### Hero slab (signature)
A 20px-rounded Slab card at the top of Today. Inside: a Label in On-Slab Muted ("Left to spend today" or "You can spend, every day until payday"), the Hero number in On-Slab with a muted "RM", the subline in Body (key figures in On-Slab, the rest muted), a 6px pace track (On-Slab at 18% with a Pandan fill, Sambal when over plan), and at most one action: the light **button-on-slab** pill "Move RMx to savings". When today is over budget the number turns Sambal-dark (`{colors.sambal-dark}`, readable on both slab values) and the label says "Over budget today". "More stats" sits under the slab on the page, not inside it.

### Buttons
- **Primary:** Manggis pill, 48px tall, On-Manggis Label text at 15px. Full width in forms.
- **Save (sheet):** a full-width Manggis pill, 52px, label carries the amount ("Save RM10.30"); disabled at 35% opacity until an amount exists.
- **Soft:** Tray pill, Ink text, for secondary actions ("New cycle", "Export", "Add all to today").
- **Quiet:** dashed Rule outline, Muted text, for "+ Add expense" inside a day card.
- **Destructive:** text-only Sambal ("Delete this expense"); the bin icon carries it on rows.
- **Press:** scale to 0.96 for 100ms. No hover-only affordances.

### Status pills
Label text on a wash, full pill, 4px by 10px: Pandan for good (streak, "On track", "Moved RM50 to savings"), Kunyit for soon (due in 2 days, 85% of limit), Sambal for over or overdue. A neutral pill (Tray, Muted text) for plain facts such as the day badge on past days.

### Cards
Kertas on Santan, 20px corners, 16px padding, no border, no shadow; rows separated by Rule hairlines.
- **Today's card:** the 1.5px Manggis ring, the floater lift, "Today" as a Manggis Title, and its badge as a Manggis Wash pill ("RM31.40 spent · RM1066.85 left"). An over badge switches to the Sambal pill.
- **Weekly recap:** a Tray card (not a brand tint) with the week total in Title weight and a ✕ to close.
- **Due reminders:** a Kunyit Wash card when due soon, a Sambal Wash card when overdue.

### Inputs / Fields
Borderless Tray fill, 12px radius, 48px tall, 16px text. Money fields are bank-style: digits fill from the right, the dot is never typed. Focus is a 2px Manggis ring.

### Add-expense sheet (signature)
Slides up over a dimmed page (350ms, `cubic-bezier(.2,.9,.2,1)`) and locks it. Top to bottom: grabber, title and close, the Amount with "Until payday: RMx a day", the Today/Yesterday segment beside the three time segments (sunrise, sun, moon; the chosen one names itself), the 4-column grid of category tiles, shortcut and suggestion chips, "Note and more", the 3 by 4 keypad (52px Tray keys, 26px digits), and the Save pill. The iOS keyboard never opens for the amount.

### Category tiles
60px Tray tiles in a 4-column grid: the category icon in its hue over a 12px Label. Selected: Kertas fill and a 1.5px outline in the category's hue.

### Navigation
- **Tab bar:** five slots (Today, History, add, Money, Settings), 22px line icon over a 12px Label. Inactive is Muted; the active tab is Manggis with a Manggis Wash pill behind its icon.
- **Add button:** a 56px Manggis circle with a 26px plus and the neutral floater shadow (no glow).

### Day heatmap
A 7-column grid of 10px-rounded day cells. Empty days are Tray; light days Pandan at 25%, days within budget Pandan at 70%, days over budget Sambal at 60% with an Ink dot so the state never rests on colour alone. Future days are dashed outlines; today has a 2px Manggis outline. Each cell names its date, amount and state for screen readers.

### Icons
Inline SVG line icons (1.7px stroke, round caps and joins), coloured by category where a category is meant. One meaning each: ✕ closes or hides, the bin removes or clears, the check marks paid, the curved arrow undoes. No emoji, no text glyphs.

## Do's and Don'ts

### Do:
- **Do** put the one number that matters on the slab, and keep everything else smaller and quieter.
- **Do** use Manggis only to say "act here" or "you are here", once per viewport.
- **Do** say good, soon and bad with Pandan, Kunyit and Sambal, each with its wash for pills.
- **Do** separate surfaces by tone before reaching for a border or a shadow.
- **Do** give every colour a tuned dark value; dark mode is the daily default.
- **Do** keep inputs at 16px and every touch target at 44px or larger.

### Don't:
- **Don't** use Manggis for good news, or Pandan for a button.
- **Don't** put Kunyit or Sambal on a screen where nothing is close, late or over.
- **Don't** colour chrome with category hues.
- **Don't** add coloured glows, gradients on controls, or shadows on things that scroll.
- **Don't** use a web font, emoji, or a stripe down the side of a card.
- **Don't** open the iOS keyboard for an amount; money comes from the sheet's keypad.

## In the code

The CSS tokens on `:root` (and both dark blocks) map to this document: `--bg` Santan, `--surface` Kertas, `--surface-2` Tray, `--ink`, `--muted`, `--line` Rule, `--accent` Manggis (`--accent-ink`, `--accent-wash`), `--good` Pandan (`--good-soft`), `--caution` Kunyit (`--caution-soft`), `--warn` Sambal (`--warn-soft`), `--slab`, `--on-slab`, `--on-slab-muted`, and `--toast-act` for the Undo link on the inverted toast. `.slab` re-points `--ink`, `--muted`, `--good`, `--warn` and `--surface-2` to their on-slab values, so anything rendered inside it (pace bar, "On track", over-budget number) needs no special colours. Selected pills and the per-debt Pay are Manggis Wash, not fills, so the add button stays the one Manggis fill on most screens.
