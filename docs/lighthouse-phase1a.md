# Project Lighthouse — Phase 1A implementation review

Prepared on 18 December 2026. These changes are local and have not been deployed.

## Public page metadata

| Source | Canonical URL and sitemap entry |
| --- | --- |
| `index.html` | `https://www.omniderma.health/` |
| `app-manual/index.html` | `https://www.omniderma.health/app-manual/` |
| `legal/index.html` | `https://www.omniderma.health/legal/` |

The homepage title is `OmniDerma | AI Dermatology Assistant for Physicians`.
Its description is `Physician-led AI dermatology software supporting lesion review, differential guidance, clinical documentation and longitudinal case assessment.`
The other two pages retain their existing titles and descriptions.

All three pages have matching Open Graph and Twitter metadata. Open Graph uses
the existing `omniderma-logo.png` (1676 × 1164). Twitter uses a summary card with
the existing square `omnilogo_192x192.png`. Both image URLs are absolute HTTPS
www URLs and returned HTTP 200 with `image/png` during validation.

The homepage contains one JSON-LD graph with linked `Organization` and `WebSite`
entities. The organization's legal name, G.E.MI. registration number, tax ID,
address, and email were checked against the existing public company disclosure
in `legal/index.html`, which matched the live legal page before editing.
No ratings, certifications, medical validation, or regulatory claims were added.

## Redirect configuration

`vercel.json` declares the following permanent redirects (`permanent: true`,
which Vercel compiles to HTTP 308):

| Source | Destination |
| --- | --- |
| Exact host `omniderma.health`, any path | `https://www.omniderma.health/` plus the original path |
| `/index.html` | `/` |
| `/app-manual/index.html` | `/app-manual/` |
| `/legal/index.html` | `/legal/` |
| `/app-manual` | `/app-manual/` |
| `/legal` | `/legal/` |

Vercel passes through the original query parameters because no destination
replaces them. The hostname redirect matches the apex only; the destination
hostname and preview hostnames do not match it. Page aliases use relative
destinations so previews remain on their own host. An apex request for a page
alias can take two configured redirects: host normalization, then page
normalization. Canonical HTTPS www URLs do not match any redirect.

No global `trailingSlash` or `cleanUrls` option was introduced. Only the known
public page aliases receive path normalization; existing asset paths are retained.

**Hosting limitation:** the audit observed an existing apex-to-www HTTP 307.
A Vercel domain or firewall redirect may execute before this repository's rules.
The repository cannot update that dashboard setting. When deployment is later
authorized, inspect that existing rule and make it permanent where supported,
or have the apex serve this deployment so its configured 308 can run. Check the
resulting public HTTP responses, including nested paths and query parameters.
No deployment, DNS change, or dashboard change was made during this phase.

Reference: [Vercel redirects](https://vercel.com/docs/routing/redirects).

## Crawling and verification

`robots.txt` explicitly allows `/` for `User-agent: *` and declares
`https://www.omniderma.health/sitemap.xml`. This includes Googlebot, Bingbot,
OAI-SearchBot, and PerplexityBot. The previous missing robots.txt imposed no
crawl restrictions; model-training crawlers remain unrestricted as before.

`sitemap.xml` contains exactly the three canonical public page URLs above.
There are no Greek routes, application URLs, duplicate aliases, or asset entries.
No speculative `lastmod` timestamps were added.

The existing Google Search Console DNS verification record was left untouched.
No robots meta tags or X-Robots-Tag headers were introduced.

## Validation

- All 11 existing consent, conversion, navigation, and script parsing tests pass:
  `node --test tests/ads-conversions.test.cjs`.
- The existing inline-script test now parses JSON-LD as JSON and executable
  scripts as JavaScript.
- HTML parsing confirmed one correct canonical per page, matching social
  titles/descriptions/URLs, valid JSON-LD, and existing image assets/dimensions.
- Sitemap XML parsing confirmed its namespace and exact three-URL contents.
- Robots policy checks confirmed the requested search bots and previously
  unrestricted training crawlers remain allowed.
- Every configured property passes the current published Vercel JSON schema.
- Vercel's published redirect compiler accepted all six rules. An offline
  evaluation of those compiled rules passed 77 cases covering aliases, root
  and nested paths, encoded paths, query passthrough, hostname scope, canonical
  destinations, preview URLs, and loop detection. Query passthrough follows
  Vercel's documented contract; this was not a deployed CDN integration test.
- Each existing HTML body, its UI scripts, and its CSS are byte-for-byte
  unchanged. Existing images and consent code were not edited.
- No dependencies were added to the project. Temporary validation tooling
  stayed outside the repository. `git diff --check` passes.

Live redirect behavior, newly published crawler files, search-engine recrawling,
and webmaster-console sitemap submission remain pending a future deployment.
Greek-language routing and hreflang remain outside this phase.
