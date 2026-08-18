---
name: tokportal-status
description: Check the TokPortal connection, credit balance, live credit costs, open ban cases and recent bundles (read-only, spends no credits).
---

Run a read-only TokPortal health check using the TokPortal MCP tools and present a compact status report. Do not call any tool that spends credits or returns secrets.

1. `tokportal_get_current_user` — confirm the connection and which workspace/user the key belongs to. If it fails with 401, tell the user to run `/mcp` and complete the TokPortal OAuth sign-in (or check their `sk_` API key), then stop.
2. `tokportal_get_credit_balance` — report `total_credits`, `expiring_within_7_days` and `upcoming_expirations`.
3. `tokportal_get_credit_costs` — list the live prices (account creation, video slot, edit, advanced warming per target, Coverage, credential reveal) and mention `contract_bundle_allowance` if present.
4. `tokportal_list_bundles` (first page, most recent) — summarize counts by status (`pending_setup`, `published`, `accepted`, `completed`, `cancelled`) and flag bundles with `account_status: in_review` or videos awaiting review.
5. `tokportal_list_account_bans` with `resolution: "pending"` and then `status: "appeal_pending"` — list open ban cases exactly as returned (never infer bans from other signals).
6. `tokportal_list_webhook_endpoints` — show configured endpoints and their events, or note that none exist and suggest the `tokportal-monitor-and-bans` skill.

Finish with a short "next actions" list. If the user passed arguments ($ARGUMENTS), treat them as filters (platform, country or a bundle id to inspect with `tokportal_get_bundle`).
