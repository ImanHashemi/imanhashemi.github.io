# Human-Centered Design Variations Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Create three switchable design variations (Warm Notebook, Quiet Studio, Evening Desk) that make the blog feel authentically human.

**Architecture:** Each variation is a Blowfish color scheme CSS file (`assets/css/schemes/{name}.css`) defining RGB color variables. Shared custom styling (fonts, typography, personality touches) lives in `assets/css/custom.css`. Google Fonts are loaded via `layouts/partials/extend-head.html`. Switching between variations requires changing one line in `config/_default/params.toml`.

**Tech Stack:** Hugo, Blowfish theme, CSS custom properties, Google Fonts

---

### Task 1: Load Google Fonts for all three variations

**Files:**
- Create: `layouts/partials/extend-head.html`

**Step 1: Create the font loading partial**

Create `layouts/partials/extend-head.html`:
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Literata:ital,wght@0,400;0,500;0,600;0,700;1,400&family=Lora:ital,wght@0,400;0,500;0,600;0,700;1,400&family=Playfair+Display:wght@400;500;600;700&display=swap" rel="stylesheet">
```

This loads all four fonts used across the three variations:
- **Lora** (serif) - Variation A body + headings
- **Inter** (sans-serif) - Variation B body
- **Playfair Display** (serif) - Variation B headings
- **Literata** (serif) - Variation C body + headings

**Step 2: Verify fonts load**

Run: `cd ~/repositories/imanhashemi.github.io && hugo server -D`

Open http://localhost:1313/ and check browser DevTools Network tab - the Google Fonts CSS should load. The page won't look different yet (fonts aren't applied).

**Step 3: Commit**

```bash
git add layouts/partials/extend-head.html
git commit -m "feat: load Google Fonts for design variations"
```

---

### Task 2: Create Variation A color scheme - "Warm Notebook"

**Files:**
- Create: `assets/css/schemes/warm-notebook.css`

Blowfish color schemes use RGB component values (not hex). Each scheme defines neutral (background/text), primary (accent), and secondary color scales with shades 50-900.

**Step 1: Create the color scheme file**

Create `assets/css/schemes/warm-notebook.css`:
```css
:root {
  /* Neutral: cream to warm brown */
  --color-neutral: 250, 248, 245;
  --color-neutral-50: 250, 248, 245;
  --color-neutral-100: 245, 241, 235;
  --color-neutral-200: 235, 228, 218;
  --color-neutral-300: 215, 205, 190;
  --color-neutral-400: 175, 162, 145;
  --color-neutral-500: 140, 128, 112;
  --color-neutral-600: 110, 98, 82;
  --color-neutral-700: 85, 74, 60;
  --color-neutral-800: 61, 50, 41;
  --color-neutral-900: 40, 32, 25;

  /* Primary: terracotta */
  --color-primary-50: 252, 240, 234;
  --color-primary-100: 248, 220, 206;
  --color-primary-200: 240, 195, 170;
  --color-primary-300: 225, 165, 130;
  --color-primary-400: 210, 140, 100;
  --color-primary-500: 192, 120, 80;
  --color-primary-600: 168, 100, 62;
  --color-primary-700: 140, 82, 48;
  --color-primary-800: 112, 64, 36;
  --color-primary-900: 85, 48, 25;

  /* Secondary: sage green */
  --color-secondary-50: 240, 245, 238;
  --color-secondary-100: 220, 232, 215;
  --color-secondary-200: 195, 215, 188;
  --color-secondary-300: 168, 195, 158;
  --color-secondary-400: 145, 170, 135;
  --color-secondary-500: 122, 139, 111;
  --color-secondary-600: 100, 118, 90;
  --color-secondary-700: 80, 98, 72;
  --color-secondary-800: 62, 78, 55;
  --color-secondary-900: 45, 58, 40;
}
```

**Step 2: Activate and verify**

In `config/_default/params.toml`, change:
```toml
colorScheme = "warm-notebook"
defaultAppearance = "light"
```

Run: `cd ~/repositories/imanhashemi.github.io && hugo server -D`

Open http://localhost:1313/ - you should see cream backgrounds and terracotta accent colors. Toggle dark mode - should show warm charcoal with cream text.

**Step 3: Commit**

```bash
git add assets/css/schemes/warm-notebook.css config/_default/params.toml
git commit -m "feat: add Warm Notebook color scheme"
```

---

### Task 3: Create Variation B color scheme - "Quiet Studio"

**Files:**
- Create: `assets/css/schemes/quiet-studio.css`

**Step 1: Create the color scheme file**

Create `assets/css/schemes/quiet-studio.css`:
```css
:root {
  /* Neutral: white to warm gray */
  --color-neutral: 255, 255, 255;
  --color-neutral-50: 252, 252, 252;
  --color-neutral-100: 245, 245, 245;
  --color-neutral-200: 232, 232, 232;
  --color-neutral-300: 210, 210, 210;
  --color-neutral-400: 180, 180, 180;
  --color-neutral-500: 148, 148, 148;
  --color-neutral-600: 115, 115, 115;
  --color-neutral-700: 85, 85, 85;
  --color-neutral-800: 52, 52, 52;
  --color-neutral-900: 26, 26, 26;

  /* Primary: muted teal */
  --color-primary-50: 235, 248, 244;
  --color-primary-100: 210, 238, 230;
  --color-primary-200: 175, 218, 205;
  --color-primary-300: 138, 195, 178;
  --color-primary-400: 105, 168, 150;
  --color-primary-500: 74, 124, 111;
  --color-primary-600: 60, 105, 92;
  --color-primary-700: 48, 88, 76;
  --color-primary-800: 38, 72, 62;
  --color-primary-900: 28, 55, 48;

  /* Secondary: lavender gray */
  --color-secondary-50: 242, 242, 248;
  --color-secondary-100: 228, 228, 240;
  --color-secondary-200: 208, 208, 228;
  --color-secondary-300: 185, 185, 212;
  --color-secondary-400: 162, 162, 195;
  --color-secondary-500: 139, 139, 160;
  --color-secondary-600: 115, 115, 138;
  --color-secondary-700: 92, 92, 115;
  --color-secondary-800: 70, 70, 92;
  --color-secondary-900: 50, 50, 70;
}
```

**Step 2: Verify (don't change config yet - just build)**

Run: `cd ~/repositories/imanhashemi.github.io && hugo`

Should build without errors. You can temporarily switch `colorScheme = "quiet-studio"` to preview, then switch back.

**Step 3: Commit**

```bash
git add assets/css/schemes/quiet-studio.css
git commit -m "feat: add Quiet Studio color scheme"
```

---

### Task 4: Create Variation C color scheme - "Evening Desk"

**Files:**
- Create: `assets/css/schemes/evening-desk.css`

**Step 1: Create the color scheme file**

Create `assets/css/schemes/evening-desk.css`:
```css
:root {
  /* Neutral: warm paper to deep ink */
  --color-neutral: 245, 240, 232;
  --color-neutral-50: 245, 240, 232;
  --color-neutral-100: 238, 230, 218;
  --color-neutral-200: 225, 215, 200;
  --color-neutral-300: 200, 188, 168;
  --color-neutral-400: 168, 155, 135;
  --color-neutral-500: 135, 122, 105;
  --color-neutral-600: 105, 92, 75;
  --color-neutral-700: 78, 68, 52;
  --color-neutral-800: 44, 36, 22;
  --color-neutral-900: 23, 19, 16;

  /* Primary: amber/gold */
  --color-primary-50: 252, 246, 230;
  --color-primary-100: 248, 235, 200;
  --color-primary-200: 238, 215, 158;
  --color-primary-300: 225, 192, 115;
  --color-primary-400: 210, 168, 60;
  --color-primary-500: 184, 134, 11;
  --color-primary-600: 158, 115, 8;
  --color-primary-700: 130, 95, 5;
  --color-primary-800: 102, 75, 3;
  --color-primary-900: 75, 55, 2;

  /* Secondary: muted copper */
  --color-secondary-50: 248, 242, 236;
  --color-secondary-100: 238, 228, 215;
  --color-secondary-200: 220, 205, 185;
  --color-secondary-300: 198, 178, 155;
  --color-secondary-400: 172, 148, 122;
  --color-secondary-500: 139, 109, 80;
  --color-secondary-600: 118, 90, 65;
  --color-secondary-700: 95, 72, 50;
  --color-secondary-800: 72, 55, 38;
  --color-secondary-900: 52, 40, 28;
}
```

**Step 2: Verify**

Run: `cd ~/repositories/imanhashemi.github.io && hugo`

Should build without errors.

**Step 3: Commit**

```bash
git add assets/css/schemes/evening-desk.css
git commit -m "feat: add Evening Desk color scheme"
```

---

### Task 5: Create shared custom CSS with variation-aware typography

The custom CSS needs to apply different fonts depending on which color scheme is active. Since Blowfish doesn't expose the color scheme name as a CSS class, we'll use CSS custom properties set in each scheme file, plus a shared `custom.css` that reads them.

**Files:**
- Modify: `assets/css/schemes/warm-notebook.css` (add font variable)
- Modify: `assets/css/schemes/quiet-studio.css` (add font variable)
- Modify: `assets/css/schemes/evening-desk.css` (add font variable)
- Create: `assets/css/custom.css`

**Step 1: Add font-family variables to each color scheme**

Add to the TOP of each scheme's `:root` block (before the color variables):

In `assets/css/schemes/warm-notebook.css`, add as first lines inside `:root`:
```css
  --font-body: 'Lora', Georgia, serif;
  --font-heading: 'Lora', Georgia, serif;
  --font-size-base: 13pt;
  --line-height-body: 1.8;
```

In `assets/css/schemes/quiet-studio.css`, add as first lines inside `:root`:
```css
  --font-body: 'Inter', -apple-system, sans-serif;
  --font-heading: 'Playfair Display', Georgia, serif;
  --font-size-base: 12pt;
  --line-height-body: 1.75;
```

In `assets/css/schemes/evening-desk.css`, add as first lines inside `:root`:
```css
  --font-body: 'Literata', Georgia, serif;
  --font-heading: 'Literata', Georgia, serif;
  --font-size-base: 12.5pt;
  --line-height-body: 1.75;
```

**Step 2: Create the shared custom CSS**

Create `assets/css/custom.css`:
```css
/* ============================================
   Human-Centered Blog Design - Shared Styles
   ============================================
   Font and size variables are set per-scheme
   in assets/css/schemes/{name}.css
   ============================================ */

/* Base typography */
html {
  font-size: var(--font-size-base, 12pt);
}

body {
  font-family: var(--font-body, sans-serif);
  line-height: var(--line-height-body, 1.7);
}

/* Headings */
h1, h2, h3, h4, h5, h6,
.article-title,
article h1, article h2, article h3, article h4 {
  font-family: var(--font-heading, serif);
}

/* Prose content (article body) */
.prose {
  font-family: var(--font-body, sans-serif);
  line-height: var(--line-height-body, 1.7);
}

.prose h1, .prose h2, .prose h3, .prose h4 {
  font-family: var(--font-heading, serif);
}

/* Squiggle divider for <hr> */
hr {
  border: none;
  height: 24px;
  background: none;
  text-align: center;
}

hr::after {
  content: '~';
  font-size: 1.5rem;
  letter-spacing: 0.5em;
  opacity: 0.3;
}

/* Code blocks: slightly rounded, warm feel */
pre {
  border-radius: 8px !important;
}

code {
  border-radius: 4px;
}

/* Blockquotes: thicker, warmer border */
blockquote {
  border-left-width: 3px;
}

/* Readable content width */
.max-w-prose {
  max-width: 68ch;
}
```

**Step 3: Verify with Warm Notebook**

Ensure `config/_default/params.toml` has:
```toml
colorScheme = "warm-notebook"
defaultAppearance = "light"
```

Run: `cd ~/repositories/imanhashemi.github.io && hugo server -D`

Open http://localhost:1313/ and verify:
- Body text uses Lora (serif)
- Headings use Lora
- Text is slightly larger than before
- Line height feels spacious
- Code blocks have rounded corners
- If you add an `---` in a post, it shows a `~` divider

**Step 4: Quick-check the other two schemes**

Temporarily change `params.toml` to `colorScheme = "quiet-studio"`, reload:
- Body should be Inter (sans-serif), headings should be Playfair Display (serif)

Change to `colorScheme = "evening-desk"`, reload:
- Body and headings should be Literata (serif)

Switch back to whichever you prefer for now.

**Step 5: Commit**

```bash
git add assets/css/custom.css assets/css/schemes/
git commit -m "feat: add shared typography and personality CSS for all variations"
```

---

### Task 6: Final review - preview all three variations

This is a review task. Start the Hugo dev server and systematically preview each variation.

**Step 1: Preview Variation A - Warm Notebook**

Set `config/_default/params.toml`:
```toml
colorScheme = "warm-notebook"
defaultAppearance = "light"
```

Run: `cd ~/repositories/imanhashemi.github.io && hugo server -D`

Check at http://localhost:1313/:
- [ ] Homepage: cream background, Lora font, terracotta accents
- [ ] Post page: readable, spacious line height, rounded code blocks
- [ ] About page: renders correctly
- [ ] Dark mode toggle: warm charcoal background, cream text
- [ ] Navigation: all links work

**Step 2: Preview Variation B - Quiet Studio**

Change `params.toml`:
```toml
colorScheme = "quiet-studio"
defaultAppearance = "light"
```

Hugo server live-reloads. Check:
- [ ] Homepage: white background, Inter body, Playfair headings, teal accents
- [ ] Post page: generous whitespace, clean feel
- [ ] Dark mode toggle: deep warm gray background

**Step 3: Preview Variation C - Evening Desk**

Change `params.toml`:
```toml
colorScheme = "evening-desk"
defaultAppearance = "dark"
```

Check:
- [ ] Homepage: dark warm brown, Literata font, amber accents
- [ ] Post page: warm code blocks, thick blockquote border
- [ ] Light mode toggle: warm paper background, deep ink text

**Step 4: Pick your favorite (or note what to adjust)**

Set `params.toml` to whichever variation you prefer as default. All three remain available by changing one config line.

**Step 5: Commit final state**

```bash
git add config/_default/params.toml
git commit -m "feat: set preferred design variation"
```
