# Routes API for delivery distance (2026-11-30)

## Summary and reason
Checkout on the customer app showed a R0 bill and "Sorry, We are not
delivering on selected address" for a valid address, then "Found one or more
items in order is not available for order" on Place Order. The charges call
(`GET /customer/cart?is_checkout=1`) failed on the server. The backend
computed delivery distance with the deprecated Google Distance Matrix API
(`GoogleMaps.php`), while the vendor docs list Routes API for the Place API
key. Root cause not yet confirmed against Google's live reply; see Follow-up.

## Components and repos
- `admin_panel` only, branch `jk/routes-api-distance` (from local `origin/dev`).
- Customer and partner apps, and the website, need no change.

## Changed files
- `app/Helpers/GoogleMaps.php`: `findGoogleMapDistance` now POSTs to
  `routes.googleapis.com/distanceMatrix/v2:computeRouteMatrix` (travel mode
  DRIVE, traffic unaware) with `X-Goog-Api-Key` and a field mask, using the
  `apiKey` setting (the Place Api key). The result keeps the old Distance
  Matrix shape, so `CommonHelper::getDeliveryCharge` is unchanged. Google
  errors are logged (`storage/logs/laravel.log`) and returned with their
  message; the customer-facing text in `CartApiController` is still generic.
- `tests/Feature/GoogleMapsRoutesTest.php`: 7 tests with `Http::fake`.

## Validation
- `php -l` on `GoogleMaps.php`: pass.
- `php vendor/bin/phpunit tests/Feature/GoogleMapsRoutesTest.php`: 7 tests,
  17 assertions, pass (PHP 8.2.33, no database needed).
- Not run: the full PHPUnit suite (needs MySQL), a live call to Google, and
  an end-to-end checkout on the phone.

## Follow-up risks and manual QA
- Routes API must be enabled on the Place Api key's project, with billing,
  and the key's IP and API restrictions must allow it (docs: Places API (New),
  Geocoding API, Routes API).
- After deploying to staging, retry checkout on the phone: the bill should
  show real amounts. If it still fails, read `storage/logs/laravel.log` for
  the "Routes API error" line.
- The customer app still lets Place Order proceed when the charges call
  failed (sends variant 0). Separate app fix, not done.
- Pre-existing, not changed: `CommonHelper::getAllDeliveryCharge` returns
  inside its seller loop, so a cart with several sellers prices only the first.
- `OrderApiController` (~line 407) calls the same helper at order time, so it
  benefits from this change.
- Branch base: `git fetch` failed ("Repository not found", needs GitHub
  credentials), so the base is the last fetched `origin/dev` (537ae73).
