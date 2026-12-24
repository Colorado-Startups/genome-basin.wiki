<img src="https://raw.githubusercontent.com/Colorado-Startups/brand/v5.10.0/dist/crests/genome-basin-512.png" alt="Genome Basin crest: a dawn unicorn" width="96">

# Genome Basin Wiki

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#E6FCFC","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  BB["biosciencebasin.co<br/>HTTP/2 301 redirect"] --> GB["genomebasin.co<br/>HTTP/2 200"]
  DATA["data/*.json (CC0 1.0)<br/>cs-regions · anchors · orgs · map-loop"] --> ASTRO["Astro 7 Static Site<br/>+ Worker /mcp (10 tools)"]
  CS["coloradostartups.org<br/>daily sync-cs-data.yml"] -.-> DATA
  ASTRO --> GB
  GB --> RG["#2 of 6 Colorado Startups Regions"]
```

[![Map of Genome Basin](https://coloradostartups.org/maps/genome-basin.svg)](https://coloradostartups.org/regions/genome-basin/)

## 📊 KPIs & Live Rank (`#2 of 6`)

| Metric | Value | Source |
| --- | --- | --- |
| Live Domain | [`https://genomebasin.co`](https://genomebasin.co) (`HTTP/2 200`, `0` `noindex`) | Cloudflare Worker (`ecc159e3`) |
| Legacy Redirect | `biosciencebasin.co` (apex & `www`) -> HTTP/2 `301` preserving path/query | Live verified |
| Footprint & Loop | `95 sq mi` (`1x` Silicon Valley, `14.6 mi` span, `8` roads) `▇▇▇▇▇▇▇▇▇▇` | [`website#256`](https://github.com/Colorado-Startups/website/pull/256) / [`genome-basin#13`](https://github.com/Colorado-Startups/genome-basin/pull/13) |
| Boundary Roads | `I-70 · I-225 · I-25 · US-285 · CO-95 · W Colfax Ave (I-70 Bus) · Broadway · Brighton Blvd` | `data/map-loop.json` |
| Core & Nearby Cities | Core: `Denver` (split-metro), `Aurora`, `Glendale`, `Cherry Hills Village` · Nearby: `Sheridan`, `Commerce City` | `coloradostartups.org/data/cs-regions.json` |
| 4-Way Tally (`2026-12-14`) | `15` Startups · `7` Investors · `29` Events · `21` Resources (`72` score) · `3` Sponsors · `1` Mentor | Live [`cs-regions.json`](https://coloradostartups.org/data/cs-regions.json) via shared `region/` |
| MCP & Discovery | [`genomebasin.co/mcp`](https://genomebasin.co/mcp) (`10` tools), `api-catalog`, `server-card.json`, `ai-catalog.json`, `llms.txt` | `site/worker/mcp.ts` |

## 🧭 Verified Anchors (`9` Total · `8/9` Inside `95 sq mi` Loop)

| Anchor | Kind | City | Loop Position |
| --- | --- | --- | --- |
| CU Anschutz Medical Campus / Bioscience 5 | Campus | Aurora | Inside |
| Fitzsimons Innovation Community | Incubator | Aurora | Inside |
| Gates Biomanufacturing Facility | Manufacturing | Aurora | Inside |
| CU Innovations | Tech transfer | Aurora | Inside |
| UCHealth | Health system | Aurora | Inside |
| Children's Hospital Colorado | Health system | Aurora | Inside |
| National Jewish Health | Research institute | Denver | Inside |
| Denver Health | Health system | Denver | Inside (`PR #13`) |
| CSU Spur | Research institute | Denver | `0.56 mi` north of `I-70` |

## 🔒 DNS & Security Posture

| Control | State (`2026-12-11` Verified) |
| --- | --- |
| Cost | `$0` Free Cloudflare zone (`www` 301 -> apex, HTTPS, TLS 1.2+, RUM off) |
| Mail lockdown | Null MX `0 .`, SPF `-all`, strict DMARC `sp=reject; adkim=s; aspf=s;`, Null DKIM `*._domainkey` |
| DNSSEC | **Active** on both `genomebasin.co` (`DS 2371 13 2 AC97E427...`) and `biosciencebasin.co` (`DS 2371 13 2 E4834C7C...`, [`#2`](https://github.com/Colorado-Startups/genome-basin/issues/2) closed) |

## 🧭 Work Routing

```mermaid
%%{init: {"theme":"base","themeVariables":{"primaryColor":"#E6FCFC","primaryTextColor":"#001970","primaryBorderColor":"#001970","lineColor":"#001970","textColor":"#001970"}}}%%
flowchart LR
  F["Features & Improvements"] --> B["Project #24<br/>2 Next · 1 Ideas · 4 Done"]
  E["Bugs, Errors & Fixes"] --> I["GitHub Issues<br/>3 Open (P1 to P2) · Closed"]
```

## 🎯 [Project Board #24](https://github.com/orgs/Colorado-Startups/projects/24) (`7` Cards: `3` Active `P1` to `P3` Above `4` `Done`, `0` Bugs)

| # | Priority | Status | Card | Scope |
| ---: | :---: | --- | --- | --- |
| `1` | `P1` | `Next` | Seed verified Genome Basin startups, events & investors upstream + sync Region Games | Intake via `coloradostartups.org/submit/` & `sync-cs-data.yml` (consolidates `#3`, `#6`) |
| `2` | `P2` | `Next` | Verify expanded `95 sq mi` corridor landmarks, Denver Health pin & mobile map | Audit `9` anchor pins (`8/9` inside) & mobile/desktop SVG map (from `#4`) |
| `3` | `P3` | `Ideas` | Test `genomebasin.co/mcp` across desktop AI apps & publish founder prompt recipes | Smoke-test `7` documented AI clients & share recipes (from `#5`) |
| `4` | `P0` | `Done` | Launch Genome Basin Astro 7 site, 10-tool `/mcp` Worker & OSS governance | Shipped `genomebasin.co` (`PR #8`, `PR #10`, `#7`) |
| `5` | `P1` | `Done` | Expand Genome Basin boundary to `95 sq mi` (`1x` Silicon Valley, `8` roads) & sync live | Shipped `website#256` (`ad04009`) + `genome-basin#13` (`a5e7725`) |
| `6` | `P1` | `Done` | Rename `bioscience-basin` to `genome-basin`, harden DNS & activate `301` + DNSSEC | Hardened `genomebasin.co` + `biosciencebasin.co` `301` + active `DS` (`#1`, `#2`) |
| `7` | `P2` | `Done` | Region Games live standings & joint Colorado Compute attribution | Live `#1` to `#6` Region Games attribution (`website#234`, `ce462ef`) |

## 🐛 [GitHub Issues](https://github.com/Colorado-Startups/genome-basin/issues) (Bugs, Errors & Fixes, Ordered `P1` to `P2`)

| # | Priority | Type | Issue | Summary |
| ---: | :---: | :---: | --- | --- |
| `1` | `P1` | `Bug` | [`#14`](https://github.com/Colorado-Startups/genome-basin/issues/14) | Connect Cloudflare Workers Builds auto-deploy on push to `main` (`genome-basin-site`) |
| `2` | `P1` | `Bug` | [`#15`](https://github.com/Colorado-Startups/genome-basin/issues/15) | Resolve `3` moderate `css-what` Dependabot alerts (`#1`, `#2`, `#3`) in `package-lock.json` |
| `3` | `P2` | `Task` | [`#12`](https://github.com/Colorado-Startups/genome-basin/issues/12) | Sync `data/cs-regions.json` with upstream `regions.json` (`website#257` Aero Plateau `98 sq mi`) |
| `Done` | `Closed` | `History` | [Closed issues](https://github.com/Colorado-Startups/genome-basin/issues?q=is%3Aissue+is%3Aclosed) | Completed bug & launch fixes (`#2` active DNSSEC, `#1`, `#7`); `#3` to `#6` moved to Project `#24` |

## ✅ Shipped Milestones

| Milestone | PRs / Issues | Outcome |
| --- | --- | --- |
| Hero Agents Rename & `brand@v5.10.0` | [`PR #21`](https://github.com/Colorado-Startups/genome-basin/pull/21) (`a745059`, Board `#24` `Done`) | Pinned `brand@v5.10.0` crest and Decision 147 Hero Agents disclosure; redeployed `genome-basin-site` from `website@94fa1658` (`2026-12-24`) |
| `95 sq mi` Boundary Expansion | [`website#256`](https://github.com/Colorado-Startups/website/pull/256) · [`genome-basin#13`](https://github.com/Colorado-Startups/genome-basin/pull/13) | Expanded loop to `I-70 · I-225 · I-25 · US-285 · CO-95 · W Colfax · Broadway · Brighton` (`95 sq mi`, `1x` SV, `8/9` anchors inside) |
| DNSSEC Active Verification | [`#2`](https://github.com/Colorado-Startups/genome-basin/issues/2) | Confirmed live `DS` & `RRSIG` records on `genomebasin.co` & `biosciencebasin.co` (`2026-12-11`) |
| Astro 7 Site & `/mcp` Launch | [`PR #10`](https://github.com/Colorado-Startups/genome-basin/pull/10) · [`#7`](https://github.com/Colorado-Startups/genome-basin/issues/7) | Launched `7` routes, `10` read-only MCP tools, `3` `.well-known` files & `9` anchors on `genomebasin.co` |
| OSS Parity & Rename | [`PR #8`](https://github.com/Colorado-Startups/genome-basin/pull/8) · [`#1`](https://github.com/Colorado-Startups/genome-basin/issues/1) | Renamed from `bioscience-basin`, hardened DNS + `301`, enabled `ci / ci-ok` + `DCO` ruleset |
| Region Games Attribution | [`website#234`](https://github.com/Colorado-Startups/website/pull/234) (`ce462ef`) | Joint Colorado Startups & Colorado Compute attribution across Region Games |

## 📚 Canonical Docs

| Need | Go to |
| --- | --- |
| Overview & setup | [`README.md`](https://github.com/Colorado-Startups/genome-basin#readme) · [`AGENTS.md`](https://github.com/Colorado-Startups/genome-basin/blob/main/AGENTS.md) |
| Contributing & support | [`CONTRIBUTING.md`](https://github.com/Colorado-Startups/genome-basin/blob/main/CONTRIBUTING.md) · [`SUPPORT.md`](https://github.com/Colorado-Startups/genome-basin/blob/main/SUPPORT.md) |
| Project board & issues | [`Project #24`](https://github.com/orgs/Colorado-Startups/projects/24) · [`Issues`](https://github.com/Colorado-Startups/genome-basin/issues) |
| Upstream hub | [`coloradostartups.org/regions/genome-basin/`](https://coloradostartups.org/regions/genome-basin/) |
