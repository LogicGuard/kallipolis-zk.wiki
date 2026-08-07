# 🚀 Running the Ideal City

> *"In the ideal city, infrastructure is invisible — it just works. This guide ensures your deployment of Kallipolis ZK is robust, scalable, and secure."*

---

## 📋 Table of Contents
1. [Deployment Overview](#-deployment-overview)
2. [Local Development](#-local-development)
3. [Production Deployment](#-production-deployment)
4. [Kubernetes Deployment](#-kubernetes-deployment)
5. [Environment Variables](#-environment-variables)
6. [Monitoring & Alerting](#-monitoring--alerting)
7. [Scaling & Performance](#-scaling--performance)
8. [Troubleshooting](#-troubleshooting)
9. [Disaster Recovery](#-disaster-recovery)
10. [Security Hardening](#-security-hardening)

---

## 🎯 Deployment Overview

Kallipolis ZK supports multiple deployment targets, from local development to enterprise-grade production clusters.

### Deployment Targets

| Target | Use Case | Complexity | Recommended For |
|--------|----------|------------|-----------------|
| **Local (Docker Compose)** | Development, testing | Low | Developers, testers |
| **Single Server (Bare Metal)** | Small-scale production | Medium | Private deployments |
| **Kubernetes (Production)** | Enterprise-scale | High | Production, high-availability |
| **Cloud Managed (GCP/AWS/Azure)** | Managed production | Medium | Organizations with cloud infrastructure |

### Architecture for Production

```mermaid
graph TB
    subgraph Internet["Internet"]
        Users[Users / dApps]
    end

    subgraph Cloud["Cloud / On-Prem"]
        LB[Load Balancer]
        subgraph Gateway[Gateway Cluster]
            G1[Gateway Node 1]
            G2[Gateway Node 2]
            G3[Gateway Node 3]
        end
        subgraph Core[Core Services]
            Actor[Actor System]
            Consensus[Consensus Engine]
            ZK[ZK Prover]
        end
        subgraph Data[Data Layer]
            Redis[Redis Cluster]
            FDB[FoundationDB Cluster]
            Cache[Cache Cluster]
        end
        subgraph AI[AI Services]
            Gemini[Gemini API]
            OpenAI[OpenAI API]
            Ollama[Ollama Cluster]
        end
        subgraph Monitoring[Monitoring]
            Prometheus[Prometheus]
            Grafana[Grafana]
            AlertManager[AlertManager]
        end
    end

    Users --> LB
    LB --> G1 & G2 & G3
    G1 & G2 & G3 --> Actor & Consensus & ZK
    Actor & Consensus & ZK --> Redis & FDB & Cache
    Actor & Consensus & ZK --> Gemini & OpenAI & Ollama
    Prometheus --> G1 & G2 & G3 & Actor & Consensus & ZK & Redis & FDB
    Grafana --> Prometheus
    AlertManager --> Prometheus
```

---

## 💻 Local Development

### Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| **Node.js** | v20+ | TypeScript & frontend |
| **Rust** | 1.75+ | Core modules |
| **Zig** | 0.11+ | Mempool parser |
| **Nim** | 2.0+ | RPC relay |
| **OCaml** | 5.0+ | Formal verifier |
| **Go** | 1.21+ | P2P node |
| **Docker** | 24+ | Containerized services |
| **Docker Compose** | 2.0+ | Multi-container orchestration |

### One‑Command Setup

```bash
# Clone and enter repository
git clone https://github.com/LogicGuard/kallipolis-zk.git
cd kallipolis-zk

# Set up everything
make setup         # Installs dependencies, creates .env
make build         # Compiles TypeScript, Rust, Zig, etc.
make test          # Runs all 37 tests
make localnet-up   # Starts Docker Compose cluster
```

After `make localnet-up`, the following services are available:

| Service | Port | Description |
|---------|------|-------------|
| **API Gateway** | `3000` | REST API + WebSocket |
| **Redis** | `6379` | Cache & event streams |
| **FoundationDB** | `4500` | Persistent event store |
| **Ollama** | `11434` | Local AI models |
| **Prometheus** | `9090` | Metrics collection |
| **Grafana** | `3001` | Dashboards |

Open `http://localhost:3000` to access the web dashboard.

---

## 🏭 Production Deployment

### System Requirements

| Resource | Minimum | Recommended |
|----------|---------|-------------|
| **CPU** | 4 cores | 8+ cores |
| **Memory** | 8 GB | 16+ GB |
| **Storage** | 50 GB SSD | 100+ GB SSD |
| **Network** | 100 Mbps | 1 Gbps |
| **OS** | Ubuntu 22.04 LTS | Ubuntu 24.04 LTS / RHEL |

### Production Setup (Single Server)

1. **Install dependencies** (Node.js, Rust, Zig, Nim, OCaml, Go, Docker)
2. **Clone repository**
3. **Configure environment** (see Environment Variables below)
4. **Build and deploy** using systemd or Docker

```bash
# Clone and build
git clone https://github.com/LogicGuard/kallipolis-zk.git
cd kallipolis-zk
make setup
make build

# Run as a service (using PM2 for Node, systemd for Rust, etc.)
pm2 start dist/server.js --name kallipolis-zk
```

### Docker Production

```bash
# Build production Docker image
docker build -t kallipolis-zk:latest -f Dockerfile.prod .

# Run container
docker run -d \
  --name kallipolis-zk \
  -p 3000:3000 \
  -e GEMINI_API_KEY=... \
  -e JWT_SECRET=... \
  -v /path/to/.env:/app/.env \
  kallipolis-zk:latest
```

---

## ☸️ Kubernetes Deployment

### Prerequisites

- Kubernetes cluster (v1.24+)
- kubectl configured
- Helm (optional)

### Manifests

All manifests are in the `k8s/` directory:

| File | Purpose |
|------|---------|
| `namespace.yaml` | Create `kallipolis-zk` namespace |
| `configmap.yaml` | Non-sensitive configuration |
| `secrets.yaml` | Secrets (encrypted with SealedSecrets) |
| `deployment.yaml` | Main deployment |
| `service.yaml` | Service for load balancing |
| `hpa.yaml` | Horizontal Pod Autoscaler |
| `ingress.yaml` | Ingress for external access |
| `pvc.yaml` | Persistent volume claims |

### Quick Deploy

```bash
# Apply all manifests
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secrets.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/hpa.yaml
kubectl apply -f k8s/ingress.yaml

# Check status
kubectl get pods -n kallipolis-zk
kubectl logs -f deployment/gateway -n kallipolis-zk
```

### Horizontal Pod Autoscaling

The HPA scales the Gateway deployment based on CPU and memory:

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: gateway-hpa
  namespace: kallipolis-zk
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: gateway
  minReplicas: 2
  maxReplicas: 10
  metrics:
  - type: Resource
    resource:
      name: cpu
      target:
        type: Utilization
        averageUtilization: 70
  - type: Resource
    resource:
      name: memory
      target:
        type: Utilization
        averageUtilization: 80
```

### Helm Chart

We maintain a Helm chart for advanced configuration:

```bash
helm repo add kallipolis-zk https://charts.kallipolis-zk.ai
helm install kallipolis-zk kallipolis-zk/kallipolis-zk \
  --set gateway.replicas=3 \
  --set redis.sentinel.enabled=true
```

---

## 🔧 Environment Variables

All environment variables are documented in `.env.example`. Critical variables:

| Variable | Required | Description | Default |
|----------|----------|-------------|---------|
| `JWT_SECRET` | ✅ Yes | Secret for JWT signing | - |
| `GEMINI_API_KEY` | ✅ Yes | Google Gemini API key | - |
| `OPENAI_API_KEY` | ❌ No | OpenAI API key (optional) | - |
| `ANTHROPIC_API_KEY` | ❌ No | Anthropic API key (optional) | - |
| `REDIS_URL` | ✅ Yes | Redis connection string | `redis://localhost:6379` |
| `FOUNDATIONDB_CLUSTER_FILE` | ✅ Yes | Path to FDB cluster file | `/etc/foundationdb/fdb.cluster` |
| `OLLAMA_HOST` | ❌ No | Ollama server URL | `http://localhost:11434` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | ❌ No | OpenTelemetry endpoint | - |
| `PROMETHEUS_PORT` | ❌ No | Prometheus metrics port | `9090` |
| `RATE_LIMIT_WINDOW_MS` | ❌ No | Rate limit window | `60000` |
| `RATE_LIMIT_MAX_REQUESTS` | ❌ No | Max requests per window | `100` |
| `CONSENSUS_TIMEOUT_MS` | ❌ No | Consensus timeout | `200` |

### Security Best Practices

- **Never commit** `.env` files to version control
- Use **Secrets Manager** for production (GCP Secret Manager, AWS Secrets Manager, etc.)
- Rotate secrets regularly
- Use strong random values for `JWT_SECRET` (min 32 bytes)

---

## 📊 Monitoring & Alerting

### Prometheus Metrics

Kallipolis ZK exposes metrics at `/api/v1/metrics`. Key metrics:

| Metric | Type | Description |
|--------|------|-------------|
| `kallipolis_requests_total` | Counter | Total requests by endpoint, method, status |
| `kallipolis_firewall_latency_p99` | Gauge | Firewall P99 latency in ms |
| `kallipolis_mev_throughput` | Gauge | MEV detection throughput (tx/s) |
| `kallipolis_consensus_accuracy` | Gauge | Consensus engine accuracy |
| `kallipolis_zk_proof_time_ms` | Histogram | ZK proof generation time |
| `kallipolis_error_rate` | Gauge | Error rate per endpoint |

### Grafana Dashboard

We provide a pre-configured Grafana dashboard (`grafana/dashboard.json`) with:

- **Request volume** and error rates
- **Latency heatmaps** (P50, P90, P99)
- **MEV detection throughput** and latency
- **ZK proof generation** performance
- **System resource usage** (CPU, memory)
- **Rate limiting** counters

### Alerting Rules

Pre-configured alerts (`alerts.yml`):

| Alert | Condition | Severity |
|-------|-----------|----------|
| **High Latency** | `firewall_latency_p99 > 15ms` | Warning |
| **High Error Rate** | `error_rate > 5%` | Critical |
| **Low Throughput** | `mev_throughput < 500 tx/s` | Warning |
| **Consensus Accuracy Drop** | `consensus_accuracy < 0.90` | Critical |
| **ZK Proof Timeout** | `zk_proof_time > 100ms` | Warning |
| **Pod Crash Loop** | `pod_restarts > 5` | Critical |

---

## 📈 Scaling & Performance

### Horizontal Scaling

| Component | Scaling Strategy | HPA Enabled |
|-----------|------------------|-------------|
| **Gateway** | CPU / Memory | ✅ Yes (2-10 replicas) |
| **Actor System** | CPU / Queue Length | ✅ Yes (2-5 replicas) |
| **Event Bus** | Memory / Throughput | ❌ No (StatefulSet) |
| **Redis** | Memory / Connections | ❌ No (StatefulSet) |
| **FoundationDB** | Storage / IOPS | ❌ No (StatefulSet) |

### Vertical Scaling Recommendations

| Component | CPU Request | CPU Limit | Memory Request | Memory Limit |
|-----------|-------------|-----------|----------------|--------------|
| **Gateway** | 500m | 2000m | 512Mi | 2Gi |
| **Actor System** | 1000m | 4000m | 1Gi | 4Gi |
| **Event Bus** | 500m | 2000m | 1Gi | 4Gi |
| **Redis** | 500m | 1000m | 1Gi | 4Gi |
| **FoundationDB** | 1000m | 2000m | 2Gi | 8Gi |

### Performance Tuning

| Parameter | Description | Recommended Value |
|-----------|-------------|-------------------|
| `NODE_OPTIONS` | Node.js memory limit | `--max-old-space-size=2048` |
| `RUST_LOG` | Log level in production | `info` or `warn` |
| `RATE_LIMIT_MAX_REQUESTS` | Max requests per IP per window | `300` (global) / `100` (strict) |
| `CONSENSUS_TIMEOUT_MS` | Timeout for consensus voting | `200` |
| `ZK_CIRCUIT_K` | Circuit degree for Halo2 | `10` (default) |

---

## 🧪 Troubleshooting

### Common Issues

#### 1. `Cannot connect to Redis`

**Symptoms:** `ECONNREFUSED` or `Error: Redis connection failed`

**Solutions:**
- Verify Redis is running: `docker ps | grep redis`
- Check `REDIS_URL` environment variable
- Ensure Redis listens on `0.0.0.0` (not just localhost)

#### 2. `JWT_SECRET missing`

**Symptoms:** `Error: Missing required environment variable: JWT_SECRET`

**Solution:** Set `JWT_SECRET` in `.env` with a strong random value

#### 3. `FoundationDB connection failed`

**Symptoms:** `Error: Unable to connect to FoundationDB`

**Solutions:**
- Verify `FOUNDATIONDB_CLUSTER_FILE` path exists
- Check FoundationDB service is running
- Ensure file permissions allow read access

#### 4. `Gemini API quota exceeded`

**Symptoms:** `429 Too Many Requests` from Gemini

**Solutions:**
- Increase rate limit or reduce request frequency
- Configure fallback to local models (Phi-3)
- Implement request batching

### Logs

Logs are captured through `tracing` and structured as JSON. To view logs:

```bash
# Local
docker logs polyguard-gateway -f

# Kubernetes
kubectl logs -f deployment/gateway -n kallipolis-zk

# With grep
kubectl logs -f deployment/gateway -n kallipolis-zk | grep ERROR
```

---

## 💾 Disaster Recovery

### Backup Strategy

| Data | Backup Method | Frequency | Retention |
|------|---------------|-----------|-----------|
| **FoundationDB** | Snapshots + Incremental | Daily | 30 days |
| **Redis** | RDB persistence | Hourly | 7 days |
| **Env Config** | Git versioned | On change | Indefinite |
| **Audit Logs** | FoundationDB | Continuous | Forever |

### Recovery Steps

```bash
# 1. Restore FoundationDB
fdbcli --exec "restore start ${BACKUP_PATH}"

# 2. Restore Redis from snapshot
redis-cli --rdb dump.rdb

# 3. Restart services
kubectl rollout restart deployment -n kallipolis-zk

# 4. Verify health
curl http://localhost:3000/api/v1/health
```

---

## 🛡️ Security Hardening

### Production Security Checklist

- [ ] **TLS 1.3** enabled (HTTPS)
- [ ] **mTLS** between internal services
- [ ] **JWT** authentication enabled
- [ ] **Rate limiting** configured (3 layers)
- [ ] **Security headers** set (HSTS, CSP, etc.)
- [ ] **Secrets** stored in Secrets Manager
- [ ] **Network policies** restrict access
- [ ] **Audit logging** enabled (Event Sourcing)
- [ ] **Dependency scanning** in CI/CD
- [ ] **Regular security audits** (quarterly)

### Network Security

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: gateway-network-policy
  namespace: kallipolis-zk
spec:
  podSelector:
    matchLabels:
      app: gateway
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: actor-system
    ports:
    - port: 3000
  - from:
    - ipBlock:
        cidr: 10.0.0.0/8
    ports:
    - port: 3000
```

---

## 📚 Next Steps

**📌 Previous Page:** [FAQ →](FAQ.md)

---

> *"In the ideal city, deployment is not the end — it is the beginning of continuous improvement, monitoring, and resilience."*

---

**Built with ❤️ by the Kallipolis ZK Core Team**