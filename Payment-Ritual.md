# Payment Gateway & Ritual Shrine

The payment gateway (`/payment`) is engineered as a gothic altar where transactions are authenticated as ritual offerings.

---

## 1. Visual Composition & Layering

```mermaid
flowchart TD
    Backdrop["Vector Landscape Backdrop<br/>graveyard-gate-landscape.svg"]
    Road["Cobblestone Highway Layer<br/>Moonlit Ground Cast & Perspective"]
    Shrine["Notice Board & Hooded Reaper<br/>grim-reaper-ritual-board.svg"]
    Parchment["Torn Parchment Altar<br/>High-Contrast Multiply Blend"]
    QR["Dynamic UPI QR Component<br/>Client-Side Scannable Vector"]

    Backdrop --> Road
    Road --> Shrine
    Shrine --> Parchment
    Parchment --> QR
```

---

## 2. Technical Specifications

- **Dynamic UPI QR Code**:
  - Generated client-side using `qrcode` for the exact calculated order total.
  - Standard UPI URI scheme: `upi://pay?pa=odysseycampus@upi&pn=Odyssey%20Campus%20Print&am=${total}&cu=INR`.
  - Inked directly onto parchment with `mix-blend-mode: multiply`.
- **Vector Heraldry & Sigils**: Celtic triquetra crest, celestial radial hash marks, and astrological runes (`#A8281E` / `#D93B2F`).
- **CSS Keyframe Animations**:
  - `@keyframes reaperEyePulse`: Emerald `#38E54D` eye glow.
  - `@keyframes ritualFlameGlow`: Flickering lantern & candle flames.
  - Proximity drain sync: Eye intensity reacts dynamically as cursor approaches the reaper.
- **Cryptographic Session Security**:
  - Session IDs generated with `crypto.randomBytes(4)` on backend and `window.crypto.getRandomValues()` on frontend.
