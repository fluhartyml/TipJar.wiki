# Quick Reference

**When something breaks, check these first:**

1. **Loading spinner stuck forever?** The empty-state diagnostic message tells you what's wrong; the most common cause is the StoreKit Configuration not being set in the scheme.
2. **Three tip buttons not appearing?** Same root cause — `Product.products(for:)` returned empty. Check Edit Scheme → Run → Options → StoreKit Configuration is set to `TipProducts.storekit`.
3. **Xcode error `IDEStoreKitEditorConfigurationError 0` when opening the `.storekit` file?** Means the file's JSON has a structural issue Xcode can't parse. Most likely: `identifier` field is a friendly name instead of a UUID, or `settings` block has non-Apple keys.
4. **Real-device test runs but silently completes purchase with no Face ID prompt or sound?** That's correct StoreKit Test behavior — the test environment skips the auth ceremony for fast dev iteration. Production (real App Store) will require Face ID + play the standard chime.

---

[← Home](Home)
