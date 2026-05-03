# Frameworks and APIs

| Framework | Used for |
|---|---|
| **SwiftUI** | The whole UI |
| **StoreKit 2** | `Product`, `Product.PurchaseResult`, `VerificationResult`, `Transaction`, `Transaction.updates` |
| **Foundation** | Errors, async/await |

## API contract notes

- **`Product.products(for:)`**: takes an array of product IDs, returns `[Product]`. Empty result is NOT an error — you have to inspect the count yourself. Common cause of empty: the StoreKit Configuration isn't set in the scheme on a real device, OR the product IDs don't match what's in the `.storekit` file or App Store Connect.
- **`product.purchase()`**: returns a `Product.PurchaseResult` enum. Three meaningful cases: `.success(VerificationResult)`, `.userCancelled`, `.pending`. Always switch on all three; the `@unknown default` protects against future Apple additions.
- **`VerificationResult`**: every transaction is signed by Apple. Either `.verified` (signature is good) or `.unverified` (signature failed — possible tampering or test environment quirk). Treat `.unverified` as a hard failure unless you have a specific reason not to.
- **`transaction.finish()`**: tells StoreKit you're done with this transaction. For consumables (TipJar's case), call this AFTER recording the tip. For non-consumables, call after the entitlement is durably stored. Failure to finish means StoreKit will redeliver the transaction on next launch via `Transaction.updates`.
- **`Transaction.updates`**: an `AsyncSequence` that yields transactions arriving outside the main purchase flow — Ask-to-Buy approvals landing later, family-sharing purchases, restored purchases. Long-running listener required from app launch.

---

[← Home](Home)
