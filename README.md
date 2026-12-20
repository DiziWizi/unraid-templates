# DiziWizi's Unraid templates

Community Applications templates for self-hosted apps, maintained by DiziWizi. One repository, one `templates/*.xml` per app — new apps are added here as new templates.

## Apps

| App | What it does | Documentation | Template | Image |
| --- | --- | --- | --- | --- |
| **KeyShelf** | Private shelf for spare game and software keys; share by link with PIN/identifier/approval gates, redeemer prompt, optional redemption caps, notify-on-redeem, expiry digest and reveal-on-redeem | [KeyShelf docs](https://github.com/DiziWizi/unraid-templates/blob/main/docs/apps/keyshelf.md) | [`templates/keyshelf.xml`](https://github.com/DiziWizi/unraid-templates/blob/main/templates/keyshelf.xml) | `ghcr.io/diziwizi/keyshelf:latest` (public, amd64 + arm64) |

### Recent highlights — KeyShelf 0.4.0

- **Who redeemed:** optional per-share redeemer prompt (off / optional / required), prefilled from the identifier gate and shown in admin inventory, share detail and Activity.
- **Notify on redeem:** per-share ntfy message on a successful redeem — best effort, no codes or tokens, never re-sent on a retry.
- **Optional caps:** max total and max per recipient (blank = unlimited); lowering keeps existing redemptions, restoring a key releases the quota, and per-recipient identity uses a hashed browser cookie with a hashed-IP fallback (raw IP/cookie never stored).
- **Settings → Share defaults:** prefill link expiry, identifier/approval gates, redeemer prompt, notify and caps in the share sheet.
- **Optional expiry digest:** daily 09:00 or Monday 09:00 ntfy summary of keys expiring within 1–90 days (off by default; skipped when ntfy is unconfigured).
- **Reach & polish:** installable PWA manifest + icons (no service worker), single-item hero share layout, and built-in Xbox and Nintendo redeem links.
- **Upgrade:** schema v4 migrates automatically; back up first (`docker exec keyshelf /keyshelf backup --with-secret`). No new template settings are required.

## Install from Community Apps (recommended)

1. In Unraid, open **Apps**, search for the app (e.g. **KeyShelf**), and click **Install**.
2. Review the settings. Defaults are fine for most people: appdata goes under `/mnt/user/appdata/<app>` and `PUID`/`PGID` default to Unraid's `99` / `100`.
3. Click **Apply** and wait for the container to start.
4. Read the app's documentation (linked in the table above) for first-run steps — for KeyShelf, the generated admin password is printed once in the container log, and its **Maintenance commands** section covers `docker exec keyshelf /keyshelf doctor|backup|reset-password|shares …` plus offline `restore`/`rekey`/`vacuum`.
5. Open the app's **WebUI** button.

If an app doesn't show up in Apps yet, use **Apps → Update Applications** to refresh the catalog; new templates appear after the next Community Applications catalog build.

### Install without Community Apps (testing / manual)

Each template's raw URL can be used directly. For example, KeyShelf:

`https://raw.githubusercontent.com/DiziWizi/unraid-templates/main/templates/keyshelf.xml`

Either download the XML and save it as `/boot/config/plugins/dockerMan/templates-user/keyshelf.xml` on your Unraid server (then choose it in **Docker → Add Container → Template**), or recreate the container manually using the settings in the app's documentation.

## Before you install

- **Appdata lives on your array** under `/mnt/user/appdata/<app>`. Back it up with Unraid's appdata backup (or copy the folder); each app's docs say exactly which files matter.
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
