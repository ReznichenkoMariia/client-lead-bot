# Universal Client Lead Bot — Automated B2B Lead Discovery, Qualification & Contact-Center System

> **Portfolio Showcase Repository:** This public repository documents the architecture, capabilities, and engineering design of the system. The full source code is maintained in a **private repository** to protect proprietary logic; read-only access for technical evaluation or recruitment review can be provided upon request.

Asynchronous Python + `aiogram 3` system designed for legitimate B2B companies — combining interactive 3-stage company verification, 24/7 certified lead-source monitoring, AI-powered service-fit and 12-category anti-fraud screening, legal contact validation, working-hours-aware anti-spam outreach, inbound channel monitoring, government registry status guarding, and a bilingual (**English / Ukrainian**) Telegram contact-center interface.

---

## System Architecture

```mermaid
flowchart LR
    U["Contact-Center Operator<br/>(Telegram EN / UK)"] <--> H["Bot UI & Background Loops<br/>(aiogram 3 · FSM · asyncio)"]
    H <--> DB[("SQLite (WAL Mode)<br/>Leads · Deduplication · Audit")]
    H --> CV["3-Stage Company Verifier<br/>(GLEIF · Wikidata · Anti-Fraud)"]
    H --> LP["24/7 Lead Pipeline<br/>(Telegram · RSS · Prozorro · HN · Reddit)"]
    LP --> FF["AI Fit & 12-Category<br/>Anti-Fraud Compliance Engine"]
    FF --> VAL["Contact Validator<br/>(DNS MX · E.164 Phone · HTTP)"]
    VAL --> OUT["Anti-Spam Outreach &<br/>Work-Hours Scheduler"]
    H --> INB["Inbound Monitor<br/>(IMAP/SMTP · Meta · LinkedIn)"]
    H --> GRD["Company Registry Guard<br/>(UA EDR · UK Companies House)"]
    H --> EXP["Report Exporter<br/>(CSV · XLSX · HTML)"]
```

---

## Core Engineering Pillars

| # | Capability | Engineering Summary |
| --- | --- | --- |
| **1** | **Universal Onboarding & 3-Stage Company Verification** | Accepts any company name right inside Telegram (`/set_company`). Runs input sanity checks (with typo suggestions), verifies real business existence via GLEIF LEI Registry, Wikidata, Wikipedia (EN/UK), and live websites, and screens the company itself against the 12-category anti-fraud filter before activation. |
| **2** | **Dynamic Service Profile & Daily Website Sync** | Periodically fetches official company service pages (every 24h), computes normalized content hashes, detects service changes via AI, and keeps search keyword clusters (`core`, `pain_points`, `tech_stack`, `negative`) synchronized in SQLite. |
| **3** | **24/7 Multi-Source Discovery & Freshness Gate** | Modular async connectors for public Telegram channels (depth-tracking HTML parser), RSS/Atom feeds, official **Prozorro** public tenders, **Hacker News Algolia**, and **Reddit** APIs. Enforces a hard **≤ 180-day** ceiling with stricter per-source freshness windows, tender deadline checks, and cross-source deduplication. |
| **4** | **AI Fit Scoring & 12-Category Anti-Fraud Filter** | Hybrid multilingual rule + LLM pipeline (`Gemini → OpenAI → built-in heuristic fallback`) that filters out phishing, smishing, deepfake/voice cloning, fake goods/CVV harvesting, account takeover, crypto/investment scams, romance scams, fake lotteries, employment fraud, gambling/casinos, deceptive courses, and veiled illegal schemes — while explicitly allowing legitimate defensive B2B requests (e.g., bank anti-fraud systems). |
| **5** | **Legal Contact Validation & Readable Exports** | Extracts emails, E.164 phone numbers, websites, and social profiles; validates syntax, disposable domains, DNS MX/A records, `phonenumbers`/ITU rules, and HTTP activity (with optional ZeroBounce/Twilio/NumVerify hooks). Exports qualified lead lists to **CSV (UTF-8-SIG)**, native **Excel XLSX**, and styled **HTML**. |
| **6** | **Work-Hours-Aware Contact-Center Bot & Anti-Spam Outreach** | Bilingual **EN / UK** Telegram interface with structured signal cards, workflow statuses (`New → In Work → Contacted → Won / Dismissed`), agreed-clients tracking, working-hours/off-hours reporting, SPF/DMARC diagnostics, and non-cyclic rate-limited outreach (1 best contact per lead, zero repeat loops). |
| **7** | **Inbound Channel Monitoring & Registry Cessation Guard** | Monitors company IMAP/SMTP email (RFC-2822 threading) and official Meta/LinkedIn APIs with human-in-the-loop reply approval. Checks official government registries (**UA EDR**, **UK Companies House**, generic REST); when a company pause/closure is confirmed by admins, drafts/sends formal bilingual business apology letters over the original channel with persistent anti-spam cooldowns. |

---

## Telegram Interface Overview

| Command | Function |
| --- | --- |
| `/start` | Initial EN/UK language selection, interactive company onboarding, and main menu |
| `/set_company [name]` | Verify (format, existence, compliance) and connect any legitimate company |
| `/work_hours [hours]` | Configure working schedule and timezone with start-of-day off-hours digest |
| `/offhours_report` | Inspect off-hours client contacts and summary statistics |
| `/leads` / `/agreed` | Browse qualified leads by workflow status and manage agreed clients |
| `/scan` / `/sync_profile` | Trigger on-demand lead discovery scan or company website profile sync |
| `/analyze_request <text>` | Run instant fit scoring, anti-fraud screening, and contact validation on any text |
| `/outreach` / `/inbound` | Manage rate-limited anti-spam outreach and approve inbound email/social replies |
| `/export` | Generate downloadable CSV, XLSX, or HTML qualified-leads reports |
| `/company_status` | Review official registry status checks and bilingual business apology drafts |
| `/language` / `/interval` | Switch EN/UK localization or configure scheduled digest intervals |

---

## Technical Stack & Engineering Quality

- **Language & Async Runtime:** Python 3, `asyncio`, `aiogram 3`, `aiohttp`, `requests`
- **AI & NLP Pipeline:** Multi-provider abstraction (`Gemini` / `OpenAI-compatible` / offline deterministic heuristic fallback)
- **Persistence:** Thread-safe SQLite in WAL mode with automatic migrations, cross-source deduplication, rate-limit counters, and anti-fraud audit trail
- **Validation & Reporting:** `phonenumbers`, `dnspython` (with DoH/built-in fallbacks), `openpyxl` (CSV/XLSX/HTML exporters)
- **Localization:** Structured JSON packs (`en`, `uk`) covering menus, signal cards, exports, and formal business templates
- **Deployment:** Ready for 24/7 operation via Docker Compose or Ubuntu Linux `systemd` (`Restart=always`) with rotating logs and exponential backoff
- **Testing:** Comprehensive `unittest` unit and async integration suite covering 3-stage verification, all 12 anti-fraud categories + defensive B2B exceptions, freshness gates, contact validation, exports, work-hours scheduling, non-cyclic outreach, inbound threading, and registry cessation workflows

---

## Source Code Access & License

Copyright © 2026 Mariia Reznichenko. **All Rights Reserved.**

The full implementation is hosted in a private repository (`client-lead-bot-private`). If you are a recruiter or engineering manager reviewing my portfolio and would like temporary access to inspect the codebase, please reach out via [GitHub](https://github.com/ReznichenkoMariia) or [LinkedIn](https://www.linkedin.com/in/mariia-reznichenko-1b23303ab/).

See [LICENSE](LICENSE) for full copyright terms.
