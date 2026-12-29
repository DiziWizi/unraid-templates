# Bowerbird: Play — Unraid setup and reference

Bowerbird: Play turns a GPU-equipped Unraid server into a self-hosted game-streaming host. One container runs the Punktfunk host (streaming, session and input layer), its HTTPS web console, the sandboxed plugin runner, headless gamescope and PipeWire; the appliance supervisor is PID 1 and every Punktfunk service runs as the unprivileged `player` user (uid 1000). Native Punktfunk apps are the primary client; Moonlight is an opt-in LAN fallback.

- Image: `ghcr.io/diziwizi/bowerbird-play:v0.3.0` (public, `linux/amd64`; `:latest` is also published)
- Template: [`templates/bowerbird-play.xml`](https://github.com/DiziWizi/unraid-templates/blob/main/templates/bowerbird-play.xml)
- Raw template URL (manual install): `https://raw.githubusercontent.com/DiziWizi/unraid-templates/main/templates/bowerbird-play.xml`

> **What v0.3.0 is.** Phase 3: the **Appliance** plugin page is now in the Punktfunk console — game downloads (import an installed Steam library, or Steam store downloads through DepotDownloader with consent and a QR-first sign-in), cache management, health, logs with a redacted export bundle, an opt-in LAN cache relay, and gated rescue actions. Signing in to Steam and launching a first Proton title is still a manual step, and a real Steam QR scan / owned-title download has not been human-verified yet. See [What it does](#what-it-does) for the exact list.

## Quick start

1. Unraid **Apps → search "Bowerbird" → Install**. (If it is not listed yet, **Apps → Update Applications** and try again after the next catalog update.)
2. Leave the defaults unless your hardware differs:
   - **Config / Data / Cache:** `/mnt/cache/appdata/game-appliance/{config,data,cache}`
   - **Games:** `/mnt/disk1/Games` — change this to your own direct-disk or Unassigned Devices path if you don't have `disk1`
   - **GPU render node / GPU card node:** `/dev/dri/renderD128` and `/dev/dri/card0` — check **Tools → System Devices** or run `ls /dev/dri` on the host
   - **PUID / PGID:** `99` / `100`
3. Click **Apply** and wait for the container to start. First start takes a few seconds.
4. Open the **WebUI** button (or `https://<unraid-ip>:47992/`). The certificate is self-signed, so your browser will warn once.
5. Get the console password: **Docker → Console** for this container (the console is a root shell in the container) and run
   `cat /data/home/player/.config/punktfunk/web-password`. The file is `KEY=value`; the value after the `=` is the login password. It is generated once and stays the same across restarts.
6. Sign in, install the **Steam** plugin if you want it (**Plugins → Add → steam**), then pair a native Punktfunk client. The **Appliance** entry in the console sidebar opens the Appliance page (downloads, cache, health, logs, local clients, rescue, settings).

## What it does

Shipped in **v0.3.0**:

- One container, host network, one GPU, no nested Docker, no systemd init (the appliance supervisor is PID 1).
- The **Punktfunk host**: streaming, session and input layer. Native Punktfunk apps pair with it over UDP 9777; discovery is UDP 5353; the management API is TCP 47990.
- The **Punktfunk web console** at `https://<unraid-ip>:47992` — the one web interface, including the plugin UI origin on 47993.
- The **plugin runner** (`punktfunk-scripting`) sandboxed with bubblewrap + pasta, with the **steam** plugin installable from the console. A `systemctl` shim lets the host restart the runner without systemd.
- **The Appliance plugin page** — a first-party plugin (`@bowerbird/plugin-appliance` 0.1.0) built into the image as a self-contained bundle and installed into the player's Punktfunk config by the supervisor on first boot (and only when its version differs). The console lists it as **Appliance**; the page proxies a whitelist of `/api/*` routes to the appliance service over its Unix socket (`/data/appliance/appliance.sock`), so it adds **no** port. Seven tabs:
  - **Downloads** — job list (state, progress, errors), **Import** for an already-installed Steam library under `/data/Steam` (builds a BLAKE3 manifest package in `/games` and re-seeds it), and **Steam store downloads** (see below).
  - **Cache** — total/chunk/pinned usage, ceiling, package table, **Evict unpinned** with a target size, **Remove** a package (the seeded Steam copy is kept).
  - **Health** — service table (state, pid, user, restarts), uptime, paths and writability, cache/job summary, Punktfunk management reachability, supervisor snapshot, GPU cards/VRAM when readable.
  - **Logs** — per-service tail (line count) and **Export Logs**: a redacted `.tar.gz` bundle of the service logs.
  - **Local clients** — the opt-in LAN cache relay (off by default) with token reveal/rotate, the published packages a LAN client can pull, and the `bowerbird-cache` CLI examples.
  - **Rescue** — **off unless enabled in Settings**: restart Punktfunk, restart console, restart plugin runner, end stale session. Each action is double-confirmed (a dialog that makes you type the action name). There is **no reboot or power control**.
  - **Settings** — `rescue_enabled`, `max_cache_bytes`, the current `local_relay_enabled` value, and plugin/service facts.
- **The appliance service** (`appliance-service`, running as the `app` account at PUID:PGID): the Unix-socket HTTP/JSON API behind the page — BLAKE3 chunk cache under `/cache`, manifest download jobs with staging/resume/tamper detection and atomic publish under `/games`, cache eviction with pinning, Steam-library seeding (`libraryfolders.vdf` + `appmanifest_<appid>.acf`) into `/data/Steam`, settings, health, the supervisor seam proxy (logs/rescue) and the optional LAN relay.
- **Steam store downloads** (Downloads tab): DepotDownloader is **not** in the image — it is fetched from GitHub only after you tick consent to its GPL-2.0 licence (pinned version 3.4.0, archive and binary SHA-256 verified), and can be removed again. Sign-in is **QR-first** (scan the rotating code in the Steam Mobile App) with a **Steam account password + Steam Guard** fallback; the password is sent once to the local appliance service over its Unix socket, handed to the downloader over a pseudo-terminal, and never stored, logged or kept in the page. Jobs are cancelled, retried or wiped from the same card. **There is no owned-app listing**: a title is queued by app id and must be owned by the signed-in account; DRM-protected titles still launch through Steam. Signing in with your Steam client and using **Import** (route A) needs no store credentials and stays the default.
- **Local cache relay** (`Local clients` tab): an opt-in, GET-only, plain-HTTP listener on port 48200 with a bearer token, **off by default** — no listener and no token file until you enable it. The `bowerbird-cache` CLI ships in the image (`/usr/local/bin/bowerbird-cache`, also cross-buildable for macOS): `list`, `fetch`, `verify` — it verifies every chunk's BLAKE3 hash and materialises a local Steam library (`appmanifest_<appid>.acf` + `libraryfolders.vdf`). There is **no transparent Steam-CDN MITM**: the relay is an explicit pull tool you run on the LAN PC.
- **Headless compositor** (gamescope) and **PipeWire** for the streaming session, all running as `player` (uid 1000).
- **Private `/dev/input`**: a tmpfs inside the container where `appliance-udev` publishes every host input device as `root:input 0660`, plus virtual gamepads through `/dev/uinput`.

Still manual / not shipped:

- **Signing in to Steam and launching a first Proton title** — do it in the Steam UI on the streamed display (`docs/steam-proton-check.md` in the source repository).
- **A real Steam QR scan and an owned-title download have not been human-verified yet** — the automated gates drive the store lane to `qr_pending` and then cancel; they never scan a code or send a password.
- **No multi-seat**, no per-user accounts, no library catalogue of its own, no host reboot/power control.
- **The LAN relay is plain HTTP with one shared bearer token**: trusted LAN or VPN only, read-only, no TLS, no per-client tokens (rotating the token breaks existing clients).

## Requirements

- **Unraid 7.4 or newer** (7.4.1 / kernel 6.18.64 is what this release was tested on), `linux/amd64`.
- **A GPU with a DRM render node**: Intel or AMD via Mesa VA-API and Vulkan Video; the Intel Arc B580 is a pilot configuration; NVIDIA is not proven for this release. Both `/dev/dri/renderD128` **and** the matching `/dev/dri/card0` are required — gamescope refuses a render node without its primary node.
- **Input and network device nodes** on the host: `/dev/uinput`, `/dev/uhid`, `/dev/net/tun`. If the first two are missing, run `modprobe uinput` and `modprobe uhid` on the host (and add them to `/boot/config/go` so they survive a reboot).
- **Host network.** The container binds its own ports: TCP 47990 (management), 47992 (console), 47993 (plugin UI), UDP 9777 (streaming) and 5353 (mDNS). Port 8443 is never used. Do not install another Sunshine-compatible host on the same LAN if you enable the Moonlight fallback — the ports overlap.
- **Kernel tunables** before `emhttp` starts, in `/boot/config/go`:
  `sysctl -w fs.inotify.max_user_instances=1024` and `sysctl -w vm.max_map_count=1048576`.
- **Storage.** The four paths should be on pool/array paths, not `/mnt/user`: the shfs FUSE mount is slow for large files and the mover moves files underneath a running container. Roughly 5 GB for the image; games and the Steam library grow from there.

## Installation

### Community Apps (normal)

Search **Apps** for **Bowerbird** and click **Install**. If it isn't listed yet, run **Apps → Update Applications** and try again after the next catalog update.

### Manual template

Download `https://raw.githubusercontent.com/DiziWizi/unraid-templates/main/templates/bowerbird-play.xml`, save it to `/boot/config/plugins/dockerMan/templates-user/` on your flash drive, then choose it in **Docker → Add Container → Template** (the container is named **Bowerbird-Play**; Unraid does not allow a `:` in a Docker container name).

### Updates

The template pins an image tag (`v0.3.0`). New releases bump that tag through a template change, so a fresh install always gets the version the template names. An **already-installed** container keeps its own saved copy of the template — when a new version is released, either edit the container's **Repository** field to the new tag (e.g. `ghcr.io/diziwizi/bowerbird-play:v0.3.0`) or reinstall from the template. `ghcr.io/diziwizi/bowerbird-play:latest` is published for every release if you prefer to track the moving tag.

## Settings

| Setting | Default | Type | What it does |
| --- | --- | --- | --- |
| Config | `/mnt/cache/appdata/game-appliance/config` | Path → `/config` | Supervisor and appliance-service state. Owned by the `app` account at `PUID:PGID`, re-owned on every start. |
| Data | `/mnt/cache/appdata/game-appliance/data` | Path → `/data` | The `player` home (`/data/home/player`: management token, TLS certificate, console password), `/data/Steam` (shared Steam library) and `/data/logs`. **Back this up.** |
| Cache | `/mnt/cache/appdata/game-appliance/cache` | Path → `/cache` | Transient caches. Safe to clear while the container is stopped. |
| Games | `/mnt/disk1/Games` | Path → `/games` | Game library, owned by `player:games` (2775). Use a direct disk or Unassigned Devices path, never `/mnt/user`. |
| PUID | `99` | Variable | UID for the `app` account. |
| PGID | `100` | Variable | GID for the `app` account. |
| GPU render node | `/dev/dri/renderD128` | Device | The render node passed in. `renderD129` on a second GPU. |
| GPU card node | `/dev/dri/card0` | Device | The primary DRM node that matches the render node. Not optional. |
| uinput device | `/dev/uinput` | Device | Virtual input node for `appliance-udev` and virtual gamepads. |
| uhid device | `/dev/uhid` | Device | Virtual HID node for streaming gamepads. |
| TUN device | `/dev/net/tun` | Device | Used by pasta for the plugin runner's sandbox. |
| Moonlight / GameStream fallback | `0` | Variable — advanced | `1` starts Punktfunk with GameStream enabled (Moonlight clients; opens TCP 47984/47989/48010 and UDP 47998-48000). Off by default. |
| Time | `/etc/localtime` | Path — advanced | Host timezone file, read-only. |

Run parameters the template adds (`ExtraParams`), all of them used by the tested appliance run:

`--hostname game-appliance --device-cgroup-rule 'c 13:* rwm' --tmpfs /dev/input:rw,dev,mode=0755 --shm-size 2g --pids-limit 8192 --cap-add SYS_NICE --security-opt seccomp=unconfined --security-opt systempaths=unconfined --log-driver json-file --log-opt max-size=10m --log-opt max-file=3`

- `--device-cgroup-rule 'c 13:* rwm'` together with a private `/dev/input` tmpfs lets `appliance-udev` see **every** host input device — keyboards included. That is inherent to an appliance that must see host gamepads; the container boundary is the security boundary.
- `seccomp=unconfined` and `systempaths=unconfined` are required by the plugin runner's bubblewrap sandbox. `apparmor=unconfined` and `CAP_SYS_ADMIN` are not used.
- `--cap-add SYS_NICE` only lets `punktfunk-encode-worker` use its `cap_sys_nice` file capability (streams get normal GPU priority without it). Remove it if you prefer; the container boots either way.
- Log rotation keeps container logs at 10 MB × 3 so a chatty start cannot fill `docker.img`.

## Permissions

- **PID 1 is root** (`appliance-supervisor`) — it must bind host devices and drop privileges. Every Punktfunk, Steam, PipeWire and dbus process runs as the internal **`player`** user, uid 1000, which is fixed and cannot be changed (its home, runtime dir and Steam library are built around that uid).
- `PUID` / `PGID` (default `99` / `100`) map the **`app`** account — the account that owns `/config` and that `appliance-service` runs as. A `PUID`/`PGID` that collides with `player` (1000), root (0) or another account is **refused**: the container still boots, a warning is written to the supervisor log, and the previous ids are kept.
- `player` is in the `input`, `video`, `render`, `audio` and `games` groups; `/dev/uinput`, `/dev/uhid` and `/dev/input/event*` are `root:input 0660` inside the container.
- The image has a shell, so **Docker → Console** works and runs as root in the container. `docker exec Bowerbird-Play <cmd>` (container name is case-sensitive; check `docker ps --format '{{.Names}}'`) is the other way in.

## First boot

- The first start generates the Punktfunk identity in `/data/home/player/.config/punktfunk`: the **management token** (`mgmt-token`), the **TLS certificate** (what paired clients pin) and the **web console password** (`web-password`, an env-style `KEY=value` file whose value after `=` is the console login password).
- Read the console password with **Docker → Console** → `cat /data/home/player/.config/punktfunk/web-password`, then sign in at `https://<unraid-ip>:47992/`.
- The console password is generated once and kept across restarts (restarting the console does not mint a new one).
- Nothing listens on 22, 80, 443 or 8443. The console is 47992; the plugin UI origin is 47993; the management API (TLS, bearer token required) is 47990.

## Data, backups and restore

- Everything durable lives in **Data** (`/data`) and **Config** (`/config`); the game library lives in **Games** (`/games`); **Cache** is disposable.
- Back up `/data/home/player/.config/punktfunk/` in particular: the TLS certificate is what already-paired clients pin, and `mgmt-token` is what API clients use. Losing the certificate means re-pairing every client; losing the management token means new API clients cannot authenticate.
- Back up `/data/Steam` if you have signed in to Steam — it holds the Steam login and Proton prefixes.
- To restore, stop the container, put the folders back at the same paths, and start it again. Ownership is repaired on boot (`player` for `/data`, `player:games` for `/games`, `PUID:PGID` for `/config`).
- `/run/user/1000`, `/run/bowerbird-play` and `/dev/input` are rebuilt on every start; nothing there needs backing up.

## Reverse proxy and remote access

- Bowerbird: Play is a **LAN appliance on host network**, not a web app behind a proxy. Do not put the console (47992) or the management API (47990) behind a reverse proxy: the streaming planes (UDP 9777, 5353, and the Moonlight ports) cannot be proxied.
- For streaming from outside the LAN, use a VPN (WireGuard/Tailscale) on the Unraid host. The console already serves HTTPS with its own certificate.
- There is no `SWAG`/`swag` config for this app in this repository.

## Optional features

- **Moonlight / GameStream fallback (off by default).** Set **Moonlight / GameStream fallback** to `1` and restart the container. Punktfunk then starts with GameStream enabled and opens TCP 47984/47989/48010 and UDP 47998-48000 for Moonlight clients. Native Punktfunk apps do not need this and it conflicts with another Sunshine-compatible host on the same LAN.
- **Steam plugin.** From the web console, add the `steam` plugin (`plugins add steam`). It runs sandboxed (bubblewrap + pasta) as `player`. Installing a plugin restarts the plugin runner, not the host or the console.

## Health, logs and version

- **Container log:** Unraid **Docker → Logs** (rotated, 10 MB × 3). The supervisor logs its account mapping, service starts and shutdown there.
- **Per-service logs:** `/data/logs/` inside the container (root-only, rotated 16 MiB × 3) — one file per service, including the Punktfunk host and the web console.
- **Console / management health:** `https://<unraid-ip>:47992/` answers `302 → /login`; the management API answers `401` without a bearer token. Both are up as soon as the container is running.
- **Version:** the template's pinned image tag (see the changelog below) or `docker image inspect ghcr.io/diziwizi/bowerbird-play:v0.3.0`.

## Troubleshooting

| Symptom | Check |
| --- | --- |
| Container exits immediately | **Docker → Logs**. A missing `/dev/uinput`, `/dev/uhid` or `/dev/net/tun` on the host fails the container start (`modprobe uinput uhid`). A missing `/dev/dri/card0` or `renderD128` fails too — confirm the paths on **Tools → System Devices**. |
| Console unreachable on 47992 | Confirm the container is running and on **Host** network; confirm nothing else on the LAN is using 47992/47990/47993. `docker logs Bowerbird-Play` should show the supervisor starting `web`. |
| Browser shows a certificate warning | Expected: the console uses Punktfunk's own self-signed certificate stored in `/data/home/player/.config/punktfunk`. Accept it once per browser. |
| "No primary node" / gamescope failures | The **GPU card node** must match the render node (renderD128 ↔ card0). A render node alone is not enough. |
| Stream starts but is slow / no hardware encode | Check the render node is passed in and that Mesa VA-API works for your GPU (`vainfo` in the console). The encode worker needs the `SYS_NICE` capability the template adds; streams run at normal priority without it. |
| PUID/PGID change had no effect | Look for `accounts: mapping refused` in the logs — a value colliding with `player` (1000), root (0) or another account is refused and the previous ids are kept. |
| Gamepad not visible in the streaming session | Check `/dev/input` inside the container (`ls -l /dev/input`) — devices appear there as `root:input 0660`. Host input devices are visible in the container by design; that is not a leak. |
| Games folder slow, or files disappear | The Games path is on `/mnt/user`. Move it to a direct disk or Unassigned Devices path (`/mnt/disk1/Games`). |
| Container log fills up | Not with the template: it passes `--log-driver json-file --log-opt max-size=10m --log-opt max-file=3`. If you removed those flags, put them back. |

## Support

Open an issue at <https://github.com/DiziWizi/unraid-templates/issues> for template problems (wrong setting, device mapping, docs). Include your **Unraid version**, the **image tag** from the template, your **GPU model** and the **container log** (Docker → Logs) — and never paste the management token, the TLS certificate, passwords or any secret from `/data/home/player/.config/punktfunk`.

The template changelog (below, and in the XML `<Changes>` block) lists every change to the template and the app version it targets.
