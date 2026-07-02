# Runtime integrations — Realee Lead Desk

> **Forge canonical runtime:** `.forge/knowledge/forge-ops/realee-lead-desk-runtime.md` (The Forge monorepo) · **Execute:** `/wire-lead` (DELIVERY-002)

The operator folder is the **brain**. Cursor + Composio MCP is the **runtime**. This file is the wire contract.

---

## Load order (brain)

1. `identity.md`
2. `rules.md`
3. `reference/icp.md`, `reference/scoring-rubric.md`, `reference/disqualifiers.md`
4. Classify inbound → output per `reference/output-format.md`

---

## Runtime (Composio primary)

MCP server: **`composio-forge`** (`https://connect.composio.dev/mcp` in Cursor).

Before any tool call:

1. `COMPOSIO_MANAGE_CONNECTIONS` → `gmail`, `googlesheets` → **active**
2. `COMPOSIO_SEARCH_TOOLS` → discover exact tool names (do not invent slugs)
3. `COMPOSIO_MULTI_EXECUTE_TOOL` → execute

Fallback: forge-mcp-hub (Pipedream) for Gmail draft only if Composio fails.

---

## After classification — three actions (all tiers)

Wire **HOT, WARM, COLD, FLAG, and DISQUALIFY** — do not skip notifications because tier is FLAG or DISQUALIFY.

| # | Action | How |
|---|--------|-----|
| 1 | **Gmail draft** (review, delete if wrong) | Composio `gmail` — body from `--- DRAFT ALERT ---`; **never send** |
| 2 | **Sheets row** | Composio `googlesheets` — columns from `reference/output-format.md`; needs `LEADS_SHEET_ID` in local env |
| 3 | **Slack alert** | Incoming webhook POST — env `SLACK_WEBHOOK_URL` (see below) |

---

## Environment (names only — never commit values)

| Variable | Where to get it |
|----------|-----------------|
| `LEADS_SHEET_ID` | Your Google Sheet for inbound leads — local `.env` only |
| `SLACK_WEBHOOK_URL` | Same as Realee engagement Convex webhook: `npx convex env get SLACK_REE_INCOMING_WEBHOOK_URL` from `apps/realee-engagement` |

---

## Phase 2 — Analytics (planned)

GA4 traffic reports via Composio `google_analytics` toolkit — weekly digest + optional correlation with lead `SOURCE:`. See Forge wiki **lead-desk-analytics-phase.md**. Skill: future `/lead-desk-analytics` (DELIVERY-003).

Other toolkits (when needed): `google_search_console`, `google_ads`, `googlecalendar` — one adoption at a time.

---

## See also

- `tests/test-prompts.md` — cold-test prompts
- `brief.md` — problem statement
