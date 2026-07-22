# Structured data (JSON-LD) reference

Structured data is where rich results (star ratings, FAQ dropdowns, sitelinks, breadcrumbs) and
AI-engine citations are won. Google recommends JSON-LD in a `<script type="application/ld+json">`
over microdata/RDFa. It must be present in the **raw HTML** — JSON-LD injected only after client
JS runs is invisible to most crawlers (see the rendering test in SKILL.md).

## How to audit it

1. **Find it.** Grep the raw HTML of each page type for `application/ld+json`. Missing entirely on
   a content site is a real gap; missing on one page type (e.g. blog posts have no `Article`) is a
   targeted finding.
2. **Validate structure.** Each block needs `@context: "https://schema.org"` and a `@type`. Parse
   the JSON — a syntax error voids the whole block silently.
3. **Match visible content.** Every structured value must correspond to content actually on the
   page. Google issues manual actions for structured data that describes things users can't see
   (e.g. FAQ markup with no visible FAQ, ratings that appear nowhere).
4. **No fabricated trust signals.** Never `aggregateRating`, `review`, or `ratingValue` without
   real, on-page, user-generated reviews. Fake ratings are a policy violation and get penalized.
   If the user has no reviews yet, the correct move is to omit the property — not to invent one.
5. **Check required properties** for each type (below). Missing required fields → no rich result.

## Common types and their required/high-value properties

- **Organization** (home page): `name`, `url`, `logo`. Add `sameAs` (social profiles), `founder`,
  `contactPoint` when available. Establishes the brand entity.
- **WebSite** (home page): `name`, `url`. Add `potentialAction` → `SearchAction` for a sitelinks
  search box.
- **Article / BlogPosting** (blog/news): `headline`, `image`, `datePublished`, `author` (with
  `@type` Person/Organization and `name`), `publisher`. `dateModified` helps freshness. `image` is
  frequently omitted and it matters — add it.
- **BreadcrumbList**: an `itemListElement` array of `ListItem` with `position`, `name`, `item`.
  Produces the breadcrumb trail in results and helps AI understand site structure.
- **FAQPage**: `mainEntity` array of `Question` → `acceptedAnswer` (`Answer`). The Q&A must be
  visible on the page. Strong for both rich results and AEO — AI engines lift these directly.
- **Product**: `name`, `image`, `description`, `offers` (`Offer` with `price`, `priceCurrency`,
  `availability`). Add `aggregateRating`/`review` **only** with real reviews.
- **SoftwareApplication / MobileApplication** (apps): `name`, `applicationCategory`,
  `operatingSystem`, `offers`. `aggregateRating` only when real ratings exist.
- **LocalBusiness** (physical/local): `name`, `address` (`PostalAddress`), `telephone`,
  `openingHours`, `geo`. Critical for local pack ranking.

## Reporting structured-data findings

- Missing schema on a page type that supports a rich result → opportunity, sized by traffic value.
- Present but invalid (syntax, wrong type, missing required field) → it's silently doing nothing;
  fix or remove.
- Values not matching visible content or fabricated trust signals → risk of manual action; flag
  as higher priority than a mere omission.
- Always recommend validating final markup with Google's Rich Results Test and the Schema.org
  validator before shipping.
