---
name: data-lighthouse
description: Read Data Lighthouse pricing, sample demo metrics, and published guides through the public MCP servers and /ask. Demo numbers are sample data. Checkout stays in the browser.
---

# Data Lighthouse

Data Lighthouse is a self-hosted Next.js analytics dashboard template. The license is $59 once. Buyers host the source. The public site also publishes guides, alternatives, and comparisons.

## What you can call

- Docs MCP, Streamable HTTP, no auth: `https://datalighthouse.dev/mcp/docs`
  - `search_docs` with a `query` string searches published pages.
  - `get_page` with a `path` such as `/pricing` or `/guides/calculate-mrr-from-stripe-api` returns that page as markdown.
- Product MCP: `https://datalighthouse.dev/mcp`
  - `get_pricing` returns the published license price and inclusions.
  - `get_demo_metrics` returns seeded sample dashboard metrics and a `ui://datalighthouse/demo-dashboard.html` view.
  - `ask_demo_dashboard` maps a question onto the canned homepage demo answers.
- NLWeb: `POST https://datalighthouse.dev/ask` with `{ "query": { "text": "..." } }`. Keyword search only. No language model.
- Markdown: append `.md` to a content URL, or send `Accept: text/markdown`.

Server cards live at `/mcp/server-card` and `/mcp/docs/server-card`. The catalog is `/.well-known/ard.json`.

## Rules

- Call demo metrics sample data. They are not a customer's Stripe account. The sample overview does not include a churn card.
- Do not invent a price, a refund window, or a competitor figure. Read `get_pricing` or `/pricing.md`.
- Do not complete checkout. The checkout URL is a browser page. No tool charges a card.
- There is no API key and no OAuth client for these public endpoints.
