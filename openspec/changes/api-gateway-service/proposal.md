Title: API Gateway Service — Technical Proposal

Purpose and business value
- Acts as the single, secure entry point for all client traffic into the platform.
- Centralizes cross-cutting concerns: authentication, authorization, rate limiting, WAF, request normalization, observability, and safe rollout via blue-green/canary routing.
- Reduces duplication across bounded-context services (Employees, Org, Attendance, Leave, Integration Hub) and protects downstreams from malformed or abusive traffic.
- Improves reliability and operability with standardized correlation/tracing (OpenTelemetry) and consistent error surfaces.

In scope
- HTTP(S) termination and proxying to downstream services:
  - ANY /employees/**
  - ANY /org/**
  - ANY /attendance/**
  - ANY /leave/**
  - ANY /integrations/**
- Security:
  - JWT validation (OIDC), OAuth2 scope enforcement.
  - Optional policy checks via OPA (if configured).
  - mTLS between gateway and downstream services; TLS for client connections.
- Safety:
  - WAF rule evaluation and request normalization.
  - Per-tenant rate limiting and burst control.
- Observability:
  - Inject and propagate X-Correlation-ID.
  - Distributed tracing/metrics/logs via OpenTelemetry.
- Progressive delivery:
  - Blue-green and canary traffic shifting at route-level.

Out of scope
- Domain business logic for Employees, Org, Attendance, Leave, Integrations, or Auth.
- Managing user identity issuance (IdP duties) beyond JWT verification.
- Direct database persistence or data transformation beyond normalization needed for routing/security.
- Long-lived sessions or WebSocket upgrades (unless explicitly enabled in future changes; TODO).
- Caching of responses (not part of this change; TODO evaluate separately).

Responsibilities (summary)
- Terminate and authenticate requests, authorize scopes and policies, enforce per-tenant rate limits.
- Detect and filter malicious traffic via WAF; normalize inputs before routing.
- Route to bounded-context services over mTLS; propagate correlation and tracing context.
- Support controlled rollouts with traffic splitting per route.

Impacted and depending systems
- Upstream/infra dependencies:
  - Identity & Access (OIDC/JWT validation and scopes)
  - Observability stack (OpenTelemetry backends)
  - Secrets Management (TLS keys/certs, OIDC config)
- Downstream (proxy targets):
  - Employees Service
  - Org Service
  - Attendance Service
  - Leave Service
  - Integration Hub
  - Other bounded-context services (not enumerated here; TODO as routes are added)

Acceptance criteria
- Routing and security
  - Given a valid JWT with required OAuth2 scopes
    - When a client calls ANY /employees/** (or /org/**, /attendance/**, /leave/**, /integrations/**)
    - Then the request is routed to the correct downstream service over mTLS, with Authorization stripped or forwarded per policy, and a 2xx/3xx/4xx/5xx from downstream is proxied back preserving status and content-type.
  - Given an invalid/missing JWT
    - When a client calls any routed path
    - Then the gateway rejects with 401 (invalid/missing) or 403 (insufficient scopes) without contacting downstreams.
- WAF and normalization
  - Given a request violating a WAF rule or containing disallowed patterns
    - When the request reaches the WAF phase
    - Then the gateway returns 403, logs a security event, and does not forward downstream.
- Rate limiting (per-tenant)
  - Given a tenant exceeds the configured per-tenant rate/burst
    - When additional requests arrive within the window
    - Then the gateway returns 429 with standard retry headers; downstream is not invoked.
- Observability and correlation
  - Given any incoming request with/without X-Correlation-ID
    - When processed
    - Then outbound request includes the propagated or newly generated X-Correlation-ID, and trace/span context is exported via OpenTelemetry; logs/metrics include route, tenant, and upstream target labels.
- Progressive delivery
  - Given a route configured for canary or blue-green
    - When requests arrive
    - Then traffic is split according to configured weights or selectors; rollbacks can be performed by updating weights to 0/100 without downtime.
- mTLS
  - All upstream connections to downstream services succeed only with valid client certs; failures are surfaced as 502/503 with clear error classification in logs.
- Data models used by the gateway are materialized/configured:
  - ApiRouteConfig, RateLimitPolicy, JwtValidationConfig, WafRule, CorrelationContext are maintained and auditable.

Related features
- F-01, F-02