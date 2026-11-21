# 💧 Liquid Metal 3D Cursor Architecture

Odyssey features a continuous, hardware-accelerated **Three.js liquid metal chrome blob cursor** that dynamically morphs and recalibrates across page routes.

---

## 1. Pipeline Lifecycle

```
[ Route Change (useLocation) ]
             │
             ▼
[ getCursorConfig(pathname) ]
             ├── Color & Material (Chrome, Pearl, Jelly, Ink)
             ├── Viscosity (Size, Wobble, Stretch, Goo, Lag)
             ├── Ectoplasmic Breathing (Morph, MorphSpeed)
             └── Droplet Bursts (SplashCount, SplashSpeed, SplashSize)
             │
             ▼
[ <BlobCursor key={pathname} /> ]  (Instant remount & smooth physics recalibration)
```

---

## 2. Route-to-Cursor Manifest

| Route | Theme & Atmosphere | Cursor Hex & Specs | Physics Characteristics |
| :--- | :--- | :--- | :--- |
| **`/`** | Comic Neon & Retro Slate | `#FF70A6` (Brain Pink) | `size: 42, wobble: 0.8, stretch: 0.4` |
| **`/student`** | Basecamp Zombie Armory | `#FF70A6` (Brain Pink Chrome) | High wobble (`0.85`), 7 droplet splashes |
| **`/printing`** | Deep Seafoam Print Lab | `#00E599` (Electric Mint) | Ultra-reflective pearl chrome finish |
| **`/writing`** | Writing Weaponry Crypt | `#45B89E` (Seafoam Jade) | Low lag, crisp reactive trailing |
| **`/paper`** | Paper & Reams Crypt | `#FF3B47` (Electric Crimson) | High-contrast blood chrome |
| **`/payment`** | Gothic Cemetery Midnight | `#FF2A1B` (Fiery Ember Chrome) | Heavy morph (`0.35`), 8-droplet burst |

---

## 3. Anti-Selection Defense

Rapid multi-clicking to burst cursor droplets triggers zero browser text selection glitches:
- `BlobCursor.css` applies global `user-select: none`.
- `BlobCursor.jsx` intercepts non-input `e.detail > 1` mousedown events to prevent accidental UI highlighting.
