---
name: Entrenament
description: A personal gym log where every exercise is a race bib and last week is the perforated tab beneath it.
colors:
  asphalt: "#e9e8e2"
  tyvek: "#f8f7f2"
  white: "#ffffff"
  ink: "#111214"
  ink2: "#3f3e39"
  mute: "#66655e"
  ph: "#8c8a81"
  rule: "#c9c7bd"
  race: "#ff4b1f"
  up: "#1d5bd8"
  down: "#d6331f"
typography:
  display:
    fontFamily: "Barlow Condensed, DIN Condensed, Bahnschrift Condensed, Roboto Condensed, Arial Narrow, sans-serif"
    fontSize: "clamp(36px, 11.5vw, 46px)"
    fontWeight: 700
    lineHeight: 0.92
    letterSpacing: "-0.005em"
  numeral-hero:
    fontFamily: "Barlow Condensed, DIN Condensed, Bahnschrift Condensed, Roboto Condensed, Arial Narrow, sans-serif"
    fontSize: "clamp(50px, 16.5vw, 66px)"
    fontWeight: 700
    lineHeight: 0.8
    fontFeature: "tnum"
  numeral:
    fontFamily: "Barlow Condensed, DIN Condensed, Bahnschrift Condensed, Roboto Condensed, Arial Narrow, sans-serif"
    fontSize: "34px"
    fontWeight: 700
    lineHeight: 0.8
    fontFeature: "tnum"
  headline:
    fontFamily: "Barlow Condensed, DIN Condensed, Bahnschrift Condensed, Roboto Condensed, Arial Narrow, sans-serif"
    fontSize: "30px"
    fontWeight: 700
    lineHeight: 1
  title:
    fontFamily: "Barlow Condensed, DIN Condensed, Bahnschrift Condensed, Roboto Condensed, Arial Narrow, sans-serif"
    fontSize: "20px"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "0.03em"
  item:
    fontFamily: "Barlow, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "17px"
    fontWeight: 600
    lineHeight: 1.2
  body:
    fontFamily: "Barlow, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "16px"
    fontWeight: 400
    lineHeight: 1.4
  control:
    fontFamily: "Barlow, -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, sans-serif"
    fontSize: "15px"
    fontWeight: 600
    lineHeight: 1.35
  label:
    fontFamily: "Barlow Condensed, DIN Condensed, Bahnschrift Condensed, Roboto Condensed, Arial Narrow, sans-serif"
    fontSize: "12px"
    fontWeight: 700
    lineHeight: 1
    letterSpacing: "0.16em"
rounded:
  tag: "4px"
  base: "6px"
  sheet: "14px"
spacing:
  xs: "6px"
  sm: "8px"
  md: "12px"
  lg: "16px"
  xl: "24px"
components:
  button-primary:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.tyvek}"
    typography: "{typography.title}"
    rounded: "{rounded.base}"
    height: "54px"
  button-secondary:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.title}"
    rounded: "{rounded.base}"
    height: "54px"
  chip:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.control}"
    rounded: "{rounded.base}"
    padding: "0 13px"
    height: "42px"
  chip-set:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.tyvek}"
    typography: "{typography.control}"
    rounded: "{rounded.base}"
    padding: "0 13px"
    height: "42px"
  day-tab:
    backgroundColor: "{colors.race}"
    textColor: "{colors.ink}"
    height: "50px"
  day-tab-active:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.race}"
    height: "50px"
  bib:
    backgroundColor: "{colors.tyvek}"
    textColor: "{colors.ink}"
    rounded: "{rounded.base}"
  numeral-input:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.numeral}"
  numeral-input-weight:
    backgroundColor: "transparent"
    textColor: "{colors.ink}"
    typography: "{typography.numeral-hero}"
  feel-toggle:
    backgroundColor: "transparent"
    textColor: "{colors.ink2}"
    typography: "{typography.control}"
    rounded: "{rounded.base}"
    height: "44px"
  feel-toggle-on:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.tyvek}"
    rounded: "{rounded.base}"
    height: "44px"
  delta-up:
    backgroundColor: "{colors.up}"
    textColor: "{colors.white}"
    rounded: "{rounded.tag}"
    padding: "0 9px 0 7px"
    height: "30px"
  delta-down:
    backgroundColor: "{colors.down}"
    textColor: "{colors.white}"
    rounded: "{rounded.tag}"
    padding: "0 9px 0 7px"
    height: "30px"
  delta-eq:
    backgroundColor: "transparent"
    textColor: "{colors.ink2}"
    rounded: "{rounded.tag}"
    padding: "0 8px 0 6px"
    height: "30px"
  text-field:
    backgroundColor: "{colors.white}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.base}"
    padding: "12px"
---

# Design System: Entrenament

## Overview

**Creative North Star: "The Race Bib"**

Every exercise is a race bib pinned to the day. The bib is off-white Tyvek on light asphalt grey, held by two safety-pin holes; the weight is the big printed number; last week's result is the perforated tear-off tab at the bottom, and the change against it lights up blue the moment it goes up. The day itself is the event band across the top of a bib: a full-width race-orange strip ruled with 2px black lines, carrying the week, the day name in condensed figures, and the five day tabs as black-ruled segments.

The world is printed matter, not a screen of glowing cards. It is light, high-contrast and flat, built to be read at a glance under hard gym light with one sweaty thumb. Density is moderate: one bib per exercise, big tap targets (44px minimum), and numbers that dominate their labels. It deliberately refuses the category default of dark cards with a neon accent.

Colour carries meaning, not mood. Orange is the event; ink is the print; blue means you went up and red means you went down, and neither appears anywhere else.

**Key Characteristics:**
- Light asphalt ground, Tyvek bibs, black ink; one saturated orange band per screen.
- Condensed tabular figures for every number that matters; humanist sans for everything you read.
- Flat print: hairline and pin-hole depth only, never floating cards.
- Small, consistent corners (6px) and 2px black rules as the main structural line.
- The perforated tab with its lit delta is the signature; progress is the protagonist.

## Colors

A near-neutral print palette on warm grey, with one event orange and a strictly semantic blue/red pair.

### Primary
- **Race Orange** (`race`): the event band. Fills the header strip, the status bar (`theme-color`) and the page overscroll behind it; the active day tab inverts it (orange numerals on ink). Text selection uses it too. It is never used for buttons, links or data.

### Secondary
- **Rise Blue** (`up`): the "went up" signal only. Fills the delta pill on the tear-off tab when this week beats last week, and colours rising points on the history chart.
- **Drop Red** (`down`): the "went down" signal. Fills the falling delta pill and falling chart points.

### Neutral
- **Light Asphalt** (`asphalt`): page ground; also the fill of pin holes, tear notches, thumbnail wells, chart panels and info notes, so cut-outs read as holes through the bib.
- **Tyvek** (`tyvek`): the bib surface and the bottom sheet; also the text colour on ink fills.
- **Paper White** (`white`): written-in surfaces only: text inputs in sheets and a filled note line on a bib, plus text on the delta pills.
- **Print Ink** (`ink`): all primary text, 2px structural rules, primary buttons, the selected feel toggle, focus outlines.
- **Second Ink** (`ink2`): secondary text and icons: the tear-off tab copy, the unselected feel toggles, edit icons, the dashed "add exercise" border.
- **Muted Ink** (`mute`): captions, field labels at rest, the exercise target line, empty states (5.46:1 on Tyvek).
- **Placeholder Grey** (`ph`): input placeholders, which echo last week's value inside an empty field.
- **Rule Grey** (`rule`): hairlines, dashed input underlines at rest, the perforation dots, pin-hole rims, unselected toggle borders, chart guide lines.

### Named Rules
**The Signal-Only Rule.** Blue appears only where a value went up; red only where it went down. Neither is a brand colour, an accent, a link or a warning tint.

**The One Band Rule.** Race orange is the event strip and nothing else. One band per screen, full width, ruled top and bottom with 2px ink.

## Typography

**Display / Numeral Font:** Barlow Condensed 600/700 (self-hosted woff2), falling back to DIN Condensed, Bahnschrift Condensed, Roboto Condensed, Arial Narrow.
**Body Font:** Barlow 400/600 (self-hosted woff2), falling back to the system UI stack.

**Character:** A race-number condensed grotesque for figures and headings, paired with its own humanist sibling for reading. All figures are tabular (`font-variant-numeric: tabular-nums`) so columns of kilos and reps never jitter.

### Hierarchy
- **Display** (700, clamp(36px, 11.5vw, 46px), 0.92, uppercase, max two lines, balanced): the day name in the orange band.
- **Numeral Hero** (700, clamp(50px, 16.5vw, 66px), 0.8, tabular): the KG field, the biggest thing on a bib.
- **Numeral** (700, 34px, 0.8, tabular): the SÈR and REP fields.
- **Headline** (700, 30px, 1, uppercase): bottom-sheet titles.
- **Title** (700, 20px, 1.1, uppercase, 0.03em): the week label in the band; the same family and size, tracked 0.05em, sets the primary button.
- **Item** (Barlow 600, 17px, 1.2): exercise names on the bib.
- **Body** (Barlow 400, 16px, 1.4): default text and sheet inputs (16px also prevents iOS zoom on focus).
- **Control** (Barlow 600, 15px): chips, toggles, history link, toasts, the day focus line.
- **Label** (Barlow Condensed 700, 12px, 0.16em, uppercase): field labels (SÈR / REP / KG, sheet field names). They turn ink when their field has focus.

### Named Rules
**The Big Number Rule.** On a bib the weight is the largest type, then reps and sets; the exercise name is smaller than any of them. Labels never outweigh the value they label.

**The Tabular Rule.** Every number a user compares (inputs, deltas, previous values, history, chart labels, tab numbers) uses the condensed face with tabular figures.

## Layout

A single centred column, max 560px wide, on every viewport; desktop simply shows the same phone column centred on asphalt. The header band runs full bleed while its content and the tab row sit in the 560px column with a 16px gutter; the page body uses 12px side padding so bibs sit close to the edge. Safe-area insets are added to the header top, page bottom, sheet bottom and toast.

Rhythm is small and steady: 6px between toggles, 8px between controls, 10–12px inside bands and grids, 16px between bibs and as the inner bib gutter, 48px of bottom runway. The bib's number grid is three columns at 1 : 1 : 1.75 so KG gets the widest cell.

Below 360px the date chip drops its "Fet el" caption and chips tighten to 10px side padding. Tab segments lose their outer borders at or below 560px so the black rules meet the screen edge.

## Elevation & Depth

Flat print. Depth is cut, not lifted: the bib separates from the asphalt by a 1px hard hairline under it, and the two safety-pin holes and the tear-off notches are asphalt-coloured cut-outs with a short inner shadow, so they read as holes through the Tyvek. Structure comes from 2px ink rules, not shadows.

### Shadow Vocabulary
- **Bib hairline** (`box-shadow: 0 1px 0 var(--rule)`): under every bib.
- **Pin hole** (`box-shadow: inset 0 1.5px 2px rgba(17,18,20,.55), 0 0 0 2px var(--tyvek), 0 0 0 3.5px var(--rule)`): the two 11px holes at a bib's top corners.
- **Sheet lift** (`box-shadow: 0 -12px 32px -8px rgba(17,18,20,.35)`): the bottom sheet only, over a 50% ink scrim.

### Named Rules
**The Cut-Not-Lifted Rule.** Bibs, chips and tabs never float. If something needs separation, rule it with ink or cut it with asphalt.

## Shapes

Small, uniform corners: 6px on bibs, buttons, chips, toggles, inputs and wells; 4px on the smallest tags (delta pill, exercise number, thumbnail); 14px only on the top corners of the bottom sheet. Circles are reserved for the pin holes, tear notches, the feel dots and chart points.

Lines do the structural work: 2px solid ink for buttons, chips, the header rules and tab dividers; 2px dashed rule-grey for anything still empty (unfilled number underline, empty note line, add-exercise slot), turning solid ink once filled. The tear-off line is a row of perforation dots with two half-circle notches bitten out of the bib edges.

Exercise illustrations are hand-authored 64×64 line drawings: round-capped 3.6px ink strokes for the body, the far limb at 32% opacity, equipment in a lighter grey 2.6px stroke, a solid ink head and race-orange weights. UI icons are a 24px grid, 2.2px round stroke, no fill.

## Components

### Buttons
Bold, printed, uppercase.
- **Shape:** gently squared (6px), full width, 54px tall.
- **Primary:** ink fill, Tyvek text in the condensed title face tracked 0.05em; presses to 98.5% scale.
- **Secondary:** transparent with a 2px ink border and ink text.
- **Small:** 44px tall, auto width, 17px type.

### Chips
- **Style:** 42px tall, 2px ink border, transparent, Barlow 600 15px with an 18px icon; a muted caption may precede the value.
- **State:** the date chip inverts to ink with Tyvek text when the session date has been set by hand. Pressed state is a 10% ink wash.

### Cards / Containers (the Bib)
- **Corner Style:** 6px.
- **Background:** Tyvek on asphalt.
- **Shadow Strategy:** hairline plus pin holes (see Elevation).
- **Structure:** a top band (52px illustration well with the exercise number tagged in its corner, name, target, edit button) ruled off by 2px ink; the number grid; the feel toggles; the note line; the perforated tab.
- **Internal Padding:** 16px sides, band indented 26px on the left to clear the pin hole.

### Inputs / Fields
- **Numeral fields:** no box; a 2px dashed rule-grey underline that becomes solid ink when focused or filled. Placeholder shows last week's value in placeholder grey. Decimal keypad.
- **Text fields (sheets):** paper white, 2px ink border, 6px radius, 12px padding; focus thickens the ring by 1px of ink.

### Navigation (the Event Band)
- **Week row:** 44px square ‹ › buttons with 2px ink borders around a centred condensed week label and a small status line.
- **Day tabs:** equal segments 50px tall divided by 2px ink rules, condensed 21px numerals; the active day inverts to ink with orange numerals; a completed day adds a check icon. A fixed 58px settings segment closes the row.

### Feel Toggles
Three equal 44px toggles (Còmode / Mig / Dur) with 2px rule-grey borders and a 12px dot: hollow, half-filled, solid. Selected inverts to ink with Tyvek text. Tapping the selected one clears it.

### The Perforated Tab (signature)
The bottom strip of every bib: a perforation line with half-round notches, last week's feel dot and value ("Anterior …"), the delta pill, and a "Històric ›" link. The delta pill is 30px tall, 4px radius, condensed 18px with an arrow icon: blue fill for up, red fill for down, a rule-grey outline for equal. When a typed value flips the delta to "up", the pill wipes in left to right (`clip-path`, 0.55s, expo-out).

### Bottom Sheet
Tyvek, 14px top corners, slides up 0.32s expo-out over a 50% ink scrim, max 88vh and 560px wide. Condensed uppercase 30px title, muted subline, labelled fields.

## Do's and Don'ts

### Do:
- **Do** keep the page on asphalt (`asphalt`) with Tyvek bibs (`tyvek`) and ink (`ink`) text; one race-orange band at the top.
- **Do** set every comparable number in Barlow Condensed with tabular figures, and make KG the largest number on the bib.
- **Do** use blue (`up`) only for a rise and red (`down`) only for a fall, on the delta pill and the chart.
- **Do** build structure from 2px ink rules and 6px corners; use dashed rule-grey for empty, solid ink for filled.
- **Do** keep every tap target at least 44px and honour safe-area insets.
- **Do** wrap all motion in the shared expo-out curve (`cubic-bezier(.16,1,.3,1)`) and drop it under `prefers-reduced-motion`.

### Don't:
- **Don't** build dark cards with a neon accent; this world is light printed matter.
- **Don't** put soft drop shadows under bibs, chips or tabs; the only diffuse shadow belongs to the modal bottom sheet.
- **Don't** use orange for buttons, links or data, or blue/red for anything that is not a rise or a fall.
- **Don't** load fonts or assets from a CDN; fonts are self-hosted in `fonts/` and cached by the service worker.
- **Don't** show invented progress figures in demos or mock-ups.
