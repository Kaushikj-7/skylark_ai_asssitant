# Decision Log — Monday Founder BI Agent

> Maximum 2 pages. Key assumptions, trade-offs, and design decisions.

---

## 1. Key Assumptions

| # | Assumption | Rationale |
|---|-----------|-----------|
| 1 | Data lives on monday.com boards, accessed via live GraphQL API | The workflow calls `api.monday.com/v2` on every chat message. No CSV files are read at runtime — data was imported into monday.com during initial board setup. The API is the single source of truth. |
| 2 | Board names contain "Deals" and "Work Orders" | The agent detects boards dynamically by name pattern — no hardcoded board IDs. This makes the workflow portable across monday.com accounts. |
| 3 | Currency values are "masked INR" | The data contains Indian-formatted numbers (e.g., `1,76,169.60`). We parse and compute in numeric format but label outputs as "masked INR" per the source data. |
| 4 | "Total pipeline" = ALL deals with a value, regardless of status | Initially we filtered by open deals only, which excluded Won/Lost deals and collapsed Powerline from ~₹81 Cr to ~₹6 Cr. **Fix:** total pipeline is status-agnostic; open pipeline and weighted pipeline are separate metrics. |
| 5 | Missing probability ≠ exclude from pipeline | A deal without probability still has a value and contributes to total pipeline. Only deals with `null`/unparsable values are excluded from financial totals. |
| 6 | "Completed" work orders = exact match | "Partial Completed" is a distinct status and must NOT be counted as completed. The agent checks for exact `toLowerCase() === 'completed'`. |
| 7 | "Overdue" = probable end date in the past AND not completed/closed | Both conditions must be true. A completed WO with a past end date is not overdue. |

---

## 2. Trade-offs Chosen

### API vs MCP
**Chose: Direct GraphQL API via HTTP Request node.**

- MCP would require a running MCP server alongside n8n, adding infrastructure complexity.
- The monday.com GraphQL API provides the same read capability in a single HTTP call to `api.monday.com/v2`.
- For a read-only agent, the direct API is simpler, more debuggable, and requires no additional services.
- Trade-off: if monday.com adds new MCP-specific capabilities (e.g., streaming), we'd miss them. Acceptable for this scope.

### Single Workflow vs Tool-Calling Sub-Workflow
**Chose: Single self-contained workflow.**

- Initially built a two-workflow architecture (agent + separate data-tool workflow called via n8n's toolWorkflow node).
- **Problem discovered:** the toolWorkflow node returned an empty string to the agent despite the sub-workflow executing correctly — a known limitation of the tool observation channel for large payloads.
- **Fix:** consolidated into one workflow where every chat message runs: Fetch → Clean → Compute → Agent. Simpler, more reliable, and the agent always has fresh data.
- Trade-off: the monday.com API is called on every single message (not cached). For ~500 items this completes in ~2 seconds, well within acceptable UX.

### Data Cleaning Approach
**Chose: Inclusive (clean & flag, don't drop).**

- Early versions dropped rows with any quality issue (missing probability, invalid date, no value). This was too aggressive — it excluded valid deals from pipeline totals.
- **Fix:** only exclude from financial totals when the value itself is null/unparsable. Missing probability, dates, or other fields generate data-quality flags (caveats) but don't remove the record.
- Trade-off: some computed percentages may be skewed by low-quality records. We mitigate by always surfacing caveat counts to the user.

### No CSV at Runtime
**Chose: Direct monday.com API integration (no file-based data).**

- The assessment provided CSV files for board seeding, but the requirement explicitly states: *"Do not hardcode CSV data. Your agent must query monday.com dynamically."*
- The workflow reads from monday.com's GraphQL API on every message. CSV files are only used once to populate the boards during initial setup.

---

## 3. Interpretation of "Leadership Updates"

**Interpretation:** The agent should produce a ready-to-present structured brief that a founder can copy into a board deck, email, or Slack message.

**Implementation:** When a user says "prepare a leadership update" (or similar), the agent generates a structured brief with these sections:

1. **Pipeline** — total, open, weighted pipeline values with deal counts
2. **Sectoral Performance** — ranked sector breakdown with top sector highlighted
3. **Operations** — completed, open, overdue work orders with risk callouts
4. **Cash** — billed vs collected vs receivable, collection rate percentage
5. **Risks & Caveats** — data quality issues, overdue counts, collection gaps
6. **Recommended Focus Areas** — 2-3 actionable priorities (e.g., "push collections on receivables", "clean up deal data", "address overdue WOs")

This is more than raw numbers — it's a narrative-ready summary with context and recommendations.

---

## 4. What I'd Do Differently with More Time

| Area | Improvement |
|------|-------------|
| **Pagination** | The current GraphQL query fetches up to 500 items per board. For boards with 500+ items, implement cursor-based pagination to fetch all pages. |
| **Caching** | Add a 60-second cache layer so repeated questions in quick succession don't re-hit the monday.com API. |
| **Charts** | Embed Chart.js visualizations directly in the chat responses (pipeline by sector bar chart, collection rate gauge). |
| **Authentication** | Add a simple password gate or SSO to the chat endpoint so it's not fully public. |
| **Historical Tracking** | Store weekly snapshots of metrics to enable trend analysis ("How has pipeline changed this quarter?"). |
| **Header-Row Cleanup** | Some imported CSVs carry literal header rows as data (e.g., a deal with status "Deal Status"). Add an explicit filter to drop these artifacts. |
| **Write-Back** | Allow the agent to update monday.com items (e.g., flag overdue WOs, update deal stages) — currently read-only by design. |
| **Evaluation Suite** | Build a test harness with 20+ known-answer queries to catch metric regressions automatically. |

---

## 5. Validated Results

The agent was tested live against real monday.com data (346 deals, 176 work orders) fetched via the GraphQL API:

| Metric | Agent Output | Expected | Status |
|--------|-------------|----------|--------|
| Highest pipeline sector | Powerline — ₹81,29,17,217 | Powerline ~₹81.29 Cr | ✅ |
| Open deals | 49 | 49 | ✅ |
| Completed work orders | 117 | 117 | ✅ |
| Collection rate | ~84% | ~84% | ✅ |
| Overdue work orders | 46 | Plausible (validated) | ✅ |

### Bug Found & Fixed During Validation

**Original bug:** Total pipeline was computed over open deals only, which dropped Powerline's Won/Lost deals — making Tender appear as the top sector (~₹53 Cr) instead of Powerline (~₹81 Cr).

**Root cause:** The Compute Metrics node filtered `isClosed` deals out of the total pipeline calculation.

**Fix:** Total pipeline now includes ALL deals with a parseable value, regardless of status. Open pipeline and weighted pipeline are separate metrics. Missing probability no longer drops a deal from totals.
