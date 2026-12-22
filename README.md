# DiziWizi's Unraid templates

Community Applications templates for self-hosted apps, maintained by DiziWizi. One repository, one `templates/*.xml` per app — new apps are added here as new templates.

## Apps

| App | What it does | Documentation | Template | Image |
| --- | --- | --- | --- | --- |
| **KeyShelf** | Private shelf for spare game and software keys; pooled tickets, pool-live share links, PIN/identifier/approval gates, redeemer prompt, optional redemption caps, notify-on-redeem, expiry digest, pool tags, embeds and reveal-on-redeem | [KeyShelf docs](https://github.com/DiziWizi/unraid-templates/blob/main/docs/apps/keyshelf.md) | [`templates/keyshelf.xml`](https://github.com/DiziWizi/unraid-templates/blob/main/templates/keyshelf.xml) | `ghcr.io/diziwizi/keyshelf:latest` (public, amd64 + arm64) |
| **xe-serve-b580** | Runs Qwen4-35B-A3B on an Intel Arc B580 (~80–120 tok/s) with the xe-serve native Level-Zero engine; downloads pinned EXL3 + PLE + MTP weights on first start, keeps MoE experts in host RAM, streams the PLE table from NVMe, serves an OpenAI/Anthropic API on port 8000 | [xe-serve-b580 docs](https://github.com/DiziWizi/unraid-templates/blob/main/docs/apps/xe-serve-b580.md) | [`templates/xe-serve-b580.xml`](https://github.com/DiziWizi/unraid-templates/blob/main/templates/xe-serve-b580.xml) | `ghcr.io/diziwizi/xe-serve-b580-unraid:latest` (public, amd64) |

### Recent highlights — KeyShelf 0.5.0

- **Pooled tickets:** codes for the same title appear as one ticket with an available count and the earliest available expiry; Redeem takes the nearest-expiry code and Show key lists every code this browser claimed. Link and instruction items stay individual tickets.
- **Pool-live share links:** share links pick pools at creation; new codes added to a shared title appear on active links immediately. Editing a share still changes gates and settings only.
- **Admin pools:** one inventory row per product with counts and expiry range; expand to edit, mark redeemed, restore or delete individual codes, and use pool actions to share, add a code, edit title/tag, edit details or delete the pool.
- **Pool tags:** choose Games, Software, Coupon or In-App per pool (platform default tags, bulk 6th field, CSV Tag column and import rules, tag filter and badges).
- **Embeds & dates:** share links show a branded preview card without revealing gated content; dates follow the browser locale while keeping the stored timezone.
- **Upgrade:** schema v5 migrates automatically (back up first with `docker exec keyshelf /keyshelf backup --with-secret`); refresh open share tabs from v0.4.0 once. No new template settings are required.

## Install from Community Apps (recommended)

1. In Unraid, open **Apps**, search for the app (e.g. **KeyShelf**), and click **Install**.
2. Review the settings. Defaults are fine for most people: appdata goes under `/mnt/user/appdata/<app>` and `PUID`/`PGID` default to Unraid's `99` / `100`. **xe-serve-b580 is the exception** — its Models/Data paths default to a `/mnt/cache/...` pool path (shfs breaks the engine's `O_DIRECT` reads) and it has no PUID/PGID fields; see its docs.
3. Click **Apply** and wait for the container to start.
4. Read the app's documentation (linked in the table above) for first-run steps — for KeyShelf, the generated admin password is printed once in the container log, and its **Maintenance commands** section covers `docker exec keyshelf /keyshelf doctor|backup|reset-password|shares …` plus offline `restore`/`rekey`/`vacuum`.
5. Open the app's **WebUI** button.

If an app doesn't show up in Apps yet, use **Apps → Update Applications** to refresh the catalog; new templates appear after the next Community Applications catalog build.

### Install without Community Apps (testing / manual)

Each template's raw URL can be used directly. For example, KeyShelf:

`https://raw.githubusercontent.com/DiziWizi/unraid-templates/main/templates/keyshelf.xml`

Either download the XML and save it as `/boot/config/plugins/dockerMan/templates-user/keyshelf.xml` on your Unraid server (then choose it in **Docker → Add Container → Template**), or recreate the container manually using the settings in the app's documentation.

## Before you install

- **Appdata lives on your array** under `/mnt/user/appdata/<app>`. Back it up with Unraid's appdata backup (or copy the folder); each app's docs say exactly which files matter. Apps that store multi-GB model weights (xe-serve-b580) keep them on a **pool path** (`/mnt/cache/...`) instead — do not move them to `/mnt/user`.
- **Hardware for xe-serve-b580:** an Intel Arc Battlemage GPU (B580 tuned) on the `xe` kernel driver, ReBAR enabled, ~29 GB free on an NVMe pool, and enough free RAM for the pinned experts (18 GiB for the default tier).
- **Permissions (`PUID` / `PGID`)** — templates that support it handle ownership automatically on startup. If you change them from the defaults, use the UID/GID that owns your other appdata.
- **Updates** — templates track the app's `:latest` image, so Unraid's normal **Update** flow picks up new versions. Check the app's docs/release notes before major upgrades.
- **Secrets** — appdata folders often contain secrets (API keys, encryption keys, the app database). Treat backups like passwords and never paste share links, codes or tokens into a public issue.

## Support

Open an issue in this repository for template problems (wrong setting, icon, install step). For app bugs or feature requests, include your Unraid version, the app version (shown in the UI or `/healthz` for KeyShelf) and relevant container logs — never paste secrets, share links or codes.

## Adding a new app to this repository

New apps are just new files in `templates/`, plus a documentation page and a row in the table above. The checklist and template skeleton are in [`docs/adding-an-app.md`](https://github.com/DiziWizi/unraid-templates/blob/main/docs/adding-an-app.md).

```text
README.md                  # this landing page (apps index, install, support)
LICENSE                    # MIT (repository contents)
icon.svg                   # repository icon
ca_profile.xml             # repository overview for Community Apps
templates/<app>.xml        # one XML per Docker app
<app>-icon.png             # 256×256 app icon
docs/apps/<app>.md         # per-app documentation (linked from README + template ReadMe)
docs/assets/<app>-*.png    # screenshots embedded in the app doc / template <Screenshot> tags
docs/adding-an-app.md      # checklist for future templates
.github/ISSUE_TEMPLATE/    # bug report form (asks for Unraid + app version + logs)
```

## License

The contents of this repository (templates, metadata and documentation) are MIT licensed. Each application's own source code and image may have its own license.
