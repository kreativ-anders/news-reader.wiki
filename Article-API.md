# Article API (`/api/article`)

```
GET /api/article?url=<article>[&feed=<feed>&id=<entry id>]
```

1. `feed` given and the cached feed carries full text (≥ `NR_FULLTEXT_MIN_CHARS`) for `id` or the same URL → served from cache (`source: "feed"`, no upstream request). `/api/collect` strips full texts.
2. Otherwise the page is fetched and reduced to its main content (`src/readable.php`: JSON-LD/meta, Readability-style scoring, `articleBody` for script-rendered pages; description as last resort).

Response `{ "article": { url, title, byline, siteName, lang, publishedAt, image, content, words, source, partial }, "meta": { cached, cachedAt, version } }`. `partial: true` when less than 400 characters of text were found. `content` is whitelisted HTML (text, headings, lists, quotes, code, tables, `a[href]` with http/https/mailto, `img[src|alt]` absolute http(s)); the app sanitizes again. The URL needs a scheme.

Headers `X-Article-Source: feed|page`, `X-Collector-Cache`, weak `ETag` (`304` on `If-None-Match`). Errors as for the Collector, plus `422 NOT_AN_ARTICLE` / `NO_CONTENT`. A failed fetch keeps and serves an existing copy; while another request fetches the same page, the stale copy is served at once. Failures are cached for `NR_ARTICLE_ERROR_TTL` (transient ones for `NR_TRANSIENT_ERROR_TTL`).
