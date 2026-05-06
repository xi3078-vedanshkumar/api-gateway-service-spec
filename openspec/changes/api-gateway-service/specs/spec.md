Title: API Gateway Service — Behavior Specification

## Purpose
The API Gateway Service provides a secure, observable, and reliable entry point that routes client requests to bounded-context services while enforcing JWT validation, OAuth2 scope authorization, per-tenant rate limits, WAF protections, request normalization, correlation propagation, and progressive delivery (blue-green/canary).

## Technologies and runtime stack
- Gateway: Kong or NGINX with Lua
- Security: OIDC/OAuth2 plugins (JWT validation, scope checks), optional OPA for policy decisions
- Transport security: TLS for clients, mTLS to downstream services
- Observability: OpenTelemetry for traces/metrics/logs
- Configuration models: ApiRouteConfig, RateLimitPolicy, JwtValidationConfig, WafRule, CorrelationContext

## Components (within the gateway)
- HTTP Listener/SSL terminator
- Request normalization and WAF filter
- Authentication (JWT validation via OIDC)
- Authorization (OAuth2 scope enforcement; optional OPA policy evaluate)
- Tenant rate limiter (per-tenant)
- Correlation/Tracing middleware (X-Correlation-ID + OTel context)
- Router and upstream proxy (mTLS-enabled)
- Progressive delivery controller (blue-green/canary traffic shaping)
- Telemetry exporters (OTel)
- Secrets loader (certs/keys, OIDC endpoints) from platform secrets management

## APIs (proxied route groups)
For each route group, the gateway SHALL:
- Require Authorization: Bearer <JWT> except for explicitly exempted paths (none defined here).
- Validate JWT (issuer/audience/signature/