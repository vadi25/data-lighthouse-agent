# AGENTS.md

This repo packages agent-facing resources for Data Lighthouse (https://datalighthouse.dev).

- `skills/data-lighthouse/SKILL.md` is the Agent Skill. Keep its frontmatter `name` and `description` in sync with https://datalighthouse.dev/.well-known/agent-skills/index.json.
- `plugin.json` is the Agent Plugin manifest. Skills and MCP servers are not listed in it. Clients discover skills under `skills/` and MCP servers from `mcp.json`.
- `mcp.json` lists the public MCP servers. It follows Agent Plugins 1.0.0: `$schema` is `https://agent-plugins.org/schemas/1.0.0/mcp.schema.json`, and each server `type` is `streamable-http`.
- The MCP servers are read-only and need no auth. Do not invent tools; call `tools/list` on the live server.
- Demo numbers are sample data. Never present them as a real customer's metrics.
- Purchases happen only in a browser at https://datalighthouse.dev/pricing. Agents must not attempt checkout on a user's behalf without explicit confirmation.
