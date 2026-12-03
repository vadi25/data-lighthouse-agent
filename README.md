# Data Lighthouse agent kit

Agent skill, MCP config and agent instructions for [Data Lighthouse](https://datalighthouse.dev), the self-hosted Next.js SaaS analytics dashboard (MRR, churn, LTV from Stripe).

- Website: https://datalighthouse.dev
- llms.txt: https://datalighthouse.dev/llms.txt
- Product MCP (Streamable HTTP, no auth, read-only): https://datalighthouse.dev/mcp
- Docs MCP: https://datalighthouse.dev/mcp/docs
- NLWeb: https://datalighthouse.dev/ask
- Pricing (markdown): https://datalighthouse.dev/pricing.md

## Install the skill

```bash
npx skills add vadi25/data-lighthouse-agent
```

## Add the MCP server

```json
{
  "mcpServers": {
    "data-lighthouse": { "url": "https://datalighthouse.dev/mcp" },
    "data-lighthouse-docs": { "url": "https://datalighthouse.dev/mcp/docs" }
  }
}
```

Demo metrics returned by the MCP are sample data. Checkout happens in the browser at https://datalighthouse.dev/pricing.
