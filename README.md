# INK — Premium Garments Storefront

A production-ready, accessible, SEO-optimized storefront for INK, built with Next.js 14 (App Router), React, TypeScript, Tailwind CSS, and Framer Motion.

## Design system

- **Palette**: Ink Black `#0B0B0C`, Charcoal `#171718`, Paper `#FBFAF7`, Off-white `#F7F5F0`, Gold `#C9A24B` (light `#E4C77A`, deep `#8C6D1F`).
- **Type**: Fraunces (display serif) for headings, Inter (body) for UI text, IBM Plex Mono for prices/SKUs.
- **Signature motif**: the "gold thread" — a hairline gold rule that draws itself under section headings and nav links (`src/components/ui/GoldThread.tsx`), echoing a stitched seam.
- **Dark/light mode**: `next-themes`, class-based, respects `prefers-color-scheme`, togglable in the nav.

## Getting started

\`\`\`bash
npm install
cp .env.example .env.local   # fill in real values, never commit this file
npm run dev
\`\`\`

Open http://localhost:3000.

## Folder structure

\`\`\`
src/
  app/                  # Next.js App Router pages & API routes
    men/formal, men/casual, babies, accessories/
    products/[slug]/
    cart/, wishlist/, checkout/, login/, register/, profile/
    contact/, about/, search/
    api/contact, api/newsletter, api/assistant
  components/
    layout/             # Navbar, Footer, ThemeToggle, Providers
    home/                # Hero, FeaturedCollections, Newsletter
    product/             # ProductCard, ProductGrid, Filters, CategoryListing
    cart/                # CartDrawer
    ui/                  # Button, Input, GoldThread
  context/               # CartContext, WishlistContext (client state)
  lib/                   # data.ts (catalog), validation.ts (zod), sanitize.ts, utils.ts
  types/                 # shared TypeScript types
middleware.ts            # CORS allowlist + rate limiting for /api/*
next.config.js           # security headers, image optimization
CLAUDE.md                # mandatory security & architecture rules
\`\`\`

## Accessibility (WCAG 2.1 AA)

- Semantic landmarks, skip-to-content link, visible focus rings (`:focus-visible`) everywhere.
- All interactive controls have accessible names (`aria-label`) and correct roles (`role="dialog"`, `role="radiogroup"`, `aria-pressed`, `aria-live` for async status).
- Color contrast checked against both the black-on-gold and gold-on-black combinations.
- `prefers-reduced-motion` is respected globally in `globals.css`.
- Images always carry descriptive `alt` text; decorative elements use `aria-hidden`.

## Performance

- `next/image` throughout, with `sizes` tuned per breakpoint, `loading="lazy"` on below-the-fold images, and `priority` only on the hero/first row.
- Route-level code splitting via the App Router; client components are scoped narrowly (e.g. `AddToCartForm`, not the whole product page).
- Static params pre-generated for product detail pages (`generateStaticParams`).

## SEO

- Per-page `generateMetadata`/`export const metadata` with Open Graph and Twitter cards.
- `sitemap.ts` and `robots.ts` generate `/sitemap.xml` and `/robots.txt` dynamically from the catalog.
- JSON-LD `Product` structured data on product detail pages.

## Security

See `CLAUDE.md` for the full mandatory rule set (secrets, rate limiting, validation, auth, CORS, headers, file uploads, error handling, dependency auditing, XSS, deployment checklist, AI/LLM security). Key implementation points:

- `middleware.ts` — CORS allowlist + per-IP rate limiting for all API routes.
- `next.config.js` — CSP and full security header set.
- `src/lib/validation.ts` — single source of truth zod schemas for every form.
- `src/lib/sanitize.ts` — DOMPurify-based sanitization for any user- or LLM-generated content.
- `src/app/api/assistant/route.ts` — reference implementation of AI/LLM security controls (backend-only key, prompt-injection defense, token limits, usage logging, output sanitization).

## Notes on scope

This is a frontend-complete storefront with realistic, security-conscious API route stubs. Wiring to a real database, payment provider (e.g. Stripe Elements for PCI-compliant card capture), and session/auth backend is intentionally left as clearly marked integration points (see comments in `checkout/page.tsx`, `login/page.tsx`, `register/page.tsx`, `profile/page.tsx`) so the security posture is explicit at every boundary rather than simulated.
