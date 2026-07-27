# Decision Log — Monday Founder BI Agent

---

## 1. Key Assumptions

| # | Assumption | Rationale |
|---|-----------|-----------|
| 1 | **All data is queried live from monday.com via GraphQL API** | The workflow calls `api.monday.com/v2` on every chat message. No CSV files are read at runtime — the provided CSVs were imported into monday.com boards during initial setup. The boards are the single source of truth. |
| 2 | **Board detection is dynamic by name** | The agent matches boards containing "Deals" and "Work Orders" (case-insensitive) — no hardcoded board IDs. This makes the workflow portable across monday.com accounts without reconfiguration. |
| 3 | **Currency values are "masked INR"** | The data contains Indian-formatted numbers (e.g., `1,76,169.60`). Parsed to numeric format for computation, but labeled as "masked INR" in outputs per the source data. |
| 4 | **Total pipeline includes ALL valued deals regardless of status** | Initially computed only over open deals, which excluded Powerline's large Won/Lost deals and produced incorrect sector rankings. Fixed: total pipeline is status-agnostic. Open pipeline and weighted pipeline are separate, clearly-defined metrics. |
| 5 | **Missing probability does NOT exclude a deal from pipeline** | A deal without probability still has a value and contributes to total pipeline. Missing probability only affects the weighted pipeline metric. Only deals with null/unparsable values are excluded from financial totals. |
| 6 | **"Completed" work orders require exact match** | "Partial Completed" is a distinct status. The agent matches `toLowerCase() === 'completed'` exactly, preventing inflation of the completed count. |
| 7 | **"Overdue" requires both conditions: past end date AND not done** | A work order is overdue only if its probable end date is in the past AND its execution status is not completed/closed. A finished WO with a past date is not overdue. |

---

## 2. Trade-offs Chosen

### API vs MCP

**Chose: Direct GraphQL API via HTTP Request node.**

| Factor | API (Chosen) | MCP |
|--------|-------------|-----|
| Infrastructure | Single HTTP call, no additional server | Requires running an MCP server alongside n8n |
| Debugging | Request/response visible in n8n execution log | Harder to trace through MCP layer |
| Capability | Full read access via GraphQL | Same read access, but adds bidirectional overhead |
| Maintenance | Zero — standard HTTP node | MCP server needs monitoring, updates |

For a **read-only** agent, the direct API is simpler, more debuggable, and requires no additional services. Trade-off: if monday.com introduces MCP-exclusive features (e.g., real-time streaming), we'd miss them — acceptable for this scope.

### Single Workflow vs Tool-Calling Sub-Workflow

**Chose: Single self-contained workflow.**

Initially built a two-workflow architecture (agent workflow + separate data-tool sub-workflow called via n8n's `toolWorkflow` node). **Problem discovered during testing:** the `toolWorkflow` node returned an empty string to the agent despite the sub-workflow executing correctly and producing valid data — a limitation of n8n's tool observation channel for large JSON payloads.

**Fix:** Consolidated into one workflow where every chat message runs the full pipeline (Fetch → Clean → Compute → Agent). This is simpler, eliminates the payload-size limitation, and ensures the agent always has fresh data. Trade-off: the monday.com API is called on every message (not cached), but for ~500 items this completes in ~2 seconds — well within acceptable UX.

### Data Cleaning: Inclusive vs Aggressive Filtering

**Chose: Inclusive approach — clean and flag, don't drop.**

Early versions dropped rows with *any* quality issue (missing probability, invalid date, no value). This was too aggressive: it excluded valid deals from pipeline totals and produced materially incorrect sector rankings.

**Fix:** Records are excluded from financial totals *only* when the value itself is null/unparsable. Missing probability, invalid dates, or empty text fields generate per-record data-quality flags (caveats) but never remove the record entirely. Trade-off: some percentages may be slightly skewed by low-quality records. Mitigated by surfacing caveat counts to the user on every response.

---

## 3. How I Interpreted "Leadership Updates"

**Interpretation:** The agent should produce a **structured, narrative-ready brief** that a founder can directly copy into a board deck, investor email, or Slack update — not just raw numbers, but contextualized insights with recommended actions.

**Implementation:** When the user says "prepare a leadership update" (or any similar phrasing), the agent generates:

| Section | Content |
|---------|---------|
| **Pipeline** | Total, open, and weighted pipeline values with deal counts |
| **Sectoral Performance** | Ranked sector breakdown, top-performing sector highlighted |
| **Operations** | Completed, open, and overdue work orders with material risk callouts |
| **Cash Position** | Billed vs collected vs receivable, collection rate percentage |
| **Risks & Caveats** | Data quality issues, overdue concentrations, collection gaps |
| **Recommended Focus Areas** | 2–3 specific, actionable priorities based on the data |

This goes beyond "summarize the numbers" — it provides **founder-relevant framing** with context, risk assessment, and clear next steps.

---

## 4. What I'd Do Differently with More Time

| Priority | Area | Improvement |
|----------|------|-------------|
| High | **Cursor-based pagination** | Current GraphQL query fetches up to 500 items per board. For larger boards, implement cursor-based pagination to fetch all pages. |
| High | **Response caching** | Add a 60-second cache layer so rapid follow-up questions don't re-hit the monday.com API. |
| Medium | **Data visualizations** | Embed Chart.js charts (pipeline by sector, collection rate gauge) directly in chat responses. |
| Medium | **Access control** | Add password gate or SSO to the chat endpoint — currently fully public. |
| Medium | **Header-row cleanup** | Some imported CSVs carry literal header strings as data rows (e.g., a deal with status "Deal Status"). Add an explicit filter to drop these artifacts. |
| Low | **Historical trends** | Store weekly metric snapshots to support trend queries like "How has pipeline changed this quarter?" |
| Low | **Write-back to monday.com** | Allow the agent to flag overdue WOs or update deal stages directly on monday.com — currently read-only by design. |
| Low | **Automated test suite** | Build a harness with 20+ known-answer queries to catch metric regressions on every workflow change. |

---

## 5. Validated Results (Live Data, No Mocks)

Tested against real monday.com data (346 deals, 176 work orders) fetched via GraphQL API:

| Metric | Agent Output | Expected | Result |
|--------|-------------|----------|--------|
| Highest pipeline sector | Powerline — ₹81,29,17,217 | Powerline ~₹81.29 Cr | ✅ |
| Open deals | 49 | 49 | ✅ |
| Completed work orders | 117 | 117 | ✅ |
| Collection rate | ~84% | ~84% | ✅ |
| Overdue work orders | 46 | 46 | ✅ |
| API failure handling | Clear error, no fake data | Graceful degradation | ✅ |

**Bug found & fixed:** The original Compute Metrics node calculated total pipeline using only open deals, which dropped Powerline's Won/Lost deals and incorrectly surfaced Tender as the top sector. Root cause identified, fixed, and validated.
