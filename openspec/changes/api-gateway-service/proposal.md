# API Gateway Service Proposal

## Purpose
Implement a centralized API Gateway service that serves as the single entry point for all client traffic to the HR management system. The gateway will handle cross-cutting concerns including security, routing, rate limiting, and observability, allowing downstream services to focus on business logic.

## Business Value
- **Enhanced Security**: Centralized authentication, authorization, and WAF protection reduces attack surface
- **Improved Reliability**: Rate limiting and circuit breaking prevent system overload
- **Better Observability**: Unified entry point enables comprehensive monitoring and tracing
- **Simplified Client Integration**: Single endpoint for all API interactions
- **Flexible Deployment**: Support for blue-green and canary deployments without client changes

## In-Scope
- JWT validation and OAuth2 scope enforcement
- Request routing to 8 downstream services (employees, org, attendance, leave, integrations, auth, etc.)
- Per-tenant rate limiting
- WAF rule execution and request normalization
- Correlation ID injection and propagation
- Traffic shifting for deployment strategies
- mTLS termination
- Request/response logging and metrics

## Out-of-Scope
- Business logic implementation
- Data persistence (except configuration)
- User authentication (delegated to Identity service)
- Service mesh functionality
- GraphQL federation
- WebSocket proxying

## Responsibilities
- Terminate client connections and proxy to downstream services
- Validate JWTs and enforce OAuth2 scopes
- Apply per-tenant rate limits
- Execute WAF rules and normalize requests
- Inject and propagate correlation IDs for distributed tracing
- Support traffic-shifting for blue-green and canary deployments

## Impacted Systems
**Upstream Dependencies:**
- Identity & Access Service (JWT validation)
- Observability Platform (OpenTelemetry)
- Secrets Management (certificates, keys)

**Downstream Services:**
- Employee Management Service
- Organization Service
- Attendance Service
- Leave Management Service
- Integration Hub Service
- Auth Service
- Two additional services (TBD)

## Acceptance Criteria
- [ ] All client requests route through the gateway to appropriate downstream services
- [ ] Invalid JWTs are rejected with 401 Unauthorized
- [ ] Rate limits are enforced per tenant with appropriate 429 responses
- [ ] WAF rules block malicious requests before reaching services
- [ ] Every request has a correlation ID for end-to-end tracing
- [ ] Traffic can be shifted between service versions without downtime
- [ ] Gateway handles 10,000+ requests/second with <50ms added latency
- [ ] All requests are logged with correlation IDs and response times
- [ ] Health checks report gateway and downstream service status
- [ ] Configuration changes apply without gateway restart