# Léon

![Status](https://img.shields.io/badge/status-production-green) ![AI](https://img.shields.io/badge/AI-Claude%20Sonnet%20%2F%20Haiku-blue) ![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20Windows-lightgrey)

**Léon** is HexaRelay's personal AI assistant — an always-on agent that orchestrates operations, monitors infrastructure, and handles knowledge work across the entire HexaRelay ecosystem.

## Overview

Léon is not a chatbot. It is a production-grade AI agent running 24/7 on a dedicated VPS (OVH, France), tightly integrated with HexaRelay's internal tools. It acts as the primary interface between Julien (founder) and the full stack of services: security pipeline, RMM platform, client communications, and development workflows.

Built on top of **Anthropic Claude** (Sonnet for reasoning, Haiku for fast classification tasks), Léon combines persistent memory, structured task orchestration, and deep tool access to function as an autonomous operations co-pilot.

## Key Features

- **Persistent cross-session memory** — retains context across conversations via a structured memory system (project state, feedback, user preferences, references)
- **ThreatWatch pipeline** — automated CVE detection and remediation: NVD ingestion → Haiku triage → Sonnet fix generation → human approval via Telegram → Finch deployment
- **Encrypted nightly backups** — GPG-encrypted database dumps, stored on a Synology NAS via SFTP
- **MCP server orchestration** — 12 global MCP servers (Firecrawl, Playwright, GitHub, Postgres, Cloudflare, Stripe, ElevenLabs, and more)
- **Telegram interface** — approval workflows, alerts, and conversational tasks via a dedicated bot
- **Windows remote control** — computer-use capability via PowerShell for remote Windows machines (fleet management, diagnostics)
- **Multi-provider AI routing** — Claude API (primary), with local LLM fallback via [Meridian](https://github.com/51TH-FireFox13/meridian)

## Architecture (High Level)

```
Telegram ──┐
Claude CC ──┤──► Léon API (Fastify, Node.js) ──► PostgreSQL (codeleuca)
Web UI  ──┘         │
                    ├──► Finch API (CMDB/RMM)
                    ├──► MCP servers (12 tools)
                    ├──► Cloudflare (DNS, Pages, Workers)
                    └──► VPS fleet (SSH, scripts)
```

Léon runs as a systemd service on a dedicated OVH VPS (Ubuntu 24.04, France). All data stays within the EU.

## Automated Pipelines

| Pipeline | Schedule | Description |
|---|---|---|
| ThreatWatch | 03:30 UTC | CVE sync, verification, fix generation, deployment |
| LeonMemorySync | 23:00 UTC | Session extraction and memory consolidation |
| Encrypted backup | 03:30 UTC | pg_dump + GPG → NAS via SFTP |

## Status

Léon is **in production** and handles real operations daily. It is not open-source; this repository documents its architecture and capabilities for reference.

---
Built by [HexaRelay](https://hexarelay.fr) — Intelligent systems engineering, France.
