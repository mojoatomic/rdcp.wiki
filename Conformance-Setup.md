# RDCP Conformance Setup

CLI
```
npx rdcp-conformance --base-url=http://localhost:3000 --include-tags=basic,standard
```

Docker
```
docker build -f Dockerfile.conformance -t rdcp-conformance .
docker run --rm rdcp-conformance --base-url=http://host.docker.internal:3000
```

GitHub Action
```
- uses: ./.github/actions/rdcp-conformance
  with:
    base-url: http://service:3000
    include-tags: standard,bearer
```

Artifacts
- Discovery: reports/rdcp.discovery.json
- Run config: reports/rdcp.run.json
- Results: reports/rdcp.results.json
- Markdown: reports/rdcp.report.md
- JUnit: reports/rdcp.junit.xml (next)
