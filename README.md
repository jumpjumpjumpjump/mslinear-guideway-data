# IKO LWL Micro Linear Way — Dimensions, Load Ratings and Rail Lengths

Machine-readable dimension and load data for the **IKO LWL family** (LWL, LWLC, LWLF, LWLFC) — the 1 mm to 6 mm rail-width miniature linear way range — compiled for cross-reference, replacement selection and CAD/spec work.

All values were transcribed from the published IKO micro linear way catalog and then re-checked against the page render, because the catalogue's size table merges cells across several rows. The merged-cell corrections are documented below rather than silently patched.

> **Not an official IKO dataset.** This is an independent compilation for engineering reference. Dimensions and ratings can change between catalogue editions — always confirm against the current catalogue drawing before releasing a design.

## Sizes at a glance

| Model | Rail width (size) | H (mm) | W2 (mm) | L1 (mm) | C dynamic (N) | C0 static (N) | Slide mass (g) |
|---|---|---|---|---|---|---|---|
| LWL 1…Y | 1 | 4.2 | 4 | 6.5 | 66.8 | 113 | 0.16 |
| LWL 1 | 1 | 2.5 | 4 | 6.5 | 66.8 | 113 | 0.16 |
| LWL 2 | 2 | 3.2 | 6 | 12.4 | 211 | 381 | 0.9 |
| LWLC 3 | 3 | 4 | 8 | 12 | 251 | 361 | 1.0 |
| LWL 3 | 3 | 4 | 8 | 16 | 353 | 587 | 1.6 |
| LWLF 4 | 4 | 4 | 10 | 17 | 390 | 677 | 2.1 |
| LWLFC 6 | 6 | 4.5 | 12 | 15 | 334 | 542 | 2.4 |
| LWLF 6 | 6 | 4.5 | 12 | 20 | 443 | 813 | 3.4 |

`…N` variants share the same block geometry as their base model but use a through-threaded rail (M3) instead of counterbored mounting holes.

## Files

| File | Contents |
|---|---|
| [`data/lwl-dimensions.csv`](data/lwl-dimensions.csv) | Block envelope: H, H1, N, W2, L1, L2, L3, slide mounting thread, H2, W, H4, H5, masses |
| [`data/lwl-load-ratings.csv`](data/lwl-load-ratings.csv) | C, C0, T0 and the four directional moment ratings (TX1/TX2/TY1/TY2) |
| [`data/lwl-rail-holes.csv`](data/lwl-rail-holes.csv) | Rail hole thread, d3, d4, h, end distance E, pitch F, rail bolt |
| [`data/lwl-rail-lengths.csv`](data/lwl-rail-lengths.csv) | Standard rail lengths with hole count, and the maximum single-piece length |
| [`data/lwl-tightening-torque.csv`](data/lwl-tightening-torque.csv) | Mounting screw tightening torque by thread size (A2-70) |
| [`data/lwl-dataset.json`](data/lwl-dataset.json) | Everything above in one JSON bundle |

Units: lengths in mm, mass in g, dynamic/static load in N, moments in N·m.

## Four things the catalogue table gets wrong or leaves out

1. **The W column does not equal the rail width.** On sizes 3 to 6 the printed W values (2.6, 2.8) do not match the nominal size number. Treat W as a drawing dimension only and confirm rail width on the drawing.
2. **E and F are merged across four rows on the 6 mm page.** The LWLFC 6 row and the LWLF 6 row are printed as one merged cell reading "7.5 / 10". Back-calculating from the standard rail lengths resolves it: a 60 mm rail has 4 holes with 7.5 mm ends, so the pitch must be 15 mm. **LWLF 6 → F = 15; short-block LWLFC 6 → F = 10.** The same check confirms LWL1…Y (18 mm / 3 holes → F 6, E 3), LWL 2 (32 / 4 → F 8, E 4), LWL 3 (30 / 3 → F 10, E 5) and LWLF 4 (40 / 4 → F 10, E 5).
3. **T0 is the only preload.** The whole range ships with clearance — zero or minimum. There is no preload (C1 / C0) option, so do not specify one.
4. **There is no lubricant hole.** Grease is applied directly to the raceway. Catalogued factory fill is MULTEMP PS No.2 lithium grease; re-lubricate at roughly 6 months in normal duty and 3 months for long-stroke continuous running.

Two more selection details worth knowing:

- **The balls are not retained.** Removing a block from its rail will drop the ball set on most sizes. Sizes 2 and up are supplied with a ball retainer; size 1 needs one requested separately.
- **Size 1 has no accuracy or preload code.** H/P accuracy grades (and the inter-block height variation figures) apply only to size 2 and above.

## Load and life

Basic rating life in metres of travel:

```
L = 5 × (C / P)^3 × 10^3   [m]
Lh = 10^6 × L / (2 × S × n1 × 60)   [h]
```

`P` is the applied dynamic equivalent load, `S` the stroke in mm, `n1` strokes per minute. Because the range is limited to clearance preload, use P as the external load plus the moment-derived equivalent; do not add a preload term.

## Detailed selection notes

Long-form pages with the full tables, mounting rules and replacement notes:

- [IKO LWL category overview — 5 sizes, 66.8 to 443 N dynamic](https://www.mslinear.com/knowledge-iko-lwl/)
- [LWL 1 — 1 mm stainless rail, 66.8 N](https://www.mslinear.com/knowledge-iko-lwl/lwl-1-micro-linear-guideway/)
- [LWL 2 — 3.2 mm high, 211 N](https://www.mslinear.com/knowledge-iko-lwl/lwl-2-micro-linear-guideway/)
- [LWL 3 — LWLC 3 and LWL 3, 353 N dynamic](https://www.mslinear.com/knowledge-iko-lwl/lwl-3-micro-linear-guideway/)
- [LWLF 4 — 10 mm wide block, 390 N](https://www.mslinear.com/knowledge-iko-lwl/lwlf-4-micro-linear-guideway/)
- [LWLF 6 — LWLFC 6 and LWLF 6, 443 N](https://www.mslinear.com/knowledge-iko-lwl/lwlf-6-micro-linear-guideway/)
- [LWL accuracy, preload and mounting rules](https://www.mslinear.com/knowledge-iko-lwl/lwl-accuracy-preload-mounting/)

## Drop-in replacement

The LWL envelope — mounting hole positions, block height H, rail width and fixing thread — is shared by domestic equivalents manufactured to the same drawing. When an LWL 3 or LWLF 6 is specified on an existing design, a same-envelope guide can normally be fitted without re-machining the carriage plate:

- identical mounting hole pattern (E, F, thread size)
- identical H, H1 and W2 so the carriage height and side clearance are preserved
- same stainless construction and the same clearance-only preload class

Ratings quoted above are the catalogue values for the original range; equivalent-part ratings should be compared size by size before substituting on a loaded axis.

Compiled by [MS Linear](https://www.mslinear.com/) — linear guideway and ball screw supply, Suzhou, China.

## License

Data is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Attribution: *IKO LWL dimension dataset, compiled by MS Linear, https://www.mslinear.com/*.

IKO is a trademark of its respective owner. This repository is not affiliated with, endorsed by, or sponsored by IKO.