# Demo Scenarios

This page shows hands-on flows you can run immediately after bringing up the demo.

Links: [Quick Start Guide](Quick-Start-Guide) • [Validation Scripts](Validation-Scripts) • [Architecture Overview](Architecture-Overview) • [Troubleshooting](Troubleshooting)

## 1) Enable/disable debug categories (via Admin App)

Use the Admin UI at http://localhost:3100/admin — select categories, choose an action (enable/disable/toggle/reset), and click Apply.

Backend equivalents (POST /admin/action):
```bash path=null start=null
# Enable API_ROUTES for 2 minutes
curl -s -X POST http://localhost:3100/admin/action \
  -H 'Content-Type: application/json' \
  -d '{
    "action":"enable",
    "categories":["API_ROUTES"],
    "options": { "temporary": true, "duration": "2m" }
  }' | jq
```

Expected outcome:
- Success response (HTTP 200) from the Admin App proxying through the client SDK
- Subsequent status shows API_ROUTES: true

## 2) Observe real-time changes via JSON endpoints

Poll state before/after an action:
```bash path=null start=null
# Before
curl -s http://localhost:3100/admin/json | jq '.status.categories'
# Apply an action (see above)
# After
curl -s http://localhost:3100/admin/json | jq '.status.categories'
```

You should see the category you enabled appear as true, and TTL-based changes revert after the duration elapses.

## 3) Direct protocol-level control (bypassing Admin App)

You can call the RDCP control endpoint directly at port 3000.
```bash path=null start=null
curl -s -X POST http://localhost:3000/rdcp/v1/control \
  -H 'Content-Type: application/json' \
  -H 'X-RDCP-Auth-Method: api-key' \
  -H 'X-RDCP-Client-ID: demo-client' \
  -H 'Authorization: Bearer dev-key-change-in-production-min-32-chars' \
  -d '{
    "action":"enable",
    "categories":["API_ROUTES"],
    "options": { "temporary": true, "duration": "2m" }
  }' | jq
```

Verify status after:
```bash path=null start=null
curl -s -H 'X-RDCP-Auth-Method: api-key' \
     -H 'X-RDCP-Client-ID: demo-client' \
     -H 'Authorization: Bearer dev-key-change-in-production-min-32-chars' \
     http://localhost:3000/rdcp/v1/status | jq '.categories'
```

## 4) Before/After comparisons

Use jq to compare snapshots:
```bash path=null start=null
curl -s http://localhost:3100/admin/json | jq '.status' > /tmp/status-before.json
# Run an action here
curl -s http://localhost:3100/admin/json | jq '.status' > /tmp/status-after.json

jq -S . /tmp/status-before.json | diff -u - /tmp/status-after.json || true
```

Interpreting diffs:
- A line changed from false to true for a given category → enabled
- TTL-based enable will eventually flip back to false
