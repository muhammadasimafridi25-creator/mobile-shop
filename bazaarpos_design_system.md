---
name: "BazaarPOS"
description: "Warm terracotta & editorial ledger design system for a mobile shop's sales, purchase, IMEI, and monthly closing workspace."
---

## Overview

**BazaarPOS** is built for multi-counter mobile shop managers who reconcile daily phone sales, supplier purchases, IMEI inventory, and customer *udhaar* (credit) at month-end. The aesthetic pairs an **Editorial Ledger** typographic hierarchy with a **Tactile Counter** surface language: warm ivory paper surfaces, crisp medium-weight borders, and terracotta/teal ink accents that make financial totals, IMEI serials, and pending balances effortless to audit without visual fatigue.

## Colors

The palette is anchored in a warm terracotta primary (`#781F00` / `#9A3412`) paired with a deep teal secondary (`#006A63`) for cash-settled and reconciled states, set over warm ivory surfaces (`#FFF8F6`). Semantic status tokens (`success`, `warning`, `error`) are reserved strictly for payment, stock, and closing statuses.

- **Primary:** Terracotta ink used for primary actions (such as *Close & Lock Month*), active navigation indicators, and key totals.
- **Secondary:** Deep teal used for settled cash badges, verified IMEI counts, and positive cash-flow indicators.
- **Status Tokens:** `success` (paid/settled), `warning` (partial/pending *udhaar*), and `error` (overdue/unreconciled).

```yaml
colors:
  success: "#15803D"
  on-success: "#FFFFFF"
  success-container: "#DCFCE7"
  on-success-container: "#14532D"
  warning: "#B45309"
  on-warning: "#FFFFFF"
  warning-container: "#FEF3C7"
  on-warning-container: "#78350F"
  light:
    primary: "#781F00"
    on-primary: "#FFFFFF"
    primary-container: "#9A3412"
    on-primary-container: "#FFBDA9"
    secondary: "#006A63"
    on-secondary: "#FFFFFF"
    secondary-container: "#99EFE5"
    on-secondary-container: "#006F67"
    tertiary: "#004172"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#005999"
    on-tertiary-container: "#ABCFFF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FFF8F6"
    on-background: "#241916"
    surface: "#FFF8F6"
    surface-dim: "#EBD5D0"
    surface-bright: "#FFF8F6"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#FFF1ED"
    surface-container: "#FFE9E4"
    surface-container-high: "#F9E4DE"
    surface-container-highest: "#F4DED8"
    on-surface: "#241916"
    surface-variant: "#FCDCD3"
    on-surface-variant: "#57423C"
    outline: "#8B716A"
    outline-variant: "#DEC0B7"
    inverse-surface: "#3A2D2A"
    inverse-on-surface: "#FFEDE8"
    inverse-primary: "#FFB59F"
  dark:
    primary: "#FFB59F"
    on-primary: "#5F1600"
    primary-container: "#9A3412"
    on-primary-container: "#FFBDA9"
    secondary: "#80D5CB"
    on-secondary: "#003733"
    secondary-container: "#007068"
    on-secondary-container: "#9AF0E5"
    tertiary: "#A0CAFF"
    on-tertiary: "#003259"
    tertiary-container: "#005999"
    on-tertiary-container: "#ABCFFF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#1B110E"
    on-background: "#F4DED8"
    surface: "#1B110E"
    surface-dim: "#1B110E"
    surface-bright: "#443632"
    surface-container-lowest: "#160C09"
    surface-container-low: "#241916"
    surface-container: "#281D1A"
    surface-container-high: "#342724"
    surface-container-highest: "#3F322E"
    on-surface: "#F4DED8"
    surface-variant: "#57423C"
    on-surface-variant: "#DEC0B7"
    outline: "#A68B83"
    outline-variant: "#57423C"
    inverse-surface: "#F4DED8"
    inverse-on-surface: "#3A2D2A"
    inverse-primary: "#A53C19"
```

## Typography

An **Editorial Ledger** pairing: **Fraunces** lends authority to page titles and monthly closing net figures; **Inter** keeps dense table headers, salesman names, and controls crisp; **IBM Plex Mono** ensures 15-digit IMEI serials and tabular currency columns align cleanly.

```yaml
typography:
  display-lg:
    fontFamily: "Fraunces"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 46px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Fraunces"
    fontSize: 30px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Fraunces"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Fraunces"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.25px
  mono-md:
    fontFamily: "IBM Plex Mono"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 20px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "IBM Plex Mono"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Desktop-first **Fixed-Max-Width Grid** (`max-w-7xl`, 1280px) with a split 2-column closing layout: a 2/3 primary ledger on the left and a 1/3 sticky Monthly Closing Summary & Udhaar audit panel on the right. On mobile/tablet, the summary stacks above the ledger. Airy executive density keeps generous whitespace around financial totals.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 40px
  page-margin: 32px
```

## Elevation & Depth

Tactile Counter surfaces rely on **flat tonal layers** (`surface` → `surface-container-lowest` `#FFFFFF` cards) paired with crisp **1.5px borders** (`outline-variant`) rather than heavy drop shadows. The top navigation bar sits flat with a bottom border, and only the sticky Monthly Closing Summary card uses a subtle warm tonal contrast (`surface-container-low`) to anchor the right rail.

## Shapes

Structured, tactile corners: `10px` on cards and summary panels, `8px` on buttons and form inputs, `4px` on table badges, and `9999px` on filter chips and status pills.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 10px
  lg: 14px
  full: 9999px
```

## Motion & Micro-interaction

Crisp, ledger-like transitions: filter chips and row hover states respond in `120ms`; drawers or confirmation dialogs enter in `220ms` with a decelerating curve. Nothing bounces or loops.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone:** Direct, factual, manager-ready. No marketing fluff.
- **Capitalisation:** Title Case for navigation items and major headings; Sentence case for table descriptions, helper text, and action buttons.
- **Terminology:** Use *Sale*, *Purchase*, *IMEI*, *Udhaar* (or *Credit Due*), *Cash Collected*, *Supplier Payable*, and *Monthly Closing* consistently.
- **Action Labels:** Specific verb-object labels such as *Close & Lock Month*, *Collect Udhaar*, *Record Sale / Purchase*, and *View Receipt*.
- **Numbers & Dates:** Tabular monospace USD currency (`$1,240.00`), 15-digit IMEI strings (`358910248192041`), and `Nov 24, 2026` date format.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Table** → `@components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
