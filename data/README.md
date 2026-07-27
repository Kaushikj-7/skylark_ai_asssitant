# monday.com Board Setup (One-Time)

> **There are no CSV files to drop here.** All data lives on your monday.com boards and is fetched live via the monday.com GraphQL API.

## How It Works

```
monday.com boards ──── GraphQL API ────▸ n8n Workflow ────▸ Chat Response
  (Deals + WOs)      api.monday.com/v2    (fetch, clean,    (user sees
                                           compute, answer)  insights)
```

The n8n workflow connects directly to `https://api.monday.com/v2` using your monday.com API token. On **every chat message**, it:

1. Fetches all boards + items via a single GraphQL query
2. Detects "Deals" and "Work Orders" boards by name
3. Extracts all column values, cleans messy data, computes metrics
4. Feeds the results to the GPT agent for a conversational answer

## Required Boards

Your monday.com account must have these two boards:

| Board Name | Contents | How to Populate |
|-----------|----------|-----------------|
| **Deals** | Sales pipeline data (deal values, sectors, stages, probabilities) | Import the provided `Deals.csv` during initial monday.com setup, or add data manually |
| **Work Orders** | Project execution & billing (billing, collections, execution status) | Import the provided `Work_Orders.csv` during initial monday.com setup, or add data manually |

## Board Setup Steps

1. Go to [monday.com](https://monday.com) → **Add Board** → Name it **"Deals"**
2. Import your deals data (CSV import, manual entry, or Google Sheets integration — your choice)
3. **Add Board** → Name it **"Work Orders"**
4. Import your work order data
5. The agent auto-detects boards by name — **no column mapping or ID configuration needed**

## Getting Your API Token

1. Click your **Profile Picture** (bottom-left in monday.com)
2. Go to **Developers** → **My Access Tokens**
3. Copy the token → Paste into the n8n Monday Fetch node's credential

## Important Notes

- Board names must contain **"Deals"** and **"Work Orders"** (case-insensitive)
- The agent handles messy real-world data — nulls, mixed date formats, inconsistent text are all cleaned automatically
- If boards are missing or empty, the agent tells the user clearly instead of inventing data
- Data is fetched **live on every message** — any updates you make to the monday.com boards are reflected immediately
