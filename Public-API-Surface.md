# Public API Surface

## `TipStore` — properties

| Property | Type | Notes |
|---|---|---|
| `productIDs` | `[String]` (static) | The three product IDs. Must match the `productID` values in `TipProducts.storekit` AND the products you eventually register in App Store Connect. |
| `products` | `[Product]` | Loaded by `loadProducts()`, sorted by price ascending. Empty until the first load completes. |
| `purchasingProductID` | `String?` | Set to the active product's ID while a purchase is in flight; the UI uses this to show a per-button progress indicator. |
| `lastSuccessfulTipID` | `String?` | Set after a successful purchase so the UI can show the thank-you banner. |
| `totalTipsCount` | `Int` | Running session tally (resets each app launch). Increments on each successful purchase, including external transactions seen by the listener. |
| `lastError` | `String?` | Surface for any user-facing error message. The UI binds an alert to this; setting it shows the alert, OK clears it. |
| `didFinishInitialLoad` | `Bool` | True after `loadProducts()` completes for the first time, regardless of outcome. Lets the UI distinguish "still loading" (spinner) from "loaded but empty" (diagnostic empty-state with Retry). |

## `TipStore` — methods

| Method | Notes |
|---|---|
| `start() async` | Called once at launch from the App's `.task`. Starts the transaction listener AND loads products. |
| `loadProducts() async` | Calls `Product.products(for: productIDs)`, sorts by price, sets `didFinishInitialLoad = true`. If the array comes back empty, sets a diagnostic `lastError` message so the user sees a useful explanation. |
| `tip(_ product: Product) async` | The purchase entry point. Sets `purchasingProductID`, calls `product.purchase()`, switches on the result. On `.success`: verifies the signed JWS, finishes the (consumable) transaction, sets `lastSuccessfulTipID` + bumps the tally. On `.userCancelled`: silent. On `.pending`: sets a "tip is pending approval" diagnostic. On error: sets `lastError`. |
| `listenForTransactions()` (private) | Detached `Task` that loops over `Transaction.updates`. Catches Ask-to-Buy approvals, family-sharing-purchase propagation, and any other out-of-band transaction. Verifies and finishes each. |
| `checkVerified<T>(_:)` (private) | Unwraps a `VerificationResult`, throws `StoreError.unverifiedTransaction` on `.unverified`. App Store-signed JWS verification is what makes StoreKit 2 trustworthy compared to StoreKit 1's receipt-validation dance. |

---

[← Home](Home)
