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
- Encrypted at rest (AES-256-GCM; argon2id for passwords/PINs).
- Admin panel: inventory, shares, access-request badge with polling, platform manager, activity log, CSV import/export with masked preview, client-side QR codes, light/dark theme.
- Optional **ntfy** notifications when a new approval request arrives.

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

**Back up both files together.** Without `secret.key` (or the matching `KEYSHELF_SECRET`), existing codes cannot be decrypted. Stop the container before copying for a simple, consistent backup, or use Unraid's appdata backup plugin.

To restore: stop the container, replace `keyshelf.db` and `secret.key` in the appdata folder with your backup copies, then start it. To move to another server, copy the same two files.

## Reverse proxy and public URL

To share links outside your LAN, put KeyShelf behind HTTPS (Nginx Proxy Manager, Caddy, Traefik, SWAG, or Tailscale Serve/Funnel) and set:

- **Public Base URL** = `https://keys.example.com`
- **Behind reverse proxy** = `1`

The proxy must forward the original host and client address (for Nginx: `proxy_set_header Host $host;` and `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`). Keep `/admin` protected if the instance is internet-facing — KeyShelf itself has one admin login with rate limiting, but an extra proxy-level restriction or VPN is sensible.

## Optional: ntfy approval notifications

If you enable approval gates on share links, KeyShelf can push a notification to [ntfy](https://ntfy.sh) when a recipient requests access:

1. Set **ntfy server URL** and **ntfy topic** (and **ntfy token** if your topic is protected).
2. Apply/restart the container.
3. In **Admin → Settings → Notifications**, check the status shows enabled and press **Send test notification**.
4. Notifications are best-effort (queued, with a 10-minute cooldown per link and duplicate-request suppression). The **Requests** badge and the page polling remain the source of truth. Messages never include share tokens, codes, item titles or the ntfy token.

Approval only works on share links that also require an identifier gate.

## Health, logs and version

- **Health check:** the image defines a Docker healthcheck that runs `keyshelf healthcheck` → `GET /healthz` (which pings the database). `/healthz` returns `{"ok":true,"version":"vX.Y.Z"}` or `503 {"ok":false,…}`.
- **Logs:** Docker → Logs. Log rotation is configured by the template (`json-file`, 10 MB × 3). Share tokens are redacted in request logs.
- **No shell:** the image is distroless (no shell, no curl). The Unraid **Console** button will not open a shell; use **Logs** and the WebUI.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Container won't start / exits immediately | Docker → Logs. If you changed PUID/PGID to invalid values (e.g. `0`), set them back to `99` / `100`. If the appdata path is not writable, confirm it is on a normal Unraid share (e.g. `/mnt/user/appdata/keyshelf`), not a read-only mount |
| Forgot the admin password | Check Docker → Logs: the first-boot password line is only printed once. If it is gone, restore the appdata backup from when you knew it, or start with a fresh appdata folder (losing existing items) |
| Shared link uses the wrong host or `localhost` | Set **Public Base URL** to your external URL and restart |
| Login/share cookies don't stick behind a proxy | Set **Public Base URL** to `https://…` and **Behind reverse proxy** to `1` |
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
│                             #   `keyshelf` serves; `keyshelf healthcheck` / `keyshelf version` are subcommands
├── data/                     # VOLUME /data — the only persistent path
│   ├── keyshelf.db           # SQLite database (items, shares, requests, events, admin hash)
│   ├── keyshelf.db-wal       # SQLite write-ahead log (while running; folded into .db on clean stop)
│   ├── keyshelf.db-shm       # SQLite shared-memory index (while running)
│   └── secret.key            # generated on first start (mode 0600) unless KEYSHELF_SECRET is set
├── tmp/                      # mounted as tmpfs at runtime (compose: tmpfs: /tmp; Unraid: --tmpfs /tmp)
└── etc/…                     # distroless base only: CA certificates (/etc/ssl/certs), passwd/group for nonroot
                              # no shell, no curl/wget, no package manager, no extra utilities
```

### Image facts

| Property | Value |
| --- | --- |
| Base image | `gcr.io/distroless/static-debian12:nonroot` (minimal Debian 12 userland + CA certificates) |
| Binary | `/keyshelf` — statically linked Go (`CGO_ENABLED=0`), stripped; version embedded at build time |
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
