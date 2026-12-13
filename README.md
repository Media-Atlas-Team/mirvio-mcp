# Mirvio Cloud Video & Audio Tools — Hosted MCP Server (`v1.1.1`)

Official documentation, `server.json` manifest, and client setup guide for **Mirvio Cloud Video & Audio Tools** (`ai.mirvio/cloud-video-tools`), published by **Media Atlas**.

> This repository contains public documentation and client configuration only. Mirvio's application and cloud worker runtime are closed-source.

- **MCP Docs:** https://mirvio.ai/mcp
- **50+ Free Browser Ad Utilities:** https://mirvio.ai/tools
- **Official MCP Registry ID:** `ai.mirvio/cloud-video-tools` (`v1.1.1`)
- **Transport:** Hosted stateless Streamable HTTP (`https://mirvio.ai/api/mcp`)
- **Support:** `contact@mediaatl.as`

---

## Capabilities

- **7 Hosted MCP Tools** across **9 cloud video/audio processing operations**:
  - Smart Reframe (9:16, 1:1, 16:9, 4:5)
  - Video Compress & Bitrate Normalization
  - Metadata Replacement
  - Creative Mesh (Hook × Body × CTA batching)
  - Audio Mesh
  - Thumbnail Extraction
  - Audio Split
  - Video / Audio Join
- **5 free cloud outputs included on signup (no card required)**; paid cloud plans billed exclusively via **Whop**.
- Browser-side utilities (`ffmpeg.wasm`, Script Diff, Carousel Splitter, Aspect-Ratio Padder, M3U8 Inspector) also run free with zero login at [https://mirvio.ai/tools](https://mirvio.ai/tools).

---

## Authentication

Create a personal bearer token in Mirvio Account Settings (`MIRVIO_MCP_TOKEN`, up to 10 active tokens per account). Pass it via the `Authorization` header (`OAuth`-only clients are not supported):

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

### Manifest

See [`server.json`](./server.json) (mirrors [`https://mirvio.ai/server.json`](https://mirvio.ai/server.json)).
