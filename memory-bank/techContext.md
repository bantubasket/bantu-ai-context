# Tech Context

## Application and tooling

| Component | Stack | Build and check commands |
|---|---|---|
| `admin_panel` | Laravel 8.75, Passport 10, Spatie Permission 3, MySQL; `composer.json` allows PHP `^7.3\|^8.0`; CI uses PHP 8.3 and MySQL 8 | `composer install`, `php artisan migrate`, `php artisan test`, `npm run dev` |
| Admin SPA | Vue 2, Vue Router, Laravel Mix 6 | `npm run dev` (use this), `npm run watch`; `npm run prod` is known to cause runtime problems |
| `website` | Next.js 14.2, React 18, Tailwind, Redux Toolkit, redux-persist, Axios, Firebase JS SDK, Paystack inline | `npm run dev`, `npm run lint`, `npm run test` (vitest), `npm run build`; `npm start` serves the standalone build on port 8001 |
| `eMarket_customer` | Flutter (Dart `>=3.10.0 <4.0.0`), Provider, Bloc, Dio, Firebase, Stripe, Paystack | `flutter pub get`, `flutter analyze`, `flutter test` |
| `eMarket_partner` | Flutter (same Dart range), Provider, Dio, Firebase Messaging | same as customer app |
| `bantu-ui` | static HTML, Tailwind, mock JSON | open in browser |

- CI (`admin_panel/.github/workflows/ci.yml`): PRs to and pushes
  on `dev` and `main` run backend tests (PHP 8.3, MySQL 8) and a
  Node 20 Laravel Mix development build.
- The Flutter version pins in the vendor docs (Flutter 3.47.8,
  JDK 25, Kotlin 2.4.0, AGP 9.1.0, Gradle 9.5.1) are for the stock
  eMarket 4.0.3 release. They have not been verified against this
  project's `android/` Gradle files. Check them before changing
  toolchains.
- The docs say Node 14+ for the website and panel; CI uses Node 20.

## Environments and URLs

- Backend and panels (staging, Hostinger):
  `https://purple-cormorant-835000.hostingersite.com`
- Website (Vercel): `https://bantu-market-website.vercel.app`
- Mobile apps: not published.

Backend deployment layout (from `admin_panel/docs/deployment.md`):
Laravel lives outside the webroot in `deployment/app`; only public
files and a generated front controller sit in `public_html`;
persistent `.env`, `storage`, Firebase config, logs and
`version.txt` live in `deployment/shared`. Composer is not run on
the host. Backups are one per UTC day. Migrations are not
reversed on rollback.

## Configuration surfaces

- Backend `.env`: database, app URL, debug, queue, install mode;
  `php artisan admin:sync` applies `ADMIN_EMAIL` and
  `ADMIN_PASSWORD` to the Super Admin.
- Admin panel Store Settings (database `settings` table): the
  main runtime configuration. See `vendorDocs.md` for tab names.
- Website `.env` (names only): `NEXT_PUBLIC_API_URL`,
  `NEXT_PUBLIC_API_SUBURL`, `NEXT_PUBLIC_BASE_URL`,
  `NEXT_PUBLIC_MAP_API`, `NEXT_PUBLIC_WEB_NAME`,
  `NEXT_PUBLIC_VERSION`, `NEXT_PUBLIC_COUNTRY_DROPDOWN`,
  `NEXT_PUBLIC_DEFAULT_COUNTRY_CODE`, `NEXT_PUBLIC_COUNTRY_DIAL_CODE`,
  `NEXT_PUBLIC_FIREBASE_*` (API key, auth domain, project ID,
  storage bucket, messaging sender ID, app ID, measurement ID, VAPID
  key), `NEXT_PUBLIC_DEMO_*`. Values are inlined at build time. Set
  them in the Vercel project; never commit real values.
- Mobile apps: `hostUrl` in `lib/helper/utils/constant.dart`,
  `google-services.json`, `GoogleService-Info.plist`, Android Maps
  key in `AndroidManifest.xml`, iOS Maps key in `AppDelegate.swift`.

## External services

- Firebase: phone OTP, Google and Apple sign-in, push. One project
  must back all four clients. Phone OTP needs the Blaze plan.
- Google Maps: separate keys for server (Place API key) and browser
  (Map API key); see `vendorDocs.md` for the required APIs. The
  Map Provider setting can switch to OpenStreetMap.
- SMTP: configured in Store Settings and read at send time.
- Payments: COD, wallet, Stripe, Razorpay, PayPal, PhonePe,
  Midtrans, Paystack, Cashfree (and DPO, PayTabs, bank transfer per
  the vendor docs). Credentials live in System -> Payment Methods.

## Verification backlog

- Actual local PHP, Node and Flutter versions in use.
- Whether the Vercel project builds with `next build` standalone
  or another command.
- Android Gradle and Kotlin versions in both Flutter apps.
- Whether production deployment will ever be enabled.
- Whether `php artisan schedule:run` cron is set up on Hostinger.

Do not infer runtime compatibility from the vendor docs alone.
Inspect manifests, lockfiles and pipeline configuration first.
