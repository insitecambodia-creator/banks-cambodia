# Data Storage Recommendation (Phase 2 proposal)

Status: **recommendation, nothing implemented.** Read together with `data-model.md`.

## 1. What the decision has to satisfy

| Requirement | Why it matters here |
|---|---|
| Small, slowly changing dataset | A Cambodian bank directory is tens to low hundreds of institutions, not millions of rows. Branches/ATMs could later reach thousands. |
| SEO-critical, statically generated pages | Pages should be built from data at build time (or revalidated), not fetched client-side. The data source must never be a runtime dependency for crawlers. |
| Accuracy and provenance | Every claim needs a source and a date. Edits should be reviewable and reversible. |
| Non-developer editing | The owner currently works in WordPress. The day-to-day editing experience matters as much as the architecture. **This is the biggest open input; see §6.** |
| Schema validation | Typos in service codes or phone formats must fail loudly, not appear on a live page. |
| Build reliability | A third-party outage or API quota should not be able to break a deploy. |
| Room to grow | Reviews, user feedback, rate history, branch/ATM directories and an API are plausible later. |
| Low cost and low lock-in | Early-stage directory; avoid paying for or being trapped by infrastructure it doesn't need yet. |

## 2. Options compared

### A. Google Sheets (live source)

*Build reads the sheet through the Sheets API (or published CSV).*

- ➕ Best editing experience for non-developers; familiar, collaborative, no tooling to learn.
- ➕ Free; trivial to bulk-edit; easy to hand to an assistant to maintain.
- ➖ Flat tables fit this data badly: services-with-attributes, many phones per bank, branches and sources
  all become awkward wide sheets or many tabs held together by manual IDs.
- ➖ No real validation: anyone can type "Hom Loan" in a cell. Needs a validation layer anyway.
- ➖ No review/approval or meaningful history of who changed which claim and when. Poor for a site whose
  selling point is trust.
- ➖ Build-time fragility: API quotas, credentials, schema drift (someone renames a column) → broken or,
  worse, *silently wrong* deploys.
- ➖ Not a good long-term source of truth for reviews, feedback, rate history or an API.

### B. Local structured files in the repo (JSON/YAML, optionally CSV for import/export)

*One file per institution plus reference tables, validated with a schema (Zod) in CI and at build.*

- ➕ **Zero runtime dependency and zero cost.** Builds are deterministic; pages generate from files committed
  alongside the code.
- ➕ **Git gives provenance for free:** every change has an author, date and diff, can be reviewed in a pull
  request, and reverted. This lines up with a "last verified" trust model.
- ➕ Handles nested data naturally (services with attributes, multiple phones, hours) without lossy flattening.
- ➕ Strong validation: type-safe in TypeScript, CI fails on bad data.
- ➕ Fastest possible pages (no data fetch at request time), simplest Vercel setup.
- ➖ Editing requires either GitHub's web editor/pull requests or a small admin tool. Fine for a developer,
  a real hurdle for a non-technical editor unless mitigated (§5).
- ➖ Doesn't support user-generated data (reviews, feedback) or high-volume data without a database later.
- ➖ A content change requires a redeploy (minutes). Acceptable for this domain; pages are not real-time.

### C. Supabase / PostgreSQL

*Hosted Postgres with a table editor, auth, row-level security and an API.*

- ➕ Proper relational model and constraints; excellent for branches/ATMs at scale, reviews, rate history,
  moderation queues and an eventual public API.
- ➕ Built-in table editor and roles, so non-developers can edit with guard rails (though a spreadsheet-like UI is not
  as friendly as Sheets for bulk edits).
- ➕ Realtime/ISR revalidation possible; admin UI can be built on top later.
- ➖ More moving parts on day one: schema migrations, environments, backups, access policies, secrets.
- ➖ Build and runtime now depend on an external service. Needs care (cache at build, fail safe).
- ➖ Edits are less naturally reviewable/diffable than git unless you build audit logging.
- ➖ Overkill for ~100 mostly static records. The complexity is only repaid when there is genuinely
  relational, user-generated or high-volume data.

### D. Other options (considered briefly)

| Option | Verdict |
|---|---|
| **Airtable** | Spreadsheet-like editing *with* typed fields and linked records, a better editing UX than Sheets. But: paid at scale, API/rate limits and the same build-dependency risk as Sheets; lock-in. A reasonable "editor front-end" candidate, not a source of truth. |
| **Headless CMS (Sanity, Payload, Directus, Decap)** | Real editorial UI with schemas, drafts and roles. Sanity/Payload are strong; Decap/Tina give a CMS UI *over git files*, which would combine B's integrity with a friendlier editor. Adds a system to learn/run; evaluate if editing friction proves to be the blocker. |
| **SQLite / Turso** | Relational, tiny, can ship with the app or be edge-hosted. A good *later* step if we want SQL without running Postgres; not needed first. |
| **Notion** | Friendly, but poor API for structured, validated data; not recommended as a source of truth. |
| **Stay on WordPress as a headless backend** | Possible (WP REST/GraphQL + JetEngine fields), preserves the current editing workflow, but keeps the maintenance/security burden and plugin dependence you are moving away from, and ties the schema to JetEngine's. Worth keeping *only as the one-off import source*. |

## 3. Scorecard

1 = poor, 5 = excellent, for *this* project at *this* stage.

| Criterion | A. Sheets | B. Git files | C. Supabase |
|---|:-:|:-:|:-:|
| Non-developer editing | **5** | 2 → 4 with a front-end (§5) | 3 |
| Fits nested/relational data | 2 | 4 | **5** |
| Validation & data integrity | 2 | **5** | 4 |
| Provenance / audit trail | 1 | **5** | 3 |
| Build reliability / no runtime dependency | 2 | **5** | 3 |
| SEO and performance (static) | 4 | **5** | 4 |
| Cost and operational simplicity | 4 | **5** | 3 |
| Supports reviews/feedback/rates later | 1 | 2 | **5** |
| Lock-in risk (lower is better → higher score) | 4 | **5** | 3 |
| **Total** | 25 | **38** | 33 |

The scores are judgements, not measurements. The point is the shape: B wins on integrity and simplicity, C on future
capability, A on editing comfort.

## 4. Recommendation

**Start with B: validated, version-controlled structured files in the repository as the single source of
truth. Put a data-access layer between the site and the data. Migrate to C when a concrete trigger is hit.**

Why:

1. It optimises for what this site sells: **accuracy, provenance and speed**. Git history *is* the
   audit trail. "Last verified" can be backed by an actual commit and PR.
2. It removes build-time failure modes (no API keys, quotas or schema drift).
3. The dataset is small enough that a database adds cost and complexity without adding value yet.
4. It is cheap to leave. If all data access goes through a small `repository` module
   (`getInstitutions()`, `getInstitutionBySlug()`, `getServices()`, …), swapping files for Postgres changes
   that one module, not the pages. The Zod schema doubles as the Postgres table design.

### Triggers to migrate to Supabase/Postgres

Move when **any** of these becomes true, not before:

- You want to collect user-generated content (reviews, feedback, "report an error", bank claim requests).
- Branch/ATM data grows beyond what is reasonable to review as files (rough guide: thousands of records or
  frequent automated updates).
- Multiple non-technical editors need role-based access and an approval workflow that git can't give them.
- You want to expose a public API with filtering at scale.
- Rate history starts to need time-series queries.

Because of the repository layer, the migration is: write an importer from the JSON into Postgres, point the
repository at it, keep static generation with revalidation. The record shapes don't change.

## 5. Solving the editing problem (the real weak point of option B)

Don't pretend this away: editing JSON is not pleasant for most people. Mitigations, in order of effort:

1. **Spreadsheet as an *input*, not the source of truth (recommended default).** Maintain a Google Sheet
   (or CSV) per entity type, and run a script that validates it against the schema and writes the JSON files
   into a **pull request**. The sheet gives familiar editing; git still gives review, validation and history.
   Nothing reads the sheet at build time, so the failure modes of option A don't apply.
2. **Git-backed CMS UI (Decap/Tina/similar)** over the same JSON files. A friendly web form that commits to the
   repo. A bit more setup, but removes the spreadsheet round-trip.
3. **Direct edits via GitHub's web editor** for small corrections. Works today with no tooling, schema
   validation on the PR catches mistakes. Fine for a single technical owner.
4. **A small custom admin** later, if volume justifies it, and likely backed by Postgres by then.

The initial import also fits this flow: WordPress export → CSV → schema-validated JSON (see §7).

## 6. The one input that could change this recommendation

> **Who will edit the data, how often, and how comfortable are they with GitHub/spreadsheets?**

- *Just you, occasional updates, comfortable with GitHub or a spreadsheet →* recommendation stands, mitigation 1 or 3.
- *Several non-technical editors, frequent edits →* use mitigation 2 now, or choose **C** from the start and build the admin on it.
- *You plan reviews/feedback in the first six months →* start with **C** (or B with the repository layer
  and a firm date to migrate), because user-generated data is the strongest reason to need a database.

## 7. Initial data import (applies to any option)

Source: the existing WordPress/JetEngine records. Route, once the export exists:

1. Obtain a WordPress export (WXR) or direct export of the bank post type including post meta **[needs your file; see audit inputs]**.
2. Parse to a flat CSV: `wp_post_id`, `title`, `slug`, `url`, all custom-field columns, featured image URL.
3. Map columns → schema fields in a documented mapping table; leftover fields go to `extra`/`legacy.wp_meta`.
4. Validate with the schema; produce a report of missing required fields.
5. Treat all imported claims as `unknown`/`unverified` until re-checked. Old site content isn't evidence.
   Mark imported records `verification.status = "unverified"`.
6. Download and re-optimise logos; record `rights` as `unknown` until confirmed.
7. Populate `legacy.*` on every record so the redirect table can be generated.

## 8. Operational notes

- **Deploy flow:** commit/merge to `main` → Vercel builds → `generateStaticParams` yields all institution/service/location
  pages → sitemap regenerated. A data change is live in minutes. ISR (`revalidate`) is available if needed
  and is the natural bridge if the data later moves to a database.
- **Validation in CI:** schema validation, referential integrity, unique slugs, no `offered` claim without
  sources, staleness report ("12 profiles are overdue for verification").
- **Backups:** the git remote *is* the backup; a periodic export artifact is optional.
- **Secrets:** none required for option B. Options A and C introduce API keys and environment management.
- **Licensing/attribution:** keep `sources.json` honest; copying text verbatim from bank sites or regulator
  pages into descriptions is a legal and quality risk. Write original factual summaries.

## 9. Risks of the recommendation

| Risk | Mitigation |
|---|---|
| Editing friction causes data to go stale | Spreadsheet-to-PR flow; staleness report; automated "overdue" list; can switch to C. |
| Repo grows with images | Optimised logos only; large media in object storage later if needed. |
| Schema changes require migrating many files | Scripted codemods; schema versioned (`schema_version` in each file). |
| Perception that "files in a repo" is not a real CMS | It is an implementation detail; the editing surface (sheet/CMS UI) is what editors see. |
| Later move to Postgres is wasted work | Repository layer + Zod-as-source-of-truth keeps the move to one module and one importer. |

## 10. Decision needed from you

- [ ] Agree to B (git files) as the starting source of truth, **or** choose C now.
- [ ] Answer §6: who edits, how often, and comfort level.
- [ ] Confirm whether reviews/user feedback are planned within roughly six months.
- [ ] Share the WordPress export/bank data export so the import mapping can be written.
