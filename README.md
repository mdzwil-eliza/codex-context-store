# Codex Context Store

This directory simulates external company systems for the Codex Context Lab demo.

It is intentionally outside `codex-context-lab` so the app repository does not directly contain the
ticket, product-doc, incident, or API-contract sources of truth. Codex should retrieve this context
through the local MCP server.

Simulated systems:

- `tickets/`: product and engineering tickets
- `product-docs/`: product requirements and support notes
- `api-contracts/`: externally managed API contracts
- `incidents/`: incident reports and follow-up actions
