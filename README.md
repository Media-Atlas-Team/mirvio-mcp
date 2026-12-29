# Mirvio Cloud Video & Audio Tools — Hosted MCP Server (`v1.3.0`)

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-ai.mirvio%2Fcloud--video--tools%20v1.3.0-2563eb)](https://registry.modelcontextprotocol.io/v0.1/servers/ai.mirvio%2Fcloud-video-tools/versions)
[![Mirvio MCP connector](https://glama.ai/mcp/connectors/ai.mirvio/cloud-video-tools/badges/score.svg)](https://glama.ai/mcp/connectors/ai.mirvio/cloud-video-tools)
[![Mirvio Downloader v1.7.1](https://img.shields.io/badge/Chrome%20Extension-Mirvio%20Downloader%20v1.7.1-16a34a)](https://chromewebstore.google.com/detail/mirvio-downloader-%E2%80%94-save/dehkebdjcfhiflbbefoffldchgkfinne)

Official documentation, Official MCP Registry `server.json` manifest, `smithery.yaml` remote config, and client setup guide for **Mirvio Cloud Video & Audio Tools** (`ai.mirvio/cloud-video-tools`, **`v1.3.0`**), published by **Media Atlas**.

> **Endpoint & Authentication Summary:**
> - **MCP JSON-RPC Endpoint (`POST`):** **`https://mirvio.ai/api/mcp`** (stateless Streamable HTTP; send `Accept: application/json, text/event-stream`).
> - **Human Documentation Page (`GET` only):** [`https://mirvio.ai/mcp`](https://mirvio.ai/mcp) — sending `POST` to `/mcp` returns **`HTTP 405 Method Not Allowed`**. Always point MCP clients at **`https://mirvio.ai/api/mcp`**.
> - **Public Read-Only Discovery (`initialize`, `tools/list`):** Works **without credentials** directly on `POST https://mirvio.ai/api/mcp`, as well as via [`https://mirvio.ai/server.json`](https://mirvio.ai/server.json), [`https://mirvio.ai/.well-known/mcp/server-card.json`](https://mirvio.ai/.well-known/mcp/server-card.json), and [`https://mirvio.ai/.well-known/mcp.json`](https://mirvio.ai/.well-known/mcp.json).
> - **Authenticated Tool Calls (`tools/call`):** Require a revocable personal Bearer token (`Authorization: Bearer <MIRVIO_MCP_TOKEN>`, up to 10 active tokens per account) created at [`https://mirvio.ai/account?tab=ai-mcp`](https://mirvio.ai/account?tab=ai-mcp). Calling `tools/call` without a valid Bearer token returns **`HTTP 401`**.

> This repository contains public documentation and client configuration only. Mirvio's application and cloud worker runtime are closed-source.

- **MCP Endpoint (`POST`):** `https://mirvio.ai/api/mcp`
- **MCP Docs (`GET`):** [https://mirvio.ai/mcp](https://mirvio.ai/mcp) · **Token Management:** [https://mirvio.ai/account?tab=ai-mcp](https://mirvio.ai/account?tab=ai-mcp)
- **Official MCP Registry ID:** [`ai.mirvio/cloud-video-tools` (`v1.3.0`)](https://registry.modelcontextprotocol.io/v0.1/servers/ai.mirvio%2Fcloud-video-tools/versions)
- **Glama Connector:** [https://glama.ai/mcp/connectors/ai.mirvio/cloud-video-tools](https://glama.ai/mcp/connectors/ai.mirvio/cloud-video-tools)
- **Smithery Manifest:** [`smithery.yaml`](./smithery.yaml)
- **Mirvio Downloader Chrome Extension (`v1.7.1`):** [Chrome Web Store (Direct Install)](https://chromewebstore.google.com/detail/mirvio-downloader-%E2%80%94-save/dehkebdjcfhiflbbefoffldchgkfinne)
- **Canonical Paid Video & Native Ad Specs:** [https://mirvio.ai/specs](https://mirvio.ai/specs) · [AppLovin / Axon Video Spec Checker (`/specs/applovin-axon-video`)](https://mirvio.ai/specs/applovin-axon-video) · Live JSON API [`https://mirvio.ai/ad-specs.json`](https://mirvio.ai/ad-specs.json)
- **Zero-Upload Browser Tools (`64` live) + Unified CapCut-Grade `/editor`:** [https://mirvio.ai/tools](https://mirvio.ai/tools)
- **LLM Reference & Pricing:** [`https://mirvio.ai/llms.txt`](https://mirvio.ai/llms.txt) · [Pricing (`/pricing`)](https://mirvio.ai/pricing) · [All-Access Bundle (`/bundle`)](https://mirvio.ai/bundle) · [Switch Playbooks (`/switch`)](https://mirvio.ai/switch)
- **Support:** `support@mirvio.ai` · `contact@mediaatl.as`

---

## Hosted MCP Tools (`9` Tools incl. `prepare_meta_bulk_batch` & Unified `/editor` Studio)

Matches live `POST https://mirvio.ai/api/mcp` (`tools/list`, server `1.2.0`) and [`server.json`](./server.json):

| Tool | Access | Cost | Purpose |
|---|---|---|---|
| `get_capabilities` | Read-only | Included | Lists all 9 cloud operations, output costs, and example options for RGB Glitch Scan and Side Voice + Center Layer. |
| `get_account` | Read-only | Included | Shows your Mirvio plan, remaining cloud video jobs, and per-tool output cost schedule. |
| `create_upload` | Write | Included | Issues a 1-hour signed upload URL for one file (up to 2 GB paid / 250 MB starter free tier) and returns a `curl` upload command. |
| `confirm_upload` | Write | Included | Confirms a completed upload receipt so it can enter cloud job queues. |
| `submit_jobs` | Write | 1 output / variant | Queues 1–10 operations (up to 40 cloud outputs) across `reframe`, `compress`, `metadata`, `creative_mesh`, `audio_mesh`, `thumbnails`, `audio_split`, `video_join`, and `audio_join`. Requires `acknowledgeVideoJobs` matching exact output count. |
| `get_job_status` | Read-only | Included | Checks batch job status (`queued`, `running`, `done`, `failed`, `canceled`, `expired`). Failed and canceled jobs automatically refund quota. |
| `get_download_url` | Read-only | Included | Returns a signed 5-minute download URL for a completed job (results expire 24 hours after completion). |
| `prepare_swipeharbor_remake_plan` | Read-only | Included | Converts a SwipeHarbor creative hook, CTA, vertical, and network into a Mirvio creative production checklist backed by `/ad-specs.json` safe zones, 3 hook-variation rewrites, Script Diff prompts, and direct Mirvio tool deep links. |

### 9 Cloud Video, Audio, Metadata & Hash Operations (`submit_jobs`)

- **`reframe`** — Smart aspect-ratio conversion (`9:16`, `1:1`, `16:9`, `4:5`) with center crop or blurred background (`1` cloud output)
- **`compress`** — Target file-size compression and bitrate normalization (`1` cloud output)
- **`metadata`** — Replace supported device and capture metadata tags for clean creative testing (`1` cloud output)
- **`creative_mesh`** — Batch creative variants with optional RGB Glitch Scan, image layers, and color controls (`1` cloud output per variant)
- **`audio_mesh`** — Audio presets, phase repair, or Side Voice + Center Layer mixing (`1` cloud output)
- **`thumbnails`** — Extract up to 50 crisp frames into one downloadable archive (`1` cloud output)
- **`audio_split`** — Split audio into timed parts in one result (`1` cloud output)
- **`video_join`** — Join 2–6 uploaded videos in sequence (`1` cloud output)
- **`audio_join`** — Join 2–20 uploaded audio files in sequence (`1` cloud output)

*(A file change does not guarantee ad reach, ad approval, or lower ad costs. YouTube, DRM, paywalls, private/password-protected videos, live streams, and encrypted streams are not supported.)*

---

## All-in-One Browser CapCut Replacement (`/editor`) — Zero Watermarks

Mirvio unifies multi-clip video editing, **1-Click Auto-Cut Silence** (jump cuts), **WYSIWYG Color Filters & Transitions**, **Built-In AI Auto-Captions** (all-clips Whisper transcription, 5 pro styles, inline word-timed cue editor, `.SRT`/`.VTT` import & export), **4-Track Visual Timeline** (`V1 Video`, `T1 Hook`, `C1 Subs`, `A1 Audio`), and **4-Channel Bulk Ad Launch** into one browser studio:

- **Live CapCut Pro Video Editor (5-track V2 B-Roll, Canvas Drag, Brand Kit, Auto-Cut, AI Captions, Mic Voiceover):** [`https://mirvio.ai/editor`](https://mirvio.ai/editor)
- **Live Paid-Ad Canva Static Studio (8 DR Templates, 4-Ratio ZIP, 15-Variant Batch Matrix):** [`https://mirvio.ai/design`](https://mirvio.ai/design) · [`https://mirvio.ai/features/static-ad-studio`](https://mirvio.ai/features/static-ad-studio)
- **Live AI Gen Studio (Flux Ad Images, Bria BG Remover, Wan 5s B-Roll, Kokoro US Voiceover):** [`https://mirvio.ai/ai-studio`](https://mirvio.ai/ai-studio) · [`https://mirvio.ai/features/ai-ad-generator`](https://mirvio.ai/features/ai-ad-generator)
- **Feature Spec & Comparison vs CapCut / VEED / Descript / Kapwing:** [`https://mirvio.ai/features/video-editor`](https://mirvio.ai/features/video-editor) · [`https://mirvio.ai/alternatives/capcut-alternative`](https://mirvio.ai/alternatives/capcut-alternative) · [`https://mirvio.ai/compare/uniqvid`](https://mirvio.ai/compare/uniqvid)
- **4-Channel Bulk Ad Launcher (Meta API v25.0 + TikTok / NewsBreak / AppLovin):** [`https://mirvio.ai/features/meta-bulk-uploader`](https://mirvio.ai/features/meta-bulk-uploader)

---

## Mirvio Downloader `v1.7.1`, Zero-Upload Browser Tools & `/ad-specs.json`

- **Mirvio Downloader `v1.7.1` ([Chrome Web Store](https://chromewebstore.google.com/detail/mirvio-downloader-%E2%80%94-save/dehkebdjcfhiflbbefoffldchgkfinne)):** Direct MP4, WebM, and MOV saves with zero watermarks and no account required, plus browser-local Safe-Zone Overlay toggles (TikTok 9:16, IG Reels 9:16, YT Shorts 9:16, Meta Feed 4:5), local Video Spec Check (resolution, aspect ratio, H.264 odd-dimension trap, 5-network readiness), and 21 ad-tag/tracker/funnel labels.
- **64 Zero-Upload Browser Tools ([`mirvio.ai/tools`](https://mirvio.ai/tools)):** 100% client-side, zero-login browser utilities powered by WebAssembly / `ffmpeg.wasm`, including:
  - [Video Ad Audit](https://mirvio.ai/tools/video-ad-audit) — placement checks, local ITU-R BS.1770 `-14 LUFS` loudness, bitrate envelope, and 0–5s Hook Frame Sheet PNG
  - [Video Masher](https://mirvio.ai/tools/video-masher) — batch-stitch up to 36 Hook × Body (× CTA) permutations locally with SHA-256 proof and ZIP export
  - [Script Diff](https://mirvio.ai/tools/script-diff) — Control (A) vs. Variant (B) VSL/UGC script comparator with isolated 0–5s Hook Window audit and WPM spoken-duration delta
  - [Meta Ad Preview & Safe Zone](https://mirvio.ai/tools/meta-ad-preview-and-safe-zone) & [Social-to-Native Ad Adapter](https://mirvio.ai/tools/social-to-native-ad-adapter)
- **Canonical Paid Video & Native Ad Specs ([`/specs`](https://mirvio.ai/specs) · [`/specs/applovin-axon-video`](https://mirvio.ai/specs/applovin-axon-video) · [`/ad-specs.json`](https://mirvio.ai/ad-specs.json)):** CORS-enabled JSON feed with pixel safe-zone insets, aspect ratios, codec/loudness targets (`-14 LUFS`), and copy limits for AppLovin / Axon 9:16 video, TikTok 9:16, Instagram Reels 9:16, YouTube Shorts 9:16, Meta Feed 4:5 & 1:1, YouTube/Rumble VSL 16:9, NewsBreak Native Video, MSN Native, Yahoo Native, Taboola, Outbrain, RevContent, and MGID.

---

## Pricing & `$149/mo` 22-Tool All-Access Bundle (Whop Billing)

- **Mirvio Standalone ([`/pricing`](https://mirvio.ai/pricing)):**
  - **Free Tier:** **5 free cloud outputs (no card required)** + full 8-tool Hosted MCP access + all zero-upload browser tools.
  - **Starter:** **`$20/mo`** (`500` cloud outputs/month, up to 2 GB source files)
  - **Pro:** **`$49/mo`** (`1,500` cloud outputs/month)
  - **Studio:** **`$99/mo`** (`5,000` cloud outputs/month)
  - *(Yearly billing includes 2 months free — 10 monthly payments.)*
- **All-Access Bundle — `$149/mo` (`$1,490/yr`, save `$29.99/mo` via Whop at [`mirvio.ai/bundle`](https://mirvio.ai/bundle)):** Unifies **Mirvio Studio** (`$99/mo`, `5,000` cloud outputs/month, 8-tool Cloud MCP) with **[SwipeHarbor Pro](https://swipeharbor.com/plans)** (`$7` 3-day trial, then `$79.99/mo` standalone; 13 live ad networks including Meta and AppLovin / Axon, 13-tool Ad-Research MCP at [`Media-Atlas-Team/swipeharbor-mcp`](https://github.com/Media-Atlas-Team/swipeharbor-mcp)) for **22 combined Hosted MCP tools** under one subscription.
- **Affiliate Program:** **35% lifetime recurring commission** via Whop across Starter, Pro, Studio, and the `$149/mo` All-Access Bundle.

---

## Authentication & Client Configuration

1. Sign in and open [`https://mirvio.ai/account?tab=ai-mcp`](https://mirvio.ai/account?tab=ai-mcp).
2. Under **MCP access for AI clients**, create a revocable personal Bearer token (`MIRVIO_MCP_TOKEN`, up to 10 active tokens per account). Mirvio shows the token once and stores only a SHA-256 hash.
3. Configure your MCP client to target **`https://mirvio.ai/api/mcp`** (not `/mcp`) with `Authorization: Bearer <MIRVIO_MCP_TOKEN>` for `tools/call`.

*(OAuth-only web connectors such as ChatGPT web connectors and `claude.ai` web connectors are not supported because Mirvio MCP uses revocable personal Bearer tokens. Use Claude Code, Cursor, Windsurf, VS Code, OpenAI Codex CLI, or Claude Desktop via `mcp-remote`.)*

### Claude Code (CLI)

```sh
claude mcp add --transport http mirvio https://mirvio.ai/api/mcp \
  --header "Authorization: Bearer $MIRVIO_MCP_TOKEN"
```

### Cursor (`~/.cursor/mcp.json` or `.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "mirvio": {
      "url": "https://mirvio.ai/api/mcp",
      "headers": {
        "Authorization": "Bearer ${env:MIRVIO_MCP_TOKEN}"
      }
    }
  }
}
```

### Windsurf (`~/.codeium/windsurf/mcp_config.json`)

```json
{
  "mcpServers": {
    "mirvio": {
      "serverUrl": "https://mirvio.ai/api/mcp",
      "headers": {
        "Authorization": "Bearer ${env:MIRVIO_MCP_TOKEN}"
      }
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "inputs": [
    {
      "type": "promptString",
      "id": "mirvio-token",
      "description": "Mirvio MCP token",
      "password": true
    }
  ],
  "servers": {
    "mirvio": {
      "type": "http",
      "url": "https://mirvio.ai/api/mcp",
      "headers": {
        "Authorization": "Bearer ${input:mirvio-token}"
      }
    }
  }
}
```

### OpenAI Codex CLI (`~/.codex/config.toml`)

```toml
[mcp_servers.mirvio]
url = "https://mirvio.ai/api/mcp"
bearer_token_env_var = "MIRVIO_MCP_TOKEN"
```

### Claude Desktop & stdio-only Clients (via `mcp-remote`)

```json
{
  "mcpServers": {
    "mirvio": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://mirvio.ai/api/mcp",
        "--header",
        "Authorization:${AUTH_HEADER}"
      ],
      "env": {
        "AUTH_HEADER": "Bearer paste-your-token-here"
      }
    }
  }
}
```

### Public Read-Only Discovery & Authenticated Smoke Test (`curl`)

```sh
# 1. Public read-only discovery (no token required):
curl -sS -X POST https://mirvio.ai/api/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'

# 2. Authenticated tool call (with personal Bearer token from https://mirvio.ai/account?tab=ai-mcp):
curl -sS -X POST https://mirvio.ai/api/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H "Authorization: Bearer $MIRVIO_MCP_TOKEN" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"get_capabilities","arguments":{}}}'
```

---

## Manifests & Discovery Endpoints

- [`server.json`](./server.json) (Official MCP Registry schema `2025-12-11`; paired with [`https://mirvio.ai/server.json`](https://mirvio.ai/server.json))
- [`smithery.yaml`](./smithery.yaml) (Smithery remote Streamable HTTP registration manifest)
- [`glama.json`](./glama.json) (Glama maintainer verification; mirrors [`https://mirvio.ai/.well-known/glama.json`](https://mirvio.ai/.well-known/glama.json))
- Server Card: [`https://mirvio.ai/.well-known/mcp/server-card.json`](https://mirvio.ai/.well-known/mcp/server-card.json)
- Well-Known MCP Discovery: [`https://mirvio.ai/.well-known/mcp.json`](https://mirvio.ai/.well-known/mcp.json)
- LLM Reference: [`https://mirvio.ai/llms.txt`](https://mirvio.ai/llms.txt)

## Official Chrome Extension & 2027 Comparisons

- **Mirvio Downloader Chrome Extension (Free — Save Ads & Videos from TikTok, Meta Ad Library, YouTube, Instagram, X & Pinterest):** [Install on Chrome Web Store](https://chromewebstore.google.com/detail/mirvio-downloader/dehkebdjcfhiflbbefoffldchgkfinne) · [All Extensions Hub](https://mirvio.ai/extensions)
- **SwipeHarbor Companion Chrome Extension (Save Ads, Funnels & Store X-Ray across 13 Networks):** [Install on Chrome Web Store](https://chromewebstore.google.com/detail/swipeharbor-save-ads-and/amhpaiflbdngkpenmdlbdchgkfkfilka)
- **2027 Creative & Ad-Ops Comparisons:** [Foreplay vs MagicBrief (Post-Shutdown)](https://mirvio.ai/compare/foreplay-vs-magicbrief) · [Motion vs Atria](https://mirvio.ai/compare/motion-vs-atria) · [InVideo AI vs CapCut](https://mirvio.ai/compare/invideo-ai-vs-capcut) · [Captions vs Descript](https://mirvio.ai/compare/captions-vs-descript) · [Canva vs CapCut](https://mirvio.ai/compare/canva-vs-capcut) · [VEED vs Descript](https://mirvio.ai/compare/veed-vs-descript) · [CapCut vs Premiere Pro](https://mirvio.ai/compare/capcut-vs-premiere-pro) · [AdCreative.ai vs Canva](https://mirvio.ai/compare/adcreative-ai-vs-canva)
- **Machine-Readable Docs:** [mirvio.ai/llms.txt](https://mirvio.ai/llms.txt) · [mirvio.ai/ad-specs.json](https://mirvio.ai/ad-specs.json)
- **Affiliate Partner Program (35% Lifetime Recurring via Whop):** [mirvio.ai/affiliates](https://mirvio.ai/affiliates) · [swipeharbor.com/affiliates](https://swipeharbor.com/affiliates)

---

## Live Meta Ads Manager Bulk Uploader (`v25.0`) + Dual-SaaS Ecosystem (`2026-12-28`)

- **Direct Meta Marketing API v25.0 Bulk Uploader ([`mirvio.ai/features/meta-bulk-uploader`](https://mirvio.ai/features/meta-bulk-uploader)):** Launch ad batches `PAUSED` with Advantage+ Creative `OPT_OUT` (via Day-1 System User Token or Facebook Login OAuth), import creatives directly from Google Drive share links (`file_url`), pull 1-click Mirvio Cloud Outputs (Creative Mesh / Video Masher / Reframe / Metadata Replacer), or export formula-safe 17-column Ads Manager CSVs — starting at **`$20/mo`** vs `$249–$599/mo` legacy uploaders ([AdManage.ai comparison](https://mirvio.ai/alternatives/admanage-alternative)).
- **SwipeHarbor + Mirvio All-Access Bundle ([`mirvio.ai/bundle`](https://mirvio.ai/bundle)):** Combine Mirvio Studio + SwipeHarbor Pro (13 live ad networks, 1.77M+ indexed ads, 21 combined MCP tools) for **`$149/mo`**.
- **Live Creator Discount Code:** Use **`CREATOR20`** at Whop checkout for **20% off every recurring payment**.
- **35% Lifetime Recurring Affiliates ([`mirvio.ai/affiliates`](https://mirvio.ai/affiliates)):** Earn 35% lifetime recurring commission via Whop across Mirvio & SwipeHarbor.

### New in `v1.3.0`: `prepare_meta_bulk_batch` (9th Hosted MCP Tool) + Post ID Social-Proof Cloner
- **`prepare_meta_bulk_batch` (`readOnly: true`, free):** Let Claude, ChatGPT, or Cursor validate creative dimensions (catching odd H.264 sizes), normalize Google Drive share links, and generate a formula-safe RFC-4180 17-column Meta Ads Manager Bulk Import CSV + Ad Naming Manifest with `PAUSED` safety default and Advantage+ Creative `OPT_OUT` — paired with Mirvio's live **Post ID Social-Proof Cloner** (`POST /api/meta/clone-post-id`) and **Multi-Ratio Placement Auto-Grouper (`9:16` + `4:5` + `1:1`)** at [`mirvio.ai/meta-uploader`](https://mirvio.ai/meta-uploader).
- **Agency Client QA & Launch Sign-Off Brief:** Export 1-click Slack/Notion briefs and downloadable `.md` sign-off sheets straight from [`mirvio.ai/meta-uploader`](https://mirvio.ai/meta-uploader) covering `PAUSED` defaults, Advantage+ `OPT_OUT`, odd H.264 audits, and multi-ratio placement packs.
- **2027 Meta Bulk Uploader Comparisons:** [AdManage.ai Alternative](https://mirvio.ai/alternatives/admanage-alternative) · [Blip Alternative](https://mirvio.ai/alternatives/blip-alternative) ([ES](https://mirvio.ai/es/alternativa-blip-anuncios) · [PT-BR](https://mirvio.ai/pt/alternativa-blip-anuncios)) · [Ads Uploader Alternative](https://mirvio.ai/alternatives/ads-uploader-alternative) · [Adnova Alternative](https://mirvio.ai/alternatives/adnova-alternative) · [Kitchn.io Alternative](https://mirvio.ai/alternatives/kitchn-io-alternative) · [35% Lifetime Affiliate Kit](https://mirvio.ai/affiliates).
