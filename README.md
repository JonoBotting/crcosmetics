# crcosmetics

QR landing pages for the C+R Cosmetics showcase products at **Industry Forward 2026**, the Cosmetics New Zealand conference. Cordis Auckland, 1 September 2026. C+R Industries NZ is a Platinum sponsor.

Each showcase product carries a label QR that points at one of these pages.

## Pages

| Product | Live URL |
|---|---|
| Lip Mask | https://crindustriesnz.github.io/crcosmetics/lip-mask/ |
| Satin Lipstick | https://crindustriesnz.github.io/crcosmetics/satin-lipstick/ |
| Oligo HA & Peptide Foundation | https://crindustriesnz.github.io/crcosmetics/oligo-ha-peptide-foundation/ |

Root index at https://crindustriesnz.github.io/crcosmetics/ lists all three.

## Do not delete: printed QR targets

The conference labels are already printed. Every printed QR was decoded from the artwork on 31 Aug 2026. There are exactly four, and these are the paths they encode:

| Printed QR | Encodes | Serves |
|---|---|---|
| Lip mask pot base, "SCAN ME" | `/tinted-lip-mask/` | **Full Lip Mask page, served directly. No redirect.** |
| Lipstick tube side | `/satin-lipstick/` | Canonical page |
| Foundation | `/oligo-ha-peptide-foundation/` | Canonical page |
| Home | `/crcosmetics/` | Root index |

**`/tinted-lip-mask/` is the one that must never be deleted.** The product was renamed from Tinted Lip Mask to Lip Mask after the base QR label went to print. The slug stays, the page copy does not. Delete that folder and every lip mask pot at the conference scans to a 404.

That folder used to hold a redirect stub. It now holds a byte-for-byte copy of `/lip-mask/index.html` plus a canonical tag, so the pot QR renders the real page in one hop with nothing to go wrong. The tradeoff is two copies of the same file.

**If you edit the Lip Mask copy, edit `/lip-mask/index.html` and copy it over `/tinted-lip-mask/index.html`, keeping the canonical tag.** Out of sync, the printed QR shows stale copy and nobody finds out.

`/lm/`, `/sl/` and `/ff/` are short stubs kept for convenience. An earlier version of this README wrongly listed them as printed QR targets. They are not. No printed label carries a short URL, confirmed by extracting the text layer of every PDF in the project's `_SEND_TO_PRINTER/` folder. Harmless to keep, safe to ignore.

## Setup

Settings > Pages > Source: Deploy from a branch > `main` > `/ (root)`.
The `.nojekyll` file stops Jekyll processing the HTML. Do not delete it.

## Editing

Each page is a single self-contained HTML file. All styling and images are inlined. The only external dependency is Google Fonts (Poiret One, Jost). Edit the canonical folder only, `/lip-mask/`, `/satin-lipstick/`, `/oligo-ha-peptide-foundation/`. The stubs above carry no copy. To change copy, edit that folder's `index.html` and commit. Pages redeploys in about a minute.

## House style

No em dashes in customer-facing content. Use a comma, a full stop, or "and".

## Project

`CRC_2026-022_CosNZ_Conference`. Source pages live in the project's `product_pages/` folder. This is the deployable copy.
