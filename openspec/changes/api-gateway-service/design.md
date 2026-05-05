# API Gateway Service - Technical Design

## Architecture Overview
The API Gateway Service implements a reverse proxy pattern with embedded cross-cutting concern handlers. Built on Kong or NGINX with Lua extensions, it provides a plugin-based architecture for extensibility.

## Component Design

### Core Gateway Engine
- **Technology**: Kong (preferred) or NGINX with OpenResty
- **Configuration**: Declarative YAML/JSON loaded at startup
- **Hot Reload**: Configuration changes via admin API without restart
- **Connection Handling**: Event-driven with worker processes

### Plugin Architecture
```
Request Flow:
Client -> TLS Termination -> Authentication -> Rate Limiting -> WAF -> 
Correlation -> Routing -> Transform -> Downstream Service
```

Each plugin implements standard interface:
- `access()` - Pre-proxy processing
- `body_filter()` - Response transformation
- `log()` - Post-processing logging

### Data Storage
- **Route Configuration**: In-memory with Redis backup
- **Rate Limit Counters**: Redis with sliding window
- **JWT Cache**: Local LRU cache with Redis L2
- **Metrics**: In-memory aggregation, periodic flush

## API Design Decisions

### RESTful Admin API
- Follows REST conventions for CRUD operations
- JSON request/response bodies
- Standard HTTP status codes
- Pagination for list endpoints

### Gateway Proxy Behavior
- Preserves original headers unless configured otherwise
- Adds gateway-specific headers (X-Gateway-Time, etc.)
- Streams large request/response bodies
- Supports WebSocket upgrade (future)

## Data Flow

### Inbound Request Processing
1. NGINX accepts connection on port 443
2. TLS handshake with SNI-based cert selection
3. Request passed to Lua handler chain
4. JWT extracted and validated against cached JWKS
5. Tenant ID extracted for rate limiting lookup
6. Rate limit checked in Redis sliding window
7. WAF rules applied via ModSecurity integration
8. Correlation ID generated/propagated
9. Route matched using radix tree
10. Request queued for upstream

### Outbound Response Processing
1. Response received from upstream
2. Response headers modified (CORS, security)
3. Response body transformed if configured
4. Metrics updated (latency, status code)
5. Access log written with correlation ID
6. Response sent to client

## Security Architecture

### Defense in Depth
- **Layer 1**: TLS 1.2+ with strong ciphers
- **Layer 2**: WAF with OWASP Core Rule Set
- **Layer 3**: JWT validation with signature verification
- **Layer 4**: OAuth2 scope enforcement
- **Layer 5**: Rate limiting per tenant
- **Layer 6**: mTLS to downstream services

### Secret Management
- TLS certificates auto-renewed via ACME
- JWT signing keys rotated every 30 days
- Service credentials in HashiCorp Vault
- No secrets in configuration files

## Scalability Design

### Horizontal Scaling
- Stateless gateway instances
- Shared Redis for state
- Load balancer with health checks
- Auto-scaling based on CPU/memory

### Performance Optimizations
- Connection pooling to downstream services
- JWT validation result caching
- Compiled Lua bytecode
- Zero-copy proxying for large payloads
- HTTP/2 multiplexing

## High Availability

### Redundancy
- Multiple gateway instances across AZs
- Redis Sentinel for cache HA
- Health check endpoints for load balancers
- Graceful shutdown with connection draining

### Circuit Breakers
- Per-service circuit breakers
- Failure threshold: 50% errors in 10 seconds
- Half-open state after 30 seconds
- Fallback to 503 Service Unavailable

## Monitoring & Observability

### Metrics Collection
- Request rate by service/endpoint
- Latency percentiles (p50, p95, p99)
- Error rates by category
- Rate limit violations
- Circuit breaker state

### Distributed Tracing
- OpenTelemetry SDK integration
- Span per plugin execution
- Baggage propagation for tenant context
- Sampling at 1% for high-volume endpoints

### Logging Strategy
- Structured JSON logs
- Correlation ID in every entry
- Log levels: ERROR, WARN, INFO
- Access logs with request/response details
- Audit logs for configuration changes

## Deployment Architecture

### Container Deployment
```dockerfile
FROM kong:3.5-alpine
COPY plugins /usr/local/kong/plugins
COPY config/kong.yml /etc/kong/kong.yml
```

### Kubernetes Resources
- Deployment with 3+ replicas
- Service with ClusterIP
- Ingress for external access
- ConfigMap for configuration
- Secret for sensitive data
- HorizontalPodAutoscaler

### Blue-Green Deployment
- Route weights in configuration
- Gradual traffic shift
- Automated rollback on errors
- Smoke test endpoints

## Configuration Management

### Route Configuration Schema
```yaml
services:
  - name: employee-service
    url: http://employee-service.default.svc.cluster.local
    routes:
      - paths: ["/api/v1/employees"]
        methods: ["GET", "POST", "PUT", "DELETE"]
        plugins:
          - name: jwt-auth
            config:
              required_scopes: ["employees:read", "employees:write"]
          - name: rate-limit
            config:
              minute: 100
              hour: 1000
```

### Environment-Specific Config
- Development: Relaxed rate limits, verbose logging
- Staging: Production-like with test endpoints
- Production: Strict security, optimized performance

## Error Handling

### Client Errors (4xx)
- 400: Malformed request
- 401: Invalid/missing JWT
- 403: Insufficient scopes
- 404: Route not found
- 429: Rate limit exceeded

### Server Errors (5xx)
- 502: Downstream service error
- 503: Circuit breaker open
- 504: Downstream timeout

### Error Response Format
```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Too many requests",
    "correlation_id": "550e8400-e29b-41d4-a716-446655440000",
    "retry_after": 60
  }
}
```