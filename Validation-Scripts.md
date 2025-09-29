# Validation Scripts

This page provides scripts and one-liners that validate the RDCP data layer end-to-end without relying on the Admin UI. Use these to prove the client SDK ↔ RDCP server ↔ headless builder pipeline.

Links: [Quick Start Guide](Quick-Start-Guide) • [Architecture Overview](Architecture-Overview) • [Troubleshooting](Troubleshooting) • [Demo Scenarios](Demo-Scenarios)

## 1) Headless data validator (client + admin-ui)

Script path:
- scripts/validate-admin-data.mjs

Run:
```bash path=null start=null
RDCP_API_KEY='dev-key-change-in-production-min-32-chars' \
node --enable-source-maps scripts/validate-admin-data.mjs
```

What it does:
- Imports @rdcp.dev/client, @rdcp.dev/core, and @rdcp.dev/admin-ui
- Calls discovery and status on the RDCP server (default http://localhost:3000)
- Generates AdminUISpec from discovery
- Prints both JSON blobs

Expected output (abridged):
```json path=null start=null
--- AdminUISpec ---
{
  "groups": [
    { "id": "default", "label": "Controls", "widgets": [
      { "type": "ToggleGroup", "categories": ["DATABASE","API_ROUTES", ...] },
      { "type": "StatusPanel" },
      { "type": "SubmitBar" }
    ]}
  ]
}
--- Discovery+Status ---
{
  "discovery": { "protocol": "rdcp/1.0", ... },
  "status":    { "protocol": "rdcp/1.0", ... }
}
```

Interpretation:
- AdminUISpec present with at least one group → headless builder OK
- discovery.protocol and status.protocol == "rdcp/1.0" → RDCP server OK
- categories listed under discovery and status.categories show feature toggles

## 2) Package import verification

Verifies that ES module imports resolve properly at runtime.
```bash path=null start=null
node --input-type=module -e "import('@rdcp.dev/client').then(m=>console.log('client ok', Object.keys(m))).catch(console.error)"
node --input-type=module -e "import('@rdcp.dev/core').then(m=>console.log('core ok', Object.keys(m))).catch(console.error)"
node --input-type=module -e "import('@rdcp.dev/admin-ui').then(m=>console.log('admin-ui ok', Object.keys(m))).catch(console.error)"
```
Expected output (abridged):
```text path=null start=null
client ok [ 'RDCPClientError', 'createRDCPClient' ]
core ok   [ 'PROTOCOL_VERSION', 'RDCP_HEADERS', 'RDCP_PATHS', ... ]
admin-ui ok [ 'createAdminUISpec' ]
```

## 3) JSON endpoints (via Admin App)

After starting the Admin App (port 3100):
```bash path=null start=null
curl -s http://localhost:3100/admin/spec | jq 'keys'
# → ["groups"]

curl -s http://localhost:3100/admin/json | jq '{
  hasDiscovery: has("discovery"), hasStatus: has("status"),
  discoveryProtocol: .discovery.protocol, statusProtocol: .status.protocol
}'
# → { hasDiscovery: true, hasStatus: true, discoveryProtocol: "rdcp/1.0", statusProtocol: "rdcp/1.0" }
```

What this validates:
- /admin/spec → headless builder pipeline exposed over HTTP
- /admin/json → client SDK aggregation of discovery + status

## 4) Interpreting JSON responses

- discovery
  - protocol must be rdcp/1.0
  - categories[] enumerate controllable debug areas and metadata
- status
  - protocol must be rdcp/1.0
  - categories{} shows current on/off for each debug category
- AdminUISpec
  - groups[].widgets[] drive UI composition; ToggleGroup + StatusPanel + SubmitBar indicate basic control workflow is enabled