---
name: "Gilang Creative Portfolio"
description: "Lively, bouncy, sticker-inspired personal portfolio design system with fresh leaf green, deep teal, warm off-white, and elemental accents."
---

## Overview

Gilang's portfolio embodies an expressive, bouncy, modern creative spirit inspired by playful Indonesian student-organization sites. It rejects rigid, boxy corporate grids in favor of organic curved SVG wave dividers, die-cut vinyl sticker illustrations, slightly tilted accent badges, soft layered ambient shadows, and generous breathing room.

The aesthetic blends **Tactile / Sticker-Pop** warmth with **Clean Modern Geometric** typography. Primary interactions feel squishy and responsive, while scroll-linked reveals guide the visitor through Gilang's story, skills, selected works, and contact card.

## Colors

The palette pairs a fresh leaf-green hero stage and deep-teal featured works band with clean warm off-white reading surfaces. Four elemental accents—warm orange, earthy brown, bright teal, and sky blue—give each core skill pillar its own distinct identity.

- **Primary (Deep Teal):** Anchors primary CTAs, two-tone heading highlights, the Selected Works section band, and the bottom footer strip.
- **Leaf Green (Hero Stage):** Energizes the hero banner with a vibrant lime-to-leaf radial glow.
- **Warm Off-White (Surface):** Keeps About, Skills, and Contact airy and comfortable to read.
- **Elemental Accents:** Warm orange, earthy brown, bright teal, and sky blue color-code the four skill pillars and hover glows.

```yaml
colors:
  leaf-green: "#62C04E"
  leaf-green-glow: "#8CE874"
  on-leaf-green: "#052908"
  deep-teal: "#0F5257"
  on-deep-teal: "#FFFFFF"
  skill-orange: "#C2410C"
  skill-orange-soft: "#FFEDE6"
  skill-brown: "#784F30"
  skill-brown-soft: "#F5ECE5"
  skill-teal: "#0B7E74"
  skill-teal-soft: "#E2FBF8"
  skill-blue: "#0369A1"
  skill-blue-soft: "#E5F5FE"
  sparkle-gold: "#FACC15"
  light:
    primary: "#003A3E"
    on-primary: "#FFFFFF"
    primary-container: "#0F5257"
    on-primary-container: "#E0F7F9"
    secondary: "#0B6E00"
    on-secondary: "#FFFFFF"
    secondary-container: "#96F77D"
    on-secondary-container: "#063D00"
    tertiary: "#9D4300"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#FFDBCA"
    on-tertiary-container: "#552100"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    background: "#FBF9F4"
    on-background: "#1B1C19"
    surface: "#FBF9F4"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F5F3EE"
    surface-container: "#F0EEE9"
    surface-container-high: "#EAE8E3"
    on-surface: "#1B1C19"
    on-surface-variant: "#474744"
    outline: "#707979"
    outline-variant: "#D5DDDD"
```

## Typography

A bold, friendly geometric sans-serif pairing: **Plus Jakarta Sans** drives expressive display headlines and two-tone section titles, while **Poppins** provides crisp, rounded legibility for body copy, bios, and UI labels. **Spline Sans Mono** handles category tags and status pills.

```yaml
typography:
  display-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 64px
    fontWeight: 800
    lineHeight: 70px
    letterSpacing: -1.5px
  display-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 32px
    fontWeight: 800
    lineHeight: 38px
    letterSpacing: -0.75px
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 44px
    fontWeight: 800
    lineHeight: 52px
    letterSpacing: -1px
  headline-lg-mobile:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 28px
    fontWeight: 800
    lineHeight: 34px
    letterSpacing: -0.5px
  headline-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 36px
    letterSpacing: -0.4px
  title-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: -0.2px
  title-md:
    fontFamily: "Poppins"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Poppins"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 30px
    letterSpacing: 0px
  body-md:
    fontFamily: "Poppins"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 15px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0.1px
  label-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.5px
```

## Layout & Spacing

A single-page vertical storytelling flow with generous breathing room. Desktop content sits inside a centered 1200px max-width container with 32px horizontal padding, breaking out for full-bleed wavy green hero and deep-teal projects bands. Mobile collapses multi-column grids to single columns with 20px horizontal padding.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 80px
  page-margin: 32px
```

## Elevation & Depth

Cards and floating elements use **soft layered ambient shadows** tinted with warm charcoal or deep teal, paired with crisp 2px borders on hover rather than heavy dark drop shadows. The sticky navbar uses translucent glassmorphism (`backdrop-blur-md`) with a soft pill shadow. Mascot illustrations carry a thick cream-white die-cut sticker outline and subtle drop shadow.

## Shapes

Generous, friendly pill and super-rounded corners throughout. Interactive buttons and status tags use `full` pill radii; feature cards, project cards, and the contact card use `xl` (24px) to `2xl` (32px) corners; form inputs use `lg` (16px).

```yaml
rounded:
  sm: 8px
  DEFAULT: 12px
  md: 16px
  lg: 20px
  xl: 24px
  2xl: 32px
  full: 9999px
```

## Motion & Micro-interaction

Motion is lively, springy, and tactile. Cards lift with a playful 1–2 degree tilt and soft colored glow on hover; buttons compress slightly on press (`scale(0.96)`); mascot stickers bob gently in the hero and wiggle on hover; section headings and staggered cards reveal with spring-like deceleration; and the bio copy transitions from muted gray to crisp charcoal as the user scrolls. Respect `prefers-reduced-motion` and animate only `transform`, `opacity`, and color.

```yaml
motion:
  squish-press:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.34, 1.56, 0.64, 1)
  card-hover:
    duration: 280ms
    delay: 0ms
    timingFunction: cubic-bezier(0.22, 1, 0.36, 1)
  scroll-reveal:
    duration: 600ms
    delay: 0ms
    timingFunction: cubic-bezier(0.16, 1, 0.3, 1)
  nav-pill:
    duration: 300ms
    delay: 0ms
    timingFunction: cubic-bezier(0.34, 1.56, 0.64, 1)
```

## Voice & Content Strategy

Warm, approachable, and confident without corporate stiffness. Headings use sentence/title mix with playful two-tone emphasis (dark charcoal + deep teal). Action buttons use clear, inviting verb phrases ("See My Work", "Get in Touch", "Send Message").

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
