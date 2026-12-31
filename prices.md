# Indicative prices — Home Studio Plan

These are the **base EUR ranges used by the “Build & budget” and “Sound leakage” tables** in `index.html` (and the setup-questionnaire preview). They are order-of-magnitude estimates for a **rental-friendly one-room flat studio in Italy, 2026** — not live exchange rates, supplier quotes, or a bill of materials. Always get local quotes.

The page stores these values in `data-price="low-high"` attributes on each price cell and converts them at runtime using the country multiplier below. Ranges are rounded to the nearest 5 / 10 / 50 / 100 / 500 depending on size; values ≥ €1,000 marked `data-price-compact` display as `k` (e.g. `€8k–20k`).

## Build & budget (section 07)

| Item | DIY / sourced (EUR) | Pro / turnkey (EUR) | Note |
| --- | ---: | ---: | --- |
| Measurement mic + REW | 100–150 | 150–250 | Do this first |
| 3 corner bass traps (T1) | 150–300 | 600–900 | Superchunks; biggest low-end win |
| 4 panels: front + sides (T2, T4) | 160–320 | 560–900 | 10 cm mineral wool, 5 cm gap |
| Cloud (T3) | 70–140 | 300–500 | Safety cable included |
| Door panel + seals (T5) | 80–200 | 250–450 | Check fire rating |
| Acoustic curtain (T6) | 60–150 | 200–400 | Heavy, floor-length |
| Rug + underlay (T7) | 80–200 | 200–400 | 2 × 2 m minimum |
| 2 mobile gobos (T8) | 120–250 | 400–700 | Wheels, not handles |
| Rear panel (T9) | 40–80 | 150–300 | Above the organ |
| Stands + isolation pads | 150–300 | 300–500 | Monitors, amps, piano, organ |
| Removable secondary glazing | 200–500 | 500–900 | Only if the window is a weak path |
| **Total, excluding room-within-room** | **1,200–2,600** | **3,600–6,100** | Rounded sum of the rows above |

## Sound leakage estimates (section 06)

| Weak point | Indicative cost (EUR) | Note |
| --- | ---: | --- |
| Door gaps | 60–200 | Gaskets, drop seal, solid-core door or added mass |
| Single window | 200–500 | Removable secondary glazing + heavy curtain |
| Floor | 100–300 | Thick rug and underlay; isolation pads under instruments/amps |
| Party wall | 0–1,000+ | Mass/decoupling only if you own; highly site-dependent |
| Whole room | 8,000–20,000 | Room-within-room; loses 20–30 cm per side |

## Country / currency factors

Base EUR ranges are multiplied by the factor below and rounded; symbols and formatting are applied per country. These are **planning factors**, not live FX rates or local labour/materials pricing.

| Country | Currency | Symbol | Factor | Display region |
| --- | --- | --- | ---: | --- |
| Italy | EUR | `€` | 1.00 | Italy 2026 |
| Germany | EUR | `€` | 1.05 | Germany 2026 |
| France | EUR | `€` | 1.05 | France 2026 |
| Spain | EUR | `€` | 0.95 | Spain 2026 |
| Netherlands | EUR | `€` | 1.05 | Netherlands 2026 |
| United Kingdom | GBP | `£` | 0.85 | UK 2026 |
| United States | USD | `$` | 1.10 | US 2026 |
| Canada | CAD | `CA$` | 1.50 | Canada 2026 |
| Australia | AUD | `A$` | 1.65 | Australia 2026 |
| Switzerland | CHF | `CHF ` | 1.10 | Switzerland 2026 |

### Example: total build range by country

| Country | DIY / sourced | Pro / turnkey |
| --- | ---: | ---: |
| Italy | €1,200–2,600 | €3,600–6,100 |
| Germany / France / Netherlands | €1,250–2,700 | €3,800–6,400 |
| Spain | €1,150–2,500 | €3,400–5,800 |
| United Kingdom | £1,000–2,200 | £3,100–5,200 |
| United States | $1,300–2,900 | $4,000–6,700 |
| Canada | CA$1,800–3,900 | CA$5,400–9,200 |
| Australia | A$2,000–4,300 | A$5,900–10,000 |
| Switzerland | CHF 1,300–2,900 | CHF 4,000–6,700 |

## Assumptions

- Italy 2026 retail/DIY pricing for mineral wool, timber frames, fabric, gaskets, heavy curtains, rugs and basic stands; pro figures include supply and installation.
- Excludes structural work, electrical work, HVAC changes, gear/instruments, and any room-within-room construction (listed separately).
- Surface/panel dimensions in the treatment schedule are product specifications and stay in metric regardless of the display-unit toggle.
