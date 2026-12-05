# Configuration (`src/config.php`)

| Setting | Default |
|---|---|
| `NR_CACHE_TTL` / `NR_STALE_TTL` (served while the source is down) / `NR_ERROR_TTL` | 24 h / 7 d / 1 h |
| `NR_TRANSIENT_ERROR_TTL` (fetch failures, upstream 5xx/429) / `NR_LOCK_WAIT` | 2 min / 20 s |
| `NR_REFRESH_MIN_AGE` (`refresh=1`) | 15 min |
| `NR_CACHE_GC_AGE` / `NR_CACHE_MAX_BYTES` / `NR_CACHE_MIN_FREE` (below: nothing is cached) | 14 d / 1 GB / 256 MB |
| `NR_MAX_ENTRIES` / `NR_SUMMARY_LENGTH` / `NR_MAX_PARSE_ITEMS` | 100 / 300 chars / 1000 |
| `NR_FULLTEXT_MIN_CHARS` / `NR_FULLTEXT_MAX_BYTES` (per entry) / `NR_FULLTEXT_BUDGET` (per feed) | 1200 / 100 KB / 1 MB |
| `NR_ARTICLE_TTL` / `NR_ARTICLE_ERROR_TTL` / `NR_ARTICLE_MAX_BYTES` | 7 d / 1 h / 400 KB |
| `NR_CONNECT_TIMEOUT` / `NR_REQUEST_TIMEOUT` / `NR_MAX_REDIRECTS` / `NR_MAX_BODY_BYTES` (also decompressed) / `NR_MAX_CHILD_SITEMAPS` | 5 s / 15 s / 5 / 5 MB / 3 |
| `NR_LOW_SPEED_LIMIT` / `NR_LOW_SPEED_TIME` (slow sources are aborted) | 1 KB/s / 10 s |
| `NR_TIME_BUDGET` (wall clock for all upstream requests of one API call) | 60 s |
| `NR_UPSTREAM_SLOTS` (all clients) / `NR_UPSTREAM_PER_CLIENT` – upstream fetches at once, more → `503 BUSY` | 8 / 4 |
| `NR_RATE_COLLECT_MISS` / `NR_RATE_ARTICLE_MISS` (upstream fetches; cache hits and `503 BUSY` answers are free) | 60 / 30 per 10 min |
| `NR_RATE_COLLECT_CLIENT` (`POST /api/collect`, bodies fetched by the app) | 60 per 10 min |
| `NR_RATE_COLLECT_MISS_48` / `NR_RATE_COLLECT_CLIENT_48` / `NR_RATE_ARTICLE_MISS_48` / `NR_RATE_SYNC_CREATE_48` (IPv6 only, per /48) | 240 / 240 / 120 per 10 min / 20 per day |
| `NR_RATE_SYNC` / `NR_RATE_SYNC_CREATE` / `NR_RATE_SYNC_CREATE_ALL` (all clients) | 300 per 10 min / 5 per day / 500 per day |
| `NR_CLIENT_MAX_BYTES` (≤ nginx `client_max_body_size`) / `NR_CLIENT_REFRESH_AFTER` / `NR_CLIENT_WP_POSTS` – fetched by the app | 1 MB / 1 h / 20 |
| `NR_SYNC_MAX_BYTES` / `NR_SYNC_EXPIRE_DAYS` / `NR_SYNC_MAX_VAULTS` | 1 MB / 180 / 10 000 |
| `NR_SYNC_ENABLED` / `NR_SYNC_ALLOWED_NETS` | `true` / `[]` (everyone) |
| `NR_ALLOWED_PORTS` (upstream) | 80, 443, 8080, 8443 |
| `NR_ALLOW_PRIVATE_HOSTS` (also lifts the port check – local testing only) | `false` |
| `NR_VAR_DIR` / `NR_CACHE_DIR` / `NR_SYNC_DIR` / `NR_RATE_DIR` (written by PHP, never served) | `var/` / `var/cache` / `var/sync` / `var/rate` |
| `NR_VERSION` / `NR_CACHE_SCHEMA` (set by releases – don't change) | server version / cache entry format |
| `NR_CA_BUNDLE` / `NR_USER_AGENT` | `''` / `NewsReader-Collector/<version> (+https://news-reader.app)` |

Cleanup needs no cron: every request checks the time of the last run (`var/{cache,sync,rate}/.gc`); once an hour, one request per directory deletes expired files after its response was sent – for the cache also the oldest files beyond `NR_CACHE_MAX_BYTES`. Expired vaults never count against `NR_SYNC_MAX_VAULTS`.
