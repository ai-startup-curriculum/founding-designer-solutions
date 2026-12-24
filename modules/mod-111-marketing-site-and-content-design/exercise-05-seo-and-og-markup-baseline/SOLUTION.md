# exercise-05: SEO and OG Markup Baseline — Reference Solution

> Module: `mod-111-marketing-site-and-content-design`
> Exercise: Produce the smallest defensible SEO and social-preview
> (Open Graph / Twitter Card) markup baseline for a founding-stage
> product's marketing, docs, changelog, and blog surfaces — grounded
> in published specifications, accessible by default, and honest
> about AI capability.

> Source policy note: this is an **implementation exercise**. The
> worked example uses the hypothetical *Harbor* product (continuous
> with prior exercises). All HTML and JSON-LD below is intended to
> be statically valid markup that a reviewer can paste into a
> validator. Specifications are cited in [References](#6-references);
> where a platform's behavior is documented but non-normative (e.g.,
> Twitter Card rendering, Google snippet length cutoffs), the
> `<!-- needs-research: ... -->` marker flags where to re-verify
> before relying on the behavior. The exercise is to produce correct
> markup, not to game search rankings.

---

## 1. Solution overview

A founding-stage SEO + OG baseline has three jobs:

1. **Be discoverable correctly.** The site shows up for its actual
   product category and audience; it does not show up for unrelated
   queries that waste everyone's time.
2. **Render honestly in previews.** Every link to the site —
   Slack, X, LinkedIn, iMessage, Discord, email — shows a card
   with a title, description, and image that accurately describe
   the page, including its capability floor for AI product pages.
3. **Be machine-readable.** Structured data (JSON-LD, sitemap,
   feeds) lets search engines, feed readers, and LLM-powered
   discovery tools (ChatGPT browse, Perplexity, Bing) get an
   accurate picture of the product without scraping ambiguous
   HTML.

The deliverable has five parts:

1. **Per-page `<head>` template** — the minimum tag set every page
   must carry, with examples for marketing, docs, changelog, and
   blog pages.
2. **Open Graph and Twitter Card markup** — the preview-rendering
   tags, with distinct examples for each page type.
3. **Structured data (JSON-LD)** — `Organization`, `SoftwareApplication`,
   `Article`, `FAQPage` / `HowTo` for Quickstart, as applicable.
4. **Sitemap and robots policy** — `sitemap.xml` shape and
   `robots.txt` with an explicit AI-crawler stance.
5. **Preview copy rules** — the honesty-and-length rules for
   `<title>`, meta description, and OG description, including
   the AI-specific capability-floor surface.

Non-goals:

- Any SEO technique that requires stuffing keywords, hiding text,
  cloaking, or generating content specifically for crawlers. All
  of those violate NIST AI RMF `MAP 2.3` (integrity of
  representation) at the brand level and are also search-engine
  policy violations.
- Analytics and tracking tag setup (separate concern; privacy
  policy considerations live elsewhere).
- Favicon / app-icon / PWA manifest polish (nice-to-have, not
  baseline).

---

## 2. Implementation — Worked answer (Harbor)

### 2.1 Pass 1 — Per-page `<head>` template

Every page on `harbor.example` carries this minimum tag set. Values
below are for the landing page; subsequent sections show per-page
variants.

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />

    <!-- Title and description -->
    <title>Harbor — AI inbox assistant for founders</title>
    <meta
      name="description"
      content="Harbor reads your inbox, hands you a short list, and quietly handles the rest. It never sends on your behalf. For seed-stage founders."
    />

    <!-- Canonical URL -->
    <link rel="canonical" href="https://harbor.example/" />

    <!-- Language and alternates (add as more locales ship) -->
    <link rel="alternate" hreflang="en" href="https://harbor.example/" />
    <link rel="alternate" hreflang="x-default" href="https://harbor.example/" />

    <!-- Robots directives (page-level; site-level in robots.txt below) -->
    <meta name="robots" content="index, follow, max-snippet:-1, max-image-preview:large" />

    <!-- Theme color (affects mobile browser chrome and some share previews) -->
    <meta name="theme-color" content="#0E55C1" />

    <!-- Feeds -->
    <link
      rel="alternate"
      type="application/atom+xml"
      title="Harbor Changelog"
      href="https://harbor.example/changelog.xml"
    />
    <link
      rel="alternate"
      type="application/atom+xml"
      title="Harbor Blog"
      href="https://harbor.example/blog.xml"
    />

    <!-- Sitemap (robots.txt is the primary reference; this is optional and non-normative) -->
    <!-- <link rel="sitemap" type="application/xml" href="/sitemap.xml" /> -->

    <!-- Open Graph, Twitter Card, and JSON-LD: see §2.2 and §2.3 below -->
  </head>
  <body>
    <!-- content -->
  </body>
</html>
```

Per-page title and description — the one copy block that varies
most across the site.

| Page type | `<title>` pattern | `<meta name="description">` pattern |
|---|---|---|
| Landing (`/`) | `Harbor — AI inbox assistant for founders` | Capability promise + capability floor + audience (≤ 155 chars). |
| Pricing (`/pricing`) | `Harbor — Pricing` | One-line plan description + trial terms (≤ 155 chars). |
| Docs landing (`/docs`) | `Harbor docs — Quickstart, Guides, Reference` | What a reader will find and the time-to-first-value of Quickstart. |
| Docs page (`/docs/concepts/how-harbor-decides`) | `How Harbor decides — Harbor docs` | 1–2 sentence excerpt of the concept page body; must include the capability-floor sentence or a direct paraphrase. |
| Changelog entry (`/changelog/{slug}`) | `{entry title} — Harbor changelog` | 1-sentence summary from the entry's front-matter `summary`. |
| Blog post (`/blog/{slug}`) | `{post title} — Harbor blog` | The `summary` field from the post's front-matter (exercise-03). |

Length guidance (not spec-mandated; platform-dependent):

- **`<title>`:** aim for ≤ 60 characters (search result snippets
  commonly truncate past this). Keep product name at the end:
  *"Primary subject — Brand."*
- **`<meta name="description">`:** Google's own documentation
  states there is no fixed character limit — snippets are
  "truncated in Google Search results as needed, typically to
  fit the device width"
  (<https://developers.google.com/search/docs/appearance/snippet>),
  so any specific cap is practitioner heuristic rather than a
  spec. Aim for roughly ≤ 155 characters as a safe floor across
  common desktop widths; over this the snippet may truncate
  mid-sentence on narrower viewports. The baseline does *not*
  use keyword stuffing; the description is a sentence a human
  would read.

### 2.2 Pass 2 — Open Graph and Twitter Card markup

Every page carries both Open Graph and Twitter Card tags. Open
Graph is the de-facto standard used by Facebook, LinkedIn, Slack,
iMessage, Discord, and many others. Twitter (X) uses `twitter:*`
tags; these fall back to Open Graph tags when omitted, so the
minimum surface is OG with a few `twitter:*` overrides for the
`summary_large_image` card type.

**Landing page (`/`):**

```html
<!-- Open Graph -->
<meta property="og:type"        content="website" />
<meta property="og:site_name"   content="Harbor" />
<meta property="og:title"       content="Harbor — AI inbox assistant for founders" />
<meta property="og:description" content="Harbor reads your inbox, hands you a short list, and quietly handles the rest. It never sends on your behalf." />
<meta property="og:url"         content="https://harbor.example/" />
<meta property="og:image"       content="https://harbor.example/og/landing.png" />
<meta property="og:image:width"  content="1200" />
<meta property="og:image:height" content="630" />
<meta property="og:image:alt"
      content="Harbor inbox view with four triaged mails; three in 'Needs your eyes', one handled." />
<meta property="og:locale"      content="en_US" />

<!-- Twitter Card -->
<meta name="twitter:card"        content="summary_large_image" />
<meta name="twitter:title"       content="Harbor — AI inbox assistant for founders" />
<meta name="twitter:description" content="Harbor reads your inbox, hands you a short list, and quietly handles the rest. It never sends on your behalf." />
<meta name="twitter:image"       content="https://harbor.example/og/landing.png" />
<meta name="twitter:image:alt"
      content="Harbor inbox view with four triaged mails; three in 'Needs your eyes', one handled." />
<!-- Omit twitter:site / twitter:creator unless the account has a verified handle you can commit to. -->
```

**Changelog entry (`/changelog/2026-12-04-confidence-floor-calibration`):**

```html
<meta property="og:type"          content="article" />
<meta property="og:site_name"     content="Harbor" />
<meta property="og:title"         content="Confidence floor recalibration for low-signal senders — Harbor changelog" />
<meta property="og:description"   content="Harbor now defers to 'Needs your eyes' more often for senders it has seen fewer than three times. Measured on the 10-founder pilot set 2026-11-28; no change on frequent senders." />
<meta property="og:url"           content="https://harbor.example/changelog/2026-12-04-confidence-floor-calibration" />
<meta property="og:image"         content="https://harbor.example/og/changelog/2026-12-04-confidence-floor-calibration.png" />
<meta property="og:image:width"   content="1200" />
<meta property="og:image:height"  content="630" />
<meta property="og:image:alt"
      content="Title card: Confidence floor recalibration, 2026-12-04, Harbor changelog." />
<meta property="article:published_time"  content="2026-12-04T22:00:00Z" />
<meta property="article:author"          content="https://harbor.example/team/engineering" />
<meta property="article:section"         content="model" />
<meta property="article:tag"             content="model" />
<meta property="article:tag"             content="confidence" />

<meta name="twitter:card"          content="summary_large_image" />
<meta name="twitter:title"         content="Confidence floor recalibration for low-signal senders" />
<meta name="twitter:description"   content="Harbor now defers to 'Needs your eyes' more often for senders it has seen fewer than three times. Measured on the 10-founder pilot set 2026-11-28." />
<meta name="twitter:image"         content="https://harbor.example/og/changelog/2026-12-04-confidence-floor-calibration.png" />
<meta name="twitter:image:alt"
      content="Title card: Confidence floor recalibration, 2026-12-04, Harbor changelog." />
```

**Docs page (e.g., `/docs/concepts/how-harbor-decides`):**

```html
<meta property="og:type"        content="article" />
<meta property="og:site_name"   content="Harbor docs" />
<meta property="og:title"       content="How Harbor decides — Harbor docs" />
<meta property="og:description" content="Harbor decides what you see by looking at who you reply to, how recently, and how often. Confidence is shown as weak / moderate / strong. Harbor never sends on your behalf." />
<meta property="og:url"         content="https://harbor.example/docs/concepts/how-harbor-decides" />
<meta property="og:image"       content="https://harbor.example/og/docs/how-harbor-decides.png" />
<meta property="og:image:width"  content="1200" />
<meta property="og:image:height" content="630" />
<meta property="og:image:alt"    content="Diagram: sender signal, recency, and frequency flow into Harbor's confidence score." />

<meta name="twitter:card"        content="summary_large_image" />
<meta name="twitter:title"       content="How Harbor decides" />
<meta name="twitter:description" content="Harbor decides what you see by looking at who you reply to, how recently, and how often. Confidence is shown as weak / moderate / strong." />
<meta name="twitter:image"       content="https://harbor.example/og/docs/how-harbor-decides.png" />
<meta name="twitter:image:alt"   content="Diagram: sender signal, recency, and frequency flow into Harbor's confidence score." />
```

Image specification:

- **Dimensions:** 1200 × 630 (1.91:1). This is the baseline the OG
  spec (<https://ogp.me>) recommends and the dimension most
  consumers crop around. Below 600 × 315 may render as a small
  square thumbnail.
- **Format:** PNG or JPEG. WebP support among OG consumers has
  broadened but is still uneven across older desktop clients
  (Slack, Discord). PNG or JPEG remain the lowest-risk formats
  for universal rendering; re-check per-platform behaviour at
  adoption if you have a specific reason to prefer WebP.
- **File size:** aim < 300 KB. Some platforms silently drop
  larger images.
- **Alt text:** `og:image:alt` is required for accessibility.
  Screen readers and some platforms (Slack, LinkedIn) use it;
  "Image" as alt is a WCAG 1.1.1 violation (exercise-01 §2.4).
- **Honesty:** the image must depict what the page describes.
  A hero marketing image on a changelog entry is a bait-and-
  switch; crawlers and readers both notice.

### 2.3 Pass 3 — Structured data (JSON-LD)

JSON-LD is the schema.org-recommended encoding. Place it in a
`<script type="application/ld+json">` block inside `<head>` or
immediately after `<body>`.

**Organization + SoftwareApplication (landing page):**

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "@id": "https://harbor.example/#organization",
      "name": "Harbor",
      "url": "https://harbor.example/",
      "logo": "https://harbor.example/brand/harbor-wordmark.svg",
      "sameAs": []
    },
    {
      "@type": "SoftwareApplication",
      "@id": "https://harbor.example/#software",
      "name": "Harbor",
      "applicationCategory": "BusinessApplication",
      "operatingSystem": "Web",
      "description": "AI inbox assistant that reads mail and hands founders a short list of what needs their eyes today. Does not send on the user's behalf.",
      "url": "https://harbor.example/",
      "publisher": { "@id": "https://harbor.example/#organization" },
      "offers": {
        "@type": "Offer",
        "price": "0",
        "priceCurrency": "USD",
        "description": "14-day trial; see /pricing for current plans."
      }
    }
  ]
}
</script>
```

Notes:

- No `aggregateRating` block until you have real reviews with a
  named source. Fabricated ratings are a schema.org policy
  violation and a search-engine policy violation
  (<https://developers.google.com/search/docs/appearance/structured-data/review-snippet>).
- `offers.price` is "0" with a `description` because the
  exercise's reference pricing is a 14-day trial; replace with
  real pricing from the pricing page once set. Google's
  SoftwareApplication docs
  (<https://developers.google.com/search/docs/appearance/structured-data/software-app>)
  list `name`, `offers.price`, and one of `aggregateRating` or
  `review` as required for rich-result eligibility; the baseline
  above deliberately omits `aggregateRating` until real reviews
  exist, which keeps the markup valid but forgoes the rich
  result.

**Article (changelog entry or blog post):**

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Confidence floor recalibration for low-signal senders",
  "datePublished": "2026-12-04T22:00:00Z",
  "dateModified": "2026-12-04T22:00:00Z",
  "author": {
    "@type": "Organization",
    "name": "Harbor engineering"
  },
  "publisher": {
    "@type": "Organization",
    "name": "Harbor",
    "logo": {
      "@type": "ImageObject",
      "url": "https://harbor.example/brand/harbor-wordmark.svg"
    }
  },
  "mainEntityOfPage": {
    "@type": "WebPage",
    "@id": "https://harbor.example/changelog/2026-12-04-confidence-floor-calibration"
  },
  "image": [
    "https://harbor.example/og/changelog/2026-12-04-confidence-floor-calibration.png"
  ]
}
</script>
```

**HowTo (Quickstart):**

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "HowTo",
  "name": "Read your first triaged Harbor inbox",
  "description": "Connect Harbor to a Gmail account, let it learn from your last week of mail, and see your first triaged view in about 10 minutes.",
  "totalTime": "PT10M",
  "step": [
    {
      "@type": "HowToStep",
      "position": 1,
      "name": "Connect Gmail",
      "text": "On app.harbor.example, click 'Connect Google Workspace' and authorize gmail.readonly and gmail.metadata scopes. Harbor does not request gmail.send.",
      "url": "https://harbor.example/docs/quickstart#connect-gmail"
    },
    {
      "@type": "HowToStep",
      "position": 2,
      "name": "Let Harbor learn",
      "text": "Harbor reads the last 7 days of mail, groups senders, and asks you to confirm three categories.",
      "url": "https://harbor.example/docs/quickstart#let-harbor-learn"
    },
    {
      "@type": "HowToStep",
      "position": 3,
      "name": "Read your first triage",
      "text": "Open the inbox view. The 'Needs your eyes' section is the only part you are expected to act on.",
      "url": "https://harbor.example/docs/quickstart#read-your-first-triage"
    }
  ]
}
</script>
```

Note: Google deprecated HowTo rich results — removed from mobile
in August 2023 and from desktop in September 2023
(<https://developers.google.com/search/blog/2023/08/howto-faq-changes>),
so Google Search no longer renders a HowTo rich result on any
surface. The schema remains valid schema.org markup, is not
penalised, and may still inform non-Google consumers; publish it
for the machine-readability value, not the rich-result value.

**BreadcrumbList (docs and changelog):**

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Docs",      "item": "https://harbor.example/docs" },
    { "@type": "ListItem", "position": 2, "name": "Concepts",  "item": "https://harbor.example/docs/concepts" },
    { "@type": "ListItem", "position": 3, "name": "How Harbor decides", "item": "https://harbor.example/docs/concepts/how-harbor-decides" }
  ]
}
</script>
```

### 2.4 Pass 4 — Sitemap and robots policy

**`/sitemap.xml`** — generated at build time; one `<url>` per
canonical page. Keep it under 50,000 URLs and 50 MB (sitemaps
protocol limits).

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://harbor.example/</loc>
    <lastmod>2026-12-04</lastmod>
    <changefreq>monthly</changefreq>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://harbor.example/pricing</loc>
    <lastmod>2026-11-20</lastmod>
    <changefreq>monthly</changefreq>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://harbor.example/docs</loc>
    <lastmod>2026-12-01</lastmod>
    <changefreq>weekly</changefreq>
    <priority>0.9</priority>
  </url>
  <url>
    <loc>https://harbor.example/docs/quickstart</loc>
    <lastmod>2026-12-01</lastmod>
    <changefreq>weekly</changefreq>
    <priority>0.9</priority>
  </url>
  <url>
    <loc>https://harbor.example/changelog</loc>
    <lastmod>2026-12-04</lastmod>
    <changefreq>weekly</changefreq>
    <priority>0.7</priority>
  </url>
  <!-- One <url> per changelog entry and blog post -->
</urlset>
```

**`/robots.txt`** — explicit allow-list for conventional crawlers;
explicit stance on AI-crawler access. The stance is a founding
decision: there is no neutral default. The example below allows
general-purpose search crawlers, blocks AI training crawlers from
non-public content, and allows AI retrieval crawlers to read
docs and changelog. Learners must take a stance; "we did not
configure robots.txt" is a stance by default and usually not the
one intended.

```txt
# robots.txt for harbor.example — last updated 2026-12-04

# Conventional search crawlers — allow index of marketing, docs, changelog, blog.
User-agent: *
Allow: /
Disallow: /app/
Disallow: /api/
Disallow: /internal/

# AI training crawlers — stance: do not allow training on our content.
# Harbor's position is that scraping for training is a separate
# agreement from scraping for indexing or retrieval. We re-verify
# this list quarterly; the identifiers below may shift.
User-agent: GPTBot
Disallow: /

User-agent: ClaudeBot
Disallow: /

User-agent: Google-Extended
Disallow: /

User-agent: CCBot
Disallow: /

User-agent: PerplexityBot
Disallow: /

# AI retrieval (answer-engine) crawlers — allow docs and changelog
# so users asking "what does Harbor do" get an accurate answer from
# our own content, not a speculated summary.
User-agent: OAI-SearchBot
Allow: /
Allow: /docs/
Allow: /changelog/
Disallow: /app/
Disallow: /api/

# Sitemap
Sitemap: https://harbor.example/sitemap.xml
```

Note: at 2026-12-09 the identifier tokens above are the ones
each vendor publishes in its own documentation — `GPTBot` and
`OAI-SearchBot` (OpenAI), `ClaudeBot` (Anthropic),
`Google-Extended` (a Google-published token that controls use of
content for Gemini training and grounding), `PerplexityBot`
(Perplexity), and `CCBot` (Common Crawl). Vendors continue to
add and rename crawlers (for example, search-specific bots
distinct from training bots), so the list must be re-checked at
adoption against each vendor's current docs. The exercise's
point is that the team has an explicit stance, not that these
particular identifiers are canonical forever.

### 2.5 Pass 5 — Preview copy rules

Every `<title>`, meta description, OG title/description, and
Twitter title/description must pass these checks:

1. **Length within platform cutoffs.** Title ≤ 60 characters;
   description ≤ 155. OG and Twitter descriptions ≤ 200.
   Exceeding these is not fatal but the preview will truncate
   mid-sentence, which looks unmaintained.
2. **No keyword stuffing.** The description reads as a sentence a
   human would write. If you read it aloud and wince, rewrite it.
3. **Capability-floor presence on AI-product pages.** The landing
   page's OG description must contain the capability-floor
   sentence from `mod-106 exercise-01` / `exercise-01 §2.3` /
   `exercise-02 §2.4` / `exercise-03 §2.5`, either verbatim or
   as a direct paraphrase. Social previews are the surface where
   a stranger decides whether to click; the capability floor is
   load-bearing trust information at that moment.
4. **No fabricated badges.** No "Best in class," "Award-winning,"
   or "Trusted by 100,000+ users" unless each is independently
   verifiable and the number can be cited. NIST AI RMF `MAP 2.3`
   (scientific integrity of representation) applies to marketing
   surfaces too.
5. **Image honesty.** The OG image depicts what the page
   describes. A page about pricing does not use the hero-product
   screenshot; a changelog entry about a model change does not
   use a celebratory brand image.
6. **Accessibility.** Every OG and Twitter image carries alt text
   that would let a screen-reader user know what the image shows.
   Repeating the title in alt text is acceptable; omitting alt
   text is a WCAG 1.1.1 failure.

---

## 3. Validation steps

A reviewer can validate the SEO + OG baseline in ~20 minutes:

1. **HTML validation.** Run every page through the W3C Markup
   Validation Service (<https://status.w3.org/incidents/rldclvrkyfxb>). Zero errors
   is the floor; warnings are triaged.
2. **Structured data validation.** Run every page through the
   schema.org validator (<https://validator.schema.org/>) and the
   Google Rich Results Test
   (<https://search.google.com/test/rich-results>). Errors are
   fix-before-ship; warnings about optional fields are
   acceptable.
3. **Sitemap and robots validation.** Verify `sitemap.xml`
   parses (use a sitemap validator) and that `robots.txt` parses
   as expected (`https://www.google.com/webmasters/tools/robots-testing-tool`
   for Googlebot-specific behavior).
4. **OG preview check.** For each page type, paste the URL into
   at least three OG consumers: Slack, LinkedIn (post preview),
   iMessage. Compare the rendered card to the intended card.
   Discrepancies are the common failure mode.
5. **Twitter Card validation.** The former official validator at
   `cards-dev.twitter.com/validator` has been non-functional
   since mid-2022 (preview feature removed, URL now redirects to
   X sign-in), and X has not shipped an official replacement.
   The only first-party preview is the X post composer itself;
   paste the URL into a draft post and inspect the rendered
   card. For scripted CI checks, fall back to validating the
   `twitter:*` and `og:*` tags directly against the markup.
6. **Length checks.** Grep the site for `<title>`, `name="description"`,
   `property="og:description"`, `name="twitter:description"` and
   count characters. Flag anything above the thresholds in
   §2.5(1).
7. **Capability-floor consistency.** Grep the whole site for the
   capability-floor sentence. It should appear in the landing
   OG description, the landing meta description, the docs
   quickstart page, the changelog footer, and the SoftwareApplication
   JSON-LD description. Divergence is a bug.
8. **Alt text check.** Grep for `og:image` without a nearby
   `og:image:alt`. Every OG image must have alt text.
9. **No fabricated signal.** Grep for strings like "best in
   class," "award-winning," "trusted by," "#1," "leading." Each
   match must either be citable (with a link to the source) or
   deleted.
10. **Robots stance check.** Open `robots.txt` with a fresh
    reader. Can they tell what the team's position is on AI
    training crawlers vs. AI retrieval crawlers? If not, rewrite
    with comments.
11. **Lighthouse SEO audit.** Run Lighthouse's SEO pass on at
    least one page per type (marketing, docs, changelog, blog).
    All findings of severity ≥ "needs attention" are
    fix-before-ship.
12. **Preview-copy honesty review.** Walk every preview string
    through the §2.5 honesty checks. This is the single step
    most commonly skipped on AI-product sites.

A baseline that passes 1–8 and 10–11 is defensible to ship.
Tests 2, 4, and 7 are the most commonly failed.

---

## 4. Rubric or review checklist

Scored 0 / 1 / 2 per criterion (0 = absent/wrong, 1 = present but weak,
2 = present and defensible). Starred (★) criteria are must-pass — a 0
on a starred criterion is a failing submission regardless of total.

| # | Criterion | Score (0/1/2) |
|---|---|---|
| ★1 | **Every page** carries `<title>`, `<meta name="description">`, `<link rel="canonical">`, `og:*`, and `twitter:card` | |
| ★2 | **HTML validates** against the W3C validator with zero errors; structured data validates against schema.org and Google Rich Results | |
| 3 | **Per-page-type variants** present for marketing, docs, changelog, blog (not a single shared card) | |
| ★4 | **Capability-floor sentence** appears in the landing-page OG description and in the `SoftwareApplication` JSON-LD description | |
| 5 | **OG image dimensions, alt text, and file size** all specified; alt text accurately describes the image | |
| ★6 | **No fabricated badges or metrics** — every superlative is citable or absent | |
| 7 | **Structured data** includes `Organization`, `SoftwareApplication`, and `Article` / `HowTo` as applicable; no `aggregateRating` unless real reviews exist | |
| 8 | **Sitemap** present, valid, and auto-generated at build time | |
| ★9 | **robots.txt** takes an explicit stance on AI training crawlers vs. AI retrieval crawlers, with comments naming the stance | |
| 10 | **Length discipline** — titles ≤ 60, descriptions ≤ 155, and measured programmatically in CI | |
| 11 | **Feeds** linked from `<head>` (`application/atom+xml`) for changelog and blog | |
| 12 | **`<!-- needs-research: ... -->` marks** present where vendor behavior could not be verified at authoring time | |

**Scoring:** 0 on any starred (★) criterion → fail. Otherwise:
19–24 pass, 14–18 revise, ≤ 13 rework.

---

## 5. Common mistakes

1. **Single shared OG card for the whole site.** Every URL
   previews as the landing hero. Fix: per-page `og:title`,
   `og:description`, and `og:image`; generate OG images per
   entry for changelog and blog.
2. **Keyword-stuffed description.** "AI inbox assistant, AI
   mail, AI triage, email AI, AI tool for founders." Fix:
   descriptions are sentences a human would read aloud.
3. **Fabricated metrics in OG description.** "Trusted by
   10,000+ founders" with no evidence. Fix: delete or cite.
4. **No capability-floor sentence in previews.** The landing
   page says "Harbor is an AI inbox assistant" and omits
   "never sends on your behalf." Fix: the floor sentence is
   part of the preview on every AI-product-facing page.
5. **Missing `og:image:alt`.** Images render but are inaccessible.
   Fix: alt text is required.
6. **Wrong OG image dimensions.** 800 × 400 or 1024 × 768;
   previews render as small thumbnails. Fix: 1200 × 630 is the
   baseline.
7. **Broken canonical URL.** `<link rel="canonical">` points at
   a duplicate URL or missing entirely. Fix: every page has a
   canonical pointing at its one preferred URL, always HTTPS,
   always lowercase, consistent trailing-slash policy.
8. **`aggregateRating` with no real reviews.** The JSON-LD
   claims a 4.9/5 average. Fix: either have real reviews with a
   named source, or omit `aggregateRating`.
9. **No robots.txt stance on AI crawlers.** The site is silently
   scraped for training with no policy on the team's part.
   Fix: take a stance; document the stance in comments; revisit
   quarterly.
10. **Site-wide `meta name="robots"` set to `noindex`.** Someone
    staging the site set `noindex`, and forgot to remove it at
    ship. Fix: pre-ship checklist item; verify via `curl -I`.
11. **Over-reliance on `<meta name="keywords">`.** Google has
    ignored this since the 2000s; stuffing it is harmless but
    signals an unmaintained SEO practice. Fix: omit; it is not
    in the baseline above.
12. **JSON-LD referencing images or URLs that 404.** Validators
    pass, but the structured data points to broken assets. Fix:
    check every URL and image URL in the JSON-LD resolves.
13. **Mixed HTTP/HTTPS, or `www` vs apex inconsistency.**
    Canonical URLs on some pages are `https://harbor.example`,
    others `https://www.harbor.example`. Fix: pick one, 301
    everything else, update canonicals and OG URLs.
14. **Autogenerated OG images that do not match the page.** A
    changelog entry about a bug fix shows a celebratory brand
    banner. Fix: templates generate OG images from entry
    metadata (title, date, type) so the image matches the
    content.

---

## 6. References

### Official standards and specifications

- **Open Graph protocol (`ogp.me`)** — the specification that
  Facebook introduced and that is now the de-facto standard for
  social-preview metadata across Slack, LinkedIn, iMessage,
  Discord, and most others. <https://ogp.me/>

- **schema.org** — joint vocabulary for structured data on the
  web, supported by Google, Microsoft, Yahoo, and Yandex. The
  JSON-LD examples above reference `Organization`,
  `SoftwareApplication`, `Article`, `HowTo`, and
  `BreadcrumbList`. <https://schema.org/>

- **sitemaps.org protocol (0.9)** — specification for XML
  sitemaps including the 50,000-URL / 50 MB limits.
  <https://www.sitemaps.org/protocol.html>

- **IETF Robots Exclusion Protocol (RFC 9309, 2022)** — formal
  specification of `robots.txt`. <https://datatracker.ietf.org/doc/rfc9309/>

- **W3C HTML Living Standard / HTML5** — baseline semantics
  (`<title>`, `<meta>`, `<link rel>`). <https://html.spec.whatwg.org/>

- **W3C Web Content Accessibility Guidelines (WCAG)** 2.1 / 2.2.
  Specific: `1.1.1` (non-text content / image alt text), inherited
  from `exercise-01 §2.4`. <https://www.w3.org/TR/WCAG21/> ·
  <https://www.w3.org/TR/WCAG22/>

- **Atom Syndication Format (RFC 4287)** — used in the
  `<link rel="alternate" type="application/atom+xml">` references
  that point at the changelog and blog feeds from `exercise-03`.
  <https://datatracker.ietf.org/doc/html/rfc4287>

### AI-governance anchors

- **NIST AI Risk Management Framework (AI RMF 1.0)**, January
  2023. Used for `MAP 2.3` (scientific integrity of
  representation — no fabricated badges, no over-claimed
  capability in preview copy), `MEASURE 2.3` (performance claims
  grounded in named data), and `MEASURE 2.6` (users informed of
  limits). SEO and OG surfaces are governance surfaces.
  <https://www.nist.gov/itl/ai-risk-management-framework>

- **OWASP Machine Learning Security Top 10**. Referenced for the
  robots.txt AI-crawler policy decision: `ML02` (training-data
  poisoning / scraping) is a risk the team's stance on AI
  training crawlers maps onto.
  <https://owasp.org/www-project-machine-learning-security-top-10/>

- **MITRE ATLAS**. Referenced for the preview-copy honesty rules:
  overclaimed capability in metadata is the first reconnaissance
  signal an attacker reads. Honest preview copy reduces
  misunderstanding of what the system actually does.
  <https://atlas.mitre.org/>

### Platform-documented (non-normative, time-sensitive)

- **Google Search Central — Search Essentials and Structured
  Data documentation.** Non-normative; subject to change.
  <https://developers.google.com/search/docs>
  At 2026-12-09: `SoftwareApplication`, `Article`, and
  `BreadcrumbList` remain documented rich-result types in
  Google's structured-data gallery; `HowTo` rich results were
  deprecated across mobile and desktop in August–September 2023
  (<https://developers.google.com/search/blog/2023/08/howto-faq-changes>).
  Re-check specific eligibility per type before relying on a
  particular rich-result appearance.

- **X (Twitter) developer docs — Cards.** Non-normative; behavior
  changed after 2022 acquisition and continues to evolve. The
  former official validator at `cards-dev.twitter.com/validator`
  was deprecated in 2022 and has no official replacement; the
  four historical card types (`summary`, `summary_large_image`,
  `player`, `app`) remain the documented set, with
  `summary_large_image` the one most content pages should use.
  Re-check the X developer docs at adoption since the URL and
  tag set have shifted several times since 2022.

- **web.dev — Core Web Vitals and SEO guidance.** Inherited from
  `exercise-01 §2.4`. <https://web.dev/>

### Local exercise context (practitioner, not official standard)

- "Capability-floor sentence" is a Harbor-specific convention
  defined in `mod-106 exercise-01` and inherited across
  `exercise-01` / `exercise-02` / `exercise-03`. Learners must
  define the equivalent for their own product.
- Example URLs (`harbor.example/...`), pricing numbers, dates,
  pilot-set sizes, and sample entry content are hypothetical
  fixtures. They are not claims about a real company. Replace
  with real values before shipping.
