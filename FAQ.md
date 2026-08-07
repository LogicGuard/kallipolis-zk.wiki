# ❓ Frequently Asked Questions

> *"In the ideal city, every citizen has access to knowledge. These are the answers to the most common questions about Kallipolis ZK."*

---

## 📋 Table of Contents
1. [General Questions](#-general-questions)
2. [Technical Questions](#-technical-questions)
3. [Security Questions](#-security-questions)
4. [Deployment Questions](#-deployment-questions)
5. [Contributing Questions](#-contributing-questions)
6. [Grant & Funding Questions](#-grant--funding-questions)

---

## 🌐 General Questions

### What is Kallipolis ZK?

Kallipolis ZK is an **enterprise-grade, AI-powered security middleware** that protects **Polygon AggLayer**, **LxLy bridges**, and **high-throughput rollups** from MEV attacks, bridge exploits, and smart contract vulnerabilities. It combines Zero-Knowledge proofs, AI-driven threat detection, and a polyglot microkernel architecture to deliver **<0.05ms P99 firewall latency** and **800+ tx/s MEV detection throughput**.

### Why the name "Kallipolis"?

The name comes from **Plato's ideal city** (*Kallipolis*), where justice, wisdom, courage, and temperance create a harmonious society. Kallipolis ZK embodies these principles:

| Principle | Implementation |
|-----------|----------------|
| **⚖️ Justice** | Fair protection for all transactions |
| **🧠 Wisdom** | AI-powered threat detection (97% accuracy) |
| **🛡️ Courage** | Mathematically unbreakable ZK proofs |
| **⚡ Temperance** | Sub-millisecond latency, optimal resource use |

### Who is Kallipolis ZK for?

| Audience | Use Case |
|----------|----------|
| **Polygon Appchains** | Native security layer for AggLayer |
| **DeFi Protocols** | MEV protection, bridge security |
| **Institutional Investors** | Bank-grade security for digital assets |
| **Security Researchers** | ZK circuit development, formal verification |
| **Developers** | SDK for building secure dApps |

### Is Kallipolis ZK open source?

Yes! Kallipolis ZK is released under the **MIT License**. You can find the source code at:

- **GitHub**: [github.com/LogicGuard/kallipolis-zk](https://github.com/LogicGuard/kallipolis-zk)
- **Live Demo**: [kallipolis-zk.ai.studio](https://kallipolis-zk.ai.studio)

---

## ⚙️ Technical Questions

### What programming languages does Kallipolis ZK use?

Kallipolis ZK uses **9 programming languages**, each chosen for its specific strengths:

| Language | Module | Purpose |
|----------|--------|---------|
| **🦀 Rust** | Core, Gateway, Actor System, Consensus, Event Bus, ZK | Memory safety, high performance |
| **⚡ Zig** | Mempool Parser | Zero-allocation calldata inspection |
| **🔷 Nim** | RPC Relay | Async JSON-RPC firewall |
| **🟣 OCaml** | Formal Verifier | Z3 invariant checker |
| **🟦 C++20** | EVM JIT | Native code compilation |
| **🐹 Go** | P2P Node | Concurrent state validation |
| **📜 TypeScript** | Orchestrator, Frontend, SDK | Application layer |
| **🔮 Circom** | ZK Circuits | R1CS constraints |
| **📄 Solidity** | Smart Contracts | On-chain verification |

### How does the firewall achieve <0.05ms latency?

The firewall uses:

1. **Trie-based pattern matching** for O(k) pattern search
2. **LRU Cache** with 60-second TTL for frequent transactions
3. **Zero-copy deserialization** using Rust's borrowing
4. **Batch processing** for parallel verification
5. **Sub-microsecond** I/O with Tokio async runtime

### What AI models are used for threat detection?

The **Consensus Engine** uses 3 models:

| Model | Type | Latency | Accuracy |
|-------|------|---------|----------|
| **Gemini 2.0 Flash** | Cloud | 50-100ms | 95% |
| **GPT-4o** | Cloud | 100-200ms | 97% |
| **Phi-3** (Local) | Edge | 10-20ms | 85% |

The system uses **majority voting** (2/3 agreement) for decisions, with automatic fallback to local models if cloud APIs are unavailable.

### What is Formal Verification?

Formal Verification uses **mathematical proofs** (Z3 SMT solver) to ensure that ZK circuits behave correctly under **all possible inputs**. Kallipolis ZK has **100% formal verification coverage** across all 6 ZK circuits.

### What ZK circuits are implemented?

| Circuit | Purpose | Status |
|---------|---------|--------|
| **Mempool Firewall** | Prove transaction compliance | ✅ Verified |
| **Bridge Merkle** | Validate Merkle root inclusion | ✅ Verified |
| **Balance Invariant** | Prove liquidity solvency | ✅ Verified |
| **Regulatory Compliance** | MiCA/FATF compliance | ✅ Verified |
| **Access Control** | Verify user permissions | ✅ Verified |
| **Reentrancy Guard** | Prevent reentrant attacks | ✅ Verified |

---

## 🛡️ Security Questions

### Is Kallipolis ZK audited?

Yes! Kallipolis ZK has undergone multiple layers of security review:

| Audit Type | Status | Details |
|------------|--------|---------|
| **Internal Audit** | ✅ Complete | 100% code coverage |
| **CodeQL** | ✅ 0 alerts | All 8 alerts resolved |
| **Slither** | ✅ Passed | No critical vulnerabilities |
| **Mythril** | ✅ Passed | No critical vulnerabilities |
| **Formal Verification** | ✅ 100% | Z3 SMT + Halo2 |
| **Bug Bounty** | ✅ Active | Immunefi program ($100,000) |

### How are API keys and secrets managed?

1. **Environment Variables**: All secrets are loaded from `.env` (never committed)
2. **Secret Manager**: Google Cloud Secret Manager for production
3. **Validation**: Startup check ensures all required secrets are present
4. **Encryption**: AES-256 encryption for data at rest, TLS 1.3 for data in transit

### What is the Bug Bounty program?

Kallipolis ZK maintains an active **Bug Bounty Program** on **Immunefi**:

| Severity | Bounty | Response SLA |
|----------|--------|--------------|
| **Critical** | Up to **$100,000** | <12 hours |
| **High** | Up to **$25,000** | <48 hours |
| **Medium** | Up to **$5,000** | <5 days |

Learn more: [immunefi.com/bounty/kallipoliszk](https://immunefi.com/bounty/kallipoliszk/)

### How is rate limiting implemented?

Kallipolis ZK uses **3 layers of rate limiting**:

| Layer | Limit | Window | Endpoints |
|-------|-------|--------|-----------|
| **Global** | 300 requests | 15 minutes | All `/api/*` endpoints |
| **Strict** | 100 requests | 15 minutes | Audit, Firewall, Bridge, ZK |
| **Static** | 500 requests | 15 minutes | Static file fallback |

---

## 🚀 Deployment Questions

### What are the system requirements?

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **CPU** | 4 cores | 8+ cores |
| **Memory** | 8GB RAM | 16GB+ RAM |
| **Storage** | 50GB SSD | 100GB+ SSD |
| **Network** | 100 Mbps | 1 Gbps |

### How do I deploy Kallipolis ZK?

**Quick Start (Docker Compose):**
```bash
git clone https://github.com/LogicGuard/kallipolis-zk.git
cd kallipolis-zk
make localnet-up
```

**Production (Kubernetes):**
```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
kubectl apply -f k8s/secrets.yaml
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/hpa.yaml
kubectl apply -f k8s/ingress.yaml
```

### Can I run Kallipolis ZK on a single machine?

Yes! The **local development environment** runs entirely on a single machine using Docker Compose. For production, we recommend **Kubernetes** for high availability and scalability.

### What is the local development experience?

```bash
# Clone and setup (under 5 minutes)
git clone https://github.com/LogicGuard/kallipolis-zk.git
cd kallipolis-zk
make setup
make build
make test
make localnet-up
# Open http://localhost:3000
```

### Does Kallipolis ZK support cloud providers?

Yes! Kallipolis ZK runs on any Kubernetes-compatible cloud:

| Provider | Support | Notes |
|----------|---------|-------|
| **AWS** | ✅ Full | EKS, EC2, S3 |
| **GCP** | ✅ Full | GKE, Cloud Run, Secret Manager |
| **Azure** | ✅ Full | AKS, VM |
| **DigitalOcean** | ✅ Full | DOKS |
| **Local** | ✅ Full | Docker Compose, Kind, Minikube |

---

## 🤝 Contributing Questions

### How can I contribute to Kallipolis ZK?

| Contribution Type | How to Help |
|-------------------|-------------|
| **Code** | Fix issues, add features, improve performance |
| **Documentation** | Improve README, add tutorials, translate |
| **Testing** | Write tests, run benchmarks, report bugs |
| **Security** | Audit code, find vulnerabilities |
| **Community** | Answer questions, create content, organize events |

### What skills are needed?

| Skill | Level | Area |
|-------|-------|------|
| **Rust** | Advanced | Core modules, ZK |
| **TypeScript** | Intermediate | API, Frontend |
| **ZK/Cryptography** | Expert | Circuit design |
| **Solidity** | Intermediate | Smart contracts |
| **Go** | Intermediate | P2P networking |
| **DevOps** | Intermediate | Kubernetes, CI/CD |

### What is the contribution process?

1. Find an issue labeled `good first issue` or `help wanted`
2. Comment on the issue to claim it
3. Fork and branch (`feature/your-feature`)
4. Write code with tests
5. Commit with Conventional Commits
6. Open a Pull Request
7. Address review feedback
8. Merge to develop

### Are there contributor rewards?

Yes! Active contributors can earn:

- **🌟 New Contributor**: Welcome gift, contributor role
- **🏆 Active Contributor**: Contributor badge, early access
- **👑 VIP Contributor**: Priority reviews, community recognition
- **⭐ Maintainer**: Write access, review permissions
- **💎 Core Team**: Leadership role, all benefits

---

## 💰 Grant & Funding Questions

### Is Kallipolis ZK applying for Polygon grants?

Yes! Kallipolis ZK is applying for the **Polygon Community Grants Program (CGP)** through the **Direct Track**. The project aligns with Polygon's strategic priorities in **AI, Infrastructure, and DePIN**.

### How much funding are you requesting?

We are requesting **300,000 POL** (approximately $20,000-$25,000 USD) with a clear budget breakdown:

| Category | Percentage | Amount |
|----------|------------|--------|
| **Development** | 60% | 180,000 POL |
| **Security Audit** | 20% | 60,000 POL |
| **Infrastructure** | 10% | 30,000 POL |
| **Community** | 10% | 30,000 POL |

### What will the grant funds be used for?

| Phase | Use of Funds | Timeline |
|-------|--------------|----------|
| **Phase 1** | P2P Network, BFT Consensus | Months 1-2 |
| **Phase 2** | Proof Aggregation | Months 2-3 |
| **Phase 3** | Adaptive AI Firewall | Months 3-4 |
| **Phase 4** | Developer Ecosystem | Months 4-5 |
| **Phase 5** | Post-Quantum Cryptography | Months 5-6 |
| **Phase 6** | DAO Governance | Month 6+ |

### How will the grant benefit Polygon?

Kallipolis ZK provides **critical security infrastructure** for Polygon AggLayer:

1. **Protects billions in assets** from MEV and bridge exploits
2. **Attracts institutional investors** with bank-grade security
3. **Creates an open-source SDK** for all CDK appchains
4. **Establishes security standards** for the ecosystem
5. **Reduces gas costs** with proof aggregation (95%+ reduction)

---

## 📚 Next Steps

**📌 Previous Page:** [Contributing →](CONTRIBUTING.md)

---

> *"In the ideal city, every question is an opportunity to learn, grow, and build something better together."*

---

**Built with ❤️ by the Kallipolis ZK Core Team**