---
version: alpha
name: Glass-Neumorphism-design-analysis
description: "An analysis of a pastel 'aurora glassmorphism + neumorphism' mobile UI kit (billed as 36 screens, three hero screens shown). Frosted lavender-pink glass panels float over a pink→periwinkle→violet mesh backdrop with blurred 3D glass orbs; opaque milky-white cards and a single violet accent family (#8e6cf0 → #c77dff) provide the only contrast. Every screen shares an oversized ultra-light numeral, small muted labels, 16–32px radii, 1px semi-transparent white strokes, soft purple-tinted shadows, a glass capsule bottom navigation bar, and a raised circular purple voice/mic button at its center."

colors:
  primary: "#8e6cf0"
  primary-deep: "#7c4dff"
  primary-bright: "#a855f7"
  primary-glow: "#c77dff"
  primary-soft: "#e9dcff"
  orchid: "#d97ae4"
  pink-glow: "#f49be0"
  periwinkle: "#b9c2f5"
  sky: "#b9eafb"
  lilac-pale: "#f6e2fd"
  blush: "#fbcff5"
  on-primary: "#ffffff"
  ink: "#2e2147"
  ink-strong: "#241733"
  ink-body: "#4a3b63"
  ink-muted: "#6f6289"
  ink-subtle: "#9a8fb0"
  ink-faint: "#c0b3d3"
  ink-on-accent: "#ffffff"
  glass-strong: "rgba(255,255,255,0.38)"
  glass: "rgba(255,255,255,0.22)"
  glass-faint: "rgba(255,255,255,0.12)"
  glass-border: "rgba(255,255,255,0.55)"
  glass-highlight: "rgba(255,255,255,0.85)"
  surface: "#ffffff"
  surface-soft: "#fbf3ff"
  surface-ice: "#f6f1ff"
  surface-dark: "#3e3956"
  night: "#1e1b2e"
  chart-line: "#b388ff"
  accent-rose: "#e1396d"
  accent-teal: "#22c3c9"
  accent-mint: "#3ddc97"
  accent-azure: "#2f80ed"
  accent-amber: "#ff7a3d"
  accent-yellow: "#fdf853"
  shadow-tint: "#7850c8"
  scrim: "rgba(20,12,40,0.35)"

typography:
  display-xl:
    fontFamily: "Poppins, \"Plus Jakarta Sans\", \"SF Pro Display\", system-ui, sans-serif"
    fontSize: 48px
    fontWeight: 300
    lineHeight: 1.05
    letterSpacing: -0.02em
  display-lg:
    fontFamily: "Poppins, \"Plus Jakarta Sans\", \"SF Pro Display\", system-ui, sans-serif"
    fontSize: 44px
    fontWeight: 300
    lineHeight: 1.08
    letterSpacing: -0.02em
  display-md:
    fontFamily: "Poppins, \"Plus Jakarta Sans\", \"SF Pro Display\", system-ui, sans-serif"
    fontSize: 34px
    fontWeight: 300
    lineHeight: 1.1
    letterSpacing: -0.01em
  screen-title:
    fontFamily: "Poppins, \"Plus Jakarta Sans\", \"SF Pro Display\", system-ui, sans-serif"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0em
  greeting:
    fontFamily: "Poppins, \"Plus Jakarta Sans\", \"SF Pro Display\", system-ui, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0em
  section-title:
    fontFamily: "Poppins, \"Plus Jakarta Sans\", \"SF Pro Display\", system-ui, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0em
  card-title:
    fontFamily: "Poppins, \"Plus Jakarta Sans\", \"SF Pro Display\", system-ui, sans-serif"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.35
    letterSpacing: 0em
  value-lg:
    fontFamily: "Poppins, \"Plus Jakarta Sans\", \"SF Pro Display\", system-ui, sans-serif"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 1.3
    letterSpacing: 0em
  value-sm:
    fontFamily: "Poppins, \"Plus Jakarta Sans\", \"SF Pro Display\", system-ui, sans-serif"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 1.4
    letterSpacing: 0em
  body:
    fontFamily: "Poppins, \"Plus Jakarta Sans\", \"SF Pro Display\", system-ui, sans-serif"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 1.5
    letterSpacing: 0.005em
  label:
    fontFamily: "Poppins, \"Plus Jakarta Sans\", \"SF Pro Display\", system-ui, sans-serif"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 1.4
    letterSpacing: 0.01em
  caption:
    fontFamily: "Poppins, \"Plus Jakarta Sans\", \"SF Pro Display\", system-ui, sans-serif"
    fontSize: 10px
    fontWeight: 400
    lineHeight: 1.4
    letterSpacing: 0.02em
  micro:
    fontFamily: "Poppins, \"Plus Jakarta Sans\", \"SF Pro Display\", system-ui, sans-serif"
    fontSize: 9px
    fontWeight: 500
    lineHeight: 1.2
    letterSpacing: 0.06em
  button:
    fontFamily: "Poppins, \"Plus Jakarta Sans\", \"SF Pro Display\", system-ui, sans-serif"
    fontSize: 13px
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: 0.01em
  chip:
    fontFamily: "Poppins, \"Plus Jakarta Sans\", \"SF Pro Display\", system-ui, sans-serif"
    fontSize: 11px
    fontWeight: 500
    lineHeight: 1.3
    letterSpacing: 0.01em

rounded:
  xs: 8px
  sm: 12px
  md: 16px
  lg: 20px
  xl: 24px
  xxl: 28px
  xxxl: 32px
  full: 999px

spacing:
  xxs: 4px
  xs: 8px
  sm: 12px
  md: 16px
  lg: 20px
  xl: 24px
  xxl: 32px
  xxxl: 40px
  huge: 48px
  gutter: 22px
  screen: 280px

components:
  screen-shell:
    backgroundColor: "{colors.glass}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.xxxl}"
    padding: 24px 20px
    width: 280px
    height: 600px
  top-bar:
    textColor: "{colors.ink}"
    typography: "{typography.screen-title}"
    rounded: "{rounded.full}"
    padding: 0px 4px
    width: 240px
    height: 40px
  icon-button:
    backgroundColor: "{colors.glass-strong}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: 0px
    size: 32px
  icon-button-dark:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body}"
    rounded: "{rounded.md}"
    padding: 0px
    size: 40px
  avatar:
    backgroundColor: "{colors.primary-soft}"
    textColor: "{colors.primary-deep}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    padding: 0px
    size: 32px
  pill-chip:
    backgroundColor: "{colors.glass}"
    textColor: "{colors.ink}"
    typography: "{typography.chip}"
    rounded: "{rounded.full}"
    padding: 6px 12px
    height: 28px
  room-card-glass:
    backgroundColor: "{colors.glass}"
    textColor: "{colors.ink}"
    typography: "{typography.card-title}"
    rounded: "{rounded.xl}"
    padding: 14px
    width: 118px
    height: 128px
  room-card-active:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.card-title}"
    rounded: "{rounded.xl}"
    padding: 14px
    width: 118px
    height: 128px
  tile-icon:
    backgroundColor: "{colors.glass-strong}"
    textColor: "{colors.ink}"
    typography: "{typography.body}"
    rounded: "{rounded.sm}"
    padding: 0px
    size: 40px
  tile-icon-active:
    backgroundColor: "{colors.surface-dark}"
    textColor: "{colors.on-primary}"
    typography: "{typography.body}"
    rounded: "{rounded.sm}"
    padding: 0px
    size: 40px
  dial-track:
    backgroundColor: "{colors.glass-faint}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: 0px
    size: 210px
  dial-center:
    backgroundColor: "{colors.surface-soft}"
    textColor: "{colors.ink-strong}"
    typography: "{typography.display-md}"
    rounded: "{rounded.full}"
    padding: 0px
    size: 150px
  dial-knob:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary-deep}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    padding: 0px
    size: 14px
  temp-card:
    backgroundColor: "{colors.glass-strong}"
    textColor: "{colors.ink}"
    typography: "{typography.card-title}"
    rounded: "{rounded.md}"
    padding: 12px
    width: 84px
    height: 82px
  capacity-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.card-title}"
    rounded: "{rounded.lg}"
    padding: 14px 18px
    width: 236px
    height: 72px
  progress-ring:
    backgroundColor: "{colors.surface-ice}"
    textColor: "{colors.primary-deep}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: 0px
    size: 48px
  bottom-nav:
    backgroundColor: "{colors.glass-strong}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    padding: 8px 12px
    width: 248px
    height: 56px
  nav-item:
    backgroundColor: "{colors.glass}"
    textColor: "{colors.ink-muted}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    padding: 0px
    size: 40px
  nav-item-active:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    typography: "{typography.caption}"
    rounded: "{rounded.full}"
    padding: 0px
    size: 40px
  mic-button:
    backgroundColor: "linear-gradient(135deg, #c77dff 0%, #8e6cf0 100%)"
    textColor: "{colors.on-primary}"
    typography: "{typography.button}"
    rounded: "{rounded.full}"
    padding: 0px
    size: 48px
  chart-dot:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.primary-bright}"
    typography: "{typography.label}"
    rounded: "{rounded.full}"
    padding: 0px
    size: 12px
---

## Overview

This is a **glassmorphism + neumorphism hybrid mobile UI kit** shown on a 1000×1000 showcase sheet. The kit is presented as three hero phone screens — **Smart Home dashboard** ("Good Morning! 08:24"), **Living Room thermostat** ("24°C"), and **Daily Balance energy usage** ("43.058") — over a dreamy pink→lilac→periwinkle field with glossy, out-of-focus 3D blobs. Two smaller rows of thumbnails below show how the same vocabulary recolors into an aqua/mint set, a violet music set, and a dark startup set. A black promotional banner at the bottom reads "36套新拟态毛玻璃UI" with a yellow round logo and orange "Ai" badge; that banner is marketing chrome, not part of the UI palette.

The interface language is **dual-surface**:
- **Glass** (`{colors.glass}` → `{colors.glass-strong}`, `backdrop-filter: blur(20–28px)`) for the screen shell, inactive tiles, icon buttons, chips, the dial track and the bottom navigation capsule.
- **Milky white** (`{colors.surface}`, sometimes a faint pink-tinted `{colors.surface-soft}`) for the **selected / elevated** element: the active "Living room" tile, the center thermostat disc, the capacity card, and the highlighted nav item.

Everything chromatic belongs to one **orchid → violet** family: the microphone button gradient (`{colors.primary-glow}` → `{colors.primary}`), the thermostat progress arc, the energy line chart, the glow on the peak dot and the white avatar ring. Text is a deep aubergine ink (`{colors.ink}`), with supporting labels stepping down three quiet tints (`{colors.ink-muted}`, `{colors.ink-subtle}`, `{colors.ink-faint}`). Density is low: each screen only holds 1 large readout, 1–2 groups and a bottom nav, so the translucent layers and soft background carry the visual richness.

**Key Characteristics:**
- A pastel mesh gradient field (pink `#f49be0` / `#e188ea` → lilac `#e5a5f3` / `#eed2fa` → periwinkle `#b9c2f5` → violet `#9c7afa`) with blurred 3D glass orbs and soft white bloom behind every screen.
- Frosted glass surfaces with **1px semi-transparent white border + top inner highlight + soft violet shadow**; inactive tiles read as slightly recessed, active tiles as crisp white cards that "pop".
- One accent ramp: `{colors.primary-glow}` `#c77dff` → `{colors.primary}` `#8e6cf0` → `{colors.primary-bright}` `#a855f7`; used for controls, charts, glows and gradient text accents, never as large flat fills.
- **Oversized ultra-light numerals** (weight 300, 34–48px, tight tracking) as the main display element on each screen; everything else stays 10–18px with semibold labels.
- Deep-violet dark tile (`{colors.surface-dark}` `#3e3956`) as the only high-contrast chip in the light screens — used for the active room icon and settings.
- Soft geometry everywhere: 8/12/16/20/24/28/32px radii, fully rounded pills, circular dials/rings/progress and a floating 48px round mic button with a purple glow.
- **Bottom navigation capsule** with the center mic button breaking out above the bar; every hero screen ends with the same nav + thin home indicator.
- A subtle grain/soft-noise on the largest gradients keeps the pastel field from banding.

## Colors

> **Source:** one 1000×1000 showcase image (three main screens + three style thumbnails + marketing banner). Hex values are pixel-sampled / visually estimated approximations because translucent glass shifts with what sits behind it.

### Brand & Accent
- **Violet** (`{colors.primary}` — `#8e6cf0`): The mid stop of the accent ramp. Base for active controls, the darker end of the mic gradient, selected indicators and primary icons.
- **Violet Deep** (`{colors.primary-deep}` — `#7c4dff`): Deepest accent; text/icons placed on soft violet surfaces, the start of progress arcs and the strongest end of chart strokes.
- **Violet Bright** (`{colors.primary-bright}` — `#a855f7`): The bright end of the microphone button, chart glow dots and gradient headline accents.
- **Violet Glow** (`{colors.primary-glow}` — `#c77dff`): Lighter gradient stop of the mic button and the soft halo around raised buttons.
- **Violet Soft** (`{colors.primary-soft}` — `#e9dcff`): Recessed tint for avatars, progress rings and disabled accent backgrounds.
- **Chart Line** (`{colors.chart-line}` — `#b388ff`): The 2px smooth line in the "Electricity Usage" chart; path fill fades this hue from ~35% to 0%.

### Background Field
The field is a multi-stop mesh, not a flat color. Observed stops:
- **Pink Glow** (`{colors.pink-glow}` — `#f49be0`): Top-left warm start, strongest around the leftmost phone.
- **Orchid** (`{colors.orchid}` — `#d97ae4`): Saturated mid-left pink-violet around the overlapping blobs.
- **Lilac Pale** (`{colors.lilac-pale}` — `#f6e2fd`): The lightest bloom near the top-right and behind the glass screens.
- **Periwinkle** (`{colors.periwinkle}` — `#b9c2f5`): Cool blue-lilac lower-left and mid transitions.
- **Sky** (`{colors.sky}` — `#b9eafb`): Icy highlight near the bottom-left/bottom-center.
- **Blush** (`{colors.blush}` — `#fbcff5`): Soft pink bloom at the outer edges and behind the hero orbs.

Reference background recipe (as a CSS custom property, desktop showcase only):

```css
--field-aurora:
  radial-gradient(120% 90% at 12% 0%, #f49be0 0%, rgba(244,155,224,0) 55%),
  radial-gradient(90% 80% at 88% 12%, #f6e2fd 0%, rgba(246,226,253,0) 55%),
  radial-gradient(100% 90% at 80% 88%, #b9c2f5 0%, rgba(185,194,245,0) 60%),
  radial-gradient(80% 80% at 10% 95%, #b9eafb 0%, rgba(185,234,251,0) 55%),
  linear-gradient(135deg, #e188ea 0%, #d9a6f0 38%, #c5c2fe 72%, #9c7afa 100%);
```

### Glass & Surfaces
Glass tint is white at three strengths. The rendered color on screen is the background showing through, so always pair a tint with blur + a white stroke.

| Surface | Token | Recipe | Use |
|---|---|---|---|
| Glass faint | `{colors.glass-faint}` | `rgba(255,255,255,0.12)` + blur 20px | Dial track, large inactive rails |
| Glass | `{colors.glass}` | `rgba(255,255,255,0.22)` + blur 22–28px | Screen shell, inactive room tiles, chips, nav bar |
| Glass strong | `{colors.glass-strong}` | `rgba(255,255,255,0.38)` + blur 16px | Icon buttons, small stat cards, active surfaces inside the nav |
| Glass border | `{colors.glass-border}` | `rgba(255,255,255,0.55)` solid 1px | Outline for every glass panel/tile |
| Glass highlight | `{colors.glass-highlight}` | `rgba(255,255,255,0.85)` | Inset top highlight / 1px top stroke |
| White | `{colors.surface}` | `#ffffff` | Active room tile, dial knob, full-opacity cards, peak dot |
| Soft White | `{colors.surface-soft}` | `#fbf3ff` | Thermostat center disc, inner cards |
| Ice White | `{colors.surface-ice}` | `#f6f1ff` | Progress ring rails, quiet rows |
| Dark Chip | `{colors.surface-dark}` | `#3e3956` | Active dark icon tile; the deep, inked counterweight to all the pastel |
| Night | `{colors.night}` | `#1e1b2e` | Base of the dark variant thumbnail (orange glow) |
| Scrim | `{colors.scrim}` | `rgba(20,12,40,0.35)` | Dimming behind sheets/modals or over media |

### Text
- **Ink** (`{colors.ink}` — `#2e2147`): Screen title, clock, room names, primary values. The only text colour with full emphasis.
- **Ink Strong** (`{colors.ink-strong}` — `#241733`): The 24°C readout on the thermostat center disc.
- **Ink Body** (`{colors.ink-body}` — `#4a3b63`): Slightly softer primary copy on glass.
- **Ink Muted** (`{colors.ink-muted}` — `#6f6289`): Section labels (`Room`, `Electricity Usage`, `Current temp`), nav icons, inactive icons.
- **Ink Subtle** (`{colors.ink-subtle}` — `#9a8fb0`): Secondary labels (`Heating`, `Devices`, `Today`, axis ticks).
- **Ink Faint** (`{colors.ink-faint}` — `#c0b3d3`): Hairline helper text/units that must nearly disappear.
- **On Primary** (`{colors.on-primary}` — `#ffffff`): Text/icons on dark chips and the violet mic button.
- **Ink on Accent** (`{colors.ink-on-accent}` — `#ffffff`): Same role, used when the accent sits on a saturated chip.

### Supporting & Variant Accents
The hero screens use **no second accent colour**. These appear only in the kit's variant thumbnails and support states:
- **Rose** (`{colors.accent-rose}` — `#e1396d`): Alert/energy-saver pill in the music/violet variant.
- **Teal** (`{colors.accent-teal}` — `#22c3c9`): Aqua variant primary; charts/links on that skin.
- **Mint** (`{colors.accent-mint}` — `#3ddc97`): Aqua variant success/progress.
- **Azure** (`{colors.accent-azure}` — `#2f80ed`): Aqua variant links and active icons.
- **Amber** (`{colors.accent-amber}` — `#ff7a3d`): Dark startup variant CTA/glow accent.
- **Yellow** (`{colors.accent-yellow}` — `#fdf853`): Marketing banner logo only — do not introduce it into product UI.

**Ratio guidance:** ~60% pastel field, ~30% glass/white surfaces, ~8% violet accent/glow, ~2% deep-ink text. Never more than one accent hue per screen.

## Typography

### Font Family
The hero screens use a **geometric sans-serif** in the Poppins / SF Pro Display / Plus Jakarta Sans family — round `o`, single-storey `a` features in labels such as `Daily Balance`, `Room`, `View All`. The numerals are the same family at a **very light weight (300)**, giving the clocks, temperature and balance their airy editorial feel. No serif, no monospace, no letter-spaced uppercase except tiny timeline ticks.

Closest free stack: **Poppins** (weights 300/400/500/600) or **Plus Jakarta Sans**. For Simplified Chinese products use **Noto Sans SC** with the same weight logic (300 for big numbers, 600 for titles).

### Hierarchy

| Token | Size / Line | Weight | Tracking | Use |
|---|---|---|---|---|
| `{typography.display-xl}` | 48 / 1.05 | 300 | −0.02em | "43.058" Daily Balance number |
| `{typography.display-lg}` | 44 / 1.08 | 300 | −0.02em | "08:24" clock; "24°C" when shown standalone |
| `{typography.display-md}` | 34 / 1.1 | 300 | −0.01em | Temperature reading inside the dial disc |
| `{typography.screen-title}` | 18 / 1.3 | 600 | 0 | Centered top-bar titles: Living Room, Daily Balance |
| `{typography.greeting}` | 14 / 1.4 | 600 | 0 | "Good Morning!" |
| `{typography.section-title}` | 14 / 1.4 | 600 | 0 | "Room", "Electricity Usage" |
| `{typography.card-title}` | 13 / 1.35 | 600 | 0 | Room names, capacity label, mini card headers |
| `{typography.value-lg}` | 20 / 1.3 | 600 | 0 | 7,876 kW, 76%, stat values |
| `{typography.value-sm}` | 14 / 1.4 | 600 | 0 | 24°C / 15°C / 26°C inside the 3-up mini cards |
| `{typography.body}` | 13 / 1.5 | 400 | +0.005em | Default supporting body |
| `{typography.label}` | 11 / 1.4 | 500 | +0.01em | Current temp / humidity, Heating / Cooling, Today |
| `{typography.caption}` | 10 / 1.4 | 400 | +0.02em | "2 Devices", bottom nav labels, time axis |
| `{typography.micro}` | 9 / 1.2 | 500 | +0.06em | Timeline ticks (10:00…18:00), overlines |
| `{typography.button}` | 13 / 1.2 | 600 | +0.01em | Mic button label/initial, primary actions |
| `{typography.chip}` | 11 / 1.3 | 500 | +0.01em | "Today ⌄", "View All ⌄" pills |

### Principles
- **Numbers are the hero; labels are whispers.** Every screen has exactly one oversized number (clock, temperature, balance). It is set at weight **300**, tight tracking, deep ink; its supporting label is 10–11px and muted.
- **Semibold is reserved for names and actions.** Screen titles, section titles, card titles and values use 600; body copy stays 400–500. Do not bold the big numbers — that destroys the airy luxury feel.
- **Units ride small.** `°C`, `%`, `kW`, `kWh` sit smaller than their value, on the baseline or slightly raised (e.g. 34px numeral + 14px `°C` + a 9px `Temperature` caption below).
- **Three text levels maximum per card:** primary value (`{colors.ink}`), label (`{colors.ink-muted}`), helper (`{colors.ink-subtle}` / `{colors.ink-faint}`). Never more.
- **All labels are sentence case, not uppercase.** "Good Morning!", "Room", "Today", "View All". Only the 9–10px axis ticks can be tiny and quiet.
- **Tabular figures** for clocks, temperatures and currency; `font-variant-numeric: tabular-nums;` avoids jitter in live updates.
- **Line heights are tight for display (1.05–1.1) and calm for body (1.5).** Do not add letter-spacing to display numerals.

### Font Substitutes
Poppins is the best open substitute (300/400/500/600 available on Google Fonts). Alternatives: **Plus Jakarta Sans** (slightly wider, more contemporary), **DM Sans** (rounder, close to SF Pro), or the system font for an iOS-native feel. Pair any of them with `font-feature-settings: "tnum" 1` for data. If replacing with Noto Sans SC for Chinese, keep Latin/numbers in Poppins for the display digits; CJK text uses Noto Sans SC 400/500/600.

## Layout

### Showcase Sheet Anatomy (1000×1000 source)
The reference is a marketing board, so its geometry is not an app layout; still useful for understanding the kit:

| Band | Y range (px) | Content |
|---|---|---|
| Hero stage | 0–650 | Three portrait phone screens evenly spaced (≈280×595 each), standing on the pastel aurora field; large blurred glass orbs bleed in from the edges; a faint horizontal dot grid sits at the right edge |
| Variant row | 650–895 | Three thumbnail strips: aqua/teal onboarding set, violet music/playlist set, dark startup set with orange spheres |
| Promo banner | 895–1000 | Solid black bar: yellow circular logo left, heavy white Chinese headline, orange "Ai" rounded-square badge right |

The three hero screens share an identical outer shell and bottom navigation, and change only their content module — keep that modularity when extending the kit.

### Screen Template
- **Shell**: portrait glass card `280 × 600px` (`{components.screen-shell}`), corner radius `{rounded.xxxl}` (32px), 1px `{colors.glass-border}` stroke, soft outer shadow. The real product would render at 375–430pt logical width; the showcase scales uniformly.
- **Inner padding**: `{spacing.gutter}` 22px left/right, `{spacing.xl}` 24px top, `{spacing.lg}` 20px above the bottom nav.
- **Top bar**: 40px tall, 3 slots — left 32px glass icon button (grid/back), centered 18px title, right 32px settings/hexagon button. On the Home screen, the top row is instead a 32px menu icon + circular avatar on left/right.
- **Bottom nav**: 248×56px glass capsule anchored 20px from the bottom (with a 4px home-indicator bar beneath it); center mic button 48px, lifted ~14px above the capsule center and overlapping its top edge. Content never sits under the nav — the scroll area ends above it.
- **Corner radii grow with size**: 16px small controls, 20–24px content cards, 28–32px screen shell & large surfaces. Everything is concentric — inner radii are at least 8px smaller than the parent's.

### Per-Screen Layout

**Home (left)** — 1 column inside the shell, 2-column card grid:
1. Top row: menu icon (glass button) · avatar (32px, white ring).
2. Greeting block: "Good Morning!" 14px semibold in `{colors.ink}`, then "08:24" at `{typography.display-lg}` 44px light, left-aligned, 4px below the greeting.
3. Section header row: "Room" 14px semibold left; "View All ⌄" 11px muted right-aligned — same baseline.
4. **2×2 room grid**: 118×128px tiles, 12px gap. Each tile = 40px icon tile at top-left (active one dark `{colors.surface-dark}` with white icon, others glass), room name at the bottom-left, "2 Devices" caption 10px below in `{colors.ink-subtle}`. Active card is opaque white with soft violet shadow; others are frosted glass.
5. Bottom nav + raised mic button; home indicator.

**Living Room (middle)** — vertical stack centered around a hero dial:
1. Top bar: back chevron · "Living Room" · hexagon settings.
2. **Circular thermostat** (≈210px): outer faint tick ring; a 4px arc track in `{colors.glass-faint}`; the active arc sweeps from the left around the top to ~2 o'clock in a violet gradient, ending in a 12–14px white knob with a subtle glow. Inside: a 150px milky-white disc (`{colors.surface-soft}`) with a soft inner highlight; the value "24" at `{typography.display-md}` with a small raised "°C" and a 9px "Temperature" caption.
3. **Metric pair**: two equal columns — "Current temp." / "24°C" and "Current humidity" / "64%" — labels in `{colors.ink-muted}` 11px, values in `{typography.value-sm}` / `{colors.ink}`; a tiny chevron/arrow precedes each value.
4. **3-up mode cards** (`Heating 24°C`, `Cooling 15°C`, `Airwave 26°C`): 84×82px glass tiles, 12px gap, 12px padding, 16px radius; label 11px muted on top, value 14px semibold below.
5. Bottom nav + mic; home indicator.

**Daily Balance (right)** — a data story from big number to chart to capacity:
1. Top bar: back · "Daily Balance" · hexagon settings.
2. Centered "Today ⌄" pill chip (28px tall, glass) 8px under the top bar.
3. Huge balance "43.058" left-aligned inside a 22px gutter at `{typography.display-xl}` 48px light; optional unit (kWh) would be 9px muted beside it.
4. **Electricity Usage** section: label 14px semibold; then a full-width chart ≈150px tall: 6–7 vertical 1px grid lines (`rgba(255,255,255,0.25)`), a smooth violet line (2px, `{colors.chart-line}`), gradient area fill fading to transparent, and a single 12px white peak dot with a purple glow ring; 9px time labels along the baseline.
5. **Capacity card**: white/soft elliptical card 236×72px, 20px radius: left a 48px peach/violet progress ring showing "76%", right a two-line block — "Capacity" label 11px muted over "7,876 kW" 20px semibold.
6. Bottom nav + mic; home indicator.

### Spacing System
- **Base unit**: 4px. All paddings/gaps are multiples of 4 in the 8-point rhythm.
- **Tokens**: `{spacing.xxs}` 4 · `{spacing.xs}` 8 · `{spacing.sm}` 12 · `{spacing.md}` 16 · `{spacing.lg}` 20 · `{spacing.xl}` 24 · `{spacing.xxl}` 32 · `{spacing.xxxl}` 40 · `{spacing.huge}` 48.
- **Screen padding**: 22px gutter both sides; content begins 24px below the top bar; cards stack with 12–16px gaps; blocks (greeting → room section → nav) with 20–24px gaps.
- **Grids**: 2 columns × 12px gap for the room tiles; 3 columns × 12px gap for temperature modes; 2 equal columns × 24px gap for current metrics; single column for the chart/capacity.
- **Bottom safe zone**: 56px nav + 20px screen bottom inset + 4px home indicator; reserve ~90px at the end of every scroll area.

### Whitespace Philosophy
The screens are deliberately under-filled: one hero number, one control, a handful of small tiles, then the nav. The airy feel comes from (1) small 10–14px supporting type against 44–48px digits, (2) large corner radii that turn every surface into a "soft object", and (3) the visible pastel field/aurora orbs behind the top 15% and between glass layers. Never fill the glass with extra content — emptiness is the luxury detail.

## Elevation & Depth

Depth is literal here: **layers + blur + glow**, not western-style drop shadows alone.

| Layer | Treatment | Use |
|---|---|---|
| -1 Field | Multi-stop gradient + 2–4 blurred blobs (blur 40–80px, 3D glass spheres) | Full-bleed backdrop; the only source of saturation |
| 0 Shell | `{colors.glass}` + `backdrop-filter: blur(24px) saturate(140%)` + `1px solid {colors.glass-border}` + shadow `0 30px 60px rgba(80,40,160,0.25)` | The phone-screen glass slab |
| 1 Glass tile | `{colors.glass-strong}` + `backdrop-filter: blur(16px)` + 1px border + `inset 0 1px 0 {colors.glass-highlight}` + shadow `0 8px 24px rgba(120,80,200,0.14)` | Inactive room tiles, icon buttons, mini cards, nav bar |
| 2 Active card | `{colors.surface}` 100% + `0 12px 28px rgba(120,80,200,0.18)` + thin white border | Selected room, capacity card, dial disc, active nav pill |
| 3 Raised control | Accent gradient + glow `0 10px 24px rgba(142,108,240,0.45), 0 0 0 8px rgba(199,125,255,0.18)` | Mic button, active progress knob/peak dot |
| Chart glow | 2px violet stroke + `drop-shadow(0 4px 12px rgba(168,85,247,0.35))` + white dot with ring | Electricity usage line and selected data point |

### Glass Recipe (canonical)
```css
.glass-panel {
  background: rgba(255, 255, 255, 0.22);
  -webkit-backdrop-filter: blur(24px) saturate(140%);
  backdrop-filter: blur(24px) saturate(140%);
  border: 1px solid rgba(255, 255, 255, 0.55);
  box-shadow:
    inset 0 1px 0 rgba(255, 255, 255, 0.85),
    0 24px 48px -20px rgba(120, 80, 200, 0.38);
  border-radius: 32px;
}
```
Use **at most three nested glass layers** per screen. Deeper nesting lowers fill alpha instead of stacking blur, otherwise the glass turns grey and performance drops. `backdrop-filter` needs a `@supports not` fallback: use `background: rgba(255,255,255,0.42)` plus the same border/highlight so the layout still reads (see Responsive Behavior).

### Neumorphic Details
- **Inset/emboss for inactive tiles**: a soft `inset 0 1px 0 {colors.glass-highlight}` top highlight and a faint bottom shadow make the tile read as pressed into the glass. Do not use dark outer drop shadows or grey bevels — keep the emboss white-on-pastel.
- **Glow for raised accents**: the mic button and chart dot carry a colored outer glow (`rgba(142,108,240,.45)`), not a black shadow. The thermostat knob has a light halo (`0 0 12px rgba(255,255,255,.9)`).
- **Dials/rings**: concentric tracks (`{colors.glass-faint}`) with an active violet gradient arc; the center disc is opaque and slightly raised, sitting above its track.
- **Blobs**: background spheres are 3D-lit (highlight top-left, saturated rim, dark lower-right) and blurred only when intended as ambient background; foreground orbs (none in the UI itself) would be crisp.

## Shapes

### Border Radius Scale

| Token | Value | Use |
|---|---|---|
| `{rounded.xs}` | 8px | Tiny badges, input inner chips |
| `{rounded.sm}` | 12px | 40px icon tiles, micro controls, small thumbnails |
| `{rounded.md}` | 16px | Icon buttons (32px), temperature mode cards |
| `{rounded.lg}` | 20px | Capacity card, pills tall, medium cards |
| `{rounded.xl}` | 24px | Room tiles, content cards |
| `{rounded.xxl}` | 28px | Large sheets, thumbnail frames |
| `{rounded.xxxl}` | 32px | Screen shell, hero panels |
| `{rounded.full}` | 999px | Mic button, avatars, chips, dials, bottom nav, progress rings |

**Geometry rules**
- Make radii **concentric**: inner control radius ≈ outer radius − padding (e.g., 32px shell − 8px padding visually ≈ 24px tile). Never put a sharper corner inside a rounder parent.
- **Controls are circular/pill**: mic button, avatar, chips, nav items, knobs, progress rings are always `{rounded.full}`. Cards and shells use 16–32px radii, never sharp 0–4px corners.
- **Stroke widths**: 1px white (`{colors.glass-border}`) on all glass; 1px `rgba(255,255,255,0.25)` chart grid; 2px violet chart line; 4px dial arc; 5–6px progress ring.
- Icon tile ratio: 40px tile with 12px radius (30% radius) reads as a soft square; the same tile at `full` becomes a circular button — use circles for controls, 30% squircle for tile containers.
- Home indicator: 96×3px white pill at 80% opacity near the bottom edge.

## Components

### Shell & Navigation

**`screen-shell`** — the frosted portrait screen panel. Background `{colors.glass}`, radius `{rounded.xxxl}` 32px, 280×600px, 22px inner gutter, 1px `{colors.glass-border}` + top highlight, soft violet shadow, backdrop blur 24px. Everything below sits inside it; the pastel field and blurred orbs stay visible around it and faintly through it.

**`top-bar`** — 40px row pinned to the top of the shell.
- Home variant: 32px glass menu button (four-dot grid) at left, 32px circular avatar at right.
- Sub-screen variant: 32px glass back button (chevron) left, centered `{typography.screen-title}` title (`Living Room`, `Daily Balance`), 32px glass settings button (hexagon outline) right.
- No background fill — it floats directly on the shell glass.

**`icon-button`** — 32×32px, `{rounded.md}` 16px, `{colors.glass-strong}` fill, 1px white border, 1px-line icon in `{colors.ink}` at 18–20px. **`icon-button-dark`** is the 40px, `{colors.surface-dark}` filled, white-icon version used for the selected room tile (and optionally the active settings button).

**`bottom-nav`** — centered floating capsule, 248×56px, `{colors.glass-strong}` with 1px white border and soft shadow; 5 equal slots: Home, Calendar/List, **Mic**, Connectivity/Plug, Profile. Icon-only, 20px line icons, `{colors.ink-muted}`; the active slot gets a 40px white circular pill (`{components.nav-item-active}`) with a soft shadow and `{colors.ink}` icon. Labels are optional 10px captions, usually omitted.
- **`mic-button`** — the signature control: 48px circle, centered, overlapping the top edge of the nav (translateY −10 to −14px), background `linear-gradient(135deg, {colors.primary-glow} 0%, {colors.primary} 100%)`, white 20px mic glyph, glow `0 10px 24px rgba(142,108,240,.45), 0 0 0 8px rgba(199,125,255,.18)`. On press, push down 1–2px and tighten the glow (inferred).
- A 96×3px translucent white home-indicator pill sits below the nav, 8px from the bottom.

**`pill-chip`** — 28px-tall frosted pill (e.g., "Today ⌄", "View All ⌄"), 16px horizontal padding, radius `{rounded.full}`, `{colors.glass}` fill + `{colors.glass-border}`, `{typography.chip}`, a 10px chevron on the trailing side with 4px gap. Use for filters, time ranges, "see all" actions.

### Home / Room Cards

**`room-card-glass`** — 118×128px, radius `{rounded.xl}` 24px, padding 14px, `{colors.glass}` + blur + 1px border + soft inner top highlight. Top-left 40px icon tile (`{components.tile-icon}`, `{colors.glass-strong}`, radius 12px, 20px line icon); bottom-left room name 13px/600 ink; "2 Devices" 10px `{colors.ink-subtle}` below. Slightly recessed.

**`room-card-active`** — same geometry; background flips to solid `{colors.surface}`, icon tile flips to `{colors.surface-dark}` with white icon, and the card gets a `0 12px 28px rgba(120,80,200,.18)` shadow. Only **one** active card per group. Transition the background/opacity over ~240ms; avoid animating blur.

**Icon language** — 1.5px rounded line icons, 18–20px inside 32px buttons, 20px inside 40px tiles: four-dot grid, bed, sofa/armchair, fork/knife (dining), fridge/kitchen, home, calendar, mic, plug, user, back chevron, hexagon settings, caret-down. No filled icons except the mic glyph and tiny chart dots.

### Thermostat

**`dial-track`** — 210px circular ring. Outer 1px faint tick marks (60 ticks, 4px long), then a 4px track circle at radius ≈95px in `{colors.glass-faint}`. The active arc is a 270° sweep from 9 o'clock over the top to about 2 o'clock, stroked with `linear-gradient(90deg, {colors.primary-deep}, {colors.primary-bright})`, rounded caps. The knob is a 12–14px white circle with a 2px violet ring and white glow at the arc's end.

**`dial-center`** — 150px milky disc centered inside the track, `{colors.surface-soft}` with a soft radial highlight top-left and delicate inner shadow; value "24" 34px weight 300 `{colors.ink-strong}` with a small 14px "°C" raised baseline-aligned, and "Temperature" 9px `{colors.ink-subtle}` letter-spaced 0.06em below. The disc is the brightest object on the screen.

**Metric pair** — two equal columns below the dial: 11px label (`Current temp.`, `Current humidity`) in `{colors.ink-muted}`, then a row with a 10px caret and 14px/600 value in `{colors.ink}`. Columns align to the dial's outer edges, 24px apart.

**`temp-card`** — 84×82px, radius `{rounded.md}` 16px, `{colors.glass-strong}` + blur 16px + 1px border + top highlight, padding 12px. Label ("Heating", "Cooling", "Airwave") 11px/500 `{colors.ink-muted}` top-left; value ("24°C") 14px/600 `{colors.ink}` below. Three across, 12px gap. The selected mode may flip to solid white with a violet glow border (inferred).

### Data / Chart

**Chart block** — 100% width of the content area, ~150px tall, no opaque background (sits directly on shell glass).
- Vertical grid lines: 6–7 hairlines, 1px `rgba(255,255,255,0.25)`, evenly spaced; optional horizontal baseline.
- Line: smooth Cubic / Catmull-Rom-style path, 2px, `{colors.chart-line}`, round caps, with 2 gentle peaks and 1 valley; fill beneath with vertical gradient `{colors.primary-bright}` at 35% → 0% (blend mode normal).
- Selected point: 12px white dot (`{components.chart-dot}`) with 3px violet border-like halo and `0 0 16px rgba(168,85,247,.6)` glow; optionally a thin vertical guide line through it.
- Axis labels: 9px `{colors.ink-subtle}`, 6 evenly spaced times (`10:00` … `18:00`); no y-axis labels — the big number carries the value.
- Header row above: "Electricity Usage" 14px/600 `{colors.ink}` left; optional "View All" chip right.

**`capacity-card`** — horizontal white pill-card 236×72px, radius `{rounded.lg}` 20px, padding 14px 18px, `{colors.surface}` (or `{colors.surface-soft}`), soft shadow. Left: 48px `progress-ring` — a 5px track in `{colors.primary-soft}` with a ~76% violet→orchid arc and "76%" 11px/600 centered. Right: "Capacity" 11px `{colors.ink-muted}` above "7,876 kW" 20px/600 `{colors.ink}`. Use for any single KPI summary.

**Chart / value pairing** — every data screen keeps the same order: giant light total → labelled visualization → one white summary card → nav. Never place a legend, toolbar or multiple filters on this stack.

### Style Variants (from the thumbnail row)
The bottom row shows the same glass/neumorphic system in three skins. Treat these as theme tokens, not new components:
1. **Aqua / Mint (light)** — canvas `{colors.sky}` → white; primary `{colors.accent-teal}`, secondary `{colors.accent-mint}`, link/active `{colors.accent-azure}`; white cards; onboarding text left-aligned; more solid white surfaces than the hero set.
2. **Violet Music (light)** — hero field reused; accent `{colors.primary-bright}` / `{colors.primary-glow}`; circular album art with glow, translucent media cards, pill "play" buttons, rose alert chip (`{colors.accent-rose}`).
3. **Dark Startup (night)** — canvas `{colors.night}` with saturated orange 3D spheres (`{colors.accent-amber}` glow) and dark glass cards; text white; violet is replaced by orange as the accent. Keep the same radii, strokes (white at 12–18%) and mic-style glow button.

## Do's and Don'ts

### Do
- Start with a **pastel multi-stop field** (pink → lilac → periwinkle → violet) plus 2–4 blurred glass orbs; put the UI above it.
- Use the **two-surface state rule**: inactive/structural elements = frosted glass with 1px white border; selected/elevated = opaque milky white with violet shadow.
- Keep **one accent family per screen** (violet `{colors.primary}` family on the hero set); let variant skins swap the whole family (aqua/mint, orange) instead of mixing accents.
- Set every hero number in **weight 300** at 34–48px with tight negative tracking; set labels at 10–14px.
- Use **radii 16–32px** on surfaces and `{rounded.full}` on all controls, knobs, dials, avatars and chips; keep nested radii concentric.
- Add **inset top highlight + white border + soft violet shadow** to every glass tile; add a colored glow to the one raised accent control per screen.
- Ship a **bottom glass nav with a raised circular mic button** and a 3px home indicator; keep 56px nav + 20px inset clear of content.

### Don't
- Don't add a second bright accent (orange/teal/yellow) to a violet hero screen — the pastel field is the only colour variety.
- Don't use pure white at 100% for large glass panels; glass stays 12–38% white with blur, otherwise it reads as a flat card.
- Don't put black or gray drop shadows under glass; use tinted `{colors.shadow-tint}` shadows and white glows.
- Don't mix sharp 0–4px corners, hard 2px dark borders or heavy black icons into this soft system.
- Don't bold the big numerals or set them in the 600 weight — it turns luxury-dashboard into admin-panel.
- Don't stack more than 3 glass layers with backdrop blur, and avoid animating blur/filter for interaction feedback (animate background-color/opacity/transform only).
- Don't copy the marketing banner's black/yellow/orange "Ai" styling into product screens; it is promotional framing.
- Don't set tiny 9–10px captions in near-invisible gradients; keep them on solid-enough glass and dark enough ink for legibility.

## Responsive Behavior

### Evidence & Extrapolation
Only one fixed 1000px showcase image exists; it shows **portrait mobile screens only** (approx. 9:19.5). There are no web/tablet/landscape layouts, no breakpoints and no dark-mode toggle for the hero set in the source. The guidance below is the natural extrapolation of the system, labelled accordingly.

### Scaling Rules
- **Design in points; scale uniformly.** Use a 375–430pt logical width as the real target (the 280px showcase is a scaled render). Define sizes with `clamp()` on the web or use Auto Layout constraints on mobile: display numerals `clamp(34px, 9vw, 48px)`, titles 16–18px, body 13–14px.
- **Container max-width for tablets/desktop**: center the phone experience in a 420–480px column with the aurora field full-bleed behind it; don't stretch glass panels wider than ~480px or the 32px radii lose their softness. If a tablet layout is ever needed, add a second column only for card grids (2×2 room grid → 4-up), never for the chart/thermostat hero.
- **Grid behavior**: the 2×2 room grid stays 2 columns down to 320px width (tiles shrink, min 104px wide); the 3-up temperature cards drop to 3 columns ≥ 320px or become a horizontal scroll row under 320px. Charts stretch 100% with a min-height 130px.
- **Safe areas**: use `env(safe-area-inset-bottom)` on the fixed bottom nav; give the nav 20px rest margin plus the inset; on notched devices keep the top bar below the status-bar inset.
- **Orientation**: portrait is the canonical mode. Landscape (inferred) may center the shell at 70vh with the field full-bleed; avoid redesigning the dial.

### Touch Targets
- In the showcase, icon buttons render at 32px and nav items at 40px; in production wrap them in **44×44px hit areas** (`padding` or absolute hit slop) without enlarging the visible glass tile.
- The mic button is 48px visible with a 56px hit circle. Keep the nav capsule's five slots at least 44px wide.
- The dial knob (12–14px visual) gets a 44px invisible drag area; the whole 210px dial should be draggable/tappable.
- Chips like "Today ⌄" are 28px tall in the image; raise the touch height to ≥44px with transparent padding.

### Glass Fallbacks & Accessibility
- **No `backdrop-filter`**: fall back to `background: rgba(255,255,255,0.42)` with the same 1px border/highlight and tinted shadow; never leave a 12% white panel on a bright field without blur.
- **`prefers-reduced-transparency`**: replace glass fills with a solid pastel tint (`#f3e6ff` on light, `#2a2440` on dark) and drop blur; keep borders/radii.
- **`prefers-reduced-motion`**: disable orb drift, mic pulse/glow breathing and any ambient animation; keep only instant state changes.
- **Contrast**: small 10–11px captions in `{colors.ink-subtle}` sit near the edge of AA on bright pink; in production darken secondary text to at least `{colors.ink-muted}` or place it on glass-strong/white surfaces. Never put `{colors.ink-faint}` on the bright field.
- **Performance**: render the background blobs and grain as a static image or a single pre-blurred layer; limit `backdrop-filter` to ≤3 nested layers per screen; avoid `filter: blur()` on animating elements.

## Iteration Guide

1. **Paint the field first.** Fill the canvas with the 5-layer aurora gradient from Colors; add 2–4 blurred orbs (pink `{colors.pink-glow}`, violet `{colors.primary-bright}`, sky `{colors.sky}`, glue with white radial bloom). Only then place glass.
2. **Lock the dual-surface rule.** Glass (`{colors.glass}`–`{colors.glass-strong}`) = structure/inactive; solid `{colors.surface}` = active/elevated; `{colors.surface-dark}` = the one dark tile. New components must pick one of these three states.
3. **Use tokens, not hexes.** Write UI as `{colors.primary}`, `{components.mic-button}`, `{rounded.xl}`, `{typography.display-lg}`; variants (aqua, night, orange) swap the accent tokens only.
4. **One hero number per screen.** If a screen needs a second big number, move it to a white card at `{typography.value-lg}` (20px) and keep the display tier unique.
5. **Check concentric radii and shadows.** 32 shell → 24 tile → 16 icon-button → full pill. Shadow tint always `{colors.shadow-tint}` at 12–24% alpha; glow only on the single accent control.
6. **Keep the bottom nav sacred.** It is the same on every screen: glass capsule, 5 slots, centered raised `{components.mic-button}`, 4px home indicator. Don't replace it with a plain tab bar.
7. **Validate contrast and glass fallbacks before polishing.** Darken `{colors.ink-subtle}` captions on bright fields, provide solid-tint fallbacks for backdrop-filter, and check the screen at 320px width.
8. **Test with a style swap.** Recolor the kit into the aqua/mint or night/orange variant by changing only `primary*`, `surface*`, `night` and the field gradient tokens; if layouts need rework, the token split is wrong.

## Known Gaps

- **One static marketing image, not source files.** Measurements (280×600 screens, 22px gutters, 32px radii, blur 20–28px, shadows) are estimates from a 1000×1000 composite; exact values, layer structure and sizes are not available.
- **Color values are approximated.** Hex codes were sampled/quantised from rendered pixels; the translucent glass values are measured after compositing over gradients, so true fill alpha/blur may differ. Original design tokens were not provided.
- **Fonts unidentified.** The typeface resembles Poppins / SF Pro / Plus Jakarta Sans; no font files or names are confirmed. All weight/size assignments are visual estimates.
- **Only 3 of the advertised 36 screens are visible.** The remaining screens, components (lists, forms, media player, onboarding) and any interactions beyond the visible resting state are unknown.
- **No interaction states.** Hover, pressed, focus, disabled, loading, error and empty states are not shown; any motion, press feedback or transition timings in this document are labelled as inferred.
- **Bottom variant thumbnails are low-resolution.** The aqua, violet-music and dark-startup skins are described at a high level only; exact palettes and layouts inside them cannot be read reliably.
- **Dark mode for the hero kit is not shown.** Only the third thumbnail hints at a dark orange-violet theme; no dark tokens are evidenced for the Smart Home / Living Room / Daily Balance screens.
- **Responsive behaviour is extrapolated.** No tablet, desktop, landscape or foldable layouts exist in the source; the scaling rules above are guidance, not observation.
- **Accessibility data absent.** Actual contrast ratios, focus order, labels and motion preferences were not documented; guidance here is derived from the visible design.
- **Icons are generic.** The 1.5px line icon set resembles common Lucide/Feather iconography but the exact library is not confirmed.
- **Marketing banner is not UI.** The black bar, yellow circular logo and orange "Ai" badge at the bottom of the image are promotional framing for the asset pack; do not tokenise them as part of the product design system.