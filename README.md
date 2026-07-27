# Skylark AI Assistant — Monday Founder BI Agent

> A conversational AI agent that answers founder-level business intelligence queries by integrating with monday.com boards containing **Work Orders** and **Deals** data.

**Live Hosted Prototype:** [https://leaerningbot123.app.n8n.cloud/webhook/bb0880d0-805d-4dc4-87d0-b8a4df9d09e2/chat](https://leaerningbot123.app.n8n.cloud/webhook/bb0880d0-805d-4dc4-87d0-b8a4df9d09e2/chat)

**Custom Chat UI (GitHub Pages):** Host `public/index.html` for a polished interface.

---

## Architecture Overview

### Workflow Screenshot (n8n Editor)

![n8n Workflow](docs/workflow-screenshot.png)

### How Data Flows — End to End

```
┌──────────────┐        ┌──────────────┐        ┌───────────────────┐
│  monday.com  │  API   │   n8n Cloud  │  Chat  │    End User       │
│  (Deals +    │◀──────▸│  Workflow     │◀──────▸│  (Browser /       │
│  Work Orders │  live  │  (7 nodes)   │        │   Custom UI)      │
│  boards)     │ GraphQL│              │        │                   │
└──────────────┘        └──────────────┘        └───────────────────┘
```

**Important:** There are no CSV files to upload or manage. All data lives on your **monday.com boards** and is fetched **live via the monday.com GraphQL API** on every chat message. The n8n workflow connects directly to `https://api.monday.com/v2` using your monday.com API token — no Google Sheets, no file imports at runtime.

### Single Workflow — 7 Nodes

```
Chat → Monday Fetch (live GraphQL) → Clean & Preprocess → Compute Metrics → BI Agent (GPT + Memory)
                │ error
                ▼
          API Error Return ─────────────────────────────────▸ Compute Metrics → BI Agent
```

| # | Node | Type | Purpose |
|---|------|------|---------|
| 1 | **Chat** | Chat Trigger | Public webhook — user types queries here |
| 2 | **Monday Fetch** | HTTP Request | `POST https://api.monday.com/v2` — live GraphQL query that fetches all boards + items dynamically |
| 3 | **Clean & Preprocess** | Code | Board detection by name, column normalization, currency/date parsing, sector/status standardization, data-quality flagging |
| 4 | **Compute Metrics** | Code | Pipeline totals (total/open/weighted), sector & stage aggregation, deal counts, WO status, billing/collections/receivable, overdue detection |
| 5 | **BI Agent** | LangChain Agent | GPT-powered conversational agent — interprets questions, references live metrics JSON, produces insights with caveats |
| 6 | **GPT Model** | OpenAI Chat Model | LLM powering the agent (gpt-5-mini) |
| 7 | **Conversation Memory** | Buffer Window | 12-turn sliding window for multi-turn conversations |
| — | **API Error Return** | Code | Graceful error handling — credential/API failures become explanations, not fake numbers |

### Data Flow (Every Message)

1. User sends a question via the chat interface
2. **Monday Fetch** runs a live GraphQL query against `api.monday.com/v2` (dynamic, never hardcoded)
3. **Clean & Preprocess** detects "Deals" and "Work Orders" boards by name, then:
   - Parses currency strings (`"1,76,169.60"` → `176169.6`)
   - Normalizes dates (handles `DD/MM/YYYY`, `MM-DD-YYYY`, ISO, and flags invalid ones)
   - Standardizes sectors (`powerline` → `Powerline`, `renewable` → `Renewables`)
   - Standardizes statuses (`on hold` → `On Hold`, `dead` → `Lost`)
   - Converts probability labels (`High` → `0.9`, `Medium` → `0.5`)
   - Flags per-record data-quality issues
4. **Compute Metrics** aggregates across all deals/WOs:
   - **Total pipeline** = all deals with a value (any status) — never filtered by open/won/lost
   - **Weighted pipeline** = value × probability (separate metric)
   - **Open pipeline** = only open/on-hold deals
   - Sector & stage breakdowns, top deals by value
   - Completed/open/overdue work orders (exact "Completed" match)
   - Billing, collections, receivables, collection rate %
5. **BI Agent** receives the full metrics JSON + user question, produces a conversational answer with context, insights, and data-quality caveats

---

## Data Source — monday.com (Live API)

> **No CSV files are used at runtime.** The agent queries monday.com directly.

The data originates from two monday.com boards:

| Board | Contents | Example Columns |
|-------|----------|-----------------|
| **Deals** | Sales pipeline data | Deal Name, Masked Deal Value, Sector/Service, Deal Stage, Deal Status, Closure Probability, Tentative Close Date |
| **Work Orders** | Project execution & billing | Deal Name, Sector, Execution Status, WO Status, Billed Value, Collected Amount, Amount Receivable, Probable End Date |

### How Data Gets Into monday.com

The sample data (provided as CSVs for the assessment) was imported into monday.com boards during initial setup. Once imported, the **boards are the single source of truth**. The workflow:

1. **Never reads CSV files** — it connects to `api.monday.com/v2` via GraphQL
2. **Dynamically detects boards** by name pattern (looks for boards containing "Deals" and "Work Orders")
3. **Fetches all items + column values** in a single API call per message
4. **Handles messy data** — the real-world data has nulls, inconsistent dates, mixed text formatting, and Indian currency notation. All cleaned in the preprocessing step.

### monday.com Board Setup (One-Time)

If setting up from scratch:

1. Log in to [monday.com](https://monday.com)
2. Create a board named **"Deals"** — add your deals data (import from CSV, enter manually, or connect via Google Sheets integration)
3. Create a board named **"Work Orders"** — add your work order data
4. The agent auto-detects boards by name — no column mapping or configuration needed
5. Get your API token: **Profile Picture → Developers → My Access Tokens**

---

## Setup Instructions

### Prerequisites

- An [n8n](https://n8n.io) instance (Cloud or self-hosted)
- A [monday.com](https://monday.com) account with API access
- An OpenAI API key (or n8n's built-in free credits)

### Step 1: Import the Workflow into n8n

1. Open your n8n instance
2. Go to **Workflows → Import from File**
3. Select `workflow/monday-founder-bi-agent.json`
4. The workflow will appear with all 7 nodes pre-wired

### Step 2: Configure Credentials

You need two credentials:

| Credential | Where to Get It | Node |
|-----------|----------------|------|
| **Monday.com API** | monday.com → Profile → Developers → My Access Tokens | Monday Fetch |
| **OpenAI API** | platform.openai.com → API Keys | GPT Model |

1. Click the **Monday Fetch** node → Under "Credential for Monday.com API" → Create new → Paste your monday.com API token
2. Click the **GPT Model** node → Under "Credential for OpenAI API" → Create new → Paste your OpenAI API key
3. (Or use n8n Cloud's built-in free OpenAI credits if available)

### Step 3: Verify Board Names

The agent dynamically detects your boards by name. Ensure your monday.com account has:
- A board with **"Deals"** in the name (e.g., "Deals", "Sales Deals", "Deals Board")
- A board with **"Work Orders"** in the name (e.g., "Work Orders", "Project Work Orders")

If boards are missing, the agent will tell the user what it found and what's missing — it never invents data.

### Step 4: Activate & Get the Chat Link

1. Toggle the workflow to **Active** (top-right switch)
2. Your hosted chat is immediately available at:
   ```
   https://<your-n8n-instance>/webhook/<webhook-id>/chat
   ```
3. Open the URL in any browser — no login required (public chat)

### Step 5 (Optional): Host the Custom Chat UI

The `public/index.html` file provides a polished chat interface with:
- Dark-mode gradient design with live-status indicator
- Suggested-question chips for quick starts
- Markdown rendering (bold, bullets, headings)
- Typing animation and auto-growing input
- Session memory across messages

To host it:
1. Edit `public/index.html` — find `WEBHOOK_URL` and set it to your n8n chat webhook URL
2. Deploy via **GitHub Pages**: Settings → Pages → Source: main branch → `/public` folder
3. Or deploy to Netlify/Vercel by pointing to the `public/` directory

---

## Keeping the Agent Online 24/7

The n8n Chat Trigger webhook is **always-on** once the workflow is activated:

| Setup | Always-On? | Action Needed |
|-------|-----------|---------------|
| **n8n Cloud** | ✅ Yes | None — cloud instances run 24/7 |
| **Self-hosted (Docker/PM2)** | ✅ Yes | Ensure the n8n process runs as a system service |
| **Self-hosted (manual)** | ⚠️ No | Use `pm2`, `systemd`, or Docker to keep n8n running |

> **Key point:** The n8n editor tab can be closed. The webhook stays active as long as the n8n server process is running and the workflow is toggled to Active.

---

## Sample Queries

Try these in the chat:

| Query | What It Tests |
|-------|--------------|
| *"Which sector has the highest total pipeline value?"* | Sector aggregation (expects: Powerline ~₹81.29 Cr) |
| *"How many open deals and completed work orders?"* | Cross-board status counting (expects: 49 open deals, 117 completed WOs) |
| *"What's our collection rate?"* | Financial metrics (expects: ~84%) |
| *"Prepare a leadership update"* | Structured multi-section brief with all KPIs |
| *"Show me the top 5 deals by value"* | Top-N deal listing |
| *"Any overdue work orders?"* | Operational risk flagging with samples |
| *"What about Railways sector?"* | Sector-specific deep dive |

---

## Core Capabilities

### ✅ monday.com Integration (Live API, No CSV)
- Live GraphQL API calls to `api.monday.com/v2` on every message
- Dynamic board detection by name (no hardcoded board IDs)
- Handles authentication via n8n credential system
- **No CSV files, no Google Sheets, no file imports at runtime** — purely API-driven

### ✅ Data Resilience
- Missing/null values → excluded from calculations, counted as caveats
- Inconsistent dates (`DD/MM/YYYY`, `MM-DD-YY`, ISO) → normalized or flagged
- Mixed text formats (`powerline`, `Powerline`, `POWERLINE`) → standardized
- Currency strings with Indian formatting (`1,76,169.60`) → parsed correctly
- Header-row artifacts and whitespace → trimmed
- Per-record data-quality flags propagated as caveats to the user

### ✅ Query Understanding
- Natural language interpretation of founder-level business questions
- Multi-turn conversation memory (12-turn sliding window)
- Clarifying questions when queries are genuinely ambiguous
- Cross-board queries (e.g., "pipeline vs collections")

### ✅ Business Intelligence
- Pipeline metrics: total, open, weighted, by sector, by stage
- Financial metrics: billed, collected, receivable, collection rate
- Operational metrics: completed/open/overdue WOs, execution status breakdown
- Top deals, sector comparisons, risk flagging
- Context and insight — not just raw numbers

### ✅ Leadership Update Preparation
- Structured brief format: Pipeline → Sectoral Performance → Operations → Cash → Risks & Caveats → Recommended Focus Areas
- Ready to copy into board presentations or Slack updates

### ✅ Error Handling
- API failures → clear explanation, no fabricated numbers
- Missing boards → setup instructions
- Empty boards → explicit notification
- Invalid credentials → actionable error message

---

## Repository Structure

```
skylark_ai_assistant/
├── README.md                                    ← You are here
├── DECISION_LOG.md                              ← Assumptions, trade-offs, design decisions
├── .gitignore                                   ← Standard ignores
├── workflow/
│   └── monday-founder-bi-agent.json             ← Importable n8n workflow (credentials redacted)
├── public/
│   └── index.html                               ← Custom chat UI (GitHub Pages / Netlify ready)
├── docs/
│   └── workflow-screenshot.png                  ← n8n workflow visual (see Architecture section)
└── Monday Founder BI Agent.json                 ← Original workflow export from n8n
```

---

## Tech Stack

| Component | Choice | Justification |
|-----------|--------|---------------|
| **Orchestration** | n8n (Cloud) | Visual workflow builder with built-in Chat Trigger, LangChain agent nodes, credential management, and free hosting |
| **LLM** | GPT-5-mini via OpenAI API | Strong reasoning at low cost; n8n provides free credits |
| **Data Source** | monday.com GraphQL API (live) | Direct API call on every message — no CSV, no caching, no Google Sheets. Simpler and more reliable than MCP for read-only board queries |
| **Chat UI** | n8n built-in + custom HTML/CSS/JS | Built-in for zero-setup access; custom UI for a polished experience |
| **Hosting** | n8n Cloud (workflow) + GitHub Pages (UI) | Both free-tier, always-on, no infrastructure to manage |

---

## License

This project was built for the Skylark AI Assistant assessment. All code is provided as-is.
