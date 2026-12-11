# CLAUDE.md — WebReaktor

## Project Overview

WebReaktor is a Dutch digital agency website (webreaktor.nl) built with **Hugo** (static site generator). The site offers web design, SEO, SEA, marketing, and branding services, targeting clients in southern Netherlands (Limburg, Brabant).

**Language:** All content is in Dutch.
**Base URL:** `https://www.webreaktor.nl`

## Tech Stack

- **Static site generator:** Hugo (not installed in cloud environments — install with `snap install hugo` or download binary)
- **CSS framework:** Bootstrap 5 (via `static/css/bootstrap.min.css`)
- **Styling:** SCSS compiled by Hugo Pipes (`assets/scss/`)
- **JavaScript:** jQuery 3.6, GSAP (ScrollTrigger, ScrollSmoother, SplitText), Swiper, Slick, Bootstrap Bundle, Magnific Popup
- **JS bundling:** Gulp (`gulpfile.js`) concatenates and minifies to `static/js/bundle.js`
- **Image optimization:** Gulp with imagemin
- **CSS purging:** PurgeCSS (post-build on `public/` output)
- **Forms:** Formspree (external service)
- **Icons:** Font Awesome 6 Pro, Flaticon

## Directory Structure

```
webreaktor/
├── archetypes/          # Hugo content templates (default.md)
├── assets/
│   ├── scss/
│   │   ├── abstract/    # _root, _mixins, _breakpoints, _colors, _typography
│   │   └── component/   # Per-component SCSS (_header, _footer, _hero, etc.)
│   ├── css/             # Compiled CSS assets
│   ├── fonts/
│   ├── images/
│   ├── img/
│   ├── js/
│   └── video/
├── content/             # Hugo content (Markdown with front matter)
│   ├── _index.md        # Homepage content
│   ├── blog/            # Blog posts
│   ├── branches/        # Industry-specific landing pages (bakker, kapper, hotel, etc.)
│   ├── footerteksten/   # City-specific SEO landing pages (Heerlen, Maastricht, etc.)
│   ├── diensten/        # Services overview
│   ├── website-laten-maken/
│   ├── webshop-laten-maken/
│   ├── portfolio/
│   └── ...              # Other service/marketing pages
├── layouts/             # Hugo templates
│   ├── _default/        # baseof.html, single.html, list.html
│   ├── partials/        # Shared partials (head, header, footer, scripts, shortcodes)
│   ├── index.html       # Homepage template (~1000 lines, inline HTML)
│   ├── branches/        # Each branch has its own directory with single.html
│   ├── footerteksten/   # Each city page has its own directory with single.html
│   └── ...              # Per-section layout overrides
├── static/              # Static files copied as-is to output
│   ├── css/             # Pre-built CSS (bootstrap, animate, etc.)
│   ├── js/              # JS vendor files + bundle.js
│   ├── img/             # Images organized by topic/page
│   └── fonts/
├── themes/webreaktor/   # Custom theme (mostly overridden by root layouts)
├── hugo.toml            # Hugo configuration
├── gulpfile.js          # Gulp tasks: bundleAndMinifyJs, images
├── purgecss.config.js   # PurgeCSS config for post-build CSS cleanup
├── package.json         # Node dependencies (gulp, webpack)
└── notes.txt            # Build workflow notes
```

## Build Workflow

The build process has a specific order (documented in `notes.txt`):

1. **Optimize images** (if changed): `npx gulp images`
2. **Bundle JS** (if changed): `npx gulp bundleAndMinifyJs`
3. **Build site with Hugo:** `hugo` (generates `public/` directory)
4. **Purge unused CSS:** `purgecss --config purgecss.config.js`
5. **Deploy:** Rename `public/` to `httpdocs` for hosting

### Key Commands

```bash
# Install dependencies
npm install

# Bundle and minify all JS into static/js/bundle.js
npx gulp bundleAndMinifyJs

# Optimize images in static/img/
npx gulp images

# Build Hugo site (requires Hugo installed)
hugo

# Hugo dev server with live reload
hugo server -D

# Purge unused CSS from built output
purgecss --config purgecss.config.js
```

## Content Architecture

### Content Types

Content uses Hugo's section-based routing with custom `type` front matter:

- **Standard pages** — `content/<section>/index.md` with matching `layouts/<section>/single.html`
- **Branch pages** (`content/branches/`) — Industry landing pages (hotel, kapper, tandarts, bakker, etc.). Each has a dedicated layout in `layouts/branches/<slug>/single.html`
- **Footer/City pages** (`content/footerteksten/`) — City-specific SEO pages (Heerlen, Maastricht, Venlo, etc.). Each has a dedicated layout in `layouts/footerteksten/<slug>/single.html`

### Front Matter Convention

```yaml
---
title: "Page Title"
type: "section/page-slug"       # Maps to layout directory
slug: "url-slug"
date: 2023-10-12
lastmod: 2023-10-15
description: "Meta description for SEO"
pageType: "article"             # Used in schema.org markup (article/WebPage)
image: "/images/raket-webreaktor-site.png"
---
```

### Permalink Structure

Configured in `hugo.toml` — portfolio, footerteksten, website-laten-maken, webshop-laten-maken, and branches all use `/:slug/` (flat URLs, no section prefix).

## Layout Conventions

### Template Hierarchy

- `layouts/_default/baseof.html` — Base template: `<head>` partial, `<header>` partial, `{{ block "main" }}`, footer partial, scripts partial
- Pages override with `{{ define "main" }}` blocks
- **Most pages are standalone HTML layouts** — the content Markdown files are mostly empty; all HTML is in the layout's `single.html`

### Key Partials

| Partial | Purpose |
|---------|---------|
| `head.html` | Meta tags, SEO (OpenGraph, schema.org JSON-LD), CSS loading |
| `header.html` | Navigation (desktop mega menu + mobile offcanvas) |
| `footer.html` | Footer with city links, SEO check form (Formspree), office addresses |
| `scripts.html` | JS loading (single `bundle.js` via defer) |
| `shortcode.html` | Branch/industry tag links sidebar |
| `stedenShortcode.html` | City links paragraph for landing pages |

### CSS Architecture

- SCSS source in `assets/scss/` using Hugo Pipes
- Abstract layer: `_root.scss`, `_mixins.scss`, `_breakpoints.scss`, `_colors.scss`, `_typography.scss`
- Component layer: One SCSS partial per UI component (`_header.scss`, `_hero.scss`, `_footer.scss`, etc.)
- Pre-built vendor CSS in `static/css/`
- Compiled output: `static/css/main.css`

### JavaScript

All JS is bundled into `static/js/bundle.js` via Gulp. The load order matters (defined in `gulpfile.js`):
1. jQuery → Waypoints → Sidebar → Bootstrap → Meanmenu → BackToTop
2. Swiper → Slick → Magnific Popup → Ajax Form
3. jQuery plugins (appear, odometer)
4. GSAP suite (gsap, SplitText, ScrollSmoother, ScrollToPlugin, ScrollTrigger)
5. Vanilla Tilt → main.js

Individual scripts are commented out in `scripts.html`; only `bundle.js` is loaded.

## SEO Structure

- Every page has schema.org JSON-LD (WebPage/Article + BreadcrumbList)
- OpenGraph meta tags for social sharing
- Canonical URLs set via Hugo's `.Permalink`
- Language: `nl-NL` / `nl_NL`
- City-specific landing pages for local SEO (Heerlen, Maastricht, Sittard, Kerkrade, Weert, Venlo, Breda)
- Industry-specific landing pages for niche SEO (tandarts, bakker, kapper, hotel, etc.)

## Important Conventions

### When Adding a New Landing Page

1. Create content file in the appropriate section (`content/branches/` or `content/footerteksten/`)
2. Create matching layout directory with `single.html` under `layouts/`
3. Set `type` in front matter to match the layout path (e.g., `type: "branches/hotel-website-laten-maken"`)
4. Set `slug` for the flat URL
5. Add navigation links in `shortcode.html`, `stedenShortcode.html`, or `footer.html` as needed
6. Update `hugo.toml` permalinks if the section is new

### When Modifying Styles

- Edit SCSS files in `assets/scss/component/` or `assets/scss/abstract/`
- Hugo Pipes recompiles on `hugo server`; for production, run full build workflow
- Do not edit `static/css/main.css` directly — it is generated

### When Modifying JavaScript

- Edit individual files in `static/js/` (e.g., `main.js`)
- Run `npx gulp bundleAndMinifyJs` to regenerate `bundle.js`
- Do not edit `bundle.js` directly

## Git Workflow

- **Main branch:** `main`
- Commit messages in English
- No CI/CD pipeline configured — deployment is manual (build locally, upload `httpdocs`)

## Notes

- Hugo is NOT installed in cloud environments; install it before building
- `node_modules/` is committed to the repo (not in `.gitignore`)
- The theme at `themes/webreaktor/` exists but is largely overridden by root-level `layouts/`
- `hugo_stats.json` is gitignored (generated by Hugo's `writeStats`)
- The homepage layout (`layouts/index.html`) is a large single file (~1034 lines) containing all sections inline
- Content Markdown files are often empty — the actual page HTML lives in layouts
