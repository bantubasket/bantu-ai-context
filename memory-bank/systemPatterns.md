# System Patterns

How the web, mobile and admin parts work together, and the patterns
to follow. Verify against code before use.

## One backend, four clients

| Client | Who uses it | Auth guard | Talks to |
|---|---|---|---|
| Admin SPA (`admin_panel/resources/js`) | Super Admin, Admin, Seller, Delivery boy | `api` (table `admins`) | `routes/api.php` |
| Partner app (`eMarket_partner`) | Seller, Delivery boy | `api` | `routes/api.php` (seller and delivery_boy groups) |
| Website (`website`) | Customer | `api-customers` (table `users`) | `routes/customer.php` under `/customer/...` |
| Customer app (`eMarket_customer`) | Customer | `api-customers` | `routes/customer.php` |

- Laravel Passport issues bearer tokens (both guards use the
  `passport` driver in `config/auth.php`; `DATABASE_SCHEMA_ENTITIES.md`
  says Sanctum, which is stale even though `laravel/sanctum` is still
  in `composer.json`). Roles: Super Admin 1,
  Admin 2, Seller 3, Delivery Boy 4 (Spatie Permission).
- Seller and driver accounts are created by self-registration
  with status `registered`; a Super Admin must approve them
  before login works.

## Request and response contract

- Headers: bearer token, `X-Module-Id` (scopes catalogue to
  Grocery, Pharmacy or Ecommerce), `Content-Language`
  (selects the `*_translations` row).
- Response envelope: `{status: 1|0, message, total, data}`.
  `status` 0 is a handled error; clients branch on it.
- Validation failures return `{status: 0, message}`.
- Multi-table writes run in `DB::transaction()`.
- Uploaded files are stored in `storage/app/public/<folder>`
  and served at `/storage/<folder>/<file>`.

## Admin settings drive the clients

- Store configuration lives in the `settings` table
  (`variable`/`value`), edited in the panel under System -> Store
  Settings. `/customer/settings` returns a base64-encoded JSON
  of the public subset to the website and the customer app.
- Settings that change client behaviour: currency, country code,
  default city, map provider, login method switches, app
  enable/disable switches, homepage section switches, one-seller
  cart, minimum order, cart reminder timings, referral rules.
- A new client-visible option follows this path: add the setting
  key, expose it in the settings response, read it in each client.
- The website bakes `NEXT_PUBLIC_*` values in at build time, so
  changing them needs a redeploy. Admin-editable values must
  not be moved into those variables.

## Country filter

- A store's country (`sellers.country_id`) is its country of
  origin, the country whose products it sells. It is not where it
  delivers; delivery is the city and zone.
- Admin switch `country_filter_enabled` (setting, default off;
  `app/Services/StoreCountrySync.php`). When on, shoppers who chose
  a country see only stores of that origin; stores without a
  country are hidden.
- The setting is returned to clients (`/customer/settings` and the
  country preference endpoint). Clients must hide the country
  switch and picker while it is off.
- The shop feed cache key includes the shopper's country. Search
  falls back to all countries when the chosen one has no matches.

## Store recommendations and ratings

- Store recommendations (branch `jk/store-recommendations`, not
  yet in `dev`): clients send interaction events keyed by
  `visitor_id` (anonymous) or `user_id`; the backend scores stores
  by affinity, proximity, popularity and quality using weights
  from `settings`. Details in `progress.md`.
- Store ratings: public summary and list via `seller_ratings`;
  signed-in customers add and read their own via `seller_rating/add`
  and `seller_rating/mine`.
- Search: `GET /customer/search/suggest` returns typo-tolerant
  suggestions across products, categories and stores.

## Product visibility (why the storefront can be empty)

1. A request carries latitude and longitude.
2. The backend finds cities whose delivery zone contains the
   point, then active sellers assigned to them, then approved
   active products in the requested module and category.
3. The website gets coordinates from Default City in Store
   Settings or from the delivery-location popup. With neither,
   nothing is requested.
4. The homepage comes from `/customer/shop`: sliders, offers,
   Featured Sections and the optional category, brand, seller and
   country strips (Frontend Home Setting switches).

An empty homepage is usually configuration (city zone, sections,
seller approval, module), not a client bug. Check these first.

## Order flow across components

1. Customer app or website calls `POST /customer/orders`.
2. Backend validates, checks stock per variant, writes order,
   items, stock and transaction in one transaction, clears the cart.
3. COD and wallet orders start `Received`. Gateway orders start
   `Payment Pending` until the gateway callback or webhook
   confirms payment.
4. Seller (panel or partner app) and admin move the order
   forward; admin assigns a delivery boy; the driver (panel or
   partner app) completes delivery.
5. On `Delivered` the backend credits seller, admin and driver
   ledgers. COD cash is tracked until the driver settles.
6. Push (FCM), email (SMTP) and SMS fire from the backend.

A status or payment change in one client is visible in all the
others only through the backend. Never keep order state in a client.

## Scheduled and background work

`admin_panel/app/Console/Kernel.php` runs every minute
`cart:notification`, `queue:work --once` and
`popup:update-status`, and daily at 03:00
`sellers:check-countries`. Hosting must run
`php artisan schedule:run` from cron. The vendor docs do not
mention this; it comes from the code.

## Patterns per component

- Admin SPA: Vue 2 + Vue Router, one Blade page. Routes under
  `/seller/...` and `/delivery_boy/...` serve the vendor panels.
  Always build with `npm run dev`.
- Website: pages router, Redux slices (user, cart, city,
  setting, shop, module, address, checkout, favourites, language,
  theme, filters), Axios in `src/api`.
- Customer app: Provider and Bloc/Cubit, Dio, Firebase Auth and
  Messaging, Maps, Stripe, Razorpay, web views for other gateways.
- Partner app: Provider, one app with seller and driver routing
  after login.

## Known gotchas (verified in code)

- `eMarket_partner/lib/provider/productListProvider.dart` sets
  `const bool useMockProducts = true`. While true, the partner app
  shows mock data in some screens (product list, dashboard for
  drivers, driver return requests) and suppresses the automatic
  logout on 401. Before debugging "missing data" in the partner
  app, check this flag.
- The customer app `hostUrl` still points at the template
  vendor's demo server; the partner app `hostUrl` points at the
  Bantu Basket Hostinger backend. Confirm both before testing
  cross-app flows.
- ARCHITECTURE.md section 10 lists code-level bugs (seller
  registration does not force a password, registration accepts
  non-existent city and category IDs, driver form duplicates the
  license and ID uploads). Re-verify before fixing; they were
  recorded in October 2026.

## Verification backlog

- Confirm which Vercel branch deploys the website.
- Confirm whether `dev` to `main` release PRs are the practice.
- Confirm whether the `hostinger` branch can be deleted (its pipeline was retired 2026-11-10).
