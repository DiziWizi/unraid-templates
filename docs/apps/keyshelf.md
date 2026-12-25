# KeyShelf — Unraid setup and reference

KeyShelf is a small private shelf for spare game and software keys. You add the keys (or plain links/instructions), organise them by platform, and share a list by link. Recipients see what is available, confirm **Redeem**, and only then are shown the code. Codes are encrypted at rest and never appear in the share list.

- Image: `ghcr.io/diziwizi/keyshelf:latest` (public, `linux/amd64` + `linux/arm64`)
- Template: [`templates/keyshelf.xml`](../templates/keyshelf.xml)
- Raw template URL (manual install): `https://raw.githubusercontent.com/DiziWizi/unraid-templates/main/templates/keyshelf.xml`

## Screenshots

![KeyShelf shared link — ticket list](../assets/keyshelf-share.png)

*Recipient view of a shared link: each available key is a ticket with its own **Redeem** button. Redeeming asks for confirmation, then reveals the code; used and expired tickets move below.*

![KeyShelf admin inventory](../assets/keyshelf-admin.png)

*Admin inventory: composer at the top, availability counts and filters in the middle, and the ticket list below with share/row actions.*

## Quick start

1. Unraid **Apps → search "KeyShelf" → Install**.
2. Leave the defaults unless you have a reason to change them:
   - **WebUI Port:** `8080` (mapped to whatever free host port Unraid picks)
   - **Appdata:** `/mnt/user/appdata/keyshelf`
   - **PUID / PGID:** `99` / `100`
3. Click **Apply** and wait for the container to start.
4. Open **Docker → Logs** for KeyShelf and copy the **admin password** printed on first boot. It is shown once.
5. Open the **WebUI** → sign in at `/admin/login` with that password → change it in **Settings**.
6. Add a key in **Admin → Inventory**, create a share link, and send the link to the recipient.

## What it does

- Add keys one at a time or paste many at once; link-only and instruction-only items work too (for stores that have no redeemable code).
- Share a list by link with optional **PIN**, **recipient name/identifier allowlist**, and **approval** gates. Gates can be combined.
- Recipients confirm **Redeem** before a code is shown; the list never contains un-redeemed codes. Redeeming marks the key as taken for everyone else; an admin can make it available again.
- Optional per-share **redeemer prompt** (off/optional/required) records who redeemed; admin inventory, share detail and activity show "by …".
- Optional per-share **redemption caps** (max total and max per recipient); lowering a cap keeps existing redemptions. Per-recipient identity is an opaque browser cookie with a hashed-IP fallback — no raw IP or cookie value is stored.
- Optional **ntfy** messages: approval requests, "notify me when a key is redeemed" per share, and an optional **expiry digest** (daily or weekly, keys expiring within 1–90 days). Messages never contain codes or tokens.
- Settings → **Share defaults** (expiry, identifier/approval, redeemer prompt, notify, caps) prefill the share sheet.
- Built-in platforms: Steam, GOG, Epic Games, EA, **Xbox**, **Nintendo**, plus custom ones. Single-item shares use a larger **hero** ticket layout; the app installs as a **PWA** (manifest + icons, no offline service worker).
- **Pooled tickets (v0.5.0):** multiple codes for the same title are one ticket with the available count and earliest available expiry; redeeming takes the nearest-expiry code, and the browser that claimed a code can use **Show key** to see it again. Link and instruction items remain individual tickets. Share links pick pools when created and are live to new codes added to those pools.
- **Pool tags (v0.5.0):** Games, Software, Coupon or In-App per pool, with platform default tags, an optional 6th bulk field, CSV Tag column/import rules, tag filters and badges.
- **Link previews and dates (v0.5.0):** share links show a branded preview card without revealing gated content; displayed dates follow the browser locale while keeping each key's stored timezone.
- Encrypted at rest (AES-256-GCM; argon2id for passwords/PINs).
- Admin panel: inventory, shares, access-request badge with polling, platform manager, activity log, CSV import/export with masked preview, client-side QR codes, light/dark theme.

## Requirements

- Unraid 6.12+ (Unraid 7.x recommended) on `linux/amd64`; the image is also published for `linux/arm64`.
- About 20 MB of disk for the image; your keys live in the appdata folder.
- For links shared outside your LAN: a reverse proxy or Tailscale with HTTPS (see [Reverse proxy](#reverse-proxy-and-public-url)).

## Installation

### Community Apps (normal)

Search **Apps** for **KeyShelf** and click **Install**. If it isn't listed yet, **Apps → Update Applications** and try again after the next catalog update.

### Manual template

1. Save the raw template URL above as `/boot/config/plugins/dockerMan/templates-user/keyshelf.xml` on your Unraid server.
2. Go to **Docker → Add Container**, choose **KeyShelf** in the Template dropdown, check the settings, and click **Apply**.

## Settings

Unraid shows the first four under the normal view; the rest are under **Show more settings** (advanced).

| Setting | Template variable | Default | Notes |
| --- | --- | --- | --- |
| WebUI Port | `8080/tcp` | `8080` | Container port; Unraid maps a free host port |
| Appdata | `/data` | `/mnt/user/appdata/keyshelf` | Holds `keyshelf.db` and `secret.key` |
| PUID | `PUID` | `99` (nobody) | Owner UID for appdata and the running process |
| PGID | `PGID` | `100` (users) | Owner GID |
| Public Base URL | `KEYSHELF_BASE_URL` | empty | Public URL (e.g. `https://keys.example.com`) used when building share links. Leave empty to infer from the request. Set it when using a reverse proxy so copied links are correct |
| Timezone | `KEYSHELF_TZ` | `Australia/Sydney` | Timezone for "created"/"redeemed" timestamps. Expiry dates keep the timezone entered for the item (Steam defaults to `America/Los_Angeles`) |
| Behind reverse proxy | `KEYSHELF_BEHIND_PROXY` | `0` | Set to `1` only behind a proxy you control. Trusts `X-Forwarded-*` headers and marks cookies Secure on HTTPS |
| Encryption secret | `KEYSHELF_SECRET` | empty | Optional 32-byte base64 key (`openssl rand -base64 32`). If blank, a key is generated once into `/data/secret.key`. **Changing or losing it makes existing codes unreadable** |
| ntfy server URL | `KEYSHELF_NTFY_URL` | empty | Optional; e.g. `https://ntfy.sh` or your self-hosted ntfy |
| ntfy topic | `KEYSHELF_NTFY_TOPIC` | empty | Required with the server URL; on public ntfy.sh treat the topic like a password |
| ntfy token | `KEYSHELF_NTFY_TOKEN` | empty | Optional bearer token for protected topics; never shown in the UI or logs |
| Web Push VAPID subject | `KEYSHELF_VAPID_SUBJECT` | empty (`mailto:keyshelf@localhost`) | Optional contact subject for closed-tab Web Push VAPID (`mailto:you@example.com` or `https://…`). Some push services reject an invalid subject |

### Permissions (no manual chown)

The container starts as root briefly (`--user 0:0`), chowns `/data` to `PUID:PGID`, then drops privileges before creating the database or reading the encryption key. With the defaults (`99:100`), appdata ends up owned by `nobody:users`, like most Unraid containers. If you change PUID/PGID, the container fixes ownership on the next start.

The container runs with a read-only root filesystem, `no-new-privileges`, and no Linux capabilities after the privilege drop.

## First boot and admin login

- On first start KeyShelf creates the database and prints a randomly generated **admin password** to the container log:
  **Docker → Logs** → look for `KeyShelf first boot — admin password: …`
- It is printed **once**. Copy it before closing the log. Sign in at `http://<server>:<port>/admin/login` and change the password in **Settings**.
- Only one admin account exists. Sessions last 30 days.

## Data, backups and restore

Everything persistent lives in the Appdata folder:

| File | What it is |
| --- | --- |
| `keyshelf.db` (+ `-wal`/`-shm` while running) | SQLite database: items, shares, requests, events, admin password hash |
| `secret.key` | AES-256-GCM key used to encrypt codes and share tokens (unless you set `KEYSHELF_SECRET`) |
| `keyshelf.lock` | Advisory server lock (mode 0600) held while the KeyShelf server runs; offline maintenance commands refuse while it is held |
| `backups/` | Snapshots made by `keyshelf backup`, plus `pre-restore-…/` and `pre-rekey-…/` safety copies (mode 0700, files 0600) |

**Back up both secrets and data together.** Without `secret.key` (or the matching `KEYSHELF_SECRET`), existing codes cannot be decrypted. Since v0.3.8 the container includes its own backup command, which works while KeyShelf is running:

```sh
docker exec keyshelf /keyshelf backup --with-secret
```

That writes a consistent `VACUUM INTO` snapshot to `/mnt/user/appdata/keyshelf/backups/keyshelf-YYYYMMDD-HHMMSS.db` (mode 0600) and, with `--with-secret`, a copy of `secret.key` beside it as `secret-YYYYMMDD-HHMMSS.key`. The warning it prints is real: the pair decrypts every code, so store it like a password. If the secret comes from **Encryption secret** (`KEYSHELF_SECRET`) instead of `secret.key`, the backup still succeeds but warns that the env secret cannot be copied — store that value separately. Without `--with-secret`, back up `secret.key` alongside the `.db` yourself. You can also stop the container and copy `keyshelf.db` + `secret.key` (or use Unraid's appdata backup plugin).

**Restore** with the CLI (offline, see [Maintenance commands](#maintenance-commands)):

```sh
docker stop keyshelf
docker run --rm --user 0:0 -e PUID=99 -e PGID=100 \
  -v /mnt/user/appdata/keyshelf:/data \
  ghcr.io/diziwizi/keyshelf:v0.6.7 \
  restore /data/backups/keyshelf-YYYYMMDD-HHMMSS.db --force
docker start keyshelf
```

`restore` refuses without `--force`, checks the backup's integrity, schema version (backups from schema versions 1–7 are accepted; current v0.6.7 is schema 7, and older backups migrate automatically on next start) and that the current secret decrypts it (canary and every sealed value — items, share tokens, webhooks with nested values, ntfy, VAPID and push subscriptions — restore the matching `secret.key` / `KEYSHELF_SECRET` first if not), writes a safety copy to `/data/backups/pre-restore-…/` and replaces the database atomically. If you prefer by hand: stop the container, replace `keyshelf.db` and `secret.key` in the appdata folder with your backup copies (remove stale `keyshelf.db-wal`/`keyshelf.db-shm`), then start it. To move to another server, copy the same files and keep **Public Base URL** the same so existing share links still resolve.

## Reverse proxy and public URL

To share links outside your LAN, put KeyShelf behind HTTPS (Nginx Proxy Manager, Caddy, Traefik, SWAG, or Tailscale Serve/Funnel) and set:

- **Public Base URL** = `https://keys.example.com`
- **Behind reverse proxy** = `1`

The proxy must forward the original host and client address (for Nginx: `proxy_set_header Host $host;` and `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`). Keep `/admin` protected if the instance is internet-facing — KeyShelf itself has one admin login with rate limiting, but an extra proxy-level restriction or VPN is sensible.

**SWAG (linuxserver.io):** use the ready-made subdomain template at [`docs/swag/keyshelf.subdomain.conf`](https://github.com/DiziWizi/unraid-templates/blob/main/docs/swag/keyshelf.subdomain.conf) — save it as `/mnt/user/appdata/swag/nginx/proxy-confs/keyshelf.subdomain.conf`, reload SWAG, point DNS at it, and set the two variables above. Match `$upstream_app` to your container name (Unraid default `KeyShelf`; compose `keyshelf`). Do not put forward-auth in front of the whole site if you use share links; SWAG’s `proxy.conf` already forwards the required headers.

## Optional: ntfy approval notifications

If you enable approval gates on share links, KeyShelf can push a notification to [ntfy](https://ntfy.sh) when a recipient requests access:

1. Set **ntfy server URL** and **ntfy topic** (and **ntfy token** if your topic is protected).
2. Apply/restart the container.
3. In **Admin → Settings → Notifications**, check the status shows enabled and press **Send test notification**.
4. Notifications use the durable outbox (retries/backoff/dead-lettering, survives restarts) with a per-link 10-minute approval cooldown, durable duplicate-request suppression and admin links built only from **Public Base URL** (omitted when unset). The **Requests** badge and the page polling remain the source of truth. Messages never include share tokens, codes, item titles or the ntfy token.

Approval only works on share links that also require an identifier gate. Since v0.4.0 the same ntfy settings also deliver per-share redeem notifications and the optional expiry digest (see Sharing controls above); redeem/digest messages are queued without blocking the action and never include codes or tokens.

## Webhooks — Discord first-class (v0.6.0)

**Settings → Webhooks** adds up to 10 admin notification destinations, independent of ntfy:

- **Discord (rich embed):** configure display name, avatar URL, accent colour (default `#e3b25a`), request button label, field visibility (Link / From / Identifier / Redeemed by / Item), and an opt-in User or Role ID mention. `@everyone`/`@here` can never fire.
- **Generic JSON:** POST `{event,title,body,url,at,data}` with optional HMAC-SHA256 `X-KeyShelf-Signature` (set a signing secret).
- **Events:** access requests, key redeemed (per-share notify toggle still applies), expiry digest, plus v0.6.3 groups: share first viewed, share revoked, stock low/out of stock and security lockouts (admin login/PIN). Each destination has its own checkboxes; legacy webhooks keep the new groups off until edited. Buttons deep-link to admin pages (`Review requests`, `Open share`, `Open inventory`, `Open Settings`, `Open sign-in`).
- **Secrets:** webhook URLs and signing secrets are encrypted at rest using the app secret, masked in the UI and never logged. Back up `secret.key` with the database or stored webhooks cannot be decrypted.
- **Delivery:** durable outbox with retries/backoff/dead-lettering (admin history under `/admin/notifications`); 8 s timeout, redirects disabled, one 429 retry (≤5 s), per-webhook status (`ok`/`failed` + short error + date) and audit events. Outbound admin links use only **Public Base URL** and are omitted when unset. Never sends codes, share tokens, claim cookies or secrets. Requests badge and polling remain the source of truth.

## Apprise API destination (v0.6.5)

**Settings → Webhooks** Type now includes **Apprise API** alongside Discord and Generic JSON, for administrators who run an [Apprise API](https://github.com/caronc/apprise-api) server (no Apprise runtime, SMTP, Slack or SMS is bundled in KeyShelf):

- **Endpoint URL:** an http(s) Apprise API endpoint, either `/notify` (stateless; target URLs required) or `/notify/{key}` (saved Apprise configuration). No userinfo, query or fragment; host required; max 2048 characters.
- **Apprise target URLs:** optional with `/notify/{key}`, required for `/notify`; one Apprise service URL per line or comma-separated (trimmed, up to 20 entries / 4096 chars, no control characters). The field is never echoed after saving; leave it blank when editing to keep saved target URLs.
- **Secrets:** endpoint URLs and target URLs are encrypted at rest separately (endpoint with the existing webhook URL sealing, targets with an Apprise-specific AAD), never rendered after saving and never logged. Cards label the kind **Apprise** and show only the masked endpoint host, events and last status. Leave the endpoint URL blank when editing to keep the saved value.
- **Payload:** JSON `{title, body, type[, urls]}` posted through the same 8 s / redirects-disabled / 4 KiB drain / one 429 retry transport as other webhooks, with no HMAC signature. `type` is `success` for redeems, `warning` for low stock and security lockouts, `failure` for out of stock, and `info` for everything else (including tests). `urls` is included only when target URLs are configured; the click URL is appended to the body if it is not already there. Discord formatting and the generic signing secret are ignored for Apprise entries.
- **Delivery:** uses the existing schema v6 durable outbox, event checkboxes, quiet hours, retries/backoff, notification history and per-destination status. **Send test** renders as a normal Apprise notification. No codes, share tokens or claim cookies are sent.

## UI audit fixes (v0.7.2)

Hidden controls now stay hidden on the browser/push settings and approval-pending page; long inline code/URL examples wrap and webhook help is type-specific; the mobile Settings TOC shows all six groups in two wrapping rows (static at ≤360px); coarse-pointer/mobile buttons, chips and disclosures meet 44px targets; Settings group notes are one-line; one delivery-history link remains; share-default and pending copy clarified.

## v0.20.3 — Preview cap, archive, expiry emails, notes

Approval previews cap at 8 cards with a Show more disclosure and item/key counts. Requests adds a 30-day Recently decided archive, bulk confirmations, an expiry preview count, optional requester messages, and expired-request emails using the new Request expired template. Schema v16.

## v0.20.2 — Request controls and bulk decisions

Requesters can cancel pending requests; admins can set automatic pending-request expiry, bulk approve/deny or approve all pending requests, and see key titles in the Requests list. Approval previews gain accessibility and browser checks. Schema v15.

## v0.20.1 — Approval request preview

Approval-gated request and waiting pages now show a read-only list of available keys below the request card and separator, marked **Approval required** with no redeem controls until approved.

## v0.20.0 — Contact email, requester email lifecycle and templates, SMTP polish

Approval-gated links that require an email address now store a separate contact email: with the identifier label set to `Email` the single field works as before, while any other label (for example Discord username) shows the identifier field plus a required Email address field. Admin Requests and request notifications show the contact email when it differs, and Share defaults has a **Require email address by default** option. Existing require-email requests are backfilled by the schema v14 migration.

Requesters now get a confirmation email when their request is received and a “not approved” email if you deny it, alongside the key-ready email on approval (when SMTP or an Apprise `mailto://` target is configured; received/ready emails also need `KEYSHELF_BASE_URL`). All three messages are editable further down the Email (SMTP) panel under **Requester email templates** with `{owner}`, `{link}`, `{email}` and `{label}` placeholders — blank fields use the built-in plain-text defaults.

Share detail and the Requests page show whether requester email can send (SMTP on, Apprise email on, or not configured with a Settings link). **Send test email** sits inside the SMTP form and works with unsaved values, preserving your fields on error. A new **Keep admin email alerts generic** toggle strips identifiers, link names and owners from admin SMTP alerts while leaving requester emails untouched.

## v0.19.2 — UX-check fixes

Follow-ups from the notification/email UX check: in the Share sheet, ticking **Require email address** first now checks approval and identifier too (it previously un-ticked itself). The email gate only says “We'll email you when your request is approved” when SMTP or an Apprise mailto target and `KEYSHELF_BASE_URL` are configured; otherwise it asks you to keep the page open. Pending-request copy no longer tells you to keep the page open and close it at the same time when email is active, and browser notifications are presented as an extra. The failed-delivery warning sits in its own slim bar under the admin header (“N deliveries failing”), fixing desktop wrapping and the mobile brand overlap. The Requests test button no longer touches the empty-state box. Share detail checkboxes behave like the Share sheet and lock the identifier label to Email while Require email is on; gate summaries read “Email required + approval”. Notification history stops repeating destination labels and links to email settings; the SMTP panel shows an incomplete state when needed, has a conditional password placeholder and less repetitive copy; failure banners read cleanly; and the missing-Steam-App-ID chip meets the 44px mobile target.

## v0.19.1 — Requester key-ready email template

The email sent when an approval-gated request is approved now uses a branded plain-text layout: subject “Your KeyShelf key is ready”, headline “KeyShelf — your key is ready”, the share link on an indented line, `Requested as:` with the requester's email, a note that the link is personal and shouldn't be forwarded, and a footer “— KeyShelf (self-hosted by <owner>)” using the share's owner name (or the global owner). No codes are included, the link is still built from the encrypted share token at delivery time, and SMTP/Apprise delivery rules are unchanged.

## v0.19.0 — SMTP email channel and requester emails

Settings → Notifications now includes an **Email (SMTP)** panel: enable email alerts, set host, port, STARTTLS / implicit TLS / none, optional username and password (stored encrypted and never shown again), From and To addresses, and event groups, then press **Send test email**. SMTP joins ntfy, webhooks and Web Push as a notification channel and is counted in the Requests alert-readiness line and the summary pills; `keyshelf rekey` re-encrypts the stored SMTP password.

Approval-gated share links gain a **Require email address** option (it needs **Require my approval** and changes the identifier gate to Email). Requesters type a validated email address; the pending page tells them when an email will arrive, and an already-approved email can open the link again from a new browser. When you approve the request, KeyShelf sends a generic “your KeyShelf key is ready” email containing the share link (built at send time, no codes) using your SMTP settings, or an enabled Apprise webhook with a `mailto://` target if SMTP is off. If neither transport is configured (or `KEYSHELF_BASE_URL` is unset), approval still succeeds and the flash says the requester email was not sent.

## v0.18.9 — Notification polish

The collapsed Settings → Notifications summary now shows whether request alerts are configured (**request alerts on/off** — from ntfy, a requests-enabled webhook or an admin push device) and the admin push state (**push N (M failing)** or **push off**). Whenever any notification delivery is failing or dead, every admin page shows a compact warning link in the header that leads to delivery history (previously this was only visible on Inventory). The empty delivery-history page now links to Settings → Notifications and the Requests page.

## v0.18.8 — Push device health and recipient opt-in

Settings → Notifications now lists registered admin push devices with creation time, last successful push, last attempt and last error, flags devices whose last delivery failed, and adds a per-device **Remove** button (recipient subscribers can't be removed this way). On the pending-request page, "Notify me when approved" is remembered in localStorage across tabs, shows how many devices are subscribed, spells out the iPhone/iPad Add-to-Home-Screen steps, and a successful subscription triggers a one-off confirmation push so you know the server path works. Admin request and reminder push notifications now include the number of waiting requests (for example "2 access requests are waiting for approval.") while staying free of identifiers.

## v0.18.7 — Request alerting reliability

The Requests badge, Inventory pending count, browser-tab `(N)` prefix and installed-app badge now update live on every admin page (every 20 seconds) even when browser notifications are not enabled; the `/admin/requests` page adds a "new request arrived — Reload list" bar. The Requests page shows whether any channel actually carries request alerts (ntfy, webhooks, admin push devices with last-success/failing state) with a setup callout and Settings links when none is configured, a failure banner if the latest request alert failed or died, and a **Send test request alert** button. Approval reminders now default to 4 hours when unset, repeat every N hours until decided (up to 5 reminders, stopped after 7 days), add a per-request **Remind me** button and show how long each request has waited. Two people requesting the same link within ten minutes now both notify (the per-link cooldown no longer applies to new requests).

## v0.18.6 — UX audit accessibility and mobile fixes

Every page now has a `<main>` landmark, one `<h1>` and a skip-to-content link on admin/share/me pages; share ticket titles and Settings group headings sit at h2 so heading order no longer skips. Dialogs trap Tab and restore focus to their trigger on all pages (share redeem/conflict and every admin sheet, not only `/me`). The share-detail PIN section has one label for its select, `role="search"` wraps only the share search field, and ARIA labels are attached to real roles. Hide redeemed, Hide owned and Expiring ≤7d keep constant labels with `aria-pressed` reflecting state; copy buttons announce Copied/Copy failed politely and error toasts use `role="alert"`. The toolbar chip label meets 4.5:1 contrast in light and dark themes. On phones the pool state badge stays visible, the pool action buttons (Share, Codes, Add code, ⋯) fit on one row at 390px and 320px, and the import file input is a 44px target.

## v0.18.5 — UX audit copy and recovery polish

Copy feedback is honest: a denied clipboard shows **Copy failed** with a manual-copy hint instead of Copied, and admin error toasts translate raw error tokens into sentences. The Requests page no longer says the badge is the only notification; the share-detail expiry hint drops its duplicated "end of day" clause (only shown for 23:59 expiries) and the poster meta stops repeating "Expires". Empty/dead-end states point the recipient to the owner. **Connect Steam account** replaces "Upgrade with Steam"; `/me` labels Show key / Show link / Show instructions per kind; **No backups yet** replaces the old backup wording; a jargon pass covers Platforms, Activity, Notifications and Settings; browser tabs use human titles; instruction/link counts are pluralised; the phrase page has one skip label and focuses the three-word confirmation; the share footer is reworded, the duplicate ntfy rule removed, pool menu items renamed, and PIN or password copy is consistent.

## v0.18.4 — UX audit fixes (behaviour and layout)

Copy link, revoke/deny/delete confirmations and the share QR preview/download/poster now work on Shares, Share detail, Requests and Settings (previously only Inventory had the JS data node). After a pool redeem or Show key the revealed code scrolls into view and takes focus, including on phones. The recovery-phrase grid switches to two columns on phones so words don't break mid-word. The PIN gate accepts word passwords without a 12-character cap and is labelled **PIN or password**. Refreshing after a PIN, identifier, add-key or backup-settings validation error redirects instead of returning 405; gate errors refocus the field; an invalid backup directory keeps its value. Needs-attention low/out-of-stock and expiring links open real inventory filters. CSV import preview counts match the visible rows and duplicates are listed only under skipped. The Shares list drops the unlabelled pool-count numeral, admin counts say **tickets**, and redeemed link/instructions tickets move to **Redeemed & expired** with Hide/Show redeemed.

## v0.18.3 — CSV update mode

Import CSV now offers **Update existing titles** alongside the default create mode. It matches titles ignoring case/spaces, adds new codes without overwriting existing ones, merges notes/instructions, updates supplied tags and future expiry, and fills missing Steam App IDs; preview reports new/updated/skipped counts.

## v0.18.2 — Phrase confirmation, export, QR/poster

Recovery phrase creation can confirm three random words or skip. Signed-in My keys can export a CSV (current phrase + secrets confirmation). Share detail downloads QR SVG/PNG and prints a share poster.

## v0.18.1 — Backup verification and maintenance

Off-box copies are checksum-verified; **Verify backups** checks local/off-box snapshots. Backup/copy/verify failures can notify through webhook/Apprise/ntfy/push Security alerts. Activity prune preview shows eligible counts; **Compact database** compacts SQLite behind re-auth.

## v0.18.0 — Activity retention and export

Settings → Data now sets activity-log retention days, prunes old activity manually (reauth), and exports activity CSV; daily pruning runs while the container is up. CI covers public dark mode, 200% zoom and keyboard focus.

## v0.17.0 — Phrase printing and share filters

Recovery phrase can be printed or all words copied; share pages gain platform/tag chips and an Expiring ≤7d filter with a live result count; seasonal footers use proper dark-mode colour tokens.

## v0.16.3 — Hardening and off-box status

Deleting an account clears browser claim cookies; rotate/delete phrase attempts lock out after 5 failures/15 minutes. The Backups panel shows last off-box copy and adds Test copy path / Copy latest now.

## v0.16.2 — Off-box backup copies

Settings → Data → Backups now has an optional **Off-box copy directory**. Mount a secondary volume in the container (for example add an Unraid path mapping from `/mnt/user/backups/keyshelf` to `/offsite`) and enter `/offsite/keyshelf`; each successful backup is atomically copied there (0600) with the same retention count, and copy failures appear in Needs attention. Snapshots never include the encryption secret. CI browser checks now cover the full recovery-phrase lifecycle and Chrome for Testing is pinned.

## v0.16.1 — Share filter fix

Share search/sort/Hide used now initializes even when Steam sign-in is disabled.

## v0.16.0 — Share search and backup history

Share pages now include search by title/platform/tag, sort options, and Hide used. Settings → Data → Backups lists local snapshots with size/date and per-file Download/Delete plus an off-box copy reminder.

## v0.15.1 — CI browser packaging

Repackages v0.15.0 with CI browser-job fixes; no app or schema changes.

## v0.15.0 — Account lifecycle

Signed-in My keys now has **Account security**: **Sign out everywhere**, **Change recovery phrase** (requires the current phrase; signs out other browsers; shows a new phrase once), and **Delete account** (requires typed DELETE and current phrase when present; redeemed keys stay redeemed but unlink from the account). Schema v12 migrates automatically; back up `keyshelf.db` and the encryption secret before upgrading. CI also gains a real-browser job covering admin layout, push failure feedback, theme footers, redeem prompts and `/me` back links.

## v0.14.0 — Follow-up improvements

Backup failures surface in Needs attention, and the latest encrypted snapshot can be downloaded (re-auth required) for off-box storage. Recovery phrases created from a share auto-link current-browser claims. Share Steam matches get a Hide owned toggle; seasonal footers adapt to dark mode; `/me` shows the Steam profile name.

## v0.13.1 — OWNED stamp and push feedback

OWNED stamp is centered and larger on artwork. Background push enable failures (permission denied/dismissed, Brave blocking, slow service worker) now show actionable error messages instead of leaving the UI unchanged. Schema v11 unchanged.

## v0.13.0 — Share return path and redeem UX

`/me` now offers **Back to share** when reached from a share, preserved through sign-in/creation. Redemption shows an optional account prompt (recovery phrase and/or Steam sign-in with wishlist/library match mention). Steam matches are clearer: OWNED stamp overlay plus redeem warning, gold wishlist border/shine/sparkles; redeemer name defaults to Steam username and is remembered for the session.

## v0.12.1 — Status badge width

Admin Available/Redeemed pills now size to their content, so the text keeps capsule padding. Schema v11 unchanged.

## v0.12.0 — Automatic backups and testing fixes

Settings → Data now includes **Automatic backups**: enable daily or weekly local snapshots to `/data/backups`, choose how many to keep (1–30), see the last backup or error, and **Back up now**. Snapshots contain encrypted codes but never the encryption secret; keep `KEYSHELF_SECRET`/`secret.key` backed up separately. Also fixes the Steam sign-in checkbox not saving, adds **Use recovery phrase** to share-page footers, fixes admin Redeemed status dots, and removes duplicate state badges from matching code rows.

## v0.11.5 — Artwork thumbnails

Steam header artwork is no longer cropped in share tickets, the hero, or admin item/pool thumbnails: tiles use the true 460:215 ratio and admin thumbs use contain. Custom admin artwork is letterboxed rather than cropped. Schema v11 unchanged.

## v0.11.4 — Seasonal footer artwork

All seasonal footer illustrations (Autumn, Love, Winter, Spooky, Spring, New Year, Birthday, Summer) now display uncropped: wide screens tile the mirrored artwork at natural scale, while narrow screens show the complete scene scaled to fit. Schema v11 unchanged.

## v0.11.3 — Winter theme footer fix

Seasonal share themes no longer leave an empty strip below the footer artwork on short pages; share/gate pages fill the viewport and the footer sits directly above the ground art. Winter snow uses theme tokens, so it no longer stays white in dark mode. Schema v11 unchanged.

## v0.11.2 — Recovery-phrase UI polish

Merge copy duplicate fixed; irreversible merges/removals now show highlighted warning blocks and danger-styled buttons (merge label **Merge and delete the other account**). Recovery phrase entry wraps in a 3-row field and failed logins focus it; generated phrases show in a numbered grid with Copy primary; signed-out method CTAs have equal weight. Mobile merge counts stack and long action labels wrap inside the panel at 320px. Schema v11 unchanged.

## v0.11.1 — Merge existing Steam account / remove recovery phrase

If **Upgrade with Steam** points at a Steam ID that already has a KeyShelf account, KeyShelf shows a confirmation page with both key counts and merges the Steam-only account into the current account on confirmation. A Steam account that already has its own recovery phrase is not merged automatically. **Remove recovery phrase** requires Steam to be connected; removing it invalidates other phrase sessions, while the current browser stays signed in via Steam. Schema stays v11.

## v0.11.0 — Recovery-phrase accounts

`/me` (My keys) is now available even when Steam sign-in is off. Users can create a one-time 12-word recovery phrase or sign in with an existing phrase on another browser; redeemed keys are stored against the account and revealed on demand. Phrase accounts can optionally **Upgrade with Steam** from My keys to attach an unlinked Steam account (the phrase keeps working). Existing Steam accounts are not merged yet (v0.11.1). Back up the database after upgrading: schema v11 migrates automatically; `secret.key` is still required for encrypted codes.

## v0.10.1 — UX audit fixes

Corrected `/me` signed-out privacy wording, added share-page Steam sign-in feedback, focused/trapped `/me` reveal sheets and restored focus to the trigger, made Steam match status server-rendered/compact with state-aware copy and a Refresh cooldown toast, enabled owned/wishlist badges on Used & expired tickets, raised badge text to 12px, and replaced the raw SteamID with a short ID plus full-ID tooltip and 44px mobile link. Schema v10 unchanged. Set `KEYSHELF_BASE_URL` as before.

## v0.10.0 — Steam Phase B matches and “My keys”

`/me` is now **My keys** for cross-platform redeemed keys. Optional Steam matching adds subtle **In your Steam library** / **On your Steam wishlist** badges and a status/Refresh controls for signed-in share visitors. Owned badges need an optional Steam Web API key saved write-only in Settings → Integrations / Advanced (sealed, clearable, included in backup/rekey/doctor; requires the visitor’s Steam Game details to be public). Wishlist badges use Steam’s keyless public wishlist endpoint. Empty/private responses are shown as ambiguous, never “not owned.” No schema change (v10); backup/restore/doctor accept 1–10. Set `KEYSHELF_BASE_URL` as before.

## v0.9.0 — Optional Steam sign-in and My keys

Settings → Integrations / Advanced → Steam sign-in enables optional Steam OpenID sign-in (off by default). It requires `KEYSHELF_BASE_URL` set to the public URL; no Steam Web API key is needed, and Steam libraries/wishlists are not read. Share pages show a small optional “Sign in with Steam” line. Signed-in recipients can open `/me` to see keys redeemed while signed in across devices, reveal a still-redeemed key, sign out, or explicitly link unlinked redemptions from this browser. Unknown/old anonymous redemptions on other devices can’t be recovered. Schema v10 adds `redemptions.steam_id` (auto-migrates; back up first; backup/restore/doctor accept 1–10).

## v0.8.0 — TOTP, step-up re-auth, Needs attention, bulk actions, duplicate guard

Settings → Security → Two-factor sets up optional TOTP (local QR/manual key, 10 recovery codes). Sign-in asks for a 6-digit code after the password. Sensitive actions (password change, CSV export, admin reveal, deletes) require a 10-minute step-up re-auth. Lost authenticator: run `keyshelf reset-password`, which resets the password and clears TOTP enrollment and pending setup.

Inventory shows Needs attention (pending requests, low/out-of-stock pools, expiring ≤7/≤30 days, failed notifications, last backup in `/data/backups`), supports bulk Tag/Expiry/Restore/Delete on selected pools, rejects duplicate codes on add/bulk/CSV with schema v9 `items.code_fp` (auto-migrates; back up first; backup/restore/doctor accept 1–10), and Share defaults includes a default theme.

## v0.7.7 — optional share-link themes

Each share link can choose an optional page theme: Winter (snow), Spooky (red-ember palette, ghost + jack-o’-lanterns), Love, Spring, Autumn, New Year, Birthday or Summer. Default is None. Decorations sit behind the tickets; page-end art scrolls with the page (not fixed), and particles/ghost respect reduced motion. Theme is editable from the share sheet and share edit page. Schema v8 adds `share_links.theme` (backup/restore/doctor accept 1–8); migration runs automatically on start — back up first.

## v0.7.6 — collapsed Share defaults, Test all destinations, probe modes

Share defaults is a collapsed submenu inside General. Webhooks offers **Test all destinations** with per-destination pass/fail results and folds secondary events under **More events**. The layout probe supports `--dark`, `--zoom 200`, `--all` and audits Share detail and the Share sheet.

## v0.7.5 — share detail grouping, Activity filters, composer

Share-detail edits use Link details / Access / collapsible Limits & alerts with a sticky Save bar. Activity filters by Redeems/Requests/Webhooks/Security with relative times and clickable item/link refs. The share sheet shows effective redeem-alert routing. Add-key fields beyond Title/Platform/Code sit under More options.

## v0.7.4 — webhook redeem alerts, brand mark, browser cards

Webhooks and Apprise now send redemption alerts whenever their own **Key redeemed** event toggle is enabled; the per-share **Notify me when a key is redeemed** toggle only controls ntfy for that link. Header brand marks on every page use the K-on-a-shelf favicon. Browser notifications are split into Page-open alerts and Background push (closed tab) cards.

## v0.7.3 — grouped share sheet, status pills, layout probe

The share sheet now groups fields under **Link details**, **Access** and a collapsible **Limits & alerts** section (auto-opens when non-default limits or redeem notifications are prefilled). Settings summaries show live status pills (ntfy, quiet hours, reminders, digest, webhook count). All Settings POST action URLs have GET redirects, and a repo layout probe is available: `node tools/layout_probe.mjs --base http://host:8080 --password '...'` (Node 22+, Chrome/Chromium) audits 390×844, 320×700 and 1280×900 admin pages for overflow, code-chip escape, visible `[hidden]` elements and sub-44px mobile controls.

## Settings layout (v0.7.1)

Settings now uses collapsed groups and always starts collapsed: **General** (open — Owner name and Share defaults), **Notifications** (collapsed — This browser & push, ntfy, Quiet hours, Approval reminders, Expiry digest submenus), **Security** (Change password), **Data** (CSV import/export), **About** (This instance) and **Integrations / Advanced** at the bottom (Webhooks & Apprise). Deep links and validation errors auto-open the target group; otherwise each page load resets to General open.

## Browser notifications — page-open (v0.6.1)

**Settings → Browser notifications** lets the admin enable system notifications on this browser/device (Enable: permission is requested only on click; Test; Turn off). While any KeyShelf admin page is open, enabled browsers poll every 30 s, update the Requests badge, and show a generic notification for new pending requests; clicking opens Requests. No offline cache or push subscription is used.

On approval-required links, the **Waiting for approval** page offers **Notify me when approved**; while that page stays open, an approved/denied/ended decision shows a browser notification before reloading. Works on desktop and Android browsers with permission over HTTPS/localhost; regular iPhone/iPad Safari tabs do not support browser notifications (ntfy/webhooks cover closed-page alerts). No codes, tokens, identifiers or item titles appear in notification text.

## Closed-tab Web Push (v0.6.6)

**Settings → Browser notifications → Background push (closed tab)** adds standards-based Web Push (RFC 8291 `aes128gcm` + RFC 8292 VAPID, built into KeyShelf with no extra container or push server). Enable background push on a device to register the service worker and subscribe this browser/device to new access requests and approval reminders while no KeyShelf tab is open; **Test push** queues a test through the durable outbox; **Disable background push** unsubscribes that browser. Permission is requested only when you click. iPhone/iPad require **Add to Home Screen (iOS 16.4+)** for Web Push; regular Safari tabs keep page-open alerts and polling as fallback.

- **Recipients:** on approval-required links the **Waiting for approval** page's **Notify me when approved** button now registers a closed-tab push subscription tied to that request (using the share link and request cookie). The page then shows **Notifications on — you can close this page.** with **Turn off notifications**. On approve/deny the recipient gets a generic approval/denial push; its click opens the share page. No codes or identifiers are included.
- **Scope:** background push delivers new access requests and approval reminders (plus recipient approve/deny decisions). The broader page-open event groups (share views/revokes, stock, security) remain page-open only. ntfy, webhooks and Apprise remain available for other closed-page alerts.
- **Secrets:** subscription endpoints and browser keys are encrypted at rest; the VAPID private key is sealed and never shown. Set `KEYSHELF_VAPID_SUBJECT` (mailto: or https:) to a real contact so push services do not reject the VAPID subject; the default is `mailto:keyshelf@localhost`.
- **Upgrade:** schema v7 (transactional migration adds `push` delivery kind and `push_subscriptions`). Back up first as usual; backup/restore/doctor accept 1–10. Web Push requires HTTPS (or localhost) in the browser. Real Android Chrome / iPhone Home Screen delivery depends on the browser push service (FCM/APNs) and should be checked once manually after enabling.

## Maintenance and security fixes (v0.6.7)

- **Rekey/doctor/restore completeness:** `keyshelf rekey`, `doctor` and `restore` now cover every sealed value — item codes, share tokens, the sealed `webhooks` document (and nested endpoint/signing-secret/Apprise target ciphertexts), sealed `ntfy` and `web_push_vapid` settings, and `push_subscriptions.subscription_ct`. `doctor` prints a `sealed values` check; `rekey` refuses with no partial rotation if any sealed value cannot decrypt; `restore` rejects backups with undecryptable sealed values, and config/settings decrypt correctly after rotation.
- **Outbound notification links:** ntfy, webhook, Discord, Apprise, Web Push and scheduled/reminder/test messages build admin click links only from **Public Base URL** (`KEYSHELF_BASE_URL`), omitting them when unset; a spoofed request Host on a public share page cannot leak into outbound messages.
- **Alerts/UX:** approval reminders now appear in the admin browser feed even with no external destination configured; page-open request/reminder alerts are suppressed while this browser has an active background push subscription and use matching `ks-request`/`ks-reminder` tags; explicit checkboxes let you clear a saved ntfy token, generic signing secret or Apprise target URLs (leaving the field blank still keeps them). Web Push endpoints require public https addresses, and shutdown cancels slow in-flight deliveries promptly while keeping queued rows durable. Schema stays v7; no new variables or image tag changes.

## Notification events and browser polish (v0.6.3)

- **Per-destination events:** Settings → Webhooks and the ntfy form now have checkboxes for seven event groups: Access requests, Key redeemed, Expiry digest, Share first viewed, Share revoked, Stock low/out and Security lockouts. New webhook forms default lifecycle/stock/security on with share views and digest off; legacy saved webhooks and legacy/env-managed ntfy keep the new groups off until you tick them. Events with no subscribed destination are never queued.
- **What triggers them:** share first viewed fires once, only after gates are passed (PIN/identifier/approval pages do not count); share revoked fires once when an active link is revoked; low stock fires when a pool drops to 1 available item and out of stock at 0; admin login lockout and PIN lockout fire once per 15-minute lockout window. No viewer IP, PIN, code, share token or secret is included.
- **Rendering:** Discord gets embeds/buttons for the new events (share Link/From/time; stock Item/Platform/Remaining; generic security lockout alert); generic JSON adds `gate`/`remaining` only when relevant; ntfy gets readable text. Delivery failures are logged/audited only and never fan out as new notifications.
- **Browser notifications:** Settings adds per-device event groups — New access requests, Security alerts, Share activity and Stock alerts (all on by default). Admin pages poll `/admin/browser/feed` for pending request IDs plus safe recent event items, baseline existing IDs on first run and never replay events from before enabling. Settings and pending-page copy explain page-open-only delivery, permission, blocked and unsupported states; permission is still requested only when you click Enable or Notify. No schema migration; schema stays v6.

## Scheduled events and quiet hours (v0.6.4)

- **Share expiry alerts:** when an active share link passes its expiry, KeyShelf records one `share.expired` event and sends one alert to destinations with **Share revoked** (Lifecycle) enabled. The alert shows the link label, owner, expiry time and an admin share-detail link — never the share token or a code. A saved baseline means links that had already expired before upgrading are not blasted; links that expire while the container is stopped are caught up on the next check. Revoked links and never-expiring links are ignored.
- **Approval reminders:** **Settings → Approval reminders** optionally reminds you when access requests have been pending longer than a threshold (0 = off default; 1–168 hours). One reminder is sent per request, routed through the **Access requests** event group, showing the link label, owner, identifier, pending-since time and a `/admin/requests` link. Decided requests never remind; no code, token or PIN is included.
- **Quiet hours:** **Settings → Quiet hours** holds non-urgent notifications during a daily window in the container timezone (off by default; start/end are 24-hour HH:MM, start must differ from end; overnight windows such as 22:00–07:00 work). Held alerts stay in the durable outbox and deliver when the window ends, including after a restart. Held kinds: share first viewed, share revoked, share expired, stock low/out and expiry digest. Urgent alerts always send immediately: access requests, approval reminders, key redeemed, admin login/PIN lockouts and test notifications. Per-destination event checkboxes still apply. No new channel or schema migration; schema stays v6.

## Sharing controls, defaults and expiry digest (v0.4.0)

- **Redeemer prompt (per share):** Off, Optional or Required. The recipient's confirm sheet asks for a single-line name (max 80 characters); a satisfied identifier gate prefills it. Required is checked in the browser and again by the server. The answer is stored on the redemption and shown in admin inventory, share detail and Activity, preferring it over the gate identifier.
- **Notify me when a key is redeemed (per share):** one durable-outbox notification per successful redeem with the share label/owner, item title, platform, redeemer (or "someone") and display-timezone time. It never includes the code, share link or any token, and retries by the browser that already claimed the key do not notify again. Shows an inline hint when no destination is configured; admin click links use only **Public Base URL** when set.
- **Redemption caps (per share):** optional positive integers for **max total** and **max per recipient**; blank means unlimited. Caps are checked inside the redeem transaction and a capped attempt returns a limit message with no code. You can lower a cap below the current count — existing redemptions are grandfathered. At the total cap the page keeps any claimed key's reveal controls and disables Redeem; at the per-recipient cap only that recipient's Redeem buttons disable. **Make available again** (restore) deletes the redemption and releases the quota. Per-recipient identity is an opaque `ks_rcpt` browser cookie (about a year, HttpOnly) hashed with the instance secret; if cookies are unavailable the server hashes the client IP (trusted-proxy rules apply behind **Behind reverse proxy**). Only the hash is stored — never the raw IP or cookie value. Clearing cookies or changing networks changes the identity, so treat per-recipient caps as a courtesy limit; max total stays a hard limit. Legacy redemptions count toward max total only.
- **Settings → Share defaults:** default link expiry (Never/1h/24h/7d/30d, initial 7 days; also used when a share is created without an explicit expiry), default identifier gate + label ("Name or email"), default require-approval (implies identifier), default redeemer prompt, default notify-on-redeem, and default caps. The share sheet prefills them; each share edit shows its own current values.
- **Settings → Expiry digest:** off by default; lead days 1–90 (default 7); cadence daily at 09:00 or weekly on Monday at 09:00 in the container **Timezone**; shows ntfy status and the last sent period. It lists available keys expiring within the lead window, closest expiry first, up to 20 lines then "and N more", with dates in each key's stored timezone, via the existing ntfy queue. It includes no codes/tokens, is deduped per day/week in Settings, catches up on the next ~10-minute check if the container was down at 09:00, and skips cleanly (without recording a send) when ntfy is not configured or nothing is expiring.

## Pooled tickets, tags, embeds and dates (v0.5.0)

- **Inventory pools:** the admin list shows one row per title/product pool, with its platform, tag badge, available and total code counts (plus link/instructions counts when present), and the expiry range across available dated codes (earliest to latest; the server renders DD/MM/YYYY and the browser localizes it). **Codes (N)** expands the row into individual items where you can edit expiry date/expiry note/admin note/redeem URL override/instructions/platform details, mark redeemed, restore, or delete. Pool actions (**Share**, **Add code**, edit pool title/tag, edit pool details, mark one code redeemed, delete pool) live on the row. **Mark redeemed** at pool level consumes the earliest-expiry available code.
- **Pool-live sharing:** creating a share selects pools, not individual codes. New codes added to a shared title appear on active links immediately; editing a share changes gates and settings, not membership. Deleting a pool removes it from links.
- **Recipient page:** each code pool is one ticket showing `N available` and the earliest available expiry only; Redeem takes the nearest-expiry code. A browser that claimed codes from a pool sees **Show key** controls; when a pool has no available codes it appears under Used & expired with redeemed/expired counts. Link and instruction items stay separate tickets. Existing v0.4.0 share tabs should be refreshed once after upgrading (the redeem route changed).
- **Tags:** the composer's Tag select defaults from the selected platform's Default tag (edited in Platforms). Pool tags are `games`, `software`, `coupon` or `in_app`; changing a pool tag is audited. Bulk paste accepts an optional 6th field (`Title | Platform | Code | Expiry | Store | Tag`). CSV export has a **Tag** column; CSV import accepts **Tag** or **Category**: blank keeps an existing pool's tag (new pools use the platform default), explicit non-blank tags update the pool and are audited, an invalid tag is a per-line problem, and conflicting non-blank tags for the same pool in one file block the whole import. The inventory has a tag filter and search matches tags; badges appear on admin and share tickets.

- **Steam App IDs after CSV import (v0.5.4+):** Import CSV resolves missing Steam App IDs automatically (best-effort). For pools imported earlier or titles Steam could not match, use **Find missing Steam App IDs (N)** in the Inventory stats row to search Steam by title; existing App IDs are never overwritten, and unmatched titles stay editable via the pool ⋯ → Edit pool details.
- **Embeds and unfurls:** share pages use Discord rich metadata (`og:type=rich`) with the 192×192 “K on a shelf” thumbnail and a dynamic title/description: share label + `shared by Owner`, unique item count, available count, link expiry and “Keys stay hidden until someone redeems.” (Discord Markdown bold/italic on Discord; plain `twitter:description` for X). Active gated links (PIN, identifier or approval) show only `Private key share from Owner`, unique item count, gate type (`PIN required`/`Approval required`) and “Keys stay hidden until unlocked.” — never the label, item titles, available counts or codes; revoked/expired/gate/error pages stay generic **KeyShelf**. Set **Public Base URL** and serve HTTPS so previews resolve absolute URLs correctly.
- **Localized dates:** displayed dates (pool range, earliest expiry, ticket expiry/link/redeemed labels) render in the browser locale using the stored timezone without shifting the date; the server fallback stays readable if `Intl` is unavailable. ISO dates in inputs, API and CSV are unchanged.
- **Expiry digest:** the digest now lists pools (count + earliest available expiry), not individual keys, capped at 20 pools. `keyshelf shares list` adds a `POOLS` column. Schema v5 migrates automatically from v4/v3/v2/v1; back up first.

## Health, logs and version

- **Health check:** the image defines a Docker healthcheck that runs `keyshelf healthcheck` → `GET /healthz` (which pings the database). `/healthz` returns `{"ok":true,"version":"vX.Y.Z"}` or `503 {"ok":false,…}`.
- **Logs:** Docker → Logs. Log rotation is configured by the template (`json-file`, 10 MB × 3). Share tokens are redacted in request logs.
- **No shell:** the image is distroless (no shell, no curl). The Unraid **Console** button will not open a shell; use **Logs**, the WebUI, and `docker exec keyshelf /keyshelf <command>` from the Unraid terminal for the maintenance commands below.

## Maintenance commands

Version 0.3.8 puts the operations commands inside the same static binary (`/keyshelf`). They need no shell or extra tools in the container: run **online** commands with `docker exec` while KeyShelf is running, and **offline** commands with a one-shot `docker run` after stopping the container. Exit codes: `0` success, `1` failure, `2` usage error. Nothing prints share tokens, codes, admin password hashes, `secret.key`, `KEYSHELF_SECRET`/`KEYSHELF_NEW_SECRET` or ntfy tokens — the only intentional outputs are the one-time password from `reset-password` and the URL from `shares url`.

Unraid's template creates the container as root (`--user 0:0`) with `PUID`/`PGID` in its environment, so `docker exec` also runs as root and the CLI itself drops to `PUID:PGID` before touching `/data` (write commands chown `/data` first; read-only ones drop without chowning). You do not need to pass `--user` to `docker exec`.

> **Container name:** replace `keyshelf` in every example below with your container's name from **Docker → Docker tab** (the template's default on Unraid is `KeyShelf` unless you changed it at install; the compose example names it `keyshelf`). `docker exec` and `docker stop` are case-sensitive. `docker ps --format '{{.Names}}'` lists the exact name.

### Online commands (container running)

```sh
docker exec keyshelf /keyshelf doctor
docker exec keyshelf /keyshelf backup
docker exec keyshelf /keyshelf backup --with-secret
docker exec keyshelf /keyshelf backup --out /data/backups --with-secret
docker exec keyshelf /keyshelf reset-password
docker exec keyshelf /keyshelf shares list
docker exec keyshelf /keyshelf shares url 3
docker exec keyshelf /keyshelf shares revoke 3
```

- **`doctor`** — read-only diagnosis: version, effective config (base URL set/unset, proxy, ntfy enabled — never values), appdata/`secret.key` owner and mode, database open + `PRAGMA integrity_check` + schema version (5 in v0.5.0) + row counts, canary decrypt with the current secret, admin password present, server lock held. Prints `[ OK ]`, `[WARN]`, `[FAIL]` lines; exits `1` if anything is `FAIL`, otherwise `0` (warnings do not fail). It creates nothing (no secret, lock file, WAL or SHM), so it is safe to run any time. If you open a bug report, paste its output (it contains no secrets, share links or codes).
- **`backup [--out DIR] [--with-secret]`** — consistent snapshot while the server runs (`VACUUM INTO`), integrity-checked, written to `/data/backups/keyshelf-YYYYMMDD-HHMMSS.db` (mode 0600, UTC timestamp, `-1` suffix if a file with that name exists). `--with-secret` also copies `secret.key` as `secret-<timestamp>.key` (0600) and warns that the pair decrypts every code. An env **Encryption secret** (`KEYSHELF_SECRET`) cannot be copied — the command warns and still succeeds; store that value yourself. `--out DIR` changes the directory (inside the container; keep it under `/data` or mount a volume).
- **`reset-password`** — forgot the admin password? This generates a new random password, stores its argon2id hash, signs out every existing admin session/cookie, records `Password reset (CLI)` in Admin → Activity, and prints the new password **once** to your terminal. Sign in at `/admin/login` with it. It needs an existing database (it will not create one).
- **`shares list`** — table of share links (id, label, state active/revoked/expired, item count, gates such as `pin`, `id (Email)`, `approval`, `expires 2027-01-02`, created date), newest first. No tokens.
- **`shares url <id>`** — prints the full share URL. Requires **Public Base URL** (`KEYSHELF_BASE_URL`) to be set in the template; without it the command errors rather than printing something wrong. A revoked link prints its URL plus a `revoked` note.
- **`shares revoke <id>`** — revokes a link immediately (recorded in Activity); running it twice says “already revoked”.

### Offline commands (stop the container first)

`restore`, `rekey` and `vacuum` rewrite the database or the key file, so they only run while the server is stopped. The running server holds an advisory lock on `/data/keyshelf.lock`; if you forget to stop it, these commands exit `1` with **`KeyShelf server appears to be running; stop the container first`** and change nothing. Use the same image tag as your container and the same appdata path, `PUID`/`PGID` and environment as the template (in particular **Public Base URL** and **Encryption secret** if you set them):

```sh
# 1. stop the container
docker stop keyshelf

# 2. one-shot maintenance container (same appdata, same PUID/PGID/env as the template)
docker run --rm --user 0:0 -e PUID=99 -e PGID=100 \
  -v /mnt/user/appdata/keyshelf:/data \
  ghcr.io/diziwizi/keyshelf:v0.6.7 \
  restore /data/backups/keyshelf-YYYYMMDD-HHMMSS.db --force

#    rekey instead of restore:
docker run --rm --user 0:0 -e PUID=99 -e PGID=100 \
  -v /mnt/user/appdata/keyshelf:/data \
  ghcr.io/diziwizi/keyshelf:v0.6.7 rekey

#    vacuum instead of restore:
docker run --rm --user 0:0 -e PUID=99 -e PGID=100 \
  -v /mnt/user/appdata/keyshelf:/data \
  ghcr.io/diziwizi/keyshelf:v0.6.7 vacuum

# 3. start the server again
docker start keyshelf
```

(If you changed PUID/PGID in the template, use your values instead of `99`/`100`. If the template has **Encryption secret** (`KEYSHELF_SECRET`) set, pass `-e KEYSHELF_SECRET=...` to the `docker run` line: `rekey` needs it as the old key and `restore` needs the same secret to decrypt the backup's canary. `vacuum` needs no secret or config.)

- **`restore <backup.db> --force`** — replaces the live database with a validated backup. `--force` is mandatory. The backup must be a regular file, pass `PRAGMA integrity_check`, come from a supported schema and be encrypted with the **current** secret (its canary and every sealed value must decrypt/validate) — a backup made before a `rekey`, with a different `KEYSHELF_SECRET`, or with a corrupt sealed value is refused with a clear message and nothing changes; there is no bypass. Before replacing, it writes a safety copy of the current database (and `secret.key` when file-based) to `/data/backups/pre-restore-YYYYMMDD-HHMMSS/`. On success it prints the restored path, counts, the safety copy and “Next step: start the container”. Schema migrations run when the server starts.
- **`rekey`** — rotates the encryption secret and re-encrypts every sealed value (codes, share tokens, the sealed webhooks document with nested URL/signing-secret/Apprise targets, ntfy settings, VAPID key and push subscriptions) in one transaction, after writing `/data/backups/pre-rekey-YYYYMMDD-HHMMSS/` (database snapshot + old `secret.key`). It refuses safely with no partial rotation if any sealed value cannot decrypt. Prints short sha256 fingerprints only (never the keys). Share URLs keep working because the token hash does not change. Two modes, driven by how the secret is configured:
  - **File mode** (no **Encryption secret** in the template; the key lives in `secret.key`): `rekey` generates a new key and writes `/data/secret.key` atomically (mode 0600). Just run it offline and start the container. Admin sessions are signed with the secret, so sign in again afterwards.
  - **Env mode** (**Encryption secret** / `KEYSHELF_SECRET` is set in the template — it wins over `secret.key`): `rekey` refuses unless you also provide the new key in `KEYSHELF_NEW_SECRET` (base64 of 32 bytes, e.g. `openssl rand -base64 32`). Run once with both — the printed instructions tell you to put the new value into **Encryption secret** and remove `KEYSHELF_NEW_SECRET` — then Apply/restart the container:
    ```sh
    NEW=$(openssl rand -base64 32)
    docker stop keyshelf
    docker run --rm --user 0:0 -e PUID=99 -e PGID=100 \
      -e KEYSHELF_SECRET="<current env secret>" -e KEYSHELF_NEW_SECRET="$NEW" \
      -v /mnt/user/appdata/keyshelf:/data \
      ghcr.io/diziwizi/keyshelf:v0.6.7 rekey
    # then set Encryption secret in the template to $NEW (remove KEYSHELF_NEW_SECRET) and start the container
    ```
    Env mode never writes `secret.key`.
- **`vacuum`** — checkpoints the WAL, runs `PRAGMA optimize`, `VACUUM` and `PRAGMA integrity_check`, and reports the database size and free-page count before and after. No secret needed. (`optimize`/ANALYZE can add a few internal stats pages, so a nearly empty database can grow slightly while a fragmented one shrinks.)

**Prune `/mnt/user/appdata/keyshelf/backups/`** occasionally: snapshots, pre-restore and pre-rekey folders (and `secret-*.key` copies from `--with-secret`) accumulate and contain your data and — when copied — the key that decrypts it.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Container won't start / exits immediately | Docker → Logs. If you changed PUID/PGID to invalid values (e.g. `0`), set them back to `99` / `100`. If the appdata path is not writable, confirm it is on a normal Unraid share (e.g. `/mnt/user/appdata/keyshelf`), not a read-only mount |
| Forgot the admin password | In the Unraid terminal run `docker exec keyshelf /keyshelf reset-password`. It prints a new random password once and signs out existing sessions. (The first-boot password line in Docker → Logs is only printed once.) Requires the container to be running and its database to exist |
| Offline command says “KeyShelf server appears to be running; stop the container first” | The server holds `/data/keyshelf.lock` while running. Run `docker stop keyshelf` first, then the `docker run … restore/rekey/vacuum` command, then `docker start keyshelf` |
| `keyshelf restore` says the backup is encrypted with a different secret | The backup's canary does not decrypt with the current `secret.key` / `KEYSHELF_SECRET`. Restore the matching secret first (or use a backup made with the current secret). A backup taken before `rekey` needs the old secret; `rekey` keeps it in `/data/backups/pre-rekey-…/secret.key` |
| `keyshelf shares url` says `KEYSHELF_BASE_URL` is not set | Set **Public Base URL** in the template (e.g. `https://keys.example.com`). The offline `docker run` form needs `-e KEYSHELF_BASE_URL=…` too |
| Shared link uses the wrong host or `localhost` | Set **Public Base URL** to your external URL and restart |
| Login/share cookies don't stick behind a proxy | Set **Public Base URL** to `https://…` and **Behind reverse proxy** to `1` |
| Login just returns to the login page (v0.5.0–v0.5.1) | Fixed in **v0.5.2**: update the container. Older builds marked the session cookie `Secure` whenever Public Base URL was `https://…`, so opening the Unraid WebUI button/LAN address over plain HTTP dropped the cookie. You can also open the public HTTPS URL instead |
| Port already in use | Change the host port mapping in Unraid (container port stays `8080`) |
| KeyShelf missing from Apps | Run **Apps → Update Applications**; newly added templates appear after the next Community Applications catalog build |
| ntfy test fails | Check the server URL starts with `https://` (or `http://` for LAN), the topic is valid, and the optional token is correct. Test the topic from another device |
| Address shows unhealthy | Docker → Logs; verify the appdata volume is writable and the disk isn't full; `/healthz` returns 503 when the database cannot be opened |

## Support

Open an issue in [DiziWizi/unraid-templates](https://github.com/DiziWizi/unraid-templates/issues) for template problems or doc fixes (include Unraid version, KeyShelf version from `/healthz`, and container logs). Never paste share links, codes, admin passwords, `secret.key` or `KEYSHELF_SECRET`.

## Container and image file structure

KeyShelf ships as a single static Go binary on a distroless base. There are no configuration files baked into the image and no shell — everything configurable is an environment variable, and everything persistent lives under `/data`.

```text
/  (read-only root filesystem at runtime)
├── keyshelf                  # the whole application: static Go binary (ENTRYPOINT)
│                             #   `keyshelf` serves; maintenance subcommands: healthcheck, version,
│                             #   doctor, backup, reset-password, shares list|url|revoke,
│                             #   restore <backup.db> --force, rekey, vacuum (v0.3.8)
├── data/                     # VOLUME /data — the only persistent path
│   ├── keyshelf.db           # SQLite database (items, shares, requests, events, admin hash)
│   ├── keyshelf.db-wal       # SQLite write-ahead log (while running; folded into .db on clean stop)
│   ├── keyshelf.db-shm       # SQLite shared-memory index (while running)
│   ├── secret.key            # generated on first start (mode 0600) unless KEYSHELF_SECRET is set
│   ├── keyshelf.lock         # advisory server lock (mode 0600) held while the server runs; offline commands refuse while held
│   └── backups/              # mode 0700; `keyshelf backup` snapshots, pre-restore-…/ and pre-rekey-…/ safety copies (0600) and --with-secret copies
├── tmp/                      # mounted as tmpfs at runtime (compose: tmpfs: /tmp; Unraid: --tmpfs /tmp)
└── etc/…                     # distroless base only: CA certificates (/etc/ssl/certs), passwd/group for nonroot
                              # no shell, no curl/wget, no package manager, no extra utilities
```

### Image facts

| Property | Value |
| --- | --- |
| Base image | `gcr.io/distroless/static-debian12:nonroot` (minimal Debian 12 userland + CA certificates) |
| Binary | `/keyshelf` — statically linked Go (`CGO_ENABLED=0`), stripped; version embedded at build time; also runs the maintenance CLI subcommands |
| Platforms | `linux/amd64`, `linux/arm64` |
| Download size | ≈ 7 MiB compressed (amd64 image layers; unpacked binary is ~15 MB) |
| Default user | `nonroot:nonroot` (`65532:65532`). The Unraid template starts as `0:0` only to chown `/data` to `PUID:PGID`, then drops privileges before the DB is opened |
| Ports | `8080/tcp` (HTTP; put HTTPS in front via a reverse proxy) |
| Entrypoint | `["/keyshelf"]` |
| Health check | `["CMD", "/keyshelf", "healthcheck"]` every 30 s (timeout 3 s, start period 5 s, 3 retries) |
| Persistent volume | `/data` |
| Logs | stdout/stderr (Docker `json-file` with 10 MB × 3 rotation via the template) |
| Configuration | environment variables only — see [Settings](#settings); nothing lives outside `/data` |

### Host ↔ container paths

| Purpose | Container path | Unraid / Compose |
| --- | --- | --- |
| Appdata (database + encryption key) | `/data` | Unraid: `/mnt/user/appdata/keyshelf` (template default); Compose: named volume `keyshelf-data` |
| Temporary files | `/tmp` | tmpfs (never persisted; safe to lose) |
| Web UI / API | `8080/tcp` | Unraid: mapped host port; Compose: `8080:8080` |

Because `/` is read-only at runtime, the container cannot write outside `/data` and `/tmp`; there is nothing else to back up or clean up. Backup and restore only `/data/keyshelf.db` and `/data/secret.key` (see [Data, backups and restore](#data-backups-and-restore)).
