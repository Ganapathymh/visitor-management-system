# Visitor Management System

A production reception system for a manufacturing company: front-desk staff register visitors on a tablet, the system auto-assigns a daily badge, logs everyone to Google Sheets, emails the host, and auto-checks-out anyone still in the building at closing time.

**Stack:** single-page HTML/JS frontend (Vercel) · n8n (69-node workflow) · Google Sheets (data store) · Microsoft Outlook (host emails)

---

## What it does

Two visitor categories (general visitors + inspection/loading crews) each get a full lifecycle, plus admin tooling:

| Capability | Detail |
|---|---|
| ✅ Check-in | Auto-assigns daily badge #1–30, logs to Sheets, emails the host |
| 🚪 Check-out | Records exit time against the visitor's row |
| 📋 Live "who's in" list | Real-time list of everyone currently on-site |
| 🔍 Search | Look up any past visitor across both categories |
| 🕖 7 PM auto-checkout | Scheduled job closes out anyone who forgot to check out, emails a summary |
| 🗄️ Daily archive | Moves old rows to archive tabs and trims the live sheet to keep it fast |
| 👥 Employee directory | Host autocomplete served from a protected endpoint (not embedded in the page) |

## Architecture

```mermaid
graph TB
    subgraph Frontend["🖥️ Reception Tablet (Vercel)"]
        UI["index.html<br/>check-in · check-out · list · search"]
    end

    subgraph n8n["⚙️ n8n — 69-node workflow"]
        WH["8 webhook endpoints<br/>(header-key auth)"]
        SCH["⏰ Schedule triggers<br/>7PM auto-checkout · daily archive"]
    end

    subgraph Data["Services"]
        GS[("Google Sheets<br/>visitors · inspections · archives")]
        OL["Microsoft Outlook<br/>host notifications"]
    end

    UI -->|X-API-Key| WH
    WH <--> GS
    WH --> OL
    SCH --> GS
    SCH --> OL
```

## Security model

- **Header-key auth** — every webhook requires an `X-API-Key` header validated by an n8n credential
- **CORS lockdown** — webhooks only accept requests from the deployed frontend origin
- **No embedded staff data** — the employee directory is fetched at runtime from a protected endpoint, so it never appears in page source
- **Zero-downtime key rotation** — the frontend tries a primary key and falls back to a secondary key, so keys can be rotated without a single failed check-in

> The `authFetch` helper in `index.html` demonstrates the dual-key rotation pattern.

## Repository contents

```
├── index.html                          ← the full reception app (single file)
├── visitor-management-workflow.json    ← the complete 69-node n8n workflow
├── vercel.json                         ← static hosting + security headers
└── .gitignore
```

## Run it yourself

1. Import `visitor-management-workflow.json` into n8n
2. Connect Google Sheets + Microsoft Outlook credentials, and create a header-auth credential (`X-API-Key`)
3. Create the Google Sheets tabs the workflow reads/writes (visitors, inspections, archives)
4. In `index.html`, set `API_KEY` and replace `YOUR_N8N_INSTANCE` with your n8n host
5. Deploy `index.html` to Vercel (config included) and activate the workflow

---

*Built as a real production system for a manufacturing company. Sanitized for portfolio use — API keys, n8n host, Google Sheet IDs, and the staff directory replaced with placeholders/sample data.*
