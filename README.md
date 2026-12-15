# Mbali Flour Works — Artisanal Bakery Marketplace (MVP)

A curated multi-vendor artisanal bakery marketplace and flagship storefront for **Mbali Flour Works**.

## Brand Palette
- **Flour Cream:** `#FAF5EE`
- **Dusty Rose:** `#D48C94`
- **Toasted Caramel:** `#C68B59`
- **Berry Plum:** `#7A3E48`
- **Deep Cocoa:** `#3B2621`

## Implemented MVP Workflows
- **Public Marketplace:** Scroll/interaction-triggered family hero animation (Precious & Mbali) with flour-sprinkle transition, Featured Bakes, 7 categories, combined search + category + seller + ZAR price filtering, sorting, product detail pages, and individual approved seller storefronts.
- **Customer Experience:** Registration, login, password reset flow, profile management, multi-seller basket grouped by baker, per-baker collection/delivery checkout (demonstration mode, no real card capture), and order history.
- **Seller Onboarding & Hub:** Separate seller registration with validated logo upload, admin-gated status workflow (`pending`, `approved`, `rejected`, `suspended`), product CRUD, storefront profile editor, and incoming orders.
- **Administrator Console:** Provisioned admin role (no public admin signup), seller application review queue with approve/reject/suspend confirmation dialogs, product moderation, customer directory, and live marketplace activity log.

## Local Preview
Open `index.html` via any local static server:
```bash
python3 -m http.server 8080
```
Then visit `http://localhost:8080`.

## Branching & Deployment (Netlify)
- `main` — Production branch connected to Netlify (`publish = "."` via `netlify.toml`).
- `develop` / `feat/*` — Feature branches for new pages, cake photography updates, and future backend/payment integration.
