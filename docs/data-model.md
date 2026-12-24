# Bank Data Model (Phase 2 proposal)

Status: **proposal, not implemented.** Written before the live-site audit is complete, so anything that
depends on what the current WordPress/JetEngine bank records contain is flagged **[confirm after audit]**.

## 1. Design principles

1. **Banks are data, not pages.** No bank is hard-coded in a component. Every bank page, card,
   comparison row, service page and location page is rendered from the records described here.
2. **"Unknown" is not "No".** A directory that says a bank does *not* offer a product when we simply
   haven't checked is worse than one that says nothing. Every service claim is tri-state
   (`offered` / `not_offered` / `unknown`) and carries its own source and verification date.
3. **Provenance on claims, not just on pages.** A bank has one "last verified" date, but individual
   claims (offers home loans, has a KHQR-enabled app) go stale at different rates. Claims point at a source.
4. **Controlled vocabularies.** Service types, bank types, locations and currencies are small reference
   tables referenced by ID. Adding "student loans" later is a new row, not a code change.
5. **Stable IDs, mutable slugs.** URLs change; IDs don't. Slug history is stored so old URLs can always be
   redirected (see the Phase 7 migration plan).
6. **Extensible by design.** Entities have an `extra` bag for fields we haven't promoted to the schema yet.
   Promote a field only when a page or filter actually uses it.
7. **Neutral and attributable.** Descriptions are factual. Nothing in the model rewards or ranks
   banks commercially; "verified" means *details checked against a named source*, never *endorsed*.
8. **Start small.** Phase 1 data is institution-level plus head office. Branch and ATM entities are
   specified now so the schema doesn't need rework, but are *not* populated until there is a reliable source.

## 2. Entity overview

```
Institution (bank) ──< InstitutionService >── ServiceType
      │  │                    │
      │  │                    └── Source (provenance, many per claim)
      │  ├──< Branch ──── Location
      │  ├──< Atm    ──── Location
      │  ├──< Media (logo, photos)
      │  └──< ContentLink >── Guide (editorial, MDX)
      │
      └── Verification (embedded)  ·  Legacy (embedded)  ·  Seo (embedded)

Location (self-referencing tree: country > province > district > commune)
Redirect (legacy URL → current entity), RateObservation (future), Review (future)
```

I use **Institution** as the entity name rather than "Bank" because Cambodian directories typically need to
list more than commercial banks (see `institution_type` below). The public URL still says `/banks/`.

## 3. Institution (the primary entity)

### 3.1 Core fields

| Field | Type | Req | Notes |
|---|---|---|---|
| `id` | string | ✔ | Stable, never reused. Format `inst_<ulid>` or `inst_<short-name>` (e.g. `inst_acleda`). |
| `slug` | string | ✔ | URL segment. Lowercase, hyphenated, unique. Changes go to `slug_history`. |
| `slug_history` | string[] | | Previous slugs; each generates a 301 to the current URL. |
| `name` | `{ en: string, km?: string }` | ✔ | Official registered name, as licensed. |
| `short_name` | string | | Commonly used name/abbreviation (e.g. "ACLEDA"). |
| `trading_names` | string[] | | Former names, brand names. Supports search and avoids duplicate listings after mergers/renames. |
| `institution_type` | enum | ✔ | See §3.2. |
| `status` | enum | ✔ | `operating` · `suspended` · `in_liquidation` · `merged` · `closed` · `unknown`. |
| `merged_into` | `inst_id` | | When `status = merged`; drives a redirect and a notice on the old profile. |
| `ownership` | object | | See §3.3. |
| `year_established` | number | | Year the institution began operating in Cambodia. |
| `licence` | object | | `{ regulator: "NBC", licence_type, licence_date?, licence_number?, source_id }`. Only fill from a primary source. |
| `identifiers` | object | | `{ swift_bic?, nbc_code?, bakong_participant_code?, registration_number?, tax_id? }`. All optional. **[confirm which codes are publicly documented and which matter for users]** |
| `description_short` | string ≤ 200 chars | ✔ | Factual, plain. Also the card blurb and default meta-description input. |
| `description_full` | markdown | | Long-form profile text. Human-written or human-edited. |
| `contact` | object | | See §3.4. |
| `head_office` | `Address` | | See §3.5. |
| `opening_hours` | `OpeningHours[]` | | Head office / typical branch hours; see §3.6. |
| `network` | object | | `{ branch_count?, atm_count?, provinces_served?, as_of, source_id }`. Aggregate counts until Branch/ATM tables exist. |
| `media` | `Media[]` | | Logo + other images; see §3.7. |
| `verification` | object | ✔ | See §4. |
| `legacy` | object | | Link to the existing WordPress record; see §3.8. |
| `seo` | object | | Overrides only; see §3.9. |
| `extra` | record | | Unpromoted fields. |
| `created_at`, `updated_at` | ISO 8601 | ✔ | |

### 3.2 `institution_type`

Starting vocabulary (final list to be checked against the National Bank of Cambodia's published
categories **[confirm]**):

- `commercial_bank`
- `specialised_bank`
- `microfinance_deposit_taking` (MDI)
- `microfinance` (MFI)
- `rural_credit`
- `leasing`
- `payment_service_provider`
- `foreign_bank_branch` / `representative_office` (rare; keep for completeness)

Decision to make: should the directory list only commercial/specialised banks, or MDIs/MFIs/PSPs too?
**Recommendation:** model them all from day one (a field, not a separate table), but let the site launch
with the categories that match what the current site already lists **[confirm after audit]**, and use
`institution_type` as a first-class filter and index page source later.

### 3.3 `ownership`

```ts
ownership: {
  origin: "local" | "foreign_subsidiary" | "joint_venture" | "state_owned" | "unknown";
  parent_group?: string;            // e.g. regional banking group, if applicable
  headquarters_country?: string;    // ISO 3166-1 alpha-2
  listed?: { exchange: string; ticker?: string };
  source_id?: string;
}
```

### 3.4 `contact`

```ts
contact: {
  website?: string;                 // canonical URL; checked for reachability
  phones: { number: string; label: "general" | "hotline" | "card_services" | "foreign_clients" | "other";
            hours?: string; whatsapp?: boolean; telegram?: boolean }[];   // E.164
  emails: { address: string; label: "general" | "support" | "media" | "other" }[];
  social?: { facebook?: string; linkedin?: string; telegram?: string; youtube?: string; x?: string };
  languages_supported?: ("en" | "km" | "zh" | "ko" | "ja" | "th" | "vi" | "fr")[];
}
```

Phone numbers are stored in E.164 and formatted at render time. Multiple labelled numbers matter in
practice (head office switchboard vs 24h card hotline).

### 3.5 `Address` (shared by head office, branch, ATM)

```ts
Address: {
  street?: string; commune?: string; district?: string;
  location_id: string;              // reference to Location (province/district) – drives location pages
  postal_code?: string;
  display: { en: string; km?: string };    // as it should appear on the page
  geo?: { lat: number; lng: number; precision: "rooftop" | "approximate"; source_id?: string };
  google_maps_url?: string;         // link-out only. Do not hot-link Google data we don't hold rights to.
}
```

Coordinates are stored as numbers so we can render any map provider, compute "near me" later, and emit
`geo` in structured data. The embed is a presentation concern, not a stored field.

### 3.6 `opening_hours`

```ts
OpeningHours: {
  applies_to: "head_office" | "typical_branch" | "atm_lobby" | "call_centre";
  weekly: { day: "mon"|"tue"|"wed"|"thu"|"fri"|"sat"|"sun"; opens: "HH:mm"; closes: "HH:mm" }[];
  notes?: string;                   // "Closed on national holidays"
  as_of?: string;                   // ISO date
}
```

### 3.7 `Media`

```ts
Media: {
  id: string; kind: "logo" | "logo_mark" | "photo" | "screenshot";
  file: string;                     // path under /public or object-storage key
  alt: { en: string; km?: string };
  width: number; height: number;
  background?: "light" | "dark" | "transparent";
  source_id?: string;               // where it came from
  rights?: "official_brand_asset" | "own_work" | "licensed" | "unknown";
}
```

Logos are brand assets; record `rights`, keep original and a tidy SVG/PNG, and let Next/Image generate
responsive sizes. Existing logos on the live site are inventoried in the audit **[confirm after audit]**.

### 3.8 `legacy` (migration support)

```ts
legacy: {
  wp_post_id?: number;
  wp_post_type?: string;            // e.g. the JetEngine custom post type
  wp_url?: string;                  // exact current public URL
  wp_slug?: string;
  wp_meta?: Record<string, unknown>;// raw JetEngine meta, kept for reference during import
  redirects_from?: string[];        // additional old URLs known to map here
}
```

Every institution that exists on the current site gets this block, which is what lets the migration table
(Phase 7) be generated rather than hand-written.

### 3.9 `seo` (overrides only)

Titles and meta descriptions are generated from templates + data. This block exists only for deliberate
overrides: `title?`, `meta_description?`, `canonical?`, `og_image?`, `noindex?`. The *indexability*
decision is mostly computed from completeness, not stored (§7).

## 4. Verification model

Verification applies at two levels.

**Institution level (the badge users see):**

```ts
verification: {
  status: "unverified" | "source_checked" | "verified" | "stale" | "disputed";
  last_verified_at?: string;        // ISO date; shown on the page
  next_review_due?: string;
  method?: ("official_website" | "regulator_register" | "phone_call" | "email_confirmation" | "bank_submitted" | "in_branch_visit")[];
  verified_by?: string;             // editor id/name, internal
  notes?: string;                   // internal
}
```

- `status` is **editor-set** except `stale`, which is **computed**: `verified` older than the staleness
  window (proposal: 12 months) is displayed as "Last checked <date>" with no green badge.
- Badge copy must be defined once and shown on every profile: *"Verified"* means key details were checked
  against the sources listed on the page on the date shown. It is not an endorsement or a rating.
  This wording is part of keeping the site neutral and defensible.
- `bank_submitted` is a weaker method than checking independent sources; display it as such.

**Claim level** (on each service claim, §5.3): `verified_at` + `source_ids`. A bank can be "verified" while
an individual service claim is still `unknown`.

## 5. Services

### 5.1 `ServiceType` (reference table)

```ts
ServiceType: {
  code: string;                     // stable, snake_case: "home_loan"
  group: "segment" | "account" | "card" | "loan" | "payment" | "digital" | "audience" | "other";
  label: { en: string; km?: string };
  description?: string;
  slug: string;                     // for /services/<slug>/
  attributes: AttributeDef[];       // typed attributes a claim of this type may carry
  landing_page: boolean;            // whether a /services/<slug>/ page is eligible at all (see IA doc)
  sort: number;
}

AttributeDef: {
  key: string; label: string;
  type: "boolean" | "number" | "string" | "enum" | "multi_enum" | "money" | "percent" | "url" | "date";
  options?: string[]; unit?: string;
  filterable?: boolean;             // may appear as a UI filter
  comparable?: boolean;             // may appear as a row in comparisons
}
```

### 5.2 Starting vocabulary

Everything in your brief maps to a row; the group is just for organisation and UI.

| Group | Codes |
|---|---|
| segment | `personal_banking`, `business_banking`, `corporate_banking` |
| account | `savings_account`, `current_account`, `fixed_deposit`, `foreign_currency_account` |
| card | `credit_card`, `debit_card`, (later) `prepaid_card` |
| loan | `home_loan`, `personal_loan`, `car_loan`, `sme_loan`, `business_loan` |
| payment | `international_transfer`, `domestic_transfer`, `qr_payments` |
| digital | `mobile_banking`, `internet_banking` |
| audience | `foreigner_friendly` (see note) |
| other (reserved) | `trade_finance`, `safe_deposit_box`, `fx_exchange`, `remittance`, `student_loan`, `agricultural_loan`, `islamic_banking`… |

Notes:

- `foreigner_friendly` is the least objective item. Don't store it as a single boolean badge. Model it as a
  service type with *checkable* attributes, and derive the public label from them:
  `non_resident_account_opening` (yes/no/conditional), `documents_required` (multi_enum: passport, visa,
  proof_of_address, employer_letter, …), `english_support`, `remote_opening`, `minimum_visa_validity`.
  A bank is listed on a "banks suitable for foreigners" page only when those are populated from a source.
- `qr_payments` has attributes such as `khqr_supported`, `bakong_participant`, `merchant_qr`.
- `foreign_currency_account` has `currencies` (ISO 4217 multi_enum).

### 5.3 `InstitutionService` (the claim)

```ts
InstitutionService: {
  institution_id: string;
  service_code: string;
  availability: "offered" | "not_offered" | "unknown" | "discontinued";
  segment?: ("personal" | "business" | "corporate")[];   // who it's for
  attributes: Record<string, unknown>;     // validated against ServiceType.attributes
  products?: ProductRef[];                 // optional named products (below)
  source_ids: string[];
  verified_at?: string;
  notes?: string;                          // public, factual only
}
```

Optional `products` lets a claim point to named products (e.g. a specific savings account) *without* making
product-level data mandatory. A separate `Product` table is reserved for the later "financial product
comparison" feature and is not part of the first build. **Interest rates and fees are deliberately excluded
from claims.** They change often and carry accuracy risk; they belong in a dated `RateObservation` entity (§8).

## 6. Locations, branches, ATMs

### 6.1 `Location`

```ts
Location: {
  id: string; slug: string;
  level: "country" | "province" | "district" | "commune";
  name: { en: string; km?: string };
  parent_id?: string;
  codes?: { ncdd?: string; iso_3166_2?: string };   // [confirm availability]
  geo?: { lat: number; lng: number };
  population_note?: string;                          // optional editorial context
}
```

Cambodia's first-level divisions are the capital (Phnom Penh) and the provinces. Siem Reap, Sihanoukville
(Preah Sihanouk), Battambang, Kampot etc. are provinces; "Siem Reap" as a *search term* may refer to the
province or the city, so `Location` also supports a `city` level if needed and `aliases` for search:

```ts
aliases?: string[]    // "Sihanoukville" ↔ "Preah Sihanouk", "Krong Siem Reap" ↔ "Siem Reap"
```

### 6.2 `Branch` and `Atm` (specified now, populated later)

```ts
Branch: {
  id: string; institution_id: string; name: { en: string; km?: string };
  branch_type: "head_office" | "branch" | "sub_branch" | "service_centre" | "agent" | "business_centre";
  address: Address; phone?: string; opening_hours?: OpeningHours[];
  services_available?: string[];            // subset of service_codes; absent = assume institution-level
  status: "open" | "closed" | "temporarily_closed" | "unknown";
  source_id?: string; verified_at?: string;
}

Atm: {
  id: string; institution_id: string; network?: string;
  address: Address; open_24h?: boolean;
  dispenses: ("USD" | "KHR")[]; accepts_deposits?: boolean; accessible?: boolean;
  status: "in_service" | "out_of_service" | "unknown";
  source_id?: string; verified_at?: string;
}
```

Presence in a province comes from `Branch`/`Atm` rows once they exist. Until then, `network.provinces_served` is a
hand-maintained list with a source; the location pages only claim what that data supports.

## 7. Derived values and the indexation gate

These are **computed at build time** and never hand-edited:

- `completeness_score` (0–100): weighted presence of required/valuable fields (description, contact, address,
  at least N service claims that are not `unknown`, logo, recent verification).
- `is_publishable`: has the required core fields. Below this the bank has no public page.
- `is_indexable`: publishable **and** above a completeness threshold **and** `seo.noindex` not set.
  Below the threshold the page still exists for users but is `noindex, follow` and omitted from the sitemap.
- Service and location listing pages are indexable only if enough institutions have *source-backed* data
  for them (threshold proposed in the IA document). This is the mechanism that prevents the thin-page
  problem you called out.
- `related_institutions`: computed from shared `institution_type` + overlapping offered services +
  shared locations, not hand-curated.
- `service_counts` and `province_counts` for facets and empty-state decisions.

## 8. Reserved entities (not built now)

Listed so today's choices don't block them.

| Future feature | Entity | Notes |
|---|---|---|
| Interest-rate info | `RateObservation { institution_id, service_code, product_ref?, currency, tenor?, rate, effective_date, observed_at, source_id }` | Always dated and sourced; never a bare "rate" field on a bank. |
| Financial product comparison | `Product { id, institution_id, service_code, name, attributes, active_from/to }` | `InstitutionService.products` already has the hook. |
| Reviews / user feedback | `Review`, `FeedbackReport` | Needs a database (see storage doc); moderation required. Don't emit review structured data without genuine first-party reviews. |
| Verified listings / claims | `ListingClaim { institution_id, claimant, status }` | Bank-submitted corrections go through the same verification pipeline. |
| API / data feeds | none | A read-only API over the same validated data; versioned schema. |
| Multi-language | `{ en, km }` pattern is already used for names/labels | Khmer UI can be added without a data migration. |

## 9. Provenance: `Source`

```ts
Source: {
  id: string;
  kind: "official_website" | "regulator" | "annual_report" | "press_release" | "phone_call" | "email" | "bank_submission" | "other";
  url?: string; title?: string;
  accessed_at: string;          // when we looked
  archived_url?: string;        // Wayback/permalink, where possible
  notes?: string;
}
```

Sources are rows, referenced by ID, so one annual report can back many claims, and a source going 404
is something we can query for rather than discover.

## 10. File layout (if the recommended storage option is adopted)

```
data/
  institutions/
    acleda-bank.json            # one file per institution, slug = filename (human-reviewable diffs)
    ...
  reference/
    service-types.json
    locations.json
    institution-types.json
    sources.json
  branches/                     # empty until a reliable source exists
  atms/
  redirects/
    legacy-redirects.json       # generated from the migration table
schema/
  institution.schema.ts         # Zod; the single source of truth for types AND validation
```

Validation runs in CI and at build: unknown service codes, bad phone formats, broken `location_id`
references, duplicate slugs, claims without sources, or an `offered` claim with unsupported attributes
fail the build rather than ship.

## 11. Illustrative record (format only: **not real bank data**)

```json
{
  "id": "inst_example_bank",
  "slug": "example-bank",
  "slug_history": [],
  "name": { "en": "Example Bank Plc." },
  "short_name": "Example Bank",
  "institution_type": "commercial_bank",
  "status": "operating",
  "ownership": { "origin": "local" },
  "year_established": 2000,
  "identifiers": { "swift_bic": "EXAMKHPP" },
  "description_short": "Placeholder description. Replace with a factual, sourced summary.",
  "contact": {
    "website": "https://example.invalid",
    "phones": [{ "number": "+85500000000", "label": "general" }],
    "emails": [],
    "languages_supported": ["en", "km"]
  },
  "head_office": {
    "location_id": "loc_phnom_penh",
    "display": { "en": "Placeholder address, Phnom Penh" },
    "geo": { "lat": 11.5564, "lng": 104.9282, "precision": "approximate" }
  },
  "network": { "branch_count": null, "atm_count": null, "as_of": "2026-01-01", "source_id": "src_example" },
  "services": [
    { "service_code": "savings_account", "availability": "offered", "attributes": { "currencies": ["USD", "KHR"] },
      "source_ids": ["src_example"], "verified_at": "2026-01-01" },
    { "service_code": "home_loan", "availability": "unknown", "attributes": {}, "source_ids": [] }
  ],
  "verification": { "status": "source_checked", "last_verified_at": "2026-01-01", "method": ["official_website"] },
  "legacy": { "wp_post_id": 123, "wp_url": "https://www.bank-cambodia.org/example-old-url/" },
  "created_at": "2026-01-01T00:00:00Z",
  "updated_at": "2026-01-01T00:00:00Z"
}
```

## 12. schema.org mapping (for Phase 6, noted here so fields line up)

| Data | schema.org |
|---|---|
| Institution page | `BankOrCreditUnion` (a `FinancialService`/`LocalBusiness` subtype): `name`, `url`, `logo`, `telephone`, `address` (`PostalAddress`), `geo`, `openingHoursSpecification`, `sameAs` |
| Breadcrumbs | `BreadcrumbList` |
| Directory/list pages | `CollectionPage` + `ItemList` |
| Guides | `Article` with real `datePublished`/`dateModified` |
| Site | `Organization` + `WebSite` (do **not** add a `SearchAction` unless site search is real) |

Not emitted: `AggregateRating`/`Review` (no first-party reviews), product `offers` with prices/rates (not held
as verified data), anything that implies endorsement. Structured data is generated from the same fields users
see on the page, so it cannot drift from visible content.

## 13. Open questions for you

1. **Scope of "institution":** commercial banks only, or MDIs/MFIs/PSPs as well? (Recommendation in §3.2.)
2. **Editor workflow:** who maintains the data and how often? This decides the storage recommendation (see `data-storage.md`).
3. **Khmer content:** is a Khmer version in scope soon? The schema supports it; the routing doesn't need to yet.
4. **Logos:** do you hold the right to use the current logo files, or were they taken from bank sites? Needed for the `rights` field.
5. **Existing JetEngine fields:** which custom fields exist on the current bank records? **[confirm after audit]**; they should map onto §3 and anything left over goes in `extra` or `legacy.wp_meta`.
