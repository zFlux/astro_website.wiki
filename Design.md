# Design — Astro Website

*Post-facto design document derived from the existing astro_website implementation.*

---

## Overview

The astro_website is a static personal site built with **Astro 5**. It combines content-driven pages (blog via MDX), data-driven pages (running races from in-repo data), and one interactive page (Prioritization Grid) implemented as a React island. The design prioritizes minimal client JavaScript, shared layout and metadata, and a single source of truth for content and copy.

---

## Architecture

### High-level structure

```
astro_website/
├── src/
│   ├── components/     # Reusable UI (Header, Footer, BaseHead, HeaderLink, FormattedDate)
│   ├── content/        # Content collections
│   │   ├── config.ts   # Blog collection + schema
│   │   └── blog/       # MDX posts
│   ├── layouts/        # BlogPost layout (used by home and blog posts)
│   ├── models/         # TypeScript types (e.g. Daniel, Race, Link, Skill)
│   ├── pages/          # Routes: index, blog/*, running, prioritize
│   └── styles/         # global.css (variables, typography, base styles)
├── astro.config.mjs    # Astro + MDX, sitemap, React
└── package.json
```

### Data flow

- **Blog:** Content is loaded via `getCollection('blog')` and `getStaticPaths`; frontmatter is validated by the collection schema. No runtime data fetch.
- **Running:** Race data lives in `src/consts.ts` as part of the `DANIEL` object; the Running page reads it and renders a table.
- **Prioritization Grid:** State is entirely client-side in the React component; no persistence or server round-trips.
- **Metadata:** Each page passes `title` and `description` into `BaseHead`; optional `image` for OG/Twitter. Canonical URL is derived from `Astro.url` and `Astro.site`.

### Component boundaries

| Layer | Role | Examples |
|-------|------|----------|
| **Pages** | Route entry, data loading, composition | `index.astro`, `blog/index.astro`, `blog/[...slug].astro`, `running.astro`, `prioritize.astro` |
| **Layouts** | Shared structure for a class of pages | `BlogPost.astro` (header, footer, hero, prose, slot for content) |
| **Components** | Reusable UI and metadata | `Header`, `Footer`, `BaseHead`, `HeaderLink`, `FormattedDate` |
| **Islands** | Client-hydrated interactivity | `PrioritizationGrid` (React, `client:load`) |

---

## Key decisions

1. **Astro for static + islands** — Most pages are static HTML; React is used only where needed (Prioritization Grid), keeping JS payload small.
2. **MDX for blog** — Authoring in MDX with frontmatter gives flexibility and type-safe metadata via the content collection schema.
3. **Single layout for “article” pages** — Home and blog posts both use `BlogPost.astro` for consistent hero, title, and prose area; home reuses it with custom body content.
4. **Global data in consts + models** — Site copy, links, and race data live in `consts.ts` and typed with `src/models/daniel.model.ts` (and related models) for a single source of truth and type safety.
5. **CSS variables and global styles** — `global.css` defines theme variables (e.g. `--accent`, `--black`, `--gray`, `--box-shadow`) and base typography (Bear Blog–inspired). Page- and component-level styles extend or override as needed.
6. **Prioritization Grid as external package** — The grid is a separate React package (`prioritization-grid` from GitHub); the site imports the component and its SCSS and applies overrides so it fits the site’s look and layout.

---

## Specs

### Blog content collection

- **Collection name:** `blog`
- **Loader:** `glob({ pattern: '**/*.{md,mdx}', base: './src/content/blog' })`
- **Schema (frontmatter):**
  - `title` (string, required)
  - `description` (string, required)
  - `pubDate` (date, optional, coerced)
  - `updatedDate` (date, optional, coerced)
  - `heroImage` (string, optional)

### Routes

| Path | Source | Notes |
|------|--------|--------|
| `/` | `src/pages/index.astro` | Home / About; uses BlogPost layout. |
| `/blog/` | `src/pages/blog/index.astro` | Blog index; `getCollection('blog')`, sorted by `pubDate` desc. |
| `/blog/[slug]/` | `src/pages/blog/[...slug].astro` | One static path per post; `getStaticPaths` from collection; `render(post)` for MDX. |
| `/running` | `src/pages/running.astro` | Running intro + table from `DANIEL.races`. |
| `/prioritize` | `src/pages/prioritize.astro` | Instructions + `<PrioritizationGrid client:load />`. |

### Layout contract: BlogPost

- **Props (from `CollectionEntry<'blog'>['data']` or equivalent):** `title`, `description`, `pubDate?`, `updatedDate?`, `heroImage?`
- **Slot:** Main body (HTML for home, `<Content />` for blog posts).
- **Renders:** BaseHead, Header, main with hero image (if any), title, dates, horizontal rule, and slot inside a prose container; Footer.

### BaseHead

- **Props:** `title`, `description`, `image?` (default `/blog-placeholder-1.jpg`)
- **Emits:** charset, viewport, favicon, generator, font preloads (Atkinson), canonical URL, title, description, Open Graph and Twitter meta tags.

### Daniel model (summary)

- **Used for:** Global site data (name, email, resume, links, races, skills, aboutMeParagraphs, etc.).
- **Races:** Array of `{ date, race, km, time }`.
- **Links:** Array of `{ link, image, label, altText }` for social/nav.

---

## Implementation notes

- **Blog post URLs:** Use trailing slash (e.g. `/blog/simplicity-complexity/`); links in blog index use `post.id` as slug.
- **Header nav:** Currently links to Home, Blog (check whether this should be `/blog/` or a specific post), and Running; Prioritize is not in the nav—add if desired.
- **Prioritization Grid styling:** Multiple SCSS entry points from the package are imported; page-level `is:global` styles override headings and layout so the grid matches the rest of the site.
- **Sitemap:** Enabled via `@astrojs/sitemap` in config; set `site` in config to production URL for correct URLs.
- **RSS:** Not wired in config; add `@astrojs/rss` integration and a feed route if a feed is required.
