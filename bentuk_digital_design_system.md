---
name: "Bentuk Digital"
description: "Visual-first web and mobile app studio design system built on mint-mist tonal surfaces, forest-green structure, tangerine kinetic accents, and geometric Unbounded typography."
---

## Overview

Bentuk Digital is a web and mobile application engineering studio focused on expressive visual graphics and tactile digital craft. The design system balances an approachable, sunlit studio atmosphere with sharp technical precision—combining spacious mint-tinted surfaces, kinetic geometric graphics, and modular bento framing. The interface speaks directly to founders, business owners, and creators who want digital products that feel alive, responsive, and unmistakably distinct.

The aesthetic blends **Modular Neo-Modernism** with **Interactive Graphic Craft**: clean tonal layering, crisp 1px structural outlines, bold wide-stance display headings (`Unbounded`), legible humanist body copy (`Manrope`), and monospaced technical tags (`Fira Code`).

## Colors

The palette pairs a calm, mint-tinted light canvas (`#F6FBF2`) with deep forest green (`#00652C` / `#15803D`) for primary actions and vibrant tangerine (`#A73A00` / `#FD651E`) for kinetic highlights, active states, and graphic accents.

- **Primary:** Forest green anchors primary CTAs, active tabs, and brand marks with strong contrast against light surfaces.
- **Secondary / Accent:** Warm tangerine energizes interactive graphic controls, metric callouts, and hover highlights.
- **Surface Hierarchy:** Tonal steps from `#FFFFFF` (`surface-container-lowest`) through `#F0F5EC` and `#EAEFE6` separate bento modules without heavy drop shadows.

```yaml
colors:
  accent: "#EA580C"
  brand-green: "#15803D"
  mint-mist: "#F2F7F5"
  light:
    primary: "#00652C"
    on-primary: "#FFFFFF"
    primary-container: "#15803D"
    on-primary-container: "#D3FFD5"
    secondary: "#A73A00"
    on-secondary: "#FFFFFF"
    secondary-container: "#FD651E"
    on-secondary-container: "#571A00"
    tertiary: "#97344A"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#B64C62"
    on-tertiary-container: "#FFF1F1"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F6FBF2"
    on-background: "#181D17"
    surface: "#F6FBF2"
    surface-dim: "#D6DCD3"
    surface-bright: "#F6FBF2"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F0F5EC"
    surface-container: "#EAEFE6"
    surface-container-high: "#E4EAE1"
    surface-container-highest: "#DFE4DB"
    on-surface: "#181D17"
    surface-variant: "#DAE6D7"
    on-surface-variant: "#3F493F"
    outline: "#6F7A6E"
    outline-variant: "#BECABC"
    inverse-surface: "#2C322C"
    inverse-on-surface: "#EDF2E9"
    inverse-primary: "#79DB8D"
  dark:
    primary: "#79DB8D"
    on-primary: "#003916"
    primary-container: "#15803D"
    on-primary-container: "#D3FFD5"
    secondary: "#FFB599"
    on-secondary: "#5A1C00"
    secondary-container: "#F66018"
    on-secondary-container: "#320C00"
    tertiary: "#FFB2BD"
    on-tertiary: "#630A25"
    tertiary-container: "#B64C62"
    on-tertiary-container: "#FFF1F1"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#0F1510"
    on-background: "#DFE4DB"
    surface: "#0F1510"
    surface-dim: "#0F1510"
    surface-bright: "#353B34"
    surface-container-lowest: "#0A0F0A"
    surface-container-low: "#181D17"
    surface-container: "#1B211B"
    surface-container-high: "#262B26"
    surface-container-highest: "#313630"
    on-surface: "#DFE4DB"
    surface-variant: "#3F493F"
    on-surface-variant: "#BECABC"
    outline: "#889487"
    outline-variant: "#3F493F"
    inverse-surface: "#DFE4DB"
    inverse-on-surface: "#2C322C"
    inverse-primary: "#006D30"
```

## Typography

A three-font system built for expressive geometric headlines and effortless reading:
- **Unbounded** delivers wide-stance, architectural presence for hero displays and section titles.
- **Manrope** handles all body paragraphs, card descriptions, and form inputs with clean open counters.
- **Fira Code** marks technical specifications, stack tags, metrics, and interactive graphic coordinates.

```yaml
typography:
  display-lg:
    fontFamily: "Unbounded"
    fontSize: 56px
    fontWeight: 700
    lineHeight: 64px
    letterSpacing: -1.5px
  display-lg-mobile:
    fontFamily: "Unbounded"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Unbounded"
    fontSize: 36px
    fontWeight: 600
    lineHeight: 44px
    letterSpacing: -0.75px
  headline-lg-mobile:
    fontFamily: "Unbounded"
    fontSize: 26px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.5px
  headline-md:
    fontFamily: "Unbounded"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 32px
    letterSpacing: -0.25px
  title-lg:
    fontFamily: "Manrope"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Manrope"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Manrope"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Manrope"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Manrope"
    fontSize: 14px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Fira Code"
    fontSize: 12px
    fontWeight: 500
    lineHeight: 16px
    letterSpacing: 0.4px
```

## Layout & Spacing

Desktop layouts use a centered **1280px max-width** 12-column grid with `24px` gutters and generous `48px–64px` vertical section rhythm. Mobile viewports collapse cleanly into a single-column stack with `16px` gutters and `24px` page margins. A strict `4px` / `8px` base scale governs all internal padding and grid gaps.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 64px
  page-margin: 24px
```

## Elevation & Depth

Depth is communicated primarily through **tonal surface stepping** and **crisp 1px outline-variant borders** rather than heavy drop shadows. Interactive bento cards sit on `surface-container-lowest` (`#FFFFFF`) over `surface` (`#F6FBF2`) with subtle hover elevation and kinetic 3D perspective tilt. Floating device previews and sticky navigation bars use a light, diffused green-tinted ambient shadow (`0 12px 32px -8px rgba(24, 29, 23, 0.08)`).

## Shapes

Modular `16px` bento frames establish a structured yet approachable rhythm, paired with `8px` inner chips and inputs, and `9999px` pill buttons for primary actions.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Motion is tactile, responsive, and tied to user interaction—never decorative looping clutter. Hero particle/mesh graphics respond smoothly to cursor coordinates, device showcase frames morph cleanly between Web and Mobile aspect ratios, and hover states land within `180ms–260ms`. All animations respect `prefers-reduced-motion` and animate only `transform`, `opacity`, and color.

```yaml
motion:
  state-change:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 280ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  graphic-morph:
    duration: 400ms
    delay: 0ms
    timingFunction: cubic-bezier(0.16, 1, 0.3, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Percaya diri, lugas, dan visual-first—menggunakan Bahasa Indonesia yang modern, profesional, namun tetap ramah bagi semua kalangan (pemilik bisnis, kreator, maupun startup). Hindari istilah klise yang kosong; tunjukkan hasil nyata.
- **Capitalisation:** Sentence case untuk judul bagian, tombol, dan label agar terasa modern dan mudah dipindai.
- **Button and action labels:** Selalu gunakan kata kerja berorientasi hasil seperti `"Konsultasi Proyek"`, `"Lihat Demo Interaktif"`, atau `"Kirim Brief Proyek"`.
- **Numbers & specs:** Gunakan `tabular-nums` pada metrik proyek, estimasi waktu rilis, dan angka performa.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
