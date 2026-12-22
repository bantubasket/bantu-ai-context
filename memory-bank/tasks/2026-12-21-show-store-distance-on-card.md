---
title: Show the calculated distance to each store on its card
ticket: BB-8
status: implemented, not committed/pushed
---

## Summary and reason

Replaced the hard-coded "5km Away" placeholder on the website's
store card with the real distance from the customer to each
store, in kilometres, rounded to 1 decimal place. The backend
already computed this value (Haversine, km, 2 dp) and already
returned it as `seller.distance` in the homepage "popular
stores" section and the `/sellers` listing endpoint; this ticket
only needed the website to render it.

## Components and repos affected

- `website` (repo folder is actually named `web` in this
  workspace, not `website` as AGENTS.md/memory-bank describe;
  worth reconciling separately). No backend, admin panel, or
  app changes.

## Changed files

- `web/src/components/shop-by-seller/Seller.jsx`: added
  `distanceKm` derived from `seller.distance`; renders
  `{distanceKm.toFixed(1)} {t("km_away")}` in the slot that held
  the placeholder, or nothing if `seller.distance` is missing/
  null/NaN.
- `web/src/utils/en.json`: removed `store_distance_placeholder`
  ("5km Away"), added `km_away` ("km away"). No other locale
  file had the old key.

## Scope confirmed with user

- Distance measure: existing server-side Haversine km, as-is.
- Card scope: `Seller.jsx` only (the literal placeholder's only
  location). Did not touch `SellerListingCard.jsx` (`/sellers`
  page, no distance shown there today) or the compact variant
  used by `RecentlyViewedStores.jsx` (never shows distance) —
  both out of scope for this ticket.
- Fallback: hide the distance element entirely when
  `seller.distance` is missing.
- Display precision: 1 decimal place.

## Validation run and results

All in `web/` (repo folder name, serves as the `website`
component):
- `npm run lint`: passed. Only pre-existing warnings in
  unrelated files (react-hooks/exhaustive-deps, no-img-element);
  none in the changed files.
- `npm run test` (vitest): 68 tests passed, 4 files. No existing
  test file covers `Seller.jsx` specifically, so this change has
  no direct unit-test coverage.
- `npm run build`: compiled successfully, all 23 pages generated.
  The postbuild step regenerated `public/firebase-messaging-sw.js`
  and `public/sitemap.xml`; those were reverted with
  `git checkout --` since they are unrelated build artifacts.

## Follow-up risks and manual QA needed

- Not manually verified in a browser: could not start the dev
  server and visually confirm two stores at different known
  distances, or confirm the value recalculates after changing
  the customer's location — both are this ticket's stated
  acceptance criteria. Needs manual QA against the running site
  (home page "Popular stores" section) before this is called
  done.
- Depends on seller rows having real `latitude`/`longitude`
  values; a seller without them will simply show no distance
  (by design, per the agreed fallback), not an error.
- Branch `bn/feat/BB-8-show-store-distance-on-card` created from
  latest `origin/dev` in `web`. Not committed or pushed yet.
