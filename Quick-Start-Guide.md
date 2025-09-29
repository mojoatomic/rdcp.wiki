# Quick Start Guide

Welcome to the RDCP demo. This guide gets you from a clean clone to a working demo showing both the RDCP server (port 3000) and the Admin app (port 3100).

Links: [Validation Scripts](Validation-Scripts) • [Architecture Overview](Architecture-Overview) • [Troubleshooting](Troubleshooting) • [Demo Scenarios](Demo-Scenarios)

## Prerequisites
- Node 18+ and npm 9+
- macOS or Linux shell (zsh/bash)

## Environment variables
- RDCP_API_KEY (dev default)
  - For local demo only: `dev-key-change-in-production-min-32-chars`
- Optional:
  - RDCP_BASE_URL (default: http://localhost:3000)
  - RDCP_CLIENT_ID (default: values set by scripts)

Set in your shell before running commands if desired:
```bash path=null start=null
export RDCP_API_KEY='dev-key-change-in-production-min-32-chars'
```

## Ports
- RDCP Demo Server: 3000
- Admin App (SSR UI + JSON): 3100

## Git backup (optional but recommended)

Before making changes, create a quick backup branch and stash any uncommitted work:
```bash path=null start=null
# From repo root
git status
# Stash untracked + tracked changes (if any)
git stash -u
# Create a working branch for docs/demo changes
git checkout -b docs/demo-setup
```

See also: [Known Issues & Status](Known-Issues-and-Status)

## Fresh clone + two-terminal startup

From an empty directory:
```bash path=null start=null
git clone https://github.com/mojoatomic/rdcp
cd rdcp
npm ci
npm run build
```

Terminal A — RDCP demo server (port 3000):
```bash path=null start=null
npm run dev --prefix packages/rdcp-demo-app
```

Terminal B — Admin App (port 3100):
```bash path=null start=null
npm run start --prefix packages/rdcp-admin-app
```

Notes
- No manual per-package installs are required. Workspaces plus the unified build handle all packages (including admin and the OpenTelemetry plugin).
- If npm is older and does not install workspace deps automatically, run:
  ```bash
  npm install --prefix packages/rdcp-demo-app
  ```

## Access URLs
- RDCP Protocol index: http://localhost:3000/.well-known/rdcp
- RDCP endpoints: http://localhost:3000/rdcp/v1/{discovery,status,control,health}
- Admin UI (SSR): http://localhost:3100/admin
- Admin JSON (data only):
  - AdminUISpec: http://localhost:3100/admin/spec
  - Discovery+Status: http://localhost:3100/admin/json

## Quick validation
- You should see JSON at `/.well-known/rdcp` and at `/admin/spec` + `/admin/json`.
- If UI returns 500 about react-dom, see [Troubleshooting](Troubleshooting).
