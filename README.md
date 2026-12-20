# Douren Systems — Remote MCP Server

Official Model Context Protocol (MCP) server for **[Douren Systems](https://dourensystems.com)** — custom AI systems built and run for private equity firms and established companies.

- **Remote Endpoint (Streamable HTTP / JSON-RPC 2.0):** `https://dourensystems.com/mcp`
- **Discovery Manifests:** [`/.well-known/mcp.json`](https://dourensystems.com/.well-known/mcp.json) · [`/.well-known/agent-card.json`](https://dourensystems.com/.well-known/agent-card.json) · [`/llms.txt`](https://dourensystems.com/llms.txt)
- **Authentication:** None required (public read-only capabilities, pricing structure, compliance guardrails, and diagnostic scoping)

## Available Tools

| Tool | Description |
|---|---|
| `get_company_profile` | Canonical profile, services, deployment model (client-cloud or private infrastructure), governance, and contact paths |
| `get_pricing_and_phases` | Fixed-phase engagement structure, diagnostic starting model, and code handover terms |
| `get_pe_portfolio_playbooks` | Private equity 100-day pilot, post-acquisition ERP reporting, margin reconciliation, and 13-week cash forecasting blueprints |
| `get_compliance_and_security` | GDPR Art. 28 DPA, sub-processors, own-cloud option, EU AI Act, NIS2, and DORA operational posture |
| `generate_ic_scope` | Generates a structured 100-day Investment Committee / executive diagnostic brief + pre-filled NDA inquiry link |
| `assess_eu_compliance_readiness` | Evaluates EU AI Act, NIS2, and DORA deployment guardrails for European portfolio and operating companies |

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

## Links
- Website: [https://dourensystems.com](https://dourensystems.com)
- Private Equity: [https://dourensystems.com/private-equity](https://dourensystems.com/private-equity)
- Scope Builder: [https://dourensystems.com/tools/scope-builder](https://dourensystems.com/tools/scope-builder)
- Security & Sub-processors: [https://dourensystems.com/security/subprocessors](https://dourensystems.com/security/subprocessors)
- Direct NDA Inquiry: [https://dourensystems.com/contact/](https://dourensystems.com/contact/)
