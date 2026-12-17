---
name: MuseBQ Portfolio
description: A responsive creative portfolio presented as an emulsion contact sheet.
colors:
  primary: "#e49a53"
  accent-soft: "#f2b77f"
  neutral-bg: "#111415"
  neutral-surface: "#1a1e1f"
  neutral-text: "#e8e7e2"
  neutral-muted: "#a4a8a6"
  dim: "#8b9291"
  border: "#373d3d"
  frame-edge: "#444a49"
  modal-backdrop: "rgba(8, 10, 10, 0.96)"
  image-stage: "#0c0e0e"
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

**Creative North Star: "The Emulsion Contact Sheet"**

The portfolio treats each artwork as the reason to stay: the image leads, while restrained frame edges and concise captions identify the work without competing with it. The contact-sheet language is functional, organizing a diverse set of projects into a browsable, responsive sequence.

Near-black emulsion, silver-gray surfaces, locally hosted condensed type, and amber frame marks form a consistent visual vocabulary. Artwork remains unaltered and legible; the portfolio's audience and preferred visitor action are repository-based assumptions, not confirmed preferences.

**Key Characteristics:**
- Real project imagery leads a mixed-scale, responsive gallery.
- Frame details organize the work without covering it.
- Amber identifies active controls and small index marks.
- Flat surfaces, fine rules, and visible keyboard focus.

## Colors

Near-black and silver-gray let colorful artwork lead; amber supplies a focused index and interaction color.

### Primary
- **Amber mark** (#e49a53): Active category controls and small project indices.
- **Soft amber** (#f2b77f): Display emphasis, labels, links, and focus indicators.

### Neutral
- **Emulsion black** (#111415): Page ground and header.
- **Developed charcoal** (#1a1e1f): Modal and raised working surfaces.
- **Silver text** (#e8e7e2): Main headings and project titles.
- **Muted silver** (#a4a8a6): Supporting descriptions and inactive navigation.
- **Dim silver** (#8b9291): Secondary counters and subtle labels.
- **Frame rule** (#373d3d): Structural dividers and inactive borders.
- **Frame edge** (#444a49): Project-image border, distinct from structural dividers.
- **Image stage** (#0c0e0e) and **modal backdrop** (rgba(8, 10, 10, 0.96)): Dark fields that isolate artwork in the lightbox.

### Named Rules
**The Frame First Rule.** Let the original project image carry the visual weight; its frame must never obscure the artwork.

**The Amber Index Rule.** Reserve amber for active filters, small frame labels, links, and focus states.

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

**Navigation:** A compact sticky header holds the MuseBQ mark and direct links to projects and contact. Links use muted silver at rest and soft amber on hover; keyboard focus is always visible.

**Filter buttons:** Category names pair with counts in a horizontal, scrollable strip. Inactive buttons use transparent backgrounds and fine borders; the selected filter uses amber fill with dark text. Hover, active, focus, and pressed states remain distinct.

**Project frames:** Artwork opens in a keyboard-operable lightbox. Film-edge perforations and a small amber index sit outside the image's essential content. Poster, logo, and icon work uses contained imagery; other projects use a cropped image preview. Missing artwork gets an explicit placeholder.

**Lightbox:** A dark full-screen backdrop gives one image focus. The dialog supports close, previous/next, Escape, arrow keys, backdrop click, and trapped keyboard focus.

**Contact links:** Email and social links remain plain, recognizable actions. Links change to soft amber on hover and retain a visible focus ring.

## Image Delivery

Six high-resolution photo and composite projects use local WebP derivatives in `assets/optimized`, capped at 2400px on the longest edge. Original project files remain untouched; the first three gallery images load eagerly and the rest load lazily.

## Do's and Don'ts

### Do:
- **Do** give project artwork priority over decorative frame treatment.
- **Do** use amber (#e49a53) for active filters and small index marks.
- **Do** keep the project gallery usable at desktop, tablet, and phone widths.
- **Do** preserve a visible focus ring and reduced-motion support.

### Don't:
- **Don't** recolor or cover the original project artwork.
- **Don't** add shadows or rounded card shells to the flat frame system.
- **Don't** use amber as a large decorative background or long body-copy color.
- **Don't** hide project errors behind a success-shaped placeholder.
