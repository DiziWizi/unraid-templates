# xe-serve-b580

Run **Qwen4-35B-A3B** on an **Intel Arc B580** at ~80–120 tokens/s with [xe-serve](https://github.com/SergiioB/xe-serve), a native Level-Zero engine for Battlemage GPUs. This template wraps the upstream engine: it downloads the pinned weights on first start, pins the routed MoE experts in host RAM, streams the PLE n-gram table from NVMe, and serves an OpenAI- and Anthropic-compatible HTTP API on port 8000. Defaults are tuned for long context and ~32 GiB free RAM: **256K context with int4 KV cache, vision on via the BF16 sidecar, MTP depth 3**. Optional extras: 512K context, the EXL3 4.17 checkpoint for 16 GB+ cards, concurrency / prefill tuning, and a download-only provisioning mode.

- Template: [`templates/xe-serve-b580.xml`](https://github.com/DiziWizi/unraid-templates/blob/main/templates/xe-serve-b580.xml)
- Raw template URL: `https://raw.githubusercontent.com/DiziWizi/unraid-templates/main/templates/xe-serve-b580.xml`
- Image: `ghcr.io/diziwizi/xe-serve-b580-unraid:latest` (public; [packages page](https://github.com/users/DiziWizi/packages/container/package/xe-serve-b580-unraid))
- Wrapper source: `SlopWare/xe-serve-b580-unraid` on [Forgejo](https://forgejo.dizi.dev/SlopWare/xe-serve-b580-unraid)
- Engine source: [SergiioB/xe-serve](https://github.com/SergiioB/xe-serve) (Apache-2.0)
- SWAG reverse-proxy sample: [`docs/swag/xe-serve-b580.subdomain.conf`](https://github.com/DiziWizi/unraid-templates/blob/main/docs/swag/xe-serve-b580.subdomain.conf)

There is no web UI. Point chat clients, OpenCode, or scripts at `http://<server>:8000/v1`.

## Quick start

1. Install **xe-serve-b580** from **Apps** (or the raw template URL below) and open its **Docker** page.
2. Check the **Models** and **Data** paths. They default to `/mnt/cache/appdata/xe-serve-b580/...` — keep them on an NVMe cache-pool path, **not `/mnt/user`**. Leave the model, PLE and RAM settings at their defaults unless the doc says otherwise.
3. Click **Apply**. The first start downloads ~29.6 GB from Hugging Face (EXL3 3.65 decoder, LM4 PLE table, MTP sidecar, 852 MiB BF16 vision sidecar). Watch **Docker → Logs** — progress lines appear every 30 seconds and resume if the container restarts.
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
- **The tested Arc B580 recipe, long-context defaults.** `--moe-cache-slots auto --moe-host-gb 14 --ngram-residency nvme --ngram-cache-mb 2048 --kv-quant int4 --max-seq 262144 --prefix-cache --prefix-cache-mb 4096 --prefix-cache-system-map 2 --prefix-cache-nvme-dir /data/prefix --prefix-cache-nvme-gb 32 --served-model-name qwen4 --thinking-token-budget 8192 --vision <sidecar> --vision-residency ram --mtp-k 3` plus `XE_HC_G32=0`. Context ≥ 196608 forces KV quant int4 automatically.
- **Vision on by default.** `Vision = true` downloads the BF16 Qwen4 ViT sidecar (`qwen4_vision.safetensors`, 852 MiB) and passes it explicitly with `--vision-residency ram`; the EXL3 checkpoint embeds F16 vision weights, which xe-serve auto-disables (explicit use fails closed).
- **16 GB+ cards.** `Model = 4.17` downloads the EXL3 4.17 checkpoint (~20.3 GB) for Pro B50 / B60 / B65 / B70; the 12 GB B580 stays on 3.65 or 3.17.
- **Download-only mode.** `Download weights only = true` provisions and verifies the selected files, then exits 0 without starting the server (useful for pre-seeding `/models` before first use, or from a machine without the GPU).
- **Almost everything is a template field.** Model (3.65 / 3.17 / 4.17), the **INT8 PLE + RAM** toggle, context length, KV quant, MTP depth, MoE host RAM, Vision, max concurrency, prefill slicing, prefix-cache RAM/NVMe/system-prompt pinning, PLE row cache, served model name, reasoning effort / thinking budget, request logging, API key, and an advanced Extra arguments box.
- **Preflight in the log.** Free-space check before downloading, FUSE warning for `/mnt/user`, RAM headroom warning for the MoE host tier, context vs KV-quant warning, and the engine's own `xe-serve doctor` output.

## Requirements

- **GPU:** Intel Arc B580 (the recipe is tuned for it; see [Other Battlemage cards](#other-battlemage-cards)), on the Linux **`xe`** kernel driver. Unraid 7.4+ (kernel 6.18) loads `xe` by default for Battlemage. `i915` or no driver = no compute.
- **BIOS:** Resizable BAR / Above 4G decoding enabled.
- **Unraid:** 7.4 or newer, Docker enabled. No extra plugin is required; the **Intel GPU TOP** plugin is useful for temps/utilization but optional.
- **Storage:** ~30 GB free for the default model on the **Models** path — EXL3 3.65 18.0 GB + LM4 PLE 10.2 GB + MTP 0.5 GB + vision 0.85 GB ≈ 29.6 GB. Variations: `Vision = false` saves 0.85 GB (28.7 GB total); EXL3 3.17 saves ~2 GB; EXL3 4.17 is ~20.3 GB instead of 18.0 GB; enabling **INT8 PLE** adds ~10.6 GB. The **Data** path also grows: prefix-cache snapshots are written to `/data/prefix` with a 32 GiB cap by default (persistent NVMe prefix cache is on). Use a **pool path** (`/mnt/cache/...`), never the shfs `/mnt/user/...` share — shfs/FUSE breaks the `O_DIRECT` table reads and slows mmap.
- **RAM:** ≥19 GiB available for the defaults — `MoE host RAM = 14` (all routed experts pinned, 4 GiB headroom) plus ~1 GiB for the RAM-resident vision sidecar. 32 GiB free fits comfortably (~15 GiB pinned total). The default **LM4 + NVMe** PLE mode needs no extra RAM; **INT8 PLE = true** adds ~21 GiB pinned (needs ~36 GiB free — not viable alongside the defaults on a 32 GiB budget). No swap is required, but an OOM-killed Unraid box is unpleasant — free RAM or lower the MoE host tier first.
- **Display:** run the B580 headless (no desktop/VM on it). A compositor on the same card measurably slows decode (~30% on a B580 in engine tests).
- **Architecture:** x86-64 only (amd64 image).

### Other Battlemage cards

The template's defaults are the B580 recipe; for other Arc cards change the listed fields (recipes from the engine's [hardware guide](https://github.com/SergiioB/xe-serve/blob/main/docs/HARDWARE-SETUP-GUIDE.md)):

| Card | Model | PLE | Fields to change | Notes |
| --- | --- | --- | --- | --- |
| Arc B570 (10 GB) | `3.65` or `3.17` | LM4 | `Context length = 131072` or `65536`; `MoE host RAM = 14` or `4`; `Vision = false` | Smaller card; 3.17 is the safest fit |
| **Arc B580 (12 GB)** | `3.65` (default) or `3.17` | LM4 | defaults as shipped (256K / int4 / vision / MTP 3) | 512K is an option with a decode trade-off |
| Arc Pro B50 (16 GB) | `4.17` | INT8 | `MoE host RAM = 16` | Full expert mirror pinned in host RAM |
| Arc Pro B60 (24 GB) | `4.17` | INT8 | `Max concurrent requests = 4`, `Prefill layer slice = 2` | Card fits the whole checkpoint in VRAM |
| Arc B65 / B70 (32 GB) | `4.17` (or upstream XeBit quants) | INT8/BF16 | `Prefill layer slice = 2`; higher contexts (`int4` KV) | Not tuned by this template |

The container name and image stay `xe-serve-b580-unraid`; only the template fields change.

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

### Pre-seed the weights first (optional)

Set **Download weights only = true** (advanced), start the container, wait for `XES_DOWNLOAD_ONLY=true: selected weights are present … exiting`, then set it back to false and start normally. Or run one-shot on any machine with enough disk:

```bash
docker run --rm -e XES_DOWNLOAD_ONLY=1 \
  -v /mnt/cache/appdata/xe-serve-b580/models:/models \
  ghcr.io/diziwizi/xe-serve-b580-unraid:latest
```

This downloads, resumes, and SHA-256-verifies exactly what the selected fields need (no GPU required, no server started).

## Settings

| Setting (template) | Env | Default | Notes |
| --- | --- | --- | --- |
| API Port | (port 8000) | `8000` | HTTP API on container port 8000 |
| Models | (path → `/models`) | `/mnt/cache/appdata/xe-serve-b580/models` | Weight storage; must be a pool path, not `/mnt/user` |
| Data | (path → `/data`) | `/mnt/cache/appdata/xe-serve-b580/data` | Hot-expert profile, scratch, prefix-cache snapshots in `/data/prefix` (up to 32 GiB, disposable) |
| Model | `XES_MODEL` | `3.65` | `3.65` = best quality (EXL3 3.65 bpw); `3.17` = smaller, a few % faster, ~2× coding KL; `4.17` = 16 GB+ cards only (~20.3 GB download) |
| INT8 PLE + RAM residency | `XES_PLE_BIG` | `false` | `false` = LM4 10.2 GB table on NVMe; `true` = INT8 20.8 GB table pinned in RAM (~21 GiB) |
| Context length | `XES_MAX_SEQ` | `262144` | Options 32K / 64K / 128K / 192K / 256K / **512K**; ≥ 196608 forces KV quant `int4` |
| MoE host RAM (GiB) | `XE_MOE_HOST_GB` | `14` | 14 = all experts pinned (EXL3 3.65); or `auto` / 10 / 4 |
| KV cache quant *(advanced)* | `XES_KV_QUANT` | `int4` | `int4` default (~5.35 KiB/token; fits 256K/512K on 12 GB); `int8`/`bf16` only for shorter contexts (auto-overridden at ≥ 196608) |
| MTP depth *(advanced)* | `XES_MTP_K` | `3` | Lossless speculative decode; `2` is the upstream receipt's other setting; `0` disables and drops the drafter |
| Vision | `XES_VISION` | `true` | Image/video input; downloads the 852 MiB BF16 sidecar and keeps it in RAM (~1 GiB, not VRAM) |
| Max concurrent requests *(advanced)* | `XES_MAX_CONCURRENT` | `1` | `1`/`2`/`4`; each extra slot needs KV/state budget and can shorten usable context |
| Prefill layer slice *(advanced)* | `XES_PREFILL_SLICE` | `0` | `0` = engine default; `2`/`4` interleaves prefill for steadier latency under long prompts |
| Persistent prefix cache (NVMe) *(advanced)* | `XES_PREFIX_NVME` | `true` | Stores prefix snapshots in `/data/prefix`; survives container restarts |
| NVMe prefix cache size (GiB) *(advanced)* | `XES_PREFIX_NVME_GB` | `32` | Shared GiB limit for `/data/prefix` when persistent prefix cache is on |
| Prefix cache RAM (MB) *(advanced)* | `XES_PREFIX_CACHE_MB` | `4096` | Tier-2 host-RAM budget (`auto` = up to 4 GiB, at most 25% of free RAM; `0` = live-slot only; or 1024–8192) |
| Pinned system-prompt snapshots *(advanced)* | `XES_PREFIX_SYSTEM_MAP` | `2` | Pin N distinct system-prompt base snapshots in Tier-2 RAM so they resist eviction; ideal for agent clients |
| PLE row cache (MB) *(advanced)* | `XES_NGRAM_CACHE_MB` | `2048` | Row cache for the NVMe PLE table (16..16384); 2048 uses spare RAM for a better hit rate |
| Served model name *(advanced)* | `XES_SERVED_MODEL_NAME` | `qwen4` | Model id in `/v1/models` and responses; stays stable across EXL3 version switches |
| Reasoning effort *(advanced)* | `XES_REASONING_EFFORT` | `default` | Server default: `default`, `low`, `medium`, `high`, `xhigh`, or `off` (`--no-think`) |
| Thinking token budget *(advanced)* | `XES_THINKING_BUDGET` | `8192` | Hard cap on thinking tokens (`--thinking-token-budget N`) when a request does not set one |
| Request logging *(advanced)* | `XES_LOG_REQUESTS` | `false` | One `[req]` line per request; requires Max concurrent requests ≥ 2 |
| API key *(advanced, masked)* | `XES_API_KEY` | empty | Optional bearer key; exported as `XE_API_KEY`, never on the command line |
| HC G32 *(advanced)* | `XE_HC_G32` | `0` | MTP tuning; `0` is +5% on native B580, use `1` only if MTP mispredicts |
| Auto profile *(advanced)* | `XES_AUTO` | `false` | Use `xe-serve run` (auto hardware profile) instead of the pinned recipe |
| Download weights *(advanced)* | `XES_DOWNLOAD` | `true` | `false` requires a pre-seeded Models folder |
| Download weights only *(advanced)* | `XES_DOWNLOAD_ONLY` | `false` | Provision + verify, then exit 0 without starting the server |
| Hugging Face token *(advanced, masked)* | `HF_TOKEN` | empty | Only for rate limits; repos are public |
| Extra arguments *(advanced)* | `XES_EXTRA_ARGS` | empty | Appended to the engine command line |

**ExtraParams** (fixed by the template): `--device=/dev/dri --ulimit memlock=-1:-1 --init --security-opt=no-new-privileges:true` plus json-file log rotation. `memlock` is **required** — the pinned MoE host RAM and RAM-resident PLE table fail or degrade without it. `/dev/dri` is passed whole; Level Zero only sees the Intel GPU, so a second AMD iGPU render node is harmless.

## Permissions

The container runs as **root inside the container** (Unraid-idiomatic, and needed to open the host's render node regardless of GID). It is not privileged; only `/dev/dri` is exposed, and `no-new-privileges` is set. There are no PUID/PGID fields — the Models and Data folders can be owned by `root:root`; the engine only reads `/models` and writes its small state into `/data`.

## First boot and model downloads

The entrypoint logs the engine version and the selected recipe, checks free disk space, then downloads each missing file from `https://huggingface.co/<repo>/resolve/<commit-sha>/<path>?download=true` into `Models` (a `.part` file during transfer, resume-safe with HTTP range requests). Every 30 s it prints `file: X / Y MiB` (bytes for sub-MiB files). Large files are SHA-256 verified before being moved into place; a tiny `<file>.ok` marker stores the checksum so later starts skip verification and re-downloads.

If a download fails, the `.part` is kept — restart the container and it resumes. A checksum mismatch removes the `.part` and stops with an error so the next start retries cleanly.

### Expected first-start log

```text
[2026-12-22T07:44:36Z] xe-serve-b580-unraid 0.2.0 | engine xe-serve 0.18.0
[2026-12-22T07:44:36Z] model EXL3 3.65 | PLE LM4 + NVMe | ctx 262144 | kv int4 | mtp 3 | vision true | moe-host 14 GiB
[2026-12-22T07:44:36Z] weights to fetch: 28227 MiB | free on models path: 233000 MiB
[2026-12-22T07:44:36Z] downloading Qwen4-35B-A3B-exl3-3.65/model-00001-of-00003.safetensors: 0 B / 8549 MiB
[2026-12-22T07:45:06Z]   Qwen4-35B-A3B-exl3-3.65/model-00001-of-00003.safetensors: 812 / 8549 MiB
...
[2026-12-22T08:31:12Z] verifying PLE/qwen4_vision.safetensors sha256
[2026-12-22T08:31:12Z] ready PLE/qwen4_vision.safetensors
[2026-12-22T08:31:12Z] Level Zero devices: Device 0: Intel(R) Arc(TM) B580 Graphics|VRAM 11.33 GiB
[2026-12-22T08:31:12Z] running: xe-serve doctor (advisory)
[doctor] ...
[2026-12-22T08:31:13Z] exec: xe-serve serve --model /models/Qwen4-35B-A3B-exl3-3.65 --ngram-table /models/PLE/ngram_lm4_row128.bin --ngram-residency nvme --ngram-cache-mb 2048 --moe-cache-slots auto --moe-host-gb 14 --moe-hot-profile /data/qwen4-exl3-3.65.xeh1 --kv-quant int4 --max-seq 262144 --prefix-cache --served-model-name qwen4 --host 0.0.0.0 --port 8000 --mtp-weights /models/PLE/qwen4_mtp_1207_xebit4.safetensors --mtp-k 3 --vision /models/PLE/qwen4_vision.safetensors --vision-residency ram --prefix-cache-nvme-dir /data/prefix --prefix-cache-nvme-gb 32 --thinking-token-budget 8192 --prefix-cache-mb 4096 --prefix-cache-system-map 2
```

Good signs: `weights to fetch` matches your free space, `Level Zero devices` lists the Arc card, `[doctor]` has no FAIL lines, and the final `exec:` line carries the flags you expect. `WARN: models path is on 'fuse…'` means your Models path is on `/mnt/user` — move it.

### Pre-seeded layout

With `XES_DOWNLOAD=false` these files must exist under Models (see `models.manifest.tsv` in the release assets or inside the image at `/opt/xe-serve-unraid/models.manifest.tsv` for names, sizes and SHA-256):

```
Qwen4-35B-A3B-exl3-3.65/   # config.json, tokenizer*, model-*.safetensors, mtp3.safetensors, … (no ngram_embedding.safetensors)
Qwen4-35B-A3B-exl3-3.17/   # same, when XES_MODEL=3.17
Qwen4-35B-A3B-exl3-4.17/   # same, when XES_MODEL=4.17
PLE/ngram_lm4_row128.bin   # or PLE/ngram_int8_row128.bin when INT8 PLE is enabled
PLE/qwen4_mtp_1207_xebit4.safetensors
PLE/qwen4_vision.safetensors   # default on (BF16 ViT, 852 MiB); only needed when Vision is enabled
```

The model repo ships a 20.8 GB `ngram_embedding.safetensors` that xe-serve does **not** use (the separate PLE repo replaces it) — the manifest excludes it deliberately, which is why the EXL3 3.65 download is 18 GB rather than 39 GB.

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

Anthropic-compatible: `POST /v1/messages` with `x-api-key: YOUR_API_KEY` (or `Authorization: Bearer`). Responses API: `/v1/responses`. Health: `GET /health`. If an **API key** is set in the template, send it as `Authorization: Bearer KEY` (or `x-api-key`) on every request except `/health` and `OPTIONS`.

OpenAI SDK (Python):

```python
from openai import OpenAI
client = OpenAI(base_url="http://<server>:8000/v1", api_key="YOUR_API_KEY")
r = client.chat.completions.create(model="qwen4", messages=[{"role": "user", "content": "Hello"}])
```

The served model id is **`qwen4`** by default (`Served model name`), so client configs stay valid when you switch EXL3 3.65 / 3.17 / 4.17.

The engine keeps a prefix cache by default, so multi-turn agents and repeated system prompts avoid reprocessing. Extended reasoning is emitted as ordinary reasoning content in the stream — clients that support `reasoning_content`/thinking blocks handle it directly.

Vision requests use the standard OpenAI `image_url` content parts (or Anthropic image blocks); Vision is on by default.

### Reverse proxy / remote access

The API is plain HTTP with optional bearer auth. For remote access put it behind SWAG/NPM with TLS, set an API key, and raise proxy read/send timeouts (streaming responses and prefill on long prompts can take tens of seconds). A SWAG sample is included: [`docs/swag/xe-serve-b580.subdomain.conf`](https://github.com/DiziWizi/unraid-templates/blob/main/docs/swag/xe-serve-b580.subdomain.conf) (it disables proxy buffering for SSE and sets 600 s timeouts). Do not port-forward an unauthenticated instance.

## Data, backups and restore

- **Models** — re-downloadable from the pinned manifest; exclude from backups if space matters (~29 GB). If backed up, no secrets are included.
- **Data** — mostly disposable: `qwen4-exl3-<ver>.xeh1` (hot-expert profile, safe to delete; regenerates), `/data/prefix` prefix-cache snapshots (up to 32 GiB with the default persistent cache; safe to delete or exclude from backups), engine scratch. Back up the folder only if you want the tuned hot-expert profile.
- There are no encryption keys or credentials in appdata. If you store an **API key** in the template, it lives in the template XML on the Unraid boot USB, not in appdata.

## Performance and tuning

Measured on a native **B580 (12 GB)** with the engine's own receipts (v0.17–v0.18):

| Configuration | Decode | Notes |
| --- | --- | --- |
| **EXL3 3.65 + MTP depth 2/3 + vision @ 192–196K, int4 KV** (upstream B580 receipt #151) | **83 tok/s serial; 108–120 tok/s with MTP-K2/K3** | 94–114 tok/s at 66K context; ~2,100–2,200 tok/s prefill. Our defaults (256K int4 + vision + MTP 3) add ~0.35 GB KV → same class, slightly fewer expert slots |
| **Default 256K int4** | **~100–115 tok/s expected** | Projected from the receipt above; not separately measured on a B580 |
| 512K int4 | ~75–95 tok/s expected | ~2.8 GB KV (+1.4 GB over 256K) cuts hot-expert slots ~25–30%; full-prompt prefill ~4 min — measure before relying on it |
| EXL3 3.65 + `MTP depth 0` | ~83 tok/s | Baseline above |
| EXL3 3.17 + MTP | ~86 tok/s serial; ~107–115 tok/s with MTP | Smaller download, higher code KL |
| EXL3 3.65 with `Extra arguments = --kv-quant int4 --max-seq 196608` | same class | ~200K context fits 12 GB (the daily-driver setup in issue #151) |

What each knob does:

- **MoE host RAM = 14** — keeps all routed experts pinned in host RAM (13.3 GiB for EXL3 3.65); VRAM acts as a hot-expert slot cache (`--moe-cache-slots auto`). Lower it (10/4) if RAM is scarce: the remainder streams from NVMe and decode drops on first pass. `auto` lets the engine pick from `MemAvailable` at start.
- **INT8 PLE = false (default)** — the LM4 table is 10.2 GB read lazily with `O_DIRECT` row cache from NVMe; measured at ~98.7% of RAM-resident throughput. `true` pins the 20.8 GB INT8 table in RAM — only worth it with ~21 GiB free.
- **MTP depth 3** — lossless speculative decode with the sidecar drafter (upstream receipt runs K2/K3 at 108–120 tok/s). Set 2 to A/B, 0 if VRAM is tight or you suspect MTP mispredicts.
- **Context length / KV quant** — hybrid attention keeps the state cache small: ~10.7 KiB/token at `int8`, ~5.35 KiB/token at `int4` (plus ~63 MB fixed DeltaNet state) → 256K int4 ≈ 1.40 GB, 512K int4 ≈ 2.80 GB, 1M int4 ≈ 5.6 GB. Default is **256K + int4**. 512K fits on 12 GB but reduces expert slots and slows decode (see table); 1M is not offered on 12 GB. Context ≥ 196608 forces int4 automatically (int8/bf16 override logged as WARN).
- **Vision = true (default)** — downloads the 852 MiB BF16 ViT sidecar and keeps it in RAM (`--vision-residency ram`); adds ~1 GiB RAM and ~72 ms/image. Costs +1.0 GiB VRAM instead if placed there.
- **Max concurrent requests** — 1 is right for single-agent use. 2–4 lets parallel clients share the server; each slot needs its own KV/state budget and `--log-requests` (available via Extra arguments once ≥2) prints per-request tok/s, queue and cache lines.
- **Prefill layer slice = 2** — interleaves prefill chunks between layers for steadier latency on long prompts; prefill stays near the same speed. The Pro B60/B70 recipes use it.
- **Persistent prefix cache (NVMe)** — writes prefix snapshots to `/data/prefix` (default on; size via `NVMe prefix cache size`, 32 GiB). Restarts keep long-context warm starts; costs NVMe writes.
- **Prefix cache RAM / pinned system-prompt snapshots** — default 4096 MB Tier-2 host RAM with 2 pinned system-prompt base snapshots: a large constant system prompt stops being re-prefilled after eviction and spills to NVMe with persistent cache on. Lower the RAM budget if you need the host memory; `auto` lets the engine size it (up to 4 GiB, at most 25% of free RAM).
- **PLE row cache (MB)** — the NVMe-resident LM4 table is read with `O_DIRECT` through a row cache; default 2048 MB (engine default 256) uses spare RAM for a better hit rate.
- **Reasoning effort / thinking budget** — server-side defaults for clients that don't send their own: `Reasoning effort = default|low|medium|high|xhigh|off` and `Thinking token budget = 8192` (`--thinking-token-budget N`). Caps runaway thinking on long agent turns; add `--thinking-budget-message default` via Extra arguments for a wrap-up cue.
- **Served model name** — advertises `qwen4` in `/v1/models` regardless of which EXL3 folder is active.
- **Request logging** — `true` (with Max concurrent ≥ 2) prints one `[req]` line per request: prompt/cached/recomputed tokens, `queue_ms`, wait reason, prefix tier (`live`/`snapshot`/`miss`), outcome. Pair with `/metrics` for dashboards.
- **Auto profile = true** — runs `xe-serve run` so the engine applies its own `--auto` hardware mapping; explicit template values still win. Useful after an engine upgrade changes defaults.
- **Extra arguments** — anything in the [engine CLI](https://github.com/SergiioB/xe-serve/blob/main/docs/CLI-REFERENCE.md).

To inspect:

```bash
docker exec xe-serve-b580 xe-serve --version
docker exec xe-serve-b580 xe-serve doctor --model /models/Qwen4-35B-A3B-exl3-3.65 --models-dir /models --no-color
docker logs --tail 200 xe-serve-b580
```

The entrypoint already prints the doctor summary at every start (`[doctor] …` lines).

## Health, logs and container commands

- **Health:** `GET http://<server>:8000/health` (also the Docker HEALTHCHECK; a **4-hour** start period covers a slow ~30 GB first download, so Docker/Unraid do not report Unhealthy while the model is still being provisioned). `/health` is exempt from the API key and returns JSON: `status`, `model`, `architecture`, `device`, `vram_gib`, `vram_kv_pool_gib`, `max_seq`, `effective_max_seq`, `kv_pool_capacity_tokens`, `kv_pool_used_tokens`, `kv_pool_free_tokens`, `compact_at_tokens`, `version`.
- **Unraid health indicator:** the Docker tab shows Healthy / Unhealthy / No health check from the image HEALTHCHECK (30 s interval, 5 s timeout, 3 retries). Unraid does not auto-restart unhealthy containers; use Autoheal or a User Script (`docker inspect --format '{{.State.Health.Status}}' xe-serve-b580`) if you want that.
- **Metrics:** `GET /metrics` exposes Prometheus series (VRAM/KV pool, prefix cache, response history, and with Max concurrent ≥ 2 the scheduler queue gauges and histograms). It requires `Authorization: Bearer KEY` when an API key is set. Example scrape config:

  ```yaml
  - job_name: xe-serve-b580
    metrics_path: /metrics
    authorization:
      credentials: YOUR_API_KEY
    static_configs:
      - targets: ["SERVER:8000"]
  ```
- **Logs:** Docker → Logs. The container uses json-file with 10 MB × 3 rotation. The startup log contains the recipe line, download progress, the `--list-devices` output, warnings, doctor output, and the exact `exec: …` command line.
- **Passthrough commands:** `docker run --rm --device=/dev/dri ghcr.io/diziwizi/xe-serve-b580-unraid:latest --list-devices` — any arguments are passed straight to `xe-serve` (`--version`, `--list-devices`, `doctor --json`, `serve --help`).

## Troubleshooting

| Symptom in Docker → Logs | Cause / fix |
| --- | --- |
| `no Intel Arc GPU visible to Level Zero` | Host driver or device issue. On Unraid 7.4+ check `lspci`/`dmesg` shows the B580 bound to `xe`; confirm the template still has `--device=/dev/dri` in ExtraParams; enable ReBAR/Above 4G in BIOS; update the GPU firmware (Windows driver or `igsc`). |
| `alloc_buffer` / Level Zero allocation errors, MI_ERR, init crash | Known Unraid 7.4.0-era xe/Level-Zero reports. Confirm you are on 7.4.1+; check `xe-serve doctor` output; free pinned RAM (`MoE host RAM`) or lower `INT8 PLE`; verify `--ulimit memlock=-1:-1` is present. |
| `MemAvailable is X GiB but --moe-host-gb 14 needs about 18 GiB…` | Normal warning when other containers use RAM. Free RAM (stop a container) or lower **MoE host RAM** to 10/4/auto. |
| `not enough free space on /models` | Point **Models** at a larger NVMe pool path; free the required space (plus 1 GiB margin). |
| `models path is on 'fuse.shfs'` warning | You set Models to `/mnt/user/...`. Change it to the direct pool path, e.g. `/mnt/cache/appdata/xe-serve-b580/models`. |
| `XES_DOWNLOAD=false but these files are missing…` | Turn Download weights back on, or seed the folder with the exact layout above. The log lists every missing file. |
| Vision requests fail / engine exits mentioning vision | Keep **Vision = true** and **Download weights = true** so the 852 MiB `qwen4_vision.safetensors` sidecar is present; EXL3's embedded F16 vision is refused by the engine. |
| Download stalls | Just restart the container; the `.part` resumes. If Hugging Face rate-limits, set a `HF_TOKEN`. |
| `sha256 mismatch for …` | Corrupted transfer; the `.part` was removed. Restart the container to retry. |
| Load is very slow (>2–3 min) after download finished | Expected — mmap/O_DIRECT page-in of experts and PLE rows on first requests; the prefix cache warms up. Check the Models path is NVMe, not array HDD or shfs. |
| Decode much slower than ~80 tok/s | Is the GPU headless? Is `/dev/dri` passed? Is `MoE host RAM` below 14 (experts streaming)? Is **INT8 PLE** on with insufficient RAM (warning in log)? Look at doctor output for pinning or `O_DIRECT` failures. |
| `XES_MAX_SEQ=… needs KV quant int4 … overriding` warning | Expected if you set KV quant `int8`/`bf16` with context ≥ 196608: the entrypoint forces `int4` (only value that fits 12 GB at that length). |
| `XES_LOG_REQUESTS=true requires XES_MAX_CONCURRENT >= 2` | Upstream `--log-requests` only works with ≥ 2 slots. Raise Max concurrent requests to 2/4 or turn Request logging off. |
| Long agent turns re-prefill the system prompt after an idle period/restart | Defaults already pin 2 system-prompt snapshots, give the prefix cache 4 GiB and keep NVMe snapshots (/data/prefix). Raise Pinned system-prompt snapshots to 4 or Prefix cache RAM to 8192 MB, and confirm `/data/prefix` is on NVMe with free space. |
| Container shows Unhealthy while Docker → Logs is still downloading | First download exceeded the 4 h grace; it is still progressing (or pre-seed with Download weights only). It flips Healthy when the server answers `/health`. |
| MTP loops/mispredicts | Set **HC G32** to `1` or **MTP depth** to `1`/`0`. |
| Model `4.17` fails to load on a 12 GB card | 4.17 (~17 GiB decoder) needs a 16 GB+ card (Pro B50/B60/B65/B70). Use 3.65 or 3.17 on the B580. |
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
