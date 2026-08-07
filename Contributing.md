# 🤝 Building the Ideal City Together

> *"The ideal city is not built by one person — it is built by a community of passionate builders, each contributing their unique skills to create something greater than themselves."*

---

## 📋 Table of Contents
1. [Welcome](#-welcome)
2. [Contribution Strategy](#-contribution-strategy)
3. [Code of Conduct](#-code-of-conduct)
4. [Getting Started](#-getting-started)
5. [Development Workflow](#-development-workflow)
6. [Conventional Commits](#-conventional-commits)
7. [Code Style](#-code-style)
8. [Testing](#-testing)
9. [Pull Request Process](#-pull-request-process)
10. [Code Review Guidelines](#-code-review-guidelines)
11. [Becoming a Maintainer](#-becoming-a-maintainer)
12. [Community](#-community)

---

## 👋 Welcome

Welcome to the Kallipolis ZK community! We're building the **ideal city of zero-knowledge security** — a foundation that will protect billions of dollars in assets across the Polygon AggLayer ecosystem. This is not just an open-source project; it's a movement to redefine how security works in Web3.

### Why Contribute?

| Reason | Description |
|--------|-------------|
| **🌍 Global Impact** | Your code will directly protect the AggLayer, securing billions in on-chain assets |
| **🧠 Cutting-Edge Technology** | Work at the intersection of ZK proofs, AI, and high-performance systems |
| **🏆 Industry Leadership** | Join a world-class team setting the standard for blockchain security |
| **🤝 Elite Community** | Connect with top engineers, cryptographers, and security researchers |
| **🚀 Career Acceleration** | Build skills that are in hyper-demand across Web3 and traditional finance |
| **💰 Recognition & Rewards** | Be acknowledged as a core contributor to a critical infrastructure project |

---

## 📊 Contribution Strategy

### The Strategic Vision

Kallipolis ZK is not just another open-source project — it is a **critical infrastructure layer** for the Polygon ecosystem. Our contribution strategy is designed to build a **self-sustaining, high-performance community** that can drive the project to global adoption.

```mermaid
graph TB
    Vision["Strategic Vision"] --> Security["Security First"]
    Vision --> Performance["Performance at Scale"]
    Vision --> Ecosystem["Ecosystem Growth"]
    Vision --> Community["Community Ownership"]

    Security --> ZK[ZK & Formal Verification]
    Security --> Audit[Continuous Auditing]
    Security --> BugBounty[Bug Bounty Program]

    Performance --> Speed[Sub-ms Latency]
    Performance --> Throughput[800+ tx/s]
    Performance --> Aggregation[Proof Aggregation]

    Ecosystem --> SDK[Developer SDKs]
    Ecosystem --> Plugins[Plugin Ecosystem]
    Ecosystem --> Docs[Comprehensive Docs]

    Community --> DAO[DAO Governance]
    Community --> Grants[Grants Program]
    Community --> Education[Education & Workshops]
```

### Strategic Contribution Areas

| Area | Strategic Importance | What You Can Contribute |
|------|----------------------|------------------------|
| **🔐 ZK Circuits** | Core security foundation | New circuits, optimization, formal verification |
| **⚡ Performance** | Competitive advantage | Algorithm optimization, benchmarking |
| **🧩 Developer Experience** | Ecosystem growth | SDKs, plugins, documentation |
| **🛡️ Security** | Trust & adoption | Security audits, vulnerability research |
| **📚 Education** | Community building | Tutorials, workshops, content |
| **🏛️ Governance** | Sustainability | DAO development, community leadership |

### Contribution Impact Levels

| Level | Impact | Example Contributions |
|-------|--------|----------------------|
| **🌍 Global** | Affects entire AggLayer ecosystem | ZK circuit fixes, core security enhancements |
| **🏢 Ecosystem** | Benefits all Polygon projects | SDK development, plugin ecosystem |
| **👥 Community** | Supports individual developers | Documentation, tutorials, examples |
| **🔧 Technical** | Improves project maintainability | Refactoring, test coverage, CI/CD |

### Current Focus Areas

Based on our [Roadmap](ROADMAP.md), we are actively seeking contributions in:

| Phase | Focus | Skills Needed |
|-------|-------|---------------|
| **Phase 1** | P2P Network, BFT Consensus | Rust, Go, Distributed Systems |
| **Phase 2** | Proof Aggregation, Recursive Proofs | Rust, ZK, Halo2 |
| **Phase 3** | Adaptive AI Firewall | ML, Python, TypeScript |
| **Phase 4** | Developer Ecosystem | TypeScript, Rust, Documentation |
| **Phase 5** | Post-Quantum Cryptography | Cryptography, C++, Rust |
| **Phase 6** | DAO Governance | Solidity, Smart Contracts |

---

## 📜 Code of Conduct

We are committed to providing a **welcoming, inclusive, and harassment-free** environment for everyone.

### Our Standards

| Standard | Description |
|----------|-------------|
| **Be Respectful** | Treat others with kindness and respect |
| **Be Inclusive** | Welcome people of all backgrounds and identities |
| **Be Constructive** | Give and receive feedback gracefully |
| **Be Open** | Embrace new ideas and perspectives |
| **Be Safe** | Report any violations to the Code of Conduct team |

### Reporting

If you experience or witness unacceptable behavior, please report it to:

- **Email**: `conduct@kallipolis-zk.ai`
- **Discord**: `#code-of-conduct` channel

All reports will be kept confidential and investigated promptly.

---

## 🚀 Getting Started

### Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| **Node.js** | v20+ | TypeScript orchestrator & frontend |
| **Rust** | 1.75+ | Core modules & ZK circuits |
| **Zig** | 0.11+ | Mempool parser |
| **Nim** | 2.0+ | RPC relay |
| **OCaml** | 5.0+ | Formal verifier |
| **Go** | 1.21+ | P2P node |
| **C++20** | — | EVM JIT |
| **Docker** | 24+ | Local cluster |

### One-Click Setup

```bash
# Clone the repository
git clone https://github.com/LogicGuard/kallipolis-zk.git
cd kallipolis-zk

# Install all dependencies
make setup

# Build everything
make build

# Run all tests
make test

# Start local cluster
make localnet-up
```

### Your First Contribution

1. **Find an issue**: Look for `good first issue` or `help wanted` labels
2. **Comment**: Let us know you're working on it
3. **Fork**: Create your own copy of the repository
4. **Branch**: Create a branch with a descriptive name
5. **Code**: Write your solution with tests
6. **Commit**: Follow Conventional Commits
7. **Push**: Push your branch to your fork
8. **PR**: Open a Pull Request

---

## 🔄 Development Workflow

### Branching Strategy

```mermaid
graph LR
    main["main (production)"] --> develop["develop (staging)"]
    develop --> feature1["feature/xxx"]
    develop --> feature2["feature/yyy"]
    develop --> fix1["fix/zzz"]
    main --> hotfix["hotfix/aaa"]
```

| Branch | Purpose | Rules |
|--------|---------|-------|
| **main** | Production-ready code | Protected, no direct commits |
| **develop** | Integration branch | Protected, no direct commits |
| **feature/\*** | New features | Branch from develop, merge to develop |
| **fix/\*** | Bug fixes | Branch from develop, merge to develop |
| **hotfix/\*** | Critical fixes | Branch from main, merge to main & develop |

### Feature Development Flow

```mermaid
graph TB
    A[Pick an Issue] --> B[Fork & Branch]
    B --> C[Write Code]
    C --> D[Write Tests]
    D --> E[Run Tests Locally]
    E --> F{All Pass?}
    F -->|No| C
    F -->|Yes| G[Commit with Conventional Message]
    G --> H[Push to Fork]
    H --> I[Open Pull Request]
    I --> J[Address Review Feedback]
    J --> K[Merge to Develop]
```

---

## 📝 Conventional Commits

We follow **Conventional Commits v1.0.0** for all commit messages.

### Commit Message Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

| Type | Description | Example |
|------|-------------|---------|
| **feat** | New feature | `feat(firewall): add trie pattern matching` |
| **fix** | Bug fix | `fix(gateway): resolve rate limiting issue` |
| **perf** | Performance improvement | `perf(zk): optimize proof generation` |
| **docs** | Documentation | `docs(api): update swagger endpoints` |
| **test** | Tests | `test(consensus): add 3-model voting tests` |
| **ci** | CI/CD | `ci: add codecov integration` |
| **refactor** | Code refactoring | `refactor(actor): simplify supervisor logic` |
| **chore** | Maintenance | `chore: update dependencies` |

### Examples

```bash
# ✅ Good
git commit -m "feat(firewall): implement trie-based pattern matching"

# ✅ Good with scope
git commit -m "fix(gateway): resolve JWT authentication bug #123"

# ✅ Good with body
git commit -m "perf(zk): optimize proof generation with batch processing

- Batch size increased to 100
- Parallel processing with rayon
- 40% reduction in proving time"

# ❌ Bad
git commit -m "fixed stuff"
git commit -m "update"
```

### Breaking Changes

Use the `BREAKING CHANGE` footer for breaking changes:

```bash
git commit -m "feat(api): redesign audit endpoint

BREAKING CHANGE: The audit endpoint now requires source_code instead of contract_address.
```

---

## 📏 Code Style

### TypeScript/JavaScript

```typescript
// ✅ Good
import { Router } from 'express';
import { authenticate } from './middleware/auth';

export const auditRouter = Router();

auditRouter.post(
  '/analyze',
  authenticate,
  async (req: Request, res: Response) => {
    try {
      const { source_code } = req.body;
      const result = await analyzeContract(source_code);
      res.json(result);
    } catch (error) {
      res.status(500).json({ error: error.message });
    }
  }
);

// ❌ Bad
const router = require('express').Router();
const auth = require('./middleware/auth');
router.post('/analyze', auth, (req, res) => {
  // ... messy code
});
```

### Rust

```rust
// ✅ Good
use std::collections::HashMap;
use serde::{Deserialize, Serialize};

#[derive(Clone, Debug, Deserialize, Serialize)]
pub struct Transaction {
    pub hash: String,
    pub from: String,
    pub to: String,
}

impl Transaction {
    pub fn new(hash: String, from: String, to: String) -> Self {
        Self { hash, from, to }
    }
}

// ❌ Bad
use serde_json;
pub struct Transaction {
    hash: String,
    from: String,
    to: String,
}
```

### Style Guide Summary

| Language | Style Guide | Tool |
|----------|-------------|------|
| **TypeScript** | Google TypeScript Guide | ESLint + Prettier |
| **Rust** | Rust Style Guide | rustfmt + clippy |
| **Zig** | Zig Style Guide | zig fmt |
| **Go** | Go Style Guide | gofmt |
| **Solidity** | Solidity Style Guide | prettier-solidity |

---

## 🧪 Testing

### Test Requirements

| Requirement | Standard |
|-------------|----------|
| **Code Coverage** | >85% |
| **Test Files** | `*.test.ts`, `*.test.tsx`, `*.test.rs` |
| **Test Location** | `__tests__/` or alongside source code |
| **Test Framework** | Vitest (TS), Cargo test (Rust) |

### Running Tests

```bash
# Run all tests
make test

# Run TypeScript tests
npm test

# Run Rust tests
cargo test

# Run specific test file
npm test -- firewall.service.test.ts

# Run with coverage
npm run test:coverage
```

### Writing Tests

```typescript
// ✅ Good: Comprehensive test with setup and assertions
import { describe, it, expect, beforeEach } from 'vitest';
import { Firewall } from '../services/firewall.optimized';

describe('Firewall', () => {
  let firewall: Firewall;

  beforeEach(() => {
    firewall = new Firewall();
  });

  it('should block malicious transactions', async () => {
    const tx = createMaliciousTransaction();
    const result = await firewall.inspect(tx);
    expect(result.blocked).toBe(true);
    expect(result.reasons).toContain('MEV pattern detected');
  });

  it('should allow legitimate transactions', async () => {
    const tx = createLegitimateTransaction();
    const result = await firewall.inspect(tx);
    expect(result.blocked).toBe(false);
  });

  it('should handle edge cases gracefully', async () => {
    const tx = createEdgeCaseTransaction();
    await expect(firewall.inspect(tx)).resolves.toBeDefined();
  });
});

// ❌ Bad: No setup, no edge cases
it('should work', () => {
  const f = new Firewall();
  expect(f.inspect({})).toBeDefined();
});
```

---

## 📥 Pull Request Process

### PR Checklist

- [ ] **Issue linked**: Reference the issue (#123)
- [ ] **Type specified**: `feat`, `fix`, `perf`, `docs`, etc.
- [ ] **Tests written**: All new code is tested
- [ ] **Tests pass**: `make test` passes locally
- [ ] **Lint passes**: `make lint` passes locally
- [ ] **Build passes**: `make build` passes locally
- [ ] **Documentation updated**: README or docs updated if needed
- [ ] **No breaking changes**: Unless clearly communicated

### PR Template

```markdown
## Description
<!-- Describe what this PR does -->

## Type of Change
- [ ] 🚀 New feature
- [ ] 🐛 Bug fix
- [ ] ⚡ Performance improvement
- [ ] 📝 Documentation update
- [ ] 🧹 Code refactoring
- [ ] 🔧 CI/CD

## Testing
<!-- Describe how you tested this change -->
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing performed

## Checklist
- [ ] All tests pass locally (`make test`)
- [ ] Lint passes (`make lint`)
- [ ] Build passes (`make build`)
- [ ] Code follows style guidelines
- [ ] Documentation updated

## Related Issues
Closes #123
```

---

## 👀 Code Review Guidelines

### For Reviewers

| Principle | Description |
|-----------|-------------|
| **Be Kind** | Provide constructive feedback, not criticism |
| **Be Specific** | Point to specific lines and suggest improvements |
| **Be Timely** | Review within 48 hours |
| **Be Thorough** | Check for edge cases, performance, and security |
| **Be Collaborative** | Work with the author to find the best solution |

### Review Checklist

- [ ] **Functionality**: Does it work as expected?
- [ ] **Security**: Any vulnerabilities?
- [ ] **Performance**: Any bottlenecks?
- [ ] **Tests**: Are they comprehensive?
- [ ] **Documentation**: Is it clear?
- [ ] **Style**: Does it follow guidelines?
- [ ] **Edge Cases**: Have they been considered?

### Review Comments

```markdown
# ✅ Good review comment
This is a great implementation! One suggestion: consider using a Trie here instead of a Map for better performance. Nice work!

# ❌ Bad review comment
This is wrong. Fix it.
```

---

## 🏆 Becoming a Maintainer

### Path to Maintainer

```mermaid
graph LR
    A[Contributor] --> B[Active Contributor]
    B --> C[Trusted Contributor]
    C --> D[Reviewer]
    D --> E[Maintainer]
```

### Criteria for Maintainer

| Criteria | Description |
|----------|-------------|
| **Experience** | 6+ months of active contribution |
| **Quality** | High-quality code and reviews |
| **Trust** | Demonstrated trust and reliability |
| **Leadership** | Helping other contributors |
| **Vision** | Understanding of the project vision |

### Responsibilities

- Review and approve PRs
- Guide new contributors
- Set technical direction
- Maintain quality standards
- Represent the project in the community

---

## 🌐 Community

### Communication Channels

| Channel | Purpose | Link |
|---------|---------|------|
| **Discord** | Real-time discussion | [discord.gg/kallipolis-zk](https://discord.gg/kallipolis-zk) |
| **GitHub** | Code, issues, PRs | [github.com/LogicGuard/kallipolis-zk](https://github.com/LogicGuard/kallipolis-zk) |
| **Twitter** | Announcements | [@kallipolis_zk](https://twitter.com/kallipolis_zk) |
| **Discourse** | Long-form discussions | [forum.kallipolis-zk.ai](https://forum.kallipolis-zk.ai) |

### Community Guidelines

| Guideline | Description |
|-----------|-------------|
| **Be Helpful** | Answer questions when you can |
| **Be Humble** | Everyone is learning |
| **Be Respectful** | Disagree without being disagreeable |
| **Be Active** | Participate in discussions |
| **Be Safe** | Follow the Code of Conduct |

---

## 🏅 Recognition

### Contributor Tiers

| Tier | Criteria | Benefits |
|------|----------|----------|
| **💎 Core Team** | Founding members | All benefits, leadership role |
| **⭐ Maintainer** | 6+ months, consistent quality | Write access, review permissions |
| **👑 VIP Contributor** | 3+ months, significant contributions | Priority reviews, community recognition |
| **🏆 Active Contributor** | 1+ month, regular contributions | Contributor badge, early access |
| **🌟 New Contributor** | First contribution | Welcome gift, contributor role |

### Thank You

Every contribution, no matter how small, makes Kallipolis ZK better. Thank you for being part of this journey!

> *"In the ideal city, every citizen contributes to the common good. Your contribution, whether code, documentation, or community building, is valued and appreciated."*

---

## 📚 Next Steps

**📌 Previous Page:** [Roadmap →](ROADMAP.md)  
**📌 Next Page:** [FAQ →](FAQ.md)

---

**Built with ❤️ by the Kallipolis ZK Core Team**