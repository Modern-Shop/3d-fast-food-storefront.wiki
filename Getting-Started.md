# Getting Started

## Requirements

- Node.js **20+** (22 recommended)
- A browser with WebGL 2 (any current Chrome, Edge, Firefox or Safari)

## Run locally

```bash
git clone https://github.com/modern-shop/3d-fast-food-storefront.git
cd 3d-fast-food-storefront
npm install
npm run dev
```

Open http://localhost:5173. Routing uses hash URLs (`#/`, `#/checkout`, `#/order/:id`), so the build works from any sub-path.

## Scripts

| Script | Purpose |
|---|---|
| `npm run dev` | Vite dev server with hot reload |
| `npm run build` | `vue-tsc` type-check, then production build to `dist/` |
| `npm run preview` | Serve `dist/` locally |
| `npm run typecheck` | Type-check only |
| `npm run build:artifact` | Production build plus `dist/artifact.html` for hosted-artifact publishing |
| `npm run promo` | Record the promo video (needs `npm run dev` running, Chrome and ffmpeg) |

## Deploy

Pushing to `main` runs `.github/workflows/deploy.yml`, which builds the app and publishes `dist/` to GitHub Pages.
Any static host works too: upload the contents of `dist/`.

## Project layout

```text
src/
  core/        types, pricing engine, synthesized sound effects
  data/        mock menu: products, ingredients, options, zones, promos, fees
  i18n/        English and Persian dictionaries, money/number/time formatting
  services/    CatalogService boundary: mock today, Selldone next
  store/       draft, cart and checkout state (persisted in localStorage)
  three/       3D stage, jelly physics, procedural parts, thumbnail studio
  components/  customizer, receipt, ingredient rows, 3D canvas, badge
  views/       Builder, Checkout, Order tracking
promo/         promo-video recorder, soundtrack synth, ffmpeg assembly
docs/          README media and the source of this wiki
```
