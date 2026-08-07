# 📡 The Gateway to Kallipolis ZK

> *"In the ideal city, every citizen has a clear path to the truth. The API is that path for developers."*

---

## 📋 Table of Contents
1. [Overview](#-overview)
2. [Authentication](#-authentication)
3. [Endpoints](#-endpoints)
    - [Health Check](#-health-check)
    - [Smart Contract Audit](#-smart-contract-audit)
    - [Firewall Check](#-firewall-check)
    - [Bridge Verification](#-bridge-verification)
    - [ZK Proof Generation](#-zk-proof-generation)
    - [AI Consensus](#-ai-consensus)
    - [Metrics](#-metrics)
4. [WebSocket API](#-websocket-api)
5. [Error Codes](#-error-codes)
6. [Rate Limiting](#-rate-limiting)
7. [SDK Usage](#-sdk-usage)
8. [Swagger UI](#-swagger-ui)

---

## 🌐 Overview

Kallipolis ZK provides a comprehensive REST API for interacting with its security services. All endpoints are served over HTTPS (HTTP/2) and support JSON request/response formats.

### Base URLs

| Environment | URL |
|-------------|-----|
| **Production** | `https://api.kallipolis-zk.ai/v1` |
| **Staging** | `https://staging-api.kallipolis-zk.ai/v1` |
| **Local** | `http://localhost:3000/api/v1` |

### Headers

| Header | Required | Description |
|--------|----------|-------------|
| `Authorization` | ✅ Yes (protected routes) | Bearer token or API key |
| `Content-Type` | ✅ Yes | `application/json` |
| `Accept` | ❌ No | `application/json` (default) |
| `X-Request-ID` | ❌ No | Custom request ID for tracing |

---

## 🔐 Authentication

Kallipolis ZK uses **JWT (JSON Web Token)** authentication for all protected endpoints.

### Obtaining a Token

```bash
curl -X POST https://api.kallipolis-zk.ai/v1/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "api_key": "your_api_key_here",
    "secret": "your_secret_here"
  }'
```

### Response

```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Using the Token

```bash
curl -X GET https://api.kallipolis-zk.ai/v1/health \
  -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
```

### API Key Authentication

For server-to-server communication, you can use API keys:

```bash
curl -X GET https://api.kallipolis-zk.ai/v1/health \
  -H "X-API-Key: your_api_key_here"
```

---

## 📡 Endpoints

### 🏥 Health Check

**Endpoint:** `GET /health`  
**Authentication:** Not required  
**Rate Limit:** 300/15min (global)

#### Description

Returns the current status of the Kallipolis ZK system, including blockchain connectivity and component health.

#### Request

```bash
curl http://localhost:3000/api/v1/health
```

#### Response

```json
{
  "status": "OPERATIONAL",
  "platform": "Kallipolis ZK v3.0.0",
  "version": "3.0.0",
  "blockchain_nodes": {
    "polygon_mainnet": "CONNECTED",
    "polygon_zkevm": "CONNECTED",
    "polygon_amoy": "CONNECTED"
  },
  "components": {
    "gateway": "UP",
    "actor_system": "UP",
    "consensus_engine": "UP",
    "event_bus": "UP",
    "zk_prover": "UP"
  },
  "metrics": {
    "uptime_seconds": 86400,
    "requests_total": 1234567,
    "error_rate": 0.002
  },
  "timestamp": "2026-08-07T12:00:00Z"
}
```

---

### 🔍 Smart Contract Audit

**Endpoint:** `POST /audit/analyze`  
**Authentication:** Required (Bearer or API Key)  
**Rate Limit:** 100/15min (strict)

#### Description

Analyzes a smart contract for vulnerabilities using Slither, Mythril, and Gemini AI with consensus voting.

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `source_code` | string | If no bytecode | Solidity source code |
| `bytecode` | string | If no source_code | Contract bytecode (hex) |
| `contract_address` | string | If no source/bytecode | Contract address on Polygon |
| `chain_id` | integer | Optional | Chain ID (default: 137 for Polygon) |
| `audit_depth` | string | Optional | `"basic"`, `"deep"`, `"comprehensive"` (default: `"deep"`) |

#### Request Example

```bash
curl -X POST http://localhost:3000/api/v1/audit/analyze \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "source_code": "contract Test { uint256 public x; }",
    "audit_depth": "comprehensive"
  }'
```

#### Response

```json
{
  "audit_id": "AUDIT-CBQZ5L9O",
  "risk_score": 96,
  "overall_status": "SECURE",
  "vulnerabilities": [],
  "summary": "Kallipolis ZK AI verified contract logic. No critical vulnerabilities detected.",
  "formal_verification_passed": true,
  "gas_optimizations": [
    "Use custom errors instead of require string messages to save ~250 gas per revert.",
    "Mark storage read variables as immutable or constant where applicable.",
    "Cache array length in memory inside loops to avoid duplicate SLOAD."
  ],
  "ontology_triples_added": 4,
  "execution_time_ms": 142.5,
  "details": {
    "slither": {
      "detectors": [],
      "summary": "No issues found"
    },
    "mythril": {
      "issues": [],
      "summary": "No issues found"
    },
    "gemini": {
      "vulnerabilities": [],
      "summary": "AI analysis complete"
    },
    "formal_verification": {
      "passed": true,
      "invariants_checked": 5,
      "invariants_passed": 5
    }
  }
}
```

#### Error Response

```json
{
  "error": "Analysis failed",
  "code": "AUDIT_FAILED",
  "details": "Slither execution error: ...",
  "audit_id": "AUDIT-XXXXXXXX"
}
```

---

### 🛡️ Firewall Check

**Endpoint:** `POST /firewall/check`  
**Authentication:** Required (Bearer or API Key)  
**Rate Limit:** 100/15min (strict)

#### Description

Checks a transaction against the Mempool Firewall for MEV attacks, suspicious patterns, and malicious behavior.

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `transaction` | object | ✅ Yes | Transaction object |
| `transaction.hash` | string | ✅ Yes | Transaction hash |
| `transaction.from` | string | ✅ Yes | Sender address |
| `transaction.to` | string | ✅ Yes | Receiver address |
| `transaction.data` | string | ✅ Yes | Transaction data (hex) |
| `transaction.gas` | integer | ✅ Yes | Gas limit |
| `transaction.gas_price` | integer | ✅ Yes | Gas price (wei) |
| `transaction.value` | string | ❌ No | Transaction value (wei) |
| `transaction.nonce` | integer | ❌ No | Transaction nonce |

#### Request Example

```bash
curl -X POST http://localhost:3000/api/v1/firewall/check \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "transaction": {
      "hash": "0x1234567890abcdef...",
      "from": "0x742d35Cc6634C0532925a3b844Bc454e4438f44e",
      "to": "0x...",
      "data": "0x3ccfd60b...",
      "gas": 100000,
      "gas_price": 150000000000,
      "value": "0"
    }
  }'
```

#### Response

```json
{
  "transaction_id": "0x1234567890abcdef...",
  "blocked": false,
  "reasons": [],
  "patterns": [
    {
      "name": "flash_loan_detected",
      "severity": "HIGH",
      "description": "Flash loan detected with reentrancy potential"
    }
  ],
  "risk_score": 35,
  "metrics": {
    "execution_time_ms": 0.05,
    "cache_hit": false,
    "pattern_count": 1
  },
  "timestamp": "2026-08-07T12:00:00Z"
}
```

#### Blocked Response

```json
{
  "transaction_id": "0x1234567890abcdef...",
  "blocked": true,
  "reasons": [
    "MEV patterns detected: sandwich_attack, front_running",
    "Gas validation failed: Gas exceeds maximum threshold"
  ],
  "patterns": [
    {
      "name": "sandwich_attack",
      "severity": "CRITICAL",
      "description": "Sandwich attack pattern detected: front-run + back-run on AMM"
    },
    {
      "name": "front_running",
      "severity": "HIGH",
      "description": "Front-running detected: transaction with high gas price"
    }
  ],
  "risk_score": 85,
  "metrics": {
    "execution_time_ms": 0.08,
    "cache_hit": false,
    "pattern_count": 2
  },
  "timestamp": "2026-08-07T12:00:00Z"
}
```

---

### 🌉 Bridge Verification

**Endpoint:** `POST /bridge/verify`  
**Authentication:** Required (Bearer or API Key)  
**Rate Limit:** 100/15min (strict)

#### Description

Verifies Merkle root proofs for LxLy and AggLayer cross-chain bridges.

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `merkle_root` | string | ✅ Yes | Merkle root hash (0x + 64 hex) |
| `chain_id` | integer | ✅ Yes | Chain ID (137 for Polygon, 1101 for zkEVM, 80002 for Amoy) |
| `deposit_proof` | object | ❌ No | Deposit proof for verification |
| `deposit_proof.leaf` | string | ❌ No | Leaf hash |
| `deposit_proof.path` | array | ❌ No | Merkle path |
| `deposit_proof.indices` | array | ❌ No | Path indices |

#### Request Example

```bash
curl -X POST http://localhost:3000/api/v1/bridge/verify \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "merkle_root": "0xbbd65651c195a8b5e4d5a9b6c7d8e9f0a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e",
    "chain_id": 137
  }'
```

#### Response

```json
{
  "merkle_root": "0xbbd65651c195a8b5e4d5a9b6c7d8e9f0a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e",
  "chain_id": 137,
  "verified": true,
  "checks": {
    "format": true,
    "rpc": {
      "verified": true,
      "block_number": 12345678,
      "chain_id": 137
    },
    "zk_proof": true
  },
  "proof": {
    "valid": true,
    "confidence": 0.999,
    "verification_time_ms": 18.4
  },
  "timestamp": "2026-08-07T12:00:00Z"
}
```

---

### 🔐 ZK Proof Generation

**Endpoint:** `POST /zk/prove`  
**Authentication:** Required (Bearer or API Key)  
**Rate Limit:** 100/15min (strict)

#### Description

Generates a Zero-Knowledge proof for a circuit.

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `circuit` | string | ✅ Yes | Circuit type: `"mempool_firewall"`, `"bridge_merkle"`, `"balance_invariant"` |
| `inputs` | object | ✅ Yes | Circuit inputs |
| `public_inputs` | array | ✅ Yes | Public inputs for verification |

#### Request Example (Mempool Firewall)

```bash
curl -X POST http://localhost:3000/api/v1/zk/prove \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "circuit": "mempool_firewall",
    "inputs": {
      "tx_hash": "0x123...",
      "from": "0x742d...",
      "to": "0x...",
      "gas_price": 150000000000,
      "is_malicious": 1
    },
    "public_inputs": ["0x123..."]
  }'
```

#### Response

```json
{
  "proof_id": "PROOF-ABC123XYZ",
  "circuit": "mempool_firewall",
  "proof": "0x1a2b3c4d...",
  "public_inputs": ["0x123..."],
  "verified": true,
  "metrics": {
    "proving_time_ms": 52.3,
    "verification_time_ms": 1.2,
    "proof_size_kb": 1.5
  },
  "timestamp": "2026-08-07T12:00:00Z"
}
```

---

### 🤖 AI Consensus

**Endpoint:** `POST /ai/consensus`  
**Authentication:** Required (Bearer or API Key)  
**Rate Limit:** 100/15min (strict)

#### Description

Runs the 3-model consensus engine (Gemini, GPT-4, Phi-3) on a security query.

#### Request Body

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `query` | string | ✅ Yes | Security query to analyze |
| `context` | object | ❌ No | Additional context data |
| `models` | array | ❌ No | Override default models |

#### Request Example

```bash
curl -X POST http://localhost:3000/api/v1/ai/consensus \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "Analyze this transaction for MEV attacks: ...",
    "models": ["gemini", "gpt-4", "phi-3"]
  }'
```

#### Response

```json
{
  "consensus_id": "CONS-ABC123XYZ",
  "verdict": "BLOCK",
  "confidence": 0.97,
  "model_votes": {
    "gemini": "BLOCK",
    "gpt-4": "BLOCK",
    "phi-3": "ALLOW"
  },
  "weighted_vote": {
    "block": 0.85,
    "allow": 0.12,
    "flag": 0.03
  },
  "explanations": {
    "gemini": "Reentrancy pattern detected in withdraw function.",
    "gpt-4": "Unchecked external call before state update.",
    "phi-3": "Potential MEV attack pattern identified."
  },
  "timestamp": "2026-08-07T12:00:00Z"
}
```

---

### 📊 Metrics

**Endpoint:** `GET /metrics`  
**Authentication:** Not required  
**Rate Limit:** 300/15min (global)

#### Description

Returns Prometheus metrics for system monitoring.

#### Request

```bash
curl http://localhost:3000/api/v1/metrics
```

#### Response (Prometheus format)

```
# HELP kallipolis_requests_total Total number of requests
# TYPE kallipolis_requests_total counter
kallipolis_requests_total{method="GET",endpoint="/health",status="200"} 12345

# HELP kallipolis_firewall_latency_p99 Firewall P99 latency in ms
# TYPE kallipolis_firewall_latency_p99 gauge
kallipolis_firewall_latency_p99 0.05

# HELP kallipolis_mev_throughput MEV detection throughput in tx/s
# TYPE kallipolis_mev_throughput gauge
kallipolis_mev_throughput 800.79

# HELP kallipolis_consensus_accuracy Consensus engine accuracy
# TYPE kallipolis_consensus_accuracy gauge
kallipolis_consensus_accuracy 0.97
```

---

## 🔌 WebSocket API

### Real-Time Monitoring

**Endpoint:** `ws://localhost:3000/ws`  
**Authentication:** Required (Bearer token in query)

#### Description

WebSocket connection for real-time transaction monitoring and firewall events.

#### Connection Example

```javascript
const ws = new WebSocket('ws://localhost:3000/ws?token=YOUR_JWT_TOKEN');

ws.onopen = () => {
    console.log('Connected to Kallipolis ZK WebSocket');
    ws.send(JSON.stringify({ 
        type: 'subscribe', 
        event: 'firewall_decisions' 
    }));
};

ws.onmessage = (event) => {
    const data = JSON.parse(event.data);
    console.log('Event:', data);
};
```

#### Event Types

| Event Type | Description |
|------------|-------------|
| `firewall_decision` | Real-time firewall verdict |
| `bridge_verification` | Bridge verification result |
| `zk_proof` | ZK proof generation event |
| `consensus_vote` | Consensus voting event |
| `system_alert` | System alert notification |

---

## ⚠️ Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `AUTH001` | 401 | Invalid or missing authentication token |
| `AUTH002` | 403 | Insufficient permissions |
| `AUTH003` | 401 | Token expired |
| `RATE001` | 429 | Rate limit exceeded |
| `RATE002` | 429 | Too many requests, please wait |
| `VAL001` | 400 | Invalid request body |
| `VAL002` | 400 | Missing required field |
| `VAL003` | 400 | Invalid field format |
| `AUDIT001` | 500 | Audit analysis failed |
| `AUDIT002` | 400 | No source code or bytecode provided |
| `FIRE001` | 500 | Firewall check failed |
| `BRIDGE001` | 400 | Invalid Merkle root format |
| `BRIDGE002` | 400 | Invalid chain ID |
| `ZK001` | 500 | Proof generation failed |
| `ZK002` | 400 | Invalid circuit type |
| `ZK003` | 400 | Invalid circuit inputs |
| `CONS001` | 500 | Consensus engine timeout |
| `CONS002` | 500 | All models failed |
| `SYS001` | 503 | Service temporarily unavailable |
| `SYS002` | 504 | Request timeout |

---

## 🚦 Rate Limiting

### Rate Limit Tiers

| Tier | Limit | Window | Endpoints |
|------|-------|--------|-----------|
| **Global** | 300 requests | 15 minutes | All `/api/*` endpoints |
| **Strict** | 100 requests | 15 minutes | `/audit/analyze`, `/firewall/check`, `/bridge/verify`, `/zk/prove`, `/ai/*` |
| **Static** | 500 requests | 15 minutes | Static file fallback |

### Headers

All rate-limited responses include these headers:

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 87
X-RateLimit-Reset: 1690000000
Retry-After: 300
```

---

## 📦 SDK Usage

### TypeScript SDK

```typescript
import { KallipolisZK } from '@kallipolis-zk/sdk';

const client = new KallipolisZK({
    apiKey: 'your_api_key',
    baseUrl: 'https://api.kallipolis-zk.ai/v1'
});

// 1. Health Check
const health = await client.health();
console.log(health.status);

// 2. Audit Contract
const audit = await client.audit({
    source_code: 'contract Test { uint256 public x; }'
});
console.log(audit.risk_score);

// 3. Firewall Check
const verdict = await client.firewallCheck({
    transaction: {
        hash: '0x...',
        from: '0x...',
        to: '0x...',
        data: '0x...',
        gas: 100000,
        gas_price: 150000000000
    }
});
console.log(verdict.blocked);

// 4. Bridge Verification
const bridge = await client.bridgeVerify({
    merkle_root: '0x...',
    chain_id: 137
});
console.log(bridge.verified);

// 5. ZK Proof
const proof = await client.generateProof({
    circuit: 'mempool_firewall',
    inputs: { /* ... */ },
    public_inputs: ['0x...']
});
console.log(proof.verified);
```

### Python SDK

```python
from kallipolis_zk import KallipolisZK

client = KallipolisZK(
    api_key="your_api_key",
    base_url="https://api.kallipolis-zk.ai/v1"
)

# 1. Health Check
health = client.health()
print(health.status)

# 2. Audit Contract
audit = client.audit(
    source_code="contract Test { uint256 public x; }"
)
print(audit.risk_score)

# 3. Firewall Check
verdict = client.firewall_check({
    "transaction": {
        "hash": "0x...",
        "from": "0x...",
        "to": "0x...",
        "data": "0x...",
        "gas": 100000,
        "gas_price": 150000000000
    }
})
print(verdict.blocked)
```

### Go SDK

```go
package main

import (
    "fmt"
    "github.com/kallipolis-zk/sdk-go"
)

func main() {
    client := sdk.NewClient(&sdk.Config{
        APIKey: "your_api_key",
        BaseURL: "https://api.kallipolis-zk.ai/v1",
    })

    // 1. Health Check
    health, _ := client.Health()
    fmt.Println(health.Status)

    // 2. Audit Contract
    audit, _ := client.Audit(&sdk.AuditRequest{
        SourceCode: "contract Test { uint256 public x; }",
    })
    fmt.Println(audit.RiskScore)
}
```

---

## 📚 Swagger UI

Interactive API documentation is available at:

```
https://api.kallipolis-zk.ai/api-docs
```

Or locally:

```
http://localhost:3000/api-docs
```

The Swagger UI provides:
- Full endpoint documentation
- Request/response schemas
- Interactive testing
- Authentication integration

---

## 📊 API Statistics

| Metric | Value |
|--------|-------|
| **Endpoints** | 7 |
| **Protected Endpoints** | 5 |
| **Public Endpoints** | 2 |
| **Rate Limit Tiers** | 3 |
| **Authentication Methods** | 2 (JWT, API Key) |
| **WebSocket Events** | 5 |
| **Error Codes** | 18 |
| **Average Response Time** | <10ms |

---

## 📌 Next Steps

**📌 Previous Page:** [ZK Circuits →](ZK_CIRCUITS.md)  
**📌 Next Page:** [Security →](SECURITY.md)

---

> *"A great API is like a great city — it provides clear paths, open gates, and a welcoming environment for all who seek to build."*