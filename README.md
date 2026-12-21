# vn-co-compare

SPA gallery comparing Colombia and Vietnam through paired images, grouped by category. Built with React 19, Vite, TypeScript, and MUI (dark theme).

## Quick start

```sh
npm install
npm run dev      # Vite dev server
npm run build    # tsc -b && vite build (typecheck + production build)
npm run lint     # ESLint
npm run preview  # preview production build
```

## Key files

- `src/components/images.ts` — all gallery entries (`imgData: ImgDataInterface[]`) and their `es` / `en` / `vi` descriptions. This is the main file to edit when adding content.
- `src/components/CardGallery.tsx` — groups entries by `category` and opens `PanZoomModal`.
- `src/i18n/translations.ts` — UI/category translations.
- `middleware.ts` — Vercel middleware that sets `vn-co-geo-language` cookie from geolocation (`VN` → `vi`, Spanish-speaking countries → `es`, otherwise `en`).
- `scripts/normalize-images.mjs` — downloads/local-converts images to 4:3 `1600x1200` `.webp` and rewrites `images.ts` URLs.
- `public/images/<category-slug>/` — served images. Source `.jpg` / `.jpeg` / `.png` files are gitignored; only `.webp` outputs are committed.

## Adding a new comparison

1. Add an entry to `imgData` in `src/components/images.ts` using the next sequential `id` and the existing structure:

```ts
{
  id: 43,
  city1: "Medellin",
  city2: "Saigon",
  country1: "CO",
  country2: "VN",
  img1: "/images/vida-urbana/43-co-medellin.jpg", // local source or remote URL
  img2: "/images/vida-urbana/43-vn-saigon.webp",
  category: "Vida Urbana", // determines target folder: /images/vida-urbana/
  description1: { es: "...", en: "...", vi: "..." },
  description2: { es: "...", en: "...", vi: "..." },
},
```

Keep the parsed fields on their own lines and in the same format (`id: N,`, `city1: "..."`, `img1: "..."`, `category: "..."`, etc.). The image script parses `images.ts` with regexes and expects `img1` and `img2` before `category`. Descriptions are ignored by the script.

2. Put local source images under `public/images/<slugify(category)>/` and reference them as `/images/...` in `images.ts`. Remote URLs are also supported.

3. Convert/normalize images:

```sh
node scripts/normalize-images.mjs
```

The script center-crops to 4:3, resizes to `1600x1200`, writes `.webp` (quality 82), and rewrites matching URLs in `images.ts` to `/images/<category-slug>/<basename>.webp`. It skips entries whose target `.webp` already exists, so delete the target `.webp` (or use a new basename) to force reprocessing. It also reports failures, low-res upscales, and references missing on disk.

4. Verify:

```sh
npm run build
npm run lint
npm run dev # visually check the category/comparison
```

## Deploy and verify (Vercel)

Push to Vercel to make it public:

```sh
rm -rf node_modules package-lock.json
npm install
vercel build
vercel deploy
```

Verify after deploying:

```sh
curl -I https://vn-co-compare.vercel.app
```

Response should include a geo-language cookie:

```
set-cookie: vn-co-geo-language=...,
```

Clearing `localStorage` will re-trigger geo detection.
