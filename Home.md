<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.0.0/dist/crests/genome-basin-512.png" alt="Genome Basin crest: a dawn unicorn" width="96">

# Genome Basin Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#E6FCFC","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  BB["biosciencebasin.co<br/>HTTP/2 301 redirect"] --> GB["genomebasin.co<br/>HTTP/2 200"]
  SRC["data/ + docs/ +<br/>claims_register.md"] --> ASTRO["Astro 7 static site<br/>+ Worker /mcp"]
  CS["coloradostartups.org<br/>daily sync-cs-data issue check"] -.-> SRC
  ASTRO --> GB
  GB --> NET["#6 of 6 Colorado Startups Places"]
```

[![Map of Genome Basin](https://coloradostartups.org/maps/genome-basin.svg)](https://coloradostartups.org/regions/genome-basin/)

## 📊 KPIs & Live Rank (`#6 of 6`)

| Metric | Value | Source |
|---|---|---|
| Live Domain | [`https://genomebasin.co`](https://genomebasin.co) (`HTTP/2 200`, `0` `noindex`) | Cloudflare Worker |
| Legacy Redirect | `biosciencebasin.co` (apex & `www`) -> HTTP/2 `301` preserving path/query | Live verified |
| Footprint & Loop | `76 sq mi` (`0.80x` SV, `14.8 mi` span, `8` roads: `I-70 · Chambers Rd · Iliff Ave · I-25 · Belleview Ave · Santa Fe Dr · Alameda Ave · University Blvd and York St`) | `website#224` / `genome-basin#11` |
| Core & Nearby Cities | Core: `Aurora`, `Glendale`, `Cherry Hills Village` · Nearby: `Sheridan`, `Commerce City` | `data/cs-regions.json` |
| 4-Way Tally | `0` Startups (honest nominate CTA) · `0` Investors · `0` Events · `3` Resources (`3` score) | Live `/data/cs-regions.json` |
| MCP & Discovery | [`genomebasin.co/mcp`](https://genomebasin.co/mcp) (10 tools), `api-catalog`, `server-card.json`, `ai-catalog.json`, `llms.txt` | `site/worker/mcp.ts` |

## 🧭 Verified Anchors

| Group | Anchors |
|---|---|
| Campuses | Fitzsimons Innovation Community; CU Anschutz Medical Campus, Bioscience 5; CU Denver; CU Innovations; CSU Spur |
| Care & research | UCHealth; Children's Hospital Colorado; National Jewish Health; Denver Health; Gates Biomanufacturing Facility; Catalyst Health-Tech |

## 🔒 DNS & Security Posture

| Control | State |
|---|---|
| Cost | `$0` Free Cloudflare zone (`www` 301 -> apex, HTTPS, TLS 1.2+, RUM off) |
| Mail lockdown | Null MX `0 .`, SPF `-all`, strict DMARC `sp=reject; adkim=s; aspf=s;`, Null DKIM `*._domainkey` |
| Registrar / DNSSEC | `email_verified: true`; DNSSEC pending auto-DS window ([`#2`](https://github.com/Colorado-Startups/genome-basin/issues/2)) |

## 🎯 Project Board (`#24`)

| Priority | Status | Item | Scope |
|---|---|---|---|
| `P2` | `Next` | [`#2`](https://github.com/Colorado-Startups/genome-basin/issues/2), [`#3`](https://github.com/Colorado-Startups/genome-basin/issues/3), [`#4`](https://github.com/Colorado-Startups/genome-basin/issues/4) | Auto-DNSSEC active check, local anchors, SV-scale landmark checks |
| `P3` | `Ideas` | [`#5`](https://github.com/Colorado-Startups/genome-basin/issues/5), [`#6`](https://github.com/Colorado-Startups/genome-basin/issues/6) | Test `/mcp` in desktop AI apps; add local startup events & investors |
| `P0`/`P1` | `Done` | [`#7`](https://github.com/Colorado-Startups/genome-basin/issues/7) / [`#8`](https://github.com/Colorado-Startups/genome-basin/pull/8) / [`#10`](https://github.com/Colorado-Startups/genome-basin/pull/10) / [`#11`](https://github.com/Colorado-Startups/genome-basin/pull/11) / [`#1`](https://github.com/Colorado-Startups/genome-basin/issues/1) | Live `genomebasin.co` launch + 8-road `76 sq mi` sync + Wave 3A OSS parity |
| Board | Live | [`Project #24`](https://github.com/orgs/Colorado-Startups/projects/24) | Complete prioritized backlog |

## 🤝 Attribution & Region Games Sync

> Built jointly by Colorado Startups and Colorado Compute.

| Metric | State | Tracker |
| --- | --- | --- |
| Region Games Hub | `Genome Basin` ranked live #1 to #6 on `coloradostartups.org` (`website#234`, `ce462ef`) | [`Project #24`](https://github.com/orgs/Colorado-Startups/projects/24) |
| Co-Brand & Site | `genomebasin.co` synchronized with `/regions/genome-basin/` | [Issues](https://github.com/Colorado-Startups/genome-basin/issues) |
