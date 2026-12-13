# WeFix Home - Figma Design Reference

## 1. Document Purpose

This document establishes the official visual design reference for the WeFix
Home product. It records the source Figma design and summarizes the brand
palette, typography, component categories, design principles, and planned
interfaces that teams should use when creating or reviewing user experiences.

This document does not replace approved product or technical requirements.
It supports consistent visual implementation across the WeFix Home platforms.

## 2. Figma Source

| Field | Value |
|---|---|
| Project | WeFix Home |
| Design | WeFix Home UI Component Library |
| File Key | `qXrrLDRDXYwZ9FmvK0Wh5p` |
| Node ID | `6:2` |
| Reference | [https://www.figma.com/design/qXrrLDRDXYwZ9FmvK0Wh5p/?node-id=6-2](https://www.figma.com/design/qXrrLDRDXYwZ9FmvK0Wh5p/?node-id=6-2) |

## 3. Brand Colour Palette

| Name | Hex | Primary Use |
|---|---|---|
| Fix Coral | `#FF5C4D` | Primary actions and high-priority brand accents |
| Home Navy | `#102A43` | Primary text, headings, and strong interface elements |
| Spark Lime | `#C9F66F` | Positive accents and highlighted elements |
| Warm Cream | `#FFF8EF` | Warm backgrounds and feature surfaces |
| Cloud | `#E8EEF2` | Neutral backgrounds, borders, and dividers |
| Pure White | `#FFFFFF` | Cards, surfaces, and clean backgrounds |

## 4. Typography

| Font | Manrope |
|---|---|
| Display | ExtraBold 800 |
| Headings | Bold 700 |
| Subheadings | SemiBold 600 |
| Body | Regular 400 |
| Captions | Medium 500 |

Typography must remain legible across supported devices and responsive
breakpoints. Text colours and font weights must provide accessible contrast.

## 5. Component Categories

The Figma UI Component Library includes the following planned component
categories:

- Buttons and Input Fields
- Search Components
- Service Cards
- Provider Cards
- Booking Cards
- Status Badges
- Navigation
- Modals and Dialogs
- Notifications
- Empty States

Components should be reused across interfaces where practical instead of
creating platform-specific variants that produce inconsistent behaviour or
visual presentation.

## 6. Design Principles

- **Mobile-first:** Design core experiences for smaller screens, then adapt
  them for larger layouts.
- **Reusable components:** Build interfaces from shared, reusable design
  components.
- **Consistent spacing:** Apply a predictable spacing system throughout
  layouts and component states.
- **Accessible colour contrast:** Maintain readable text and controls using
  accessible foreground and background combinations.
- **Responsive layouts:** Adapt content and navigation to supported screen
  sizes without losing usability.
- **Auto Layout:** Use Figma Auto Layout patterns to preserve alignment,
  resizing behaviour, spacing, and component consistency.

## 7. Planned Interfaces

The visual reference applies to the following planned interfaces:

1. Customer Mobile App
2. Customer Website
3. Provider Mobile App
4. Admin Website
5. Admin Mobile App

Each interface must retain the shared WeFix Home brand while adapting content,
navigation, and interactions to its intended audience and platform.

## 8. Figma Palette and Official Logo Colour Reconciliation

The original Figma design reference uses a Coral and Navy palette:

- Fix Coral: `#FF5C4D`
- Home Navy: `#102A43`
- Spark Lime: `#C9F66F`
- Warm Cream: `#FFF8EF`
- Cloud: `#E8EEF2`
- Pure White: `#FFFFFF`

The official supplied logo assets show a materially different visual identity:

- Teal/turquoise family
- Dark teal
- Golden yellow, with orange-yellow highlights in some logo artwork
- White

The representative logo values are documented in
[docs/BRAND_IDENTITY.md](./BRAND_IDENTITY.md). Those values are approximate
extractions from raster assets, not a silently introduced replacement palette.
The original Figma colours are not to be removed or overwritten until a
Founder-approved design-system reconciliation is complete.

Recommended reconciliation:

1. Treat the supplied logo assets as authoritative for the brand mark itself.
2. Treat the documented original Figma palette as a pre-existing interface
   palette until formally updated.
3. Preserve both palettes during the reconciliation period and label additions
   clearly as logo/brand colours or interface/UI colours.
4. Add teal, dark teal, and golden-yellow roles to a future approved design
   system, with accessibility and contrast checks on each interface surface.
5. Replace or retire Figma Coral, Navy, Lime, Cream, and Cloud references only
   in an explicit Founder-approved design update, not as an undocumented
   visual replacement.
6. Use the existing Manrope typography and component structure unless a later
   approved design update changes them.

## 9. Authority and Governance

The following hierarchy applies:

- The approved PRD governs product requirements.
- The approved architecture governs technical implementation.
- Figma governs the visual design reference.
- Figma must not override Founder-approved business decisions.

When requirements conflict, implementation teams must follow the approved PRD
and Founder-approved decisions, and escalate the design issue for review rather
than changing product behaviour or business rules to match Figma.
