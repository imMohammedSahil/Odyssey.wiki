# Security & Governance Specification

Odyssey follows strict enterprise security standards matching **Brainiac** and **Martian**.

---

## 1. Security Scorecard

| Check | Status | Verification Engine |
| :--- | :--- | :--- |
| **npm Audit Vulnerabilities** | **0 Vulnerabilities** | npm audit (frontend & backend) |
| **CodeQL AST Static Analysis** | **0 Alerts (Passing)** | GitHub CodeQL (`codeql.yml`) |
| **Dependabot Alerts** | **Active & Monitored** | GitHub Dependabot Service |
| **Push Protection** | **Active** | Secret Scanning Push Protection |
| **Private Vulnerability Reporting** | **Enabled** | GitHub Security Advisory Gateway |
| **Rate Limiting** | **Enforced** | `express-rate-limit` DoS protection |
| **NoSQL Injection Defense** | **Sanitized** | Strict string casting & `$eq` / `$set` |

---

## 2. Automated CI/CD Pipelines

- **Continuous Integration (`.github/workflows/ci.yml`)**:
  - Node.js 20 matrix runner.
  - Frontend production build check (`vite build`).
  - Backend syntax tree inspection (`node --check server.js`).
- **CodeQL Scanning (`.github/workflows/codeql.yml`)**:
  - Automated weekly schedule + triggers on every push/PR to `main`.
  - Covers `javascript-typescript` AST rulesets.
