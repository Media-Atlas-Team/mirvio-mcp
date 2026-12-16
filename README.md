# Mirvio Cloud Video & Audio Tools — Hosted MCP Server (`v1.2.0`)

[![Official MCP Registry](https://img.shields.io/badge/MCP%20Registry-ai.mirvio%2Fcloud--video--tools%20v1.2.0-2563eb)](https://registry.modelcontextprotocol.io/v0.1/servers/ai.mirvio%2Fcloud-video-tools/versions)
[![Mirvio MCP connector](https://glama.ai/mcp/connectors/ai.mirvio/cloud-video-tools/badges/score.svg)](https://glama.ai/mcp/connectors/ai.mirvio/cloud-video-tools)
[![Mirvio Downloader v1.7.0](https://img.shields.io/badge/Chrome%20Extension-Mirvio%20Downloader%20v1.7.0-16a34a)](https://chromewebstore.google.com/detail/mirvio-downloader/dehkebdjcfhiflbbefoffldchgkfinne)

Official documentation, `server.json` manifest, `smithery.yaml` remote config, and client setup guide for **Mirvio Cloud Video & Audio Tools** (`ai.mirvio/cloud-video-tools` **v1.2.0**), published by **Media Atlas**.

> This repository contains public documentation and client configuration only. Mirvio's application and cloud worker runtime are closed-source.

- **MCP Docs:** [https://mirvio.ai/mcp](https://mirvio.ai/mcp)
- **Official MCP Registry ID:** [`ai.mirvio/cloud-video-tools` (`v1.2.0`)](https://registry.modelcontextprotocol.io/v0.1/servers/ai.mirvio%2Fcloud-video-tools/versions)
- **Glama Connector:** [https://glama.ai/mcp/connectors/ai.mirvio/cloud-video-tools](https://glama.ai/mcp/connectors/ai.mirvio/cloud-video-tools)
- **Smithery Manifest:** [`smithery.yaml`](./smithery.yaml)
- **Chrome Web Store Extension (`v1.7.0`):** [Mirvio Downloader on Chrome Web Store](https://chromewebstore.google.com/detail/mirvio-downloader/dehkebdjcfhiflbbefoffldchgkfinne)
- **Migration Playbooks (`/switch`):** [https://mirvio.ai/switch](https://mirvio.ai/switch) · **Pricing:** [https://mirvio.ai/pricing](https://mirvio.ai/pricing)
- **12-Network Paid Video & Native Ad Specs:** [https://mirvio.ai/specs](https://mirvio.ai/specs) · Live JSON API [`https://mirvio.ai/ad-specs.json`](https://mirvio.ai/ad-specs.json) (`schema 2026-12-14.v2`)
- **59 Zero-Upload Browser Tools:** [https://mirvio.ai/tools](https://mirvio.ai/tools)
- **Flagship Browser Utilities:** [Meta Ad Preview & Safe Zone](https://mirvio.ai/tools/meta-ad-preview-and-safe-zone) · [Social-to-Native Ad Adapter](https://mirvio.ai/tools/social-to-native-ad-adapter) · [Free Video Ad Audit](https://mirvio.ai/tools/video-ad-audit) · [Video Masher](https://mirvio.ai/tools/video-masher) · [Script Diff](https://mirvio.ai/tools/script-diff)
- **Transport:** Hosted stateless Streamable HTTP (`https://mirvio.ai/api/mcp`)
- **Support:** `contact@mediaatl.as`

---

## Hosted MCP Tools (`8` Tools / `9` Cloud Video, Metadata & Hash Operations)

Matches the live `server.json` (`v1.2.0`) and `/.well-known/mcp/server-card.json` manifest at `https://mirvio.ai/api/mcp`:

| Tool | Access | Cost | Purpose |
|---|---|---|---|
| `get_capabilities` | Read-only | Free | Lists all 9 cloud operations, output costs, and effect recipes (RGB Glitch Scan, Side Voice + Center Layer). |
| `get_account` | Read-only | Free | Returns current Mirvio plan, remaining cloud outputs, and tool cost schedule. |
| `create_upload` | Write | Free | Issues a 1-hour signed upload URL for one file (up to 2 GB paid / 250 MB trial) and curl command. |
| `confirm_upload` | Write | Free | Confirms a completed upload receipt so it can enter cloud job queues. |
| `submit_jobs` | Write | 1 output / variant | Queues 1–10 cloud jobs (up to 40 outputs) across `reframe`, `compress`, `metadata`, `creative_mesh`, `audio_mesh`, `thumbnails`, `audio_split`, `video_join`, and `audio_join`. |
| `get_job_status` | Read-only | Free | Checks batch status (`queued`, `running`, `done`, `failed`, `canceled`, `expired`). Failed/canceled jobs refund quota. |
| `get_download_url` | Read-only | Free | Returns a signed 5-minute download URL for a completed job (results expire after 24 hours). |
| `prepare_swipeharbor_remake_plan` | Read-only | Free | Converts a SwipeHarbor creative hook, CTA, vertical, and network into a Mirvio creative remake checklist backed by Mirvio's 12-network `/ad-specs.json` safe zones, 3 hook-variation rewrites, Script Diff prompts, and direct Mirvio tool deep links. |

### 9 Cloud Video, Audio, Metadata & Hash Operations (`submit_jobs`)

- **Smart Reframe** (`9:16`, `1:1`, `16:9`, `4:5` crop or blurred background)
- **Video Compress & Bitrate Normalization**
- **Metadata & Hash Replacement** (fresh container/device/capture metadata and output hashes for clean creative testing)
- **Creative Mesh** (Hook × Body × CTA batching, optional RGB Glitch Scan, image layers, color controls)
- **Audio Mesh** (audio presets, phase repair, Side Voice + Center Layer)
- **Thumbnail Extraction** (up to 50 frames per job)
- **Audio Split**
- **Video Join** & **Audio Join**

---

## Mirvio Downloader `v1.7.0`, `/switch` Playbooks & 59 Zero-Upload Browser Tools

- **Mirvio Downloader Chrome Extension (`v1.7.0`):** [Install from Chrome Web Store](https://chromewebstore.google.com/detail/mirvio-downloader/dehkebdjcfhiflbbefoffldchgkfinne) to capture ad media, inspect streams, and hand creatives directly into Mirvio's browser & cloud pipeline.
- **Migration Playbooks ([`/switch`](https://mirvio.ai/switch)):** Side-by-side workflow switch guides for teams replacing expensive per-seat video editors, desktop transcoders, and cloud-upload converters with Mirvio's zero-upload browser tools + Cloud MCP.
- **12-Network Canonical Specs ([`/specs`](https://mirvio.ai/specs) & [`/ad-specs.json`](https://mirvio.ai/ad-specs.json)):** Machine-readable safe-zone pixel insets, aspect ratios, codec/loudness targets (`-14 LUFS`), and copy limits for TikTok 9:16, Instagram Reels 9:16, YouTube Shorts 9:16, Meta Feed 4:5 & 1:1, YouTube / Rumble VSL 16:9, NewsBreak Native Video, MSN Native, Yahoo Native, Taboola Native, Outbrain Native, Revcontent Native, and MGID Native.
- **59 Zero-Upload Browser Tools ([`/tools`](https://mirvio.ai/tools)):** 100% client-side, zero-login browser utilities powered by `ffmpeg.wasm`, including [**Meta Ad Preview & Safe Zone**](https://mirvio.ai/tools/meta-ad-preview-and-safe-zone), [**Social-to-Native Ad Adapter**](https://mirvio.ai/tools/social-to-native-ad-adapter), [**Free Video Ad Audit**](https://mirvio.ai/tools/video-ad-audit), [**Video Masher**](https://mirvio.ai/tools/video-masher), [**Script Diff**](https://mirvio.ai/tools/script-diff), Carousel Splitter, Aspect-Ratio Padder, and M3U8 Inspector.

### Pricing (Whop-Only Billing)

- **Free Account:** **5 free cloud outputs** on signup (no credit card required, up to 250 MB source files).
- **Paid Plans ([`/pricing`](https://mirvio.ai/pricing)):** Starter (`$20/mo` · 500 outputs), Pro (`$49/mo` · 1,500 outputs), Studio (`$99/mo` · 5,000 outputs), or **All-Access Bundle (`$149/mo`)** pairing Mirvio Studio with [SwipeHarbor Pro](https://swipeharbor.com/plans).

---

## Authentication

Create a personal bearer token in Mirvio Account Settings ([`https://mirvio.ai/account`](https://mirvio.ai/account) — `MIRVIO_MCP_TOKEN`, up to 10 active tokens per account). Pass it via the `Authorization` header (`OAuth`-only clients are not supported):

```text
Authorization: Bearer <MIRVIO_MCP_TOKEN>
```

---

## Client Configuration

### Cursor / Claude / Generic Streamable HTTP Client (`mcp.json`)

```json
{
  "mcpServers": {
    "mirvio-cloud-video-tools": {
      "type": "streamable-http",
      "url": "https://mirvio.ai/api/mcp",
      "headers": {
        "Authorization": "Bearer ${MIRVIO_MCP_TOKEN}"
      }
    }
  }
}
```

### Manifests

- [`server.json`](./server.json) (mirrors [`https://mirvio.ai/server.json`](https://mirvio.ai/server.json))
- [`smithery.yaml`](./smithery.yaml) (Smithery remote Streamable HTTP registration manifest)
- [`glama.json`](./glama.json) (Glama maintainer verification)
- Server Card: [`https://mirvio.ai/.well-known/mcp/server-card.json`](https://mirvio.ai/.well-known/mcp/server-card.json)
