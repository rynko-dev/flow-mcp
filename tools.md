# Rynko Flow — MCP Tools Reference

Complete list of tools available on the Rynko Flow MCP server (`https://api.rynko.dev/api/flow/mcp`).

Tools are divided into **static tools** (always available) and **dynamic tools** (auto-generated per active gate).

---

## Static Tools

### `list_workspaces`

List all workspaces you have access to, including their team and your role. Use this to discover which workspace contains the gates you want to submit to.

**Parameters:** None

**Example call:**

```json
{
  "name": "list_workspaces",
  "arguments": {}
}
```

**Example response:**

```json
{
  "workspaces": [
    {
      "id": "ws_abc123",
      "name": "Production",
      "teamId": "team_xyz",
      "teamName": "Acme Corp",
      "activeGateCount": 5
    }
  ],
  "count": 1
}
```

---

### `list_teams`

List all teams you belong to, grouped with their workspaces. Useful when you need to identify the team context for a submission.

**Parameters:** None

**Example call:**

```json
{
  "name": "list_teams",
  "arguments": {}
}
```

**Example response:**

```json
{
  "teams": [
    {
      "id": "team_xyz",
      "name": "Acme Corp",
      "workspaces": [
        { "id": "ws_abc123", "name": "Production", "activeGateCount": 5 },
        { "id": "ws_def456", "name": "Staging", "activeGateCount": 2 }
      ]
    }
  ],
  "count": 1
}
```

---

### `list_flow_gates`

List active Flow gates across all accessible workspaces. Returns gate names, slugs, validation modes, and workspace associations.

**Parameters:** None

**Example call:**

```json
{
  "name": "list_flow_gates",
  "arguments": {}
}
```

**Example response:**

```json
{
  "gates": [
    {
      "id": "gate_uuid",
      "name": "Order Validation",
      "slug": "order-validation",
      "description": "Validate purchase orders before processing",
      "validationMode": "variables",
      "renderMode": "none",
      "status": "active",
      "workspaceId": "ws_abc123"
    }
  ],
  "count": 1
}
```

---

### `get_flow_gate`

Get full details of a Flow gate including its schema, approval config, and delivery config.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `gate_id` | string | Yes | Gate UUID, shortId, or slug |

**Example call:**

```json
{
  "name": "get_flow_gate",
  "arguments": {
    "gate_id": "order-validation"
  }
}
```

**Example response:**

```json
{
  "id": "gate_uuid",
  "name": "Order Validation",
  "slug": "order-validation",
  "description": "Validate purchase orders before processing",
  "validationMode": "variables",
  "status": "active",
  "currentSchema": {
    "type": "object",
    "properties": {
      "order_id": { "type": "string", "required": true },
      "total": { "type": "number", "required": true, "min": 0 },
      "items": { "type": "array", "required": true, "itemType": "object" }
    }
  },
  "businessRules": [
    {
      "name": "total_matches_items",
      "expression": "total === items.reduce((sum, i) => sum + i.price * i.quantity, 0)",
      "errorMessage": "Order total must match sum of line items",
      "enabled": true
    }
  ],
  "approvalConfig": {
    "enabled": true,
    "threshold": 10000,
    "approvers": ["manager@acme.com"]
  }
}
```

---

### `get_flow_run_status`

Check the status of a submitted Flow run. Returns the full run object including validation results, approval status, and delivery info.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `run_id` | string | Yes | Run UUID or shortId |

**Example call:**

```json
{
  "name": "get_flow_run_status",
  "arguments": {
    "run_id": "run_a1b2c3d4"
  }
}
```

**Example response (success):**

```json
{
  "id": "run_uuid",
  "shortId": "run_a1b2c3d4",
  "status": "completed",
  "success": true,
  "validation_id": "v_sha256hash",
  "gateId": "gate_uuid",
  "gateName": "Order Validation",
  "payload": { "order_id": "ORD-001", "total": 1500 },
  "createdAt": "2026-04-14T14:00:00.000Z",
  "completedAt": "2026-04-14T14:00:01.000Z"
}
```

**Example response (validation failed):**

```json
{
  "id": "run_uuid",
  "status": "validation_failed",
  "success": false,
  "errors": [
    {
      "rule": "total_matches_items",
      "message": "Order total must match sum of line items",
      "severity": "error"
    }
  ]
}
```

---

### `list_flow_runs`

List recent Flow runs, optionally filtered by gate or status.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `gate_id` | string | No | Filter by gate UUID, shortId, or slug |
| `limit` | number | No | Max results (default: 10) |
| `status` | string | No | Filter by status (e.g., `completed`, `validation_failed`, `pending_approval`) |

**Example call:**

```json
{
  "name": "list_flow_runs",
  "arguments": {
    "gate_id": "order-validation",
    "limit": 5,
    "status": "validation_failed"
  }
}
```

---

### `verify_validation`

Verify that a payload matches a `validation_id` — confirms data was not tampered with after validation. Use this to prove a payload was validated before passing it to downstream systems.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `validation_id` | string | Yes | The `validation_id` from a previous validation result |
| `payload` | object | Yes | The payload to verify against the `validation_id` |

**Example call:**

```json
{
  "name": "verify_validation",
  "arguments": {
    "validation_id": "v_sha256hash",
    "payload": {
      "order_id": "ORD-001",
      "total": 1500,
      "items": [{ "sku": "WIDGET-A", "quantity": 10, "price": 150 }]
    }
  }
}
```

**Example response:**

```json
{
  "valid": true,
  "runId": "run_uuid",
  "gateName": "Order Validation",
  "validatedAt": "2026-04-14T14:00:01.000Z"
}
```

---

### `resend_approval_email`

Resend approval notification emails for a run that is pending approval. Useful when approvers have not received or have lost the original email. Fresh magic links are generated for each approver.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `run_id` | string | Yes | Run UUID or shortId |

**Example call:**

```json
{
  "name": "resend_approval_email",
  "arguments": {
    "run_id": "run_a1b2c3d4"
  }
}
```

**Example response:**

```json
{
  "success": true,
  "sentCount": 2,
  "totalPending": 2,
  "gateName": "Order Validation",
  "runId": "run_uuid"
}
```

---

### `convert_schema`

Convert a Pydantic or Zod JSON Schema into a Rynko Flow ObjectSchema. Use this when an agent has a Pydantic model (from `model_json_schema()`) or Zod schema (from `zod-to-json-schema`) and wants to create a Flow gate from it. Returns the converted schema, generated business rules, and any warnings.

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `format` | string | Yes | Source schema format: `pydantic` or `zod` |
| `json_schema` | string | Yes | The JSON Schema string to convert |

**Example call:**

```json
{
  "name": "convert_schema",
  "arguments": {
    "format": "pydantic",
    "json_schema": "{\"title\": \"Order\", \"type\": \"object\", \"properties\": {\"order_id\": {\"type\": \"string\"}, \"total\": {\"type\": \"number\", \"minimum\": 0}}, \"required\": [\"order_id\", \"total\"]}"
  }
}
```

**Example response:**

```json
{
  "schema": {
    "type": "object",
    "properties": {
      "order_id": { "type": "string", "required": true },
      "total": { "type": "number", "required": true, "min": 0 }
    }
  },
  "businessRules": [],
  "usage_hint": "Use this schema and businessRules when creating or updating a Flow gate. Pass schema to the \"schema\" field and businessRules to the \"businessRules\" field."
}
```

---

## Dynamic Tools (Auto-Generated Per Gate)

### `validate_{gate_slug}`

Each active gate in your workspace automatically generates a `validate_{gate_slug}` MCP tool. The tool name is derived from the gate's slug with hyphens replaced by underscores.

For example, a gate with slug `order-validation` generates the tool `validate_order_validation`.

**How it works:**

1. The tool's input schema is auto-generated from the gate's JSON schema — each field in the gate schema becomes a parameter on the tool
2. Business rules are included in the tool description so agents know constraints upfront
3. If the gate uses freetext validation mode, the tool accepts a single `content` string parameter
4. For non-JSON gates (XML, CSV, YAML), the tool also accepts `raw_content` and `content_type` parameters

**Parameters:** Derived from the gate's schema. For a gate with an `order_id` (string) and `total` (number) field:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `order_id` | string | Yes | (from gate schema) |
| `total` | number | Yes | (from gate schema) |
| `items` | array | Yes | (from gate schema) |

For non-JSON gates, additional parameters:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `raw_content` | string | Conditional | Raw content in the gate's format (XML, CSV, YAML) |
| `content_type` | string | Conditional | Format of `raw_content` |

**Example call:**

```json
{
  "name": "validate_order_validation",
  "arguments": {
    "order_id": "ORD-001",
    "total": 1500,
    "items": [
      { "sku": "WIDGET-A", "quantity": 10, "price": 150 }
    ]
  }
}
```

**Example response (validation passed):**

```json
{
  "success": true,
  "runId": "run_uuid",
  "validation_id": "v_sha256hash",
  "status": "completed",
  "message": "Validation passed"
}
```

**Example response (validation failed — agent should self-correct):**

```json
{
  "success": false,
  "runId": "run_uuid",
  "status": "validation_failed",
  "errors": [
    {
      "rule": "total_matches_items",
      "message": "Order total must match sum of line items. Expected 1500, got 1200.",
      "severity": "error"
    }
  ]
}
```

**Example response (routed to human approval):**

```json
{
  "success": true,
  "runId": "run_uuid",
  "status": "pending_approval",
  "message": "Validation passed but requires human approval (total exceeds $10,000). Approvers have been notified."
}
```

### Self-Correction Loop

When a `validate_*` call fails, the structured errors tell the agent exactly what to fix. The agent can correct the payload and call the same tool again. Flow automatically links retry attempts via correlation IDs (using identity key fields or MCP session), creating a full correction chain visible in the dashboard.

### Auto-Hints

Gate operators can enable auto-hints — best practices appended to the tool description that guide the agent toward producing valid payloads on the first attempt, reducing retry loops.
