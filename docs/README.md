# Cambodia Bank Directory rebuild: planning documents

Working branch: `claude/sweet-cerf-z4ldlw`. Nothing here is implemented yet; these are proposals.

| Phase | Document | Status |
|---|---|---|
| 1. Audit of the existing WordPress site | `audit.md` | **Blocked:** live site unreachable from the build environment; inputs incomplete (see below) |
| 2. Data model | [`data-model.md`](data-model.md) | Draft proposal |
| 2. Storage recommendation | [`data-storage.md`](data-storage.md) | Draft proposal, awaiting owner decision |
| 3. Information architecture | `information-architecture.md` | Not started (depends on audit) |
| 7. Migration table and plan | `migration-plan.md`, `redirects.csv` | Not started (depends on audit) |

## Audit inputs received (`audit/inputs/`)

| File | Contents |
|---|---|
| `post-sitemap.xml` | Rank Math posts sitemap: 14 article URLs at root level (`/slug/`) |
| `category-sitemap.xml` | 1 URL: `/category/uncategorized/` |

**Still needed:** the pages sitemap and the bank-listing (custom post type) sitemap from
`https://www.bank-cambodia.org/sitemap_index.xml`, a Search Console "Pages" export (clicks/impressions by URL),
and ideally a WordPress export. Until then no bank-profile URL has been inventoried, and no URL may be
removed or renamed.
