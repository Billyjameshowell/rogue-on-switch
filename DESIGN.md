---
name: Rogue On Switch
description: A cobalt player's manual for choosing a roguelike run on Nintendo Switch.
colors:
  ink: "#16181c"
  ink-soft: "#243044"
  paper: "#f7f8f6"
  desk: "#d5dbe3"
  cobalt: "#123a86"
  highlight: "#ffe45c"
  rule: "#c5cad3"
  action: "#9d2b22"
  cards: "#1a5696"
  tactics: "#2c6b32"
  shooter: "#5c3d86"
  coop: "#0d6b68"
typography:
  display:
    fontFamily: "Archivo, 'Arial Narrow', sans-serif"
    fontSize: "clamp(2.35rem, 3.6vw, 3.35rem)"
    fontWeight: 800
    lineHeight: 1.05
    letterSpacing: "-0.03em"
  headline:
    fontFamily: "Archivo, 'Arial Narrow', sans-serif"
    fontSize: "clamp(2.1rem, 4.4vw, 3.6rem)"
    fontWeight: 800
    lineHeight: 1.05
    letterSpacing: "-0.03em"
  title:
    fontFamily: "Archivo, 'Arial Narrow', sans-serif"
    fontSize: "clamp(1.45rem, 2vw, 1.85rem)"
    fontWeight: 800
    lineHeight: 1.05
    letterSpacing: "-0.03em"
  body:
    fontFamily: "Archivo, 'Arial Narrow', sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.5
  label:
    fontFamily: "Archivo, 'Arial Narrow', sans-serif"
    fontSize: "0.72rem"
    fontWeight: 700
    letterSpacing: "0.04em"
rounded:
  none: "0px"
  pill: "999px"
spacing:
  tight: "8px"
  cell: "12px"
  inset: "16px"
  section: "28px"
  sheet: "36px"
components:
  button-start:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.cobalt}"
    rounded: "{rounded.none}"
    padding: "0 18px"
    height: "48px"
  button-start-hover:
    backgroundColor: "{colors.highlight}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
  running-head:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    padding: "10px 28px 10px 32px"
    height: "64px"
  nav-link:
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "6px 10px"
  nav-link-hover:
    backgroundColor: "{colors.highlight}"
    textColor: "{colors.ink}"
  index-link:
    textColor: "{colors.cobalt}"
    padding: "6px 10px"
  cover:
    backgroundColor: "{colors.cobalt}"
    textColor: "#f4f7fc"
    padding: "28px 32px 26px"
  checked-stamp:
    textColor: "#f4f7fc"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "8px 12px"
  table-header:
    backgroundColor: "{colors.cobalt}"
    textColor: "white"
    typography: "{typography.label}"
    rounded: "{rounded.none}"
    padding: "10px 12px"
  table-row-hover:
    backgroundColor: "{colors.highlight}"
    textColor: "{colors.ink}"
  stamp-action:
    textColor: "{colors.action}"
    rounded: "{rounded.none}"
    padding: "2px 6px 1px"
  stamp-cards:
    textColor: "{colors.cards}"
    rounded: "{rounded.none}"
    padding: "2px 6px 1px"
  stamp-tactics:
    textColor: "{colors.tactics}"
    rounded: "{rounded.none}"
    padding: "2px 6px 1px"
  stamp-shooter:
    textColor: "{colors.shooter}"
    rounded: "{rounded.none}"
    padding: "2px 6px 1px"
  stamp-coop:
    textColor: "{colors.coop}"
    rounded: "{rounded.none}"
    padding: "2px 6px 1px"
  note:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "14px 16px 8px"
---

# Design System: Rogue On Switch

## Overview

**Creative North Star: "The Player's Manual"**

Rogue On Switch is built as a player's manual. A cobalt cover holds the title, a single start action, and a contents index whose entries are tied with dotted leaders. The same sheet continues underneath in near-white paper on a cool desk: a sticky running head, the reference chart, a plate, paired notes, and lists. Black ink and Archivo carry every word.

Color has a job. Cobalt prints the cover, the chart header, the links, the wordmark, and the focus outline. The yellow marker behaves like a highlighter: text selection, hover, and the focus states that share those hover rules. The five playstyle hues appear only as the ink of a small stamp in the chart and in the spec. Depth is the sheet lifted off the desk; panels inside the sheet are flat, ruled, and square, with registration crosshairs on the cover and on plates.

Titles and the start action use weight 800. Section links use weight 700. Body copy is the regular weight at 17px. Figures in the chart and the spec are tabular. Contents leaders draw once over 700ms, and a chart row takes the marker in 180ms. Reduced motion shows both in their finished state.

**Key Characteristics:**

- Cobalt cover, near-white sheet, cool desk
- Archivo at three weights, black ink
- Yellow marker for hover, selection, and matching focus
- Playstyle color only as stamp ink
- Square plates, hairline rules, registration crosshairs
- One soft shadow under the whole sheet

## Colors

A printed cover and a paper interior, plus a highlighter and five stamp inks.

### Primary

- **Cobalt Cover** (#123a86): The cover plate, the chart header, text links, the wordmark, the scrollbar thumb, and the focus outline. Type set on the cover uses white for the title and the contents names, #f4f7fc for the plate's base color and the independence border, #e4edf8 for the lede, and #d5e2f7 for contents blurbs. Those light steps stay on the cobalt plate.
- **Yellow Marker** (#ffe45c): Text selection, the skip link, and hover. The start action, running-head links, contents names, and chart rows also take it when focused. Ink (#16181c) remains the text color on the marker.

### Tertiary

- **Action Stamp** (#9d2b22): Ink of the Action stamp.
- **Cards Stamp** (#1a5696): Ink of the Cards stamp.
- **Tactics Stamp** (#2c6b32): Ink of the Tactics stamp.
- **Shooter Stamp** (#5c3d86): Ink of the Shooter stamp.
- **Co-op Stamp** (#0d6b68): Ink of the Co-op stamp.

### Neutral

- **Black Ink** (#16181c): Body text, headings, and text sitting on the marker.
- **Soft Ink** (#243044): Secondary copy: table notes, captions, breadcrumbs, the wordmark's second line, tickets, and the colophon.
- **Near-White Sheet** (#f7f8f6): The manual's paper, the running head, and the start action.
- **Cool Desk** (#d5dbe3): The page ground around the sheet, and the empty thumbnail well.
- **Hairline** (#c5cad3): The 1px rule under chart rows, between list items, around notes and the spec, and along the running head and colophon.

### Named Rules

**The Cover Rule.** Cobalt (#123a86) is the cover plate, the chart header, text links, the wordmark, the scrollbar thumb, and the 2px focus outline. Interior sheets stay paper (#f7f8f6).

**The Marker Rule.** The yellow marker (#ffe45c) colors text selection, hover, and the focus states that share those hover rules: the start action, running-head links, contents names, and chart rows. It is never a resting fill.

**The Stamp Rule.** Action (#9d2b22), Cards (#1a5696), Tactics (#2c6b32), Shooter (#5c3d86), and Co-op (#0d6b68) are stamp ink. Each stamp is uppercase, 0.68rem, weight 800, with a 1px border in its own color, and it sits in the chart or the spec. Those hues do not fill backgrounds.

## Typography

**Display Font:** Archivo (with Arial Narrow, then sans-serif)
**Body Font:** Archivo (with Arial Narrow, then sans-serif)
**Label Font:** Archivo (with Arial Narrow, then sans-serif)

**Character:** One gothic, slightly narrow, does the cover title and the chart. Titles tighten to −0.03em. Labels open up and go uppercase. Nothing else is loaded into a role.

### Hierarchy

- **Display** (800, clamp(2.35rem, 3.6vw, 3.35rem), line-height 1.05, −0.03em): The cover title, white, max 18ch while the cover is two columns. The clamp's floor is 2.35rem, and this rule outranks the narrow-page title size.
- **Headline** (800, clamp(2.1rem, 4.4vw, 3.6rem), line-height 1.05, −0.03em): Interior page titles. Below 640px these titles are 2.15rem. A platform line under a game title is soft ink, 0.48em, weight 700, tracking reset.
- **Title** (800, clamp(1.45rem, 2vw, 1.85rem), line-height 1.05, −0.03em): Section headings. The contents heading on the cover is 1.35rem, white. Research prose headings sit at 1.45rem.
- **Body** (400, 17px, line-height 1.5): Running text. Measure is 68ch. The cover lede is 1.02rem, line-height 1.45, max 46ch, in #e4edf8. Research prose opens to line-height 1.6. The chart drops to 14px below 860px.
- **Label** (700, 0.72rem, 0.04em, uppercase): Chart headers, the independence pill, and the family of small caps around them. Spec terms are the same size at weight 800 and 0.07em, in cobalt. Figure captions are 0.78rem, weight 700, 0.06em. Note titles are 0.95rem, weight 800, 0.04em, uppercase.

### Named Rules

**The One Face Rule.** Archivo, with Arial Narrow behind it, sets every role. Titles, the start action, list titles, and the "All games" link are weight 800. Section links, chart headers, and chart row names are weight 700. Body copy is the regular weight at 17px.

**The Measure Rule.** Prose measure is 68ch. The cover lede is 46ch. The cover title is 18ch until the cover stacks.

**The Tabular Figure Rule.** The chart, the spec values, list tickets, and related-game meta use tabular numerals.

## Layout

The page is a desk with one sheet on it. The sheet's max width is 1180px, with 28px of margin above and 48px below. Interior sections inset 28px 36px. The cover insets 28px 32px 26px and splits into 1.2fr and 0.8fr columns, gap 28px 40px, the contents column at least 280px. The spotlight is 0.78fr / 1.22fr with a 32px gap. A game entry pairs a plate (minmax(220px, 340px)) with the spec at a 28px gap. Notes are two equal columns at a 14px gap. The spec is three columns. The colophon is an auto column plus a text column.

The running head is sticky, min-height 64px. The reference section clears it with 76px of scroll margin. The body never goes below 320px wide.

Below 860px the sheet's outer margin goes to zero. The cover, spotlight, notes, entry grid, and colophon become one column. The independence pill levels out. Chart thumbnails hide, the genre column drops, the chart locks to 14px, and the spec becomes two columns. Below 640px the inset is 16px, the running head wraps the navigation onto its own row, the spec becomes one column, and interior titles are 2.15rem.

**The Manual Sheet Rule.** The sheet is paper, max-width 1180px, with 28px of margin above and 48px below on the desk. Interior sections inset 28px 36px. The cover insets 28px 32px 26px. At 860px the outer margin goes to zero and the cover, spotlight, notes, entry grid, and colophon stack. At 640px the inset is 16px and the running head wraps.

## Elevation & Depth

Depth is tonal and singular. The cool desk shows around a paper sheet, and one soft shadow lifts that sheet. A 22px wash of rgba(18, 28, 48, 0.06) along the sheet's left edge reads as the binding gutter. Inside the sheet, notes, the spec, the chart, and lists are flat and separated by a 1px hairline. The running head adds a 5px cobalt bar on its top edge, inset and unblurred, as a binding stripe.

### Shadow Vocabulary

- **Sheet** (`box-shadow: 0 18px 40px rgba(18, 28, 48, 0.16)`): The manual, once, against the desk.
- **Start action** (`box-shadow: 0 8px 18px rgba(0, 0, 0, 0.2)`): The paper button sitting on the cobalt cover.
- **Binding stripe** (`box-shadow: inset 0 5px 0 var(--cobalt)`): The 5px cobalt bar across the top of the running head.

### Named Rules

**The Sheet Rule.** One soft shadow, 0 18px 40px rgba(18, 28, 48, 0.16), lifts the manual off the desk. A 22px tint along the sheet's left edge reads as the binding gutter. Inside the sheet, panels are flat and separated by a 1px rule. The start action carries its own soft shadow, 0 8px 18px rgba(0, 0, 0, 0.2). The running head's top edge is a 5px cobalt bar, inset, with no blur.

## Shapes

Corners are square. Borders are 1px hairlines. The contents leaders are a 1px dotted rule at 70% opacity. The only radius in the system is the independence pill on the cover (999px), with a 1.5px border in #f4f7fc. On the two-column cover it rotates −5deg; once the cover stacks, the rotation is removed.

Registration marks sit 10px in from the cover edges and from each image plate. Each corner is a 16px by 1px cross in the current color. Plates themselves are square frames; captions sit 8px below in small caps.

**The Square Plate Rule.** Corners are square. The independence line is a pill (999px) with a 1.5px border, rotated −5deg on the two-column cover and set level once the cover stacks.

**The Crosshair Rule.** Registration marks are a 16px by 1px cross in each corner, inset 10px, on the cover and on image plates.

## Components

### Buttons

The start action is the only button. It is a square paper label on the cover: cobalt text, weight 800, min-height 48px, padding 0 18px, with the start-action shadow. Hover and focus fill it with the marker and set the label in ink. Focus also draws the 2px cobalt outline, 3px outside the edge. There is no second button style.

### Chips

Playstyle stamps are square, uppercase, 0.68rem, weight 800, tracking 0.06em, padding 2px 6px 1px, with a 1px border in the stamp's own color. They appear in the chart's playstyle column and in the spec. Below 860px the padding tightens to 1px 4px and tracking to 0.02em.

The independence line is the cover's checked pill: uppercase, 0.72rem, weight 700, tracking 0.04em, line-height 1.35, padding 8px 12px, max-width 16rem. Its fill is the cover. Its border is 1.5px #f4f7fc.

### Cards / Containers

Notes and the guide callout are square paper regions with a 1px hairline. Notes pad 14px 16px 8px and sit two-up with a 14px gap. The callout is a single block at the 68ch measure, padding 14px 16px. Note titles are uppercase, 0.95rem, weight 800. No shadow, no radius.

### Navigation

The running head is sticky paper, min-height 64px, padding 10px 28px 10px 32px, with a bottom hairline and the 5px cobalt binding stripe. The wordmark stacks "Rogue" (cobalt, 1.35rem, weight 800, −0.03em) over "On Switch" (soft ink, 0.72rem, weight 700, 0.08em, uppercase). That second line belongs to the lockup. Links are 0.95rem, weight 700, padding 6px 10px, gap 2px. Hover and focus paint the marker. "All games" is cobalt, weight 800, and sits at the end of the row. Below 640px the navigation wraps onto its own line and "All games" returns to the start.

The skip link is yellow with ink text, weight 700, padding 8px 12px. It sits offscreen until focused, then rests 12px from the top and left.

Breadcrumbs are soft ink at 0.92rem, inset with the sheet, links in cobalt with a 3px underline offset, pieces joined by a slash. Inline links and filter links use the same cobalt and the same underline offset. Filter links take the marker on hover.

The colophon closes the sheet with a top hairline, soft ink at 0.86rem, padding 22px 36px 28px. The wordmark returns there at 1.05rem.

### Reference chart

The chart is a full-width table with separate borders and tabular numerals. The caption for assistive tech is visually hidden; a soft-ink note above the table, max 68ch, carries the same words. Headers are cobalt, white, uppercase, 0.72rem, weight 700, tracking 0.04em, padding 10px 12px, nowrap. Cells pad 10px 12px and close with a hairline. Hover and focus-within paint the whole row with the marker over 180ms. The game name is weight 700, beside a 72×40 cover thumbnail, and underlines on hover with a 3px offset. Below 860px thumbnails hide, the genre column drops, padding becomes 8px 4px, type becomes 14px, and headers shrink to 0.62rem at 0.02em tracking.

**The Highlighter Row Rule.** Hover and focus-within paint the whole chart row with the marker. The background transition is 180ms. The game name underlines, with a 3px offset.

### Contents index

The contents block is the cover's right column. Its heading is white, 1.35rem, weight 800. Each entry is a three-part row: a number, the playstyle name, and a dotted leader (1px dotted, 70% opacity) that draws from the left over 700ms, staggered 70ms per row after the first. The easing is cubic-bezier(0.16, 1, 0.3, 1). A blurb in #d5e2f7, 0.86rem, sits under the name. Hover and focus paint the name with the marker. Reduced motion shows the leaders fully drawn.

### Plates

A plate is a square frame with registration crosshairs and a caption 8px below: soft ink, 0.78rem, weight 700, tracking 0.06em, uppercase. The image fills the frame. Thumbnails in the chart are a separate, smaller crop (72×40) on the desk color, and they leave at 860px.

### Lists and spec

Reading lists, ranked manuals, and related games are hairline stacks, not cards. A reading link is weight 800 with 12px of padding above; the marker paints the row on hover, and the description underneath is soft ink. A manual row is a three-part line: a cobalt tabular index, the title at weight 800, and a soft-ink ticket (run, price, co-op) at 0.92rem. The marker paints the link on hover. Below 860px the ticket wraps under the title. Related rows put a cobalt weight-800 link on the left and soft-ink tabular meta on the right; hover paints the marker and sets the link in ink.

The spec is a hairline grid, three columns, each cell padding 12px 14px. Terms are cobalt, 0.72rem, weight 800, tracking 0.07em, uppercase. Values are weight 700 and tabular. The grid becomes two columns below 860px and one column below 640px.

## Do's and Don'ts

### Do:

- **Do** print the manual as a near-white sheet (#f7f8f6), at most 1180px wide, on the cool desk (#d5dbe3).
- **Do** use cobalt (#123a86) for the cover, chart headers, text links, the wordmark, the scrollbar thumb, and the 2px focus outline offset 3px.
- **Do** mark text selection, hover, and the matching focus states with the yellow marker (#ffe45c).
- **Do** keep each playstyle hue inside its 1px stamp, and set chart, spec, and ticket figures in tabular numerals.
- **Do** separate interior regions with a 1px hairline (#c5cad3), and put registration crosshairs on the cover and on plates.
- **Do** hold reading copy to 68ch, the cover lede to 46ch, and the two-column cover title to 18ch.

### Don't:

- **Don't** use the yellow marker as a resting fill on a button, cover, header, or chart cell.
- **Don't** paint a row, section, or button with a playstyle hue.
- **Don't** add a second typeface, a pixel display face, or glyph icons.
- **Don't** use a hard, unblurred offset shadow to lift a surface. Lift is limited to the sheet shadow and the start action's soft shadow. The running head keeps its 5px inset cobalt bar.
- **Don't** round corners outside the independence pill, and don't tilt that pill once the cover has stacked.
- **Don't** place a kicker or eyebrow above a headline. The small uppercase "On Switch" is the wordmark's second line, in the running head and the colophon.
- **Don't** use Nintendo logos, or style the directory as an official Nintendo surface. The independence line stays on the cover.
