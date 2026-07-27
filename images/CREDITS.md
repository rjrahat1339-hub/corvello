# Preview images — TEMPORARY LICENSED STAND-INS

**These are placeholder comps, not CORVELLO photography. Swap before any launch.**

The images in this folder are free/licensed stand-ins pulled in only so the layout
can be previewed with photos. They do **not** show the actual CORVELLO garments and
must be replaced with real, graded CORVELLO photography (pending Higgsfield) before
the site goes anywhere near production.

## Sources & licences
- `hero.jpg` — Unsplash (Unsplash License, free commercial use). Source:
  `https://images.unsplash.com/photo-1521572163474-6864f9cf17ab`
- `p-*.jpg`, `makers.jpg`, `cloth.jpg` — loremflickr.com (serves Creative-Commons
  Flickr images), menswear category tags. Free to use with attribution per each
  photo's CC terms.

No retailer, brand, Pinterest, or Khaite images were used or scraped.

## How they're wired
Each file is referenced by local path (`/images/<name>.jpg`) via the house
`<Figure src=…>` component (see `src/lib/product-images.ts`). The `<Figure>` swap
mechanism is intact: real photography drops into the same locked-ratio boxes with
zero layout change — just replace these files (same names) or update the map.

To revert to the gradient placeholders, empty `PRODUCT_IMAGES` / the image
constants in `src/lib/product-images.ts`.
