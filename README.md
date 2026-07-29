# The Johnson County Twin

Mirror, Movement, Reconstitution — a two-stage hardware profile against a $20,000 sponsorship.

- **Public surface:** https://eveglyphdesign.github.io/johnson-county-twin/
- **Controlled PDF:** [EVEglyphDesign_Johnson_County_Twin_Hardware_Profile.pdf](docs/EVEglyphDesign_Johnson_County_Twin_Hardware_Profile.pdf)

| Field | Value |
|---|---|
| Document | EgD-JCT-HW-001, Revision 2 |
| Supersedes | Revision 1 — movement filter only, no mirror, no reconstitution |
| Key ID | EgD-KEY-2026-07 |
| Content SHA-256 | `c8c59d3b4ecc4e59d1f3296340ae00198a46cca607426555f49b063754448fa6` |
| Governing canon | EgD-BOOT-001 · Safety first, betterment second |

## Three layers

1. **The Mirror** — every dataset a citizen could lawfully obtain, held locally, indexed, and recounted
   from disk. A takedown, a fee wall, or a schema change becomes a footnote instead of an emergency.
2. **Movement** — a filter on cameras that already exist. Video never leaves the device that owns it;
   what leaves is an anonymous vector. The aggregate is public because nothing in it is identifiable.
3. **Reconstitution** — a business walks its own space with a capture kit and the place is rebuilt inside
   the twin, navigable by voice, with seating, availability, reservations, and menus the owner controls.

## The boundary that keeps the promise intact

| Class | Treatment |
|---|---|
| Public non-person datasets | Mirrored in full |
| Person-level records | Indexed as existing, never requested, never mirrored |
| Civic camera video | Never mirrored — filtered in place, stamped on a beacon, subpoena-only |
| Business interiors | Reconstituted only with the owner's consent, from their own walkthrough |

## Envelope

| Stage | Cost |
|---|---|
| Stage 1 — the Mirror plus one proven corridor | $8,008 |
| Stage 2 — reconstitution engine plus district scale | $14,320 |
| **Both stages as scoped** | **$22,328** |
| Sponsorship | $20,000 |
| Over | $2,328 |

One clean lever — district from thirty filtered cameras to twenty-one — removes $2,340 and lands the
programme at **$19,988** with every capability intact. Marginal cost of one filtered camera: ~$260,
no recurring platform fee.

## Hardware note

Revision 1 refused a large-memory machine. Revision 2 reverses that call: 3D Gaussian splatting wants
24GB VRAM for reference-quality training, and the ASPLOS 2026 CLM result showed a single 24GB CUDA card
paired with a large host memory pool training 102M Gaussians across a 25.3 km² scene. The specified
machine is a 24GB CUDA card plus 128GB of system RAM — not a unified-memory box without CUDA.

## Build

```
python3 build.py   # two-pass page-count stamp, canon-compliant PDF
```

## Related

- [ARK Midwest Watch](https://github.com/EVEglyphDesign/ark-midwest-watch) — Johnson County holdings and records lane
- [Lenexa City Center Commons](https://github.com/EVEglyphDesign/lenexa-city-center-commons) — neighbourhood front end
- [Executive Boot Contract EgD-BOOT-001](https://eveglyphdesign.github.io/eve-glyph-boot-contract/)

---
© 2026 EVEglyphDesign. All rights reserved. Controlled copy.
*Pour le bien-être du peuple.*
