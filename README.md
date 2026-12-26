# Projects Platform: staging (website only, demo data)

The company's platform for running projects, tasks, teams and staff in one place, in two designs to choose from:
the **Nodes map** (every page is a circle on one map, and pressing a circle grows the circles it holds) and the **Nodes
dashboard** (the same black and white look as ordinary pages with a side menu). Arabic first (right to left), with English.

This copy is **the website only, on demo data**: there is no backend behind it. Every feature's `mock.ts` answers in
the browser and keeps its data in the browser's `localStorage`, so each visitor has their own copy (the account menu
can start it again from the beginning). The sign-in page has a one-tap button for each job.

Built with **Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4**. The ink that moves on the
sign-in page is a small WebGL fluid simulation without a library (`src/features/auth/ink`).

## Run it

You need Node.js 24 and npm.

```bash
npm ci
npm run dev
```

Open http://localhost:3000. The `.env` file in the repo already sets `NEXT_PUBLIC_USE_MOCK=true`, so nothing else is
needed.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Development server on port 3000 |
| `npm run build` / `npm run start` | Builds the site into `.next/` and serves it |
| `npm run build:static` / `npm run serve:static` | Builds the site as plain files into `out/` (for any static host) and serves them |
| `npm run lint` / `npm run typecheck` | ESLint / TypeScript |
| `npm test` | Unit tests (Vitest, `tests/unit`) |
| `npm run test:e2e` | Browser tests (Playwright, `tests/e2e`) |

## How the code is organised

By feature, not by file type:

- `src/app/` holds the routes only; each `page.tsx` shows a page from its feature.
- `src/features/<name>/` holds everything about one part of the product: its pages, components, `api.ts` (the calls),
  `mock.ts` (the demo backend), `types.ts` and `rules.ts`. Other parts import it only through its `index.ts`.
- `src/shared/` holds what every feature uses (the two designs, buttons and fields, languages, the API helpers). It never
  imports a feature.
- `src/mock/` holds the demo database and its starting data (`seed.ts`).
