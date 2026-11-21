# 🕹️ Odyssey Wiki — Architecture & System Engineering

Welcome to the technical engineering wiki for **Odyssey** — an asynchronous, high-throughput campus stationery requisition and document print pre-ordering platform built with **React 19**, **Vite 8**, **Three.js WebGL spatial cursor**, **Express 5**, and **MongoDB**.

---

## 🧭 System Overview

```
+---------------------------------------------------------------------------------------+
|                                    ODYSSEY ECOSYSTEM                                  |
|                                                                                       |
|   [ React 19 Frontend ]  <--->  [ Liquid Three.js Blob Cursor ]  <--->  [ Dynamic SVG ]|
|   (Vite 8 • Lenis Scroll)        (Route-Synced Physics)               (Gothic Vector) |
|              │                                                                        |
|              ▼                                                                        |
|   [ Express 5 REST Gateway ]  --->  [ Rate Limiting & Multer ]  --->  [ MongoDB ]     |
|   (Strict CORS • Sanitized)        (Buffer-Guarded Uploads)          (Strict NoSQL)   |
+---------------------------------------------------------------------------------------+
```

---

## ⚡ Core Technical Pillars

| Pillar | Technical Stack & Implementation | Documentation |
| :--- | :--- | :--- |
| **Frontend Architecture** | React 19, Vite 8, React Router v7, Lenis smooth scrolling, Zero layout-shift cards | [[Architecture]] |
| **WebGL Spatial Engine** | Three.js liquid metal chrome blob cursor, dynamic route-sync physics & viscosity | [[WebGL-Cursor]] |
| **Payment & Offering Shrine** | Gothic Grim Reaper altar, dynamic client-side UPI QR generator, vector stacking | [[Payment-Ritual]] |
| **Print & Receipt System** | Thermal paper sawtooth tear, Code 128 thermal barcode, multi-page folio receipts | [[Thermal-Receipt]] |
| **Security & Governance** | Zero audit vulnerabilities, automated CodeQL AST analysis, Dependabot, CI matrix | [[Security-Governance]] |

---

## 🚀 Live Services & Deployment

- **Production URL**: [odyssey-official.vercel.app](https://odyssey-official.vercel.app/)
- **API Health Endpoint**: `/health` (Real-time DB connection telemetry)
- **CI / CD Pipeline**: GitHub Actions (`.github/workflows/ci.yml` & `codeql.yml`)
