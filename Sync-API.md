# Sync API (`/api/sync`)

One encrypted blob per vault (one group of paired devices); the server has no schema and no merge logic.

```
vault key (32 random bytes, base64url; shown to users as the "sync key" – copied and pasted,
           or app/#pair=<key>&server=<url> when a custom server has to travel along)
  ├─ HKDF-SHA256 "newsreader-sync-v1 auth" → bearer token
  └─ HKDF-SHA256 "newsreader-sync-v1 enc"  → AES-256-GCM key (never leaves the device)
```

| Request | Semantics |
|---|---|
| `GET` | blob + `ETag`; `304` on `If-None-Match`; `404 NOT_FOUND` if none. Refreshes the expiry at most once a day |
| `PUT` | `If-Match: "<etag>"` (update → `200`) or `If-None-Match: *` (create → `201`), answer `{ok,etag,bytes}`; `412 CONFLICT`, `428 PRECONDITION_REQUIRED`, `410 FORWARDED` if the location holds a forward |
| `DELETE` | remove vault (`204`), optional `If-Match` (`412`); `404` if none; `410 FORWARDED` for a forward |

Other answers: `401 UNAUTHORIZED` (token must be 43 chars base64url), `400 INVALID_BODY` (magic `NRS1`/`NRF1`, ≥ 33 bytes), `413 PAYLOAD_TOO_LARGE`, `429 RATE_LIMITED`, `403 FORBIDDEN_NETWORK` (`NR_SYNC_ALLOWED_NETS`), `404 SYNC_DISABLED`, `507 SERVER_FULL`, `500 SYNC_WRITE_FAILED` / `SERVER_MISCONFIGURED`.

Every answer carries `X-Sync-Max-Bytes: <NR_SYNC_MAX_BYTES>` (exposed via CORS). The app remembers the size of the last blob it read or wrote together with this limit (`kv` `syncSize`, 1 MB for servers without the header) and shows the fill level in *Settings → Sync*, with a hint from 75 %. Over the limit, `413` makes the app drop its oldest finished items and retry once.

- Auth `Authorization: Bearer <token>`; file `var/sync/<2 hex>/<sha256(token)>.vault`; atomic writes under a per-vault stripe lock (global lock only when a vault is created).
- Blob: `"NRS1"` · flags (bit 0 = gzip) · 12-byte IV · ciphertext (AAD `newsreader-sync-v1`). Plaintext `{v:1, at, records:[{kind,id,data,updatedAt}]}`:
  - `feed` → `{url,title,since,added,d?,g?}` (`d:1` = unfollowed, `g` = folder)
  - `item` → `{s,t,u,f,p,i?,h?}` (state, title, url, feed, published, image, `h:1` = cleared from *Done*); in the vault dismissed items carry only `{s,f,t,u}`, untouched ones only `{s}`. Unsorted posts of the last 14 days (newest 1 000, with a date not after the device first saw them) travel as `{s:"new",c:1,f,u,p,t?,i?}` with `updatedAt` = published time – built from `entries` at upload, never stored as a record; the receiver adds them to `entries` (followed feeds, no decision, no own entry). A decision made after seeing the post always wins, also on older versions that merge them as plain records. Because a source only lists its newest posts, a device that checks it later would otherwise miss the older ones
  - `device` → `{name,platform,since,seen,pub,r?}`
- Forward after a key change: `"NRF1"` · flags · IV · ciphertext under the old key (AAD `newsreader-sync-v1 forward`), plaintext `{v:1, at, envelopes:[{id,epk,iv,ct}]}`.
- Client: GET → decrypt (decompression capped at 32 MB) → validate every record (shape per kind, `updatedAt` at most 1 day in the future – invalid records are dropped) → merge (last write wins per record) → PUT full snapshot if newer; retry on `412` (max. 5). On `413` the oldest finished items are pruned and the upload is retried once.
- Server receives: the bearer token (stored only as its SHA-256 file name), the encrypted blob and its size, timestamps; the client IP in the web-server log and as a salted hash for rate limiting.
- *Copy sync key* copies the bare key, or the pairing link `app/#pair=<key>&server=<url>` when a custom server is set; the join field (with a *Paste* button) accepts both, and opened `#pair=` links still work. There is no QR code: a scanned link opens the browser, and on iOS that storage is separate from the installed app.
- A sync key or pairing link is the key: joining a foreign one merges your data into that vault (and may switch the server). Only confirm links you created yourself. The app moves `#pair=…` out of the address bar before anything else runs.
- Paired devices (*Settings → Paired devices*): every device keeps one encrypted `device` record (random id, editable name, platform, paired since, last active – refreshed at most hourly) with its ECDH P-256 public key; the private key is non-extractable. Public keys are pinned on first sight (`pubPins`); a device whose key changes is flagged and gets no new key. A device other than this one whose last activity (or, without it, pairing date) is at least 365 days old (`isIdleDevice`) is marked in the list and puts a red dot on the sync status; clicking it opens the list with focus on the hint. Nothing is removed automatically, and nothing new is stored.
- Removing a device (or *Change key*) rotates the vault key: full snapshot to the new location, then the old location is replaced (`If-Match`) by an `NRF1` forward holding the new key wrapped for every remaining device (ephemeral ECDH → HKDF-SHA256 → AES-GCM, device id bound in info and AAD). Removed devices (`revoked`) and their public keys are excluded, whatever a merge says. The removal dialog names every other device that gets the new key. This protects against a device running the published app; if a device may have been tampered with while it was paired, start over instead: unpair the other devices, delete the server copy on the last one and unpair it, then set up sync again and pair your devices with the new key. Remaining devices follow automatically; the removed device and stale pairing links find no envelope and unpair. A forward is final: the server refuses to replace or delete it (`410`). Forwards expire with the old vault (180 days after the last read).
- *Unpair this device* announces itself (`r:1`) before leaving.
