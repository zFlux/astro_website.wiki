# Plan — Astro Website

*Post-facto planning document derived from the existing astro_website implementation.*

---

## Goals

1. **Deliver a live personal site** — A single, authoritative web presence for Daniel Christo (CV, contact, branding) that can be shared and linked.
2. **Publish a blog** — Support writing in MDX with frontmatter; list posts and render individual articles with consistent layout and metadata.
3. **Showcase running history** — Present a curated table of races (date, name, distance, time) with short narrative context.
4. **Ship the Prioritization Grid** — Integrate the interactive prioritization tool (React) so visitors can rank items via pairwise comparisons.
5. **Keep the stack maintainable** — Use a static site generator (Astro), minimal client JS where needed, and content in the repo so the site is easy to update and deploy.

---

## Scope

### In scope

- Static site generation with Astro; no server runtime for core content.
- Home (about/CV), blog (index + post pages), Running page, Prioritization Grid page.
- Shared layout: header (navigation + social links), footer (copyright + social), and per-page metadata (title, description, OG/Twitter).
- Blog content via Astro content collection (MDX); race data and site copy from in-repo constants/models.
- Responsive, readable UI with a consistent visual system (e.g. CSS variables, typography).
- Build and preview via `astro build` and `astro preview`; deployment to a static host.

### Out of scope

- Backend services, APIs, or database.
- User accounts, auth, or commenting.
- CMS UI for editing content; edits are done in the repo.
- Internationalization or multi-language content.
- E-commerce, payments, or native apps.

### Assumptions

- Content and data are maintained in the repository (MDX files, `consts.ts`, models).
- The prioritization-grid package (React) is acceptable as an external dependency and is used only on the Prioritize page with client-side hydration.
- Production domain will replace `https://example.com` in config when going live.

---

## Timeline

*Inferred from the current structure; adjust for actual history or future work.*

| Phase | Target | Notes |
|-------|--------|--------|
| **Foundation** | — | Astro project, global styles, BaseHead, Header, Footer, Home page. |
| **Blog** | — | Content collection (blog), config and schema, blog index and dynamic `[...slug]` post pages, BlogPost layout. |
| **Running** | — | Running page, race data in consts/model, table UI. |
| **Prioritization** | — | Prioritize page, React integration, PrioritizationGrid (client:load), styling overrides. |
| **Ongoing** | — | New posts via new MDX files; data updates in consts/model; deploy on merge or schedule. |

---

## Risks / dependencies

- **External package (prioritization-grid):** The React component is pulled from GitHub (`zFlux/prioritization-grid`). Changes to that repo (e.g. breaking API or styles) could require updates on this site. Mitigation: pin version or fork if stability is critical.
- **Config placeholder:** `site: 'https://example.com'` in `astro.config.mjs` must be set to the real production URL for sitemap and canonical URLs to be correct.
- **RSS:** `@astrojs/rss` is in dependencies but not in the current Astro config; if RSS is desired, add the integration and a feed route.
