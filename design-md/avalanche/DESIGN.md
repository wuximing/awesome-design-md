---
version: alpha
name: Avalanche-design-analysis
description: A cinematic, near-black enterprise blockchain site built on signal red (#e22b35), a single proprietary sans (Aeonik) in uppercase Black (900) display weights with collapsed 77%–85% line-height, and full-bleed monochrome photography of alpine peaks, bull sculptures, and classical architecture. Cards are large dark tiles (rounded 16–32px) that accordion open with clip-path animations; CTAs are square, arrow-augmented blocks with no radius at all; tags are the only pill-shaped element. Spacing and type scale are fully fluid (clamp) so the whole rhythm breathes with the viewport.

colors:
  primary: "#e22b35"
  primary-deep: "#b72129"
  primary-darker: "#8c171d"
  primary-soft: "#fbdbdb"
  on-primary: "#ffffff"
  canvas: "#131314"
  canvas-deep: "#000000"
  surface-1: "#1d1d1d"
  surface-2: "#212020"
  surface-3: "#383838"
  surface-glass: "rgba(33,32,32,0.5)"
  surface-inverse: "#ffffff"
  ink: "#f5f7f7"
  ink-strong: "#ffffff"
  ink-muted: "#c6cccd"
  ink-subtle: "#a2afb2"
  ink-faint: "#888c8d"
  ink-faint-2: "#6d7071"
  ink-on-light: "#000000"
  hairline: "#383838"
  hairline-strong: "#6d7071"
  hairline-input: "#c6cccd"
  success: "#4ade80"
  error: "#dc2626"

typography:
  display-hero:
    fontFamily: "Aeonik, system-ui, sans-serif"
    fontSize: 164px
    fontWeight: 900
    lineHeight: 0.77
    letterSpacing: 0px
  display-xl:
    fontFamily: "Aeonik, system-ui, sans-serif"
    fontSize: 64px
    fontWeight: 900
    lineHeight: 0.85
    letterSpacing: 0px
  display-lg:
    fontFamily: "Aeonik, system-ui, sans-serif"
    fontSize: 48px
    fontWeight: 900
    lineHeight: 1
    letterSpacing: 0px
  display-md:
    fontFamily: "Aeonik, system-ui, sans-serif"
    fontSize: 40px
    fontWeight: 900
    lineHeight: 1
    letterSpacing: 0px
  heading-lg:
    fontFamily: "Aeonik, system-ui, sans-serif"
    fontSize: 32px
    fontWeight: 900
    lineHeight: 0.85
    letterSpacing: 0px
  heading-md:
    fontFamily: "Aeonik, system-ui, sans-serif"
    fontSize: 24px
    fontWeight: 900
    lineHeight: 0.85
    letterSpacing: 0px
  heading-sm:
    fontFamily: "Aeonik, system-ui, sans-serif"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 1.2
    letterSpacing: 0px
  body-lg:
    fontFamily: "Aeonik, system-ui, sans-serif"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 1.56
    letterSpacing: 0px
  body-md:
    fontFamily: "Aeonik, system-ui, sans-serif"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0px
  body-sm:
    fontFamily: "Aeonik, system-ui, sans-serif"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 1.43
    letterSpacing: 0px
  caption:
    fontFamily: "Aeonik, system-ui, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1.2
    letterSpacing: 0px
  nav-link:
    fontFamily: "Aeonik, system-ui, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.5
    letterSpacing: 0px
  button:
    fontFamily: "Aeonik, system-ui, sans-serif"
    fontSize: 16px
    fontWeight: 500
    lineHeight: 1.5
    letterSpacing: 0px
  tag:
    fontFamily: "Aeonik, system-ui, sans-serif"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 1
    letterSpacing: 0px

rounded:
  none: 0px
  xs: 3px
  sm: 5px
  md: 6px
  "2xl": 16px
  "4xl": 32px
  full: 9999px

spacing:
  xs: 8px
  sm: 12px
  base: 16px
  md: 24px
  lg: 32px
  xl: 48px
  "2xl": 64px
  "3xl": 96px
  "4xl": 128px
  "5xl": 160px
  "6xl": 200px

components:
  button-primary:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 0px 68px 0px 44px
    height: 66px
  button-primary-deep:
    backgroundColor: "{colors.primary-deep}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 0px 68px 0px 44px
    height: 66px
  button-secondary:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 0px 68px 0px 44px
    height: 66px
  button-ghost:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.button}"
    rounded: "{rounded.none}"
    padding: 0px 24px 0px 0px
    height: 44px
  link-arrow:
    backgroundColor: "{colors.canvas}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 0px 0px 8px 0px
  tag-pill:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-primary}"
    typography: "{typography.tag}"
    rounded: "{rounded.full}"
    padding: 0px 15px
    height: 29px
  tag-pill-muted:
    backgroundColor: "{colors.surface-3}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.tag}"
    rounded: "{rounded.full}"
    padding: 0px 15px
    height: 29px
  card-tile:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.4xl}"
    padding: 40px
  card-tile-active:
    backgroundColor: "{colors.surface-2}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.4xl}"
    padding: 40px
  card-glass:
    backgroundColor: "{colors.surface-glass}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 40px
  card-newsletter:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 40px
  text-input:
    backgroundColor: "{colors.surface-inverse}"
    textColor: "{colors.ink-on-light}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 0px 16px
    height: 66px
  text-input-invalid:
    backgroundColor: "{colors.surface-inverse}"
    textColor: "{colors.ink-on-light}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 0px 16px
    height: 66px
  nav-bar:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.none}"
    padding: 0px 32px
    height: clamp(48px, 5.5rem, 88px)
  nav-item:
    backgroundColor: "{colors.surface-1}"
    textColor: "{colors.ink}"
    typography: "{typography.nav-link}"
    rounded: "{rounded.none}"
    padding: 0px 15px
  footer:
    backgroundColor: "{colors.canvas-deep}"
    textColor: "{colors.ink}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 64px 32px
  footer-heading:
    backgroundColor: "{colors.canvas-deep}"
    textColor: "{colors.ink-strong}"
    typography: "{typography.heading-md}"
    rounded: "{rounded.none}"
    padding: 0px
  footer-link:
    backgroundColor: "{colors.canvas-deep}"
    textColor: "{colors.ink-subtle}"
    typography: "{typography.body-sm}"
    rounded: "{rounded.none}"
    padding: 4px 0px
  search-input:
    backgroundColor: "{colors.surface-inverse}"
    textColor: "{colors.ink-on-light}"
    typography: "{typography.body-md}"
    rounded: "{rounded.none}"
    padding: 0px 48px 0px 32px
    height: 66px
---

## Overview

Avalanche's site is a dark, cinematic enterprise surface: a near-black canvas (`{colors.canvas}` — `#131314`) with full-bleed black-and-white photography of a snow-covered mountain, a bull sculpture, and classical stone architecture sitting behind deep black scrims. The only chromatic voltage in the experience is **signal red** (`{colors.primary}` — `#e22b35`): the hero headline, the primary CTA, the active tag pill, the thin vertical accent bars on interactive cards, and the footer link arrows. Everything else is a cool neutral ladder running from pure white down to `#131314`.

Typography is the second signature. Every text role is set in **Aeonik** (proprietary sans, four weights shipped: Regular 400, Medium 500, Bold 700, Black 900), and display type is always **uppercase Black (900) with collapsed line-height** — hero at `line-height: 0.77` (77%) and section headings at `line-height: 0.85` (`{typography.display-hero}`, `{typography.display-xl}`, `{typography.heading-md}`). Words stack as tight three-line blocks rather than flowing sentences; the compressed vertical rhythm is the brand's most recognizable typographic move.

Layout is built from large, rounded dark tiles (`{rounded.4xl}` — fluid from 16px to 32px) that behave like accordion panels: the active tile occupies most of the viewport while collapsed tiles show as numbered vertical slivers (`01`–`04`) and clip-path animate open. Interactive cards use translucent glass (`{colors.surface-glass}`) with `backdrop-blur-sm` and a **2px–8px red bar pinned to the left edge** (`before:`) instead of a border. Buttons are deliberately **square** (`{rounded.none}`) with a fixed-height fluid block (`height: clamp(38px, 4.5rem, 72px)`) and an arrow icon on the right; the only pill shape in the entire system is the category tag (`{rounded.full}`).

**Key Characteristics:**
- Signal red `{colors.primary}` (`#e22b35`) as the single chromatic accent — hero type, primary CTA, tags, left accent bars, link arrows. Never a decorative wash.
- Uppercase Aeonik Black (900) display type with 77%–85% line-height (`{typography.display-hero}`, `{typography.display-xl}`); body copy stays 400 weight at 1.5 line-height.
- Full-bleed desaturated photography (alpine peak, bull, marble architecture) behind black gradient scrims — imagery carries all texture; the UI stays flat.
- Large dark tiles (`{colors.surface-1}`, `{rounded.4xl}`) that accordion open with clip-path; collapsed state shows numbered vertical slivers.
- Square buttons (`{rounded.none}`) with arrow glyphs and generous horizontal padding; capsule pills only for category tags (`{rounded.full}`).
- Glass cards (`{colors.surface-glass}`) with `backdrop-blur-sm` and a red left edge bar instead of borders.
- Fluid scale: type and spacing are `clamp()`-driven from mobile to 1920px, so the density breathes with the viewport rather than stepping at breakpoints.
- Pure-black footer (`{colors.canvas-deep}`) with an oversized lowercase `avalanche` wordmark rendered as a continuously scrolling horizontal marquee (3 identical copies, 5s linear loop).

## Colors

> **Source pages:** home (`/`).

### Brand & Accent
- **Signal Red** (`{colors.primary}` — `#e22b35`): The brand's sole chromatic accent. Hero headline fill, primary CTA fill, category tag pills, the left accent bar on glass cards, and every arrow glyph in the footer. Also aliased as `--color-red` and `--color-red-500`.
- **Red Deep** (`{colors.primary-deep}` — `#b72129`): `red-600`; the press / darker stop of the red ladder.
- **Red Darker** (`{colors.primary-darker}` — `#8c171d`): `red-700`; deepest red, reserved for dark-surface emphasis and error-adjacent states.
- **Red Soft** (`{colors.primary-soft}` — `#fbdbdb`): `red-100`; pale red tint for light-surface callouts.

### Surface
- **Canvas** (`{colors.canvas}` — `#131314`): Default page background (`neutral-950`). The whole site sits on this.
- **Canvas Deep** (`{colors.canvas-deep}` — `#000000`): Footer and full-black bands.
- **Surface 1** (`{colors.surface-1}` — `#1d1d1d`): `neutral-900`; nav bar, accordion tiles, newsletter card, feature panels.
- **Surface 2** (`{colors.surface-2}` — `#212020`): `neutral-800`; square button fill, active tile hover.
- **Surface 3** (`{colors.surface-3}` — `#383838`): `neutral-700`; muted tags, dividers, raised chrome.
- **Surface Glass** (`{colors.surface-glass}` — `rgba(33,32,32,0.5)`): `neutral-800/50` + `backdrop-blur-sm`; the glass feature cards.
- **Surface Inverse** (`{colors.surface-inverse}` — `#ffffff`): White input fields and inverted cards on dark.

### Text
- **Ink** (`{colors.ink}` — `#f5f7f7`): Default light text (`neutral-50`).
- **Ink Strong** (`{colors.ink-strong}` — `#ffffff`): Pure white for footer headings and hero-adjacent labels.
- **Ink Muted** (`{colors.ink-muted}` — `#c6cccd`): `neutral-300`; secondary body and link text.
- **Ink Subtle** (`{colors.ink-subtle}` — `#a2afb2`): `neutral-400`; section headings (`h2` uses this) and descriptions.
- **Ink Faint** (`{colors.ink-faint}` — `#888c8d`): `neutral-500`; tertiary metadata.
- **Ink Faint 2** (`{colors.ink-faint-2}` — `#6d7071`): `neutral-600`; disabled and fine print.
- **Ink on Light** (`{colors.ink-on-light}` — `#000000`): Text inside white inputs.
- **On Primary** (`{colors.on-primary}` — `#ffffff`): Text on red and on dark fills.

### Semantic
- **Success** (`{colors.success}` — `#4ade80`): Positive / live states.
- **Error** (`{colors.error}` — `#dc2626`): Invalid input border (`input:invalid` swaps the `{colors.hairline-input}` border to this).

## Typography

### Font Family

**Aeonik** (proprietary, weights 400 / 500 / 700 / 900 shipped as static woff2: `Aeonik-Regular`, `Aeonik-Medium`, `Aeonik-Bold`, `Aeonik-Black`). It is the only family in the system — headings, body, buttons, tags, and footer all use `Aeonik, system-ui, sans-serif`. There is no serif and no editorial mono voice on marketing surfaces (the default `ui-monospace` stack exists in the theme but is unused on the home page).

Display type is **always uppercase** and **always weight 900** with negative line-height (`0.85`, exposed as the `--leading-negative` token, and `0.77` on the hero). Body copy never uppercases.

### Hierarchy

| Token | Size (max) | Weight | Line Height | Use |
|---|---|---|---|---|
| `{typography.display-hero}` | 164px (clamp 88 → 164; 44px on mobile) | 900 | 0.77 | Home hero headline |
| `{typography.display-xl}` | 64px | 900 | 0.85 | Section headline (`h2`, "PREDICTABLE PERFORMANCE") |
| `{typography.display-lg}` | 48px | 900 | 1.0 | Full-bleed statement headline |
| `{typography.display-md}` | 40px | 900 | 1.0 | Card headline |
| `{typography.heading-lg}` | 32px | 900 | 0.85 | Sub-section headline |
| `{typography.heading-md}` | 24px | 900 | 0.85 | Footer column headings, compact headings |
| `{typography.heading-sm}` | 20px | 700 | 1.2 | Card title / inline heading |
| `{typography.body-lg}` | 18px | 400 | 1.56 | Lead paragraph |
| `{typography.body-md}` | 16px | 400 | 1.5 | Default body, input text |
| `{typography.body-sm}` | 14px | 400 | 1.43 | Footer links, compact body |
| `{typography.nav-link}` | 14px | 600 | 1.5 | Top navigation items |
| `{typography.button}` | 16px | 500 | 1.5 | All button labels (`capitalize`) |
| `{typography.caption}` | 12px | 400 | 1.2 | Tags, metadata, dates |
| `{typography.tag}` | 12px | 400 | 1.0 | Pill tags ("Institutions") |

### Principles
- **Black 900 + uppercase + collapsed leading is the display voice.** Section headlines set at `line-height: 0.85` with lines stacked flush; the hero goes further to `0.77`. Bumping leading back to 1.2 immediately reads as a different brand.
- **Red display type is the hero's privilege.** The home `h1` is filled in `{colors.primary}` on top of the mountain photo; section `h2`s stay neutral (`{colors.ink-subtle}` / `{colors.ink-muted}`) with only the final phrase ("AT SCALE") flipped to red when the layout wants emphasis.
- **Body never goes below 14px** (except 12px captions and tags), always weight 400, line-height 1.5.
- **Labels are `capitalize`, not uppercase.** Buttons ("Get in touch", "Learn More", "Read More") capitalize words; only display headings and footer category headings are true uppercase.
- **Fluid by default.** The type scale is a `clamp()` ramp (e.g. `text-6xl: clamp(2.125rem, -0.022rem + 3.352vw, 4rem)`), so headlines scale continuously between mobile and 1920px rather than jumping at breakpoints.

### Note on Font Substitutes
Aeonik is proprietary. **Inter** (variable, open source) is the closest free stand-in: set weight 900 for display tiers with `letter-spacing: -0.02em` and `line-height: 0.85` (or `0.77` for the hero) to reproduce the compressed block rhythm. **Space Grotesk** or **Söhne** can approximate the geometric g/g/a shapes. Avoid Roboto/Helvetica — they lose the wide, flat-shouldered uppercase silhouettes that make the headline stack read as Avalanche. Since the brand relies on uppercase Black, any substitute must ship a 900 weight.

## Layout

### Spacing System
- **Base unit**: 4px, implemented entirely as fluid `clamp()` tokens (`--space-*`) with matching `--padding-*`, `--margin-*`, and `--gap-*` aliases.
- **Tokens**: `{spacing.xs}` 4–8px · `{spacing.sm}` 6–12px · `{spacing.base}` 8–16px · `{spacing.md}` 12–24px · `{spacing.lg}` 16–32px · `{spacing.xl}` 26–48px · `{spacing.2xl}` 34–64px · `{spacing.3xl}` 52–96px · `{spacing.4xl}` 68–128px · `{spacing.5xl}` 86–160px · `{spacing.6xl}` 106–200px.
- **Horizontal page gutter**: `{spacing.base}` on mobile, `{spacing.lg}` on `lg` and up (`px-base lg:px-lg`).
- **Section rhythm**: `{spacing.xl}` → `{spacing.4xl}` vertical padding on marketing bands; `{spacing.2xl}` (≈60px at desktop) as internal card padding; `{spacing.3xl}` (≈96px) between a glass card's content and its "Learn More" button.
- **Button geometry**: `--height-button: clamp(2.375rem, -0.059rem + 3.799vw, 4.5rem)` (38–72px), padding-left `{spacing.xl}` and padding-right ~68px to fit the arrow icon.
- **Tag geometry**: `--height-tag: clamp(1.375rem, 0.802rem + 0.894vw, 1.875rem)` (22–30px).

### Grid & Container
- Full-width layout with fluid gutters; no narrow centered column. Max content width token is `--max-width-1920: 1920px`.
- A recurring five-column measure token (`--max-width-col: calc((100vw - var(--space-lg)*2 + 8px)/5)`) governs tile widths in the accordion carousel; collapsed tiles are `var(--tile-width-collapsed)` slivers.
- Two-column splits: text block left, glass card / media right (newsletter band), and 3-up glass card rows ("Institutions / Enterprises / Consumer Applications").
- The accordion section uses `lg:absolute lg:size-full` tiles clipped with `inset(0 calc(100% - var(--tile-width)) 0 0 round var(--radius-4xl))` so the open tile fills the viewport and the remaining three stay as vertical tabs numbered `01`–`04`.
- Text blocks measure roughly 40–55 characters (hero deck ~2 lines at max).

### Whitespace Philosophy
Space is cinematic: the hero fills one viewport (`lg:h-svh`), the open accordion tile fills a full viewport with the headline in the top third and imagery anchoring the bottom edge. Section transitions rely on `{spacing.3xl}`–`{spacing.4xl}` gaps and the alternating `{colors.canvas}` / `{colors.surface-1}` / `{colors.canvas-deep}` surfaces. Nothing is dense; body copy is small (16px) against huge headlines so the contrast in scale does the work.

## Elevation & Depth

The system is **almost shadowless** — depth is built from surface polarity, scrims, and glass rather than drop shadows.

| Level | Treatment | Use |
|---|---|---|
| 0 | Flat fill on `{colors.canvas}` or `{colors.surface-1}` | Default bands and tiles |
| 1 | `bg-neutral-800/50` + `backdrop-blur-sm` (`{colors.surface-glass}`) | Glass feature cards over photography |
| 2 | Linear black scrim gradient (`.overlay`: `--from` / `--to`, `--alpha: 0.85`) | Darkening full-bleed photography behind text |
| 3 | Red left accent bar (`2px` mobile → `{spacing.xs}` up to 8px on `lg`) | Marks an interactive glass card; the only "edge" emphasis |
| Focus | `box-shadow` ring (`rgb(0,0,0) 0 0 0 0` / white ring on dark) | Accessible focus outlines |

One explicit soft glow exists in the theme (`rgba(0,0,0,0.25) 0px 0px 35px 0px`) for elevated overlays such as dropdowns.

### Decorative Depth
The primary depth medium is **photography + gradient scrims**. Nearly every major band layers a full-bleed monochrome image (mountain peak in the hero, exploding marble pediment in the accordion tile, a dark editorial photo behind the "real stories" band) under a bottom-to-top black gradient. The `.dark` overlay class toggles that scrim on; sections that should feel "open" set `--from: transparent` / `--to: transparent`. Depth reads as cinematic darkness, not as UI drop shadows.

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| `{rounded.none}` | 0px | All buttons, inputs, glass cards, newsletter card, footer |
| `{rounded.xs}` | 3px | Small chrome details |
| `{rounded.sm}` | 5px | Compact surfaces |
| `{rounded.md}` | 6px | Theme default radius (used sparingly) |
| `{rounded.2xl}` | clamp 8–16px | Mobile accordion tiles (`rounded-2xl`) |
| `{rounded.4xl}` | clamp 16–32px (~29.5px desktop) | Desktop accordion tiles, big feature panels |
| `{rounded.full}` | 9999px | Category tag pills, circular arrow buttons |

The shape logic is deliberate: **cards are round, actions are square**. The large `{rounded.4xl}` tiles and pill tags are the only soft geometry; buttons, inputs, and the newsletter block keep hard 90° corners.

### Photography Geometry
Photography is **full-bleed, monochrome/desaturated, cinematic**. Images run edge to edge behind text (hero mountain, accordion pedestal, dark portrait band) and are never boxed in a small rounded thumbnail. Editorial cards (news items) use a 4:3-ish image block with a thin red line on the left edge of the text panel. No visible rounded corners on photography itself — the container (`{rounded.4xl}` tile) does the clipping with `overflow-hidden`.

## Components

### Buttons

**`button-primary`** — the red CTA ("Get in touch", "Submit").
- Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.button}` (`capitalize`), **no radius** (`{rounded.none}`), height `~66px` (`clamp(38px → 72px)` via `--height-button`), padding `0px 68px 0px 44px` (arrow reserves ~68px on the right), white text weight 500.
- Pressed state darkens to `{colors.primary-deep}`.
- Arrow icon sits on the right, inherits the button height, animates on hover.

**`button-secondary`** — dark neutral CTA ("Learn More" inside dark cards).
- Background `{colors.surface-2}` (`#212020`), text `{colors.on-primary}`, same square geometry and arrow padding. Hover lifts to `{colors.surface-3}`.

**`button-ghost`** — text-only action ("Read More").
- Transparent on canvas, text `{colors.ink}` in `{typography.button}`, arrow glyph trailing with ~24px right padding, no fill, no radius.

### Cards & Containers

**`card-tile`** — the accordion tile / large feature panel.
- Background `{colors.surface-1}`, `{rounded.4xl}` (`16–32px`), `overflow: hidden`, internal padding `{spacing.2xl}` (≈40–60px). On hover the active tile moves to `{colors.surface-2}`.
- Includes a large index label (`01`–`04`) in the top-left corner in `{typography.caption}`/body weight, the display headline below, body copy beside or under it, and full-bleed imagery anchored to the bottom edge.
- Collapsed tiles render as narrow rounded slivers with the index number and a red circular arrow button (`{rounded.full}`, `bg-red`) pinned bottom-right.

**`card-glass`** — translucent feature tile ("Institutions / Enterprises / Consumer Applications").
- Background `{colors.surface-glass}` (`rgba(33,32,32,0.5)`) with `backdrop-blur-sm`, square corners (`{rounded.none}`), padding `{spacing.2xl}` (≈60px desktop), and a **red left accent bar** (`2px` mobile → `{spacing.xs}` ≈8px on `lg`) rendered as `::before`, `top:0; left:0; height:100%`. Holds a small uppercase label and a white "Learn More" button at the bottom.
- Only the first card in a group shows the bar by default (`first:before:block`); on hover/focus the bar can move to the hovered card.

**`card-newsletter`** — signup block inside the "real stories" band.
- Background `{colors.surface-1}`, square corners, red left edge bar, contains a display headline in `{typography.display-md}` ("AVALANCHE IS THE BUSINESS CHAIN FOR REAL-WORLD FINANCE"), an email input, two consent checkboxes, and a red `button-primary` submit.

**Editorial/news card** — black panel with a red vertical rule on its left edge, an image block above, a red `tag-pill` category label ("Institutions"), a date/read-time caption, an uppercase Black headline in `{typography.heading-sm}`/`{typography.heading-md}`, and a `button-ghost` "Read More →" at the bottom.

### Inputs & Forms

**`text-input`** — the white square field used in the newsletter form and search.
- Background `{colors.surface-inverse}` (`#ffffff`), text `{colors.ink-on-light}` (`#000000`), type `{typography.body-md}` (16px), `border: 1px solid {colors.hairline-input}` (`#c6cccd`), **no radius**, full width, height `--height-button` (~66px), padding-left `{spacing.lg}`/`{spacing.xl}`.
- Focus removes the outline (`outline: none`); the border is the only affordance.
- Invalid state: border swaps to `{colors.error}` (`#dc2626`); placeholder colour sits on `{colors.hairline-input}`.
- Labels are rendered as floating/overlay text inside the field (`.input-field` + `peer` pattern), with the placeholder hidden once focused.
- Checkboxes: square, 1px white/grey outline, black fill when checked.

### Navigation

**`nav-bar`** — fixed top bar.
- Background `{colors.surface-1}` (`#1d1d1d`), full width, `height: clamp(48px, 5.5rem, 88px)` (`--navbar-height`), z-index above content, `position: fixed`.
- Left: Avalanche logo mark (red triangle) + white lowercase `avalanche` wordmark.
- Center: four items — Industries, Build, Ecosystem, About — in `{typography.nav-link}` (14px, weight 600, white, `letter-spacing` normal). Items open full-width accordion dropdown panels with `{colors.surface-1}` background; hover turns text `{colors.primary}`.
- Desktop nav has no pill CTA; the mobile menu uses the accordion pattern.

### Pills, Tags, and Chips

**`tag-pill`** — the only fully rounded element.
- Background `{colors.primary}`, text `{colors.on-primary}`, type `{typography.tag}` (12px, line-height 1), `{rounded.full}`, height `--height-tag` (22–30px), horizontal padding `{spacing.base}` (~15px desktop).
- `tag-pill-muted` uses `{colors.surface-3}` with `{colors.ink-muted}` text for secondary categories.

### Signature Components

**Accordion tile carousel** — four full-height tiles (`01`–`04`) where the active one expands to fill the viewport and the other three collapse into numbered vertical slivers. Driven by `data-active` attributes and `clip-path: inset(0 calc(100% - var(--tile-width)) 0 0 round var(--radius-4xl))` with a `1000ms` `--ease-out-quart` transition. This is the site's most distinctive interaction.

**Red left accent bar** — every interactive glass card and the newsletter block carries a `2px`–`8px` solid `{colors.primary}` vertical bar at its left edge instead of a border. It is the brand's "this is clickable" signal.

**Full-bleed monochrome hero** — `100svh` section, mountain photograph behind a black gradient scrim, logo/nav fixed on top, uppercase `{typography.display-hero}` headline in `{colors.primary}` filling the left 60% of the screen, a 2-line white deck under it, and a square red CTA at the bottom-left. The section parks a floating news card in the bottom-right corner with a red 1px top-left rule.

**Big editorial numerals** — `01` / `02` / `03` / `04` section index markers in `{typography.caption}`/body, sitting top-left inside each tile, used as wayfinding instead of breadcrumbs.

**Oversized footer wordmark marquee** — the lowercase `avalanche` wordmark is an SVG lockup (viewBox `640 × 98`) repeated as **3 identical `.marquee-content` copies** inside a full-width `overflow: clip` wrapper (`user-select: none`). Each copy spans `calc(100vw - var(--padding-3xl)*2)` (auto height on `lg`, `h-32` on mobile) with a `pr-16 lg:pr-32` trailing gap, and each copy runs `animation: marquee 5s linear infinite` translating `translateX(-100%)` — so the huge white wordmark scrolls horizontally in a seamless loop on `{colors.canvas-deep}`. Adding `.stop` pauses the loop on hover.

**Arrow glyph** — a thin diagonal / right arrow (`↗` / `→`) in `{colors.primary}` used inside buttons, on external footer links, and as the circular red button on collapsed tiles.

**`footer` / `footer-heading` / `footer-link`** — pure black `{colors.canvas-deep}` footer, `min-height: calc(100svh - var(--navbar-height))`, link columns headed by uppercase `heading-md` (weight 900, `line-height: 0.85`, white) with muted `{colors.ink-subtle}` links and red arrows for external links. Left column carries the red logo mark; the bottom band holds the scrolling giant-wordmark marquee and "Created by Wonder Makers".

**Section overlay (`.overlay`)** — gradient scrim applied to full-bleed photo sections; `::before` is a `linear-gradient` from `--from` to `--to` at `--alpha` (default `0.85` black), toggled on via the `.dark` class.

## Do's and Don'ts

### Do
- Use `{colors.primary}` (`#e22b35`) as the single chromatic accent: hero type, primary CTA, tags, left accent bars, arrows.
- Set every display headline in uppercase Aeonik **Black 900** with `line-height: 0.85` (or `0.77` for the hero).
- Keep the page on `{colors.canvas}` (`#131314`) with `{colors.surface-1}` tiles and a `{colors.canvas-deep}` footer; alternate surfaces rather than adding borders.
- Use **square** buttons (`{rounded.none}`) with arrow glyphs and `height: clamp(38px, 4.5rem, 72px)`; reserve `{rounded.full}` for tags and circular icon buttons.
- Give glass cards a red left accent bar (`::before`) and `backdrop-blur-sm` instead of a border or shadow.
- Drive type and spacing with the fluid `clamp()` tokens so density scales continuously with viewport.
- Let full-bleed monochrome photography carry the texture, darkened by a bottom-to-top black scrim.

### Don't
- Don't add a second accent hue — the palette is signal red plus a cool neutral ladder, nothing else.
- Don't round buttons or inputs — a 6–12px radius on a CTA breaks the square-block language.
- Don't set display type in weight 400–700 or with normal line-height; the compressed Black uppercase is the brand.
- Don't put drop shadows on cards — depth comes from surface polarity, glass, and scrims.
- Don't use uppercase for button labels or body copy — only display headings and footer column headings uppercase.
- Don't make photos small rounded thumbnails — images are full-bleed, desaturated, and clipped by their `{rounded.4xl}` container.
- Don't introduce a serif or mono typeface on marketing surfaces; Aeonik carries every role.

## Responsive Behavior

### Breakpoints

| Name | Width | Key Changes |
|---|---|---|
| Mobile | < 640px | Hero type 44px; single column; tiles `{rounded.2xl}` (8–16px); nav collapses to accordion menu; red accent bar `2px` |
| Small | 640–1024px | Display steps up the `clamp()` ramp; 2-up card rows; padding grows via fluid tokens |
| Desktop (`lg`) | ≥ 1025px | Accordion tile carousel (absolute tiles + clip-path); `{rounded.4xl}` tiles; red bar `{spacing.xs}`; nav horizontal with dropdown panels |
| Wide | ≥ 1440px / 1920px | Hero reaches 164px; max container 1920px; spacing hits the top of each clamp |

### Touch Targets
- Buttons render at 38–72px height (`--height-button`), never below 38px, so they clear 44px on desktop and approach it with padding on mobile.
- Nav accordion rows are `p-lg` (16–32px) tall on mobile; tag pills stay 22–30px but sit inside larger hit areas.
- Checkboxes and the newsletter submit keep the same 66px control height as inputs.

### Collapsing Strategy
- Display scale is continuous (`clamp()`), so the hero goes 44px → 164px without discrete jumps; section `h2`s scale from 18px up to 64px.
- Five-column tile carousel collapses to a single stacked accordion on mobile; tiles switch from `lg:absolute` clip-path to normal flow with `rounded-2xl`.
- Glass cards go from 3-up rows to a single vertical stack; padding drops from `{spacing.2xl}` to `{spacing.lg}`.
- Nav links collapse into a full-screen accordion menu; the red CTA remains in the menu footer.

### Image Behavior
Full-bleed backgrounds use responsive `sizes`/`srcset` crops (hero hero image serves `(max-width: 620px) 620px` and larger). Monochrome treatment is applied consistently across crops. On mobile, image bands keep the same aspect framing behind the scrim rather than being hidden. Card thumbnails crop center; editorial images stay 4:3.

## Iteration Guide

1. Focus on ONE component at a time and reference its YAML key directly (`{components.card-tile}`, `{components.button-primary}`, `{colors.surface-glass}`).
2. New variants (`-active`, `-pressed`, `-invalid`) live as separate `components:` entries — never inline hex.
3. Run `npx @google/design.md lint DESIGN.md` after edits to catch broken refs, contrast issues, and orphaned tokens.
4. Default body to `{typography.body-md}` (16px/1.5); reserve Black 900 uppercase for display tokens only.
5. Default surface to `{colors.canvas}`; alternate `{colors.surface-1}` for tiles and `{colors.canvas-deep}` for the footer — don't invent new grays.
6. Red is scarce: one primary CTA and one accent bar per band; hovers shift text to `{colors.primary}`, they don't fill a new red block.
7. Keep buttons square and arrowed; if a new action needs emphasis, grow it vertically via `--height-button` rather than rounding it.
8. Every section needs one full-bleed mono image or one large tile — the page should never be a plain text stack.

## Known Gaps

- **Hover/focus states:** only the text-to-red hover and the `neutral-900 → neutral-800` tile hover are documented; exact focus-ring colors on all interactive elements were not captured.
- **Dropdown menu internals:** the full-screen accordion nav panels and their featured-news blocks are structured but their scroll/transition states were not fully extracted.
- **Pricing / product sub-pages:** analysis is based on the home page only; `/institutions`, `/tickets`, and build portal pages may introduce additional tokens.
- **Dark/light theme:** the markup carries `.dark` utility classes (`bg-white dark:bg-neutral-950`), but only the dark presentation is shipped on the public site — no light theme tokens were captured.
- **Motion curves:** several easing tokens (`--ease-out-quart`, `--ease-in-out-cubic`) and timings (`1000ms` clip-path, `100ms` background) are documented; scroll-triggered reveal timings (`group-visible/section`) were not verified in motion.
- **Footer marquee details:** the loop is a constant `5s linear infinite` `translateX(-100%)` animation with no easing; whether it pauses on `prefers-reduced-motion` or on scroll was not verified.
