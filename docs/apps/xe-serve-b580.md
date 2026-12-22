# xe-serve-b580

Run **Qwen4-35B-A3B** on an **Intel Arc B580** at ~80–120 tokens/s with [xe-serve](https://github.com/SergiioB/xe-serve), a native Level-Zero engine for Battlemage GPUs. This template wraps the upstream engine: it downloads the pinned weights on first start, pins the routed MoE experts in host RAM, streams the PLE n-gram table from NVMe, and serves an OpenAI- and Anthropic-compatible HTTP API on port 8000.

- Template: [`templates/xe-serve-b580.xml`](https://github.com/DiziWizi/unraid-templates/blob/main/templates/xe-serve-b580.xml)
- Raw template URL: `https://raw.githubusercontent.com/DiziWizi/unraid-templates/main/templates/xe-serve-b580.xml`
- Image: `ghcr.io/diziwizi/xe-serve-b580-unraid:latest` (public; [packages page](https://github.com/users/DiziWizi/packages/container/package/xe-serve-b580-unraid))
- Wrapper source: `SlopWare/xe-serve-b580-unraid` on [Forgejo](https://forgejo.dizi.dev/SlopWare/xe-serve-b580-unraid)
- Engine source: [SergiioB/xe-serve](https://github.com/SergiioB/xe-serve) (Apache-2.0)

There is no web UI. Point chat clients, OpenCode, or scripts at `http://<server>:8000/v1`.

## Quick start

1. Install **xe-serve-b580** from **Apps** (or the raw template URL below) and open its **Docker** page.
2. Check the **Models** and **Data** paths. They default to `/mnt/cache/appdata/xe-serve-b580/...` — keep them on an NVMe cache-pool path, **not `/mnt/user`**. Leave the model, PLE and RAM settings at their defaults unless the doc says otherwise.
3. Click **Apply**. The first start downloads ~28.7 GB from Hugging Face (EXL3 3.65 decoder, LM4 PLE table, MTP sidecar). Watch **Docker → Logs** — progress lines appear every 30 seconds and resume if the container restarts.
4. When the log shows `exec: xe-serve serve …` and no errors, test it:

   ```bash
   curl -s http://<server>:8000/health
   curl -s http://<server>:8000/v1/chat/completions -H 'Content-Type: application/json' -d '{
     "model": "qwen4",
     "messages": [{"role": "user", "content": "Say hello in five words."}],
     "max_tokens": 64
   }'
   ```
5. Connect your client to `http://<server>:8000/v1` (OpenAI-compatible) or `/v1/messages` (Anthropic-compatible). Set an **API key** in the template if the server is not LAN-only.

## What it does

- **Pinned weights with integrity checks.** Model files are addressed by Hugging Face repo commit SHA and verified on download (SHA-256 for the large safetensors/bin files, size for tiny non-LFS configs). `.ok` markers make later starts instant.
- **The tested Arc B580 recipe.** `--moe-cache-slots auto --moe-host-gb 14 --ngram-residency nvme --kv-quant int8 --max-seq 131072 --prefix-cache --no-vision --mtp-k 2` plus `XE_HC_G32=0`.
- **Almost everything is a template field.** Model (EXL3 3.65 / 3.17), the **INT8 PLE + RAM** toggle, context length, KV quant, MTP depth, MoE host RAM, Vision, API key, and an advanced Extra arguments box.
- **Preflight in the log.** Free-space check before downloading, FUSE warning for `/mnt/user`, RAM headroom warning for the MoE host tier, context vs KV-quant warning, and the engine's own `xe-serve doctor` output.

## Requirements

- **GPU:** Intel Arc B580 (the recipe is tuned for it; B570 / Pro B50 / B60 / B65 / B70 work with adjusted RAM tiers), on the Linux **`xe`** kernel driver. Unraid 7.4+ (kernel 6.18) loads `xe` by default for Battlemage. `i915` or no driver = no compute.
- **BIOS:** Resizable BAR / Above 4G decoding enabled.
- **Unraid:** 7.4 or newer, Docker enabled. No extra plugin is required; the **Intel GPU TOP** plugin is useful for temps/utilization but optional.
- **Storage:** ~29 GB free for the default model on the **Models** path (EXL3 3.65 18.0 GB + LM4 PLE 10.2 GB + MTP 0.5 GB; EXL3 3.17 saves ~2 GB; enabling INT8 PLE adds ~10.6 GB). Use a **pool path** (`/mnt/cache/...`), never the shfs `/mnt/user/...` share — shfs/FUSE breaks the `O_DIRECT` table reads and slows mmap.
- **RAM:** ≥18 GiB available for `MoE host RAM = 14` (all routed experts pinned, 4 GiB headroom). The default **LM4 + NVMe** PLE mode needs no extra RAM. **INT8 PLE = true** adds ~21 GiB pinned. No swap is required, but an OOM-killed Unraid box is unpleasant — free RAM or lower the MoE host tier first.
- **Display:** run the B580 headless (no desktop/VM on it). A compositor on the same card measurably slows decode (~30% on a B580 in engine tests).
- **Architecture:** x86-64 only (amd64 image).

## Installation

### Community Apps

**Apps → search `xe-serve` → Install.** Defaults work on a standard Unraid box with a B580 and a cache pool.

### Manual (template URL)

1. Download `https://raw.githubusercontent.com/DiziWizi/unraid-templates/main/templates/xe-serve-b580.xml` and save it as `/boot/config/plugins/dockerMan/templates-user/xe-serve-b580.xml` on the server.
2. **Docker → Add Container → Template → xe-serve-b580**, check settings, **Apply**.
3. Or run the image directly without the template:

   ```bash
   docker run -d --name xe-serve-b580 --restart unless-stopped \
     --device=/dev/dri --ulimit memlock=-1:-1 --init \
     -v /mnt/cache/appdata/xe-serve-b580/models:/models \
     -v /mnt/cache/appdata/xe-serve-b580/data:/data \
     -p 8000:8000 ghcr.io/diziwizi/xe-serve-b580-unraid:latest
   ```

## Settings

| Setting (template) | Env | Default | Notes |
| --- | --- | --- | --- |
| API Port | (port 8000) | `8000` | HTTP API on container port 8000 |
| Models | (path → `/models`) | `/mnt/cache/appdata/xe-serve-b580/models` | Weight storage; must be a pool path, not `/mnt/user` |
| Data | (path → `/data`) | `/mnt/cache/appdata/xe-serve-b580/data` | Hot-expert profile, prefix cache, scratch (small) |
| Model | `XES_MODEL` | `3.65` | `3.65` = best quality (EXL3 3.65 bpw); `3.17` = smaller, a few % faster, ~2× coding KL |
| INT8 PLE + RAM residency | `XES_PLE_BIG` | `false` | `false` = LM4 10.2 GB table on NVMe; `true` = INT8 20.8 GB table pinned in RAM (~21 GiB) |
| Context length | `XES_MAX_SEQ` | `131072` | Options 32K / 64K / 128K / 192K / 256K; 192K+ needs KV quant `int4` |
| MoE host RAM (GiB) | `XE_MOE_HOST_GB` | `14` | 14 = all experts pinned (EXL3 3.65); or `auto` / 10 / 4 |
| KV cache quant *(advanced)* | `XES_KV_QUANT` | `int8` | `int8` default; `int4` for 192K+; `bf16` highest fidelity |
| MTP depth *(advanced)* | `XES_MTP_K` | `2` | Lossless speculative decode; `0` disables and drops the drafter |
| Vision *(advanced)* | `XES_VISION` | `false` | Image/video input; costs ~1 GiB, vision weights stay in RAM |
| API key *(advanced, masked)* | `XES_API_KEY` | empty | Optional bearer key; exported as `XE_API_KEY`, never on the command line |
| HC G32 *(advanced)* | `XE_HC_G32` | `0` | MTP tuning; `0` is +5% on native B580, use `1` only if MTP mispredicts |
| Auto profile *(advanced)* | `XES_AUTO` | `false` | Use `xe-serve run` (auto hardware profile) instead of the pinned recipe |
| Download weights *(advanced)* | `XES_DOWNLOAD` | `true` | `false` requires a pre-seeded Models folder |
| Hugging Face token *(advanced, masked)* | `HF_TOKEN` | empty | Only for rate limits; repos are public |
| Extra arguments *(advanced)* | `XES_EXTRA_ARGS` | empty | Appended to the engine command line |

**ExtraParams** (fixed by the template): `--device=/dev/dri --ulimit memlock=-1:-1 --init --security-opt=no-new-privileges:true` plus json-file log rotation. `memlock` is **required** — the pinned MoE host RAM and RAM-resident PLE table fail or degrade without it. `/dev/dri` is passed whole; Level Zero only sees the Intel GPU, so a second AMD iGPU render node is harmless.

## Permissions

The container runs as **root inside the container** (Unraid-idiomatic, and needed to open the host's render node regardless of GID). It is not privileged; only `/dev/dri` is exposed, and `no-new-privileges` is set. There are no PUID/PGID fields — the Models and Data folders can be owned by `root:root`; the engine only reads `/models` and writes its small state into `/data`.

## First boot and model downloads

The entrypoint logs the engine version and the selected recipe, checks free disk space, then downloads each missing file from `https://huggingface.co/<repo>/resolve/<commit-sha>/<path>?download=true` into `Models` (a `.part` file during transfer, resume-safe with HTTP range requests). Every 30 s it prints `file: X / Y MiB`. Large files are SHA-256 verified before being moved into place; a tiny `<file>.ok` marker stores the checksum so later starts skip verification and re-downloads.

If a download fails, the `.part` is kept — restart the container and it resumes. A checksum mismatch removes the `.part` and stops with an error so the next start retries cleanly. `XES_DOWNLOAD=false` skips all network access and requires this layout under Models:

```
Qwen4-35B-A3B-exl3-3.65/   # config.json, tokenizer*, model-*.safetensors, mtp3.safetensors, … (no ngram_embedding.safetensors)
Qwen4-35B-A3B-exl3-3.17/   # same, when XES_MODEL=3.17
PLE/ngram_lm4_row128.bin   # or PLE/ngram_int8_row128.bin when INT8 PLE is enabled
PLE/qwen4_mtp_1207_xebit4.safetensors
```

The exact file list, sizes and SHA-256s are in the release asset `models.manifest.tsv` and inside the image at `/opt/xe-serve-unraid/models.manifest.tsv`.

The bundle ships a 20.8 GB `ngram_embedding.safetensors` in the model repo that xe-serve does **not** use (the separate PLE repo replaces it) — the manifest excludes it deliberately, which is why the decoder download is 18 GB rather than 39 GB.

## Using the API

OpenAI-compatible:

```bash
curl -s http://<server>:8000/v1/models
curl -s http://<server>:8000/v1/chat/completions -H 'Content-Type: application/json' -d '{
  "model": "qwen4",
  "messages": [{"role": "user", "content": "Summarise this log file: ..."}],
  "max_tokens": 512
}'
```

Anthropic-compatible: `POST /v1/messages` with `x-api-key: <API key>` (or `Authorization: Bearer`). Health: `GET /health`. If an **API key** is set in the template, send it as `Authorization: Bearer <key>` (or `x-api-key`) on every request except `/health`.

The engine keeps a prefix cache by default, so multi-turn agents and repeated system prompts avoid reprocessing. Extended reasoning is emitted as ordinary reasoning content in the stream — clients that support `reasoning_content`/thinking blocks handle it directly.

### Reverse proxy / remote access

The API is plain HTTP with optional bearer auth. For remote access put it behind SWAG/NPM with TLS, set an API key, and raise proxy read timeouts (streaming responses and prefill on long prompts can take tens of seconds). Do not port-forward an unauthenticated instance. The API is not a web UI, so a SWAG `.subdomain.conf` is only about proxying `/v1` and `/health` (plus WebSocket if your client uses it).

## Data, backups and restore

- **Models** — re-downloadable from the pinned manifest; exclude from backups if space matters (~29 GB). If backed up, no secrets are included.
- **Data** — tiny: `qwen4-exl3-3.65.xeh1` (hot-expert profile, safe to delete; regenerates), prefix cache if enabled, engine scratch. Back up the folder if you want the tuned profile, otherwise recreating it costs nothing.
- There are no encryption keys or credentials in appdata. If you store an **API key** in the template, it lives in the template XML on the Unraid boot USB, not in appdata.

## Performance and tuning

Measured on a native **B580 (12 GB)** with the engine's own receipts (v0.17–v0.18):

| Configuration | Decode | Notes |
| --- | --- | --- |
| **EXL3 3.65 + MTP depth 2 (this template's default)** | **83 tok/s serial; 108–120 tok/s with MTP-K2/K3** | 94–114 tok/s at 66K context; ~2,100–2,200 tok/s prefill; INT8 KV at 128K |
| EXL3 3.65 + `MTP depth 0` | ~83 tok/s | Baseline above |
| EXL3 3.17 + MTP | ~86 tok/s serial; ~107–115 tok/s with MTP | Smaller download, higher code KL |
| EXL3 3.17 with `Extra arguments = --kv-quant int4 --max-seq 196608` | same class | ~200K context fits 12 GB |

What each knob does:

- **MoE host RAM = 14** — keeps all routed experts pinned in host RAM (they are 13.3 GiB for EXL3 3.65); the VRAM acts as a hot-expert slot cache (`--moe-cache-slots auto`). Lower it (10/4) if RAM is scarce: the remainder streams from NVMe and decode drops noticeably on the first pass. `auto` lets the engine pick from `MemAvailable` at start.
- **INT8 PLE = false (default)** — the LM4 table is 10.2 GB read lazily with `O_DIRECT` row cache from NVMe; measured at ~98.7% of RAM-resident throughput. `true` pins the 20.8 GB INT8 table in RAM — only worth it if you have ~21 GiB free RAM to spare (lookups are slightly faster and NVMe reads drop).
- **MTP depth 2** — lossless speculative decode with the sidecar drafter. Set 0 if VRAM is tight or you suspect MTP mispredicts; try 1 or 3 to taste.
- **Context length / KV quant** — the model's hybrid attention keeps the state cache small: 10.7 KiB/token at `int8` → 128K ≈ 1.37 GB (plus ~63 MB fixed DeltaNet state); 196–256K needs `int4` (~0.67 GB at 196K). 32–64K with `bf16` is also comfortable.
- **Vision = true** — adds image/video input; the vision weights stay in RAM (`--vision-residency ram`) so they don't cost KV space.
- **Extra arguments** — anything in the [engine CLI](https://github.com/SergiioB/xe-serve/blob/main/docs/CLI-REFERENCE.md), e.g. `--prefill-layer-slice 2` (steady latency under long prompts), `--prefix-cache-nvme-dir /data/prefix` (persistent long-context cache), `--idle-exit 900` (not recommended under `--restart unless-stopped`).
- **Auto profile = true** — runs `xe-serve run` so the engine applies its own `--auto` hardware mapping; explicit template values still win. Useful after an engine upgrade changes defaults.

To inspect:

```bash
docker exec xe-serve-b580 xe-serve --version
docker exec xe-serve-b580 xe-serve doctor --model /models/Qwen4-35B-A3B-exl3-3.65 --models-dir /models --no-color
docker logs --tail 200 xe-serve-b580
```

The entrypoint already prints the doctor summary at every start (`[doctor] …` lines).

## Health, logs and container commands

- **Health:** `GET http://<server>:8000/health` (also the Docker HEALTHCHECK; a 1-hour start period covers the first-run download, so the container is not marked unhealthy while downloading).
- **Logs:** Docker → Logs. The container uses json-file with 10 MB × 3 rotation. The startup log contains the recipe line, download progress, the `--list-devices` output, warnings, doctor output, and the exact `exec: …` command line.
- **Passthrough commands:** `docker run --rm --device=/dev/dri ghcr.io/diziwizi/xe-serve-b580-unraid:latest --list-devices` — any arguments are passed straight to `xe-serve` (`--version`, `--list-devices`, `doctor --json`, `serve --help`).

## Troubleshooting

| Symptom in Docker → Logs | Cause / fix |
| --- | --- |
| `no Intel Arc GPU visible to Level Zero` | Host driver or device issue. On Unraid 7.4+ check `lspci`/`dmesg` shows the B580 bound to `xe`; confirm the template still has `--device=/dev/dri` in ExtraParams; enable ReBAR/Above 4G in BIOS; update the GPU firmware (Windows driver or `igsc`). |
| `alloc_buffer` / Level Zero allocation errors, MI_ERR, init crash | Known Unraid 7.4.0-era xe/Level-Zero reports. Confirm you are on 7.4.1+; check `xe-serve doctor` output; free pinned RAM (`MoE host RAM`) or lower `INT8 PLE`; verify `--ulimit memlock=-1:-1` is present. |
| `MemAvailable is X GiB but --moe-host-gb 14 needs about 18 GiB…` | Normal warning when other containers use RAM. Free RAM (stop a container) or lower **MoE host RAM** to 10/4/auto. |
| `not enough free space on /models` | Point **Models** at a larger NVMe pool path; free 29 GB (plus 1 GiB margin). |
| `models path is on 'fuse.shfs'` warning | You set Models to `/mnt/user/...`. Change it to the direct pool path, e.g. `/mnt/cache/appdata/xe-serve-b580/models`. |
| `XES_DOWNLOAD=false but these files are missing…` | Turn Download weights back on, or seed the folder with the exact layout above. |
| Download stalls | Just restart the container; the `.part` resumes. If Hugging Face rate-limits, set a `HF_TOKEN`. |
| `sha256 mismatch for …` | Corrupted transfer; the `.part` was removed. Restart the container to retry. |
| Load is very slow (>2–3 min) after download finished | Expected — mmap/O_DIRECT page-in of experts and PLE rows on first requests; the prefix cache warms up. Check the Models path is NVMe, not array HDD or shfs. |
| Decode much slower than ~80 tok/s | Is the GPU headless? Is `/dev/dri` passed? Is `MoE host RAM` below 14 (experts streaming)? Is **INT8 PLE** on with insufficient RAM (warning in log)? Look at doctor output for pinning or `O_DIRECT` failures. |
| `context 196608 … tested with KV quant int4` warning | Set KV cache quant to `int4` for 192K+ on the 12 GB card. |
| MTP loops/mispredicts | Set **HC G32** to `1` or **MTP depth** to `1`/`0`. |
| Port 8000 already in use | Change **API Port** in the template. |
| After engine upgrade the container exits with new flag errors | Post the log in an issue; set **Auto profile** on as a temporary workaround, or pin the previous image tag. |

## Updates

The template tracks `ghcr.io/diziwizi/xe-serve-b580-unraid:latest`; Unraid's **Update** flow installs new wrapper/engine builds. Weights are compatible across engine versions (v0.14+), so updates do not re-download models; the manifest is only re-checked when the wrapper changes it. The wrapper repo's CI opens a PR when xe-serve publishes a new release; after merge and a new tag, a new image is published. Template XML changes (new fields) need you to re-open the template once (Docker → Add Container → Template, or delete/re-add) — existing containers keep their saved copy of the template.

## Support

Open an issue at [DiziWizi/unraid-templates](https://github.com/DiziWizi/unraid-templates/issues) for template/install problems, or at [SlopWare/xe-serve-b580-unraid](https://forgejo.dizi.dev/SlopWare/xe-serve-b580-unraid/issues) for the wrapper. Include:

- Unraid version, GPU (`lspci` line), kernel driver (`xe`), free RAM,
- the container log from start through the first error, including the `devices:` and `[doctor]` lines,
- the engine version (`docker exec xe-serve-b580 xe-serve --version`) and template settings you changed.

Never paste API keys, `HF_TOKEN`, or other secrets — redact them.

For engine-level bugs (kernels, tok/s, model behaviour), report upstream at [SergiioB/xe-serve issues](https://github.com/SergiioB/xe-serve/issues) with the `doctor --json` output and a short repro.
