# Universal B2B Client Lead Bot — Automated Lead Discovery, Anti-Fraud & Contact-Center System

> **Try the Live Bot in Telegram:** **[@ClientSearchAutobot](https://t.me/ClientSearchAutobot)** (`https://t.me/ClientSearchAutobot`)
> Open the link, press **Start**, choose **English** or **Українська**, enter any real company name (e.g. `Monobank`, `EPAM`, or your own company), and explore 3-stage company verification, live lead analysis, anti-fraud screening, working-hours scheduling, and report exports directly in Telegram.
>
> **Portfolio Showcase Repository:** This public repository explains the architecture, workflows, and engineering design in full detail. To protect proprietary source code from unauthorized copying, the implementation itself is kept in a **private repository**; temporary read-only access for technical/recruitment review can be provided upon request.

**Universal B2B Client Lead Bot** is an asynchronous Python + `aiogram 3` system that helps a company's sales and contact-center team automatically find genuine B2B client requests 24/7, verify whether each request matches the company's real services, block fraudulent or outdated leads before anyone wastes time on them, validate client contacts legally, and deliver structured bilingual (**English / Ukrainian**) lead cards directly into Telegram.

---

## Quick Test Guide (1 Minute in Telegram)

1. Open **[@ClientSearchAutobot](https://t.me/ClientSearchAutobot)** and press **`/start`**.
2. Pick your language (**English** or **Українська** — switchable anytime via `/language`).
3. Connect any real company using **`/set_company <Company Name>`** (for example, `/set_company Grammarly` or `/set_company Robomate | robomate.tech`):
   - The bot checks input validity (suggesting corrections for typos), verifies that the business actually exists via public registries and live websites, and screens it through the 12-category compliance filter.
   - Try typing a fake/scam phrase to see the anti-fraud refusal in action.
4. Explore the core tools from the menu or commands:
   - **`/demo`** — runs a built-in end-to-end showcase (legitimate B2B leads, stale request rejection, veiled scam blocking, defensive bank anti-fraud pass-through, contact validation, and apology-letter generation).
   - **`/analyze_request <text>`** — paste any client request text to get instant service-fit scoring, anti-fraud verdict, and extracted/validated contacts.
   - **`/work_hours`** — configure company working hours & timezone to see how off-hours client contacts are grouped into a morning digest.
   - **`/export`** — generate a clean downloadable **CSV**, **Excel XLSX**, or **HTML** table of qualified leads.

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

## How It Works — All 7 Core Capabilities (In Plain Terms)

| # | Capability | What Problem It Solves | How It Works |
| --- | --- | --- | --- |
| **1** | **Universal Onboarding & 3-Stage Company Verification** | Makes the system usable for *any* legitimate business while preventing abuse by fake or fraudulent entities. | Inside Telegram (`/set_company`), the bot runs three mandatory checks before activating: **(1) Input validation** (rejects gibberish/placeholders, offers typo suggestions), **(2) Business existence check** (GLEIF Global Legal Entity Identifier Registry, Wikidata, Wikipedia EN/UK, and live non-parked websites), and **(3) Anti-fraud screening** using the full 12-category legality filter. Once verified, it automatically builds the company's service profile and keyword clusters. |
| **2** | **Dynamic Service Profile & Daily Website Sync** | Companies add or discontinue services over time, so static search keywords quickly go stale. | Checks official company service pages every 24 hours, hashes normalized page content, detects real service changes via AI, updates keyword clusters (`core`, `pain_points`, `tech_stack`, `negative`) in SQLite, and notifies administrators. |
| **3** | **24/7 Multi-Source Discovery & Freshness Gate** | Manually scanning channels, job boards, and tender portals every day is slow and misses urgent requests. | Modular async connectors monitor public Telegram channels (depth-tracking HTML parser), RSS/Atom feeds, official **Prozorro** public tenders, **Hacker News Algolia**, and **Reddit** APIs. Enforces a strict **≤ 180-day (6-month)** maximum age ceiling with tighter per-source thresholds (e.g., 14 days for Telegram, 60 days for RSS), tender deadline checks, and cross-source deduplication. |
| **4** | **AI Service-Fit & 12-Category Anti-Fraud Filter** | Separates genuine B2B leads from irrelevant noise, scams, and disguised illegal requests. | Combines multilingual pattern rules with semantic LLM analysis (`Gemini → OpenAI → built-in offline heuristic fallback`) to score relevance and block **12 prohibited categories**: phishing, smishing, deepfake/voice cloning, fake goods/prepayment/CVV harvesting, account takeover, crypto/investment scams, romance scams, fake prizes/lotteries, employment fraud, online casinos/gambling, deceptive courses, and **veiled/euphemistic illegal schemes** — while **allowing legitimate defensive B2B requests** (such as a bank requesting an anti-fraud or phishing-detection system). |
| **5** | **Legal Contact Validation & Readable Exports** | Contact-center specialists waste time on dead emails, fake numbers, and abandoned social pages. | Extracts emails, E.164 phone numbers, websites, and social links; checks email syntax, disposable domains, and **DNS MX/A records** (plus optional ZeroBounce/Abstract API), validates phones via `phonenumbers`/ITU rules (plus optional Twilio/NumVerify HLR lookup), and checks website/social HTTP activity legally (transparently tagging login-walled pages). Exports qualified leads directly in Telegram as **CSV (UTF-8-SIG)**, native **Excel XLSX**, and styled **HTML** tables. |
| **6** | **Work-Hours Contact-Center Bot & Anti-Spam Outreach** | Keeps lead handling structured across working hours without spamming potential clients. | Sends bilingual (**EN / UK**) signal cards with fit scores, contact badges, compliance status, outreach drafts, and workflow buttons (`New → In Work → Contacted → Won / Dismissed`). Tracks agreed clients (`/agreed`), groups off-hours client contacts into a start-of-workday digest (`/work_hours`, `/offhours_report`), checks email SPF/DMARC readiness, and runs rate-limited **non-cyclic** outreach (at most 1 best contact per lead, zero repeat loops). |
| **7** | **Inbound Channel Monitoring & Registry Cessation Guard** | Ensures incoming comments/emails are never missed and protects clients if a company pauses or closes operations. | Monitors company **IMAP/SMTP email** (with RFC-2822 reply threading) and official **Meta Graph (Facebook/Instagram)** & **LinkedIn Organization** APIs, drafting replies with human-in-the-loop approval by default. Independently checks official government registries (**Ukraine EDR** via OpenDataBot/YouControl, **UK Companies House**, or generic REST). API outages never cause false alarms; when a `PAUSED` or `CLOSED` status is confirmed by admins, the bot prepares/sends a formal bilingual business apology letter over the **same communication channel**, guarded by persistent anti-spam cooldowns. |

---

## Telegram Interface Overview

| Command | Function |
| --- | --- |
| `/start` | Initial EN/UK language selection, interactive company onboarding, and main menu |
| `/set_company [name]` | Verify (format, existence, compliance + typo suggestions) and connect any legitimate company |
| `/work_hours [hours]` | Configure working hours, workdays, and timezone (enables morning off-hours digest) |
| `/offhours_report` | View statistics and full list of clients contacted outside working hours |
| `/leads` / `/agreed` | Browse qualified B2B leads by workflow status and manage/export agreed clients |
| `/scan` / `/sync_profile` | Trigger immediate lead discovery scan or company website profile sync |
| `/analyze_request <text>` | Run instant fit scoring, 12-category anti-fraud screening, and contact validation on any text |
| `/add_source <@channel or RSS>` | Add a public Telegram channel or RSS/Atom feed to 24/7 monitoring |
| `/outreach` / `/inbound` | Manage rate-limited non-cyclic outreach (SPF/DMARC check) and approve inbound email/social replies |
| `/export` | Download qualified leads table as CSV, Excel XLSX, or HTML |
| `/company_status` | Review official registry checks, confirm `ACTIVE`/`PAUSED`/`CLOSED`, and preview apology letters |
| `/demo` | Run built-in end-to-end showcase right inside Telegram |
| `/language` / `/interval` | Switch between English and Ukrainian or set scheduled digest intervals |
| `/help` / `/cancel` | Show command help or cancel an active input step |

---

## Technical Stack & Engineering Quality

- **Language & Async Runtime:** Python 3, `asyncio`, `aiogram 3`, `aiohttp`, `requests`
- **AI & NLP Pipeline:** Multi-provider abstraction (`Gemini` / `OpenAI-compatible` / deterministic offline heuristic fallback)
- **Persistence:** Thread-safe SQLite in WAL mode with automatic migrations, cross-source deduplication, rate-limit counters, and anti-fraud audit logs
- **Validation & Reporting:** `phonenumbers`, `dnspython` (with DoH/built-in fallbacks), `openpyxl` (CSV/XLSX/HTML exporters)
- **Localization:** Structured JSON packs (`en`, `uk`) covering menus, signal cards, tables, and formal business letters
- **Deployment:** Ready for 24/7 operation via Docker Compose or Ubuntu Linux `systemd` (`Restart=always`) with rotating logs and exponential backoff
- **Testing:** Automated `unittest` unit and async integration suite covering 3-stage verification, typo suggestions, all 12 anti-fraud categories + defensive B2B exceptions, freshness gates, contact validation, exports, work-hours scheduling, 30-user concurrent load isolation, non-cyclic outreach, inbound threading, and registry cessation workflows

---

## Development Workflow

Built using an **AI-assisted development** workflow (**Google Antigravity / LLM coding assistants**): end-to-end product specification, 7-pillar system architecture, 12-category anti-fraud rules and defensive B2B exceptions, verification edge cases, testing, and deployment setup were defined and validated iteratively while using AI coding assistants to accelerate implementation.

---

## Source Code Access & License

Copyright © 2026 Mariia Reznichenko. **All Rights Reserved.**

The full source code is stored in a private repository (`client-lead-bot-private`). If you are a recruiter or engineering manager reviewing my portfolio and would like temporary read-only access to inspect the implementation, please reach out via [GitHub](https://github.com/ReznichenkoMariia) or [LinkedIn](https://www.linkedin.com/in/mariia-reznichenko-1b23303ab/).

See [LICENSE](LICENSE) for full copyright terms.
