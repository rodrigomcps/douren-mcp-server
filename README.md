# Douren Systems — Remote MCP Server

Official Model Context Protocol (MCP) server for **[Douren Systems](https://dourensystems.com)** — internal software, systems integration and process automation, designed, built and run for private equity firms and established companies.

- **Remote Endpoint (Streamable HTTP / JSON-RPC 2.0):** `https://dourensystems.com/mcp`
- **Discovery Manifests:** [`/.well-known/mcp.json`](https://dourensystems.com/.well-known/mcp.json) · [`/.well-known/agent-card.json`](https://dourensystems.com/.well-known/agent-card.json) · [`/llms.txt`](https://dourensystems.com/llms.txt)
- **Authentication:** None required (public read-only capabilities, pricing structure, compliance guardrails, and diagnostic scoping)

## Available Tools (6 Live Tools)

| Tool | Description |
|---|---|
| `check_fit` | Check whether an operating company or PE portfolio company fits Douren Systems and which service lines apply |
| `get_security_and_dpa` | Verified security, own-cloud hosting, GDPR Art. 28 DPA, NDA, code ownership, EU AI Act, NIS2, and DORA facts |
| `estimate_diagnostic_scope` | Phased engagement model, paid diagnostic deliverables, baseline measurement, and pricing structure |
| `submit_intro_brief` | Submit an introductory inquiry directly into the EU enquiry queue (founder Rodrigo Campos leads the first call) |
| `generate_ic_scope` | Generate an Investment Committee / executive 100-day diagnostic scope brief + pre-filled NDA inquiry URL |
| `assess_eu_compliance_readiness` | Evaluate applicable EU AI Act, NIS2, DORA, and GDPR Article 28 deployment guardrails |

## Quick Connect

### Claude Desktop / Cursor / Windsurf (`mcpServers`)
```json
{
  "mcpServers": {
    "douren-systems": {
      "url": "https://dourensystems.com/mcp"
    }
  }
}
```

### Direct JSON-RPC Test
```bash
curl -sS -X POST https://dourensystems.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```
