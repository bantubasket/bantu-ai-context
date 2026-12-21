# Repository Context

Bantu Basket (eMarket v4.0.0). The workspace root is a folder of
independent git repos. Run git inside each component. Paths are
relative to the workspace root. Verify against code before use.

## Components

| Folder | Repo (GitHub, `bantubasket/`) | Role | Stack |
|---|---|---|---|
| `admin_panel/` | `bantu_market_admin_panel` | REST API, database, admin/seller/delivery web panels | Laravel 8, Vue 2, Laravel Mix |
| `website/` | `bantu_market_website` | Customer website | Next.js 14 pages router, React 18, Redux Toolkit |
| `eMarket_customer/` | `bantu_market_customer` | Customer mobile app | Flutter |
| `eMarket_partner/` | `bantu_market` | Seller and delivery-boy mobile app | Flutter |
| `bantu-ui/` | `bantu-ui` | Static design prototype (HTML, Tailwind, mock JSON) | none |

Workspace-level files (not in any component repo):
`ARCHITECTURE.md` (overview, partly stale; see `vendorDocs.md`),
`DATABASE_SCHEMA_ENTITIES.md` (tables for customers, drivers,
vendors, admins, generated 2026-10-21), `entity_schemas.json` and
`schemas/*.json` (same data, machine-readable),
`store_recommendation_schema_update.json` (new table and settings
for the recommendation feature, not yet in `dev`),
`app_change_log/customer_app.txt` (customer app changes versus the
template), `Bantu_Basket_Platform_Architecture.pdf`. None of these
is in a git repo.

## How they connect

```
website ─┐
customer app ─┼─ HTTPS + JSON ─> admin_panel (Laravel) ─> MySQL
partner app ─┤                    │
admin SPA ───┘                    └─ Firebase, Google Maps, SMTP, SMS, payment gateways
```

Only `admin_panel` reads or writes the database.

## Important paths

### admin_panel
- `routes/api.php`: panel, seller and delivery-boy API.
- `routes/customer.php`: shopper API under `/customer/...`.
- `app/Http/Controllers/API/`: staff and vendor controllers.
- `app/Http/Controllers/API/Customer/`: shopper controllers.
- `app/Console/Kernel.php`: scheduled commands.
- `resources/js/`: Vue 2 SPA (all panels).
- `resources/views/welcome.blade.php`: single Blade page that boots the SPA.
- `database/migrations/`: 132 files at last count (the schema docs
  say 122, written 2026-10-21). `database/` also has seeders.
- `app/Services/`: domain logic such as `StoreCountrySync.php`
  (country filter); `StoreRecommendation/` exists on the
  `jk/store-recommendations` branch.
- `tests/Feature/`: PHPUnit tests.
- `docs/deployment.md`: CI and Hostinger staging deployment.
- `changes/`: dated change notes for infrastructure changes.
- `scripts/`: deploy, rollback and server-setup scripts.
- `.github/workflows/ci.yml`, `deploy.yml`.

### website
- `src/pages/`: routes. `src/api/apiRoutes.js`,
  `apiEndpoints.js`, `axiosMiddleware.js`: every backend call.
- `src/redux/`: state slices. `src/components/`: UI.
- `next.config.mjs`: image hosts derived from `NEXT_PUBLIC_API_URL`.
- `scripts/`: post-build generator and asset copy.
- `.env.example`: variable names (values are never documented here).

### eMarket_customer and eMarket_partner
- `lib/helper/utils/constant.dart`: `hostUrl` (backend address).
  Both apps use this path. The vendor docs name a different
  path for the customer app (see `vendorDocs.md`).
- `lib/provider/`, `lib/repositories/`, `lib/screens/`, `lib/models/`.
- Customer app also has `lib/cubits/` and `lib/features/`.
- `assets/en.json` and other language files.
- `android/`, `ios/`, `firebase.json`.
- `export_changes.sh`: copies files changed between two git refs.

## Environments

| Environment | Where | Deploys from |
|---|---|---|
| Backend staging | Hostinger shared hosting (`dev` GitHub Environment) | push to `dev` in `admin_panel`, after CI passes. The older `hostinger` pipeline was retired 2026-11-10 |
| Backend production | not deployed | production deploy is disabled |
| Website | Vercel | verify branch mapping in Vercel before relying on it |
| Mobile apps | not published | manual store builds |

Hosted URLs are in `techContext.md`. Do not hard-code them in new code.

## Working notes

- Decide the owning component before editing (see AGENTS.md,
  Architecture and scope).
- For any change that touches an API response, setting key or
  database column, grep all four clients for the field.
- Branch state: `dev` exists in every repo and is the PR target;
  feature branches use `jk/` and `bn/` prefixes. See `progress.md`
  for which branches are merged and which are still open.
