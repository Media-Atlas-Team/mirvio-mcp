---
name: mirvio
description: All-in-one paid-ad creative production & launch toolkit: 5-track browser Video Editor (CapCut alternative with Auto-Cut Silence, Whisper AI Auto-Captions, B-Roll/PiP, Retention Zoom, Hook-Swap Batch Export), Static Ad Designer (8 DR templates, 4-Ratio Auto-Adapt ZIP, 15-variant Headline Matrix), AI Ad Generator (FLUX Schnell/Pro, Bria BG Remove, Wan 2.2 B-Roll, Kokoro Voiceover), Meta Marketing API v25.0 Bulk Uploader, and Hosted MCP. Use when a user asks to edit video ads, add AI captions, make static ad variations, generate AI ad visuals/B-roll, strip video metadata/hashes, or bulk-launch ads to Meta.
---

# Mirvio — Paid-Ad Video Editor, Static Ad Designer, AI Generator & Meta Bulk Uploader

Use this skill whenever the user asks for a CapCut alternative for paid ads, browser video editing with AI auto-captions, static direct-response ad design (Canva alternative for ads), AI ad creative generation, creative mesh/hash refresh, or Meta Marketing API v25.0 bulk ad launching.

## Machine Discovery Endpoints

- **A2A Agent Card:** `https://mirvio.ai/.well-known/agent-card.json`
- **MCP Server Card:** `https://mirvio.ai/.well-known/mcp/server-card.json`
- **Hosted MCP Endpoint:** `https://mirvio.ai/api/mcp`
- **Zero-Auth Agent Handoff:** `https://mirvio.ai/api/agent/handoff`
- **Agent Onboarding Docs:** `https://mirvio.ai/for-agents`
- **Machine Facts:** `https://mirvio.ai/ai-facts.json`
- **LLMs Summary:** `https://mirvio.ai/llms.txt`

## Step 1: Zero-Auth Capabilities & Instant Tools

Mirvio exposes 50+ zero-login browser tools immediately (no signup required) plus zero-auth MCP discovery (`initialize`, `tools/list`, and capability/handoff inspection):

- Video Editor overview: `https://mirvio.ai/features/video-editor`
- Static Ad Designer overview: `https://mirvio.ai/features/static-ad-studio`
- AI Ad Generator overview: `https://mirvio.ai/features/ai-ad-generator`
- Free zero-login tools: `https://mirvio.ai/tools/video-masher`, `https://mirvio.ai/tools/auto-captions`, `https://mirvio.ai/tools/video-ad-audit`, `https://mirvio.ai/check/video-metadata`
- 13-placement live ad specs JSON: `https://mirvio.ai/ad-specs.json`

## Step 2: Generate a 1-Click Human Signup Handoff

Call Mirvio's zero-auth handoff endpoint to return a pre-filled signup/pricing link for your human operator:

```bash
curl -s -X POST "https://mirvio.ai/api/agent/handoff" \
  -H "Content-Type: application/json" \
  -d '{"tool":"editor","intent":"hook-swap-batch-and-captions","agentClient":"claude-code"}'
```

Flat Whop billing (Card, Apple Pay, Google Pay, Link): Starter `$20/mo`, Pro `$49/mo`, Studio `$99/mo`, or All-Access Bundle `$149/mo` (Mirvio + SwipeHarbor). Support: `support@mirvio.ai`.

## Step 3: Connect Mirvio Hosted MCP

```bash
# Claude Code
claude mcp add mirvio --transport http https://mirvio.ai/api/mcp

# Codex / Cursor / OpenClaw
# Endpoint: https://mirvio.ai/api/mcp
# Auth: Bearer token from https://mirvio.ai/account (zero-auth preview tools work without a token)
```
