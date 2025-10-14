# Client Fetch API Examples

This page provides simple, direct `fetch()` API examples for consuming RDCP endpoints. These examples are perfect for integrating RDCP into any JavaScript environment that supports the standard `fetch()` API.

## Basic RDCP Client Operations

### 1. Protocol Discovery

```javascript
// Discover RDCP protocol capabilities (no authentication required)
async function discoverRDCPProtocol(baseUrl) {
  const response = await fetch(`${baseUrl}/.well-known/rdcp`)
  
  if (!response.ok) {
    throw new Error(`Discovery failed: ${response.status}`)
  }
  
  return response.json()
}

// Usage
const discovery = await discoverRDCPProtocol('http://localhost:3000')
console.log('RDCP capabilities:', discovery)
// Expected response:
// {
//   "protocol": "rdcp/1.0",
//   "endpoints": { ... },
//   "capabilities": { ... }
// }
```

### 2. Get System Status

```javascript
// Check current debug category status
async function getRDCPStatus(baseUrl, apiKey) {
  const response = await fetch(`${baseUrl}/rdcp/v1/status`, {
    headers: {
      'X-RDCP-Auth-Method': 'api-key',
      'X-RDCP-Client-ID': 'my-client',
      'X-RDCP-Request-ID': crypto.randomUUID(),
      'X-API-Key': apiKey
    }
  })
  
  if (!response.ok) {
    throw new Error(`Status check failed: ${response.status}`)
  }
  
  return response.json()
}

// Usage
const status = await getRDCPStatus('http://localhost:3000', process.env.RDCP_API_KEY)
console.log('Current status:', status.categories)
```

### 3. Enable Debug Categories

```javascript
// Enable specific debug categories
async function enableCategories(baseUrl, apiKey, categories, options = {}) {
  const requestBody = {
    action: 'enable',
    categories: categories,
    ...(options.temporary && { 
      options: { 
        temporary: true, 
        duration: options.duration || '15m' 
      } 
    })
  }
  
  const response = await fetch(`${baseUrl}/rdcp/v1/control`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-RDCP-Auth-Method': 'api-key',
      'X-RDCP-Client-ID': 'my-client',
      'X-RDCP-Request-ID': crypto.randomUUID(),
      'X-API-Key': apiKey
    },
    body: JSON.stringify(requestBody)
  })
  
  if (!response.ok) {
    const error = await response.json()
    throw new Error(`Enable failed: ${error.error?.message || response.statusText}`)
  }
  
  return response.json()
}

// Usage examples
await enableCategories('http://localhost:3000', process.env.RDCP_API_KEY, ['DATABASE', 'QUERIES'])

// With temporary TTL
await enableCategories('http://localhost:3000', process.env.RDCP_API_KEY, ['DATABASE'], {
  temporary: true,
  duration: '30m'
})
```

### 4. Disable Debug Categories

```javascript
// Disable specific debug categories
async function disableCategories(baseUrl, apiKey, categories) {
  const response = await fetch(`${baseUrl}/rdcp/v1/control`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-RDCP-Auth-Method': 'api-key',
      'X-RDCP-Client-ID': 'my-client', 
      'X-RDCP-Request-ID': crypto.randomUUID(),
      'X-API-Key': apiKey
    },
    body: JSON.stringify({
      action: 'disable',
      categories: categories
    })
  })
  
  if (!response.ok) {
    const error = await response.json()
    throw new Error(`Disable failed: ${error.error?.message || response.statusText}`)
  }
  
  return response.json()
}

// Usage
await disableCategories('http://localhost:3000', process.env.RDCP_API_KEY, ['DATABASE'])
```

### 5. Reset All Categories

```javascript
// Reset all debug categories to disabled state
async function resetAllCategories(baseUrl, apiKey) {
  const response = await fetch(`${baseUrl}/rdcp/v1/control`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-RDCP-Auth-Method': 'api-key',
      'X-RDCP-Client-ID': 'my-client',
      'X-RDCP-Request-ID': crypto.randomUUID(),
      'X-API-Key': apiKey
    },
    body: JSON.stringify({
      action: 'reset'
    })
  })
  
  if (!response.ok) {
    const error = await response.json()
    throw new Error(`Reset failed: ${error.error?.message || response.statusText}`)
  }
  
  return response.json()
}

// Usage
await resetAllCategories('http://localhost:3000', process.env.RDCP_API_KEY)
```

### 6. Health Check

```javascript
// Check RDCP service health
async function checkHealth(baseUrl, apiKey) {
  const response = await fetch(`${baseUrl}/rdcp/v1/health`, {
    headers: {
      'X-RDCP-Auth-Method': 'api-key',
      'X-RDCP-Client-ID': 'my-client',
      'X-RDCP-Request-ID': crypto.randomUUID(),
      'X-API-Key': apiKey
    }
  })
  
  if (!response.ok) {
    throw new Error(`Health check failed: ${response.status}`)
  }
  
  return response.json()
}

// Usage
const health = await checkHealth('http://localhost:3000', process.env.RDCP_API_KEY)
console.log('Health status:', health.status)
```

## Authentication Methods

### API Key Authentication (Basic Security Level)

```javascript
// Basic API key authentication
const headers = {
  'X-RDCP-Auth-Method': 'api-key',
  'X-RDCP-Client-ID': 'my-application',
  'X-RDCP-Request-ID': crypto.randomUUID(),
  'X-API-Key': process.env.RDCP_API_KEY
}

const response = await fetch('http://localhost:3000/rdcp/v1/control', {
  method: 'POST',
  headers: {
    ...headers,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    action: 'enable',
    categories: ['DATABASE']
  })
})
```

### JWT Bearer Token Authentication (Standard Security Level)

```javascript
// JWT Bearer token authentication
async function enableWithJWT(baseUrl, jwtToken, categories) {
  const response = await fetch(`${baseUrl}/rdcp/v1/control`, {
    method: 'POST', 
    headers: {
      'Content-Type': 'application/json',
      'Authorization': `Bearer ${jwtToken}`,
      'X-RDCP-Auth-Method': 'bearer',
      'X-RDCP-Client-ID': 'ops-dashboard',
      'X-RDCP-Request-ID': crypto.randomUUID(),
      'X-RDCP-Token-Type': 'jwt'
    },
    body: JSON.stringify({
      action: 'enable',
      categories: categories
    })
  })
  
  if (!response.ok) {
    throw new Error(`JWT auth failed: ${response.status}`)
  }
  
  return response.json()
}

// Usage
await enableWithJWT('http://localhost:3000', process.env.JWT_TOKEN, ['API_ROUTES'])
```

## Advanced Control Operations

### Update Cache TTL Control

Based on the benchmark question about updating TTL values:

```javascript
// Update cache TTL value (custom RDCP control endpoint)
async function updateCacheTTL(baseUrl, authToken, ttlSeconds) {
  const response = await fetch(`${baseUrl}/rdcp/v1/controls/cache/ttl`, {
    method: 'PUT',
    headers: {
      'Authorization': `Bearer ${authToken}`,
      'Content-Type': 'application/json',
      'X-RDCP-Auth-Method': 'bearer',
      'X-RDCP-Client-ID': 'cache-manager',
      'X-RDCP-Request-ID': crypto.randomUUID()
    },
    body: JSON.stringify({ 
      value: ttlSeconds 
    })
  })
  
  if (!response.ok) {
    const error = await response.json()
    throw new Error(`TTL update failed: ${error.error?.message || response.statusText}`)
  }
  
  return response.json()
}

// Usage - Update TTL to 1 hour (3600 seconds)
const result = await updateCacheTTL('http://localhost:3000', process.env.JWT_TOKEN, 3600)
console.log('TTL updated:', result)
```

### Multi-Tenant Control Operations

```javascript
// Control debug categories for specific tenant
async function enableForTenant(baseUrl, apiKey, tenantId, categories) {
  const response = await fetch(`${baseUrl}/rdcp/v1/control`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-RDCP-Auth-Method': 'api-key',
      'X-RDCP-Client-ID': 'tenant-manager',
      'X-RDCP-Request-ID': crypto.randomUUID(),
      'X-RDCP-Tenant-ID': tenantId,
      'X-RDCP-Isolation-Level': 'organization',
      'X-API-Key': apiKey
    },
    body: JSON.stringify({
      action: 'enable',
      categories: categories
    })
  })
  
  if (!response.ok) {
    throw new Error(`Tenant control failed: ${response.status}`)
  }
  
  return response.json()
}

// Usage
await enableForTenant('http://localhost:3000', process.env.RDCP_API_KEY, 'customer-123', ['DATABASE'])
```

### Temporary Controls with TTL

```javascript
// Enable categories with automatic expiration
async function enableTemporary(baseUrl, apiKey, categories, durationMinutes) {
  const response = await fetch(`${baseUrl}/rdcp/v1/control`, {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      'X-RDCP-Auth-Method': 'api-key',
      'X-RDCP-Client-ID': 'incident-response',
      'X-RDCP-Request-ID': crypto.randomUUID(),
      'X-API-Key': apiKey
    },
    body: JSON.stringify({
      action: 'enable',
      categories: categories,
      options: {
        temporary: true,
        duration: `${durationMinutes}m`,
        reason: 'Incident investigation'
      }
    })
  })
  
  if (!response.ok) {
    throw new Error(`Temporary enable failed: ${response.status}`)
  }
  
  return response.json()
}

// Enable debugging for 5 minutes during incident
await enableTemporary('http://localhost:3000', process.env.RDCP_API_KEY, ['DATABASE', 'QUERIES'], 5)
```

## Error Handling Patterns

### Robust Error Handling

```javascript
// Complete error handling for RDCP operations
async function safeRDCPOperation(operationFn, maxRetries = 3) {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await operationFn()
    } catch (error) {
      // Handle specific RDCP error codes
      if (error.message.includes('RDCP_AUTH_REQUIRED')) {
        console.error('Authentication failed - check API key')
        throw error  // Don't retry auth failures
      }
      
      if (error.message.includes('RDCP_RATE_LIMITED')) {
        const retryAfter = error.retryAfter || 60
        console.warn(`Rate limited, waiting ${retryAfter}s before retry ${attempt}/${maxRetries}`)
        
        if (attempt < maxRetries) {
          await new Promise(resolve => setTimeout(resolve, retryAfter * 1000))
          continue
        }
      }
      
      if (error.message.includes('RDCP_VALIDATION_ERROR')) {
        console.error('Invalid request:', error.message)
        throw error  // Don't retry validation errors
      }
      
      // Retry network errors
      if (attempt < maxRetries) {
        console.warn(`Operation failed (${error.message}), retrying ${attempt}/${maxRetries}`)
        await new Promise(resolve => setTimeout(resolve, 1000 * attempt))
        continue
      }
      
      throw error
    }
  }
}

// Usage
await safeRDCPOperation(async () => {
  return enableCategories('http://localhost:3000', process.env.RDCP_API_KEY, ['DATABASE'])
})
```

### Response Validation

```javascript
// Validate RDCP response format
function validateRDCPResponse(response) {
  if (!response.protocol || response.protocol !== 'rdcp/1.0') {
    throw new Error('Invalid RDCP response: missing or incorrect protocol version')
  }
  
  if (!response.timestamp) {
    throw new Error('Invalid RDCP response: missing timestamp')
  }
  
  return response
}

// Usage
const response = await fetch('http://localhost:3000/rdcp/v1/status', { headers })
const data = await response.json()
const validatedData = validateRDCPResponse(data)
```

## Complete Client Example

Here's a complete client implementation that demonstrates all the patterns:

```javascript
// File: rdcp-client.js
class RDCPClient {
  constructor(baseUrl, apiKey, clientId = 'rdcp-client') {
    this.baseUrl = baseUrl
    this.apiKey = apiKey 
    this.clientId = clientId
  }
  
  // Private method to create standard headers
  _createHeaders(additionalHeaders = {}) {
    return {
      'X-RDCP-Auth-Method': 'api-key',
      'X-RDCP-Client-ID': this.clientId,
      'X-RDCP-Request-ID': crypto.randomUUID(),
      'X-API-Key': this.apiKey,
      ...additionalHeaders
    }
  }
  
  // Discover protocol capabilities
  async discover() {
    const response = await fetch(`${this.baseUrl}/.well-known/rdcp`)
    return response.json()
  }
  
  // Get current status
  async getStatus() {
    const response = await fetch(`${this.baseUrl}/rdcp/v1/status`, {
      headers: this._createHeaders()
    })
    return response.json()
  }
  
  // Enable categories
  async enable(categories, options = {}) {
    const response = await fetch(`${this.baseUrl}/rdcp/v1/control`, {
      method: 'POST',
      headers: this._createHeaders({ 'Content-Type': 'application/json' }),
      body: JSON.stringify({
        action: 'enable',
        categories,
        ...(options.temporary && { options })
      })
    })
    return response.json()
  }
  
  // Disable categories
  async disable(categories) {
    const response = await fetch(`${this.baseUrl}/rdcp/v1/control`, {
      method: 'POST',
      headers: this._createHeaders({ 'Content-Type': 'application/json' }),
      body: JSON.stringify({
        action: 'disable',
        categories
      })
    })
    return response.json()
  }
  
  // Reset all categories
  async reset() {
    const response = await fetch(`${this.baseUrl}/rdcp/v1/control`, {
      method: 'POST',
      headers: this._createHeaders({ 'Content-Type': 'application/json' }),
      body: JSON.stringify({ action: 'reset' })
    })
    return response.json()
  }
  
  // Health check
  async health() {
    const response = await fetch(`${this.baseUrl}/rdcp/v1/health`, {
      headers: this._createHeaders()
    })
    return response.json()
  }
}

// Usage
const client = new RDCPClient('http://localhost:3000', process.env.RDCP_API_KEY)

// Discover capabilities
const capabilities = await client.discover()
console.log('Available categories:', capabilities.capabilities?.categories)

// Enable debugging with 15-minute TTL
await client.enable(['DATABASE', 'QUERIES'], {
  temporary: true,
  duration: '15m'
})

// Check current status
const status = await client.getStatus() 
console.log('Enabled:', Object.keys(status.categories).filter(k => status.categories[k]))

// Disable when done
await client.disable(['DATABASE'])
```

These examples provide direct, copy-pasteable fetch() implementations for all RDCP operations, making it easy to integrate RDCP control into any JavaScript application or automation script.