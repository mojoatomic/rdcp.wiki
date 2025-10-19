# RDCP SDK Wiki

**Complete JavaScript/TypeScript SDK for Runtime Debug Control Protocol v1.0**

[![npm: @rdcp.dev/core](https://img.shields.io/npm/v/%40rdcp.dev/core?label=%40rdcp.dev%2Fcore)](https://www.npmjs.com/package/@rdcp.dev/core)
[![npm: @rdcp.dev/client](https://img.shields.io/npm/v/%40rdcp.dev/client?label=%40rdcp.dev%2Fclient)](https://www.npmjs.com/package/@rdcp.dev/client)
[![npm: @rdcp.dev/server](https://img.shields.io/npm/v/%40rdcp.dev/server?label=%40rdcp.dev%2Fserver)](https://www.npmjs.com/package/@rdcp.dev/server)
[![npm: @rdcp.dev/conformance](https://img.shields.io/npm/v/%40rdcp.dev/conformance?label=%40rdcp.dev%2Fconformance)](https://www.npmjs.com/package/@rdcp.dev/conformance)
[![CI](https://img.shields.io/badge/CI-GitHub%20Actions-active)](TESTING-SUMMARY)
[![Protocol Compliance](https://img.shields.io/badge/RDCP-v1.0%20Compliant-green)](PROTOCOL-COMPLIANCE-REPORT)
[![RDCP Conformance](https://mojoatomic.github.io/rdcp/badges/rdcp-summary.svg)](https://mojoatomic.github.io/rdcp/badges/rdcp-summary.svg)

> New: Read the in-depth RDCP Technical Analysis and Architecture Overview [[rdcp-technical-analysis]]

## What is RDCP SDK?

**RDCP** stands for **Runtime Debug Control Protocol** — a standardized HTTP-based protocol for controlling configurable behaviors in distributed applications at runtime.

While RDCP started as a protocol for debug logging control, it has evolved into enterprise-grade runtime system control infrastructure. The protocol defines 5 required endpoints (discovery, control, status, health, plus protocol discovery) that allow external tools to enable/disable categorized behaviors without requiring application restarts.

### Infrastructure Control Plane
- Kubernetes = Container Control Plane
- Istio = Service Mesh Control Plane
- RDCP = Application Behavior Control Plane

### Network effect potential
Once services are RDCP-compliant:
- ANY admin tool can work with ANY service
- ANY incident response system can control ANY application
- ANY compliance system can audit ANY behavior
- ANY monitoring tool can dynamically enable debugging

### Standards positioning
```
HTTP → Web communication standard
gRPC → RPC communication standard
OTEL → Observability data standard
RDCP → Operational control standard
```

RDCP aims to serve as a general-purpose operational control primitive that complements monitoring and configuration systems. It fills a practical gap between observing systems and safely changing their behavior at runtime.

See also: [Universal Service Discovery](rdcp-technical-analysis#universal-service-discovery-environment-wide-inventory)
 — how services advertise capabilities for environment-wide inventory and tooling.



### Core Use Cases

**🔧 Performance & Profiling Controls**
- Enable/disable CPU profiling and memory allocation tracking
- Control database query timing and expensive instrumentation
- Toggle stack trace collection and adjust sampling rates

**🚀 Feature Flag Management** 
- Runtime enable/disable of experimental features
- A/B testing controls adjustable without deployments
- Circuit breaker controls for external services

**🔒 Security & Audit Controls**
- Detailed security logging for auth attempts and authorization failures
- PII logging levels for compliance requirements  
- Request/response logging for security analysis

**⚙️ Development vs Production Behaviors**
- Switch between dev-friendly and production-safe error messages
- Control mock vs real external API usage
- Toggle local vs cloud storage backends

**📊 Resource Usage Controls**
- Enable/disable caching mechanisms and connection pool behaviors
- Control sync vs async processing modes
- Toggle retry mechanisms and timeout behaviors

**🌐 Third-party Integration Controls**
- Enable/disable specific external service integrations
- Toggle between primary and backup service endpoints
- Control service discovery and load balancing behaviors

The RDCP SDK provides a complete implementation of RDCP v1.0, making it easy to add these standardized runtime control capabilities to any JavaScript/Node.js application with zero overhead when controls are disabled.

## Quick Start

```bash
# Server SDK (adapters, endpoints, auth)
npm install @rdcp.dev/server
# Client SDK (fetch-based)
npm install @rdcp.dev/client
# Core (protocol constants, error codes, schemas)
npm install @rdcp.dev/core
```

```javascript
const { adapters, auth } = require('@rdcp.dev/server')
const express = require('express')

const app = express()
app.use(express.json())

// Add RDCP endpoints with authentication
const rdcpMiddleware = adapters.express.createRDCPMiddleware({
  authenticator: auth.validateRDCPAuth
})

app.use(rdcpMiddleware)
app.listen(3000)

// ✅ RDCP endpoints now available:
// GET  /.well-known/rdcp
// GET  /rdcp/v1/discovery 
// POST /rdcp/v1/control
// GET  /rdcp/v1/status
// GET  /rdcp/v1/health
```

## What's New (2025-09-25)

- RDCP v1.0/v2.0 delivers a complete runtime control ecosystem:
  - @rdcp.dev/client 1.0.0 — control applications (Node 18+, native fetch)
  - @rdcp.dev/server 2.1.0 — target applications (adapters/endpoints/auth)
  - @rdcp.dev/core 1.0.0 — shared protocol definitions (schemas, constants, error codes)
  - OpenTelemetry integration — end-to-end trace correlation of control operations
- End-to-end developer workflows: programmatic control via client SDK (no more curl-first examples)
- Updated install snippets and docs; demo app integration with client SDK is tracked

Previous highlights (2025-09-20)
- New error code: RDCP_REQUEST_ID_INVALID (400) for malformed X-RDCP-Request-ID headers
- Adapters now always echo the correlation header as X-Request-Id on all RDCP responses; a UUID is generated when the client does not supply X-RDCP-Request-ID
- RateLimit draft-7 headers (RateLimit, RateLimit-Policy, RateLimit-Remaining, RateLimit-Reset) are emitted consistently across adapters when enabled; 429 responses include Retry-After and structured error details
- Audit failure behavior now supports ignore, warn, and fail modes. In warn mode, responses include Warning: 199 rdcp "audit-write-failed" when the audit sink fails

See: Error-Responses.md (error codes, rate-limit details) and Basic-Usage.md (capabilities configuration and examples).

### Documentation

#### Conformance Kit
- [[Conformance-Kit|Conformance-Kit]] - Conformance Kit Overview
- [[Conformance-Setup|Conformance-Setup]] - Setup (CLI, Docker, GitHub Action)
- [[Conformance-Tags|Conformance-Tags]] - Tag Taxonomy and Selection
- [[Conformance-Reports|Conformance-Reports]] - Reports (JSON, Markdown, JUnit, Badges)
- [[Conformance-Requirements|Conformance-Requirements]] - Requirements Mapping
- [[Conformance-CLI|Conformance CLI]] - Full CLI reference and examples
- Badges: https://mojoatomic.github.io/rdcp/badges/rdcp-summary.svg

### Start Here
- [[Quick-Start-Guide|Quick Start Guide]] — fresh-clone setup, build, and launch instructions (demo + admin)
- [[Architecture-Overview|Architecture Overview]] — how the core, client, admin UI, and admin app fit together
- [[Demo-Scenarios|Demo Scenarios]] — guided flows for Admin UI and Client SDK
- [[Validation-Scripts|Validation Scripts]] — headless data-layer validation (discovery/status + AdminUISpec)
- [[Troubleshooting|Troubleshooting]] — build/ESM/Jest configuration issues and fixes

#### More Resources
- [[AI-Agent-Quick-Reference|AI Agent Quick Reference]] — copy/paste setup for agents and automation
- [[RDCP-Demo-App|RDCP-Demo-App]] — one-command local demo with Dependencies graph
- [[Implementation-Status|Implementation Status]] — current state, demos, and observability
- [[Proof-of-Capabilities|Proof-of-Capabilities]] - Test Evidence and Demo Commands
- One-liner: `npm run demo:proof` (start demo app first: `npm run dev --prefix packages/rdcp-demo-app`)

## Getting Started

- **[[Client-SDK-Demo|Client SDK Demo]]**
- **[[Installation|Installation]]** - Install and setup the RDCP SDK
- **[[Basic-Usage|Basic Usage]]** - Quick integration examples for all supported frameworks
- **[[Application-Control-Plane-Concepts|Application Control Plane Concepts]]** - Complete guide to implementing runtime controls with feature flags, numeric configs, and enums
- **[[Client-Fetch-API-Examples|Client Fetch API Examples]]** - Direct fetch() examples for all RDCP operations with proper headers
- **[[Rate-Limiting|Rate Limiting]]** - Configuration, standard headers, and structured error details
- **[[Monitoring|Monitoring]]** - /status measured metrics and optional Prometheus /metrics

### Framework Integration
- **[Express.js Integration](/mojoatomic/rdcp/wiki/Basic-Usage#expressjs)** - Complete Express.js middleware setup
- **[Fastify Integration](/mojoatomic/rdcp/wiki/Basic-Usage#fastify)** - Fastify plugin and middleware patterns  
- **[Koa Integration](/mojoatomic/rdcp/wiki/Basic-Usage#koa)** - Koa middleware integration
- **[Next.js Integration](/mojoatomic/rdcp/wiki/Basic-Usage#nextjs-app-router)** - Next.js App Router implementation

### Advanced Implementation Guides
- **[[Integration-Scenarios|Integration Scenarios]]** - Complete integration patterns with monitoring tools, service mesh, incident response workflows, and architectural context
- **[[Audit-Trail|Audit Trail]]** - Comprehensive audit trail implementation with structured logging, compliance automation, and monitoring integration
- **[[Multi-Tenancy|Multi-Tenancy]]** - End-to-end multi-tenancy with complete tenant isolation, data governance, and operational workflows

### OpenTelemetry Integration
- [[Trace-Propagation-Demo|Trace Propagation Demo]] — upstream → rdcp-demo-app with cross-service tracing
- [[Tracing-Library-Integration-Examples|Tracing Library Integration Examples]] — Dynamic sampling rate control with numeric validation and RDCP endpoints
- **[[OpenTelemetry-Overview|OpenTelemetry Overview]]** - Enterprise-grade trace correlation with RDCP debug logs
- **[[Framework Examples|OpenTelemetry-Framework-Examples]]** - Production-ready integrations for Express, Next.js, Fastify, Koa
- **[[Migration Guides|OpenTelemetry-Migration-Guides]]** - Step-by-step migration from existing logging to RDCP + OpenTelemetry
- **[[Backend Configurations|OpenTelemetry-Backend-Configurations]]** - Working examples for Jaeger, DataDog, New Relic, and more
- **[[DataDog Quickstart|OpenTelemetry-DataDog-Quickstart]]** - 10-minute path to Datadog APM + RDCP correlation
- **[[New Relic Quickstart|OpenTelemetry-NewRelic-Quickstart]]** - 10-minute path to New Relic + RDCP correlation
- **[[Performance Analysis|OpenTelemetry-Performance-Analysis]]** - Benchmarks, overhead measurement, and production tuning

### Enterprise Deployment
- **[[Security and Compliance|Enterprise-Security-and-Compliance]]** - Data protection, audit trails, retention, and regulatory mapping
- **[[Operational Production Guide|Enterprise-Operational-Production-Guide]]** - Authentication at scale, rate limiting, multi-tenancy
- **[[Enterprise-Deployment-Patterns|Enterprise Deployment Patterns]]** - Kubernetes, service mesh, and collector architectures

### Authentication & Security
- **[[Authentication-Setup|Authentication Setup]]** - 3 security levels: Basic, Standard, Enterprise
- **[[JWT-Role-Based-Middleware-Examples|JWT Role-Based Middleware Examples]]** - Complete JWT middleware with HTTP method authorization (GET vs PUT/POST)
- **[Multi-Tenancy](Authentication-Setup#multi-tenancy-support)** - Tenant isolation and context management
- **[[Error-Responses|Error Responses]]** - Standardized error schema, codes, and assertions
- **[[Testing-Helpers|Testing Helpers]]** - JWT scopes, mTLS simulation, hybrid and tenant patterns
- **[[JWKS|JWKS]]** - Enable JWKS, security notes, and HS256 → RS256 migration
- **[[Logging|Logging]]** - Debug-by-default with env-gated warnings

### Migration & Advanced
- **[[Migration-Guide|Migration Guide]]** - Migrate from manual RDCP implementation to SDK
- **[[API-Reference|API-Reference]]** - Use the client SDK to consume RDCP endpoints
- **[[PROTOCOL-COMPLIANCE-REPORT|PROTOCOL-COMPLIANCE-REPORT]]** - RDCP v1.0 protocol compliance details

### API Reference
- **[API Documentation](https://github.com/mojoatomic/rdcp/blob/main/docs/rdcp-implementation-guide.md)** - Complete API reference and endpoint specifications
- **[Error Handling](Authentication-Setup#error-responses)** - Standard error codes and response formats

### Protocol Reference (Advanced)
- Primary spec: [RDCP Protocol Specification](https://github.com/mojoatomic/rdcp/blob/main/docs/rdcp-protocol-specification.md)
- Implementation guide: [RDCP Implementation Guide](https://github.com/mojoatomic/rdcp/blob/main/docs/rdcp-implementation-guide.md)

Notes:
- These are authoritative but dense. Most users should start with the Quick Reference and Demo App pages above.

### Development
- **[[TESTING-SUMMARY|TESTING-SUMMARY]]** - Run and develop tests for the SDK
- **[[how-to-contribute-to-the-docs|Home#how-to-contribute-to-the-docs]]** - Development setup and contribution guidelines
- **[[Release-Policy|Release-Policy]]** - SemVer rules, tagging, release notes, retagging criteria, checklist
- **[[AI-Development-Guidelines|AI-Development-Guidelines]]** - How WARP.md and warp-generic.md guide AI and human development

## Features

✅ **Complete RDCP v1.0 Protocol Compliance**  
✅ **All 3 Security Levels** - Basic (API Key), Standard (JWT), Enterprise (mTLS)  
✅ **Multi-Framework Support** - Express, Fastify, Koa, Next.js  
✅ **Client & Server SDKs** - Full bidirectional RDCP implementation  
✅ **Multi-Tenancy Support** - Organization, namespace, and process isolation  
✅ **Zero Configuration** - Works out of the box with sensible defaults  
✅ **TypeScript Support** - Full type definitions included  

## Protocol Compliance

Status: **Level 2: Standard** (RDCP v1.0)

- ✅ All required endpoints implemented with correct response formats
- ✅ 3 authentication security levels supported
- ✅ Multi-tenancy with standard header support
- ✅ Protocol-compliant error handling
- ✅ Client & Server SDKs; Temporary controls (TTL) promoted to core (server + adapters + client)
- ✅ Testing coverage: 201 passing tests across 25 test suites
- ℹ️ Demo app includes examples for rate limiting and audit trail

Last updated: 2025-09-20  
See [[PROTOCOL-COMPLIANCE-REPORT|Protocol Compliance Report]] for detailed analysis.


## Requirements

- **Node.js**: 16.0.0 or higher
- **Frameworks**: Express 4.18+, Fastify 4.0+, or Koa 2.0+

## License

Apache License 2.0 — see [LICENSE](https://github.com/mojoatomic/rdcp/blob/main/LICENSE) file for details.

---

## How to contribute to the docs

- Edit pages under wiki/ in this repository and open a PR
- Keep examples copy/pasteable and tested against the demo app
- Prefer linking to existing pages over duplicating content
- For advanced protocol details, link to docs/rdcp-protocol-specification.md and docs/rdcp-implementation-guide.md

## Next steps

- Read: [[AI-Agent-Quick-Reference|AI-Agent-Quick-Reference]]
- Try: [[RDCP Demo App (In-Memory Jaeger)|RDCP-Demo-App]]
- Integrate: [[Installation|Installation]] → [[Basic-Usage|Basic Usage]]
- Explore: [[Trace-Propagation-Demo|Trace Propagation Demo]]
- Deep dive: Protocol references in docs/ (advanced)
- [RDCP Protocol Specification](https://github.com/mojoatomic/rdcp/blob/main/docs/rdcp-protocol-specification.md)
  - [RDCP Implementation Guide](https://github.com/mojoatomic/rdcp/blob/main/docs/rdcp-implementation-guide.md)
