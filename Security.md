# Security

- Only `http(s)` without credentials, only `NR_ALLOWED_PORTS`; every redirect hop re-validated (`Location` is used as sent).
- SSRF: loopback, private, link-local, site-local, CGNAT, benchmark, multicast, reserved, ULA, documentation (`3fff::/20`), SRv6 (`5f00::/16`) and embedded IPv4 (mapped, SIIT, compatible, NAT64 incl. `64:ff9b:1::/48`, 6to4) rejected (`NR_ALLOW_PRIVATE_HOSTS = false`). Connections are pinned to the validated IPs (curl `CURLOPT_RESOLVE` plus a `CURLOPT_PREREQFUNCTION` check that aborts a connection to any other address before the request is sent, stream fallback via IP + `Host`/SNI) – no DNS rebinding; environment proxies are ignored.
- Upstream: body and gzip output capped, slow transfers aborted, wall-clock budget per API call, global and per-client fetch slots, parse work capped; HTML is parsed without `LIBXML_PARSEHUGE` (depth limit ~256).
- Disk: cache size budget and a free-space floor; per-feed full-text budget.
- XML: `LIBXML_NONET`, no `LIBXML_NOENT` / `LIBXML_PARSEHUGE` (entity-expansion protection stays on).
- Rate limits: fixed windows per salted IP hash (`var/rate/`, IPv6 per /64 and additionally per /48), `429` + `Retry-After`.
- `/api/reset`: answers with a redirect to the app and adds `Clear-Site-Data: "cache", "storage"` only when the browser marks the request `Sec-Fetch-Site: same-origin` – a link, image or form on another site, or a typed address, cannot make a visitor's browser wipe the app's data. Nothing is stored or read.
- `POST /api/collect`: `from` must be one of `clientTry` for `url` (the endpoint is no general parser), own rate limit, body cap, no upstream request, nothing written to the cache.
- Entries: only `http(s)` links and images leave the Collector; the app re-checks every URL before `href`, `src` or `window.open` and sanitizes article HTML again.
- App: no third-party scripts (no analytics), Content Security Policy (`app/index.html`), `no-referrer`, external links `noopener noreferrer`. Site pages: CSP header from the nginx config (hashed inline scripts). API: `Content-Security-Policy: default-src 'none'`, `nosniff`, no cookies (CORS `*` is intentional).
- Logs: the example configs log `/api/` requests without the query string – feed and article URLs are never stored next to an IP.
- Files in `var/` are never served (nginx `location` rules).
