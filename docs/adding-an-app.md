# Adding a new app to this repository

This repository hosts one Community Applications template per app. Adding an app is a self-contained change: a template XML, an icon, a documentation page and a row in the README.

## Checklist

1. **Pick a short lowercase slug** (e.g. `keyshelf`, `myapp`). Use it consistently for the template filename, icon filename and docs filename.
2. **Create `templates/<slug>.xml`** — start from an existing template in this repo (e.g. `templates/keyshelf.xml`) and keep the real structure (do not copy the Community Apps starter placeholders; the scanner rejects them).
3. **Create `<slug>-icon.png`** at the repository root: 256×256 PNG, readable at small sizes.
4. **Capture 1–2 screenshots** into `docs/assets/<slug>-share.png` and `<slug>-admin.png` (or similar names), embed them in the app doc, and add one `<Screenshot>raw URL</Screenshot>` tag per image in the template XML.
5. **Create `docs/apps/<slug>.md`** — use the section list below so every app's docs look the same.
6. **Add a row to the Apps table in `README.md`** linking to the docs and the template.
7. **Update `ca_profile.xml`** if the repository overview should mention the new app.
8. **Validate before pushing:** open <https://ca.unraid.net/submit/new> and scan either a temporary copy of the repository or the new template change; fix any template warnings. Do not submit the temporary copy — scan only.
9. **Update `<Changes>` in the template XML** whenever you touch that template (one dated `### YYYY-MM-DD — summary` block at the top; keep user-facing detail in the app doc).
10. **Push to `main`.** Community Applications picks up template/docs changes on the next catalog build; nothing needs resubmitting for an already-enabled repository.

## Template XML requirements

One XML file per Docker app under `templates/`. Minimum fields the CA parser needs: `<Name>`, `<Repository>`, `<Overview>`. Recommended fields this repo always fills:

```xml
<Container version="2">
  <Name>MyApp</Name>                             <!-- unique across Community Apps -->
  <Repository>ghcr.io/diziwizi/myapp:latest</Repository>  <!-- must be publicly pullable -->
  <Registry>https://github.com/users/DiziWizi/packages/container/package/myapp</Registry>
  <Network>bridge</Network>
  <Privileged>false</Privileged>
  <Support>https://github.com/DiziWizi/unraid-templates/issues</Support>
  <Project>https://github.com/DiziWizi/unraid-templates</Project>
  <Overview>One or two plain sentences shown in the Apps catalog.</Overview>
  <Category>Network:Web Tools:Utilities</Category>  <!-- legacy category tokens, space-separated -->
  <WebUI>http://[IP]:[PORT:8080]/</WebUI>
  <TemplateURL>https://raw.githubusercontent.com/DiziWizi/unraid-templates/main/templates/myapp.xml</TemplateURL>
  <Icon>https://raw.githubusercontent.com/DiziWizi/unraid-templates/main/myapp-icon.png</Icon>
  <ReadMe>https://raw.githubusercontent.com/DiziWizi/unraid-templates/main/docs/apps/myapp.md</ReadMe>
  <ExtraSearchTerms>search words</ExtraSearchTerms>
  <Requires>anything the user must know before install</Requires>
  <ExtraParams>extra docker run flags (only what is needed)</ExtraParams>
  <Changes>### YYYY-MM-DD
- Short changelog of template changes</Changes>
  <Config Name="WebUI Port" Target="8080" Default="8080" Mode="tcp" Description="..." Type="Port" Display="always" Required="true" Mask="false">8080</Config>
  <Config Name="Appdata" Target="/data" Default="/mnt/user/appdata/myapp" Mode="rw" Description="..." Type="Path" Display="always" Required="true" Mask="false">/mnt/user/appdata/myapp</Config>
  <Config Name="Public Base URL" Target="MYAPP_BASE_URL" Default="" Mode="" Description="..." Type="Variable" Display="always" Required="false" Mask="false"></Config>
</Container>
```

Rules of thumb:

- **`TemplateURL` must match the raw URL of the file you push on `main`**; update all raw URLs (`Icon`, `ReadMe`, `Support`, `Project`) if the repository is ever renamed.
- **`ReadMe` points at the per-app doc**, not the repository README, so the app's Community Apps page opens its own instructions.
- **`Name` must be unique** and readable; avoid internal codenames.
- **`Required="true"` only on Port/Path and values the app truly needs**; optional and advanced settings get `Display="advanced"`, and secrets get `Mask="true"`.
- **`Required="true"` on Port/Path for Unraid**; the **Default** values are what most users will accept — make them sane (`99`/`100` for PUID/PGID, `/mnt/user/appdata/<app>` for appdata).
- **Defaults should work out of the box** on a standard Unraid box. Document anything unusual in `<Requires>` and the app doc.
- **Large model/weight storage defaults to a pool path** (`/mnt/cache/appdata/<app>`), never `/mnt/user`: shfs/FUSE breaks `O_DIRECT` reads and mmap and slows multi-GB files. Put weights on a separate Path field from small appdata when possible, and say so in `<Requires>`.
- **Wrapper images for upstream engines:** when the upstream image is a binary + flags with no downloader, wrap it in a thin image that provisions pinned weights (SHA-256 manifest) and maps template env to the engine argv; keep the template fields simple (drop-downs, one toggle per trade-off) and add an `EXTRA_ARGS` escape hatch.
- **`ExtraParams`**: CA's parser may reject or rewrite unsafe Docker flags; keep this list short and explain why each flag is needed. Prefer handling root/ownership inside the container (PUID/PGID) over `--privileged`.
- Keep `ca_profile.xml`'s `<Profile>` plain text (no Markdown markup) so the portal preview reads cleanly.

## App documentation layout (`docs/apps/<slug>.md`)

Use the same headings for every app so users can scan quickly:

1. **Title + one-paragraph summary** and links (image, template, raw template URL).
2. **Quick start** — numbered steps from Apps install to first login.
3. **What it does** — short bullets, no marketing fluff.
4. **Requirements** — Unraid version, architecture, storage.
5. **Installation** — Community Apps steps + manual raw-template steps.
6. **Settings** — a table with every Port/Path/Variable, its default and what it does; mark which are advanced/optional; warn about secrets.
7. **Permissions** — what the container does for PUID/PGID, no shell note if distroless.
8. **First boot** — how to find initial passwords/setup steps.
9. **Data, backups and restore** — exactly which files matter (including secrets).
10. **Reverse proxy / remote access** — env vars and header expectations.
11. **Optional features** (e.g. ntfy notifications) — brief setup and limits.
12. **Health, logs and version** — `/healthz`, log rotation, console limitations.
13. **Troubleshooting** — table of common symptoms → checks.
14. **Support** — where to open issues, what to include, never paste secrets.

Keep beginner-facing sections in plain language: say **Docker → Logs**, not "inspect the container's stderr stream"; spell out where files live on Unraid; explain why a secret must be backed up instead of assuming it.

## Removing an app

Remove `templates/<slug>.xml` so CA's app feed stops publishing it on the next catalog build, then remove `<slug>-icon.png`, `docs/apps/<slug>.md`, its README row and any `ca_profile.xml` mention. Do not delete the repository itself: existing installs and the repository record remain tied to it.
