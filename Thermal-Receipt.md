# Thermal Folio Receipt System

Odyssey implements a thermal receipt verification engine (`/receipt`) modeled after authentic scriptorium dispatch records.

---

## 1. Document Architecture

```mermaid
flowchart TD
    Header["Raven Header Asset<br/>Hooded Raven Perched on Scroll Rod"]
    Metadata["Order Dispatch Metadata<br/>Reference ID &bull; Timestamp &bull; Collection Point"]
    Manifest["Order Line-Item Table<br/>Dynamic Flexbox Expansion"]
    Summary["Settlement Box<br/>Total Offering Paid &bull; UPI Clearance"]
    Barcode["Code 128 Thermal Barcode<br/>Pure CSS High-Precision Bars"]
    TearEdge["Sawtooth Jagged Edge<br/>CSS Polygon Clip-Path"]

    Header --> Metadata
    Metadata --> Manifest
    Manifest --> Summary
    Summary --> Barcode
    Barcode --> TearEdge
```

---

## 2. Implementation Specifications

1. **Pure CSS Flexbox Body**: No rigid coordinate slicing; dynamically expands for arbitrary item counts with zero text clipping or horizontal squishing.
2. **Thermal Sawtooth Tear Edge**: Authentic bottom edge implemented with pure CSS `clip-path: polygon(...)` sawtooth vertices.
3. **Pure CSS Thermal Barcode**: Vector-sharp Code 128 barcode rendering compatible with industrial optical barcode scanners.
4. **Print Formatting**: Native `@media print` support rendering high-contrast black-and-white archives on physical thermal or A4 printers.
