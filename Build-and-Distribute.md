# Build and Distribute

## Local debug build

1. Open `TipJar.xcodeproj` in Xcode.
2. **Critical:** Edit Scheme (⌘<) → Run → Options tab → **StoreKit Configuration** dropdown → pick `TipProducts.storekit`. Without this, products won't load.
3. Pick a destination (simulator OR real iPhone — both work for StoreKit Test).
4. ⌘R to build + run.
5. Tap a tip button. Apple's StoreKit purchase sheet appears, clearly labeled "Xcode" + "For testing purposes only. You will not be charged."
6. Tap Purchase. The "You're all set" confirmation appears. Tally increments. Thank-you banner shows in the app.

## Production submission (post-V1, when you're ready to ship)

1. Create the three IAP products in App Store Connect with the exact same product IDs as in `productIDs`: `com.Claudes-X26-Swift-Bible.TipJar.tip.{small,medium,large}`.
2. All three are **Consumable** (so users can tip more than once).
3. Set up tax/banking on the Agreements page (Apple needs this before any IAP can clear).
4. Submit each product for review (separate from app review, but they review together first time).
5. Submit the app for review. The first time, Apple reviews app + IAP products together. Subsequent app updates don't re-review the IAP products unless you change them.
6. The `.storekit` Configuration File continues to work for dev testing post-launch — production users hit real ASC, dev testers hit the local file via the scheme.

## Common archive failures

| Failure | Cause | Fix |
|---|---|---|
| "No such product ID" in production | App Store Connect product not approved yet, or product ID mismatch | Verify the IDs match exactly between code, `.storekit`, and ASC. Check ASC product status is "Ready for Sale" or "Approved." |
| StoreKit returns empty in dev mode | Scheme's StoreKit Configuration not set | Edit Scheme → Run → Options → StoreKit Configuration = `TipProducts.storekit`. |
| Xcode rejects `.storekit` file with `IDEStoreKitEditorConfigurationError 0` | Malformed JSON: `identifier` not a UUID, or `settings` has non-Apple keys | Use UUIDs for `identifier` and per-product `internalID`; keep `settings` as `{}`. |

---

[← Home](Home)
