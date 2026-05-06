# API Gateway Service Technical Plan

## Architecture Overview

### Component Architecture
```
┌─────────────────┐     ┌──────────────────┐     ┌─────────────────┐
│   Load Balancer │────▶│  API Gateway     │────▶│ Downstream      │
│   (L4/L7)       │     │  (Kong/NGINX)    │     │ Services        │
└─────────────────┘     └──────────────────┘     └─────────────────┘
                               │
                    ┌──────────┴──────────┐
                    │                     │
              ┌─────▼──────┐      ┌──────▼─────┐
              │   Redis     │      │ PostgreSQL │
              │ (Rate Limit)│      │  (Config)  │
              └─────────────┘      └────────────┘
```

### Technology Stack
- **Core Gateway**: Kong Gateway 3.x or NGINX Plus with njs
- **Service Mesh**: Optional Istio/Linkerd integration
- **Configuration**: Kubernetes CRDs + Helm charts
- **Observability**: OpenTelemetry SDK + Prometheus exporters
- **Security**: Kong OIDC plugin or NGINX JWT module + OPA

## Detailed Design

### Route Configuration Schema
```yaml
apiVersion: gateway.company.com/v1
kind: ApiRoute
metadata:
  name: employee-service-routes
spec:
  host: api.company.com
  routes:
    - path: /employees/*
      methods: ["GET", "POST", "PUT", "DELETE"]
      backend:
        service: employee-service
        port: 8080
      security:
        jwt:
          required: true
          scopes: ["read:employees", "write:employees"]
      rateLimit:
        requests: 1000
        window: 60s
        keyBy: tenant
```

### Security Implementation

#### JWT Validation Flow
1. Extract token from Authorization header
2. Fetch JWKS from Identity service (cached)
3. Verify signature, exp, iat, iss, aud claims
4. Extract tenant_id and user_id from claims
5. Validate required scopes against route config
6. Inject validated claims as headers

#### WAF Rules Configuration
```lua
-- NGINX njs example
function validateRequest(r) {
    // SQL injection patterns
    const sqlPatterns = /(\b(union|select|insert|update|delete|drop)\b)/i;
    
    // XSS patterns  
    const xssPatterns = /<script|javascript:|onerror=/i;
    
    // Check all parameters
    const params = r.args;
    for (let key in params) {
        if (sqlPatterns.test(params[key]) || xssPatterns.test(params[key])) {
            r.return(403, "Forbidden: Potential injection detected");
            return;
        }
    }
}
```

### Rate Limiting Architecture

#### Redis Data Structure
```
rate_limit:{tenant_id}:{route}:{window} -> counter
rate_limit:quota:{tenant_id}:{period} -> remaining
```

#### Sliding Window Implementation
```python
def check_rate_limit(tenant_id, route, limit, window):
    key = f"rate_limit:{tenant_id}:{route}:{time_bucket}"
    
    pipe = redis.pipeline()
    pipe.incr(key)
    pipe.expire(key, window)
    counter = pipe.execute()[0]
    
    if counter > limit:
        return False, get_retry_after(key)
    return True, None
```

### Observability Design

#### Correlation ID Injection
```nginx
# NGINX configuration
set $correlation_id $http_x_correlation_id;
if ($correlation_id = "") {
    set $correlation_id $request_id;
}

proxy_set_header X-Correlation-ID $correlation_id;
```

#### OpenTelemetry Integration
```go
// Kong plugin example
func (p *Plugin) Access(kong *pdk.PDK) {
    ctx := context.Background()
    tracer := otel.Tracer("api-gateway")
    
    ctx, span := tracer.Start(ctx, "gateway.request",
        trace.WithAttributes(
            attribute.String("http.method", kong.Request.GetMethod()),
            attribute.String("http.route", kong.Request.GetPath()),
            attribute.String("tenant.id", extractTenantID(kong)),
        ),
    )
    defer span.End()
}
```

### Traffic Management

#### Blue-Green Deployment
```yaml
# Route with header-based routing
- path: /employees/*
  matches:
    - headers:
        x-version: green
      backend:
        service: employee-service-green
    - backend:
        service: employee-service-blue
```

#### Circuit Breaker Configuration
```yaml
circuitBreaker:
  errorThreshold: 50  # percentage
  timeout: 30s
  checkInterval: 5s
  minRequests: 10
  successThreshold: 5
```

## API Specifications

### Gateway Admin API
```yaml
openapi: 3.0.0
paths:
  /admin/routes:
    get:
      summary: List all configured routes
      responses:
        200:
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Route'
    
  /admin/routes/{routeId}:
    put:
      summary: Update route configuration
      parameters:
        - name: routeId
          in: path
          required: true
      requestBody:
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RouteConfig'
```

### Client-Facing Headers
```
Request Headers:
  Authorization: Bearer <jwt>
  X-Correlation-ID: <uuid>
  X-Tenant-ID: <tenant>
  X-API-Key: <key>

Response Headers:
  X-Correlation-ID: <uuid>
  X-RateLimit-Limit: 1000
  X-RateLimit-Remaining: 999
  X-RateLimit-Reset: 1640995200
```

## Data Models

### Core Entities
```typescript
interface ApiRouteConfig {
  id: string;
  path: string;
  methods: HttpMethod[];
  backend: BackendConfig;
  security: SecurityConfig;
  rateLimit: RateLimitConfig;
  transforms: TransformConfig[];
  metadata: Record<string, any>;
}

interface RateLimitPolicy {
  id: string;
  tenantId: string;
  tier: 'basic' | 'premium' | 'enterprise';
  limits: {
    perSecond?: number;
    perMinute?: number;
    perHour?: number;
    perDay?: number;
  };
  quotas: {
    daily?: number;
    monthly?: number;
  };
}

interface JwtValidationConfig {
  issuer: string;
  audience: string[];
  jwksUri: string;
  algorithms: string[];
  clockSkew: number;
  requiredClaims: string[];
}

interface WafRule {
  id: string;
  name: string;
  pattern: string;
  action: 'block' | 'log' | 'challenge';
  severity: 'low' | 'medium' | 'high' | 'critical';
  enabled: boolean;
}

interface CorrelationContext {
  correlationId: string;
  tenantId: string;
  userId: string;
  sessionId: string;
  traceId: string;
  spanId: string;
}
```

## Integration Points

### Upstream Dependencies
- **Identity & Access Service**
  - JWKS endpoint: `GET /auth/.well-known/jwks.json`
  - Token introspection: `POST /auth/introspect`
  - Tenant validation: `GET /auth/tenants/{id}/validate`

- **Observability Platform**
  - OpenTelemetry Collector: `grpc://otel-collector:4317`
  - Prometheus metrics: `http://gateway:9090/metrics`
  - Log aggregation: Fluentd sidecar → Elasticsearch

- **Secrets Management**
  - Kubernetes Secrets for TLS certificates
  - HashiCorp Vault for API keys and tokens
  - Automated rotation via cert-manager

### Downstream Services
All downstream services must:
- Accept and propagate X-Correlation-ID
- Implement health check endpoints
- Provide OpenAPI specifications
- Support graceful shutdown

## Deployment Architecture

### Kubernetes Resources
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-gateway
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    spec:
      containers:
      - name: gateway
        image: kong:3.4-alpine
        resources:
          requests:
            memory: "256Mi"
            cpu: "100m"
          limits:
            memory: "512Mi"
            cpu: "500m"
        livenessProbe:
          httpGet:
            path: /health
            port: 8001
        readinessProbe:
          httpGet:
            path: /ready
            port: 8001
```

### High Availability Setup
- Minimum 3 replicas across availability zones
- Pod disruption budget: maxUnavailable=1
- Anti-affinity rules to spread pods
- HPA based on CPU and custom metrics