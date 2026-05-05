# API Gateway Service Specification

## Purpose
The API Gateway Service SHALL act as the central entry point for all client API traffic, providing security, routing, rate limiting, and observability capabilities while proxying requests to appropriate downstream services.

## Technologies
- **Gateway Engine**: Kong or NGINX with Lua scripting
- **Authentication**: OIDC/OAuth2 plugins
- **Policy Engine**: Open Policy Agent (OPA) - optional
- **Observability**: OpenTelemetry
- **Security**: mTLS, WAF rules
- **Configuration**: YAML/JSON-based route and policy definitions

## Components

### Gateway Core
The gateway core component SHALL:
- Accept incoming HTTP/HTTPS requests on ports 80/443
- Terminate TLS connections using configured certificates
- Route requests based on path patterns to downstream services
- Apply request/response transformations as configured

### Authentication Handler
The authentication handler SHALL:
- Extract JWT tokens from Authorization headers
- Validate JWT signatures using configured JWKS endpoints
- Verify token expiration and required claims
- Extract tenant ID and user context from tokens
- Reject invalid tokens with 401 Unauthorized responses

### Rate Limiter
The rate limiter SHALL:
- Track request counts per tenant using sliding window algorithm
- Apply configured rate limits (requests per minute/hour)
- Return 429 Too Many Requests when limits exceeded
- Include Retry-After headers in rate limit responses
- Support bypass for specific API keys or service accounts

### WAF Engine
The WAF engine SHALL:
- Inspect request headers, body, and query parameters
- Apply OWASP Core Rule Set or custom rules
- Block requests matching malicious patterns
- Normalize requests (URL decoding, header sanitization)
- Log blocked requests with violation details

### Correlation Handler
The correlation handler SHALL:
- Check for existing X-Correlation-ID header
- Generate UUID v4 correlation ID if not present
- Propagate correlation ID to all downstream requests
- Include correlation ID in all log entries
- Return correlation ID in response headers

### Traffic Manager
The traffic manager SHALL:
- Support percentage-based traffic splitting
- Route to blue/green deployment targets
- Implement canary deployment patterns
- Health check downstream services
- Remove unhealthy targets from rotation

## APIs

### Gateway Configuration API

#### GET /admin/routes
**Purpose**: Retrieve configured routes
**Input**: Query parameters for filtering (service, path pattern)
**Output**: List of ApiRouteConfig objects
**Flow**:
1. Authenticate admin request
2. Query route configuration store
3. Filter based on parameters
4. Return route list

#### POST /admin/routes
**Purpose**: Create new route configuration
**Input**: ApiRouteConfig object
**Output**: Created route with ID
**Flow**:
1. Validate route configuration
2. Check for path conflicts
3. Store configuration
4. Reload gateway routes
5. Return created route

#### PUT /admin/routes/{id}
**Purpose**: Update existing route
**Input**: Updated ApiRouteConfig object
**Output**: Updated route configuration
**Flow**:
1. Validate route exists
2. Validate new configuration
3. Update configuration
4. Reload gateway routes
5. Return updated route

#### DELETE /admin/routes/{id}
**Purpose**: Remove route configuration
**Input**: Route ID
**Output**: 204 No Content
**Flow**:
1. Validate route exists
2. Remove configuration
3. Reload gateway routes
4. Return success

### Health Check API

#### GET /health
**Purpose**: Report gateway health status
**Input**: None
**Output**: Health status with downstream service states
**Flow**:
1. Check gateway process health
2. Verify configuration loaded
3. Check downstream service health
4. Return aggregated status

### Metrics API

#### GET /metrics
**Purpose**: Export Prometheus metrics
**Input**: None
**Output**: Prometheus text format metrics
**Flow**:
1. Collect request count metrics
2. Gather latency histograms
3. Include error rates
4. Format as Prometheus text
5. Return metrics

## Data Models

### ApiRouteConfig
```yaml
id: string (UUID)
path: string (path pattern with wildcards)
target_service: string (service identifier)
methods: string[] (HTTP methods)
strip_path: boolean
preserve_host: boolean
timeout: integer (seconds)
retries: integer
plugins:
  - name: string
    config: object
```

### RateLimitPolicy
```yaml
id: string (UUID)
tenant_id: string
limit: integer
window: string (1m, 1h, 1d)
scope: string (global, user, api_key)
bypass_keys: string[]
```

### JwtValidationConfig
```yaml
issuer: string (JWT issuer URL)
jwks_uri: string (JWKS endpoint)
audience: string[]
required_claims: object
algorithms: string[] (RS256, etc.)
```

### WafRule
```yaml
id: string (UUID)
name: string
pattern: string (regex)
target: string (header, body, query)
action: string (block, log, transform)
severity: integer (1-10)
```

### CorrelationContext
```yaml
correlation_id: string (UUID)
tenant_id: string
user_id: string
timestamp: datetime
path: string
method: string
```

## Service Interactions

### Identity & Access Service
- **Protocol**: HTTPS
- **Operations**: 
  - GET /jwks.json - Retrieve JWT signing keys
  - POST /introspect - Validate opaque tokens
- **Error Handling**: Cache JWKS with 5-minute TTL, retry with exponential backoff

### Downstream Services (Employee, Org, Attendance, Leave, Integration Hub, Auth, etc.)
- **Protocol**: HTTP/HTTPS with mTLS
- **Headers Propagated**:
  - X-Correlation-ID
  - X-Tenant-ID
  - X-User-ID
  - Authorization (if service-to-service auth required)
- **Error Handling**: Circuit breaker per service, fallback to 503 Service Unavailable

### Observability Platform
- **Protocol**: OpenTelemetry Protocol (OTLP)
- **Data Sent**:
  - Request spans with timing
  - Error traces
  - Custom metrics
- **Error Handling**: Buffer traces locally if collector unavailable

### Secrets Management
- **Protocol**: HTTPS
- **Operations**:
  - GET /certificates - Retrieve TLS certificates
  - GET /keys - Retrieve signing keys
- **Error Handling**: Cache with TTL, fail closed if unavailable

## Key Flows

### Request Routing Flow
1. Client sends HTTPS request to gateway
2. Gateway terminates TLS connection
3. Extract and validate JWT token
4. Check rate limits for tenant
5. Apply WAF rules to request
6. Generate/extract correlation ID
7. Match request path to route configuration
8. Transform request if configured
9. Proxy request to downstream service
10. Return response to client with correlation ID

### Blue-Green Deployment Flow
1. Deploy new version of downstream service
2. Update route configuration with both versions
3. Set traffic split to 0% new version
4. Perform smoke tests on new version
5. Gradually increase traffic percentage
6. Monitor error rates and latency
7. Complete migration to 100% new version
8. Remove old version from configuration

### Rate Limit Enforcement Flow
1. Extract tenant ID from JWT token
2. Lookup rate limit policy for tenant
3. Check current request count in window
4. If under limit, increment counter and proceed
5. If over limit, return 429 with Retry-After header
6. Log rate limit violation
7. Update metrics for monitoring

## Requirements

### Security Requirements
- The gateway SHALL validate all JWT tokens before proxying requests
- The gateway SHALL enforce OAuth2 scopes based on endpoint configuration
- The gateway SHALL apply WAF rules to prevent common attacks
- The gateway SHALL use mTLS for communication with downstream services
- The gateway SHALL sanitize headers to prevent injection attacks

### Performance Requirements
- The gateway SHALL add no more than 50ms latency to requests
- The gateway SHALL handle 10,000+ requests per second
- The gateway SHALL maintain 99.9% availability
- The gateway SHALL cache JWT validation results for 60 seconds
- The gateway SHALL implement connection pooling for downstream services

### Observability Requirements
- The gateway SHALL generate correlation IDs for all requests
- The gateway SHALL log all requests with timing information
- The gateway SHALL export metrics in Prometheus format
- The gateway SHALL create OpenTelemetry spans for request processing
- The gateway SHALL include tenant ID in all log entries

### Reliability Requirements
- The gateway SHALL implement circuit breakers for downstream services
- The gateway SHALL retry failed requests with exponential backoff
- The gateway SHALL health check downstream services every 10 seconds
- The gateway SHALL gracefully handle configuration updates
- The gateway SHALL queue requests during brief downstream outages