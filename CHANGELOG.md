# Changelog

## 1.0.0 — 2026-04-14

Initial release of the Rynko Flow MCP metadata repository.

### Static Tools

- `list_workspaces` — List accessible workspaces with team info and active gate counts
- `list_teams` — List teams grouped with their workspaces
- `list_flow_gates` — List active Flow gates across all accessible workspaces
- `get_flow_gate` — Get full gate details including schema, approval config, and delivery config
- `get_flow_run_status` — Check the status of a submitted Flow run
- `list_flow_runs` — List recent runs with optional gate and status filters
- `verify_validation` — Verify a payload matches a validation_id (tamper detection)
- `resend_approval_email` — Resend approval notification emails for pending runs
- `convert_schema` — Convert Pydantic or Zod JSON Schema into a Rynko Flow ObjectSchema

### Dynamic Tools

- `validate_{gate_slug}` — Auto-generated per active gate. Submit payloads for validation against the gate's schema and business rules.
