# Vendor Documentation Map

Base: https://marketplace.wrteam.in/docs/emarket/docs

Check the relevant page before proposing a fix or implementation.
The docs describe the stock eMarket template; this project is
customised. Summarised from a read of the pages in November 2026;
re-open the page for exact wording. If code and docs disagree,
report both.

## Where to look

| Topic | Page (append to base) |
|---|---|
| Install the backend | `/admin-panel/server-requirements/`, `/server-setup/`, `/localhost-setup/`, `/php-ini-settings/` |
| Store Settings tabs | `/admin-panel/store-settings/` |
| Modules | `/admin-panel/modules/` |
| Firebase in the panel | `/admin-panel/firebase-settings/` |
| Google Maps keys and APIs | `/admin-panel/map-api-key-settings/` |
| Payment gateways | `/admin-panel/payment-gateway/` |
| Other admin pages (not read yet) | `/admin-panel/` time-slots, email-settings, login-settings, twilio-settings, cart-reminder, app-settings, deeplink-settings, gemini-config, selfpickup-setting, theme-settings |
| Website setup | `/website/installation/`, `/setup-env-variables/`, `/firebase-setup/`, `/run-website/`, `/deploy-website-without-seo/` |
| Customer app | `/flutter-app/installation/`, `/server-api-config/`, `/firebase-integration/`, `/map-location-services/` |
| Partner app | `/flutter-partner-app/installation/`, `/server-api-config/` (Firebase and maps pages not read yet) |
| Updating the system | `/faq/intro/` |
| Version compatibility | `/changelog/version-compatibility/` (not read yet) |

Support contact per the docs: support@wrteam.in.

## Community source: CodeCanyon comments

https://codecanyon.net/item/egrocer-online-grocery-store-ecommerce-marketplace-flutter-full-app-with-admin-panel/41423150/comments

The item is the template's earlier name, eGrocer. Search it for the
same symptom after reading the docs. Treat it as a lead, not a
source of truth: comments are unverified, may refer to other versions,
and may suggest changes to files this project has customised. Verify
against code and the docs before applying anything, and record
anything that proves useful in `Symptom to documented cause` below
with the comment date.


## Docs vs this codebase (verified)

| Topic | Docs say | Code shows | Use |
|---|---|---|---|
| Customer app server URL file | `lib/core/constants/constant.dart` | `eMarket_customer/lib/helper/utils/constant.dart` | code |
| Partner app server URL file | `lib/helper/utils/constant.dart` | same path | both agree |
| Website build and deploy | `npm run export`, upload `out/` | `next build` with standalone output, `npm start` on port 8001, hosted on Vercel | code |
| Scheduler | not mentioned | `Kernel.php` needs `schedule:run` cron every minute | code |
| Admin PHP | >= 7.4 | composer allows `^7.3\|^8.0`, CI uses 8.3 | code and CI |
| Admin build | standard | development build only; production build breaks | `admin_panel/docs/deployment.md` |
| ARCHITECTURE.md says both apps point at the template demo | n/a | partner `hostUrl` is the Hostinger backend; customer `hostUrl` is still the demo | code |
| ARCHITECTURE.md says PHP 8.2 and Passport | n/a | CI uses PHP 8.3; Passport is correct for the auth guards | code and CI |
| DATABASE_SCHEMA_ENTITIES.md says Sanctum tokens, 122 migrations | n/a | guards use `passport`; 132 migration files | code |
| ARCHITECTURE.md hosting table lists a single Hostinger deployment | n/a | `hostinger` pipeline retired 2026-11-10; deploy is from `dev` | `admin_panel/docs/deployment.md` |

## Docs inconsistencies to be aware of

- PHP ini values are given twice with different numbers
  (512M/128M/300s vs 500M/200M/3000s). Do not quote either as
  authoritative; check the real host.
- The "Configure eMarket" page lists generic Redis and production
  `.env` values without saying eMarket requires them. Treat as
  unverified.
- The Delivery Charges Refundable path is written as
  "Settings -> Store Settings -> Other Settings" on one line and
  "System -> Store Settings" elsewhere. The panel menu is the
  reference.
- The partner app page says it has its own Kotlin and AGP
  versions but lists only the customer app values.

## Symptom to documented cause

| Symptom | Documented check |
|---|---|
| "Could not connect to the database" in installer | remove `symlink` from `disable_functions`; check DB credentials |
| Storage link error | delete `public/storage`, rerun `php artisan storage:link` |
| Composer memory error | `COMPOSER_MEMORY_LIMIT=-1 composer install` |
| Permission errors | `chmod -R 775 storage bootstrap/cache` |
| Panel will not open after update | `composer install --no-dev --optimize-autoloader`, or replace `vendor/`; then open `/migration` |
| Menu icons missing after 4.0.3 update | extract `webfonts.zip` into `public/assets/vendors/fontawesome` |
| Map grey in app | app Maps key, Maps SDK not enabled, or billing missing |
| Place search empty | admin Place API key (server key) |
| Orders blocked or delivery distance fails | Routes API quota or key (server key) |
| Phone OTP or push not working | one Firebase project for all clients; Blaze plan; SHA-1/SHA-256 added; service-account JSON uploaded in the panel |
| App stops working entirely | Store Settings -> App Setting may have the app disabled |
| Website env change has no effect | restart dev server; on Vercel, redeploy (values are inlined at build) |
| "Not delivering on selected address" at checkout while the address is valid | Backend calls Google Distance Matrix (deprecated) with the Place Api key (`apiKey` setting); docs say Routes API on that key. Real error is hidden by `CartApiController` (found 2026-11-28, unconfirmed). Fix in progress on `jk/routes-api-distance` (Routes API); errors now logged to `laravel.log` |
| Cashfree order stays pending | webhook must use the Notification URL from the Cashfree card; re-add for production |

## Required Google APIs (per docs)

- Browser Map API key: Maps JavaScript API, Geocoding API.
- Server Place API key: Places API (New), Geocoding API, Routes API.
- Web key also lists the Firebase-related APIs (Identity Toolkit,
  Token Service, FCM Registration and others); see the page for
  the full list.
- Restrict keys (HTTP referrer for browser, server IP for server)
  and set quotas and billing alerts.
- Notes from earlier project work: the admin city page needs the
  legacy Places API on the key, and the website's Maps key on
  Vercel needs a real value for the delivery-location popup. Re-test
  both against this list.

## Store Settings tabs (per docs)

Store Setting, Address Setting, Other Setting, Delivery Boy
Setting, App Setting, Frontend Home Setting, SMTP Mail Setting,
Third Party API Credentials, Seller Setting, Login Setting, Cart
Setting, Refer & Earn Setting. Keep Demo Mode off in production.
At least one module must stay enabled.

## CodeCanyon comment search log

2026-11-30, comment pages 1 to 15 of 29 (the newest ones), searched for the
Distance Matrix / Routes API / "not delivering" checkout problem:
- No comment mentions Distance Matrix, Routes API, REQUEST_DENIED, "Found one
  or more items in order is not available" or a R0 checkout total. No vendor
  statement says which version moved to Routes API. Pages 16 to 29 are unread.
- "Not delivering on selected address" threads exist (comment ids 31663791,
  30973203). The vendor fixed the demo server or redirected to Skype; no patch
  or cause was given. Treat as no answer.
- Google key threads (ids 31423742, 31415615, 31646892) say: add the key under
  Store Settings / Google Place Apis, enable the required APIs, attach billing,
  follow the Map API Key Settings doc. Matches the docs; nothing new.
- Dates on the page are relative ("over 1 year ago"), so they are not recorded.

