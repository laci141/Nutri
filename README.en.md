# 🍵 Clinical Tea Cards / Teák / Ceaiuri / Tees

A single, self-contained HTML file (`index.html`): cards for 34 medicinal, spice,
fruit, calming, ginseng and mushroom teas. Each card shows the effect, how to prepare it,
and the results of the clinical studies behind it — **with study links right below the
description**.

## Languages

Four languages, switchable in the top-right corner: **HU · RO · EN · DE**

- The chosen language is remembered (`localStorage`) and added to the end of the URL
  (`index.html#en`), so the link can be shared in a specific language.
- On first open it picks the browser's language if it is one of the four — otherwise Hungarian.

## What it contains

- **34 tea cards** — tap to flip; the back has *Preparation* and *Clinical result*
  (for traditional-use plants, *Traditional use*).
- **Study links after the description** — in every popup, in every language, the scientific
  background is present: 68 concrete references (study type, year, journal), each with a
  **PubMed + DOI + OpenAlex** link, plus a PubMed and OpenAlex search that opens the plant's
  full literature.
- **References verified** — all 67 unique PMIDs are real, the stored titles match the titles
  in PubMed, and none of them is a retracted publication.
- **Filter by goal** — sleep, digestion, cold, blood pressure, pain, mood, women's health,
  immunity, blood sugar.
- **Search** in the sidebar, by tea name.
- **Sources page** — brief summaries of the referenced studies, with links.
- **Print / PDF** — all teas with full text, in the current language, including the links.

## Mobile

Verified on phones with an automated test (Playwright), across **5 screen sizes × 4 languages**
(320, 375, 390, 768, 1280 px):

- no horizontal scrolling in any language or size;
- card height adapts to the content, so the longer German/Romanian text does not overflow;
- the popup stays within the screen and is fully scrollable;
- touch targets are at least ~44 px tall;
- the sidebar menu opens/closes (☰, ×, tap on the backdrop) and does not run off-screen;
- there is a link below the description for all 34 teas, in all 4 languages.

The test can be re-run with `scripts/check.mjs` (Playwright required):

```bash
node scripts/check.mjs /absolute/path/index.html
```

## Look

Dark, colorful gradient background + **glass-panel (liquid glass) effect** on every panel,
with a smaller blur on mobile (11px) for speed and readability, and 15px on desktop.
`-webkit-backdrop-filter` is set everywhere for Safari.

### Motion / animation

All animations are built from one shared set of easing and timing variables, so movement
feels consistent and natural everywhere:

- **card flip** — the card lifts slightly and its shadow deepens, as if picked up, then
  overshoots by a hair and settles;
- **entrance** — cards, the header and the source entries float up one after another
  (staggered delays) instead of flashing in all at once;
- **sidebar and modal** — opening decelerates gently, closing is shorter and accelerating
  (things really do leave faster than they arrive);
- **tap feedback** — every button, chip, menu item and link contracts a little when pressed;
  on desktop cards lift on hover;
- **background** — the colorful gradient drifts very slowly (54 s) so the page isn't static;
- **`prefers-reduced-motion`** — with reduced motion enabled, all animation is skipped
  (the card flips instantly and nothing is left invisible).

## Important

This is informational, a scientific overview — **not personalized medical advice**.
In case of an existing illness, pregnancy/breastfeeding or medication use, and before taking
concentrated extracts / dietary supplements, medical advice is required. The effect of teas
is typically milder than the concentrated extracts used in the studies.
