# API Gateway Service — Functional Specification

Summary (What and Why)
- The API Gateway is the infrastructure entry point for all client traffic. It terminates client connections, applies cross-cutting concerns (authN/Z, WAF, per-tenant rate limits, observability), and proxies to downstream services.
- Why: centralize security and reliability controls, standardize client experience, and enable safe rollouts.

In-Scope (Responsibilities)
- Terminate inbound connections and route to 8+ downstream bounded-context services (e.g., Employees, Org, Attendance, Leave, Integrations, Auth, etc.).
- JWT validation, OAuth2 scope enforcement.
- Per-tenant rate limiting.
- WAF rules and request normalization pre-processing.
- Correlation ID injection/propagation via X-Correlation-ID; distributed tracing via OpenTelemetry.
- Traffic controls for blue/green and canary deployments (weighted routing).
- mTLS for upstream/downstream as applicable.

Out-of-Scope (Non-Goals)
- Implementing business/domain logic of downstream services.
- Persistent data storage beyond configuration/state required by the gateway runtime.
- Token issuance or identity provider responsibilities (delegated to Identity & Access).
- Long-running background processing.

Actors and Integrations
- External Clients: public/partner apps invoking organization APIs.
- Identity & Access: OIDC/OAuth2 provider and JWKS source.
- Secrets Management: stores keys, certificates, tokens.
- Observability: OpenTelemetry collectors, logging, metric backends.
- Downstream Services: Employees, Org, Attendance, Leave, Integration Hub, Auth, etc.

User Stories
- As a client, I can call downstream services via stable routes so that I don’t need to know service internals.
- As a tenant admin, I need per-tenant rate limits enforced so that my tenant’s usage is contained.
- As a security engineer, I want JWTs validated and scopes enforced before hitting downstreams.
- As an SRE, I want correlation IDs and traces propagated to debug distributed issues.
- As a release manager, I can shift a percentage of traffic to a new version (canary) and roll back if needed.
- As an on-call engineer, I need WAF rules to block known bad patterns quickly.

Scenarios
- Happy path: Valid JWT, within rate limits, request passes WAF, routed to target, response proxied back, correlation ID preserved.
- Invalid JWT: JWT missing/expired/invalid signature → 401; do not forward to downstream.
- Insufficient scope: JWT valid but lacks required scope → 403.
- Rate-limit exceeded: Tenant exceeds configured policy → 429 with standard rate-limit headers (TBD).
- WAF block: Malicious pattern matched → 403; body indicates blocked by policy.
- Correlation: Missing X-Correlation-ID → generate; otherwise propagate; always echo in response header.
- Canary: With weighted routing configured, N% of eligible requests are routed to the canary upstream.
- mTLS failure: Handshake errors → fail fast with 502/503 posture; do not downgrade to plaintext.
- Downstream timeout: Respect configured timeout/retry policy; no unbounded retries.

Constraints
- Gateway runtime must be Kong or NGINX+Lua with plugins/modules providing OIDC/OAuth2, WAF, RL, OpenTelemetry, and traffic splitting.
- Configuration must be declarative and reviewable; changes roll out via CI/CD.
- No custom cryptography; standard OIDC/OAuth2 and JWKS.
- Observability must integrate with OpenTelemetry pipeline.
- Avoid backward-incompatible route changes without migration plan.

Acceptance Criteria
- JWT validation: Issuer and JWKS discovery are configurable; invalid tokens 401, valid tokens without scope 403.
- Scope mapping: Each protected route declares required scopes; enforcement occurs before proxying.
- Rate limiting: Policies are per-tenant; exceeding policy returns 429 and includes standard headers (names TBD).
- WAF: Requests matching enabled WAF rules are blocked with 403; logging includes correlation ID.
- Correlation/tracing: Every request has an X-Correlation-ID; traces/spans exported via OpenTelemetry.
- Routing: Requests reach correct downstream per configured ApiRouteConfig; path/host-based routing supported.
- Traffic shifting: Weighted routing configurable per route/service to support blue/green and canary.
- mTLS: Downstream connections enforce mTLS as configured; failures do not downgrade silently.
- Auditability: Config changes are traceable to commits; runtime exposes non-sensitive status for health checks.

Data Models (Top-Level)
- ApiRouteConfig
  - id, name, hosts[], paths[], methods[], strip_path (bool), upstream_service_ref, plugins[], auth_required (bool), required_scopes[] (if applicable)
  - TODO: finalize exact field names per chosen gateway’s declarative schema.
- RateLimitPolicy
  - id, tenant_id, window (e.g., 1s/1m), limit, burst (optional), identifier_strategy (e.g., from JWT claim), headers_enabled (bool)
  - TODO: confirm tenant claim name and header format.
- JwtValidationConfig
  - issuer, jwks_uri, audiences[], clock_skew_s, required_scopes_map{route: scopes[]}, cache_ttl_s
  - TODO: define discovery vs static configuration.
- WafRule
  - id, rule_set (e.g., OWASP CRS), action (block|challenge|log), match (pattern/category), exclusions[]
  - TODO: document rule update and emergency override process.
- CorrelationContext
  - correlation_id, source (generated|propagated), sampling (trace flags), tenant_id (if available)
  - TODO: confirm extraction rules and header canonicalization.

Interfaces and Configuration
- Client-facing API surface: proxied routes under organization API domains/paths; stable and documented entry points for each downstream.
- Administrative configuration: managed declaratively (YAML/JSON) via GitOps; runtime reconciles config. Optional Admin API/UI if supported by chosen gateway (not required by this spec).
- Observability endpoints: health, metrics; tracing emission via OpenTelemetry.

Dependencies
- Identity & Access (OIDC/OAuth2, JWKS)
- Observability (OTel collectors, logging, metrics)
- Secrets management (certs, keys, tokens)
- Downstream services: Employees, Org, Attendance, Leave, Integration Hub, Auth, etc.

Risks & Mitigations (Selected)
- JWKS outages → cache keys with sensible TTL; circuit breaker for auth upstream.
- Misconfigured scopes → configuration validation and pre-deploy tests.
- WAF false positives → staged deploy