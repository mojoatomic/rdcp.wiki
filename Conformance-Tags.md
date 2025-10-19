# RDCP Conformance Tags

Profiles
- basic, standard, enterprise

Auth methods
- api-key, bearer, mtls, hybrid

Capabilities
- tenant, ttl, audit, rate-limit, jwks, metrics

Areas
- control, put, schema, client, keyring, admin, integration, etag, util, otel

Selection
- Include tags: run tests that match at least one included tag
- Exclude tags: skip tests that match any excluded tag
- Discovery defaults to allowing profile + advertised capabilities; unknown environments allow all tags
