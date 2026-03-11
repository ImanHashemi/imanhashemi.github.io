# Engineering Blog Design

## Overview

Personal engineering blog at `imanhashemi.com`, hosted on GitHub Pages, built with Hugo + Blowfish theme.

## Stack

- **Generator**: Hugo
- **Theme**: Blowfish (Tailwind-based, dark mode, multiple layouts, search, syntax highlighting)
- **Hosting**: GitHub Pages (free, auto-HTTPS)
- **Deploy**: GitHub Actions (auto-deploy on push to `main`)
- **Domain**: `imanhashemi.com` (custom domain, CNAME to `imanhashemi.github.io`)

## Repository Structure

```
imanhashemi.github.io/
├── hugo.toml                   # site config
├── content/
│   ├── posts/                  # blog posts (page bundles)
│   │   └── my-post-title/
│   │       ├── index.md        # post content
│   │       └── featured.jpg    # optional cover image
│   └── about/
│       └── index.md            # about page
├── static/                     # static assets (favicon, etc.)
├── themes/blowfish/            # theme as git submodule
└── .github/
    └── workflows/
        └── deploy.yml          # GitHub Actions deploy pipeline
```

## Content Workflow

1. `hugo new posts/my-post-title/index.md`
2. Write in Markdown with front matter
3. Preview: `hugo server -D`
4. Push to `main` -> auto-deploys
5. Share URL on LinkedIn

## Content Types

- Long-form technical deep-dives (architecture, AI/ML, Python)
- Short TIL (Today I Learned) posts

## Key Features

- Dark/light mode toggle
- Syntax highlighting
- Open Graph meta tags (LinkedIn preview cards)
- RSS feed
- Tag taxonomy
- Fuse.js search
- < 1 second builds
- Perfect Lighthouse scores

## DNS Setup

- CNAME record: `imanhashemi.com` -> `imanhashemi.github.io`
- CNAME file in repo root with `imanhashemi.com`
- GitHub Pages handles HTTPS via Let's Encrypt
