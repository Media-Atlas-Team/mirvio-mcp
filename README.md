# Mirvio Cloud Video & Audio Tools — Hosted MCP Server (`v1.2.0`)

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-ai.mirvio%2Fcloud--video--tools%20v1.2.0-2563eb)](https://registry.modelcontextprotocol.io/v0.1/servers/ai.mirvio%2Fcloud-video-tools/versions)
[![Mirvio MCP connector](https://glama.ai/mcp/connectors/ai.mirvio/cloud-video-tools/badges/score.svg)](https://glama.ai/mcp/connectors/ai.mirvio/cloud-video-tools)
[![Mirvio Downloader v1.7.0](https://img.shields.io/badge/Chrome%20Extension-Mirvio%20Downloader%20v1.7.0-16a34a)](https://chromewebstore.google.com/detail/mirvio-downloader-%E2%80%94-save/dehkebdjcfhiflbbefoffldchgkfinne)

Official documentation, `server.json` manifest, `smithery.yaml` remote config, and client setup guide for **Mirvio Cloud Video & Audio Tools** (`ai.mirvio/cloud-video-tools`, **`v1.2.0`**), published by **Media Atlas**.

> **Important Endpoint & Auth Notice (Avoid `405` / `401` Setup Errors):**
> - **MCP JSON-RPC Endpoint (`POST`):** **`https://mirvio.ai/api/mcp`** (stateless Streamable HTTP, protocol `2025-11-25`)
> - **Human Documentation Page (`GET` only):** [`https://mirvio.ai/mcp`](https://mirvio.ai/mcp) — sending `POST` to `/mcp` returns **`HTTP 405 Method Not Allowed`**. Always configure MCP clients with **`https://mirvio.ai/api/mcp`**.
> - **Required Header:** `Authorization: Bearer <MIRVIO_MCP_TOKEN>` (create a free personal token at [`https://mirvio.ai/account`](https://mirvio.ai/account)). Calling `POST https://mirvio.ai/api/mcp` without a valid Bearer token returns **`HTTP 401`** (`{"jsonrpc":"2.0","error":{"code":-32001,"message":"Missing, invalid, or revoked Mirvio MCP token. Create one at https://mirvio.ai/account."},"id":null}`).
> - **Unauthenticated Discovery:** Inspect server metadata and schemas without a token via [`https://mirvio.ai/server.json`](https://mirvio.ai/server.json), [`https://mirvio.ai/.well-known/mcp/server-card.json`](https://mirvio.ai/.well-known/mcp/server-card.json), and [`https://mirvio.ai/.well-known/mcp.json`](https://mirvio.ai/.well-known/mcp.json).

> This repository contains public documentation and client configuration only. Mirvio's application and cloud worker runtime are closed-source.

- **MCP Endpoint (`POST`):** `https://mirvio.ai/api/mcp`
- **MCP Docs (`GET`):** [https://mirvio.ai/mcp](https://mirvio.ai/mcp) · **Token Management:** [https://mirvio.ai/account](https://mirvio.ai/account)
- **Official MCP Registry ID:** [`ai.mirvio/cloud-video-tools` (`v1.2.0`)](https://registry.modelcontextprotocol.io/v0.1/servers/ai.mirvio%2Fcloud-video-tools/versions)
- **Glama Connector:** [https://glama.ai/mcp/connectors/ai.mirvio/cloud-video-tools](https://glama.ai/mcp/connectors/ai.mirvio/cloud-video-tools)
- **Smithery Manifest:** [`smithery.yaml`](./smithery.yaml)
- **Mirvio Downloader Chrome Extension (`v1.7.0`):** [Chrome Web Store (Direct Install)](https://chromewebstore.google.com/detail/mirvio-downloader-%E2%80%94-save/dehkebdjcfhiflbbefoffldchgkfinne)
- **12-Network Paid Video & Native Ad Specs:** [https://mirvio.ai/specs](https://mirvio.ai/specs) · Live JSON API [`https://mirvio.ai/ad-specs.json`](https://mirvio.ai/ad-specs.json) (`schema 2026-12-14.v2`)
- **Free Zero-Upload Browser Tools (`59+` / `62` live):** [https://mirvio.ai/tools](https://mirvio.ai/tools)
- **LLM Reference & Pricing:** [`https://mirvio.ai/llms.txt`](https://mirvio.ai/llms.txt) · [Pricing (`/pricing`)](https://mirvio.ai/pricing) · [All-Access Bundle (`/bundle`)](https://mirvio.ai/bundle) · [Switch Playbooks (`/switch`)](https://mirvio.ai/switch)
- **Support:** `support@mirvio.ai` · `contact@mediaatl.as`

---

## Hosted MCP Tools (`8` Tools / `9` Cloud Video, Metadata & Hash Operations)

Matches the live [`https://mirvio.ai/server.json`](https://mirvio.ai/server.json) (`v1.2.0`) and [`https://mirvio.ai/.well-known/mcp/server-card.json`](https://mirvio.ai/.well-known/mcp/server-card.json) manifests for `https://mirvio.ai/api/mcp`:

| Tool | Access | Cost | Purpose |
|---|---|---|---|
| `get_capabilities` | Read-only | Free | Lists all 9 cloud operations, output costs, and example options for RGB Glitch Scan and Side Voice + Center Layer. |
| `get_account` | Read-only | Free | Shows your Mirvio plan, remaining cloud video jobs, and per-tool output cost schedule. |
| `create_upload` | Write | Free | Issues a 1-hour signed upload URL for one file (up to 2 GB paid / 250 MB free trial) and returns a `curl` upload command. |
| `confirm_upload` | Write | Free | Confirms a completed upload receipt so it can enter cloud job queues. |
| `submit_jobs` | Write | 1 output / variant | Queues 1–10 operations (up to 40 cloud outputs) across `reframe`, `compress`, `metadata`, `creative_mesh`, `audio_mesh`, `thumbnails`, `audio_split`, `video_join`, and `audio_join`. Requires `acknowledgeVideoJobs` matching exact output count. |
| `get_job_status` | Read-only | Free | Checks batch job status (`queued`, `running`, `done`, `failed`, `canceled`, `expired`). Failed and canceled jobs automatically refund quota. |
| `get_download_url` | Read-only | Free | Returns a signed 5-minute download URL for a completed job (results expire 24 hours after completion). |
| `prepare_swipeharbor_remake_plan` | Read-only | Free | Converts a SwipeHarbor creative hook, CTA, vertical, and network into a Mirvio creative production checklist backed by 12-network `/ad-specs.json` safe zones, 3 hook-variation rewrites, Script Diff prompts, and direct Mirvio tool deep links. |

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

## Mirvio Downloader `v1.7.0`, `59+` Free Zero-Upload Browser Tools & `/ad-specs.json`

- **Mirvio Downloader `v1.7.0` ([Chrome Web Store](https://chromewebstore.google.com/detail/mirvio-downloader-%E2%80%94-save/dehkebdjcfhiflbbefoffldchgkfinne)):** Free direct MP4, WebM, and MOV saves with zero watermarks and no account required, plus 100% browser-local Safe-Zone Overlay toggles (TikTok 9:16, IG Reels 9:16, YT Shorts 9:16, Meta Feed 4:5), local Video Spec Check (resolution, aspect ratio, H.264 odd-dimension trap, 5-network readiness), and 21 ad-tag/tracker/funnel labels.
- **59 Free Zero-Upload Browser Tools (`62` live at [`mirvio.ai/tools`](https://mirvio.ai/tools)):** 100% client-side, zero-login browser utilities powered by WebAssembly / `ffmpeg.wasm`, including:
  - [Free Video Ad Audit](https://mirvio.ai/tools/video-ad-audit) — 5 placement checks, local ITU-R BS.1770 `-14 LUFS` loudness, bitrate envelope, and 0–5s Hook Frame Sheet PNG
  - [Video Masher](https://mirvio.ai/tools/video-masher) — batch-stitch up to 36 Hook × Body (× CTA) permutations locally with SHA-256 proof and ZIP export
  - [Script Diff](https://mirvio.ai/tools/script-diff) — Control (A) vs. Variant (B) VSL/UGC script comparator with isolated 0–5s Hook Window audit and WPM spoken-duration delta
  - [Meta Ad Preview & Safe Zone](https://mirvio.ai/tools/meta-ad-preview-and-safe-zone) & [Social-to-Native Ad Adapter](https://mirvio.ai/tools/social-to-native-ad-adapter)
- **12-Network Canonical Ad Specs ([`/specs`](https://mirvio.ai/specs) & [`/ad-specs.json`](https://mirvio.ai/ad-specs.json)):** CORS-enabled JSON feed (`schema 2026-12-14.v2`) with pixel safe-zone insets, aspect ratios, codec/loudness targets (`-14 LUFS`), and copy limits for TikTok 9:16, Instagram Reels 9:16, YouTube Shorts 9:16, Meta Feed 4:5 & 1:1, YouTube/Rumble VSL 16:9, NewsBreak Native Video, MSN Native, Yahoo Native, Taboola, Outbrain, RevContent, and MGID.

---

## Pricing & `$149/mo` All-Access Bundle (Whop Billing)

- **Free Account (`$0`, no card):** **5 free cloud outputs** once (up to 250 MB source files) + full 8-tool Hosted MCP access + all free zero-upload browser tools.
- **Standalone Mirvio Plans ([`/pricing`](https://mirvio.ai/pricing)):**
  - **Starter:** `$20/month` (`500` cloud outputs/month, up to 2 GB source files)
  - **Pro:** `$49/month` (`1,500` cloud outputs/month)
  - **Studio:** `$99/month` (`5,000` cloud outputs/month)
  - *(Yearly billing gives 2 months free — 10 monthly payments.)*
- **All-Access Bundle — `$149/month` (`$1,490/year`, save `$29.99/month` via Whop at [`mirvio.ai/bundle`](https://mirvio.ai/bundle)):** Pairs **Mirvio Studio** (`$99/mo`, `5,000` cloud outputs/month, 8-tool Cloud MCP) with **[SwipeHarbor Pro](https://swipeharbor.com/plans)** (`$79.99/mo`, 13-tool Ad-Research MCP at [`Media-Atlas-Team/swipeharbor-mcp`](https://github.com/Media-Atlas-Team/swipeharbor-mcp)) for **21 combined Hosted MCP tools** under one subscription.
- **Affiliate Program:** 35% recurring lifetime commission via Whop across Starter, Pro, Studio, and the `$149/mo` All-Access Bundle.

---

## Authentication & Client Configuration

1. Sign in and open [`https://mirvio.ai/account`](https://mirvio.ai/account).
2. Under **MCP access for AI clients**, create a personal Bearer token (`MIRVIO_MCP_TOKEN`, up to 10 active revocable tokens per account). Mirvio shows the token once and stores only a SHA-256 hash.
3. Configure your MCP client to target **`https://mirvio.ai/api/mcp`** (not `/mcp`) with `Authorization: Bearer <MIRVIO_MCP_TOKEN>`.

*(OAuth-only web connectors such as ChatGPT web connectors and `claude.ai` web connectors are not supported because Mirvio MCP uses personal Bearer tokens. Use Claude Code, Cursor, Windsurf, VS Code, OpenAI Codex CLI, or Claude Desktop via `mcp-remote`.)*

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

### Endpoint Verification (`curl`)

```sh
# With your personal token from https://mirvio.ai/account:
curl -sS -X POST https://mirvio.ai/api/mcp \
  -H 'Content-Type: application/json' \
  -H "Authorization: Bearer $MIRVIO_MCP_TOKEN" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

---

## Manifests & Discovery Endpoints

- [`server.json`](./server.json) (mirrors [`https://mirvio.ai/server.json`](https://mirvio.ai/server.json))
- [`smithery.yaml`](./smithery.yaml) (Smithery remote Streamable HTTP registration manifest)
- [`glama.json`](./glama.json) (Glama maintainer verification; mirrors [`https://mirvio.ai/.well-known/glama.json`](https://mirvio.ai/.well-known/glama.json))
- Server Card: [`https://mirvio.ai/.well-known/mcp/server-card.json`](https://mirvio.ai/.well-known/mcp/server-card.json)
- Well-Known MCP Discovery: [`https://mirvio.ai/.well-known/mcp.json`](https://mirvio.ai/.well-known/mcp.json)
- LLM Reference: [`https://mirvio.ai/llms.txt`](https://mirvio.ai/llms.txt)
