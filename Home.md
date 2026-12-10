<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.0.0-rc.2/dist/crests/genome-basin-512.png" alt="Genome Basin crest: a dawn unicorn" width="96">

# Genome Basin Wiki

```mermaid
flowchart LR
  BB["biosciencebasin.co<br/>HTTP/2 301 redirect"] --> GB["genomebasin.co (Wave 4D)"]
  SRC["data/ + docs/ +<br/>claims_register.md"] --> ASTRO["Astro 7 static site<br/>+ Worker /mcp"]
  CS["coloradostartups.org<br/>daily sync-cs-data issue check"] -.-> SRC
  ASTRO --> GB
  GB --> NET["#6 of 6 Colorado Startups Places"]
```

[![Colorado 6-region map](https://coloradostartups.org/maps/colorado.svg)](https://coloradostartups.org/regions/)

## 📊 KPIs & Rank (`#6 of 6`)

| Metric | Value | Source |
|---|---|---|
| Primary Domain | `https://genomebasin.co` (Wave 4D Astro 7 + Worker deploy) | Brand Decision `#125` |
| Legacy Redirect | `biosciencebasin.co` (apex & `www`) -> HTTP/2 `301` preserving path/query | Live verified |
| Place Loop Geography | Glendale, Cherry Hills Village (`80 sq mi`, `0.84x` SV) | `website/data/geo` |
| Brand Focus & Anchor | Aurora / Fitzsimons (`Denver Basin`); cell/gene therapy & genomics | Brand `v5.0.0-rc.2` |
| Baseline 4-Way Tally | `0` Startups (honest nominate CTA) · `0` Investors · `0` Events · `3` Resources (`3` total) | `coloradostartups.org` |

## 🧭 Architecture & Anchors

| Group | Verified anchors |
|---|---|
| Campuses | Fitzsimons Innovation Community; CU Anschutz Medical Campus, Bioscience 5; CU Denver; CSU Spur |
| Care and research | UCHealth; Children's Hospital Colorado; National Jewish Health; Denver Health; Catalyst Health-Tech |

## 🔒 DNS and Security Posture

| Control | State |
|---|---|
| Cost | `$0` Free Cloudflare zone (`www` 301, HTTPS, TLS 1.2+, RUM off) |
| Mail lockdown | Null MX `0 .`, SPF `-all`, strict DMARC `sp=reject; adkim=s; aspf=s;`, Null DKIM `*._domainkey` |
| Registrar / DNSSEC | `email_verified: true`; DNSSEC pending auto-DS |

## 🎯 Issues & Project Board (`#24`)

| Priority | Item | State |
|---|---|---|
| `In Progress` | `#7` | Wave 3-A OSS/CI/Wiki parity (`#8` ready for merge) + Wave 4D `genomebasin.co` Astro 7 & `/mcp` deploy |
| `Next/P2` | `#2` | Confirm auto-DNSSEC active |
| `Done` | `#1` | Rename (`bioscience-basin` -> `genome-basin`) & mail/DNS hardening |
| Board | [`Project #24`](https://github.com/orgs/Colorado-Startups/projects/24) | Complete history & backlog |
