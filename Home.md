# Self-hosting News Reader

This wiki is the guide for running your own News Reader server: the Collector, offline articles and the encrypted sync, under your own domain and brand. Everything about the app itself, its behaviour and development lives in the [README](https://github.com/kreativ-anders/news-reader#readme).

You don't need your own server to use News: the app works with news-reader.app out of the box, and *Settings → Advanced: server* switches any device to another server.

```
app/            PWA – plain ES modules, IndexedDB, service worker (no build step)
api/index.php   front controller → /api/collect · /api/article · /api/sync · /api/reset
src/            resolver, parsers, http (SSRF-safe fetch), cache, readable, sync, ratelimit, gc, rules
var/            cache/ · sync/ · rate/ – written by PHP, never served
index.html …    project site (+ generated de/ fr/ it/ es/), docs/api/, i18n/
gherkin/        behaviour spec – descriptive features + executable/ (run by the tests), never served
```

| Endpoint | Purpose |
|---|---|
| `/api/collect` | **Collector** – any website or feed URL → normalized JSON entries |
| `/api/article` | Readable offline copies for the *Later* list |
| `/api/sync` | End-to-end encrypted sync – no accounts, one encrypted blob per group of devices |
| `/api/reset` | Lets the browser delete a damaged local storage of the app (*Reset this device* on the app's storage error screen) |

## Pages

- [Installation](Installation) – quick start, requirements, updates
- [Configuration](Configuration) – every setting in `src/config.php`
- [Collector API](Collector-API) – `/api/collect`, strategies, platform rules, errors
- [Article API](Article-API) – `/api/article`, offline copies
- [Sync API](Sync-API) – `/api/sync`, sync data format, devices and key changes
- [Security](Security) – SSRF, limits, what the server sees
- [White-label](White-label) – your name, colours, icons and domain

> This wiki is part of the main repository as the `wiki/` submodule; `npm test` checks that it covers every setting and error code. Change it together with the code (see *Contributing* in the README).
