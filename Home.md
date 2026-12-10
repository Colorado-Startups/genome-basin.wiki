# 🧬 Genome Basin Wiki

```mermaid
flowchart LR
  BB["biosciencebasin.co"] -->|"HTTP/2 301, path and query kept"| GB["genomebasin.co"]
  GB --> AST["Astro site"]
  GB --> MAP["Corridor map"]
  GB --> MCP["Keeper MCP"]
  AST --> CS["coloradostartups.org"]
  MAP --> CS
  MCP --> CS
  classDef live fill:#ECFDF5,stroke:#059669,color:#065F46
  classDef legacy fill:#FEF3C7,stroke:#D97706,color:#92400E
  classDef core fill:#EFF6FF,stroke:#2563EB,color:#1E3A8A
  class BB legacy
  class GB,CS live
  class AST,MAP,MCP core
```

## 📊 KPIs

| Metric | State |
| --- | --- |
| Role | Fitzsimons Innovation Community and CU Anschutz west toward central Denver |
| Focus | Cell and gene therapy, genomics, life sciences |
| Landform | Denver Basin |
| Live domain | `https://genomebasin.co` |

## 🧭 Architecture and Anchors

| Group | Verified anchors |
| --- | --- |
| Campuses | Fitzsimons Innovation Community; CU Anschutz Medical Campus, Bioscience 5; CU Denver; CSU Spur |
| Care and research | UCHealth; Children's Hospital Colorado; National Jewish Health; Denver Health; Catalyst Health-Tech |

## 🔒 DNS and Security Posture

| Control | State |
| --- | --- |
| Cost | `$0` Free Cloudflare zone |
| Mail lockdown | Null MX `0 .`, SPF `-all`, strict DMARC `sp=reject; adkim=s; aspf=s;` |
| Null DKIM | `*._domainkey` live |
| Transport | HTTPS on, TLS 1.2+, `www` 301, RUM off |
| Registrar | `email_verified: true` |
| DNSSEC | `pending`; automatic DS in 1 to 2 days |

## 🧬 Legacy Redirect

| Host | Verified behavior |
| --- | --- |
| `biosciencebasin.co` apex and `www` | Live `HTTP/2 301` to `https://genomebasin.co`, preserving path and query |

## 🎯 Priority-Ordered Issues and Project Board

| Priority | Item | Work |
| --- | --- | --- |
| `Done/P1` | `#1` | Rename and hardening |
| `Next/P1` | scaffold | Astro site, map, claims register, keeper MCP |
| `Next/P2` | `#2` | Confirm auto-DNSSEC active |
| `Ideas/P2` | deploy | Workers Builds deploy with RUM off |

## 🔗 Quick Links

| Destination | Link |
| --- | --- |
| Project `#24` | https://github.com/orgs/Colorado-Startups/projects/24 |
| Repository | https://github.com/Colorado-Startups/genome-basin |
| Live domain | https://genomebasin.co |
