# Progress

Work done on Bantu Basket on top of the stock eMarket v4.0.0 template,
taken from git history (`origin/dev` and open branches) at 2026-11-28.
Re-check with `git log` and `git branch -a` inside each repo before
relying on it. Branch ahead-counts are relative to `origin/dev`.

## Merged into `dev` (live on staging backend / website)

### Infrastructure (admin_panel)
- CI on PRs and pushes to `dev` and `main`; staging deploy to
  Hostinger on push to `dev` after CI passes (2026-10-28 to 11-04).
  Details: `admin_panel/docs/deployment.md`, `admin_panel/changes/`.
- Hostinger layout: app outside `public_html`, health-check
  endpoint, version file seeding. The older `hostinger` deployment
  pipeline was retired on 2026-11-10 in favour of the `dev` one.
- Panel assets are versioned so a deploy is picked up without a
  cache clear.

### Country filter (admin_panel, website, customer app)
- Country = the store's country of origin (`sellers.country_id`),
  not where it delivers. Delivery stays city and zone based.
- Admin switch `country_filter_enabled` (Store Settings, default
  off). Logic in `app/Services/StoreCountrySync.php`. Stores
  without a country are hidden while the switch is on.
- Seller form has a country field; registration accepts it;
  `sellers:check-countries` runs daily at 03:00.
- Website: first-visit country picker, header country switch
  (hidden while the switch is off), Shop by Country opens that
  country's stores, shop feed cache key includes the country.
- Search widens to all countries when the chosen country has no
  matches. Countries-of-origin listing ignores the shopper's choice.

### Storefront features
- Typo-tolerant search: `GET /customer/search/suggest`,
  did-you-mean, automatic query correction (website search box).
- Store ratings and a promotion badge on store cards; customers
  rate a store from the order page (`seller_ratings`,
  `seller_rating/add`, `seller_rating/mine`).
- Homepage "Shop by Seller": most popular stores first, countries
  mixed evenly. Sellers listing accepts an explicit `country_id`.
- Configurable hero banner in Web Settings, with a clickable button.
- Offers: new "Stores list" banner type that opens the sellers page.
- Recently viewed products (guests included) and recently viewed
  stores on the home page.
- Dark mode polish. The `bantu-ui` design was ported to the
  website (top bar, store cards, country pills, stores band,
  footer).
- Delivery-area guardrails: country restriction for address
  search, default city for the apps, and a location dialog that
  explains why an address is refused.

### Backend fixes
- Order emails redesigned in the Bantu Basket style; stores manage
  the emails their customers receive; a switched-off customer
  email no longer silences store and admin emails; status names
  fall back to a built-in list when the table is empty.
- Orders API falls back to `en` when no language is bound.
- `uploads:recover` restores missing uploaded files; an admin
  endpoint and bulk script replace a record's image.
- Restored `products/sellers.fssai_lic_no` where the column was
  missing.
- Website Vercel build no longer crashes when
  `NEXT_PUBLIC_API_URL` is unset.

## In flight (open branches, not in `dev`)

| Repo | Branch | Ahead | What |
|---|---|---|---|
| admin_panel | `jk/store-recommendations` | 8 | Store recommendation system (see below) |
| admin_panel | `jk/routes-api-distance` | 0 (uncommitted) | Routes API for delivery distance; see `tasks/2026-11-30-routes-api-distance.md`; checked out |
| admin_panel | `jk/email-design` | 3 | Email design work |
| admin_panel | `jk/admin-create-modal` | 3 | Admin "Add ..." routes close their modal |
| admin_panel | `bn/add-country-to-seller`, `bn/ci-pipelines`, `bn/system-update-4.0.1` | 5, 1, 1 | Earlier `bn` work; check whether superseded |
| website | `jk/store-recommendations` | 2 | Recommendation sections and events |
| website | `jk/popular-stores-view-all` | 2 | "View all" always opens the stores page; checked out here |
| website | `jk/hero-banner`, `jk/header-profile-menu`, `jk/country-from-city`, `jk/ci-pipelines` | 1, 1, 1, 2 | check whether superseded; `country-from-city` looks replaced by the origin-country design (commit "Country is the store's country of origin, not derived from its city") |
| eMarket_customer | `jk/place-order-guard` | 0 (uncommitted) | Place Order blocked when checkout charges did not load; see `tasks/2026-11-30-place-order-guard.md`; checked out, carries an uncommitted `hostUrl` test edit |
| eMarket_customer | `jk/store-recommendations` | 1 | Home store sections, visitor id, event hooks (14 files); checked out |
| eMarket_customer | `jk/delivery-area-guardrails`, `jk/offer-stores-link`, `jk/fix-case-sensitive-imports`, `jk/ci-pipelines` | 1 each | Not in `dev` |
| eMarket_partner | `jk/delivery-area-guardrails`, `jk/ci-pipelines` | 1 each | Not in `dev`; `main` is checked out with an uncommitted change to `lib/helper/utils/constant.dart` |

Note: the customer app's `origin/dev` has only the initial commit,
so all customer-app work is on the branches above.

### Store recommendation system (2026-10-21)
- Backend (`jk/store-recommendations`): table
  `store_recommendation_events` (append-only; events
  `store_viewed` 2, `product_viewed` 1, `store_favourited` 4,
  `added_to_cart` 5, `order_completed` 10), nine `settings` rows
  (`store_recommendation_enabled`, `_half_life_days` 30,
  `_retention_days` 180, `_min_stores` 3, `_max_distance_km` 25,
  weights `_w_affinity` 45, `_w_proximity` 20, `_w_popularity` 20,
  `_w_quality` 15), a nightly purge command, services
  `EventRecorder` and `StoreRecommendationService`, controller
  `StoreRecommendationApiController`, an admin Store Settings tab,
  and PHPUnit tests.
- Anonymous visitors use a `visitor_id` (website cookie or app
  preference); rows are linked to `user_id` after login.
- Schema detail: `store_recommendation_schema_update.json` at the
  workspace root.
- Customer app and website consume it on their own branches. The
  feature is not live until all three repos merge: merge backend
  first, then clients.

## Customer app local changes (`app_change_log/customer_app.txt`)
A `git diff --name-status` listing of the customer app's
customisation versus the template: new `TESTING.md` and
`analysis_options.yaml`, Android icon and style resources, SVG
icons moved under `assets/svg/icons/`, template backgrounds and
logos removed, `assets/en.json` changed. Use it to see what was
changed from the stock app, not as a to-do list.

## Known open items
- Both Flutter apps still need `hostUrl` set to the Bantu Basket
  backend before release (customer is on the template demo).
- Partner app `useMockProducts = true` (see `systemPatterns.md`).
- Website Maps key on Vercel and the legacy Places API on the
  admin key (see `vendorDocs.md`).
- Code-level bugs from `ARCHITECTURE.md` section 10; re-verify.
- Android Gradle Plugin 8.11.1 in the customer app is flagged by
  Flutter as soon-to-be-unsupported (>= 9.0.1 wanted).
