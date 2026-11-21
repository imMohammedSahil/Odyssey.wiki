# Odyssey Technical Documentation

Engineering architecture and systems reference for **Odyssey** — an asynchronous, high-throughput campus stationery requisition and document print pre-ordering platform built on **React 19**, **Vite 8**, **Three.js WebGL Spatial Cursor**, **Express 5**, and **MongoDB**.

---

## 1. System Overview

```
+---------------------------------------------------------------------------------------+
|                                    ODYSSEY ECOSYSTEM                                  |
|                                                                                       |
|   [ React 19 Frontend ]  <--->  [ Liquid Three.js Blob Cursor ]  <--->  [ Dynamic SVG ]|
|   (Vite 8 / Lenis Scroll)        (Route-Synced Physics Engine)         (Vector Canvas)|
|              │                                                                        |
|              ▼                                                                        |
|   [ Express 5 REST Gateway ]  --->  [ Rate Limiting & Multer ]  --->  [ MongoDB ]     |
|   (Strict CORS / Sanitized)        (Buffer-Guarded Ingestion)        (Strict NoSQL)   |
+---------------------------------------------------------------------------------------+
```

---

## 2. Core Technical Pillars

| Subsystem | Stack & Technical Implementation | Documentation |
| :--- | :--- | :--- |
| **Frontend Architecture** | React 19, Vite 8, React Router v7, Lenis smooth scrolling, locked geometry cards | [[Architecture]] |
| **WebGL Spatial Engine** | Three.js liquid metal chrome blob cursor, dynamic route-synced physics & viscosity | [[WebGL-Cursor]] |
| **Payment Gateway** | Gothic Grim Reaper altar, client-side dynamic UPI QR generation, vector stacking | [[Payment-Ritual]] |
| **Print & Receipt System** | Thermal paper sawtooth tear edge, Code 128 barcode engine, multi-page folio receipts | [[Thermal-Receipt]] |
| **Security & Governance** | Zero npm audit vulnerabilities, CodeQL AST static analysis, Dependabot, CI matrix | [[Security-Governance]] |

---

## 3. Production Deployments & Telemetry

- **Production URL**: [odyssey-official.vercel.app](https://odyssey-official.vercel.app/)
- **API Health Telemetry**: `/health` (Real-time database connection status)
- **CI / CD Pipelines**: GitHub Actions (`.github/workflows/ci.yml` & `codeql.yml`)
