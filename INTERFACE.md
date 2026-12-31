# Public integration contract — proposal
No base URL or credentials currently configured. All paths below are proposed and subject to compatibility testing.

| Tool / REST path | Purpose |
|---|---|
| list_advisories — GET /v1/feed | Recent advisories, filters and cursor |
| get_advisory — GET /v1/advisories/{id} | Affected versions, fix, source, revision |
| lookup_product — GET /v1/products | Resolve public product identity |
| match_components — POST /v1/match | Compare minimal authorized public components (no stored inventory) |
| list_incidents — GET /v1/incidents | Public incident disclosures, not individual leak lookup |
| get_incident — GET /v1/incidents/{id} | Incident provenance and remediation |
| source_status — GET /v1/status | Data freshness and coverage |
| sync_catalog — GET /v1/snapshots and /v1/changes | Future option: signed generic feeds for local matching |

JSON example, fictitious component, **not a real request**:
```json
{"components":[{"ref":"1","purl":"pkg:npm/demo-widget@2.3.1"}],"lang":"en"}
```
A production response should include status (affected, unknown, no_known_match; advisory-specific not_affected or unconfirmed signal), evidence links, affected range, fixed versions if verified, timestamp and coverage. The model must not invent fixes. Authentication: API key in Authorization header, never tool output, prompts or URL. A local MCP stdio wrapper may use configured secret storage and the same REST contract; remote MCP authentication must follow the [MCP specification](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization). No private repository credentials are necessary.
