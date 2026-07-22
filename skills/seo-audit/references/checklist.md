# SEO + AEO check categories

Work through each category against the actual site. For every check, the deliverable is *what you
observed here* plus evidence — not a definition. Skip checks that don't apply and say why.

## 1. Indexability (can crawlers reach and keep the page?)

The highest-leverage category — a page that can't be indexed can't rank no matter how good it is.

- `robots.txt` exists, parses, and doesn't accidentally `Disallow: /` the whole site or block CSS/JS
  needed for rendering. Confirm it points to the sitemap.
- `<meta name="robots">` — no stray `noindex` on pages that should rank (a `noindex` shipped in a
  shared layout silently deindexes everything; check the raw HTML, not just source).
- Canonical tags resolve to the page's own absolute URL (not the homepage, not a staging domain,
  not `http` when the site is `https`). See the canonical trap in SKILL.md Step 1.
- HTTP status codes: live pages return 200; removed pages return 404/410 (not 200 soft-404s);
  redirects are 301 for permanent moves and don't chain (A→B→C).
- One canonical host: `www` vs non-`www` and `http` vs `https` redirect to a single origin. Mixed
  hosts split ranking signals.

## 2. Metadata (per page, in raw HTML)

- `<title>` — unique per page, front-loads the primary term, ~50–60 chars so it isn't truncated.
- `<meta name="description">` — unique, ~150–160 chars, reads like ad copy (it's the SERP snippet),
  no keyword stuffing. Not a ranking factor directly, but drives click-through.
- `<html lang>` set correctly; one `<h1>` per page describing the page.
- No duplicate titles/descriptions across pages (the classic CSR symptom).

## 3. Structured data (JSON-LD)

Its own reference — see `structured-data.md`. Quick gate: is any JSON-LD present in *raw* HTML,
does it validate, and do its values match visible content?

## 4. Social / link previews (Open Graph + Twitter Cards)

These decide what a shared link looks like — a huge, underrated CTR lever, and they must be in raw
HTML because scrapers never run JS.

- `og:title`, `og:description`, `og:url`, `og:type`, `og:image` present and page-specific.
- `og:image` is an absolute URL, reachable, and 1200×630 (declare `og:image:width`/`:height`).
  A missing or broken image makes shares look like spam.
- `twitter:card` = `summary_large_image` when there's a good image; `twitter:title/description/image`
  present. `twitter:site`/`creator` handles are a nice-to-have.
- Sanity-check by fetching the raw HTML of a deep page (not just the homepage) and confirming the
  OG tags describe *that* page.

## 5. Sitemap & discovery

- `sitemap.xml` exists, is valid XML, and lists the real, canonical, indexable URLs — no 404s, no
  redirected URLs, no `noindex` pages.
- It's not stale: new pages are added, dead pages removed. Compare sitemap entries against the
  actual routes/content and flag drift.
- `lastmod` reflects reality (auto-generated at build time beats hand-edited dates that rot).
- Referenced from `robots.txt`. Submitted in Google Search Console / Bing Webmaster Tools (can't
  verify without access — recommend it).

## 6. Content & semantics

- Real, substantive content in raw HTML (see rendering test). Thin or empty pages don't rank.
- Logical heading hierarchy (one `h1`, then `h2`/`h3` — no skipping levels for styling).
- Images have meaningful `alt` text; decorative images have empty `alt`.
- Internal linking: pages link to each other with descriptive anchor text so crawlers discover
  and weight them; important pages aren't orphaned.
- Descriptive, stable, lowercase-hyphenated URLs.

## 7. Performance & Core Web Vitals signals

Page experience is a ranking signal; also correlates with conversion. Full profiling needs
Lighthouse/PageSpeed (recommend running it), but flag obvious issues from source:

- Render-blocking resources in `<head>` (large synchronous CSS/JS, third-party fonts without
  `display=swap` or preload).
- Images without dimensions (cause layout shift / CLS) or unoptimized formats (no WebP/AVIF).
- No obvious lazy-loading for below-the-fold media.
- Mobile viewport meta present; layout is responsive.

## 8. AEO (answer-engine optimization)

Getting cited by ChatGPT, Perplexity, and Google AI Overviews. Overlaps with SEO but rewards a
distinct style:

- Content directly answers real questions in clear, self-contained statements. AI engines lift
  passages that stand alone — a sentence that fully answers "what is X and who is it for" gets
  quoted; "X is a tool for teams" does not.
- FAQ sections with genuine question→answer pairs, mirrored in `FAQPage` JSON-LD so both humans
  and machines get the Q&A.
- Definitional, comparison, and "how to" content (the queries AI engines synthesize from).
- Don't block AI crawlers in `robots.txt` unless the user *wants* to opt out of AI citation — many
  do the opposite by accident. Confirm intent.
