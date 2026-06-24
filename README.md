# Handoff: Keeping 1:1 Alive — TETL Conference Landing Page

## Overview
A single-page conference landing page for Senturo's TETL June 24, 2026 talk. Serves as the digital leave-behind for attendees: introduces the talk, drives booth traffic, links to follow-up call booking, surfaces two PDF assets, and embeds a self-guided product tour.

## Files in This Bundle

| File | Description |
|---|---|
| `README.md` | This document — full implementation spec |
| `index.html` | Hi-fi design reference (HTML prototype, open in any browser) |
| `support.js` | Runtime needed for the HTML reference to render — keep alongside the HTML |
| `logo-full.svg` | Senturo full logo (color, for light backgrounds) |
| `logo-icon.svg` | Senturo icon mark only (used in footer) |

> Open `index.html` directly in a browser to see the live design reference.

---

## Implementation Notes
This is a **high-fidelity design reference** — not production code to copy directly. Recreate it in your target stack (React, Next.js, etc.) using your existing Senturo component library and CSS conventions. Match colors, type, spacing, and interactions exactly as described below.

**Font:** Plus Jakarta Sans — load from Google Fonts (weights 400, 500, 600, 700, 800).

**Icons:** Lucide Icons (stroke style, `stroke-width: 1.5–2`). Specific icons noted per element.

---

## Page Structure

```
┌──────────────────────────────────┐
│  HEADER  (white, sticky-ready)   │
├──────────────────────────────────┤
│  HERO    (transparent/gradient)  │
├──────────────────────────────────┤
│  SESSION RESOURCES  (1 full +  │
│   2-up grid below)             │
├──────────────────────────────────┤
│  SELF-GUIDED TOUR  (iframe)      │
├──────────────────────────────────┤
│  FOOTER  (white)                 │
└──────────────────────────────────┘
```

**Page wrapper:**
```css
min-height: 100vh;
display: flex;
flex-direction: column;
background: #FFFFFF;
position: relative;
overflow: hidden;
```

**Animated background (gradient orbs):**
Three soft, blurred purple radial-gradient "orbs" drift slowly behind all content on the white background. Implement as absolutely-positioned `<div>`s inside a full-bleed, non-interactive layer (`position: absolute; inset: 0; z-index: 0; overflow: hidden; pointer-events: none;`). All foreground sections sit above with `position: relative; z-index: 1`.

> ⚠️ **Animate with the Web Animations API (`element.animate(...)`), not CSS `animation:`/keyframes.** In a React/reconciling environment, CSS-class/keyframe animations and JS-set inline styles get reset on re-render and the orbs freeze. WAAPI animations live outside the style attribute and survive reconciliation. Apply each orb's animation once after mount (e.g. in a `useEffect`/`componentDidMount` via a ref). Respect `prefers-reduced-motion` by skipping the animation.

| Orb | Size | Position | Fill (radial-gradient center→edge) | Loop |
|---|---|---|---|---|
| 1 | `620×620px` | `top: -180px; left: -120px` | `rgba(130,72,225,0.30) → rgba(130,72,225,0)` at 70% | `24s` |
| 2 | `540×540px` | `top: 80px; right: -200px` | `rgba(168,120,240,0.26) → 0` at 70% | `28s` |
| 3 | `560×560px` | `top: 640px; left: 28%` | `rgba(196,168,240,0.24) → 0` at 70% | `26s` |

All orbs: `border-radius: 50%; filter: blur(40px);`. Keyframes (per orb, `easing: ease-in-out`, `iterations: Infinity`):
```js
// Orb 1 — duration 24000ms
[{ transform: 'translate(0px,0px) scale(1)' },
 { transform: 'translate(220px,140px) scale(1.15)' },
 { transform: 'translate(80px,260px) scale(0.95)' },
 { transform: 'translate(0px,0px) scale(1)' }]
// Orb 2 — duration 28000ms
[{ transform: 'translate(0px,0px) scale(1)' },
 { transform: 'translate(-200px,120px) scale(1.1)' },
 { transform: 'translate(-120px,-80px) scale(1.2)' },
 { transform: 'translate(0px,0px) scale(1)' }]
// Orb 3 — duration 26000ms
[{ transform: 'translate(0px,0px) scale(1)' },
 { transform: 'translate(160px,-160px) scale(1.18)' },
 { transform: 'translate(0px,0px) scale(1)' }]
```

---

## Section Specs

### 1. Header

| Property | Value |
|---|---|
| Background | `rgba(255,255,255,0.7)` + `backdrop-filter: blur(10px)` (frosted, lets orbs show faintly) |
| Border bottom | `1px solid #E4E4E8` |
| Padding | `18px 32px` |
| Layout | `flex`, `align-items: center`, `justify-content: space-between` |
| Stacking | `position: relative; z-index: 1` |

**Left — Logo link:**
- `<a>` wrapping `logo-full.svg`, `height: 28px`
- Links to: `https://www.senturo.com/solutions/k-12-education`, `target="_blank"`

**Right — Contact + event badge** (single row, `display: flex; align-items: center; gap: 24px`):

*Contact line* — one row, `display: flex; align-items: center; gap: 14px; font-size: 0.8125rem`, items separated by a `·` divider in `#D4D4DA`:
- Name: `"Björn Hall"` — `700`, `color: #121218`, `letter-spacing: -0.01em`
- Email: `bjornh@senturo.com` — `mailto:` link, `color: #5E5E6A` → hover `#8248E1`, `500`, no underline
- Phone: `+1 (307) 218-2357` — `tel:+13072182357` link, same styling

> ⚠️ **Email is injected at runtime via JS** (set `textContent` + `mailto:` href in `componentDidMount`/`useEffect`), NOT hard-coded in markup. The site is served behind Cloudflare, whose email-protection rewrites any literal email address in the HTML into `[email protected]`. Building the address from parts at runtime avoids this.

*Event badge:*
- Background: `#121218`, `border-radius: 6px`, `padding: 6px 14px`
- Icon: Lucide `Calendar`, `12×12px`, `stroke: #8248E1`, `stroke-width: 2`
- Text: `"TETL · Jun 24, 2026"` — `11px`, `700`, `uppercase`, `letter-spacing: 0.07em`, `color: #FFFFFF`

---

### 2. Hero

| Property | Value |
|---|---|
| Background | `transparent` (gradient from wrapper shows through) |
| Padding | `72px 32px 64px` |
| Text align | `center` |
| Entry animation | `fadeUp`: `opacity 0→1`, `translateY(20px→0)`, `0.5s ease` |

**Booth callout pill:**
- `display: inline-flex`, `align-items: center`, `gap: 10px`
- Background: `#8248E1`, `border-radius: 100px`, `padding: 10px 24px`, `margin-bottom: 36px`
- Shadow: `0 4px 20px rgba(130,72,225,0.25)`
- Icon: Lucide `MapPin`, `14×14px`, `stroke: #FFFFFF`, `stroke-width: 2`
- Text: `"Come find us @ Booth #619"` — `14px`, `700`, `color: #FFFFFF`, `letter-spacing: 0.03em`

**H1:**
- Text: `"Keeping 1:1 Alive"`
- `font-size: clamp(2.25rem, 6vw, 3.75rem)`, `font-weight: 800`, `color: #121218`
- `letter-spacing: -0.03em`, `line-height: 1.1`, `margin-bottom: 16px`, `text-wrap: balance`

**Subtitle:**
- `"Senturo's TETL talk — June 24, 2026"` — `16px`, `500`, `color: #5E5E6A`, `letter-spacing: -0.01em`, `margin-bottom: 12px`

**Description:**
- `"Resources from Senturo's TETL 2026 session on reducing recoverable device attrition, cutting IT burden, and making every tech dollar go further."`
- `15px`, `color: #848490`, `max-width: 520px`, `margin: 0 auto 44px`, `line-height: 1.65`

**CTA Button:**
- Text: `"Book a follow-up call"` + Lucide `ArrowRight` icon (`16px`, `stroke-width: 2.5`)
- URL: `https://meetings.senturo.com/meetings/bjornh/senturo-call`, `target="_blank"`
- `display: inline-flex`, `align-items: center`, `gap: 10px`
- `background: #8248E1` → hover `#6B38C8`, `transition: background 140ms ease`
- `color: #FFFFFF`, `16px`, `600`, `letter-spacing: -0.01em`
- `padding: 15px 30px`, `border-radius: 8px`
- Shadow: `0 4px 16px rgba(130,72,225,0.3)`

---

### 3. Session Resources

| Property | Value |
|---|---|
| Max-width | `880px`, centered |
| Padding | `48px 32px 64px` |

**Section heading:** `"Session resources"` — `32px`, `800`, `color: #121218`, `letter-spacing: -0.03em`, `margin-bottom: 6px`

**Section sub-label:** `"Download the presentation and one-pagers from the TETL session."` — `15px`, `color: #848490`, `margin-bottom: 32px`

**Grid:** `grid-template-columns: repeat(auto-fit, minmax(300px, 1fr))`, `gap: 20px`. The presentation card spans the full row (`grid-column: 1 / -1`); the two one-pagers sit side-by-side beneath it.

---

#### Card — Shared styles

| Property | Resting | Hover |
|---|---|---|
| Background | `#FFFFFF` | — |
| Border-radius | `12px` | — |
| Padding | `32px` | — |
| Transform | — | `translateY(-2px)` |
| Transition | `box-shadow 200ms ease, transform 200ms ease, border-color 200ms ease` | — |

**Icon container:** `48×48px`, `border-radius: 10px`, `background: #F5F0FD`, `margin-bottom: 24px`

**Category label:** `11px`, `700`, `uppercase`, `letter-spacing: 0.08em`, `color: #8248E1`, `margin-bottom: 8px`

**Card title:** `20px`, `700`, `color: #121218`, `letter-spacing: -0.02em`, `line-height: 1.3`, `margin-bottom: 10px`

**Card body:** `14px`, `color: #5E5E6A`, `line-height: 1.65`, `margin-bottom: 28px`

**CTA row:** `display: flex`, `align-items: center`, `gap: 8px`, `color: #8248E1`, `14px`, `600` + Lucide `ExternalLink` or `Download` icon (`14px`, `stroke-width: 2.5`)

---

#### Card 1 — Complete TETL presentation *(highlighted, full-width main asset)*

This card spans the full row (`grid-column: 1 / -1`) and is visually elevated to signal it's the primary asset.

| Property | Value |
|---|---|
| URL | `https://drive.google.com/file/d/1l6LmQNPmkRYVy1cZnY7DWqtTUTq-B1QO/view?usp=sharing` |
| Border (resting) | `1px solid #C4A8F0` |
| Border (hover) | `#8248E1` |
| Box-shadow (resting) | `0 0 0 3px rgba(130,72,225,0.08), 0 8px 32px rgba(130,72,225,0.18)` |
| Box-shadow (hover) | `0 0 0 3px rgba(130,72,225,0.14), 0 12px 40px rgba(130,72,225,0.28)` |
| Icon | Lucide `Monitor`, `22px`, `stroke: #8248E1`, `stroke-width: 1.5` |
| Category | `"Presentation"` |
| Title | `"Complete TETL presentation"` |
| Body | `"The full session deck, including the device attrition framework, four recovery levers, district proof points, privacy model, and checklist."` |
| CTA text | `"Download slides"` + `Download` icon |

---

#### Card 2 — Senturo for K–12 *(standard card)*

| Property | Value |
|---|---|
| URL | `https://drive.google.com/file/d/15bdq44Tuqb0nkUKihgwkYNqfQGjy3hj_/view?usp=sharing` |
| Border (resting) | `1px solid #E4E4E8` |
| Border (hover) | `#D0BCF5` |
| Box-shadow (hover) | `0 8px 32px rgba(0,0,0,0.08)` |
| Icon | Lucide `FileText`, `22px`, `stroke: #8248E1`, `stroke-width: 1.5` |
| Category | `"One-pager"` |
| Title | `"Senturo for K–12"` |
| Body | `"A quick overview of how Senturo helps districts locate, recover, and re-provision devices across Chromebooks, iPads, Macs, and Windows devices."` |
| CTA text | `"View PDF"` + `ExternalLink` icon |

---

#### Card 3 — When the device is the lead *(standard card)*

| Property | Value |
|---|---|
| URL | `https://drive.google.com/file/d/1imPDD2hb3Ndor9i04RFoCeOVuYtlisjw/view?usp=sharing` |
| Border (resting) | `1px solid #E4E4E8` |
| Border (hover) | `#D0BCF5` |
| Box-shadow (hover) | `0 8px 32px rgba(0,0,0,0.08)` |
| Icon | Lucide `Shield`, `22px`, `stroke: #8248E1`, `stroke-width: 1.5` |
| Category | `"Student safety"` |
| Title | `"When the device is the lead"` |
| Body | `"How Senturo supports district-controlled, privacy-conscious urgent response workflows when a student safety or missing-device incident is declared."` |
| CTA text | `"View PDF"` + `ExternalLink` icon |

> **Card order in the grid:** Complete TETL presentation (highlighted, full-width), then Senturo for K–12 and When the device is the lead side-by-side.

---

### 4. Self-Guided Tour

| Property | Value |
|---|---|
| Max-width | `880px`, centered |
| Padding | `0 32px 72px` |
| Border top | `1px solid #E4E4E8` at `padding-top: 48px` |

**Eyebrow label:** `"Interactive demo"` — `11px`, `700`, `uppercase`, `letter-spacing: 0.08em`, `color: #A8A8AE`, `margin-bottom: 10px`

**Heading:** `"Take a self-guided tour of Senturo"` — `32px`, `800`, `color: #121218`, `letter-spacing: -0.03em`, `margin-bottom: 6px`

**Sub-label:** `"Explore how Senturo helps districts flag at-risk devices, locate missing assets, and move from 'missing' to recovered — before devices become replacement requests."` — `15px`, `color: #848490`, `max-width: 620px`, `margin-bottom: 28px`, `line-height: 1.6`

**Guideflow embed container:**
```css
border-radius: 12px;
overflow: hidden;
border: 1px solid #E4E4E8;
box-shadow: 0 4px 24px rgba(0,0,0,0.07);
position: relative;
padding-bottom: calc(50.92592592592593% + 47px);
height: 0;
```

**Iframe:**
```html
<iframe
  id="zklvlddfjr"
  src="https://app.guideflow.com/embed/zklvlddfjr"
  width="100%"
  height="100%"
  style="overflow:hidden; position:absolute; border:none; top:0; left:0;"
  scrolling="no"
  allow="clipboard-read; clipboard-write"
  allowfullscreen
  allowtransparency="true"
></iframe>
```

Also load the Guideflow opt script: `https://app.guideflow.com/assets/opt.js` with `data-iframe-id="zklvlddfjr"`.

---

### 5. Footer

| Property | Value |
|---|---|
| Background | `rgba(255,255,255,0.7)` + `backdrop-filter: blur(10px)` |
| Border top | `1px solid #E4E4E8` |
| Padding | `20px 32px` |
| Layout | `flex`, `align-items: center`, `justify-content: center`, `gap: 6px` |
| Stacking | `position: relative; z-index: 1` |

**Contents:**
- `logo-icon.svg`, `height: 16px`, `opacity: 0.5`
- Text: `"senturo.com · Booth #619 · TETL June 24, 2026"` — `13px`, `color: #A8A8AE`

---

## Design Tokens

### Colors

| Token | Hex | Usage |
|---|---|---|
| Brand primary | `#8248E1` | Buttons, icons, labels, accents |
| Brand hover | `#6B38C8` | Button hover state |
| Brand subtle bg | `#F5F0FD` | Icon containers |
| Brand border resting | `#C4A8F0` | Highlighted card border |
| Brand border hover | `#D0BCF5` / `#8248E1` | Card hover borders |
| Near-black | `#121218` | Headlines, event badge bg |
| Body muted | `#5E5E6A` | Subtitles, card body |
| Muted | `#848490` | Secondary descriptions |
| Faint | `#A8A8AE` | Footer, section eyebrows |
| Surface | `#FFFFFF` | Header, cards, footer |
| Border default | `#E4E4E8` | All default borders |

### Background
Flat `#FFFFFF` with three animated blurred purple orbs drifting behind content (see *Animated background* under Page Structure). Orb fills: `rgba(130,72,225,0.30)`, `rgba(168,120,240,0.26)`, `rgba(196,168,240,0.24)`.

### Typography

| Role | Size | Weight | Notes |
|---|---|---|---|
| H1 | clamp(36px, 6vw, 60px) | 800 | `letter-spacing: -0.03em`, `line-height: 1.1` |
| H2 (sections) | 32px | 800 | `letter-spacing: -0.03em` |
| Card title | 20px | 700 | `letter-spacing: -0.02em` |
| Subtitle | 16px | 500 | `letter-spacing: -0.01em` |
| Body | 14–15px | 400 | `line-height: 1.65` |
| Eyebrow/badge | 11px | 700 | `uppercase`, `letter-spacing: 0.07–0.08em` |

### Spacing
Base unit: `4px`. Cards: `32px` padding. Section padding: `48–72px` vertical, `32px` horizontal. Grid gap: `20px`.

### Border Radius
| Element | Value |
|---|---|
| Cards | `12px` |
| Button | `8px` |
| Icon containers | `10px` |
| Event badge | `6px` |
| Booth pill | `100px` |

### Shadows
| Element | Value |
|---|---|
| CTA button | `0 4px 16px rgba(130,72,225,0.3)` |
| Booth pill | `0 4px 20px rgba(130,72,225,0.25)` |
| Highlighted card (resting) | `0 0 0 3px rgba(130,72,225,0.08), 0 8px 32px rgba(130,72,225,0.18)` |
| Highlighted card (hover) | `0 0 0 3px rgba(130,72,225,0.14), 0 12px 40px rgba(130,72,225,0.28)` |
| Standard card (hover) | `0 8px 32px rgba(0,0,0,0.08)` |
| Tour embed | `0 4px 24px rgba(0,0,0,0.07)` |

---

## Interactions

| Element | Trigger | Effect |
|---|---|---|
| Logo | Click | Navigate to `https://www.senturo.com/solutions/k-12-education` (new tab) |
| CTA button | Hover | `background #8248E1 → #6B38C8`, `140ms ease` |
| Standard card | Hover | `translateY(-2px)`, shadow, `border-color: #D0BCF5` |
| Highlighted card | Hover | `translateY(-2px)`, deeper purple glow, `border-color: #8248E1` |
| Hero | Page load | `fadeUp` animation (`opacity 0→1`, `translateY 20px→0`, `0.5s ease`) |
| Background orbs | Page load | Three orbs drift on infinite WAAPI loops (24s / 28s / 26s, `ease-in-out`). Skip if `prefers-reduced-motion: reduce`. |
| All links | Click | `target="_blank"`, `rel="noopener noreferrer"` |

---

## External URLs

| Destination | URL |
|---|---|
| Logo link | `https://www.senturo.com/solutions/k-12-education` |
| Book a call | `https://meetings.senturo.com/meetings/bjornh/senturo-call` |
| Senturo for K-12 PDF | `https://drive.google.com/file/d/15bdq44Tuqb0nkUKihgwkYNqfQGjy3hj_/view?usp=sharing` |
| Senturo & student safety PDF | `https://drive.google.com/file/d/1imPDD2hb3Ndor9i04RFoCeOVuYtlisjw/view?usp=sharing` |
| Complete presentation | `https://drive.google.com/file/d/1l6LmQNPmkRYVy1cZnY7DWqtTUTq-B1QO/view?usp=sharing` |
| Guideflow embed | `https://app.guideflow.com/embed/zklvlddfjr` |
| Guideflow script | `https://app.guideflow.com/assets/opt.js` |
