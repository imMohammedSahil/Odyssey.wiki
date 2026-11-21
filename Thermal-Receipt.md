# 📜 Thermal Folio Receipt Architecture

Odyssey implements a thermal receipt verification engine (`/receipt`) modeled after authentic scriptorium records.

---

## 1. Visual & DOM Architecture

```
[ Hero Fold (100vh) - Wizard Greenlight Door Vector + 3-Click Fluid Reveal ]
                                   │
                                   ▼
[ 240px Breathing Spacer into Below-the-Fold Dark Void ]
                                   │
                                   ▼
+-------------------------------------------------------------------------------+
|  [raven-receipt-top.svg] (Hooded Raven Perched on Carved Wooden Scroll Rod)   |
|         \===[ Bronze Collar ]===[ Rod ]===[ Bronze Collar ]===/               |
|                              (Talons Gripping Rod)                            |
|                            [ Seamless Paper Flap #daead4 ]                    |
+-------------------------------------------------------------------------------+
|  ODYSSEY CAMPUS PRINT ARCHIVES                                                |
|  CAMPUS ORDER RECEIPT                                                         |
|  ===========================================================================  |
|  [ ORDER REFERENCE ]                   #6af13cef00a93c9f1ffd140f              |
|  [ SANCTUM STATUS  ]                   [ IN PRINT QUEUE ]                     |
|  [ PICKUP COUNTER  ]                   Basecamp Counter A (Library Vault)     |
|  ---------------------------------------------------------------------------  |
|  [ ORDER MANIFEST ]                                                           |
|    • Kokuyo Beetle Tape (Standard 5mm)                                   ₹30  |
|    • A5 Hardcover Grid Journal                                           ₹90  |
|  ---------------------------------------------------------------------------  |
|  [ TOTAL OFFERING PAID ]                                                ₹150  |
|  ||| | |||| || ||| ||||| | ||| || |||| (Pure CSS Thermal Barcode)             |
|  * ODY-6AF13CEF00A9 *                                                         |
|  vvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvvv  |
|  (Thermal Paper Sawtooth Jagged Tear Edge - clip-path polygon)                |
+-------------------------------------------------------------------------------+
```

---

## 2. Key Technical Inventions

1. **Pure CSS Flexbox Body**: No rigid SVG coordinate slicing; dynamically expands for arbitrary line-item counts with zero text clipping.
2. **Authentic Thermal Jagged Edge**: Bottom tear edge implemented with pure CSS `clip-path: polygon(...)` sawtooth vertices.
3. **Pure CSS Thermal Barcode**: Vector-sharp Code 128 barcode rendering compatible with industrial handheld optical scanners.
4. **Print Formatting**: Full `@media print` support rendering high-contrast black-and-white archives on standard physical thermal or A4 printers.
