# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## Project Overview

**cool-king-b564** is a static blog/personal website built with [Astro](https://astro.build/) and deployed to [Cloudflare Workers](https://workers.cloudflare.com/). It is based on the official Astro blog starter template, styled after Bear Blog, and optimized for Lighthouse 100/100 performance.

- **Live URL**: https://cool-king-b564.templates.workers.dev
- **Framework**: Astro 5.1.3
- **Deployment target**: Cloudflare Workers (via `@astrojs/cloudflare` adapter)
- **Language**: TypeScript (strict mode)
- **Content format**: Markdown (`.md`) and MDX (`.mdx`)

---

## Repository Structure

```
cool-king-b564/
├── public/                  # Static assets (images, fonts, favicon)
├── src/
│   ├── components/          # Reusable Astro components
│   │   ├── BaseHead.astro   # SEO metadata, font preloading
│   │   ├── Header.astro     # Site header with nav links
│   │   ├── Footer.astro     # Footer with social links
│   │   ├── HeaderLink.astro # Nav link with active state detection
│   │   └── FormattedDate.astro  # Locale-aware date formatting
│   ├── content/
│   │   └── blog/            # Blog post files (.md and .mdx)
│   ├── layouts/
│   │   └── BlogPost.astro   # Layout wrapper for blog posts
│   ├── pages/               # File-based routing
│   │   ├── index.astro      # Home page (/)
│   │   ├── about.astro      # About page (/about)
│   │   ├── blog/
│   │   │   ├── index.astro       # Blog listing (/blog)
│   │   │   └── [...slug].astro   # Individual posts (/blog/[slug])
│   │   └── rss.xml.js       # RSS feed (/rss.xml)
│   ├── styles/
│   │   └── global.css       # Global CSS (CSS variables, typography)
│   ├── consts.ts            # Site-wide constants (SITE_TITLE, SITE_DESCRIPTION)
│   ├── content.config.ts    # Content collection schema
│   └── env.d.ts             # Astro + Cloudflare Worker type declarations
├── astro.config.mjs         # Astro configuration (integrations, site URL)
├── tsconfig.json            # TypeScript configuration (strict, extends Astro strict)
├── wrangler.json            # Cloudflare Workers deployment configuration
└── worker-configuration.d.ts  # Auto-generated Worker env types
```

---

## Development Commands

| Command | Description |
|---|---|
| `npm run dev` | Start local dev server at `http://localhost:4321` |
| `npm run build` | Build production site to `./dist/` |
| `npm run preview` | Preview the production build locally |
| `npm run check` | Build + TypeScript check + Wrangler dry-run (pre-deploy validation) |
| `npm run deploy` | Build and deploy to Cloudflare Workers |
| `npm run types` | Generate Wrangler type definitions |
| `npm run astro` | Run arbitrary Astro CLI commands |

**Always run `npm run check` before deploying** — it runs the full build, `tsc`, and a Wrangler dry-run.

---

## Key Conventions

### Content Collections

Blog posts live in `src/content/blog/`. The schema is defined in `src/content.config.ts`:

```ts
// Required fields
title: z.string()
description: z.string()
pubDate: z.coerce.date()

// Optional fields
updatedDate: z.coerce.date().optional()
heroImage: z.string().optional()
```

**To add a new blog post**, create a `.md` or `.mdx` file in `src/content/blog/` with a valid frontmatter block:

```markdown
---
title: 'My New Post'
description: 'A short description of the post.'
pubDate: 'Jan 01 2025'
heroImage: '/blog-placeholder-1.jpg'
---

Post content here.
```

### Site Constants

Edit `src/consts.ts` to update the global site title and description used across all pages:

```ts
export const SITE_TITLE = 'Astro Blog';
export const SITE_DESCRIPTION = 'Welcome to my website!';
```

### Routing

Astro uses file-based routing. Pages under `src/pages/` map directly to URL paths. The `[...slug].astro` pattern handles dynamic routes for blog posts.

### Styling

- Global styles are in `src/styles/global.css`.
- Theming uses CSS custom properties: `--accent`, `--accent-dark`, `--black`, `--gray`, `--gray-light`, `--gray-dark`, `--gray-gradient`, `--box-shadow`.
- Responsive breakpoint: `720px`.
- Font: Atkinson (custom `.woff` files in `public/fonts/`).
- Avoid adding component-scoped styles unless necessary — prefer extending `global.css`.

### TypeScript

- Config extends Astro's strict preset (`"extends": "astro/tsconfigs/strict"`).
- Cloudflare Workers types are included via `@cloudflare/workers-types`.
- Do not disable `strictNullChecks` or add `any` casts without strong justification.

---

## Cloudflare Workers Deployment

Deployment is configured in `wrangler.json`:

- **Compatibility date**: `2024-11-01`
- **Node.js compat**: enabled via `nodejs_compat` flag
- **Assets**: served from `./dist` (Astro build output)
- **Source maps**: enabled
- **Observability**: enabled

The Cloudflare adapter is configured in `astro.config.mjs` with `platformProxy: { enabled: true }` for local dev access to Workers bindings.

---

## No Test Framework

There is no unit/integration test framework configured. Validation is done via:

1. `npm run check` — TypeScript type checking + build validation
2. Manual browser testing via `npm run dev` and `npm run preview`

If adding tests, Vitest is the recommended choice for Astro projects.

---

## Adding New Features

- **New page**: Add a `.astro` file under `src/pages/`.
- **New reusable UI**: Add a component to `src/components/`.
- **New layout**: Add to `src/layouts/`.
- **New static asset**: Place in `public/` — it will be served at the root path.
- **New content type**: Add a new collection in `src/content/` and register it in `src/content.config.ts`.

---

## SEO

`BaseHead.astro` handles all SEO metadata including:
- `<title>` and `<meta name="description">`
- OpenGraph (`og:title`, `og:description`, `og:image`)
- Twitter card metadata
- Canonical URLs
- Sitemap is auto-generated by `@astrojs/sitemap`.
- RSS feed is at `/rss.xml`.

Update the site URL in `astro.config.mjs` (`site: 'https://example.com'`) before deploying to production.
