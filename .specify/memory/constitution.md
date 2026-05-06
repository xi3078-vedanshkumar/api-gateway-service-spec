# API Gateway Service — Specification Constitution

Purpose
- Provide cross-cutting entry point for all client traffic, routing to downstream bounded-context services while enforcing security, reliability, and observability.

Quality Principles
- Security-first by default: mTLS to downstream, JWT validation with OIDC/OAuth2, WAF pre-filtering, least-privilege secrets.
- Reliability and safety: idempotent proxying, safe timeouts/retries, circuit breaking, health checks, and gradual rollouts (blue/green, canary).
- Observability everywhere: distributed tracing (OpenTelemetry), structured logs, metrics with per-tenant granularity, correlation ID propagation.
- Consistency: uniform headers, error handling posture, and rate-limiting semantics across all routes/tenants.
- Backward compatibility: additive-only config changes to routes and policies by default; non-breaking migrations for plugins and formats.
- Performance: low-latency path; no heavyweight synchronous work in the hot path; cache JWKS and authorization metadata where safe.

Guardrails for Technical Decisions
- Gateway runtime: Kong Gateway or NGINX with Lua. Final selection must support: OIDC/OAuth2, per-tenant rate limiting, WAF, OpenTelemetry, canary/weighted upstreams. Decision must document trade-offs and plugins/modules used.
- Policy engine: OPA integration is optional; only introduce if complexity warrants central policy evaluation.
- Configuration management: Prefer declarative, GitOps-managed configuration stored in version control. Changes are reviewed and roll forward/back via CI/CD.
- Cryptography and identity: Use standard OIDC/OAuth2. JWT validation must use issuer and JWKS. Scope enforcement must be explicit and auditable. No custom crypto.
- Secrets: Integrate with a standard secrets manager. Never commit secrets to VCS. Rotate regularly.
- Observability stack: Use OpenTelemetry SDK/exporter compatible with existing Observability pipeline. Emit trace/span, logs, and RED metrics. Include X-Correlation-ID.
- Traffic management: Support blue/green and canary via weighted upstreams or traffic-shifting rules. Default to safe, gradual rollout; automated rollback triggers are allowed but must be human-reviewed.
- Compatibility: Run containerized; orchestrator-agnostic, but Kubernetes compatibility required. Configurable via environment and mounted config files.
- Performance budgets: Keep gateway-added p95 overhead low (TBD by performance tests). Avoid excessive synchronous external calls on request path.

Testing & Validation
- Unit: routing decisions, header transforms, JWT validation, scope checks, rate limit calculations, WAF rule matching (where unit-testable).
- Integration: mTLS to each downstream target, JWKS refresh, OIDC/OAuth2 flows, rate-limiting behavior under load, correlation ID propagation, OpenTelemetry exports.
- Security: WAF efficacy tests, fuzzing for normalization bypass, JWT tampering/expired token tests, scope-violation tests, TLS/mTLS enforcement.
- Performance: load/regression tests to validate latency overhead and throughput targets; validate impact of canary rules.
- Resilience: fault injection for downstream timeouts/5xx, circuit breaking, retry limits, rollout/rollback.
- Compliance: logging/PII handling aligns with org policies. Redaction/anonymization for logs as required.

Developer & Operator Experience
- Clear configuration schemas for ApiRouteConfig, RateLimitPolicy, JwtValidationConfig, WafRule, CorrelationContext.
- Consistent error posture and headers; correlation IDs always returned.
- Runbooks for rollout, rollback, key rotation, and emergency WAF toggles.
- Dashboards and alerts are part of “definition of done.”

Open Questions / TODO
- Final gateway choice (Kong vs NGINX+Lua).
- Tenant identity claim name in JWT (e.g., tenant_id, tid) and fallback rules.
- SLO/SLA numbers for latency, availability, and rate-limiting headers format.
- Exact error response schema and localization needs.

---