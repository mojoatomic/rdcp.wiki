# Application Control Plane Concepts

The **Application Control Plane** is a new category of operational infrastructure that provides runtime control over application behavior through standardized HTTP endpoints. Just as Kubernetes provides a Container Control Plane and Istio provides a Service Mesh Control Plane, RDCP defines an **Application Behavior Control Plane**.

## What is an Application Control Plane?

An Application Control Plane allows external systems to:

- **Control runtime behaviors** without code deployments
- **Enable/disable features** during incidents or maintenance
- **Adjust operational parameters** based on current conditions
- **Implement safe operational patterns** with built-in safeguards

### Infrastructure Control Plane Hierarchy

```
┌─────────────────────────┐
│ Kubernetes              │  ← Container Control Plane
│ (Container Orchestration)│
└─────────────────────────┘
┌─────────────────────────┐
│ Istio/Linkerd           │  ← Service Mesh Control Plane  
│ (Network Behavior)      │
└─────────────────────────┘
┌─────────────────────────┐
│ RDCP SDK                │  ← Application Behavior Control Plane
│ (Application Logic)     │
└─────────────────────────┘
```

## Complete Application Control Plane Implementation

Here's a complete example showing how to define an Application Control Plane with three different control types:

### 1. Boolean Feature Flag: 'use-new-algorithm'

```javascript
// File: lib/application-control-plane.js
import { debug, enableDebugCategories } from '@rdcp.dev/server'

// Application Control Plane State
const controlPlane = {
  // Boolean feature flag
  'use-new-algorithm': false,
  
  // Numeric configuration value  
  'max-pool-size': 10,
  
  // Enumerated string value
  'region': 'us-east-1'
}

// Validation schemas for each control
const controlValidation = {
  'use-new-algorithm': {
    type: 'boolean',
    validate: (value) => typeof value === 'boolean'
  },
  'max-pool-size': {
    type: 'number',
    validate: (value) => typeof value === 'number' && value >= 1 && value <= 100
  },
  'region': {
    type: 'enum',
    allowedValues: ['us-east-1', 'eu-west-2', 'ap-northeast-1'],
    validate: (value) => ['us-east-1', 'eu-west-2', 'ap-northeast-1'].includes(value)
  }
}

// Get current control plane state
export function getControlPlaneState() {
  return { ...controlPlane }
}

// Update control plane values with validation
export function updateControlPlane(controlName, newValue) {
  const validator = controlValidation[controlName]
  if (!validator) {
    throw new Error(`Unknown control: ${controlName}`)
  }
  
  if (!validator.validate(newValue)) {
    throw new Error(`Invalid value for ${controlName}: ${newValue}`)
  }
  
  const oldValue = controlPlane[controlName]
  controlPlane[controlName] = newValue
  
  debug.control(`Control plane updated: ${controlName}`, {
    oldValue,
    newValue,
    timestamp: new Date().toISOString()
  })
  
  return {
    controlName,
    oldValue,
    newValue,
    timestamp: new Date().toISOString()
  }
}

// Application logic using the control plane
export function processData(data) {
  if (controlPlane['use-new-algorithm']) {
    debug.api('Using new algorithm for processing')
    return processWithNewAlgorithm(data)
  } else {
    debug.api('Using legacy algorithm for processing')
    return processWithLegacyAlgorithm(data)
  }
}

export function createConnectionPool() {
  const maxSize = controlPlane['max-pool-size']
  debug.database(`Creating connection pool with size: ${maxSize}`)
  return new ConnectionPool({ maxSize })
}

export function getApiEndpoint() {
  const region = controlPlane['region']
  const endpoint = `https://api-${region}.myservice.com`
  debug.integrations(`Using API endpoint: ${endpoint}`)
  return endpoint
}

// Implementations
function processWithNewAlgorithm(data) {
  return { result: 'processed-with-new-algorithm', data }
}

function processWithLegacyAlgorithm(data) {  
  return { result: 'processed-with-legacy-algorithm', data }
}

class ConnectionPool {
  constructor({ maxSize }) {
    this.maxSize = maxSize
    this.connections = []
  }
}
```

### 2. Express Integration with RDCP Control Endpoints

```javascript
// File: server.js
import express from 'express'
import { adapters, auth } from '@rdcp.dev/server'
import { 
  getControlPlaneState, 
  updateControlPlane, 
  processData,
  createConnectionPool,
  getApiEndpoint 
} from './lib/application-control-plane.js'

const app = express()
app.use(express.json())

// Add RDCP middleware with custom debug configuration
const rdcpMiddleware = adapters.express.createRDCPMiddleware({
  authenticator: auth.validateRDCPAuth,
  debugConfig: {
    // Define debug categories that match your control plane usage
    DATABASE: false,
    API_ROUTES: false, 
    CONTROL: true,  // Enable control plane logging
    INTEGRATIONS: false
  },
  capabilities: {
    audit: {
      enabled: true,
      sink: 'console'
    }
  }
})

app.use(rdcpMiddleware)

// Custom endpoint to expose Application Control Plane state
app.get('/rdcp/v1/controls', async (req, res) => {
  const state = getControlPlaneState()
  res.json({
    protocol: 'rdcp/1.0',
    timestamp: new Date().toISOString(),
    controls: state,
    metadata: {
      'use-new-algorithm': { type: 'boolean' },
      'max-pool-size': { type: 'number', min: 1, max: 100 },
      'region': { type: 'enum', values: ['us-east-1', 'eu-west-2', 'ap-northeast-1'] }
    }
  })
})

// Custom endpoint to update individual controls  
app.put('/rdcp/v1/controls/:controlName', async (req, res) => {
  try {
    const { controlName } = req.params
    const { value } = req.body
    
    const change = updateControlPlane(controlName, value)
    
    res.json({
      protocol: 'rdcp/1.0',
      success: true,
      change,
      audit: {
        timestamp: change.timestamp,
        action: 'update_control',
        operator: req.headers['x-rdcp-client-id'] || 'unknown',
        controlName,
        oldValue: change.oldValue,
        newValue: change.newValue
      }
    })
  } catch (error) {
    res.status(400).json({
      error: {
        code: 'RDCP_VALIDATION_ERROR',
        message: error.message,
        protocol: 'rdcp/1.0'
      }
    })
  }
})

// Application routes that use the control plane
app.post('/api/process', async (req, res) => {
  const result = processData(req.body)
  res.json(result)
})

app.get('/api/status', async (req, res) => {
  const pool = createConnectionPool()
  const endpoint = getApiEndpoint()
  const controls = getControlPlaneState()
  
  res.json({
    status: 'operational',
    configuration: {
      connectionPoolSize: pool.maxSize,
      apiEndpoint: endpoint,
      algorithmMode: controls['use-new-algorithm'] ? 'new' : 'legacy'
    }
  })
})

app.listen(3000, () => {
  console.log('Application Control Plane server running on port 3000')
  console.log('RDCP endpoints:')
  console.log('  GET  /.well-known/rdcp')
  console.log('  GET  /rdcp/v1/discovery')
  console.log('  POST /rdcp/v1/control')
  console.log('  GET  /rdcp/v1/status')
  console.log('  GET  /rdcp/v1/health')
  console.log('Application Control Plane endpoints:')
  console.log('  GET  /rdcp/v1/controls')
  console.log('  PUT  /rdcp/v1/controls/:controlName')
})
```

### 3. Client Usage Examples

```javascript
// File: control-plane-client.js
import { createRDCPClient } from '@rdcp.dev/client'

const rdcp = createRDCPClient({
  baseUrl: 'http://localhost:3000',
  headers: {
    'x-api-key': process.env.RDCP_API_KEY,
    'x-rdcp-client-id': 'control-plane-client',
    'x-rdcp-auth-method': 'api-key'
  }
})

// Get current control plane state
async function getControlState() {
  const response = await fetch('http://localhost:3000/rdcp/v1/controls', {
    headers: {
      'x-api-key': process.env.RDCP_API_KEY,
      'x-rdcp-client-id': 'control-plane-client'
    }
  })
  return response.json()
}

// Update boolean feature flag
async function toggleNewAlgorithm(enabled) {
  const response = await fetch('http://localhost:3000/rdcp/v1/controls/use-new-algorithm', {
    method: 'PUT',
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': process.env.RDCP_API_KEY,
      'x-rdcp-client-id': 'control-plane-client'
    },
    body: JSON.stringify({ value: enabled })
  })
  return response.json()
}

// Update numeric configuration
async function setPoolSize(size) {
  const response = await fetch('http://localhost:3000/rdcp/v1/controls/max-pool-size', {
    method: 'PUT',
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': process.env.RDCP_API_KEY,
      'x-rdcp-client-id': 'control-plane-client'
    },
    body: JSON.stringify({ value: size })
  })
  return response.json()
}

// Update enum value
async function setRegion(region) {
  const response = await fetch('http://localhost:3000/rdcp/v1/controls/region', {
    method: 'PUT',
    headers: {
      'Content-Type': 'application/json',
      'x-api-key': process.env.RDCP_API_KEY,
      'x-rdcp-client-id': 'control-plane-client'
    },
    body: JSON.stringify({ value: region })
  })
  return response.json()
}

// Demo usage
async function demonstrateControlPlane() {
  console.log('=== Application Control Plane Demo ===')
  
  // Get initial state
  const initialState = await getControlState()
  console.log('Initial state:', initialState.controls)
  
  // Toggle feature flag
  console.log('\n1. Toggling new algorithm...')
  const toggleResult = await toggleNewAlgorithm(true)
  console.log('Toggle result:', toggleResult)
  
  // Update pool size
  console.log('\n2. Setting pool size to 25...')
  const poolResult = await setPoolSize(25)
  console.log('Pool size result:', poolResult)
  
  // Change region
  console.log('\n3. Switching to EU region...')
  const regionResult = await setRegion('eu-west-2')
  console.log('Region result:', regionResult)
  
  // Get final state
  const finalState = await getControlState()
  console.log('\nFinal state:', finalState.controls)
}

// Run demo
if (import.meta.url === new URL(process.argv[1], 'file://').href) {
  demonstrateControlPlane().catch(console.error)
}
```

## Key Benefits of Application Control Plane

### 1. **Safe Runtime Changes**
- No deployments required for operational adjustments
- Built-in validation prevents invalid configurations
- Audit trails track all changes with timestamps

### 2. **Incident Response**
- Quickly disable problematic features during outages
- Adjust resource limits to handle traffic spikes
- Switch to backup regions or algorithms

### 3. **Operational Flexibility**
- A/B test features without code changes
- Adjust performance parameters based on load
- Enable detailed logging only when investigating issues

### 4. **Multi-Environment Consistency**
- Same control interface across dev, staging, production
- Standardized RDCP protocol ensures tool compatibility
- Environment-specific defaults with runtime overrides

## Best Practices

### Control Naming Convention
```javascript
const controlNames = {
  // Feature flags: use-{feature-name}
  'use-new-payment-processor': false,
  'use-experimental-cache': false,
  
  // Numeric configs: {category}-{parameter}-{unit}
  'connection-pool-size': 10,
  'cache-ttl-seconds': 300,
  'retry-max-attempts': 3,
  
  // Enums: {category}-{parameter}
  'log-level': 'info',  // debug|info|warn|error
  'deployment-region': 'us-east-1',
  'processing-mode': 'async'  // sync|async|batch
}
```

### Validation Patterns
```javascript
// Always validate control values
const validators = {
  boolean: (val) => typeof val === 'boolean',
  positiveInteger: (val) => Number.isInteger(val) && val > 0,
  enum: (allowedValues) => (val) => allowedValues.includes(val),
  range: (min, max) => (val) => typeof val === 'number' && val >= min && val <= max
}
```

### Error Handling
```javascript
// Standard RDCP error responses
function createControlError(code, message, details = {}) {
  return {
    error: {
      code,
      message,
      details,
      protocol: 'rdcp/1.0'
    }
  }
}
```

This Application Control Plane pattern provides a standardized way to expose runtime controls while maintaining type safety, audit trails, and protocol compliance with RDCP v1.0.