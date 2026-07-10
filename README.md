# Northstone

Marketing site for Northstone — a premium residential and commercial planning and permit-services studio. Architectural, granite-toned, restrained.

## Live site

**[luxbase.github.io/northstone](https://luxbase.github.io/northstone/)**

![screenshot](docs/screenshot.jpg)

## Stack

- Next.js 16 (App Router, static export) · React 19 · TypeScript
- Tailwind CSS v4
- Satoshi (self-hosted, `app/fonts/`)
- Web3Forms for the contact form (client-side access key)

## Develop

```bash
npm install
cp .env.example .env.local   # then paste your Web3Forms key (free at web3forms.com)
npm run dev      # http://localhost:3000
npm run build    # static export → out/
```

`.env*` files are gitignored; only `.env.example` is tracked. The Web3Forms key is a `NEXT_PUBLIC_` variable — it ships in the client bundle by design (Web3Forms keys are publishable).

## Structure

- `app/` — routes: `/`, `/services`, `/projects`, `/about`, `/contact`
- `components/` — shared UI (header, footer, floor-plan drawings, contour art)
- `lib/content.ts` — site copy, services, projects, and process data

Floor-plan drawings are stylised SVG excerpts — decorative, not the real construction documents; owner data is not shown.

## Deploy

Push to `main` triggers [.github/workflows/deploy.yml](.github/workflows/deploy.yml): static build (`NEXT_PUBLIC_BASE_PATH=/northstone`, Web3Forms key from repo secrets) → GitHub Pages.
