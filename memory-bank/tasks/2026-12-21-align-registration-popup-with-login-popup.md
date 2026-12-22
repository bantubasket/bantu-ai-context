# BB-15: Align registration pop-up with login pop-up

## Summary and reason

The registration pop-up (`web/src/components/register/Register.jsx`)
used the older generic styling (CSS-variable-only classes, a plain
`DialogHeader`) while the login pop-up
(`web/src/components/login/Login.jsx`) already carries the revamped
Bantu Basket look (brand-colored inputs/buttons, gradient accent bar,
logo header, consistent spacing). Clicking "Register now" on the
login pop-up also left both dialogs open at once instead of
transitioning between them. BB-15 asks for visual parity between the
two and for a clean transition.

## Components and repos affected

- `website` repo (local folder `web/`, remote
  `bantubasket/bantu_market_website`) only. No backend, admin panel,
  or app changes — purely the Next.js customer website's presentation
  layer.

## Changed files

- `web/src/components/register/Register.jsx`: rewritten to use the
  same Dialog shell, typography, spacing, button and input styling as
  `Login.jsx` (including the OTP step reusing `react-otp-input` the
  same way Login does). All registration handlers (phone OTP flow,
  email flow, custom fields, friend code, profile image upload) are
  unchanged — only the JSX/markup and the OTP input wiring were
  touched (switched from a manual `handleOtpChange` event handler,
  which doesn't fit `OtpInput`'s `(value) => void` callback shape, to
  `onChange={setOtp}`, matching Login).
- `web/src/components/login/Login.jsx`: `handleShowRegister` now also
  calls `setShowLogin(false)` so the login pop-up closes when
  "Register now" is clicked; the shared style constants were moved out
  to the new util file (same values, no visual change to Login).
- `web/src/utils/authPopupStyles.js` (new): `INPUT_STYLE`,
  `LABEL_STYLE`, `PRIMARY_STYLE`, `OPTION_STYLE`, `LINK_STYLE` shared
  between the two pop-ups so they can't drift apart again.
- Register's "Sign in" link now calls a new `handleBackToLogin`
  (resets and closes the register form, then `setShowLogin(true)`) so
  it reopens the login pop-up instead of just toggling itself off with
  nothing else open.

## Validation run and results

All run from `web/` on branch
`bn/feat/BB-15-align-registration-popup-with-login-popup` (branched
from `origin/dev`):

- `npm run lint` — no new errors; same pre-existing warnings as before
  across the codebase (react-hooks/exhaustive-deps, one `<img>` vs
  `next/image` warning on Register's avatar preview, which was already
  present in the prior version).
- `npm run test` (vitest) — 68 passed, 0 failed. No existing suite
  specifically exercises Login/Register.
- `npm run build` — succeeds, including the postbuild sitemap/
  service-worker generation step (those generated files were reverted
  before committing since they're unrelated build output, not source).

Not run: no backend/API change, so `admin_panel` PHPUnit was not
re-run. No Flutter app change.

## Follow-up risks and manual QA needed

- Manual QA in a browser: open the login pop-up, click "Register now"
  (phone and email modes), confirm the login pop-up closes and the
  register pop-up opens with matching look; complete a registration
  end to end (phone OTP path and email path) to confirm the API calls
  and success/error toasts still behave as before; click "Sign in" on
  the register pop-up and confirm it reopens the login pop-up.
- Dark mode and RTL (`language?.type`) were carried over from Login's
  classes but not visually verified in a browser in this session.
- `NewUserModal.jsx` and `ForgetPasswordModal.jsx` still use the older
  styling and were intentionally left out of scope for BB-15 (ticket
  only covers the login/register pair); worth a follow-up ticket if
  visual consistency should extend there too.
- Not pushed to `origin` and no PR opened — only committed locally, per
  "ask before pushing/PR" workflow rules. Push and PR targeting `dev`
  need explicit confirmation.
