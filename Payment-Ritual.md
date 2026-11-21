# Payment Gateway & Ritual Shrine

The payment gateway (`/payment`) is engineered as a gothic altar where transactions are authenticated as ritual offerings.

---

## 1. Stage Layout Matrix

```
+-----------------------------------------------------------------------------------+
|  ODYSSEY GATEWAY                              [ 2 Items • ₹150 ]  [← BACK TO CART] |
|                                                                                   |
|                 /\  (Hooded Grim Reaper - Pulsing Emerald Eyes)                   |
|                /  \                                                               |
|        [⛓️]   /======\   (Weathered Timber Notice Board)        [🕯️]              |
|        [🏮]   |  📜  |  <--- Torn Parchment Scroll with dynamic UPI QR            |
|               | (QR) |       framed by red occult circle & Celtic triquetra       |
|               +------+                                                            |
|               | MAKE YOUR OFFERING                                                |
|               | TO COMPLETE THE RITUAL                                            |
|         _____/________\______ (Cobblestone base & leather grimoire)               |
|        (  Cobblestone Road leading to Moonlit Gothic Cemetery Gate  )             |
+-----------------------------------------------------------------------------------+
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
