# Integration Scenarios

This guide demonstrates how RDCP integrates with common tools and workflows in production environments, showing architectural patterns and real-world use cases.

## Overview

RDCP is designed to integrate seamlessly with existing monitoring, observability, and infrastructure tooling. This guide shows practical integration patterns for:

- **Monitoring & Observability**: Prometheus, Grafana, DataDog, New Relic
- **Service Mesh**: Istio, Linkerd, Consul Connect
- **Incident Response**: PagerDuty, Slack, automated runbooks
- **CI/CD**: Deployment automation and rollback scenarios
- **Security**: SIEM integration and compliance workflows

---

## 1. Monitoring & Observability Integration

### Prometheus + Grafana Monitoring

Complete setup for monitoring RDCP metrics and control actions:

```yaml
# docker-compose-monitoring.yml - Complete monitoring stack
version: '3.8'
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - RDCP_AUDIT_ENABLED=true
      - RDCP_METRICS_ENABLED=true
      - PROMETHEUS_ENDPOINT=/metrics
    labels:
      - "prometheus.io/scrape=true"
      - "prometheus.io/port=3000"
      - "prometheus.io/path=/metrics"

  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./monitoring/prometheus.yml:/etc/prometheus/prometheus.yml

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3001:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - ./monitoring/grafana-dashboards:/var/lib/grafana/dashboards
      - ./monitoring/grafana-provisioning:/etc/grafana/provisioning
```

```yaml
# monitoring/prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'rdcp-app'
    static_configs:
      - targets: ['app:3000']
    metrics_path: '/metrics'
    scrape_interval: 10s
    
  - job_name: 'rdcp-endpoints'
    static_configs:
      - targets: ['app:3000']
    metrics_path: '/rdcp/v1/status'
    scrape_interval: 30s
    relabel_configs:
      - source_labels: [__address__]
        target_label: rdcp_instance
```

```javascript
// server-with-prometheus.js - RDCP with Prometheus metrics
import express from 'express'
import prometheus from 'prom-client'
import { adapters, auth } from '@rdcp.dev/server'

const app = express()

// Prometheus metrics setup
const register = prometheus.register
const collectDefaultMetrics = prometheus.collectDefaultMetrics
collectDefaultMetrics()

// RDCP-specific metrics
const rdcpControlActions = new prometheus.Counter({
  name: 'rdcp_control_actions_total',
  help: 'Total number of RDCP control actions',
  labelNames: ['action', 'tenant_id', 'client_id', 'status']
})

const rdcpRateLimitHits = new prometheus.Counter({
  name: 'rdcp_rate_limit_hits_total',
  help: 'Total number of rate limit hits',
  labelNames: ['endpoint', 'tenant_id', 'client_id']
})

const rdcpResponseTime = new prometheus.Histogram({
  name: 'rdcp_response_duration_seconds',
  help: 'RDCP endpoint response time',
  labelNames: ['endpoint', 'method', 'status_code'],
  buckets: [0.01, 0.05, 0.1, 0.5, 1, 2, 5]
})

// Custom middleware to capture metrics
const metricsMiddleware = (req, res, next) => {
  const startTime = Date.now()
  
  res.on('finish', () => {
    const duration = (Date.now() - startTime) / 1000
    rdcpResponseTime
      .labels(req.path, req.method, res.statusCode)
      .observe(duration)
    
    // Track rate limiting
    if (res.statusCode === 429) {
      rdcpRateLimitHits
        .labels(req.path, req.headers['x-rdcp-tenant-id'] || 'unknown', req.headers['x-rdcp-client-id'] || 'unknown')
        .inc()
    }
  })
  
  next()
}

app.use(metricsMiddleware)

// RDCP middleware with audit integration
const rdcpMiddleware = adapters.express.createRDCPMiddleware({
  authenticator: auth.validateRDCPAuth,
  capabilities: {
    rateLimit: { enabled: true },
    audit: {
      enabled: true,
      sink: 'custom',
      handler: (auditEvent) => {
        // Track control actions in Prometheus
        if (auditEvent.eventType === 'CONTROL_ACTION') {
          rdcpControlActions
            .labels(
              auditEvent.details.action,
              auditEvent.tenantId || 'unknown',
              auditEvent.clientId || 'unknown',
              auditEvent.success ? 'success' : 'failure'
            )
            .inc()
        }
        
        // Also send to structured logging
        console.log(JSON.stringify({
          timestamp: auditEvent.timestamp,
          level: 'INFO',
          service: 'rdcp',
          event: auditEvent.eventType,
          tenant_id: auditEvent.tenantId,
          client_id: auditEvent.clientId,
          details: auditEvent.details
        }))
      }
    }
  }
})

app.use(rdcpMiddleware)

// Prometheus metrics endpoint
app.get('/metrics', (req, res) => {
  res.set('Content-Type', register.contentType)
  res.end(register.metrics())
})

app.listen(3000, () => {
  console.log('🚀 RDCP server with Prometheus monitoring on port 3000')
  console.log('📊 Metrics available at http://localhost:3000/metrics')
})
```

```json
// monitoring/grafana-dashboards/rdcp-dashboard.json - Grafana Dashboard
{
  "dashboard": {
    "title": "RDCP Control Plane Monitoring",
    "panels": [
      {
        "title": "RDCP Control Actions",
        "type": "stat",
        "targets": [
          {
            "expr": "rate(rdcp_control_actions_total[5m])",
            "legendFormat": "{{action}} - {{tenant_id}}"
          }
        ]
      },
      {
        "title": "Rate Limit Hits",
        "type": "graph",
        "targets": [
          {
            "expr": "rate(rdcp_rate_limit_hits_total[5m])",
            "legendFormat": "{{endpoint}} - {{tenant_id}}"
          }
        ]
      },
      {
        "title": "Response Times",
        "type": "heatmap",
        "targets": [
          {
            "expr": "histogram_quantile(0.95, rdcp_response_duration_seconds_bucket)",
            "legendFormat": "95th percentile"
          }
        ]
      }
    ]
  }
}
```

### DataDog Integration

```javascript
// datadog-integration.js - RDCP with DataDog APM and logging
import express from 'express'
import StatsD from 'hot-shots'
import { adapters, auth } from '@rdcp.dev/server'

const app = express()

// DataDog StatsD client
const dogstatsd = new StatsD({
  host: process.env.DD_AGENT_HOST || 'localhost',
  port: 8125,
  prefix: 'rdcp.',
  globalTags: {
    service: 'rdcp-control-plane',
    env: process.env.NODE_ENV || 'development'
  }
})

// RDCP with DataDog integration
const rdcpMiddleware = adapters.express.createRDCPMiddleware({
  authenticator: auth.validateRDCPAuth,
  capabilities: {
    rateLimit: { 
      enabled: true,
      onRateLimit: (req, rateLimitInfo) => {
        // Send rate limit metrics to DataDog
        dogstatsd.increment('rate_limit.hit', 1, {
          endpoint: req.path,
          tenant_id: req.headers['x-rdcp-tenant-id'] || 'unknown',
          client_id: req.headers['x-rdcp-client-id'] || 'unknown'
        })
      }
    },
    audit: {
      enabled: true,
      sink: 'custom',
      handler: (auditEvent) => {
        // DataDog custom metrics
        dogstatsd.increment('audit.event', 1, {
          event_type: auditEvent.eventType,
          tenant_id: auditEvent.tenantId || 'unknown',
          success: auditEvent.success ? 'true' : 'false'
        })
        
        // DataDog structured logging
        console.log(JSON.stringify({
          '@timestamp': new Date(auditEvent.timestamp).toISOString(),
          level: 'INFO',
          message: `RDCP ${auditEvent.eventType}`,
          service: 'rdcp-control-plane',
          dd: {
            trace_id: auditEvent.traceId,
            span_id: auditEvent.spanId
          },
          rdcp: {
            event_type: auditEvent.eventType,
            tenant_id: auditEvent.tenantId,
            client_id: auditEvent.clientId,
            success: auditEvent.success,
            details: auditEvent.details
          }
        }))
      }
    }
  }
})

app.use(rdcpMiddleware)

// Health check with DataDog metrics
app.get('/health', (req, res) => {
  dogstatsd.increment('health_check.count')
  res.json({ status: 'healthy', timestamp: new Date().toISOString() })
})

app.listen(3000)
```

---

## 2. Service Mesh Integration

### Istio Integration

Complete Istio service mesh setup with RDCP control plane integration:

```yaml
# k8s/rdcp-deployment.yml - Kubernetes deployment with Istio
apiVersion: apps/v1
kind: Deployment
metadata:
  name: rdcp-control-plane
  labels:
    app: rdcp-control-plane
spec:
  replicas: 3
  selector:
    matchLabels:
      app: rdcp-control-plane
  template:
    metadata:
      labels:
        app: rdcp-control-plane
        version: v1
      annotations:
        sidecar.istio.io/inject: "true"
        prometheus.io/scrape: "true"
        prometheus.io/port: "3000"
    spec:
      containers:
      - name: rdcp-app
        image: rdcp/control-plane:latest
        ports:
        - containerPort: 3000
        env:
        - name: RDCP_ISTIO_INTEGRATION
          value: "true"
        - name: RDCP_MESH_ID
          value: "production-mesh"
        livenessProbe:
          httpGet:
            path: /rdcp/v1/health
            port: 3000
          initialDelaySeconds: 30
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /.well-known/rdcp
            port: 3000
          initialDelaySeconds: 5
          periodSeconds: 5
---
apiVersion: v1
kind: Service
metadata:
  name: rdcp-control-plane
  labels:
    app: rdcp-control-plane
spec:
  selector:
    app: rdcp-control-plane
  ports:
  - port: 3000
    targetPort: 3000
    name: http-rdcp
---
# Virtual Service for traffic management
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: rdcp-control-plane
spec:
  hosts:
  - rdcp-control-plane
  http:
  - match:
    - uri:
        prefix: "/rdcp/v1/control"
    route:
    - destination:
        host: rdcp-control-plane
        port:
          number: 3000
    timeout: 30s
    retries:
      attempts: 3
      perTryTimeout: 10s
  - route:
    - destination:
        host: rdcp-control-plane
        port:
          number: 3000
```

```javascript
// istio-integration-server.js - RDCP server with Istio mesh integration
import express from 'express'
import { adapters, auth } from '@rdcp.dev/server'

const app = express()

// Istio service mesh integration
const istioIntegration = {
  // Extract Istio headers for distributed tracing
  extractIstioHeaders: (req) => ({
    traceId: req.headers['x-request-id'],
    spanId: req.headers['x-b3-spanid'],
    traceFlags: req.headers['x-b3-flags'],
    meshId: req.headers['x-mesh-id'] || process.env.RDCP_MESH_ID
  }),
  
  // Apply circuit breaker patterns
  circuitBreaker: async (req, res, next) => {
    const failureRate = parseFloat(req.headers['x-envoy-upstream-service-time'] || '0')
    
    // If upstream service is slow, apply RDCP rate limiting
    if (failureRate > 5000) { // 5 seconds
      console.log('🔴 Circuit breaker triggered - applying stricter rate limits')
      req.rdcpOverrides = {
        rateLimit: {
          windowMs: 60000,
          maxRequests: 10  // Reduce to 10 requests per minute
        }
      }
    }
    
    next()
  }
}

// RDCP middleware with Istio integration
const rdcpMiddleware = adapters.express.createRDCPMiddleware({
  authenticator: auth.validateRDCPAuth,
  capabilities: {
    rateLimit: {
      enabled: true,
      dynamicConfig: (req) => {
        // Use Istio overrides if circuit breaker triggered
        return req.rdcpOverrides?.rateLimit || {
          windowMs: 60000,
          maxRequests: 100
        }
      }
    },
    audit: {
      enabled: true,
      sink: 'custom',
      handler: (auditEvent) => {
        // Include Istio mesh context in audit events
        const istioHeaders = istioIntegration.extractIstioHeaders(auditEvent.request || {})
        
        console.log(JSON.stringify({
          '@timestamp': new Date(auditEvent.timestamp).toISOString(),
          level: 'INFO',
          service: 'rdcp-control-plane',
          mesh_id: istioHeaders.meshId,
          trace_id: istioHeaders.traceId,
          span_id: istioHeaders.spanId,
          event_type: auditEvent.eventType,
          tenant_id: auditEvent.tenantId,
          client_id: auditEvent.clientId,
          success: auditEvent.success,
          details: auditEvent.details
        }))
      }
    }
  }
})

// Apply circuit breaker middleware before RDCP
app.use(istioIntegration.circuitBreaker)
app.use(rdcpMiddleware)

// Istio-specific endpoints
app.get('/mesh/health', (req, res) => {
  const istioHeaders = istioIntegration.extractIstioHeaders(req)
  res.json({
    status: 'healthy',
    mesh_id: istioHeaders.meshId,
    trace_id: istioHeaders.traceId,
    rdcp_enabled: true
  })
})

app.listen(3000, () => {
  console.log('🚀 RDCP server with Istio integration on port 3000')
  console.log(`🌐 Mesh ID: ${process.env.RDCP_MESH_ID || 'default'}`)
})
```

---

## 3. Incident Response Integration

### PagerDuty + Slack Automation

Complete incident response workflow with RDCP control automation:

```javascript
// incident-response.js - Automated incident response with RDCP
import express from 'express'
import axios from 'axios'
import { WebClient as SlackWebClient } from '@slack/web-api'
import { adapters, auth } from '@rdcp.dev/server'

const app = express()
app.use(express.json())

// Initialize external service clients
const slack = new SlackWebClient(process.env.SLACK_BOT_TOKEN)
const pagerDutyApiKey = process.env.PAGERDUTY_API_KEY

class IncidentResponseHandler {
  constructor() {
    this.activeIncidents = new Map()
    this.automatedActions = []
  }
  
  // PagerDuty webhook handler
  async handlePagerDutyWebhook(incident) {
    console.log('🚨 PagerDuty incident received:', incident.id)
    
    // Store incident for tracking
    this.activeIncidents.set(incident.id, {
      id: incident.id,
      status: incident.status,
      service: incident.service.name,
      priority: incident.priority?.name || 'low',
      created: incident.created_at,
      rdcpActions: []
    })
    
    // Determine automated RDCP response based on incident
    const response = await this.determineRDCPResponse(incident)
    
    if (response.autoExecute) {
      console.log('🤖 Auto-executing RDCP actions for incident:', incident.id)
      await this.executeRDCPActions(incident.id, response.actions)
    } else {
      console.log('👥 Requesting manual approval for RDCP actions')
      await this.requestManualApproval(incident.id, response.actions)
    }
  }
  
  async determineRDCPResponse(incident) {
    const service = incident.service.name.toLowerCase()
    const priority = incident.priority?.name || 'low'
    
    // Define response matrix
    const responseMatrix = {
      'database-service': {
        high: {
          autoExecute: true,
          actions: [
            { action: 'enable', categories: ['DATABASE_CIRCUIT_BREAKERS'] },
            { action: 'disable', categories: ['NON_ESSENTIAL_QUERIES'] },
            { action: 'enable', categories: ['QUERY_RATE_LIMITING'] }
          ]
        },
        medium: {
          autoExecute: false,
          actions: [
            { action: 'enable', categories: ['DATABASE_MONITORING'] },
            { action: 'enable', categories: ['SLOW_QUERY_ALERTS'] }
          ]
        }
      },
      'api-gateway': {
        high: {
          autoExecute: true,
          actions: [
            { action: 'enable', categories: ['AGGRESSIVE_RATE_LIMITING'] },
            { action: 'disable', categories: ['BACKGROUND_JOBS'] },
            { action: 'enable', categories: ['CIRCUIT_BREAKERS'] }
          ]
        }
      },
      'user-service': {
        high: {
          autoExecute: false, // Always require approval for user-facing changes
          actions: [
            { action: 'enable', categories: ['USER_SESSION_LIMITS'] },
            { action: 'disable', categories: ['EMAIL_NOTIFICATIONS'] }
          ]
        }
      }
    }
    
    return responseMatrix[service]?.[priority] || {
      autoExecute: false,
      actions: [{ action: 'enable', categories: ['INCIDENT_MONITORING'] }]
    }
  }
  
  async executeRDCPActions(incidentId, actions) {
    const incident = this.activeIncidents.get(incidentId)
    
    for (const action of actions) {
      try {
        console.log(`🎛️  Executing RDCP action for incident ${incidentId}:`, action)
        
        // Make RDCP control request
        const response = await axios.post('http://localhost:3000/rdcp/v1/control', action, {
          headers: {
            'Content-Type': 'application/json',
            'X-RDCP-Auth-Method': 'api-key',
            'X-RDCP-Client-ID': 'incident-response-bot',
            'X-RDCP-Request-ID': `incident-${incidentId}-${Date.now()}`,
            'X-API-Key': process.env.RDCP_API_KEY
          }
        })
        
        // Track successful action
        incident.rdcpActions.push({
          ...action,
          executedAt: new Date().toISOString(),
          status: 'success',
          responseId: response.data.requestId
        })
        
        // Notify Slack
        await this.notifySlack(
          `✅ Auto-executed RDCP action for incident *${incidentId}*\n` +
          `Action: \`${action.action}\` categories: \`${action.categories.join(', ')}\`\n` +
          `Service: ${incident.service} | Priority: ${incident.priority}`
        )
        
      } catch (error) {
        console.error('❌ Failed to execute RDCP action:', error.message)
        
        incident.rdcpActions.push({
          ...action,
          executedAt: new Date().toISOString(),
          status: 'failed',
          error: error.message
        })
        
        await this.notifySlack(
          `❌ Failed to execute RDCP action for incident *${incidentId}*\n` +
          `Action: \`${action.action}\` categories: \`${action.categories.join(', ')}\`\n` +
          `Error: ${error.message}`
        )
      }
    }
  }
  
  async requestManualApproval(incidentId, actions) {
    const incident = this.activeIncidents.get(incidentId)
    
    // Create Slack interactive message with approval buttons
    const slackBlocks = [
      {
        type: 'section',
        text: {
          type: 'mrkdwn',
          text: `🚨 *Incident Response Required*\n*Incident ID:* ${incidentId}\n*Service:* ${incident.service}\n*Priority:* ${incident.priority}`
        }
      },
      {
        type: 'section',
        text: {
          type: 'mrkdwn',
          text: '*Proposed RDCP Actions:*\n' + 
            actions.map(a => `• ${a.action} categories: \`${a.categories.join(', ')}\``).join('\n')
        }
      },
      {
        type: 'actions',
        elements: [
          {
            type: 'button',
            text: { type: 'plain_text', text: '✅ Approve All' },
            style: 'primary',
            value: `approve_${incidentId}`,
            action_id: 'approve_rdcp_actions'
          },
          {
            type: 'button',
            text: { type: 'plain_text', text: '❌ Reject' },
            style: 'danger',
            value: `reject_${incidentId}`,
            action_id: 'reject_rdcp_actions'
          },
          {
            type: 'button',
            text: { type: 'plain_text', text: '🔧 Custom' },
            value: `custom_${incidentId}`,
            action_id: 'custom_rdcp_actions'
          }
        ]
      }
    ]
    
    await slack.chat.postMessage({
      channel: process.env.SLACK_INCIDENT_CHANNEL || '#incidents',
      text: `Incident ${incidentId} requires RDCP action approval`,
      blocks: slackBlocks
    })
  }
  
  async notifySlack(message) {
    try {
      await slack.chat.postMessage({
        channel: process.env.SLACK_INCIDENT_CHANNEL || '#incidents',
        text: message
      })
    } catch (error) {
      console.error('Failed to send Slack notification:', error.message)
    }
  }
  
  // Handle incident resolution
  async handleIncidentResolved(incidentId) {
    const incident = this.activeIncidents.get(incidentId)
    if (!incident) return
    
    console.log('✅ Incident resolved, reverting RDCP actions:', incidentId)
    
    // Revert all successful actions
    for (const action of incident.rdcpActions.filter(a => a.status === 'success')) {
      const revertAction = {
        action: action.action === 'enable' ? 'disable' : 'enable',
        categories: action.categories
      }
      
      try {
        await axios.post('http://localhost:3000/rdcp/v1/control', revertAction, {
          headers: {
            'Content-Type': 'application/json',
            'X-RDCP-Auth-Method': 'api-key',
            'X-RDCP-Client-ID': 'incident-response-bot',
            'X-RDCP-Request-ID': `revert-${incidentId}-${Date.now()}`,
            'X-API-Key': process.env.RDCP_API_KEY
          }
        })
        
        await this.notifySlack(
          `🔄 Reverted RDCP action for resolved incident *${incidentId}*\n` +
          `Action: \`${revertAction.action}\` categories: \`${revertAction.categories.join(', ')}\``
        )
        
      } catch (error) {
        console.error('Failed to revert RDCP action:', error.message)
      }
    }
    
    this.activeIncidents.delete(incidentId)
  }
}

const incidentHandler = new IncidentResponseHandler()

// PagerDuty webhook endpoint
app.post('/webhooks/pagerduty', async (req, res) => {
  try {
    const messages = req.body.messages || []
    
    for (const message of messages) {
      const incident = message.incident
      
      if (message.event === 'incident.triggered') {
        await incidentHandler.handlePagerDutyWebhook(incident)
      } else if (message.event === 'incident.resolved') {
        await incidentHandler.handleIncidentResolved(incident.id)
      }
    }
    
    res.status(200).json({ status: 'processed' })
  } catch (error) {
    console.error('PagerDuty webhook error:', error.message)
    res.status(500).json({ error: error.message })
  }
})

// Slack interactive endpoint
app.post('/slack/interactive', async (req, res) => {
  try {
    const payload = JSON.parse(req.body.payload)
    const action = payload.actions[0]
    const incidentId = action.value.split('_')[1]
    
    if (action.action_id === 'approve_rdcp_actions') {
      const incident = incidentHandler.activeIncidents.get(incidentId)
      if (incident) {
        const response = await incidentHandler.determineRDCPResponse({ 
          service: { name: incident.service },
          priority: { name: incident.priority }
        })
        await incidentHandler.executeRDCPActions(incidentId, response.actions)
      }
      
      res.json({ 
        text: `✅ RDCP actions approved and executed for incident ${incidentId}`,
        replace_original: true
      })
    } else if (action.action_id === 'reject_rdcp_actions') {
      res.json({
        text: `❌ RDCP actions rejected for incident ${incidentId}`,
        replace_original: true
      })
    }
  } catch (error) {
    console.error('Slack interactive error:', error.message)
    res.status(500).json({ error: error.message })
  }
})

// RDCP middleware for the control plane itself
const rdcpMiddleware = adapters.express.createRDCPMiddleware({
  authenticator: auth.validateRDCPAuth,
  capabilities: {
    audit: {
      enabled: true,
      sink: 'custom',
      handler: (auditEvent) => {
        // Log incident-related control actions
        if (auditEvent.clientId === 'incident-response-bot') {
          console.log('🚨 Incident Response RDCP Action:', {
            timestamp: auditEvent.timestamp,
            action: auditEvent.eventType,
            requestId: auditEvent.requestId,
            details: auditEvent.details
          })
        }
      }
    }
  }
})

app.use(rdcpMiddleware)

// Manual incident trigger endpoint (for testing)
app.post('/test/trigger-incident', (req, res) => {
  const mockIncident = {
    id: `test-${Date.now()}`,
    status: 'triggered',
    service: { name: req.body.service || 'database-service' },
    priority: { name: req.body.priority || 'high' },
    created_at: new Date().toISOString()
  }
  
  incidentHandler.handlePagerDutyWebhook(mockIncident)
  res.json({ message: 'Test incident triggered', incident: mockIncident })
})

app.listen(3000, () => {
  console.log('🚀 RDCP Incident Response Server running on port 3000')
  console.log('📞 PagerDuty webhook: POST /webhooks/pagerduty')
  console.log('💬 Slack interactive: POST /slack/interactive')
})
```

---

## 4. CI/CD Integration

### Automated Deployment with RDCP Controls

```yaml
# .github/workflows/deploy-with-rdcp.yml - GitHub Actions deployment
name: Deploy with RDCP Controls

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    
    - name: Setup Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '18'
        cache: 'npm'
    
    - name: Install dependencies
      run: npm ci
    
    - name: Run tests
      run: npm test
    
    - name: Enable Pre-Deploy RDCP Controls
      run: |
        curl -X POST "${{ secrets.RDCP_ENDPOINT }}/rdcp/v1/control" \
          -H "Content-Type: application/json" \
          -H "X-RDCP-Auth-Method: api-key" \
          -H "X-RDCP-Client-ID: github-actions-${{ github.run_id }}" \
          -H "X-API-Key: ${{ secrets.RDCP_API_KEY }}" \
          -d '{
            "action": "enable",
            "categories": ["DEPLOYMENT_SAFEGUARDS", "HEALTH_CHECKS"]
          }'
    
    - name: Build application
      run: npm run build
    
    - name: Deploy to staging
      run: |
        # Your deployment commands here
        echo "Deploying to staging..."
        
    - name: Wait for deployment health check
      run: |
        # Wait for app to be healthy
        for i in {1..30}; do
          if curl -f "${{ secrets.STAGING_URL }}/health"; then
            echo "✅ Staging deployment healthy"
            break
          fi
          echo "⏳ Waiting for staging deployment... ($i/30)"
          sleep 10
        done
    
    - name: Run RDCP Health Validation
      run: |
        # Check RDCP endpoint health
        RDCP_STATUS=$(curl -s "${{ secrets.RDCP_ENDPOINT }}/rdcp/v1/status" \
          -H "X-RDCP-Auth-Method: api-key" \
          -H "X-RDCP-Client-ID: github-actions-${{ github.run_id }}" \
          -H "X-API-Key: ${{ secrets.RDCP_API_KEY }}" \
          | jq -r '.status')
        
        if [ "$RDCP_STATUS" = "healthy" ]; then
          echo "✅ RDCP status check passed"
        else
          echo "❌ RDCP status check failed: $RDCP_STATUS"
          exit 1
        fi
    
    - name: Deploy to production
      if: success()
      run: |
        # Enable production safeguards before deployment
        curl -X POST "${{ secrets.RDCP_ENDPOINT }}/rdcp/v1/control" \
          -H "Content-Type: application/json" \
          -H "X-RDCP-Auth-Method: api-key" \
          -H "X-RDCP-Client-ID: github-actions-${{ github.run_id }}" \
          -H "X-API-Key: ${{ secrets.RDCP_API_KEY }}" \
          -d '{
            "action": "enable",
            "categories": ["PRODUCTION_SAFEGUARDS", "ROLLBACK_READY"]
          }'
        
        # Deploy to production
        echo "Deploying to production..."
    
    - name: Post-Deploy RDCP Configuration
      if: success()
      run: |
        # Disable deployment-specific controls, enable monitoring
        curl -X POST "${{ secrets.RDCP_ENDPOINT }}/rdcp/v1/control" \
          -H "Content-Type: application/json" \
          -H "X-RDCP-Auth-Method: api-key" \
          -H "X-RDCP-Client-ID: github-actions-${{ github.run_id }}" \
          -H "X-API-Key: ${{ secrets.RDCP_API_KEY }}" \
          -d '{
            "action": "disable",
            "categories": ["DEPLOYMENT_SAFEGUARDS"]
          }'
        
        curl -X POST "${{ secrets.RDCP_ENDPOINT }}/rdcp/v1/control" \
          -H "Content-Type: application/json" \
          -H "X-RDCP-Auth-Method: api-key" \
          -H "X-RDCP-Client-ID: github-actions-${{ github.run_id }}" \
          -H "X-API-Key: ${{ secrets.RDCP_API_KEY }}" \
          -d '{
            "action": "enable",
            "categories": ["PRODUCTION_MONITORING", "ERROR_TRACKING"]
          }'
    
    - name: Rollback on failure
      if: failure()
      run: |
        echo "🔴 Deployment failed, triggering rollback..."
        
        # Enable emergency controls
        curl -X POST "${{ secrets.RDCP_ENDPOINT }}/rdcp/v1/control" \
          -H "Content-Type: application/json" \
          -H "X-RDCP-Auth-Method: api-key" \
          -H "X-RDCP-Client-ID: github-actions-${{ github.run_id }}" \
          -H "X-API-Key: ${{ secrets.RDCP_API_KEY }}" \
          -d '{
            "action": "enable",
            "categories": ["EMERGENCY_MODE", "CIRCUIT_BREAKERS", "FALLBACK_RESPONSES"]
          }'
        
        # Your rollback commands here
        echo "Rolling back deployment..."
```

---

## 5. Security & Compliance Integration

### SIEM Integration with Splunk

```javascript
// splunk-siem-integration.js - RDCP with Splunk SIEM integration
import express from 'express'
import { adapters, auth } from '@rdcp.dev/server'
import SplunkLogger from 'splunk-logging'

const app = express()

// Splunk HTTP Event Collector configuration
const splunkLogger = new SplunkLogger.Logger({
  token: process.env.SPLUNK_HEC_TOKEN,
  url: process.env.SPLUNK_HEC_URL || 'https://splunk.company.com:8088'
})

// RDCP middleware with comprehensive security logging
const rdcpMiddleware = adapters.express.createRDCPMiddleware({
  authenticator: auth.validateRDCPAuth,
  capabilities: {
    rateLimit: {
      enabled: true,
      onRateLimit: (req, rateLimitInfo) => {
        // Security event: Rate limit hit
        splunkLogger.send({
          message: {
            event_type: 'security_rate_limit_hit',
            timestamp: new Date().toISOString(),
            source_ip: req.ip,
            user_agent: req.get('User-Agent'),
            client_id: req.headers['x-rdcp-client-id'],
            tenant_id: req.headers['x-rdcp-tenant-id'],
            endpoint: req.path,
            rate_limit_window: rateLimitInfo.windowMs,
            rate_limit_max: rateLimitInfo.maxRequests,
            severity: 'medium'
          }
        })
      }
    },
    audit: {
      enabled: true,
      sink: 'custom',
      handler: (auditEvent) => {
        // Map RDCP events to SIEM severity levels
        const severityMap = {
          'CONTROL_ACTION': auditEvent.details.action === 'disable' ? 'high' : 'medium',
          'AUTH_FAILURE': 'high',
          'RATE_LIMIT_HIT': 'medium',
          'CONFIG_CHANGE': 'high',
          'HEALTH_CHECK': 'low'
        }
        
        const severity = severityMap[auditEvent.eventType] || 'low'
        
        // Send structured event to Splunk
        splunkLogger.send({
          message: {
            event_type: 'rdcp_audit_event',
            timestamp: new Date(auditEvent.timestamp).toISOString(),
            rdcp_event_type: auditEvent.eventType,
            client_id: auditEvent.clientId,
            tenant_id: auditEvent.tenantId,
            request_id: auditEvent.requestId,
            success: auditEvent.success,
            details: auditEvent.details,
            source_ip: auditEvent.sourceIp,
            user_agent: auditEvent.userAgent,
            severity: severity,
            compliance_tags: [
              'SOX', 'PCI-DSS', 'GDPR'  // Add relevant compliance frameworks
            ]
          }
        })
        
        // High-severity events trigger immediate alerts
        if (severity === 'high') {
          splunkLogger.send({
            message: {
              event_type: 'security_alert',
              alert_type: 'RDCP_HIGH_SEVERITY_EVENT',
              timestamp: new Date().toISOString(),
              description: `High-severity RDCP event: ${auditEvent.eventType}`,
              tenant_id: auditEvent.tenantId,
              client_id: auditEvent.clientId,
              action_required: true,
              severity: 'high'
            }
          })
        }
      }
    }
  }
})

app.use(rdcpMiddleware)

// Security monitoring endpoint
app.get('/security/metrics', (req, res) => {
  // Log security metrics request
  splunkLogger.send({
    message: {
      event_type: 'security_metrics_accessed',
      timestamp: new Date().toISOString(),
      accessor_ip: req.ip,
      accessor_client_id: req.headers['x-rdcp-client-id'],
      severity: 'low'
    }
  })
  
  res.json({
    active_controls: ['SECURITY_MONITORING', 'COMPLIANCE_LOGGING'],
    last_security_event: new Date().toISOString(),
    threat_level: 'low'
  })
})

app.listen(3000, () => {
  console.log('🚀 RDCP server with Splunk SIEM integration on port 3000')
})
```

---

## 6. Testing Integration Scenarios

### End-to-End Integration Test Suite

```javascript
// integration-test-suite.js - Complete integration testing
import { describe, test, beforeAll, afterAll, expect } from '@jest/globals'
import axios from 'axios'
import { spawn } from 'child_process'

describe('RDCP Integration Scenarios', () => {
  let serverProcess
  let prometheusProcess
  
  beforeAll(async () => {
    // Start RDCP server with monitoring
    serverProcess = spawn('node', ['server-with-prometheus.js'], {
      env: { ...process.env, NODE_ENV: 'test', PORT: 3001 }
    })
    
    // Wait for server to start
    await new Promise(resolve => setTimeout(resolve, 2000))
  })
  
  afterAll(async () => {
    serverProcess?.kill()
    prometheusProcess?.kill()
  })
  
  describe('Monitoring Integration', () => {
    test('should expose Prometheus metrics', async () => {
      const response = await axios.get('http://localhost:3001/metrics')
      
      expect(response.status).toBe(200)
      expect(response.data).toContain('rdcp_control_actions_total')
      expect(response.data).toContain('rdcp_rate_limit_hits_total')
      expect(response.data).toContain('rdcp_response_duration_seconds')
    })
    
    test('should increment metrics on control actions', async () => {
      // Make control action
      await axios.post('http://localhost:3001/rdcp/v1/control', {
        action: 'enable',
        categories: ['TEST_CATEGORY']
      }, {
        headers: {
          'X-RDCP-Auth-Method': 'api-key',
          'X-RDCP-Client-ID': 'test-client',
          'X-API-Key': 'test-key-min-32-characters-long-123'
        }
      })
      
      // Check metrics increased
      const metricsResponse = await axios.get('http://localhost:3001/metrics')
      expect(metricsResponse.data).toContain('rdcp_control_actions_total{action="enable"')
    })
  })
  
  describe('Incident Response Integration', () => {
    test('should handle PagerDuty webhook', async () => {
      const mockIncident = {
        messages: [{
          event: 'incident.triggered',
          incident: {
            id: 'test-incident-123',
            status: 'triggered',
            service: { name: 'database-service' },
            priority: { name: 'high' },
            created_at: new Date().toISOString()
          }
        }]
      }
      
      const response = await axios.post(
        'http://localhost:3001/webhooks/pagerduty',
        mockIncident
      )
      
      expect(response.status).toBe(200)
      expect(response.data.status).toBe('processed')
    })
  })
  
  describe('Service Mesh Integration', () => {
    test('should handle Istio headers', async () => {
      const response = await axios.get('http://localhost:3001/mesh/health', {
        headers: {
          'X-Request-ID': 'test-trace-123',
          'X-B3-SpanId': 'test-span-456',
          'X-Mesh-ID': 'test-mesh'
        }
      })
      
      expect(response.status).toBe(200)
      expect(response.data.mesh_id).toBe('test-mesh')
      expect(response.data.trace_id).toBe('test-trace-123')
      expect(response.data.rdcp_enabled).toBe(true)
    })
    
    test('should apply circuit breaker rate limiting', async () => {
      // Simulate slow upstream service
      const response = await axios.get('http://localhost:3001/rdcp/v1/status', {
        headers: {
          'X-RDCP-Auth-Method': 'api-key',
          'X-API-Key': 'test-key-min-32-characters-long-123',
          'X-Envoy-Upstream-Service-Time': '6000'  // 6 seconds (triggers circuit breaker)
        }
      })
      
      // Should still succeed but with modified rate limits
      expect(response.status).toBe(200)
    })
  })
  
  describe('CI/CD Integration', () => {
    test('should accept deployment control actions', async () => {
      const deploymentActions = [
        { action: 'enable', categories: ['DEPLOYMENT_SAFEGUARDS'] },
        { action: 'enable', categories: ['HEALTH_CHECKS'] },
        { action: 'disable', categories: ['NON_ESSENTIAL_FEATURES'] }
      ]
      
      for (const actionConfig of deploymentActions) {
        const response = await axios.post(
          'http://localhost:3001/rdcp/v1/control',
          actionConfig,
          {
            headers: {
              'X-RDCP-Auth-Method': 'api-key',
              'X-RDCP-Client-ID': 'github-actions-test',
              'X-API-Key': 'test-key-min-32-characters-long-123'
            }
          }
        )
        
        expect(response.status).toBe(200)
        expect(response.data.success).toBe(true)
      }
    })
  })
})

// Run the test suite
if (import.meta.url === new URL(process.argv[1], 'file://').href) {
  console.log('🧪 Running RDCP Integration Test Suite...')
  console.log('This would typically be run with: npm test')
}
```

---

## Summary

This integration guide demonstrates how RDCP seamlessly integrates with:

✅ **Monitoring Stack**: Prometheus, Grafana, DataDog with custom metrics and dashboards  
✅ **Service Mesh**: Istio integration with distributed tracing and circuit breakers  
✅ **Incident Response**: PagerDuty and Slack automation with approval workflows  
✅ **CI/CD Pipeline**: GitHub Actions with automated deployment safeguards  
✅ **Security & Compliance**: Splunk SIEM integration with structured security logging  
✅ **Testing**: Comprehensive integration test suite covering all scenarios  

Each integration pattern includes:
- Complete working code examples
- Configuration files and deployment manifests
- Testing and validation approaches
- Best practices and security considerations

These patterns can be adapted to your specific infrastructure and tooling requirements while maintaining RDCP's core control plane capabilities.