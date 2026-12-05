---
name: Ten Xeito
description: Practical technology for small rural Galician businesses, told as a walk through a parish where it already works.
colors:
  cal: "#f5f3ee"
  cal-2: "#ebe6da"
  paper: "#fffdf8"
  line: "#d9d2c3"
  lousa: "#22292b"
  ink-soft: "#4a5350"
  carballo: "#1d3b27"
  prado: "#326934"
  prado-soft: "#e2ebd7"
  millo: "#e9b949"
  millo-hover: "#f2c95f"
  millo-ink: "#7a5608"
  tella: "#b5482a"
  on-dark: "#f5f3ee"
  on-dark-soft: "#c6d3c1"
  whatsapp: "#1a7642"
  illo-sky: "#f7ecd2"
  illo-roof: "#c96f45"
  illo-timber: "#8f4426"
  illo-stone: "#e9dcc4"
  illo-pine: "#2f5d3a"
  illo-ink: "#2a2a2a"
typography:
  display:
    fontFamily: "Young Serif, Georgia, serif"
    fontSize: "clamp(48px, 7.4vw, 100px)"
    fontWeight: 400
    lineHeight: 0.98
    letterSpacing: "-0.02em"
  headline:
    fontFamily: "Young Serif, Georgia, serif"
    fontSize: "clamp(36px, 5vw, 60px)"
    fontWeight: 400
    lineHeight: 1.08
    letterSpacing: "-0.01em"
  title:
    fontFamily: "Young Serif, Georgia, serif"
    fontSize: "clamp(30px, 3.4vw, 44px)"
    fontWeight: 400
    lineHeight: 1.08
    letterSpacing: "-0.01em"
  title-sm:
    fontFamily: "Young Serif, Georgia, serif"
    fontSize: "24px"
    fontWeight: 400
    lineHeight: 1.2
  lead:
    fontFamily: "Atkinson Hyperlegible Next, Atkinson Hyperlegible, system-ui, sans-serif"
    fontSize: "21px"
    fontWeight: 400
    lineHeight: 1.5
  body:
    fontFamily: "Atkinson Hyperlegible Next, Atkinson Hyperlegible, system-ui, sans-serif"
    fontSize: "18px"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "Atkinson Hyperlegible Next, Atkinson Hyperlegible, system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 700
    lineHeight: 1.25
  numeral:
    fontFamily: "Young Serif, Georgia, serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1
rounded:
  sm: "6px"
  field: "10px"
  button: "12px"
  tab: "14px"
  card: "20px"
  art: "24px"
  full: "999px"
spacing:
  gutter: "clamp(16px, 4vw, 40px)"
  section: "clamp(72px, 10vw, 128px)"
  head-gap: "clamp(40px, 5vw, 64px)"
  column-gap: "clamp(28px, 5vw, 72px)"
  row: "22px"
  max: "1200px"
components:
  button-primary:
    backgroundColor: "{colors.millo}"
    textColor: "{colors.lousa}"
    typography: "{typography.label}"
    rounded: "{rounded.button}"
    padding: "14px 24px"
    height: "52px"
  button-primary-hover:
    backgroundColor: "{colors.millo-hover}"
  button-line:
    backgroundColor: "transparent"
    textColor: "{colors.lousa}"
    rounded: "{rounded.button}"
    padding: "14px 24px"
    height: "52px"
  button-line-hover:
    backgroundColor: "{colors.lousa}"
    textColor: "{colors.cal}"
  button-light:
    backgroundColor: "{colors.on-dark}"
    textColor: "{colors.carballo}"
    rounded: "{rounded.button}"
    padding: "14px 24px"
  button-whatsapp:
    backgroundColor: "{colors.whatsapp}"
    textColor: "#ffffff"
    rounded: "{rounded.button}"
    padding: "14px 24px"
  number-disc:
    backgroundColor: "{colors.millo}"
    textColor: "{colors.lousa}"
    typography: "{typography.numeral}"
    rounded: "{rounded.full}"
    size: "40px"
  sector-tab:
    backgroundColor: "rgba(245, 243, 238, .06)"
    textColor: "{colors.on-dark-soft}"
    typography: "{typography.label}"
    rounded: "{rounded.tab}"
    padding: "8px 16px 8px 8px"
    height: "60px"
  sector-tab-selected:
    backgroundColor: "{colors.on-dark}"
    textColor: "{colors.carballo}"
  input:
    backgroundColor: "{colors.cal}"
    textColor: "{colors.lousa}"
    rounded: "{rounded.field}"
    padding: "13px 14px"
    height: "50px"
  input-focus:
    backgroundColor: "#ffffff"
  notebook:
    backgroundColor: "{colors.paper}"
    textColor: "{colors.lousa}"
    padding: "28px 28px 24px"
---

# Design System: Ten Xeito

## Overview

**Creative North Star: "The Working Parish"**

The page is a walk through a Galician parish where the technology is already in use, not a SaaS landing page. The ground is whitewash (cal). Oak and meadow greens fill the large bands. Corn yellow (millo) is held back for the one thing a visitor should do. A flat illustrated landscape (stone house, hórreo, cows, sensor post) carries the subject matter, and three numbered discs (01, 02, 03) tie the landscape, the lines of work and the use cases into a single thread.

Readers are often older, not confident with technology and on a phone, so the system favours large type (18px body, never under 14px), generous touch targets (44px minimum, 52px for primary buttons) and high contrast. Structure comes from hairline rules and open rows, not from boxes. Where a container does appear (the form, the visit notebook, illustrations), it is a soft rounded sheet.

The tone is sturdy and friendly. Young Serif has the solidity of a conserva label and does all the display work at a single weight. Atkinson Hyperlegible Next does everything else.

**Key Characteristics:**
- Whitewash ground with full-bleed green bands (carballo for sectors, prado for contact) and one granite band (cal-2 for grants).
- Millo yellow means "act here" or "this is one of the three lines", never decoration.
- Hairline rules (1px `line`) between rows and columns in place of cards.
- Numbered discs 01/02/03 as the recurring wayfinding device.
- Flat vector illustration in a warm earth palette, inside rounded frames.
- Motion is limited to the landscape marker pulse and a short panel entrance, both behind `prefers-reduced-motion: no-preference`.

## Colors

A warm, earthy palette: limestone neutrals, two forest greens and one corn yellow that does the pointing.

### Primary
- **Verde Prado / Meadow Green** (`prado`): the brand green. Used for inline emphasis (`b` in leads), text links, list leaves, step-one discs, the notebook's top rule, the founder rule, focus borders on inputs and the full contact band. The build darkened it from the brief's #3d7a3f so that text links meet contrast on cal.
- **Verde Carballo / Oak Green** (`carballo`): the deep field. Used for the sector-tabs band and as text on light buttons placed on dark green.

### Secondary
- **Millo / Corn Yellow** (`millo`): the action colour. Primary buttons, numbered discs, the hero underline stroke, the `:focus-visible` outline on dark bands only, `::selection`, hover underlines in navigation and the case line tag on dark green. Hover brightens to `millo-hover`. `millo-ink` tints the primary button's shadow only.

### Tertiary
- **Tella / Roof Tile** (`tella`): errors only (invalid field borders).
- **WhatsApp Green** (`whatsapp`): restricted to the WhatsApp button and the floating WhatsApp button.

### Neutral
- **Cal / Whitewash** (`cal`): page ground, input fill, mobile menu sheet.
- **Cal-2 / Sun-warmed Granite** (`cal-2`): the grants band, hover fill for the language switch, scrollbar track.
- **Paper** (`paper`): the form and the visit notebook, one step brighter than the ground.
- **Line** (`line`): every hairline rule, input borders, the notebook border.
- **Lousa / Slate Ink** (`lousa`): body text, headings, text on millo.
- **Ink Soft** (`ink-soft`): secondary copy, list items, footer text, nav links at rest.
- **On-dark / On-dark Soft** (`on-dark`, `on-dark-soft`): text on carballo and prado bands.
- **Prado Soft** (`prado-soft`): success message fill, founder initials disc.

### Illustration palette
The SVG landscape and sector scenes reuse a fixed earth set: sky `illo-sky`, roof tile `illo-roof`, timber and doors `illo-timber`, stone walls `illo-stone`, pines `illo-pine`, line work and cow patches `illo-ink`, plus window yellows close to millo. New scenes draw from this set.

### Named Rules
**The One Yellow Rule.** Millo marks the next action or one of the three numbered lines. It is never a background band, a decorative fill or a heading colour.

**The Green Bands Rule.** Dark fields are green (carballo or prado), never black or slate. Lousa is ink, not a surface.

## Typography

**Display Font:** Young Serif (with Georgia, serif)
**Body Font:** Atkinson Hyperlegible Next (with Atkinson Hyperlegible, system-ui, sans-serif)

**Character:** A sturdy, slightly rustic serif at a single regular weight against a sans built for low-vision readers. The serif speaks, the sans explains.

### Hierarchy
- **Display** (400, clamp(48px, 7.4vw, 100px), 0.98): the hero headline only. One word can carry prado colour plus a millo underline stroke.
- **Headline** (400, clamp(36px, 5vw, 60px), 1.08): section titles. The visit and contact sections push to 64–68px.
- **Title** (400, clamp(30px, 3.4vw, 44px), 1.08): the three ways, paired with a number disc on the baseline.
- **Title-sm** (400, 24–30px, 1.2): use-case titles, visit steps, sector names, notebook and founder names.
- **Lead** (400, 20–22px, 1.5): section intros and way intros, capped at 34–38rem.
- **Body** (400, 18px, 1.6; 17px under 600px): running copy, with `text-wrap: pretty`.
- **Label** (700, 15–17px): buttons, nav links, form labels, tabs, FAQ summaries (19px), the case line tag.
- **Numeral** (Young Serif 400, 17px): the digits inside number discs and step counters.

### Named Rules
**The One Weight Serif Rule.** Young Serif is set at 400 only; hierarchy comes from size. Headings use `text-wrap: balance` and slight negative tracking.

**The Fourteen Floor Rule.** No text below 14px. Body copy never drops below 17px.

## Layout

A single 1200px column (`max`) with a fluid gutter of clamp(16px, 4vw, 40px). Sections breathe with clamp(72px, 10vw, 128px) vertical padding, and section heads sit at most 46rem wide with clamp(40px, 5vw, 64px) below them.

Content is laid out in asymmetric two-column grids built with `minmax(0, Nfr)` pairs (5/7, 4/8, 7/5, 6/5, 4/7) and a column gap of clamp(28px, 5vw, 72px) or more. The hero uses 1.35fr/1fr, aligned to the bottom edge. Three-column rows (landscape key, grants) are split by vertical hairlines and have no gutters of their own.

Breakpoints: at 1080px the nav CTA hides; at 900px every grid collapses to one column, nav links move into a toggle sheet, hairlines turn from vertical to horizontal and the notebook stops sticking; at 600px body drops to 17px, hero buttons go full width and the form goes to a single column. The sticky nav is 72px tall (64px on mobile), and `scroll-padding-top` is 84px.

## Elevation & Depth

The page is mostly flat. Depth comes from tonal bands (cal, cal-2, carballo, prado) and from paper sheets one step lighter than the ground. Shadows are soft, low-contrast and tinted. Only three elements carry them, and all three are interactive or need to float.

### Shadow Vocabulary
- **Millo lift** (`box-shadow: 0 6px 16px -8px rgba(122, 86, 8, .55)`): the primary button only, tinted with millo-ink.
- **Form sheet** (`box-shadow: 0 30px 60px -30px rgba(15, 30, 18, .6)`): the contact form lifting off the prado band.
- **Float** (`box-shadow: 0 10px 24px -8px rgba(0, 0, 0, .45)`): the fixed WhatsApp button.

### Named Rules
**The Rules Not Boxes Rule.** Group content with 1px `line` hairlines and open rows. Add a container only when the content is genuinely a separate object, such as a form, a sheet of notes or an illustration.

## Shapes

Rounded but not bubbly. Illustrations sit in large soft frames (20–24px, 18px on mobile). Interactive controls use medium radii (buttons 12px, tabs 14px, fields 10px), and small badges use 6px. Circles are reserved for number discs, step counters, contact icons and the floating button. The leaf is the signature shape. It is a square with three corners fully rounded and the fourth at 8px (logo mark) or 2px (list bullets, rotated −45deg). The notebook has squared top corners (4px) under a 6px prado rule and 16px bottom corners, like a torn-off pad.

## Components

### Buttons
Big, plain and confident: 52px tall, 700 weight, with an optional 20px trailing icon.
- **Shape:** gently rounded (12px).
- **Primary:** millo fill, lousa text, with the millo-lift shadow. Hover brightens to millo-hover and rises 1px; active resets.
- **Line:** transparent with a 2px lousa inset ring. Hover inverts to a lousa fill with cal text.
- **Light:** on-dark fill with carballo text, for use on green bands.
- **WhatsApp:** WhatsApp green fill with white text. Hover darkens to #145f35.
- **Focus:** a 3px lousa outline at 3px offset, used site-wide. On the carballo and prado bands (sectors, contact) it switches to millo, and inside the paper form card it stays lousa.

### Number Disc (signature)
A 40px millo circle holding a Young Serif numeral (01/02/03). It ties the landscape markers, the landscape key, the three-way titles, the use cases and the notebook pills (a compact 24px pill form) back to the three lines of work. Visit steps use an outline variant: a 44px prado ring, with the first step filled.

### Sector Tabs (signature)
On the carballo band: 60px tabs with a 44px illustrated thumbnail, a translucent cal fill (6%) and a 14% border. The selected tab turns solid on-dark with carballo text. The panel below swaps with a 0.45s fade-up. Each panel lists three cases, each with a number disc, a Title-sm heading, soft copy and a trailing millo case line naming its line of work.

### Inputs / Fields
- **Style:** cal fill, 1.5px field border (`#857f70`, 3:1 or better on cal and paper), 10px radius, 50px minimum height, 17px text, 16px bold label above.
- **Focus:** prado border, white fill, a 3px prado halo at 22% and a 3px lousa outline at 2px offset.
- **Error:** tella border. The error message uses a pale tile fill.

### Cards / Containers
- **Visit notebook:** a paper sheet with a 1px line border and 6px prado top rule, sticky at 104px on desktop. Its rows are separated by hairlines and lead with a short prado dash or a millo number pill.
- **Contact form:** a paper sheet with a 20px radius, 24–40px padding and the form-sheet shadow, on the prado band.

### Navigation
A sticky bar in translucent cal (94%) that gains a hairline bottom border once scrolled. Links are ink-soft 600 16px, and on hover they turn lousa with a 3px millo underline. The language switch is a set of 40px text buttons, with the active language marked by a 3px millo underline. The primary CTA sits at the right edge. Below 900px a 44px menu toggle opens a full-width cal sheet with 18px links.

### FAQ
Disclosure rows between hairlines with 19px bold summaries and a drawn prado chevron (a rotated bordered square) that turns 180° on open.

## Do's and Don'ts

### Do:
- **Do** keep millo for the next action and the 01/02/03 numbering only.
- **Do** separate rows and columns with 1px `line` hairlines before reaching for a box.
- **Do** use the number disc whenever content maps to one of the three lines of work.
- **Do** keep touch targets at 44px or more (52px for primary buttons) and body text at 17px or more.
- **Do** draw new illustrations as flat vectors from the illustration palette, framed with 20–24px radii.
- **Do** wrap any motion in `prefers-reduced-motion: no-preference` and use the `ease-out` curve (cubic-bezier(.16, 1, .3, 1)).

### Don't:
- **Don't** put pill labels or small uppercase kickers above headings. The 24px number pill belongs only inside the notebook rows.
- **Don't** build grids of same-size icon cards. The three lines of work are full-width illustrated rows.
- **Don't** set Young Serif in bold or use it for body copy.
- **Don't** use lousa or black as a section background. Dark bands are carballo or prado.
- **Don't** use tella for anything but errors.
