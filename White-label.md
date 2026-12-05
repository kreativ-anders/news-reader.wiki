# White-label

- Colours, fonts, `--radius` / `--radius-lg` (controls / containers, default `6px` / `10px`, `0` for square corners): `app/theme.css` (site + app). Palette 3b.1: `#FFA500` · `#000000` · `#FFFFFF` · `#292929`, plus `#858585` for the grey lines of the logo (`--logo-2`).
- Theme: follows the OS; override via site toggle / *Settings → Appearance* (`html[data-theme]`, `localStorage` `nr.theme`; `applyTheme()` also sets `<meta name="theme-color">`).
- Name and icons: `app/manifest.webmanifest`, `app/index.html`, `app/icons/`, `brand/` (`news-mark[-dark].svg` for logo and favicon, inline `.nr-mark` follows the theme). The mark is an Inbox in three lines: an orange dot and a black bar for the newest post, two grey lines below. The dot sits on the left so the iOS badge (top right) never covers it.
- App icon: one for iOS and Android – `brand/news-icon.svg` (rounded, `icon-192/512.png`) and `brand/news-icon-full.svg` (full bleed, `apple-touch-icon.png` 180 px – in the app `icons/apple-touch-icon-v4.png`, renamed because iOS and the 30-day image cache keep an icon under its old name; give it a new name whenever the design changes – `maskable-512.png`; mark inside the 80 % safe circle). Render all PNGs with `node tools/build-icons.mjs`. Neither iOS nor the manifest supports a separate dark icon for web apps (as of iOS 27), and iOS's dark and tinted Home Screen modes recolour a bright tile themselves – the orange tile with a black mark came out as a grey, embossed mark. So the tile is graphite `#292929` with a white bar, grey lines and an orange dot: already dark, it has little for iOS to change. No transparency – iOS fills it with black.
- Favicons: `favicon.svg` follows the OS colour scheme; PNG fallbacks `favicon-32.png` (light) / `favicon-32-dark.png` (dark) via `media` (root and `app/icons/`), rendered by `node tools/build-icons.mjs` from `news-mark[-dark].svg`.
- Fonts (self-hosted, `app/fonts/`): Newsreader (titles), Source Sans 3 (text).
- Operator-specific parts of news-reader.app – remove or replace them on your own instance:
  - Pirsch Analytics – site pages only, the app loads no analytics: `<script id="pianjs" … data-disable-query data-strip-anchor data-disable-outbound-links>` in every site page, `https://api.pirsch.io` in the nginx CSP, and `track.js` (site events, see *Site and i18n* in the README). Keep those attributes if you keep Pirsch.
  - The Stripe *pay what you want* link (`buy.stripe.com`, site footer + `final.support`).
  - `privacy.html` / `imprint.html` / `thanks.html` (legal texts of kreativ-anders; `privacy.*`, `imprint.*`, `thanks.*` in `i18n/*.json`).
  - Domain references: `--site` of the build, `robots.txt` (sitemap URL), `llms.txt`, og:image / JSON-LD URLs in `index.html`, `NR_USER_AGENT`.

After changing texts, names or the domain, rebuild the language pages and share images – see [Installation](Installation#update).
