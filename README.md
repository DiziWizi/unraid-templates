# DiziWizi's Unraid templates

Community Applications templates maintained by DiziWizi. One repository, one `templates/*.xml` per app — new apps are added here as new XML files.

## Apps

| App | Template | Image | Notes |
| --- | --- | --- | --- |
| **KeyShelf** | [`templates/keyshelf.xml`](templates/keyshelf.xml) | `ghcr.io/diziwizi/keyshelf:latest` (public, `linux/amd64` + `linux/arm64`) | Private shelf for spare game/software keys; share by link with PIN/identifier/approval gates and reveal-on-redeem |

## KeyShelf

Unraid Docker template for **KeyShelf**, a private shelf for spare game and software keys that you share by link, with reveal-on-redeem and optional PIN / identifier / approval gates.

- Image: `ghcr.io/diziwizi/keyshelf:latest` (public, `linux/amd64` + `linux/arm64`)
- Template: [`templates/keyshelf.xml`](templates/keyshelf.xml)
- Existing Unraid installs: search **Apps** for *KeyShelf* once the template is in Community Applications, or add the raw template URL manually (**Docker → Add Container → Template**).

### What it does

- Add keys one at a time or in bulk; link items and instruction-only items work too.
- Share a list by link with optional **PIN**, **identifier**, and **approval** gates. Recipients confirm **Redeem** before a key is shown.
- Keys are encrypted at rest (AES-256-GCM, argon2id for passwords); un-redeemed codes never appear in the list HTML or JSON.
- Admin panel: inventory, shares, requests badge, platform manager, activity log, CSV import/export with masked preview, client-side QR codes, light/dark themes.
- Optional ntfy notifications for new approval requests.

### Before first start (important)

No manual chown is needed. The template starts the container as root briefly (`--user 0:0`), chowns `/data` (your appdata folder) to **PUID:PGID** (defaults `99:100`), then drops privileges to that user before the database or secret key is created. Set PUID/PGID in the template if you want a different owner.

The container is read-only with `no-new-privileges`, and its `/data` folder ends up owned by PUID:PGID. On first boot the generated admin password is printed **once** to the container log (Docker tab → Logs). Sign in at `http://<server>:<port>/admin`, then change it in Settings.

Back up **both** `/mnt/user/appdata/keyshelf/keyshelf.db` and `secret.key` — without the secret, existing codes cannot be decrypted. Docker logs rotate automatically (json-file, 10 MB × 3) via the template's run options.

### Template settings

| Setting | Container | Notes |
| --- | --- | --- |
| WebUI Port | `8080/tcp` | Host port is chosen by Unraid |
| Appdata | `/data` | Holds `keyshelf.db` + `secret.key`; chowned to PUID:PGID on start |
| PUID | `PUID` | Owner UID for appdata and the running process; default `99` (nobody) |
| PGID | `PGID` | Owner GID; default `100` (users) |
| Public Base URL | `KEYSHELF_BASE_URL` | e.g. `https://keys.example.com` — needed for correct share links behind a proxy |
| Timezone | `KEYSHELF_TZ` | Default `Australia/Sydney`; affects created/redeemed timestamps |
| Behind reverse proxy | `KEYSHELF_BEHIND_PROXY` | `1` only behind a proxy you control |
| Encryption secret | `KEYSHELF_SECRET` | Optional base64 32-byte key; otherwise generated to `/data/secret.key` |
| ntfy server / topic / token | `KEYSHELF_NTFY_*` | Optional approval-request push notifications |

The container is distroless and has no shell, so the Unraid Console button will not open an interactive shell; use **Logs** and the web UI. The image ships a Docker healthcheck (`keyshelf healthcheck` → DB-aware `/healthz`), and `/healthz` reports `{"ok":true,"version":"…"}`; `keyshelf version` prints the same version string.

## Support

Open an issue in this repository for template problems. For app bugs or feature requests, include your Unraid version, the KeyShelf version (`/healthz` or release tag) and relevant container logs (never paste share links, codes or secrets).
