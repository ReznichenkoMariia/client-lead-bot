# Universal B2B Client Lead Bot — Automated Lead Discovery, Anti-Fraud & Contact-Center System

> **Try the Live Bot in Telegram:** **[@ClientSearchAutobot](https://t.me/ClientSearchAutobot)** (`https://t.me/ClientSearchAutobot`)
> Open the link, press **Start**, choose **English** or **Українська**, enter any real company name (e.g. `RoboMate`, `ALVIVA GROUP`, `EPAM`, or your own company), and explore 3-stage company verification, live lead analysis, 20-category anti-fraud screening, working-hours scheduling, real-time client reply analysis, and Excel-ready report exports directly in Telegram.
>
> **Portfolio Showcase Repository:** This public repository explains the architecture, workflows, `n8n` CRM integration template ([`n8n_workflow_example.json`](n8n_workflow_example.json)), and engineering design in full detail. To protect proprietary source code from unauthorized copying, the implementation itself is kept in a **private repository**; temporary read-only access for technical/recruitment review can be provided upon request.

**Universal B2B Client Lead Bot** is an asynchronous Python + `aiogram 3` multi-user system running 24/7 on Linux VPS that helps a company's sales and contact-center team automatically find genuine B2B client requests, verify service fit, block fraudulent or outdated requests across **20 compliance categories**, legally validate client contacts, manage non-cyclic anti-spam outreach across working hours, analyze incoming client replies in real time with actionable specialist advice, and push qualified leads into CRM / `n8n` pipelines.

---

## Quick Test Guide (1 Minute in Telegram)

1. Open **[@ClientSearchAutobot](https://t.me/ClientSearchAutobot)** and press **`/start`**.
2. Pick your language (**English** or **Українська** — English-first onboarding, switchable anytime via `/language` or **Settings**).
3. Connect any real company using **`/set_company <Company Name>`** (for example, `RoboMate`, `ALVIVA GROUP`, or `Grammarly`):
   - Try typing a typo (e.g., `Robomste`) to see **"Did you mean...?"** inline suggestions, or enter a scam/casino name to see the automatic compliance refusal.
   - Official sources (GLEIF, Wikidata, Wikipedia) are checked first to verify whether words like `Group`, `Holdings`, or `Systems` are part of the official name, while global and Ukrainian domain-parking pages (`imena.ua`, `nic.ua`, `GoDaddy`, `Sedo`) are filtered out automatically.
4. Explore the core tools from the streamlined 4-row menu or commands:
   - **`/demo`** — runs an industry-adaptive end-to-end showcase (tailored B2B leads, stale request rejection, industry-relevant fraud blocking, non-cyclic single-contact outreach, real-time Email & LinkedIn reply readiness cards with specialist advice, and off-hours reporting).
   - **`/analyze_request <text>`** — paste any client request text for instant service-fit scoring, 20-category anti-fraud screening, and contact validation.
   - **`/work_hours`** & **`/offhours_report`** — set company working hours & timezone; receive automatic start-of-workday reports of off-hours outreach.
   - **`/leads`** & **`/agreed`** — manage lead statuses, add **operator notes**, and download **Excel-ready CSV (`;`)**, styled **XLSX**, or **HTML** tables via **`/export`**.
   - **Settings** (`/interval`, `/min_fit`) — tune alert quality thresholds (`50+ / 65+ / 80+`), digest intervals, and test the **CRM / n8n Webhook** (`n8n_workflow_example.json`).

---

## System Architecture

```mermaid
flowchart LR
    U["Contact-Center Operator<br/>(Telegram EN / UK)"] <--> H["Bot UI & 8 Async Loops<br/>(aiogram 3 · FSM · Per-User Isolation)"]
    H <--> DB[("SQLite WAL<br/>Workspaces · Dedup · Daily Fraud Log")]
    H --> CV["3-Stage Company Verifier<br/>(GLEIF · Wikidata · Wikipedia · Anti-Park)"]
    H --> LP["24/7 Lead Pipeline<br/>(Telegram · RSS · Prozorro · HN · Reddit)"]
    LP --> FF["AI Fit & 20-Category<br/>B2B/B2C Anti-Fraud Engine"]
    FF --> VAL["Contact Validator<br/>(DNS MX · E.164 Phone · HTTP)"]
    VAL --> OUT["Non-Cyclic Anti-Spam Outreach<br/>& Work-Hours Morning Scheduler"]
    VAL --> CRM["n8n / CRM Webhook<br/>(Airtable · JSON Template)"]
    H --> INB["Inbound & Real-Time Reply Monitor<br/>(IMAP/SMTP · Meta · LinkedIn + AI Advice)"]
    H --> GRD["Company Registry Guard<br/>(UA EDR · UK Companies House)"]
    H --> EXP["Report Exporter<br/>(Excel CSV ; · Styled XLSX · HTML)"]
```

---

## How It Works — Core Capabilities

| # | Capability | What Problem It Solves | How It Works |
| --- | --- | --- | --- |
| **1** | **Universal Onboarding & 3-Stage Company Verification** | Makes the system usable for *any* legitimate business while preventing abuse by fake or fraudulent entities. | Runs **(1) Input validation & typo suggestions** ("Did you mean...?"), **(2) Official-source existence & brand-qualifier check** (GLEIF, Wikidata, Wikipedia EN/UK + live non-parked website verification filtering `imena.ua`/`nic.ua`/`GoDaddy`/`Sedo`), and **(3) 20-category anti-fraud screening**. Automatically builds the company's service profile and keyword clusters. |
| **2** | **Dynamic Service Profile & Daily Website Sync** | Companies add or change services over time, so static keywords quickly go stale. | Checks official company pages every 24h (with browser-compatible headers), hashes normalized content, detects service updates via AI, updates per-workspace keyword clusters in SQLite, and notifies admins. |
| **3** | **24/7 Multi-Source Discovery & Freshness Gate** | Manual monitoring across boards and portals misses timely requests. | Modular async connectors monitor public Telegram channels, RSS/Atom feeds, official **Prozorro** tenders, **Hacker News Algolia**, and **Reddit** APIs. Enforces a hard **≤ 180-day (6-month)** ceiling, tighter per-source thresholds, tender deadline checks, and per-workspace deduplication. |
| **4** | **20-Category B2B/B2C Anti-Fraud & Daily Isolated Audit Log** | Blocks both classic consumer scams and industrial B2B fraud without cluttering a company's log with unrelated spam. | Combines multilingual rules with semantic LLM reasoning (`Gemini → OpenAI → heuristic fallback`) across **20 categories** — phishing, smishing, deepfake/voice cloning, fake goods/CVV harvesting, account takeover, crypto scams/ponzis, romance scams, fake prizes, employment/mule fraud, online casinos, infogypsy courses, veiled schemes, **BEC/IBAN invoice spoofing**, **shell companies/VAT skrutky/AML**, **forged quality/ISO/vet certificates**, **counterfeit/expiry relabeling**, **tender kickbacks/bid rigging**, **malware/DDoS-for-hire/extortion**, **fake charity/recovery/gov scams**, and **black PR/click fraud/PII trafficking** — while allowing legitimate defensive requests. Audit logs are strictly per-workspace, relevance-filtered, and automatically reset at `00:00` local company time (real clients are never affected). |
| **5** | **Legal Contact Validation, Notes & Excel-Ready Exports** | Saves specialists from dead emails, fake numbers, and messy unformatted CSVs. | Validates emails (syntax, disposable domains, DNS MX/A), E.164 phones (`phonenumbers`/ITU), and web/social activity legally. Supports **operator notes** on leads and exports clean **Excel-compatible CSV (`;`, UTF-8-SIG)**, styled **XLSX** (auto-widths, frozen header, auto-filter), and **HTML** tables directly in Telegram. |
| **6** | **Working Hours, Non-Cyclic Outreach & Real-Time Reply Analysis** | Automates 24/7 follow-up safely while keeping human operators informed within their real shift hours. | Selects strictly **1 best verified contact per client**, enforces hourly/daily anti-spam rate caps, checks **SPF/DMARC**, guarantees non-cyclic one-shot delivery, compiles **off-hours outreach statistics** anytime (`/offhours_report`) and automatically at the start of each workday, and pushes **real-time Email & Social Media reply alerts** with client address/profile, local timestamp, 5-level readiness verdict, and tailored specialist advice. |
| **7** | **Inbound Monitoring, Registry Cessation Guard & n8n/CRM Integration** | Protects brand reputation during pauses/closures and connects seamlessly to company CRMs. | Monitors company **IMAP/SMTP email** & **Meta/LinkedIn** channels with human-in-the-loop approval; checks official government registries (**Ukraine EDR**, **UK Companies House**, generic REST) with false-positive protection and bilingual apology letters; pushes qualified/agreed leads to CRM via webhook (includes ready-to-import [`n8n_workflow_example.json`](n8n_workflow_example.json) for Airtable). |

---

## Telegram Interface Overview

| Command | Function |
| --- | --- |
| `/start` | English-first language selection, interactive company onboarding, and streamlined 4-row menu |
| `/set_company [name]` | Verify (format, official existence, 20-category compliance + typo suggestions) and connect any legitimate company |
| `/work_hours [hours]` | Configure working hours, workdays, and timezone (enables morning off-hours digest & 00:00 fraud-log reset) |
| `/offhours_report` | View statistics and full list of clients contacted outside working hours |
| `/leads` / `/agreed` | Browse leads, update workflow statuses, attach operator notes, and manage/export agreed clients |
| `/scan` / `/sync_profile` | Trigger immediate lead discovery scan or company website profile sync |
| `/analyze_request <text>` | Run instant fit scoring, 20-category anti-fraud screening, and contact validation on any text |
| `/add_source <@channel or RSS>` | Add a public Telegram channel or RSS/Atom feed to 24/7 monitoring |
| `/outreach` / `/inbound` | Manage non-cyclic anti-spam outreach (SPF/DMARC check) and approve inbound email/social replies |
| `/export` | Download qualified leads or agreed clients as Excel-ready CSV (`;`), styled XLSX, or HTML |
| `/company_status` | Review official registry checks, confirm `ACTIVE`/`PAUSED`/`CLOSED`, and preview apology letters |
| `/demo` | Run industry-adaptive end-to-end showcase right inside Telegram |
| `/interval` / `/min_fit` | Set scheduled digest interval, alert quality threshold (`0–100`), and test CRM/n8n webhook |
| `/language` / `/help` / `/cancel` | Switch EN/UK, view help, or cancel an active input step |

---

## Technical Stack & Engineering Quality

- **Language & Async Runtime:** Python 3, `asyncio`, `aiogram 3`, `aiohttp`, `requests`
- **AI & Compliance Pipeline:** Multi-provider abstraction (`Gemini` / `OpenAI-compatible` / deterministic offline heuristic fallback) + 20-category B2B/B2C anti-fraud & reply-readiness engine
- **Persistence & Isolation:** Thread-safe SQLite in WAL mode with automatic schema migrations, strict per-user workspace isolation (stress-tested with 30 concurrent users), non-cyclic outreach locks, and daily-resetting per-company fraud audit logs
- **Validation, Exports & Automation:** `phonenumbers`, `dnspython` (with DoH fallbacks), `openpyxl` (styled XLSX + Excel `;`-CSV + HTML), and importable `n8n` → Airtable webhook template ([`n8n_workflow_example.json`](n8n_workflow_example.json))
- **Deployment:** 24/7 production operation on Ubuntu Linux VPS via `systemd` (`Restart=always`) or Docker Compose
- **Automated Testing:** **21 `unittest` unit & async integration tests** covering 3-stage verification, official brand qualifiers & Ukrainian parked-domain rejection, typo suggestions, all 20 anti-fraud categories + defensive exceptions, company-scoped daily fraud log reset, freshness gates, contact validation, exports, operator notes, `min_fit` filtering, `n8n` webhook payloads, work-hours scheduling, 30-user concurrent load isolation, non-cyclic outreach, real-time reply analysis, and registry cessation workflows

---

## Development Workflow

Built using an **AI-assisted development** workflow (**Google Antigravity / LLM coding assistants**): end-to-end product specification, multi-tenant architecture, 20-category anti-fraud rules and defensive B2B exceptions, verification edge cases, testing, `n8n` workflow integration, and 24/7 VPS deployment were engineered and validated iteratively while leveraging AI coding assistants to accelerate delivery.

---

## Source Code Access & License

Copyright © 2026 Mariia Reznichenko. **All Rights Reserved.**

The full source code is stored in a private repository (`client-lead-bot-private`). If you are a recruiter or engineering manager reviewing my portfolio and would like temporary read-only access to inspect the implementation, please reach out via [GitHub](https://github.com/ReznichenkoMariia) or [LinkedIn](https://www.linkedin.com/in/mariia-reznichenko-1b23303ab/).

See [LICENSE](LICENSE) for full copyright terms.
