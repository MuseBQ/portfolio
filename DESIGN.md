---
name: MuseBQ Portfolio
description: A responsive illustrated folio presented as a hand-cut print atelier.
colors:
  paper: "#f1eee4"
  paper-bright: "#fbfaf5"
  ink: "#171816"
  ink-soft: "#52564f"
  cobalt: "#3155d6"
  vermilion: "#e64b35"
  sage: "#b8c8ac"
typography:
  display:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "clamp(4rem, 7vw, 6rem)"
    fontWeight: 600
    lineHeight: 0.9
    letterSpacing: "-0.045em"
  body:
    fontFamily: "Segoe UI, Arial, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.6
  label:
    fontFamily: "Barlow Condensed, Arial Narrow, sans-serif"
    fontSize: "0.86rem"
    fontWeight: 600
    lineHeight: 1.2
    letterSpacing: "0.17em"
rounded:
  sm: "2px"
spacing:
  sm: "0.55rem"
  md: "1rem"
  lg: "1.35rem"
  xl: "2.8rem"
components:
  filter-chip:
    backgroundColor: "transparent"
    textColor: "{colors.neutral-muted}"
    rounded: "{rounded.sm}"
    padding: "0.55rem 0.8rem"
    height: "42px"
  filter-chip-active:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.neutral-bg}"
    rounded: "{rounded.sm}"
    padding: "0.55rem 0.8rem"
    height: "42px"
  project-frame:
    backgroundColor: "{colors.neutral-surface}"
    textColor: "{colors.neutral-text}"
  contact-link:
    textColor: "{colors.accent-soft}"
    typography: "{typography.body}"
---

# Design System: MuseBQ Portfolio

## Overview

**Creative North Star: "The Illustrated Paper Atelier"**

The portfolio presents itself as a working illustrator's folio: warm paper, ink rules, cobalt fields and vermilion marks organize real work into readable discipline sections. The artwork leads, while printed tabs and concise captions make exploration feel handled and intentional.

Near-black ink, warm paper and locally hosted condensed type create a modern illustrated identity. The primary visitor action is to explore the work; the curriculum is available as a direct, secondary route.

**Key Characteristics:**
- Real project imagery leads a varied, responsive gallery.
- Warm paper and ink rules organize the work like a printed folio.
- Cobalt identifies active discipline controls and primary actions.
- Vermilion supplies small printed marks and alert emphasis.
- Flat surfaces, visible borders and keyboard focus remain primary.

## Colors

Warm paper and ink let colorful artwork lead; cobalt and vermilion act as active and index colors.

### Primary
- **Cobalt** (#3155d6): Active disciplines, primary actions and focus-adjacent emphasis.
- **Vermilion** (#e64b35): Small printed marks, stamps and selected labels.

### Neutral
- **Ink** (#171816): Headlines, rules and primary controls.
- **Ink soft** (#52564f): Supporting text and quiet metadata.
- **Warm paper** (#f1eee4): Main page ground.
- **Paper bright** (#fbfaf5): Card, modal and raised working surfaces.
- **Sage** (#b8c8ac): Illustration fields and calm contrast areas.

### Named Rules
**The Frame First Rule.** Let the original project image carry the visual weight; its frame must never obscure the artwork.

**The Printed Index Rule.** Reserve cobalt for active disciplines and primary actions; use vermilion for small stamps, project indices and alert emphasis.

## Typography

**Display / Body / Label Fonts:** Barlow Condensed (self-hosted) for display and frame labels; Segoe UI with Arial fallbacks for reading text. The condensed face gives large headings a compact, unmistakable voice while body copy stays comfortable at normal reading sizes.

### Hierarchy
- **Display** (600, clamp(4rem, 7vw, 6rem), 0.9 line height, -0.045em tracking): Main title.
- **Headline** (500, clamp(2rem, 4vw, 3.2rem), 1 line height): Gallery and contact section titles.
- **Title** (500, clamp(1.2rem, 1.8vw, 1.55rem), 1.08 line height): Project names.
- **Body** (400, 1rem, 1.6 line height): Introductory and long-form project descriptions.
- **Label** (600, 0.86rem, 1.2 line height, 0.17em tracking): Category labels and frame metadata.
- **Utility sizes:** Project titles scale from 1.2rem to 1.55rem; supporting and navigation copy stays between 0.76rem and 1rem; compact mobile metadata may step down to 0.66rem.

## Layout

The content is capped at 1440px with fluid side margins. The project gallery uses a 12-column editorial grid on wide screens, a six-column grid on tablet widths, and a single column below 600px. The first project receives a wider frame; project images retain their own proportions inside a consistent gallery rhythm. The header remains available while scrolling. Section spacing increases above headings and narrows between controls and the work.

## Elevation & Depth

The interface uses flat surfaces and tonal contrast instead of shadows. Fine borders separate frames and controls; the dark modal backdrop is reserved for focused image viewing.

**Shadow Vocabulary:** No box shadows.

## Shapes

Project frames and modal panels use square corners. Filter controls use a restrained 2px corner radius; hairline borders and perforated frame edges carry the material language.

## Components

**Navigation:** A compact sticky header holds the MuseBQ mark and direct links to work, curriculum and contact. Links use ink-soft text at rest and cobalt on hover; keyboard focus is always visible.

**Filter buttons:** Discipline names pair with counts in a horizontal, scrollable strip. Inactive tabs use warm paper surfaces and ink borders; the selected tab uses cobalt fill with paper text. Hover, active and pressed states remain distinct.

**Project frames:** Artwork opens in a keyboard-operable lightbox. Printed paper borders and small vermilion indices sit outside the artwork. Poster, logo and icon work use contained imagery; photographic work uses a deliberate crop. Missing artwork gets an explicit placeholder.

**Lightbox:** An ink-black backdrop gives one image focus. The dialog supports close, previous/next, Escape, arrow keys, backdrop click, and trapped keyboard focus.

**Contact links:** Email and social links remain plain, recognizable actions. Links change to cobalt on hover and retain a visible vermilion focus ring.

## Image Delivery

Project imagery is served from the existing local asset folders, with lazy loading for cards after the first row. No external image API or remote font dependency is required.

## Do's and Don'ts

### Do:
- **Do** give project artwork priority over decorative frame treatment.
- **Do** use cobalt (#3155d6) for active filters and primary actions.
- **Do** keep the project gallery usable at desktop, tablet, and phone widths.
- **Do** preserve a visible focus ring and reduced-motion support.

### Don't:
- **Don't** recolor or cover the original project artwork.
- **Don't** add shadows or rounded card shells to the flat frame system.
- **Don't** use vermilion as a large decorative background or long body-copy color.
- **Don't** hide project errors behind a success-shaped placeholder.
