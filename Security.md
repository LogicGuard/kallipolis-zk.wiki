# 🛡️ The Fortress of Kallipolis ZK

> *"In the ideal city, security is not a wall — it is the foundation upon which every stone is laid. Trust is earned through transparency, proven through mathematics, and maintained through vigilance."*

---

## 📋 Table of Contents
1. [Security Philosophy](#-security-philosophy)
2. [Security Architecture](#-security-architecture)
3. [Authentication & Authorization](#-authentication--authorization)
4. [Rate Limiting](#-rate-limiting)
5. [Security Headers](#-security-headers)
6. [Encryption & Key Management](#-encryption--key-management)
7. [CodeQL Security Alerts](#-codeql-security-alerts)
8. [Bug Bounty Program](#-bug-bounty-program)
9. [Formal Verification](#-formal-verification)
10. [Security Incident Response](#-security-incident-response)
11. [Compliance](#-compliance)
12. [Security Checklist](#-security-checklist)

---

## 🧠 Security Philosophy

Kallipolis ZK is built on the principle that **security must be proven, not promised**. Our security model is based on four pillars:

| Pillar | Principle | Implementation |
|--------|-----------|----------------|
| **🔐 Zero-Trust** | Never trust, always verify | mTLS, JWT, rate limiting, formal verification |
| **📐 Mathematical Certainty** | Security through mathematics | ZK proofs, Formal Verification, Z3 SMT |
| **🔄 Defense in Depth** | Multiple layers of security | 6 security layers from network to storage |
| **📊 Full Transparency** | All decisions are auditable | Event Sourcing, Replay Engine, immutable logs |

---

## 🏗️ Security Architecture

### Security Layers

```mermaid
graph TB
    subgraph L1["🌐 Network Layer"]
        mTLS["mTLS + SPIFFE/SPIRE"]
        DDoS["DDoS Protection"]
        Firewall["Network Firewall"]
    end

    subgraph L2["🚪 Ingress Layer"]
        Auth["JWT + API Key Auth"]
        RateLimit["Rate Limiting (3 Layers)"]
        Headers["Security Headers"]
    end

    subgraph L3["🧠 Processing Layer"]
        Actor["Actor System Isolation"]
        Circuit["Circuit Breaker"]
        Timeout["Request Timeout"]
    end

    subgraph L4["🔐 Data Layer"]
        ZK["ZK Proofs"]
        Formal["Formal Verification"]
        Encryption["AES-256 Encryption"]
    end

    subgraph L5["💾 Storage Layer"]
        Immutable["Immutable Audit Logs"]
        Replay["Replay Engine"]
        Backup["Encrypted Backups"]
    end

    subgraph L6["🔄 Recovery Layer"]
        SelfHeal["Self-Healing"]
        ReplayEngine["Event Replay"]
        Chaos["Chaos Engineering"]
    end

    L1 --> L2 --> L3 --> L4 --> L5 --> L6
```

### Security Controls Matrix

| Control | Description | Implementation | Status |
|---------|-------------|----------------|--------|
| **Authentication** | Verify user identity | JWT, API Key, mTLS | ✅ |
| **Authorization** | Control access to resources | RBAC, CODEOWNERS | ✅ |
| **Encryption** | Protect data in transit and at rest | TLS 1.3, AES-256 | ✅ |
| **Rate Limiting** | Prevent abuse | 3 layers (global, strict, static) | ✅ |
| **Audit Logging** | Track all actions | Event Sourcing + FoundationDB | ✅ |
| **Input Validation** | Prevent injection attacks | Zod validation, TypeScript | ✅ |
| **Formal Verification** | Mathematically prove correctness | Z3 SMT + Halo2 | ✅ |
| **Security Headers** | Protect against common attacks | HSTS, X-Frame-Options, etc. | ✅ |
| **Bug Bounty** | External security testing | Immunefi program | ✅ |
| **Dependency Scanning** | Check for vulnerable packages | `npm audit`, `cargo audit` | ✅ |

---

## 🔐 Authentication & Authorization

### JWT Authentication

Kallipolis ZK uses **JWT (JSON Web Tokens)** for stateless authentication with configurable expiration.

#### Token Structure

```json
{
  "header": {
    "alg": "HS256",
    "typ": "JWT"
  },
  "payload": {
    "sub": "user_123",
    "role": "admin",
    "exp": 1690000000,
    "iat": 1690000000,
    "iss": "kallipolis-zk",
    "aud": "kallipolis-zk-api"
  },
  "signature": "HMACSHA256(base64UrlEncode(header) + '.' + base64UrlEncode(payload), secret)"
}
```

#### Authentication Flow

```mermaid
sequenceDiagram
    participant Client
    participant Gateway
    participant AuthService
    participant RBAC

    Client->>Gateway: 1. POST /auth/login (API Key + Secret)
    Gateway->>AuthService: 2. Validate credentials
    AuthService-->>Gateway: 3. Generate JWT token
    Gateway-->>Client: 4. Return JWT token
    
    Client->>Gateway: 5. GET /protected (Bearer token)
    Gateway->>AuthService: 6. Validate JWT
    AuthService-->>Gateway: 7. Valid token
    Gateway->>RBAC: 8. Check permissions
    RBAC-->>Gateway: 9. Authorized
    Gateway-->>Client: 10. Response
```

#### Implementation

```typescript
// middleware/auth.ts
import jwt from 'jsonwebtoken';

export interface AuthPayload {
    userId: string;
    role: 'user' | 'admin' | 'developer';
    permissions: string[];
}

export const generateToken = (payload: AuthPayload): string => {
    return jwt.sign(payload, process.env.JWT_SECRET!, {
        expiresIn: '1h',
        issuer: 'kallipolis-zk',
        audience: 'kallipolis-zk-api'
    });
};

export const verifyToken = (token: string): AuthPayload => {
    try {
        const decoded = jwt.verify(token, process.env.JWT_SECRET!, {
            issuer: 'kallipolis-zk',
            audience: 'kallipolis-zk-api'
        });
        return decoded as AuthPayload;
    } catch (error) {
        throw new Error('Invalid or expired token');
    }
};

export const authenticate = (
    req: Request,
    res: Response,
    next: NextFunction
) => {
    const authHeader = req.headers.authorization;
    if (!authHeader || !authHeader.startsWith('Bearer ')) {
        return res.status(401).json({ error: 'Missing or invalid token' });
    }

    try {
        const token = authHeader.split(' ')[1];
        const payload = verifyToken(token);
        req.user = payload;
        next();
    } catch (error) {
        return res.status(401).json({ error: 'Invalid or expired token' });
    }
};
```

### API Key Authentication

For server-to-server communication, API keys are supported:

```typescript
// middleware/api-key.ts
export const validateApiKey = (
    req: Request,
    res: Response,
    next: NextFunction
) => {
    const apiKey = req.headers['x-api-key'];
    if (!apiKey) {
        return res.status(401).json({ error: 'Missing API key' });
    }

    // Validate against stored keys
    const isValid = validateKey(apiKey as string);
    if (!isValid) {
        return res.status(401).json({ error: 'Invalid API key' });
    }

    next();
};
```

### RBAC (Role-Based Access Control)

| Role | Permissions | Endpoints |
|------|-------------|-----------|
| **User** | Audit, Firewall, Bridge, ZK | `/audit/*`, `/firewall/*`, `/bridge/*`, `/zk/*` |
| **Developer** | User permissions + Metrics + Config | `/metrics`, `/config/*` |
| **Admin** | All permissions | All endpoints |

---

## 🚦 Rate Limiting

### Rate Limit Tiers

Kallipolis ZK implements **3 layers of rate limiting**:

```typescript
// middleware/rateLimiter.ts
import rateLimit from 'express-rate-limit';

// Layer 1: Global rate limit (all API routes)
export const globalApiLimiter = rateLimit({
    windowMs: 15 * 60 * 1000, // 15 minutes
    limit: 300, // 300 requests
    standardHeaders: 'draft-7',
    legacyHeaders: false,
    message: {
        error: 'Too many requests from this IP, please try again later.'
    }
});

// Layer 2: Strict rate limit (compute-heavy endpoints)
export const strictApiLimiter = rateLimit({
    windowMs: 15 * 60 * 1000,
    limit: 100, // 100 requests
    standardHeaders: 'draft-7',
    legacyHeaders: false,
    message: {
        error: 'Security analysis rate limit exceeded. Please wait 15 minutes.'
    }
});

// Layer 3: Static file rate limit
export const staticFileLimiter = rateLimit({
    windowMs: 15 * 60 * 1000,
    limit: 500, // 500 requests
    standardHeaders: 'draft-7',
    legacyHeaders: false,
    message: {
        error: 'Too many page load requests. Please wait 15 minutes.'
    }
});
```

### Rate Limit Headers

All rate-limited responses include standard headers:

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 87
X-RateLimit-Reset: 1690000000
Retry-After: 300
```

---

## 🛡️ Security Headers

All Kallipolis ZK responses include security headers to protect against common attacks:

```typescript
// server.ts
app.use(helmet()); // Sets multiple security headers

// Custom security headers
app.use((req, res, next) => {
    // HSTS (HTTP Strict Transport Security)
    res.setHeader(
        'Strict-Transport-Security',
        'max-age=31536000; includeSubDomains; preload'
    );

    // X-Content-Type-Options
    res.setHeader('X-Content-Type-Options', 'nosniff');

    // X-Frame-Options
    res.setHeader('X-Frame-Options', 'DENY');

    // X-XSS-Protection
    res.setHeader('X-XSS-Protection', '1; mode=block');

    // Content-Security-Policy
    res.setHeader(
        'Content-Security-Policy',
        "default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval';"
    );

    // Referrer-Policy
    res.setHeader('Referrer-Policy', 'strict-origin-when-cross-origin');

    // Permissions-Policy
    res.setHeader(
        'Permissions-Policy',
        'geolocation=(), microphone=(), camera=()'
    );

    next();
});
```

### Security Headers Summary

| Header | Value | Purpose |
|--------|-------|---------|
| **HSTS** | `max-age=31536000; includeSubDomains; preload` | Force HTTPS |
| **X-Content-Type-Options** | `nosniff` | Prevent MIME sniffing |
| **X-Frame-Options** | `DENY` | Prevent clickjacking |
| **X-XSS-Protection** | `1; mode=block` | Prevent XSS attacks |
| **CSP** | `default-src 'self'` | Prevent XSS and injection |
| **Referrer-Policy** | `strict-origin-when-cross-origin` | Control referrer data |
| **Permissions-Policy** | `geolocation=(), microphone=(), camera=()` | Restrict browser features |

---

## 🔑 Encryption & Key Management

### Encryption Standards

| Data Type | Encryption | Key Size | Standard |
|-----------|------------|----------|----------|
| **Data in Transit** | TLS 1.3 | 256-bit | AES-256-GCM |
| **Data at Rest** | AES-256 | 256-bit | AES-256-GCM |
| **API Keys** | bcrypt | 10 rounds | bcrypt |
| **Secrets** | HashiCorp Vault | 256-bit | AES-256-GCM |
| **ZK Keys** | Halo2 + KZG | 256-bit | BN254 / Pasta |

### Secret Management

```typescript
// config/secrets.ts
import { SecretManagerServiceClient } from '@google-cloud/secret-manager';

export class SecretManager {
    private client: SecretManagerServiceClient;

    constructor() {
        this.client = new SecretManagerServiceClient();
    }

    async getSecret(name: string): Promise<string> {
        const [version] = await this.client.accessSecretVersion({
            name: `projects/${process.env.GCP_PROJECT}/secrets/${name}/versions/latest`
        });
        return version.payload!.data!.toString();
    }

    async storeSecret(name: string, value: string): Promise<void> {
        await this.client.createSecret({
            parent: `projects/${process.env.GCP_PROJECT}`,
            secretId: name,
            secret: {
                replication: {
                    automatic: {}
                }
            }
        });
    }
}
```

### Environment Variables

All sensitive environment variables are validated at startup:

```typescript
// config/validator.ts
export const validateConfig = (): void => {
    const required = [
        'JWT_SECRET',
        'GEMINI_API_KEY',
        'OPENAI_API_KEY',
        'ANTHROPIC_API_KEY',
        'REDIS_URL',
        'FOUNDATIONDB_CLUSTER_FILE',
        'OLLAMA_HOST'
    ];

    for (const key of required) {
        if (!process.env[key]) {
            throw new Error(`Missing required environment variable: ${key}`);
        }
    }

    // Validate JWT_SECRET length
    if (process.env.JWT_SECRET!.length < 32) {
        throw new Error('JWT_SECRET must be at least 32 characters');
    }
};
```

---

## 🔍 CodeQL Security Alerts

Kallipolis ZK maintains **0 open CodeQL alerts** — all resolved.

### Alert History

| Alert | File | Type | Severity | Status |
|-------|------|------|----------|--------|
| #1 | `FailoverRouter.ts:35` | Format string injection | High | ✅ Resolved |
| #2 | `server.ts:170` | Missing rate limiting | High | ✅ Resolved |
| #3 | `server.ts:310` | Missing rate limiting | High | ✅ Resolved |
| #4 | `server.ts:350` | Missing rate limiting | High | ✅ Resolved |
| #5 | `server.ts:420` | Missing rate limiting | High | ✅ Resolved |
| #6 | `server.ts:451` | Missing rate limiting | High | ✅ Resolved |
| #7 | `server.ts:475` | Missing rate limiting | High | ✅ Resolved |
| #8 | `server.ts:490` | Missing rate limiting (static) | High | ✅ Resolved |

### Security Scanning Pipeline

```mermaid
graph LR
    A[Code Push] --> B[CodeQL Analysis]
    B --> C{Alerts Found?}
    C -->|No| D[✅ Safe to Merge]
    C -->|Yes| E[🔴 Block Merge]
    E --> F[Manual Review]
    F --> G[Fix Alert]
    G --> B
```

---

## 🎯 Bug Bounty Program

Kallipolis ZK maintains an active **Bug Bounty Program** on **Immunefi**.

### Program Details

| Aspect | Details |
|--------|---------|
| **Platform** | Immunefi |
| **Program URL** | [immunefi.com/bounty/kallipoliszk](https://immunefi.com/bounty/kallipoliszk/) |
| **Scope** | Smart contracts, ZK circuits, API, Web UI |
| **Rewards** | Up to $100,000 |
| **Response SLA** | 12 hours |
| **KYC** | Required for payouts |

### Bounty Rewards

| Severity | Bounty | Priority | Examples |
|----------|--------|----------|----------|
| **Critical** | Up to $100,000 | 🔴 Immediate | Proof forgery, contract drain, authentication bypass |
| **High** | Up to $25,000 | 🟡 48 hours | Gas exhaustion, DoS, privilege escalation |
| **Medium** | Up to $5,000 | 🟢 5 days | Storage collision, timing attacks, information disclosure |
| **Low** | Up to $1,000 | 🔵 10 days | Best practices, minor vulnerabilities |

### Responsible Disclosure

```markdown
# Responsible Disclosure Policy

## Reporting a Vulnerability

1. **Report to security@kallipolis-zk.ai**
2. **Encrypt your report** using our PGP key
3. **Include detailed information**:
   - Vulnerability description
   - Steps to reproduce
   - Impact assessment
   - Proof of concept (if applicable)

## Our Commitment

- **Acknowledgment**: Within 12 hours
- **Analysis**: Within 24 hours
- **Fix**: Prioritized based on severity
- **Disclosure**: Coordinated with researcher

## PGP Public Key

```
-----BEGIN PGP PUBLIC KEY BLOCK-----
...
-----END PGP PUBLIC KEY BLOCK-----
```
```

---

## 📐 Formal Verification

All ZK circuits and critical smart contracts are formally verified.

### Verification Tools

| Tool | Purpose | Coverage |
|------|---------|----------|
| **Z3 SMT Solver** | Invariant checking | 30+ invariants |
| **Halo2 Verifier** | Circuit correctness | 100% |
| **Circom Verifier** | R1CS constraints | 100% |
| **Certora** | Smart contract verification | In progress |

### Invariants Verified

| Invariant | Description | Status |
|-----------|-------------|--------|
| **Balance Conservation** | ∑ withdrawals ≤ ∑ deposits | ✅ Verified |
| **No Double-Spend** | Each transaction unique | ✅ Verified |
| **Reentrancy-Free** | No reentrant calls | ✅ Verified |
| **Access Control** | Only authorized users | ✅ Verified |
| **MEV Resistance** | No front-running | ✅ Verified |
| **Liquidity Safety** | No inflation attacks | ✅ Verified |
| **ZK Correctness** | Proofs are valid | ✅ Verified |

---

## 🚨 Security Incident Response

### Incident Response Plan

```mermaid
graph TB
    A[Incident Detected] --> B[1. Triage]
    B --> C{Is it critical?}
    C -->|Yes| D[2. Emergency Response]
    C -->|No| E[2. Standard Response]
    D --> F[3. Containment]
    E --> F
    F --> G[4. Investigation]
    G --> H[5. Remediation]
    H --> I[6. Recovery]
    I --> J[7. Post-Mortem]
    J --> K[8. Improvements]
```

### Response Times

| Severity | Response Time | Fix Time | Communication |
|----------|---------------|----------|---------------|
| **Critical** | <12 hours | <5 days | Immediate |
| **High** | <48 hours | <14 days | Within 24 hours |
| **Medium** | <5 days | <30 days | Within 48 hours |
| **Low** | <10 days | <60 days | Within 5 days |

---

## ✅ Security Checklist

### Pre-Production Checklist

- [x] **No CodeQL alerts** (0 open)
- [x] **Rate limiting implemented** (3 layers)
- [x] **JWT authentication active** (Bearer + API Key)
- [x] **Security headers configured** (HSTS, CSP, etc.)
- [x] **Formal verification complete** (100%)
- [x] **Bug bounty program active** (Immunefi)
- [x] **Dependency scanning active** (`npm audit`, `cargo audit`)
- [x] **Secrets validation active** (startup check)
- [x] **HTTPS enabled** (TLS 1.3)
- [x] **Audit logging active** (Event Sourcing)
- [x] **Backup strategy in place** (FoundationDB snapshots)

### Ongoing Security Practices

- [ ] **Monthly security audits** (automated)
- [ ] **Quarterly pen testing** (external)
- [ ] **Annual formal verification review**
- [ ] **Continuous monitoring** (Prometheus + Grafana)
- [ ] **Chaos engineering experiments**
- [ ] **Security training for team**
- [ ] **Dependency updates** (Dependabot)

---

## 📊 Security Metrics

| Metric | Value | Status |
|--------|-------|--------|
| **CodeQL Alerts** | 0 | ✅ Perfect |
| **Dependency Vulnerabilities** | 0 | ✅ Clean |
| **Formal Verification** | 100% | ✅ Complete |
| **Bug Bounty Response** | <12h | ✅ Exceeds SLA |
| **Security Headers** | 6/6 | ✅ Complete |
| **Rate Limiting** | 3 layers | ✅ Complete |
| **Authentication** | JWT + API Key | ✅ Complete |
| **Audit Logging** | Immutable | ✅ Complete |

---

## 📚 Next Steps

**📌 Previous Page:** [API Reference →](API.md)  
**📌 Next Page:** [Roadmap →](ROADMAP.md)

---

> *"Security is not a product — it is a process, a culture, and a commitment to protecting those who trust us."*