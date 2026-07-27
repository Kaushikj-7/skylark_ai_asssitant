# Skylark AI Assistant — Monday Founder BI Agent

A conversational AI agent that answers **founder-level business intelligence queries** by dynamically integrating with monday.com boards containing Work Orders and Deals data. Built on n8n with GPT-5-mini, deployed as a hosted chat interface accessible without local setup.

---

## Table of Contents

- [Live Demo](#live-demo)
- [Architecture Overview](#architecture-overview)
- [How the Agent Works](#how-the-agent-works)
- [monday.com Configuration](#mondaycom-configuration)
- [n8n Workflow Setup](#n8n-workflow-setup)
- [Conversational Interface](#conversational-interface)
- [Data Resilience & Error Handling](#data-resilience--error-handling)
- [Tech Stack & Justification](#tech-stack--justification)
- [Repository Structure](#repository-structure)
- [Validated Results](#validated-results)
- [Keeping the Agent Online 24/7](#keeping-the-agent-online-247)

---

## Live Demo

| Access Method | Link |
|--------------|------|
| **Hosted Prototype (n8n)** | [https://leaerningbot123.app.n8n.cloud/webhook/bb0880d0-805d-4dc4-87d0-b8a4df9d09e2/chat](https://leaerningbot123.app.n8n.cloud/webhook/bb0880d0-805d-4dc4-87d0-b8a4df9d09e2/chat) |
| **Custom Chat UI** | Host `public/index.html` via GitHub Pages, Netlify, or Vercel |

> The hosted prototype is **testable without any local setup** — open the link in any browser and start asking questions.

---

## Architecture Overview

### Workflow Diagram (n8n Editor)

![n8n Workflow](docs/workflow-screenshot.png)

### System Architecture

```
┌────────────────────────────────────────────────────────────────────────────┐
│                        n8n Cloud (Always-On)                               │
│                                                                            │
│  ┌──────────┐    ┌──────────────┐    ┌────────────────┐    ┌────────────┐ │
│  │   Chat   │───▸│ Monday Fetch │───▸│   Clean &      │───▸│  Compute   │ │
│  │ Trigger  │    │  (GraphQL)   │    │  Preprocess    │    │  Metrics   │ │
│  └──────────┘    └──────┬───────┘    └────────────────┘    └─────┬──────┘ │
│       ▲                 │ error                                  │        │
│       │                 ▼                                        ▼        │
│   User Chat       ┌────────────┐                          ┌──────────┐   │
│   (Browser)       │ API Error  │─────────────────────────▸│ BI Agent │   │
│                   │  Return    │                          │(GPT+Mem) │   │
│                   └────────────┘                          └──────────┘   │
│                                                             ▲    ▲       │
│                                                       ┌─────┘    │       │
│  ┌────────────────┐                             ┌─────┴───┐  ┌──┴─────┐ │
│  │  monday.com    │◀── GraphQL API ────────────▸│GPT Model│  │ Memory │ │
│  │  (Deals + WO   │   api.monday.com/v2         └─────────┘  └────────┘ │
│  │   boards)      │                                                      │
│  └────────────────┘                                                      │
└────────────────────────────────────────────────────────────────────────────┘
```

### Node Breakdown (Single Workflow — 7 Nodes)

| Node | Type | Role |
|------|------|------|
| **Chat** | Chat Trigger (webhook) | Public endpoint — users type natural language queries here |
| **Monday Fetch** | HTTP Request | `POST https://api.monday.com/v2` — live GraphQL query fetching all boards + items dynamically on every message |
| **Clean & Preprocess** | Code | Detects boards by name, normalizes columns, parses currencies/dates, standardizes sectors/statuses, flags data-quality issues per record |
| **Compute Metrics** | Code | Aggregates pipeline (total/open/weighted), sector & stage breakdowns, deal counts, WO statuses, billing/collections/receivable, overdue detection |
| **BI Agent** | LangChain Agent | GPT-powered conversational agent — interprets founder questions, references the live metrics JSON, produces insights with caveats |
| **GPT Model** | OpenAI Chat Model | LLM backbone (gpt-5-mini) |
| **Conversation Memory** | Buffer Window | 12-turn sliding window for multi-turn context |
| **API Error Return** | Code | Graceful error handler — API/credential failures become clear explanations, never fake numbers |

---

## How the Agent Works

### Data Flow (Executed on Every Chat Message)

```
User asks a question
        │
        ▼
   ┌─────────────────────────────────────────────────────────────┐
   │ 1. Monday Fetch — Live GraphQL call to api.monday.com/v2   │
   │    Fetches ALL boards, items, and column values             │
   │    (no hardcoded data, no CSV, no caching)                  │
   ├─────────────────────────────────────────────────────────────┤
   │ 2. Clean & Preprocess                                      │
   │    • Detects "Deals" and "Work Orders" boards by name      │
   │    • Parses Indian currency: "1,76,169.60" → 176169.6     │
   │    • Normalizes dates: DD/MM/YYYY, MM-DD-YY, ISO           │
   │    • Standardizes: powerline → Powerline, on hold → On Hold│
   │    • Converts probability: High → 0.9, Medium → 0.5       │
   │    • Flags per-record data-quality issues                   │
   ├─────────────────────────────────────────────────────────────┤
   │ 3. Compute Metrics                                         │
   │    • Total pipeline (all valued deals, any status)          │
   │    • Open pipeline (Open/On-Hold only)                     │
   │    • Weighted pipeline (value × probability)               │
   │    • Sector & stage aggregations                            │
   │    • Completed/open/overdue work orders                     │
   │    • Billing, collections, receivable, collection rate %    │
   ├─────────────────────────────────────────────────────────────┤
   │ 4. BI Agent (GPT + Memory)                                 │
   │    • Receives full metrics JSON + user question             │
   │    • Interprets founder-level business intent               │
   │    • Produces conversational answer with context            │
   │    • Surfaces data-quality caveats                          │
   │    • Asks clarifying questions only when truly ambiguous    │
   └─────────────────────────────────────────────────────────────┘
        │
        ▼
   Conversational answer with insights, caveats, and recommendations
```

---

## monday.com Configuration

### Data Source

> **There are no CSV files used at runtime.** All data lives on monday.com boards and is queried live via the monday.com GraphQL API (`api.monday.com/v2`) on every chat message.

The sample data (provided as CSVs for the assessment) was imported into monday.com during initial board setup. Once imported, the **monday.com boards are the single source of truth**.

### Required Boards

| Board Name | Purpose | Key Columns |
|-----------|---------|-------------|
| **Deals** | Sales pipeline data | Deal Name, Masked Deal Value, Sector/Service, Deal Stage, Deal Status, Closure Probability, Tentative Close Date |
| **Work Orders** | Project execution & billing | Deal Name, Sector, Execution Status, WO Status, Billed Value (INR), Collected Amount, Amount Receivable, Probable End Date |

### Board Setup Steps

1. **Log in** to [monday.com](https://monday.com)
2. **Create a board** named **"Deals"** — import your deals data (CSV import during setup, manual entry, or Google Sheets integration)
3. **Create a board** named **"Work Orders"** — import your work order data
4. Board names must contain "Deals" and "Work Orders" (case-insensitive) — the agent detects them **dynamically by name**, no hardcoded IDs
5. **Get your API token:** Profile Picture → Developers → My Access Tokens

> **Note:** Any updates you make to the monday.com boards are reflected immediately — the agent fetches live data on every message.

---

## n8n Workflow Setup

### Prerequisites

- An [n8n](https://n8n.io) instance (Cloud recommended, or self-hosted)
- A monday.com API token ([how to get it](https://support.monday.com/hc/en-us/articles/360005144659-Does-monday-com-have-an-API-))
- An OpenAI API key, or use n8n Cloud's built-in free credits

### Step 1 — Import the Workflow

1. Open your n8n instance → **Workflows → Import from File**
2. Select `workflow/monday-founder-bi-agent.json`
3. All 7 nodes appear pre-wired — no manual connections needed

### Step 2 — Configure Credentials

| Credential | Node | Where to Get It |
|-----------|------|-----------------|
| **Monday.com API** | Monday Fetch | monday.com → Profile → Developers → My Access Tokens |
| **OpenAI API** | GPT Model | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) (or n8n's free credits) |

1. Click **Monday Fetch** node → Credential for Monday.com API → **Create New** → paste your API token
2. Click **GPT Model** node → Credential for OpenAI API → **Create New** → paste your API key

### Step 3 — Activate

1. Toggle the workflow to **Active** (top-right switch)
2. The hosted chat is immediately live at:
   ```
   https://<your-n8n-instance>/webhook/<webhook-id>/chat
   ```
3. Open in any browser — no login required

### Step 4 (Optional) — Custom Chat UI

Host `public/index.html` for a polished interface with dark-mode design, suggested-question chips, markdown rendering, and typing animation:

1. Edit `WEBHOOK_URL` in `public/index.html` to point to your chat webhook
2. Deploy via **GitHub Pages** (Settings → Pages → Source: main branch, `/public` folder), Netlify, or Vercel

---

## Conversational Interface

The user interacts with the agent **conversationally** through a chat interface. The agent handles:

### Natural Language Understanding
- Interprets founder-level business questions without requiring specific syntax
- Supports follow-up questions using 12-turn conversation memory
- Asks clarifying questions only when the request is genuinely ambiguous

### Sample Queries & Expected Responses

| Query | What It Tests | Expected Answer |
|-------|--------------|-----------------|
| *"Which sector has the highest total pipeline value?"* | Sector aggregation across all deal statuses | Powerline — ~₹81.29 Cr |
| *"How many open deals and completed work orders?"* | Cross-board status counting | 49 open deals, 117 completed WOs |
| *"What's our collection rate?"* | Financial metrics computation | ~84% |
| *"Prepare a leadership update"* | Structured multi-section brief generation | Pipeline, Sectors, Operations, Cash, Risks, Recommendations |
| *"Show me the top 5 deals by value"* | Top-N deal listing | Ranked list with sectors and values |
| *"Any overdue work orders?"* | Operational risk detection | Count + samples with end dates and sectors |
| *"How does Railways compare to Mining?"* | Sector-specific comparison | Side-by-side pipeline, deal counts, WO metrics |

### Leadership Update Feature

When the user asks to **"prepare a leadership update"**, the agent generates a structured, narrative-ready brief:

1. **Pipeline Overview** — total, open, and weighted pipeline with deal counts
2. **Sectoral Performance** — ranked sector breakdown, top sector highlighted
3. **Operations** — completed, open, and overdue work orders with risk callouts
4. **Cash Position** — billed vs collected vs receivable, collection rate %
5. **Risks & Caveats** — data quality issues, overdue counts, collection gaps
6. **Recommended Focus Areas** — 2–3 actionable priorities

This is designed to be **copy-paste ready** for board decks, emails, or Slack updates.

---

## Data Resilience & Error Handling

### Messy Data Handling

The real-world data contains nulls, inconsistent formats, and mixed naming. The agent handles all of it:

| Data Issue | How It's Handled |
|-----------|-----------------|
| Missing/null deal values | Excluded from pipeline totals, counted as caveat, record still kept for status counts |
| Missing probability | Does NOT exclude deal from total pipeline — only affects weighted pipeline |
| Invalid dates (`"not-a-date"`, mixed formats) | Flagged as data-quality issue, normalized where parseable |
| Inconsistent text (`powerline`, `Powerline`, `POWERLINE`) | Standardized to canonical form |
| Indian currency formatting (`1,76,169.60`) | Parsed correctly to numeric value |
| Header-row artifacts (e.g., status = `"Deal Status"`) | Flagged as data-quality issue in caveats |
| Whitespace and trimming issues | All text values trimmed |

### Error Handling

| Error Scenario | Agent Behavior |
|---------------|----------------|
| monday.com API returns HTTP 401/403 | Explains: "API credential is missing or invalid" — no fake numbers |
| monday.com API timeout/5xx | Explains the API error clearly, suggests retry |
| Boards not found | Lists what boards were found, explains what's missing |
| Boards empty | Reports "Both boards are empty. No items to analyze." |
| Partial data (one board has data, other doesn't) | Reports on available data, notes the missing board |

### Data Quality Transparency

Every response includes relevant **caveats** from the data — for example:
- *"272 of 346 deals have data-quality issues (missing values/probability or invalid dates)"*
- *"181 deals have no deal value and are excluded from pipeline totals"*

The agent **never invents numbers** when data is missing or an API call fails.

---

## Tech Stack & Justification

| Component | Choice | Why |
|-----------|--------|-----|
| **Orchestration** | n8n Cloud | Visual workflow builder with built-in Chat Trigger, LangChain agent nodes, credential management, webhook hosting, and free tier. Eliminates the need for a custom backend server. |
| **LLM** | GPT-5-mini (OpenAI) | Strong reasoning and instruction-following at low cost. n8n Cloud provides free credits. Sufficient for structured metric interpretation without over-provisioning. |
| **Data Integration** | monday.com GraphQL API (direct) | Single HTTP call to `api.monday.com/v2` fetches all boards + items. Chosen over MCP because: (1) no additional server needed, (2) simpler to debug, (3) read-only use case doesn't benefit from MCP's bidirectional capabilities. |
| **Chat UI** | n8n built-in + custom HTML/CSS/JS | Built-in chat provides instant zero-setup access. Custom UI (`public/index.html`) adds polish: dark mode, suggested questions, markdown rendering, typing indicators. |
| **Hosting** | n8n Cloud (agent) + GitHub Pages (UI) | Both free-tier, always-on, zero-infrastructure. The n8n webhook is live 24/7 without keeping any tab open. |
| **Memory** | Buffer Window (12 turns) | Lightweight sliding-window memory — sufficient for multi-turn founder conversations without token bloat. |

> Full trade-off analysis (API vs MCP, single vs multi-workflow, data cleaning approach) is in [DECISION_LOG.md](DECISION_LOG.md).

---

## Repository Structure

```
skylark_ai_assistant/
│
├── README.md                                ← Architecture overview, setup instructions, technical details
├── DECISION_LOG.md                          ← Key assumptions, trade-offs, leadership update interpretation
├── .gitignore
│
├── workflow/
│   └── monday-founder-bi-agent.json         ← Importable n8n workflow (credentials redacted for portability)
│
├── public/
│   └── index.html                           ← Custom chat UI (dark mode, chips, markdown, typing animation)
│
├── docs/
│   └── workflow-screenshot.png              ← n8n workflow visual diagram
│
├── data/
│   └── README.md                            ← monday.com board setup guide (no CSV files — data is API-driven)
│
└── Monday Founder BI Agent.json             ← Original n8n workflow export
```

### Deliverables Checklist

| Deliverable | Status | Location |
|------------|--------|----------|
| **Hosted Prototype** — working agent testable without local setup | ✅ | [Live Link](https://leaerningbot123.app.n8n.cloud/webhook/bb0880d0-805d-4dc4-87d0-b8a4df9d09e2/chat) |
| **Decision Log** — assumptions, trade-offs, leadership interpretation | ✅ | [DECISION_LOG.md](DECISION_LOG.md) |
| **Source Code** — with README and architecture overview | ✅ | This repository |
| **monday.com configuration instructions** | ✅ | [monday.com Configuration](#mondaycom-configuration) section above |
| **Conversational interface** | ✅ | Chat Trigger + Custom UI |
| **monday.com integration (API)** | ✅ | Live GraphQL, dynamic board detection |
| **Error handling** | ✅ | Graceful handling of all failure modes |
| **Tech stack justification** | ✅ | [Tech Stack & Justification](#tech-stack--justification) + [DECISION_LOG.md](DECISION_LOG.md) |

---

## Validated Results

Tested live against real monday.com data (346 deals, 176 work orders) via the GraphQL API — **no mocks, no hardcoded data:**

| Metric | Agent Output | Expected | Status |
|--------|-------------|----------|--------|
| Highest pipeline sector | Powerline — ₹81,29,17,217 | Powerline ~₹81.29 Cr | ✅ Correct |
| Open deals | 49 | 49 | ✅ Correct |
| Completed work orders | 117 | 117 | ✅ Correct |
| Collection rate | ~84% | ~84% | ✅ Correct |
| Overdue work orders | 46 | 46 (validated) | ✅ Correct |
| API failure handling | Clear error message, no fake numbers | Graceful degradation | ✅ Correct |

---

## Keeping the Agent Online 24/7

| Deployment | Always-On? | Notes |
|-----------|-----------|-------|
| **n8n Cloud** | ✅ Yes | Cloud instances run 24/7. Close the editor tab — the webhook stays live. |
| **Self-hosted (Docker / PM2)** | ✅ Yes | Ensure n8n runs as a system service |
| **Self-hosted (manual)** | ⚠️ Needs setup | Use `pm2 start n8n`, `systemd`, or Docker Compose to keep the process alive |

The webhook URL is active as long as:
1. The n8n server process is running
2. The workflow is toggled to **Active**

No browser tab needs to remain open.

---

## License

Built for the Skylark AI Assistant assessment. All code is provided as-is.
