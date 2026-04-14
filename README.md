# Rynko Flow MCP Server

Remote MCP server for AI agent output validation, approval, and attestation.

> Validation gateway that sits between AI agents and downstream systems. Define gates with JSON schemas and business rules; agents submit payloads and get structured errors for self-correction or tamper-proof `validation_id`s for successful runs.

## Quick Start

Rynko Flow is a **remote MCP server**. No installation required.

**MCP Endpoint:**

```
https://api.rynko.dev/api/flow/mcp
```

**Authentication:** OAuth 2.0 with PKCE and Dynamic Client Registration.

### Claude.ai

1. Go to **Settings** → **Integrations** → **Add Integration**
2. Select **MCP Server**
3. Paste the endpoint URL above
4. Claude handles OAuth automatically — authorize when prompted

### Claude Desktop

1. Open **Settings** → **MCP Servers** → **Add Server**
2. Enter name: `Rynko Flow`
3. Enter URL: `https://api.rynko.dev/api/flow/mcp`
4. Click **Add** — OAuth flow starts automatically

### Cursor

1. Open **Settings** → **MCP** → **Add new MCP Server**
2. Select **Type: HTTP**
3. Enter name: `rynko-flow`
4. Enter URL: `https://api.rynko.dev/api/flow/mcp`
5. Click **Save** — authorize via OAuth when prompted

### Windsurf / VS Code / Other MCP Clients

Use the endpoint URL above with your client's MCP server configuration.

## How It Works

1. Define a **gate** in the Rynko dashboard — JSON schema + optional business rules
2. Each active gate auto-generates a `validate_{gate_slug}` MCP tool
3. Your agent calls the tool with its payload
4. Flow validates: schema → business rules → optional human approval
5. Success → tamper-proof `validation_id`. Failure → structured errors for self-correction

## Why Not Just Use Pydantic / Zod?

Pydantic and Zod validate **types and structure**. Rynko Flow validates **business logic**:

- Cross-field rules: "if payment_method is 'wire', bank_account is required"
- Lookup validation: HS codes checked against real tariff databases
- Human approval routing: high-value transactions go to a human reviewer
- Cryptographic attestation: every successful run produces a verifiable Run ID
- Self-correction loop: structured errors tell agents exactly what to fix and retry
- Audit trail: full history of what was submitted, what passed, what failed

Pydantic catches `invoice_total: "not a number"`. Flow catches `invoice_total doesn't match sum of line items`.

## Features

- **Auto-discovered tools**: gates surface as MCP tools without wiring code
- **Self-correction loop**: structured errors help agents retry intelligently
- **Human-in-the-loop**: route high-risk outputs to human approvers via magic links
- **Circuit breaker**: trips after N consecutive failures, pauses gate, notifies operator
- **Cryptographic attestation**: every successful run produces a verifiable Run ID
- **Webhook delivery**: validated payloads forwarded with retry and full audit trail
- **Framework-agnostic**: works with LangGraph, CrewAI, AutoGen, or custom code

## Tools

See [tools.md](./tools.md). Gate-specific tools (`validate_*`) are auto-generated per workspace.

## Documentation

- Setup guide: https://rynko.dev/docs/flow
- LangGraph integration: https://dev.to/srijith/adding-output-validation-to-your-langgraph-agent-with-rynko-flow-41mi
- Blog: https://blog.rynko.dev

## Support

- Email: support@rynko.dev

## Legal

- [Privacy Policy](https://rynko.dev/privacy)
- [Terms of Service](https://rynko.dev/terms)

Rynko is operated by Delivstat Technology Solutions LLP.
