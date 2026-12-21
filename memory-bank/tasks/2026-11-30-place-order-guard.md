# Place Order guard in the customer app (2026-11-30)

## Summary and reason
When the checkout charges call (`GET /customer/cart?is_checkout=1`) failed,
the bill stayed at R0.00 and Place Order still went through, sending
`product_variant_id: 0, quantity: 0, total: 0.0`. The server answered "Found
one or more items in order is not available for order", which hid the real
problem (the delivery check, see `2026-11-30-routes-api-distance.md`).

## Components and repos
- `eMarket_customer` only, branch `jk/place-order-guard` (from local
  `origin/dev`).

## Changed files
- `lib/features/checkout/cubits/checkout_state.dart`: new `hasCharges`
  getter (`deliveryChargeData != null`).
- `lib/features/checkout/screens/checkout_screen.dart`: `_placeOrder` now
  retries the charges call once when they never loaded. If it still fails it
  shows the server's own message (without the `Exception: ` prefix, or the
  generic "something went wrong" label) and does not place the order. If the
  retry succeeds it continues with the fresh data.
- `test/features/checkout/cubits/checkout_cubit_test.dart`: two tests for
  `hasCharges`.

## Validation
- `flutter analyze lib/features/checkout test/features/checkout`: no issues.
- `flutter test test/features/checkout/cubits/checkout_cubit_test.dart`: 12
  tests pass.
- Not run: the full test suite, and a manual check on the phone with a
  failing charges call and with a working one.

## Follow-up risks and manual QA
- The screen still shows R0.00 when charges fail on load; only Place Order is
  guarded. Showing the failure on the bill card is a separate UI change.
- The guard sits after the address checks, so a missing or undeliverable
  address still gets its own message first.
- The working tree also carries an uncommitted edit to
  `lib/helper/utils/constant.dart` (`hostUrl` and `websiteUrl` pointed at the
  Bantu Basket backend and Vercel site). It is for local testing and is not
  part of this fix; do not commit it with this change.
