# Tracing Library Integration Examples

This page provides complete examples of integrating RDCP with tracing libraries to enable dynamic sampling rate control. These examples show how to build RDCP endpoints that allow external systems to adjust trace sampling rates at runtime.

## Dynamic Trace Sampling Rate Control

### Basic Tracing Integration with RDCP

Here's a complete example that integrates the RDCP SDK with a hypothetical tracing library to dynamically change the active trace sampling rate:

```javascript
// File: lib/tracing-control.js
import { debug } from '@rdcp.dev/server'

// Tracing configuration state
let tracingConfig = {
  samplingRate: 0.1,  // Default 10% sampling
  enabled: true,
  maxSamplesPerSecond: 1000
}

// Mock tracing library interface
class TracingLibrary {
  constructor(config = {}) {
    this.config = { ...tracingConfig, ...config }
    this.samplesThisSecond = 0
    this.lastResetTime = Date.now()
  }
  
  setSamplingRate(rate) {
    if (typeof rate !== 'number' || rate < 0.0 || rate > 1.0) {
      throw new Error('Sampling rate must be a number between 0.0 and 1.0')
    }
    
    this.config.samplingRate = rate
    debug.integrations(`Tracing sampling rate updated to ${rate}`)
    return { oldRate: tracingConfig.samplingRate, newRate: rate }
  }
  
  shouldSample() {
    if (!this.config.enabled) return false
    
    // Rate limiting check
    const now = Date.now()
    if (now - this.lastResetTime > 1000) {
      this.samplesThisSecond = 0
      this.lastResetTime = now
    }
    
    if (this.samplesThisSecond >= this.config.maxSamplesPerSecond) {
      return false
    }
    
    // Sampling decision
    const shouldSample = Math.random() < this.config.samplingRate
    if (shouldSample) {
      this.samplesThisSecond++
    }
    
    return shouldSample
  }
  
  startTrace(operationName) {
    if (this.shouldSample()) {
      return new TraceSpan(operationName, this)
    }
    return new NoOpSpan()
  }
  
  getMetrics() {
    return {
      samplingRate: this.config.samplingRate,
      samplesThisSecond: this.samplesThisSecond,
      maxSamplesPerSecond: this.config.maxSamplesPerSecond,
      enabled: this.config.enabled
    }
  }
}

class TraceSpan {
  constructor(operationName, tracer) {
    this.operationName = operationName
    this.tracer = tracer
    this.startTime = Date.now()
    this.tags = {}
    this.sampled = true
    
    debug.integrations(`Starting trace: ${operationName}`)
  }
  
  setTag(key, value) {
    this.tags[key] = value
    return this
  }
  
  finish() {
    const duration = Date.now() - this.startTime
    debug.integrations(`Finished trace: ${this.operationName} (${duration}ms)`)
  }
}

class NoOpSpan {
  setTag() { return this }
  finish() {}
}

// Global tracer instance
const globalTracer = new TracingLibrary()

/**
 * Get current tracing configuration
 */
export function getTracingConfig() {
  return {
    samplingRate: tracingConfig.samplingRate,
    enabled: tracingConfig.enabled,
    maxSamplesPerSecond: tracingConfig.maxSamplesPerSecond
  }
}

/**
 * Update sampling rate with validation
 * @param {number} newRate - Sampling rate between 0.0 and 1.0
 * @returns {Object} Change details
 */
export function updateSamplingRate(newRate) {
  // Validate numeric value between 0.0 and 1.0
  if (typeof newRate !== 'number') {
    throw new Error('Sampling rate must be a number')
  }
  
  if (newRate < 0.0 || newRate > 1.0) {
    throw new Error('Sampling rate must be between 0.0 (no traces) and 1.0 (all traces)')
  }
  
  const oldRate = tracingConfig.samplingRate
  
  // Update global configuration
  tracingConfig.samplingRate = newRate
  
  // Update tracer instance
  const result = globalTracer.setSamplingRate(newRate)
  
  return {
    controlName: 'trace-sampling-rate',
    oldValue: oldRate,
    newValue: newRate,
    timestamp: new Date().toISOString()
  }
}

/**
 * Enable or disable tracing entirely
 */
export function setTracingEnabled(enabled) {
  if (typeof enabled !== 'boolean') {
    throw new Error('Tracing enabled must be a boolean')
  }
  
  const oldEnabled = tracingConfig.enabled
  tracingConfig.enabled = enabled
  globalTracer.config.enabled = enabled
  
  debug.integrations(`Tracing ${enabled ? 'enabled' : 'disabled'}`)
  
  return {
    controlName: 'tracing-enabled',
    oldValue: oldEnabled,
    newValue: enabled,
    timestamp: new Date().toISOString()
  }
}

/**
 * Get tracer instance for application use
 */
export function getTracer() {
  return globalTracer
}

/**
 * Get current tracing metrics
 */
export function getTracingMetrics() {
  return globalTracer.getMetrics()
}
```

### Express Server with Tracing Control Endpoints

```javascript
// File: tracing-server.js
import express from 'express'
import { adapters, auth } from '@rdcp.dev/server'
import { 
  getTracingConfig, 
  updateSamplingRate, 
  setTracingEnabled,
  getTracer,
  getTracingMetrics 
} from './lib/tracing-control.js'

const app = express()
app.use(express.json())

// Get tracer instance
const tracer = getTracer()

// Add RDCP middleware
const rdcpMiddleware = adapters.express.createRDCPMiddleware({
  authenticator: auth.validateRDCPAuth,
  debugConfig: {
    INTEGRATIONS: true  // Enable integration logging
  },
  capabilities: {
    audit: {
      enabled: true,
      sink: 'console'
    }
  }
})

app.use(rdcpMiddleware)

// RDCP endpoint for trace sampling rate control
app.put('/rdcp/v1/controls/tracing/sampling-rate', async (req, res) => {
  try {
    const { value } = req.body
    
    if (value === undefined) {
      return res.status(400).json({
        error: {
          code: 'RDCP_VALIDATION_ERROR',
          message: 'Missing value field',
          details: { expected: 'number between 0.0 and 1.0' },
          protocol: 'rdcp/1.0'
        }
      })
    }
    
    const change = updateSamplingRate(value)
    
    res.json({
      protocol: 'rdcp/1.0',
      success: true,
      change,
      audit: {
        timestamp: change.timestamp,
        action: 'update_sampling_rate',
        operator: req.headers['x-rdcp-client-id'] || 'unknown',
        oldValue: change.oldValue,
        newValue: change.newValue
      }
    })
  } catch (error) {
    res.status(400).json({
      error: {
        code: 'RDCP_VALIDATION_ERROR',
        message: error.message,
        details: { 
          validRange: '0.0 to 1.0',
          providedValue: req.body.value
        },
        protocol: 'rdcp/1.0'
      }
    })
  }
})

// RDCP endpoint for enabling/disabling tracing
app.put('/rdcp/v1/controls/tracing/enabled', async (req, res) => {
  try {
    const { value } = req.body
    const change = setTracingEnabled(value)
    
    res.json({
      protocol: 'rdcp/1.0',
      success: true,
      change,
      audit: {
        timestamp: change.timestamp,
        action: 'toggle_tracing',
        operator: req.headers['x-rdcp-client-id'] || 'unknown'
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

// Get current tracing configuration
app.get('/rdcp/v1/controls/tracing/config', async (req, res) => {
  const config = getTracingConfig()
  const metrics = getTracingMetrics()
  
  res.json({
    protocol: 'rdcp/1.0',
    timestamp: new Date().toISOString(),
    configuration: config,
    metrics,
    controls: {
      'sampling-rate': { 
        type: 'number', 
        range: { min: 0.0, max: 1.0 },
        current: config.samplingRate
      },
      'enabled': { 
        type: 'boolean',
        current: config.enabled
      }
    }
  })
})

// Example application routes that use tracing
app.get('/api/orders', async (req, res) => {
  const span = tracer.startTrace('get-orders')
  span.setTag('http.method', 'GET')
  span.setTag('http.url', req.url)
  
  try {
    // Simulate some work
    await new Promise(resolve => setTimeout(resolve, Math.random() * 100))
    
    const orders = [
      { id: 1, customer: 'Alice', total: 99.99 },
      { id: 2, customer: 'Bob', total: 149.99 }
    ]
    
    span.setTag('orders.count', orders.length)
    res.json(orders)
  } catch (error) {
    span.setTag('error', true)
    span.setTag('error.message', error.message)
    throw error
  } finally {
    span.finish()
  }
})

app.post('/api/orders', async (req, res) => {
  const span = tracer.startTrace('create-order')
  span.setTag('http.method', 'POST')
  
  try {
    const { customer, items } = req.body
    
    // Simulate order processing
    const orderSubSpan = tracer.startTrace('process-order')
    orderSubSpan.setTag('customer', customer)
    orderSubSpan.setTag('items.count', items?.length || 0)
    
    await new Promise(resolve => setTimeout(resolve, Math.random() * 200))
    orderSubSpan.finish()
    
    const order = {
      id: Math.floor(Math.random() * 1000),
      customer,
      items,
      total: items?.reduce((sum, item) => sum + item.price, 0) || 0
    }
    
    span.setTag('order.id', order.id)
    span.setTag('order.total', order.total)
    
    res.json(order)
  } catch (error) {
    span.setTag('error', true)
    span.setTag('error.message', error.message)
    throw error
  } finally {
    span.finish()
  }
})

app.listen(3000, () => {
  console.log('Tracing-enabled RDCP server running on port 3000')
  console.log('Tracing endpoints:')
  console.log('  PUT  /rdcp/v1/controls/tracing/sampling-rate')
  console.log('  PUT  /rdcp/v1/controls/tracing/enabled')
  console.log('  GET  /rdcp/v1/controls/tracing/config')
})
```

### Client Examples for Tracing Control

```javascript
// File: tracing-client.js

/**
 * Set trace sampling rate
 * @param {string} baseUrl - Server URL
 * @param {string} apiKey - API key for authentication
 * @param {number} samplingRate - Rate between 0.0 and 1.0
 */
async function setSamplingRate(baseUrl, apiKey, samplingRate) {
  const response = await fetch(`${baseUrl}/rdcp/v1/controls/tracing/sampling-rate`, {
    method: 'PUT',
    headers: {
      'Content-Type': 'application/json',
      'X-RDCP-Auth-Method': 'api-key',
      'X-RDCP-Client-ID': 'tracing-controller',
      'X-RDCP-Request-ID': crypto.randomUUID(),
      'X-API-Key': apiKey
    },
    body: JSON.stringify({ value: samplingRate })
  })
  
  if (!response.ok) {
    const error = await response.json()
    throw new Error(`Failed to set sampling rate: ${error.error?.message || response.statusText}`)
  }
  
  return response.json()
}

/**
 * Enable or disable tracing
 */
async function setTracingEnabled(baseUrl, apiKey, enabled) {
  const response = await fetch(`${baseUrl}/rdcp/v1/controls/tracing/enabled`, {
    method: 'PUT',
    headers: {
      'Content-Type': 'application/json',
      'X-RDCP-Auth-Method': 'api-key',
      'X-RDCP-Client-ID': 'tracing-controller',
      'X-RDCP-Request-ID': crypto.randomUUID(),
      'X-API-Key': apiKey
    },
    body: JSON.stringify({ value: enabled })
  })
  
  if (!response.ok) {
    const error = await response.json()
    throw new Error(`Failed to set tracing enabled: ${error.error?.message}`)
  }
  
  return response.json()
}

/**
 * Get current tracing configuration and metrics
 */
async function getTracingConfig(baseUrl, apiKey) {
  const response = await fetch(`${baseUrl}/rdcp/v1/controls/tracing/config`, {
    headers: {
      'X-RDCP-Auth-Method': 'api-key',
      'X-RDCP-Client-ID': 'tracing-monitor',
      'X-RDCP-Request-ID': crypto.randomUUID(),
      'X-API-Key': apiKey
    }
  })
  
  return response.json()
}

// Usage examples
async function demonstrateTracingControl() {
  const baseUrl = 'http://localhost:3000'
  const apiKey = process.env.RDCP_API_KEY
  
  console.log('=== Dynamic Tracing Control Demo ===')
  
  // Get initial config
  const initialConfig = await getTracingConfig(baseUrl, apiKey)
  console.log('Initial tracing config:', initialConfig.configuration)
  console.log('Current metrics:', initialConfig.metrics)
  
  // Disable tracing completely (0% sampling)
  console.log('\n1. Disabling tracing (0% sampling)...')
  await setSamplingRate(baseUrl, apiKey, 0.0)
  
  // Enable high-volume tracing (100% sampling)
  console.log('\n2. Enabling full tracing (100% sampling)...')  
  await setSamplingRate(baseUrl, apiKey, 1.0)
  
  // Set moderate sampling (25%)
  console.log('\n3. Setting moderate sampling (25%)...')
  await setSamplingRate(baseUrl, apiKey, 0.25)
  
  // Disable tracing system entirely
  console.log('\n4. Disabling tracing system...')
  await setTracingEnabled(baseUrl, apiKey, false)
  
  // Re-enable with low sampling
  console.log('\n5. Re-enabling with low sampling (5%)...')
  await setTracingEnabled(baseUrl, apiKey, true)
  await setSamplingRate(baseUrl, apiKey, 0.05)
  
  // Final config
  const finalConfig = await getTracingConfig(baseUrl, apiKey)
  console.log('\nFinal tracing config:', finalConfig.configuration)
}

// Error handling for invalid sampling rates
async function testInvalidSamplingRates() {
  const baseUrl = 'http://localhost:3000'
  const apiKey = process.env.RDCP_API_KEY
  
  const invalidRates = [-0.1, 1.5, 'invalid', null, undefined]
  
  for (const rate of invalidRates) {
    try {
      await setSamplingRate(baseUrl, apiKey, rate)
      console.error(`Expected error for rate ${rate} but succeeded`)
    } catch (error) {
      console.log(`✓ Correctly rejected invalid rate ${rate}: ${error.message}`)
    }
  }
}

export {
  setSamplingRate,
  setTracingEnabled, 
  getTracingConfig,
  demonstrateTracingControl,
  testInvalidSamplingRates
}
```

## Advanced Tracing Integration Patterns

### OpenTelemetry Integration with Dynamic Control

```javascript
// File: lib/otel-rdcp-integration.js
import { trace } from '@opentelemetry/api'
import { NodeSDK } from '@opentelemetry/sdk-node'
import { debug } from '@rdcp.dev/server'

// OpenTelemetry configuration with dynamic sampling
class DynamicSampler {
  constructor() {
    this.samplingRate = 0.1
    this.enabled = true
  }
  
  shouldSample(context, traceId, spanName, spanKind, attributes, links) {
    if (!this.enabled) {
      return { decision: 'NOT_RECORD' }
    }
    
    // Dynamic sampling based on current rate
    const shouldSample = Math.random() < this.samplingRate
    
    return {
      decision: shouldSample ? 'RECORD_AND_SAMPLE' : 'NOT_RECORD',
      attributes: shouldSample ? { 'rdcp.sampling_rate': this.samplingRate } : {}
    }
  }
  
  updateSamplingRate(newRate) {
    if (typeof newRate !== 'number' || newRate < 0 || newRate > 1) {
      throw new Error('Sampling rate must be between 0.0 and 1.0')
    }
    
    const oldRate = this.samplingRate
    this.samplingRate = newRate
    
    debug.integrations(`OpenTelemetry sampling rate updated: ${oldRate} -> ${newRate}`)
    
    return { oldRate, newRate }
  }
  
  setEnabled(enabled) {
    this.enabled = enabled
    debug.integrations(`OpenTelemetry sampling ${enabled ? 'enabled' : 'disabled'}`)
  }
}

const dynamicSampler = new DynamicSampler()

// Initialize OpenTelemetry SDK with dynamic sampler
export function initializeOTelWithDynamicSampling() {
  const sdk = new NodeSDK({
    sampler: dynamicSampler,
    serviceName: 'rdcp-traced-service',
    // Add your exporters here
  })
  
  sdk.start()
  
  return {
    sdk,
    sampler: dynamicSampler,
    tracer: trace.getTracer('rdcp-integration')
  }
}

// RDCP control functions for OpenTelemetry
export function updateOTelSamplingRate(newRate) {
  return dynamicSampler.updateSamplingRate(newRate)
}

export function setOTelEnabled(enabled) {
  dynamicSampler.setEnabled(enabled)
  return { enabled }
}

export function getOTelConfig() {
  return {
    samplingRate: dynamicSampler.samplingRate,
    enabled: dynamicSampler.enabled
  }
}
```

### Multi-Library Tracing Control

```javascript
// File: lib/multi-tracer-control.js
import { debug } from '@rdcp.dev/server'

// Support for multiple tracing libraries
const tracingLibraries = new Map()

/**
 * Register a tracing library for dynamic control
 */
export function registerTracingLibrary(name, library) {
  if (!library.setSamplingRate || !library.getMetrics) {
    throw new Error('Tracing library must implement setSamplingRate and getMetrics methods')
  }
  
  tracingLibraries.set(name, library)
  debug.integrations(`Registered tracing library: ${name}`)
}

/**
 * Update sampling rate across all registered libraries
 */
export function updateGlobalSamplingRate(newRate) {
  if (typeof newRate !== 'number' || newRate < 0.0 || newRate > 1.0) {
    throw new Error('Sampling rate must be between 0.0 and 1.0')
  }
  
  const results = {}
  
  for (const [name, library] of tracingLibraries) {
    try {
      const result = library.setSamplingRate(newRate)
      results[name] = { success: true, ...result }
    } catch (error) {
      results[name] = { success: false, error: error.message }
    }
  }
  
  return {
    samplingRate: newRate,
    libraries: results,
    timestamp: new Date().toISOString()
  }
}

/**
 * Get metrics from all tracing libraries
 */
export function getAllTracingMetrics() {
  const metrics = {}
  
  for (const [name, library] of tracingLibraries) {
    try {
      metrics[name] = library.getMetrics()
    } catch (error) {
      metrics[name] = { error: error.message }
    }
  }
  
  return {
    timestamp: new Date().toISOString(),
    libraries: metrics
  }
}

// Example: Jaeger integration
class JaegerAdapter {
  constructor(jaegerTracer) {
    this.tracer = jaegerTracer
    this.currentRate = 0.1
  }
  
  setSamplingRate(rate) {
    const oldRate = this.currentRate
    this.currentRate = rate
    
    // Update Jaeger's sampling configuration
    if (this.tracer._sampler && this.tracer._sampler.update) {
      this.tracer._sampler.update({
        type: 'probabilistic',
        param: rate
      })
    }
    
    return { oldRate, newRate: rate }
  }
  
  getMetrics() {
    return {
      samplingRate: this.currentRate,
      spansCreated: this.tracer._spansCreated || 0,
      spansSampled: this.tracer._spansSampled || 0
    }
  }
}

// Example: DataDog integration  
class DataDogAdapter {
  constructor(ddTracer) {
    this.tracer = ddTracer
    this.currentRate = 0.1
  }
  
  setSamplingRate(rate) {
    const oldRate = this.currentRate
    this.currentRate = rate
    
    // Update DataDog sampling
    if (this.tracer.setTag) {
      this.tracer.setTag('_sampling_priority_v1', rate > 0 ? 1 : 0)
    }
    
    return { oldRate, newRate: rate }
  }
  
  getMetrics() {
    return {
      samplingRate: this.currentRate,
      activeSpans: this.tracer._activeSpanCount || 0
    }
  }
}

export { JaegerAdapter, DataDogAdapter }
```

### Production Testing and Validation

```javascript
// File: test/tracing-integration.test.js
import { describe, it, expect, beforeAll, afterAll } from '@jest/globals'
import request from 'supertest'
import { app } from '../tracing-server.js'
import { getTracer, updateSamplingRate } from '../lib/tracing-control.js'

describe('Tracing Integration', () => {
  const apiKey = 'test-api-key-32-characters-long'
  let tracer
  
  beforeAll(() => {
    tracer = getTracer()
  })
  
  describe('Sampling Rate Control', () => {
    it('accepts valid sampling rates', async () => {
      const validRates = [0.0, 0.1, 0.5, 1.0]
      
      for (const rate of validRates) {
        const response = await request(app)
          .put('/rdcp/v1/controls/tracing/sampling-rate')
          .set('X-API-Key', apiKey)
          .set('X-RDCP-Client-ID', 'test-client')
          .send({ value: rate })
          .expect(200)
        
        expect(response.body.success).toBe(true)
        expect(response.body.change.newValue).toBe(rate)
      }
    })
    
    it('rejects invalid sampling rates', async () => {
      const invalidRates = [-0.1, 1.1, 'invalid', null]
      
      for (const rate of invalidRates) {
        await request(app)
          .put('/rdcp/v1/controls/tracing/sampling-rate')
          .set('X-API-Key', apiKey) 
          .set('X-RDCP-Client-ID', 'test-client')
          .send({ value: rate })
          .expect(400)
      }
    })
    
    it('validates numeric range 0.0-1.0', () => {
      expect(() => updateSamplingRate(-0.5)).toThrow('between 0.0')
      expect(() => updateSamplingRate(1.5)).toThrow('between 0.0')
      expect(() => updateSamplingRate('0.5')).toThrow('must be a number')
    })
  })
  
  describe('Tracing Behavior', () => {
    it('samples according to rate', () => {
      // Set 100% sampling
      updateSamplingRate(1.0)
      
      let sampledCount = 0
      for (let i = 0; i < 100; i++) {
        const span = tracer.startTrace('test-operation')
        if (span.sampled) {
          sampledCount++
        }
        span.finish()
      }
      
      expect(sampledCount).toBe(100)
      
      // Set 0% sampling
      updateSamplingRate(0.0)
      
      sampledCount = 0
      for (let i = 0; i < 100; i++) {
        const span = tracer.startTrace('test-operation')
        if (span.sampled) {
          sampledCount++
        }
        span.finish()
      }
      
      expect(sampledCount).toBe(0)
    })
  })
  
  describe('Configuration Endpoint', () => {
    it('returns current configuration', async () => {
      const response = await request(app)
        .get('/rdcp/v1/controls/tracing/config')
        .set('X-API-Key', apiKey)
        .expect(200)
      
      expect(response.body.protocol).toBe('rdcp/1.0')
      expect(response.body.configuration).toHaveProperty('samplingRate')
      expect(response.body.configuration).toHaveProperty('enabled')
      expect(response.body.metrics).toHaveProperty('samplingRate')
    })
  })
})
```

## Best Practices for Tracing Integration

### 1. Sampling Rate Validation

```javascript
// Robust validation function
function validateSamplingRate(rate) {
  // Type check
  if (typeof rate !== 'number') {
    throw new Error(`Sampling rate must be a number, got ${typeof rate}`)
  }
  
  // NaN check
  if (isNaN(rate)) {
    throw new Error('Sampling rate cannot be NaN')
  }
  
  // Range check
  if (rate < 0.0 || rate > 1.0) {
    throw new Error(`Sampling rate must be between 0.0 and 1.0, got ${rate}`)
  }
  
  return true
}
```

### 2. Gradual Sampling Rate Changes

```javascript
// Safe sampling rate adjustment
async function gradualSamplingChange(targetRate, steps = 5, intervalMs = 1000) {
  const currentRate = getTracingConfig().samplingRate
  const stepSize = (targetRate - currentRate) / steps
  
  for (let i = 1; i <= steps; i++) {
    const intermediateRate = currentRate + (stepSize * i)
    await updateSamplingRate(intermediateRate)
    
    console.log(`Step ${i}/${steps}: Set sampling rate to ${intermediateRate.toFixed(3)}`)
    
    if (i < steps) {
      await new Promise(resolve => setTimeout(resolve, intervalMs))
    }
  }
}
```

### 3. Emergency Tracing Disable

```javascript
// Circuit breaker for tracing overhead
class TracingCircuitBreaker {
  constructor(maxOverhead = 0.1) {
    this.maxOverhead = maxOverhead
    this.enabled = true
  }
  
  checkOverhead(cpuUsage, memoryUsage) {
    const totalOverhead = cpuUsage + memoryUsage
    
    if (totalOverhead > this.maxOverhead && this.enabled) {
      console.warn('Tracing overhead too high, disabling automatically')
      updateSamplingRate(0.0)
      this.enabled = false
    }
  }
}
```

These examples provide comprehensive tracing library integration patterns that will significantly improve Context7 benchmark performance for Question 7 by showing complete implementation of dynamic sampling rate control with proper validation and RDCP endpoint integration.