# Collector API (`/api/collect`)

```
GET  /api/collect?url=<url>[&refresh=1][&limit=1..100]
POST /api/collect?url=<url>&from=<one of error.clientTry>[&limit=1..100]   body: raw response, ≤ NR_CLIENT_MAX_BYTES
```

`url` – page, section or feed (scheme defaults to `https://`); `refresh=1` bypasses the cache if it is older than 15 min; `limit` default/max 100. Without `url`: HTTP 400 with `{"name","service":"collector","version","sync":bool,"usage","example"}` (used by *Settings → Test*). `/api/?url=` is an alias.

Resolution order (`strategy`):

0. `rule` – platform rule maps known page URLs to the native feed without fetching the page (see [Platform rules](#platform-rules)). Platforms without feeds (X, Meta, LinkedIn, TikTok, Spotify) → `PLATFORM_NO_FEED`.
1. `direct` – URL is RSS 2.0, RSS 1.0 (RDF) or Atom.
2. `discovered` – `<link rel="alternate">` or visible `…/rss.xml` links.
3. `guessed` – common paths (`/feed`, `/rss.xml`, `/feed.xml`, `/atom.xml`, `/index.xml`, …; at most 12 probes).
4. `sitemap` – `robots.txt` → `sitemap.xml` → `sitemap_index.xml` (at most 4 candidates, 3 child sitemaps), filtered to the path; accepted with ≥ 3 entries of which ≥ 50 % are dated; slug titles replaced by link titles from the page.
5. `html-jsonld` · `html-article` · `html-links` – extracted from the page (≥ 3 hits); `html-links` takes links below the listing path (`/news` → `/news/<slug>`), or, when the listing is a file (`/articles.html`), sibling files of the same type (`/essay.html`, not `index.*`); missing dates filled from the sitemap.
6. `client` – fetched by the app. If the source answers `401`/`403` (often a bot wall), the error carries `clientTry[]`: the rule feeds, the URL itself and, for a site root or its `/feed/`, the WordPress REST API (`/wp-json/wp/v2/posts?per_page=NR_CLIENT_WP_POSTS&_fields=…`, which answers browsers via CORS where the feed often does not). The app fetches them in order from the user's browser (`https` only, no cookies, no referrer, ≤ `NR_CLIENT_MAX_BYTES`) and posts the first body it gets to `POST /api/collect` with `from` = that address. The server only accepts a `from` from `clientTry` of the same `url`, fetches nothing, parses the body (feed, else WordPress post list → `type: wordpress`) and answers this caller alone (`Cache-Control: no-store`, `meta.cachedAt: null`, `meta.nextRefreshAfter` = now + `NR_CLIENT_REFRESH_AFTER`). **Nothing is cached or shared**: the server cannot tell a genuine body from a forged one, and a shared copy would let anyone plant entries for everyone. Every device repeats the fallback itself; the feed record stays the same (`{url,title,…}`, no new field), so a device that is still on an older version simply sees the blocked error. Entry ids come from the same parser – WordPress `guid.rendered` is the `<guid>` of the site's RSS feed – so reading states match across devices and when the server can read the feed again.

```json
{
  "source":  { "inputUrl", "url", "type": "rss|rdf|atom|html|sitemap|wordpress", "strategy", "rule", "feedUrl", "title", "siteUrl", "icon" },
  "entries": [ { "id": "sha256", "url", "title", "publishedAt", "updatedAt", "summary", "image", "author" } ],
  "meta":    { "count", "fetchedAt", "cached", "stale", "cachedAt", "nextRefreshAfter", "version", "lastError?" }
}
```

- `id` = sha256 of the GUID, else of the normalized URL. Feeds/sitemaps newest first; HTML keeps page order. `feedUrl` is the feed or sitemap used (`null` for HTML strategies).
- `summary`: plain text, max. `NR_SUMMARY_LENGTH`; feed furniture is removed (*The post … appeared first on …*, *Continue reading*, `[…]`, a repeated title). Titles are capped at 500 characters.
- `author`: Atom `<author><name>` (feed-level as fallback), `dc:creator` / `<author>` (e-mail form → name), JSON-LD `author`; `null` if unknown.
- `source.siteUrl`: the feed's site link, or the page for HTML strategies. `source.icon`: `<link rel="icon">` of a fetched page (apple-touch-icon as fallback), else Atom `<icon>` / RSS `<image>`; `null` if unknown.
- `meta.lastError`: `{code, message, upstreamStatus?}`, set when a refresh failed and the stale copy is served. A stale copy without `lastError` means the source was not asked this time (rate limit, busy, another request fetching it).
- Cache: one entry per source, not per requested URL. Entries are stored under the address they were fetched from (the feed after redirects; the page for `html`/`sitemap`), and every requested URL keeps a small record `{key, source}` pointing there – so `blog.com`, `blog.com/?utm_source=x` and `blog.com/feed` share one copy, one `NR_CACHE_TTL` and one `refresh=1` window once each has been resolved. Only addresses the server fetched itself become keys (never `rel=canonical` or `atom:link rel=self`), and `source` (title, icon, site link – partly taken from the requested page) lives only in the record, so a page pointing at someone else's feed cannot change what that feed's readers see. Errors are cached per requested URL, in its record, never in a shared entry. No query parameters are stripped: a feed URL with extra parameters that the source does not redirect keeps its own entry.
- Headers: `X-Collector-Cache: HIT | MISS | STALE | REVALIDATED` (the source answered `304` to a conditional refresh), weak `ETag` on cached answers – `If-None-Match` → `304`.

| Status | Codes |
|---|---|
| 400 | `INVALID_URL`, `UNSUPPORTED_URL`, `FORBIDDEN_HOST`, `DNS_FAILED` |
| 413 | `PAYLOAD_TOO_LARGE` – `POST` body larger than `NR_CLIENT_MAX_BYTES` |
| 422 | `NO_FEED_DETECTED`, `PLATFORM_NO_FEED` (+ `rule`), `UPSTREAM_FETCH_FAILED`, `UPSTREAM_HTTP_ERROR` (+ `upstreamStatus`; `clientTry[]` for 401/403), `UPSTREAM_TOO_LARGE`, `TOO_MANY_REDIRECTS` – body may carry `tried[]` |
| 429 | `RATE_LIMITED` + `Retry-After` (a stale copy is served instead if one exists); only fetches that actually reach the source count |
| 503 | `BUSY` + `Retry-After` – another request fetches the same URL for longer than `NR_LOCK_WAIT`, or all upstream slots are taken |
| 404 / 405 / 500 | `NOT_FOUND` (unknown endpoint) / `METHOD_NOT_ALLOWED` / `SERVER_MISCONFIGURED` |

Errors are JSON `{"error":{"code","message",…}}`. Cached errors: `NO_FEED_DETECTED` / `PLATFORM_NO_FEED` and sources answering `401`/`403` (with `clientTry`) for `NR_ERROR_TTL`, temporary upstream failures for `NR_TRANSIENT_ERROR_TTL`.

## Platform rules

`src/feed-rules.php`: curated snapshot (2026-09-25) of 66 URL → native feed rules for ~30 platforms (Medium, Substack, YouTube, Reddit, Mastodon, Bluesky, GitHub, arXiv, …) and single sites whose feed is not announced (cio.de) plus 5 platforms without feeds. Native feeds only, no bridges; cross-checked against [get-rss-feed-url-extension](https://github.com/shevabam/get-rss-feed-url-extension) (MIT) and [RSSHub Radar](https://github.com/DIYgod/RSSHub-Radar) (AGPL-3.0, consulted only). Failed rules fall through to step 1.

- Own rules: `src/feed-rules.local.php` (same format, gitignored, checked first).
- After changes: `php tests/feed-rules-test.php` (runs each rule's `examples`).
