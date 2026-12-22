---
title: Show the calculated distance to each store on its card
component: website
status: scoping
---

## Context

Show the calculated distance to each store on its card.

## Requirements

- Add a store-card feature that replaces the bottom-right
  "5km Away" placeholder.
- Calculate the distance in kilometres from each store's
  location to the customer's location.
- Verify the value for two stores at different distances and
  after changing the customer location.
- Confirm the distance measure before implementation.

## Acceptance criteria

- Two stores at different known distances show the expected
  kilometre values using the agreed measure.
- Changing customer location recalculates the displayed values.

## Findings (verified in code, 2026-12-21)

- Customer coordinates: `web/src/redux/slices` `City` slice
  (`city.latitude` / `city.longitude`), already sent as required
  params on `getShop`, `getSellers`, etc.
- Store coordinates: `sellers.latitude` / `sellers.longitude`
  columns in `admin_panel`.
- Distance is already calculated server-side (Haversine, km,
  rounded to 2 dp) and already present in the API response as
  `seller.distance`, unhidden, in two places:
  - `admin_panel/app/Http/Controllers/API/Customer/ShopApiController.php:212-214`
    (homepage "popular stores" section -> `SellerSlider.jsx`)
  - `admin_panel/app/Http/Controllers/API/Customer/BasicApiController.php:764-766`
    (`/sellers` listing endpoint)
- Placeholder to replace: `web/src/components/shop-by-seller/Seller.jsx:62`
  (`t("store_distance_placeholder")` -> `"5km Away"` in `en.json`).
  Rendered by the non-compact card only, used by:
  - `SellerSlider.jsx` (homepage "Popular stores")
  - `/sellers` page via `SellerListingCard.jsx`, which currently
    has no distance line at all.
  - Compact variant (`RecentlyViewedStores.jsx`) never shows
    distance; out of scope.
- No backend change expected: this is a website-only change to
  render an already-provided field.

## Scope notes (confirmed with user, 2026-12-21)

- Distance measure: use the existing server-side Haversine
  distance (km) as-is. No backend change.
- Card scope: `web/src/components/shop-by-seller/Seller.jsx`
  only (replaces the literal "5km Away" placeholder). Does not
  touch `SellerListingCard.jsx` (`/sellers` page) or the compact
  variant used by `RecentlyViewedStores.jsx` — out of scope for
  this ticket.
- Fallback: if `seller.distance` is missing/null, hide the
  distance element entirely (render nothing in that slot).
- Display precision: round to 1 decimal place for display
  (backend sends 2 dp, e.g. 2.35 -> displayed as "2.4 km away").
- Component: `website` only, per findings above.
- Branch: `bn/feat/BB-8-show-store-distance-on-card` (initials
  `bn` = Brandon Nyakura, confirmed via git user in session
  context).
