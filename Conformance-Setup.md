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
  id: rdcp

# Use outputs in subsequent steps/jobs
- run: |
    echo "Pass rate: ${{ steps.rdcp.outputs.pass-rate }}%"
    echo "Tests: ${{ steps.rdcp.outputs.tests-passed }}/${{ steps.rdcp.outputs.tests-total }}"

# Gate deployment on pass-rate
- if: ${{ steps.rdcp.outputs.pass-rate == '100' }}
  run: echo "Conformance OK — proceed to deploy"
```

Artifacts
- Discovery: reports/rdcp.discovery.json
- Run config: reports/rdcp.run.json
- Results: reports/rdcp.results.json
- Markdown: reports/rdcp.report.md
- JUnit: reports/rdcp.junit.xml (next)
