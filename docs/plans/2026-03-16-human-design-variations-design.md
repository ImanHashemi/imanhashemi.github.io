# Human-Centered Blog Design Variations

## Overview

Create three switchable design variations for the blog that feel authentically human - warm, personal, and handcrafted. All built on top of Blowfish using its override system (no theme fork).

## Design Intent

The blog should feel like it was made by a human, for humans. Content is always hand-written (not AI-generated), and the visual design should reflect that: warm colors, considered typography, subtle imperfections, and generous breathing room.

## Technical Approach

Blowfish supports customization through:
- **Color schemes**: `assets/css/schemes/{name}.css` (RGB CSS variables)
- **Custom CSS**: `assets/css/custom.css` (auto-loaded, highest precedence)
- **Font loading**: `layouts/partials/extend-head.html` (Google Fonts)
- **Layout overrides**: `layouts/` directory (Hugo lookup order)

Switching between variations = changing `colorScheme` in `params.toml`.

## Variation A: "Warm Notebook"

**Vibe**: A well-loved Moleskine. Handcrafted but not messy.

- **Typography**: Lora (serif) for body + headings
- **Light mode**: Cream background (#FAF8F5), warm brown text (#3D3229), terracotta accent (#C07850), sage secondary (#7A8B6F)
- **Dark mode**: Warm charcoal (#1E1B18), cream text (#E8E0D4)
- **Default**: Light mode
- **Touches**: Larger line-height (1.8), SVG squiggle `<hr>` dividers, rounded code block corners, 13pt font size

## Variation B: "Quiet Studio"

**Vibe**: Calm personal workspace. Clean like a Scandinavian desk.

- **Typography**: Inter (sans-serif) body, Playfair Display (serif) headings
- **Light mode**: White background (#FFFFFF), warm gray text (#4A4A4A), muted teal accent (#4A7C6F), lavender-gray secondary (#8B8BA0)
- **Dark mode**: Deep warm gray (#1A1A1A), soft white text (#E5E5E5)
- **Default**: Light mode
- **Touches**: Extra generous whitespace, hand-drawn underline on post titles, conversational date format

## Variation C: "Evening Desk"

**Vibe**: Writing late at night. Warm and focused.

- **Typography**: Literata (serif) for body + headings
- **Light mode**: Warm paper (#F5F0E8), deep ink text (#2C2416), amber accent (#B8860B), copper secondary (#8B6D50)
- **Dark mode**: Deep brown-black (#171310), parchment text (#D4C9B8)
- **Default**: Dark mode
- **Touches**: Warm blockquote borders, warm-tinted code block backgrounds

## File Structure

```
assets/
├── css/
│   ├── custom.css                    # Shared typography + personality CSS
│   └── schemes/
│       ├── warm-notebook.css         # Variation A colors
│       ├── quiet-studio.css          # Variation B colors
│       └── evening-desk.css          # Variation C colors
layouts/
└── partials/
    └── extend-head.html              # Google Fonts loading
```

## Switching

```toml
# In config/_default/params.toml, change one line:
colorScheme = "warm-notebook"   # or "quiet-studio" or "evening-desk"
```
