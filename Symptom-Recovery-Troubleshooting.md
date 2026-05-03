# Symptom → Recovery Troubleshooting

## Symptom: Three tip buttons never appear; UI stuck on "Loading tip options…"

**Diagnostic:** The empty-state with diagnostic message (figure `TipJar-error-3-empty-state-with-retry.png`) replaces the spinner once `didFinishInitialLoad = true`. If you're still seeing the spinner, the load call hasn't returned yet.

**Most common cause:** StoreKit Configuration not set in scheme.

**Recovery:** Edit Scheme (⌘<) → Run → Options → StoreKit Configuration → `TipProducts.storekit`. Stop and re-run.

## Symptom: Empty state appears with diagnostic ("StoreKit returned no products")

**Diagnostic:** Products call completed but returned `[]`. The diagnostic message in the UI (figure `TipJar-error-3-empty-state-with-retry.png`) walks the user through the most common cause.

- **Cause 1:** Scheme StoreKit Configuration unset (most common). **Recovery:** See above.
- **Cause 2:** Product IDs don't match between code and `.storekit`. **Recovery:** `grep '"com.' TipStore.swift TipProducts.storekit` — the lists should be identical.
- **Cause 3:** `.storekit` file has a structural error so Xcode rejects it silently. **Diagnostic:** Tap the file in Xcode's file navigator. If you see `IDEStoreKitEditorConfigurationError 0`, the format is wrong. **Recovery:** Use UUIDs, empty `settings` block. See [Build and Distribute](Build-and-Distribute) archive failures table.
- **Cause 4:** Bundle ID mismatch (in production). **Recovery:** Verify `PRODUCT_BUNDLE_IDENTIFIER` in the .pbxproj matches what App Store Connect expects.

## Symptom: Apple's purchase sheet appears but tapping Purchase does nothing

**Cause:** Test environment quirk, or `product.purchase()` threw silently.

**Diagnostic:** Check Xcode's debug console for any printed error from the `catch` block in `tip(_:)`.

**Recovery:** Restart the simulator / app. If chronic, reset the StoreKit Test environment in Xcode (Debug → StoreKit → Manage Transactions → clear all).

## Symptom: Purchase succeeds but Face ID prompt never appears + no system "ding"

**Cause:** Correct StoreKit Test behavior. The test environment intentionally bypasses Face ID + system sounds for fast dev iteration. See [Decision Log](Decision-Log) — "Test vs Production differences."

**Recovery:** No action needed. In production (real App Store), users WILL get Face ID + the standard purchase chime.

## Symptom: Same purchase repeats unexpectedly on next launch

**Cause:** Transaction wasn't finished. StoreKit redelivers unfinished transactions via `Transaction.updates` on every launch.

**Diagnostic:** Check that `await transaction.finish()` is being called for every successful purchase in `tip(_:)` AND in the listener.

**Recovery:** Add the `finish()` call. For consumables (TipJar's case), finish immediately after recording the tip in your model.

## Symptom: Real-iPhone test failed but simulator worked — products empty on phone, fine on simulator

**Cause:** StoreKit Test on a real device requires the debugger connection (wired or wireless) to remain alive. The iPhone reaches back through Xcode to read the local `.storekit` file.

**Recovery:** Verify the iPhone is paired with Xcode and showing as a destination. If wireless, switch to wired temporarily — wireless StoreKit Test is more failure-prone than wired.

---

[← Home](Home)
