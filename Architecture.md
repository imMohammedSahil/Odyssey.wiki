# 🏛️ Odyssey Architecture Specification

## 1. High-Level Subsystem Layout

```
                                      [ Client Browser ]
                                               │
                       ┌───────────────────────┴───────────────────────┐
                       ▼                                               ▼
         [ Static Assets & SPAs ]                             [ Dynamic REST APIs ]
            Vercel Edge Network                                 Express 5 Gateway
            (Vite 8 / React 19)                                (Node.js 20 Runtime)
                       │                                               │
                       ▼                                               ▼
          [ Pure SVG Vector Canvas ]                         [ MongoDB Database ]
          Gothic Landscapes & Shrine                         Orders, Users, Profiles
```

---

## 2. Frontend Subsystem (`frontend/`)

- **Runtime**: React 19.2 + Vite 8.3 bundling.
- **Styling Architecture**: Neo-brutalist comic dossier design system with hard offset drop shadows (`#0D0D0D`, 3.5px solid strokes), zero cumulative layout shifts (CLS), and KaTeX / Archivo Black typography.
- **Routing Matrix**:
  - `/` — Introductory disclosure fold with accordion aisles.
  - `/student` — Basecamp requisition desk for document print configuration and stationery stock.
  - `/writing`, `/stationery/correction`, `/stationery/paper`, `/stationery/measuring`, `/stationery/office` — Dynamic 4-tier interactive catalog aisles.
  - `/payment` — Gothic ritual offering altar with scannable UPI QR code.
  - `/receipt` — Thermal folio dispatch receipt with live print queue telemetry.

---

## 3. Backend Subsystem (`backend/`)

- **Framework**: Express 5 on Node.js 20.
- **Security Hardening**:
  - Origin-validated CORS (whitelisted origins & Vercel edge paths).
  - Multi-tier DoS defense via `express-rate-limit` (general API limiter + high-priority write limiter).
  - Taint-sanitized query builders with `$eq` and `$set` operators preventing NoSQL injection.
  - Cryptographically secure session IDs generated via `crypto.randomBytes(4)`.
- **Database Engine**: Mongoose with strict schema validation.
- **Storage**: Disk-buffered Multer storage with async boundary cleanup for user profile images and thesis documents.
