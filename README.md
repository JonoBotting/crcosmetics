# crcosmetics

QR landing pages for the C+R Cosmetics showcase products at **Industry Forward 2026**, the Cosmetics New Zealand conference. Cordis Auckland, 1 September 2026. C+R Industries NZ is a Platinum sponsor.

Each showcase product carries a label QR that points at one of these pages.

## Pages

| Product | Live URL |
|---|---|
| Tinted Lip Mask | https://jonobotting.github.io/crcosmetics/tinted-lip-mask/ |
| Satin Lipstick | https://jonobotting.github.io/crcosmetics/satin-lipstick/ |
| Oligo HA & Peptide Foundation | https://jonobotting.github.io/crcosmetics/oligo-ha-peptide-foundation/ |

Root index at https://jonobotting.github.io/crcosmetics/ lists all three.

## Setup

Settings > Pages > Source: Deploy from a branch > `main` > `/ (root)`.
The `.nojekyll` file stops Jekyll processing the HTML. Do not delete it.

## Editing

Each page is a single self-contained HTML file. All styling and images are inlined. The only external dependency is Google Fonts (Poiret One, Jost). To change copy, edit that folder's `index.html` and commit. Pages redeploys in about a minute.

## House style

No em dashes in customer-facing content. Use a comma, a full stop, or "and".

## Project

`CRC_2026-022_CosNZ_Conference`. Source pages live in the project's `product_pages/` folder. This is the deployable copy.
