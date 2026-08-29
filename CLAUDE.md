# AGENTS.md

Guidance for anyone (human or agent) working on this personal site.

## What this project is

A **simple, static personal-brand website** — not a developer portfolio.

It has two jobs:

1. Tell visitors who the person is, what they care about, and where they are going.
2. Send visitors to Instagram.

The site should feel **minimal, bold, editorial, and spacious**. Personality comes from typography, spacing, black/white contrast, and a single violent-red accent — not from cards, gradients, or extra features.

## Stack (do not expand without a strong reason)

| Layer | Choice |
| --- | --- |
| Framework | Astro (static output) |
| Markup | HTML in `.astro` files |
| Styling | Plain CSS (`src/styles/global.css`) |
| Font | General Sans via Fontshare (weight 300 only) |
| JS | None, unless genuinely necessary |
| Database / backend / CMS / auth / APIs | None |

**Do not add:** React, Next.js, Tailwind, animation libraries, component libraries, state management, npm packages “just in case”, Instagram embeds/feeds/APIs, or a Cloudflare adapter unless static hosting stops being enough.

The production build is static HTML/CSS in `dist/`. That is what Cloudflare Pages should serve.

## Commands

```bash
npm install
npm run dev      # local development
npm run build    # static site → dist/
npm run preview  # serve the production build
```

Node `>= 22.12.0` (see `package.json`).

## Deploy (GitHub → Cloudflare Pages)

- Build command: `npm run build`
- Output directory: `dist`
- No server, adapter, or paid service required

Set `site.url` in `src/data/site.ts` and `site` in `astro.config.mjs` to the real domain so canonical/Open Graph URLs are correct.

## File map

```
src/
  data/site.ts          # name, domain, Instagram handle + URL (edit first)
  styles/global.css     # design tokens + all layout/styles
  layouts/Layout.astro  # document shell, SEO, skip link, header, footer
  components/
    Header.astro        # brand + Home / About / Instagram
    Footer.astro        # name, year, Instagram
  pages/
    index.astro         # /
    about.astro         # /about
    instagram.astro     # /instagram
public/
  favicon.svg
  robots.txt
astro.config.mjs        # site URL for canonicals
```

Add a new page only when asked. A component should exist because it is reused or clearly simplifies maintenance — not because “we might need it.”

## Pages (exactly three)

| URL | File | Role |
| --- | --- | --- |
| `/` | `src/pages/index.astro` | First impression: who, direction, path to About + Instagram |
| `/about` | `src/pages/about.astro` | Editorial about: background, focus, goals, philosophy |
| `/instagram` | `src/pages/instagram.astro` | Minimal “follow me” landing + prominent Instagram link |

Navigation is global: **name (left) · Home · About · Instagram**. Current page uses `aria-current="page"` and the red accent. No hamburger unless a future layout truly cannot work without it.

The Instagram page must stay a landing page. **Do not** embed a feed, fake posts, clone Instagram, or call any social API.

## Content: placeholders vs identity

**Identity** (name, site URL, Instagram) lives in `src/data/site.ts`. Layout, header, footer, and CTAs import from there.

**Copy** on the pages still uses clearly marked placeholders such as `[SHORT BIO]`, `[CURRENT FOCUS]`, `[YOUR GOAL]`, `[PLACEHOLDER]`. Replace those in the page files. **Do not invent** biography, achievements, or personal facts.

Page titles and meta descriptions are in each page’s `<Layout>` props.

## Design system

Defined in `:root` in `src/styles/global.css`. Change shades, spacing, and type sizes there — not as one-off magic numbers in components.

**Colors (only these):**

- `--color-white: #ffffff`
- `--color-black: #0a0a0a`
- `--color-red: #e10600` — the only accent

Use red sparingly: CTAs, active nav, small marks, hover, key words. Do not paint large regions red. No gray palettes, extra accent colors, gradients, or decorative shadows.

**Type:** `'General Sans', sans-serif` from  
`https://api.fontshare.com/v2/css?f[]=general-sans@300&display=swap`  
Hierarchy is size and spacing, not extra weights or extra font families.

**Layout:** Generous page padding (`--page-pad`), max width `--content-max`, lots of negative space. Two breakpoints: `720px` and below for mobile stacking. Mobile should be designed, not a shrunk desktop.

**Motion:** CSS hover/focus only. Honor `prefers-reduced-motion`. The site must look correct with JavaScript disabled (today it has none).

**Images:** No stock photos. The home portrait is a labeled placeholder (`.photo-slot`). When a real image is added, give it proper `alt` text.

Avoid generic “AI template” looks: rounded card grids, glassmorphism, colorful backgrounds, icon soup, bouncing entrance animations.

## Accessibility and SEO (keep these)

- Semantic HTML and a sensible heading order
- Skip link, labeled nav, visible `:focus-visible` (red outline)
- Descriptive link text (not “click here”)
- Title, meta description, canonical, Open Graph + Twitter summary on every page
- `lang="en"` on `<html>` (change if the site language changes)

## Future (structure only — do not build now)

The file layout can later hold a blog, projects, photography, video, extra socials, or a newsletter. **Do not implement those until asked.**

## Decision rule

If HTML and CSS can do it, use HTML and CSS. Prefer the simple solution. The goal is a memorable personal site that creates curiosity and makes following Instagram the natural next step — not technical sophistication.
