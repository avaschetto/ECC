---
name: seo
description: Audit, plan, and implement SEO improvements across technical SEO, on-page optimization, structured data, Core Web Vitals, and content strategy. Use when the user wants better search visibility, SEO remediation, schema markup, sitemap/robots work, or keyword mapping.
metadata:
  origin: ECC
---

# SEO

Improve search visibility through technical correctness, performance, and content relevance, not gimmicks.

## When to Use

Use this skill when:
- auditing crawlability, indexability, canonicals, or redirects
- improving title tags, meta descriptions, and heading structure
- adding or validating structured data
- improving Core Web Vitals
- doing keyword research and mapping keywords to URLs
- planning internal linking or sitemap / robots changes

## How It Works

### Principles

1. Fix technical blockers before content optimization.
2. One page should have one clear primary search intent.
3. Prefer long-term quality signals over manipulative patterns.
4. Mobile-first assumptions matter because indexing is mobile-first.
5. Recommendations should be page-specific and implementable.

### Technical SEO checklist

#### Crawlability

- `robots.txt` should allow important pages; blocking low-value surfaces is fine, but `Disallow` only stops crawling: a blocked URL can still be indexed (from external links, without content), and a crawler that cannot fetch the page never sees its `noindex`. To keep a page out of the index, allow crawling and use `noindex` (meta tag or `X-Robots-Tag` header)
- every host has its own `robots.txt`: `example.com/robots.txt` does not apply to `blog.example.com`
- no important page should be unintentionally `noindex`
- important pages should be reachable within a shallow click depth
- avoid redirect chains longer than two hops
- canonical tags should be self-consistent and non-looping

#### Indexability

- preferred URL format should be consistent
- multilingual pages need correct hreflang and per-language canonicals (see below)
- sitemaps should list only canonical, indexable URLs that return 200
- no duplicate URLs should compete without canonical control

#### Performance

Assessed on field data at the 75th percentile of page loads, separately for mobile and desktop:

- LCP ≤ 2.5s
- INP ≤ 200ms
- CLS ≤ 0.1
- common fixes: preload hero assets, reduce render-blocking work, reserve layout space, trim heavy JS

#### Structured data

- homepage: organization or business schema where appropriate
- editorial pages: `Article` / `BlogPosting`
- product pages: `Product` and `Offer`
- interior pages: `BreadcrumbList`
- Q&A sections: `FAQPage` only when the content truly matches, and expect no rich result: Google limits FAQ rich results to well-known government and health sites. `HowTo` rich results are no longer shown.
- on translated pages, translate the structured data too and set `inLanguage`

### Multilingual sites: hreflang and canonicals

Rules from Google's documentation on localized versions; check it for edge cases.

#### One URL per language version

- every language version has its own URL (subdirectory `/de/`, subdomain `de.example.com`, or separate domain). Do not serve different languages at the same URL by cookie, `Accept-Language`, or IP: crawlers fetch without those signals and see only one version
- do not force-redirect by browser language or IP; offer the other versions with a banner or selector and keep every version reachable by link. Googlebot crawls mostly from US addresses, so an IP redirect can hide versions from it

#### hreflang

- each page lists every language version **including itself**
- annotations must be reciprocal: if page A points to B, B must point back to A; one-way pairs are ignored
- values are an ISO 639-1 language (`de`, `ar`), optionally followed by an ISO 3166-1 alpha-2 region (`en-GB`, `pt-BR`). A region alone (`gb`) is invalid, and so are made-up codes (`en-UK`; the code is `en-GB`); a script subtag is accepted (`zh-Hant`)
- add `x-default` for the fallback or language-selector page
- use absolute URLs; hreflang works across hosts and domains
- every URL in a set must be the canonical, indexable, 200 URL: not a redirect, not `noindex`, not blocked by `robots.txt`
- use one method per set: `<link rel="alternate" hreflang>` in `<head>`, the HTTP `Link` header (PDFs and other non-HTML), or `xhtml:link` entries in the XML sitemap. Sitemaps are easier to keep consistent with many languages; mixing methods invites contradictions

```html
<!-- the same block on every page of the set -->
<link rel="alternate" hreflang="en" href="https://example.com/en/pricing/" />
<link rel="alternate" hreflang="de" href="https://example.com/de/preise/" />
<link rel="alternate" hreflang="ar" href="https://ar.example.com/pricing/" />
<link rel="alternate" hreflang="x-default" href="https://example.com/" />
```

#### Canonicals per language and per host

- each language version is self-canonical. Do not point the canonical of `/de/` to `/en/`, or of a language subdomain to the main domain: a page canonicalized elsewhere is treated as a duplicate, drops out of the index, and its hreflang is ignored
- the canonical uses the host that actually serves the page, is absolute, and matches the URL in hreflang and in the sitemap exactly (protocol, host, trailing slash, percent-encoding)
- a cross-host canonical is correct only for real duplicates (same content, same language), such as a mirror; staging hosts should be `noindex` or behind authentication
- build canonical, hreflang, and sitemap URLs from the configured site URL, not from the request `Host` header: behind a proxy the request host may be internal, and a forged `Host` must not end up in them

#### Sitemaps per host

- each host has its own sitemap, referenced by a `Sitemap:` line in that host's `robots.txt`
- a sitemap listing URLs of another host (cross-site submission) is accepted when the target host's `robots.txt` has a `Sitemap:` line pointing to it, or when it is submitted in Search Console with every listed site verified; a Domain property covers all subdomains
- sitemap files are UTF-8 and URLs in them are escaped; non-Latin slugs are percent-encoded and must match the canonical form

#### Content per language

- translate title, meta description, headings, image `alt`, structured data, and the visible UI, not only the body
- machine translation published without review risks Google's spam policy on scaled low-value content; review at least the pages meant to rank
- keyword research is per language and market; the query is rarely a literal translation
- Google detects a page's language from its visible content and ignores `lang` for that purpose; still set `lang` correctly, because browsers, translation tools, screen readers, and other search engines use it

### Right-to-left languages (Arabic, Hebrew, Persian, Urdu)

- set language and direction on the root element: `<html lang="ar" dir="rtl">`; do not rely on CSS `direction` alone, `dir` is the semantic signal
- write layout with CSS logical properties (`margin-inline-start`, `padding-inline-end`, `inset-inline-start`, `text-align: start`) so one stylesheet serves both directions; audit leftover `left`/`right`, `float`, and absolute positioning
- mixed-direction text (Latin brand names, product codes, URLs, phone numbers inside RTL text) needs bidi isolation with `<bdi>` or `dir="auto"` on inline fragments and user-generated content, otherwise punctuation and numbers move to the wrong side
- mirror directional icons (back/forward arrows, progress) but not logos, media playback controls, or icons of real objects
- digits: choose Western (0-9) or Eastern Arabic digits and be consistent; with `Intl.NumberFormat`, some Arabic locales (for example `ar-EG`) default to Eastern Arabic digits, and the `-u-nu-latn` extension (`ar-EG-u-nu-latn`) forces Western digits
- titles and descriptions are truncated by pixel width, not character count; preview RTL snippets instead of applying the Latin character ranges below
- check RTL pages on mobile: the mobile rendering is what gets indexed

### On-page rules

#### Title tags

- aim for roughly 50-60 characters for Latin scripts (Google truncates by pixel width)
- put the primary keyword or concept near the front
- make the title legible to humans, not stuffed for bots

#### Meta descriptions

- aim for roughly 120-160 characters for Latin scripts
- describe the page honestly
- include the main topic naturally

#### Heading structure

- one clear `H1`
- `H2` and `H3` should reflect actual content hierarchy
- do not skip structure just for visual styling

### Keyword mapping

1. define the search intent
2. gather realistic keyword variants
3. prioritize by intent match, likely value, and competition
4. map one primary keyword/theme to one URL
5. detect and avoid cannibalization

### Internal linking

- link from strong pages to pages you want to rank
- use descriptive anchor text
- avoid generic anchors when a more specific one is possible
- backfill links from new pages to relevant existing ones

## Examples

### Title formula

```text
Primary Topic - Specific Modifier | Brand
```

### Meta description formula

```text
Action + topic + value proposition + one supporting detail
```

### JSON-LD example

```json
{
  "@context": "https://schema.org",
  "@type": "Article",
  "headline": "Page Title Here",
  "author": {
    "@type": "Person",
    "name": "Author Name"
  },
  "publisher": {
    "@type": "Organization",
    "name": "Brand Name"
  }
}
```

### Audit output shape

```text
[HIGH] Duplicate title tags on product pages
Location: src/routes/products/[slug].tsx
Issue: Dynamic titles collapse to the same default string, which weakens relevance and creates duplicate signals.
Fix: Generate a unique title per product using the product name and primary category.
```

## Anti-Patterns

| Anti-pattern | Fix |
| --- | --- |
| keyword stuffing | write for users first |
| thin near-duplicate pages | consolidate or differentiate them |
| schema for content that is not actually present | match schema to reality |
| content advice without checking the actual page | read the real page first |
| generic “improve SEO” outputs | tie every recommendation to a page or asset |
| all languages canonicalized to one | self-canonical per language version |
| hreflang one-way or without self-reference | full reciprocal set on every page |
| language chosen by IP or cookie on one URL | one URL per language, selector instead of redirect |
| `Disallow` used to deindex | allow crawling, use `noindex` |

## Related Skills

- `seo-specialist`
- `frontend-patterns`
- `brand-voice`
- `market-research`
