# Installation

## Quick start

1. Clone the repository into the web root; make `var/` (`cache/`, `sync/`, `rate/`) writable by PHP.
2. nginx: copy `nginx.conf.example` (production) or `wharf.conf.example` (local) and adjust domain and paths.
3. Enable HTTPS – needed for install, service worker, share target and WebCrypto (except on `localhost`).
4. Open `/app/` → *Settings → Advanced: server → Test*. The app uses the origin it is served from by default.

## Requirements

- PHP 8.5+ with `dom`, `libxml`, `mbstring`; `curl` recommended (fallback: stream wrapper with `openssl` + `allow_url_fopen`). Older PHP versions get `500 SERVER_MISCONFIGURED`.
- nginx (the example configs block `/src`, `/var`, `/tests`, `/tools`, `/gherkin`, `/wiki`, dotfiles, config/doc files and `*.vault`, and answer every 404 with `404.html` in the language of the address, else the first browser language – `error_page 404 $news_reader_404`). **Other web servers:** replicate these deny rules and the error page – `var/` must never be served.
- Behind a reverse proxy: configure nginx `real_ip`, otherwise rate limits see the proxy.
- TLS trust: `NR_CA_BUNDLE` if set; otherwise the Windows certificate store (unless `curl.cainfo` is set) or PHP's defaults.

## Update

1. `git pull` in the web root – no migration step; `var/` is kept.
2. Building for your own domain: regenerate the language pages and share images (see [White-label](White-label)):

```
php tools/build-i18n.php --site=https://your-domain.example/
node tools/build-og-images.mjs --site=https://your-domain.example/
```

The second command needs the Playwright Chromium from the test tooling (`npm ci` and `npx playwright install chromium` first).

Installed apps look for a new `sw.js` on every start and every return to the app; the new version takes over at once and the app offers *Reload*. A cache format change (`NR_CACHE_SCHEMA`) simply ignores older cache files.
