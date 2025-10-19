# RDCP Conformance Requirements

Requirements mapping lives in tests/conformance/requirements.json and is used by the reporter to annotate tests with IDs (e.g., REQ-CTRL-001).

Conventions
- REQ-<AREA>-<NNN>
- AREA examples: CTRL (control), DISC (discovery), STAT (status), HLTH (health), JWKS, AUTH, TEN (tenant), RATE, TTL

Example
```
{
  "REQ-CTRL-001": "RDCP Demo App - PUT control (modern format)",
  "REQ-CTRL-CLIENT-001": "RDCP Client SDK - putControl",
  "REQ-SCHEMA-CTRL-001": "RDCP controlRequestSchema - modern format"
}
```

Traceability
- Keep this file updated when new tests are added
- The Markdown and JSON reports include requirement IDs when matched
