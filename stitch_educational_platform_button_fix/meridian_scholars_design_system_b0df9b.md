---
name: "Meridian Scholars"
description: "Crisp architectural design system for a Class 9–12 educational platform combining student learning, live screen-share lectures, AI-evaluated objective tests, and PIN-protected owner operations."
---

## Overview

Meridian Scholars is an academic platform built for independent coaching institutes and high schoolers across Classes 9, 10, 11, and 12. The interface balances focused study environments—live screen-share lectures and timed objective tests—with operational clarity for the institute owner's PIN-gated control hub, visitor analytics, 24/7 social media promotion, and fee management.

The visual direction is **Crisp Architectural**: flat tonal layering on a cool-tinted `#F8FAF4` ground, anchored by deep forest green (`#004526` / `#1B5E3A`) for primary academic actions and burnt orange (`#AC3400`) reserved for live states, urgent deadlines, and promotional highlights.

## Colors

The palette pairs a grounded forest green primary with a warm burnt-orange secondary accent on clean, low-glare neutral surfaces. Status colors (`success`, `warning`) are reserved strictly for test evaluations, payment confirmations, and system health.

- **Primary (`#004526`):** Academic authority, primary calls to action, active navigation states, and verified student badges.
- **Secondary (`#AC3400`):** Live lecture indicators, promotional automation highlights, and fee/payment callouts.
- **Surface Hierarchy:** Uses subtle tonal shifts (`surface` → `surface-container-low` → `surface-container`) rather than heavy shadows to separate panels.

```yaml
colors:
  success: "#166534"
  on-success: "#FFFFFF"
  success-container: "#DCFCE7"
  on-success-container: "#14532D"
  warning: "#B45309"
  on-warning: "#FFFFFF"
  warning-container: "#FEF3C7"
  on-warning-container: "#78350F"
  light:
    primary: "#004526"
    on-primary: "#FFFFFF"
    primary-container: "#1B5E3A"
    on-primary-container: "#92D5A8"
    secondary: "#AC3400"
    on-secondary: "#FFFFFF"
    secondary-container: "#FFDBD0"
    on-secondary-container: "#5D1800"
    tertiary: "#662731"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#FFD9DC"
    on-tertiary-container: "#571C26"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F8FAF4"
    on-background: "#191C19"
    surface: "#F8FAF4"
    surface-dim: "#D8DBD5"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F2F4EF"
    surface-container: "#ECEFE9"
    surface-container-high: "#E6E9E3"
    surface-container-highest: "#E1E3DE"
    on-surface: "#191C19"
    surface-variant: "#DCE5DB"
    on-surface-variant: "#404942"
    outline: "#707971"
    outline-variant: "#C0C9BF"
    inverse-surface: "#2E312E"
    inverse-on-surface: "#EFF2EC"
    inverse-primary: "#92D5A8"
  dark:
    primary: "#92D5A8"
    on-primary: "#00391E"
    primary-container: "#1B5E3A"
    on-primary-container: "#92D5A8"
    secondary: "#FFB59D"
    on-secondary: "#5D1800"
    secondary-container: "#832600"
    on-secondary-container: "#FFDBD0"
    tertiary: "#FFB2BA"
    on-tertiary: "#571C26"
    tertiary-container: "#73323C"
    on-tertiary-container: "#FFD9DC"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#111411"
    on-background: "#E1E3DE"
    surface: "#111411"
    surface-dim: "#111411"
    surface-bright: "#363A36"
    surface-container-lowest: "#0B0F0C"
    surface-container-low: "#191C19"
    surface-container: "#1D201D"
    surface-container-high: "#272B27"
    surface-container-highest: "#323632"
    on-surface: "#E1E3DE"
    surface-variant: "#404942"
    on-surface-variant: "#C0C9BF"
    outline: "#8A938A"
    outline-variant: "#404942"
    inverse-surface: "#E1E3DE"
    inverse-on-surface: "#2E312E"
    inverse-primary: "#296A45"
```

## Typography

**Space Grotesk** gives headings and section titles geometric precision, **Instrument Sans** keeps body copy, test questions, and form labels effortless to scan, and **Space Mono** renders timers, PIN codes, visitor counters, and fee figures with strict tabular alignment.

```yaml
typography:
  display-lg:
    fontFamily: "Space Grotesk"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 48px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Space Grotesk"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 40px
    letterSpacing: -0.5px
  headline-md:
    fontFamily: "Space Grotesk"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.25px
  headline-sm:
    fontFamily: "Space Grotesk"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Space Grotesk"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-lg:
    fontFamily: "Space Mono"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 26px
    letterSpacing: 0px
  mono-md:
    fontFamily: "Space Mono"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Space Mono"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

The platform uses a **Fixed-Max-Width Grid** (`max-w-7xl`, 1280px) on desktop with generous editorial breathing room, collapsing cleanly to single-column stacked cards on mobile. An 8px base rhythm (with a 4px micro-step) governs all padding, gaps, and section dividers.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 48px
  page-margin: 32px
```

## Elevation & Depth

Hierarchy relies on **tonal surface layering and crisp 1px architectural borders** (`border-light-outline-variant`) rather than heavy drop shadows. Elevated overlays (such as the Owner PIN Unlock gate and Payment Gateway checkout modal) use `surface-container-lowest` (`#FFFFFF`) over a subtle `scrim` backdrop with a tight 1px border.

## Shapes

Crisp, technical geometry with restrained rounding: `8px` on content cards and panels, `6px` on buttons and form inputs, and `9999px` pills reserved exclusively for status badges, class section chips (`Class 9`–`Class 12`), and navigation tabs.

```yaml
rounded:
  xs: 4px
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp and functional. Button presses, tab switches, and question selections respond in `100ms` (`ease-out`). Drawers and modal sheets enter in `200ms` with a decelerating curve and exit in `140ms`. Nothing pulses or animates decoratively; live indicators use a static burnt-orange dot paired with a `LIVE` label.

```yaml
motion:
  state-change:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 140ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone:** Direct, encouraging, and structured—never hype-driven or vague.
- **Capitalisation:** Sentence case for headings, form labels, and table headers; title case only for proper nouns (Class 9, Physics, Meridian Scholars).
- **Action Labels:** Use specific verb-object phrases (`Unlock Owner Hub`, `Submit Test & Generate AI Result`, `Pay ₹2,400 & Enroll`, `Publish Test Paper`, `Start Screen Share`).
- **Numbers & Data:** All counters, test timers, visitor stats, and fee amounts use `tabular-nums` in `Space Mono` or `Instrument Sans` so columns align cleanly.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
