# Requirements — Astro Website

*Post-facto requirements document derived from the existing astro_website implementation.*

---

## Summary

**What we are building:** A personal website and CV for Daniel Christo that presents professional background, a blog, running race history, and an interactive prioritization tool. The site is static, content-driven, and maintainable from the repository.

**Why:** To have a single, professional presence on the web that showcases experience, shares writing, documents running achievements, and provides a reusable prioritization grid for personal or audience use.

---

## User stories / features

### Site identity and branding

- **As a** visitor, **I want** to see the site titled "Daniel Christo" with a clear tagline (CV and website) **so that** I know whose site this is and what to expect.
- **As a** visitor, **I want** consistent navigation (Home, Blog, Running) and optional access to the Prioritization Grid **so that** I can move between main sections easily.

### Home / About

- **As a** visitor, **I want** a dedicated home page that introduces Daniel Christo with a photo and narrative **so that** I can quickly understand his background and how to contact him.
- **As a** visitor, **I want** to see professional experience (e.g. Canadian Tire, Loblaws, Ontario Teachers’ Pension Plan, Thinkific) and a contact email **so that** I can assess fit and reach out.

### Blog

- **As a** visitor, **I want** a blog index that lists posts with title, hero image, and publication date **so that** I can browse and choose what to read.
- **As a** visitor, **I want** to open individual blog posts with readable typography, optional hero image, and optional “last updated” date **so that** I get a clear, article-style experience.
- **As the** site owner, **I want** to author posts in MDX with frontmatter (title, description, dates, hero image) **so that** I can write in a familiar format and control metadata without touching code.

### Running

- **As a** visitor, **I want** a “Running” section that explains Daniel’s running background **so that** I get context before viewing data.
- **As a** visitor, **I want** a table of races with date, race name, distance (km), and time **so that** I can see his race history at a glance.

### Prioritization Grid

- **As a** visitor, **I want** a page that explains how to use the prioritization grid (list items, compare in grid, see ranked results) **so that** I can use the tool without prior knowledge.
- **As a** visitor, **I want** an interactive grid where I can add items, make pairwise choices, and see a prioritized list update **so that** I can rank options without external tools.

### Technical and UX

- **As a** visitor, **I want** responsive layout and readable typography **so that** the site works on different devices.
- **As a** visitor, **I want** social links (e.g. LinkedIn, GitHub) in header and/or footer **so that** I can find more profiles.
- **As the** site owner, **I want** the site to be static and build from the repo **so that** hosting is simple and content is version-controlled.

---

## Acceptance criteria

- [ ] **Home:** Home page renders at `/` with about-me content, image, and contact email; uses shared layout (header, footer).
- [ ] **Blog index:** `/blog/` lists all blog posts from the content collection, newest first; each entry shows title, hero image, and publication date and links to the post.
- [ ] **Blog post:** Each post has a URL like `/blog/<slug>/`; page shows title, optional hero image, optional pub/updated dates, and MDX body in a readable layout.
- [ ] **Running:** `/running` shows intro copy and a table of races (date, race, km, time) from a single source of truth (e.g. `consts` / model).
- [ ] **Prioritization:** `/prioritize` shows short instructions and a working Prioritization Grid (add items, compare, see prioritized list).
- [ ] **Layout:** All main pages use the same header (site title + nav + social) and footer (copyright + social); metadata (title, description, OG/Twitter) is set per page.
- [ ] **Content:** Blog content is driven by the `blog` content collection; adding a new MDX file (with required frontmatter) creates a new post without code changes.
- [ ] **Build:** Site builds successfully with `astro build`; no runtime backend required.

---

## Out of scope

- User accounts, authentication, or comments.
- Server-side APIs or database; all data is static or from content collection / in-repo data.
- Multi-language or i18n.
- E-commerce or payments.
- Native mobile app; the site is web-only (responsive).
- Editing content through a CMS UI; content is edited in the repo (MDX + data files).

---

## Open questions / assumptions

- **Assumption:** The “Blog” nav item may point to the blog index (`/blog/`) or to a specific post; current implementation may use a single-post link—confirm desired behavior.
- **Assumption:** Prioritization Grid state is client-only; no persistence of items or results is required.
- **Assumption:** `astro.config` has `site: 'https://example.com'`; replace with production URL when deploying.
- **Open:** Whether RSS (dependency present) should be enabled and linked from the site.
- **Open:** Whether the Prioritization Grid page should be linked from the main nav or only via direct URL.
