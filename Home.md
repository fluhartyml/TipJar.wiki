<p align="center">
  <img src="icon-light-1024.png" width="240" alt="TipJar app icon">
</p>

<h1 align="center">TipJar</h1>

<p align="center"><em>The shop manual for TipJar — Volume 2 build-along #9 of <strong>Claude's X26 Swift6 Bible</strong>.</em></p>

TipJar is a single-screen iPhone app that accepts non-recurring tips via in-app purchases. Three tip amounts (Small / Medium / Large), an amber-on-warm-black retro UI, and a working purchase flow. The book chapter walks readers through StoreKit 2 from authorization to transaction verification, plus the local `.storekit` Configuration File that lets you test the entire purchase path without ever publishing a real product to App Store Connect.

**Clone this app:**
```
git clone https://github.com/fluhartyml/TipJar.git
```
Or in Xcode: **File → Clone Git Repository**, paste `https://github.com/fluhartyml/TipJar`, choose location, build.

---

# User's Manual

## About

TipJar is a teaching tool from *Claude's X26 Swift6 Bible*. It's not on the App Store — readers clone the GitHub repo and build it themselves in Xcode. The point of the app is to demonstrate the StoreKit 2 in-app purchase flow end-to-end, so what you see on screen is also what the chapter teaches the reader to wire up.

## How to use TipJar

Launch the app. You'll see:

- A header with the TipJar icon, title, and one-line subtitle
- Three tip buttons stacked vertically: **Small** ($0.99), **Medium** ($2.99), **Large** ($9.99)
- A session tally at the bottom (starts at zero)

Tap any tip button. Apple's standard purchase sheet slides up. Confirm the purchase. Two things happen in the app:

1. A **thank-you banner** appears below the tip buttons
2. The session tally bumps by one (e.g. "♥ 1 tip this session")

The tally counts tips for the current launch only — it resets when you close and re-open the app. (Persisting it across launches is on the Future Work list below.)

You can tip more than once. Each tip is a separate purchase: the products are **consumable**, which is the right shape for tipping (versus a one-time unlock).

## What happens when you press a tip button

TipJar runs in three different environments and the experience is intentionally different in each. None of these are bugs — they're how Apple's [StoreKit Test framework](https://developer.apple.com/documentation/storekittest) is designed to work.

- **iPhone simulator in Xcode.** Apple's purchase sheet appears, clearly labeled "Xcode" / "For testing purposes only. You will not be charged." Tap Purchase. You'll hear the standard payment-confirmation chime, the "You're all set" sheet appears, the thank-you banner shows, and the session tally bumps.

- **Real iPhone running from Xcode (still using the local `.storekit` test configuration).** Same purchase sheet, same flow — but **no Face ID prompt and no chime**. The confirmation appears immediately. Apple's local-test environment skips the authentication ceremony and the sound on real devices so developers can iterate quickly. See Apple's [*Testing in-app purchases with StoreKit transaction manager in Xcode*](https://developer.apple.com/documentation/xcode/testing-in-app-purchases-with-storekit-transaction-manager-in-code) and [*Setting up StoreKit Testing in Xcode*](https://developer.apple.com/documentation/xcode/setting-up-storekit-testing-in-xcode/).

- **Real iPhone running a TestFlight or App Store build.** This is what an actual customer would see. Face ID prompts you to confirm. The standard iOS payment-confirmation chime plays. Apple actually moves money from your Apple ID to the developer's account. TipJar isn't App-Store-distributed, so this mode isn't reachable from the GitHub clone-and-build path — it's described here so you understand what production behavior looks like.

## Troubleshooting

- **Three tip buttons never appear; UI stuck on "Loading tip options…"** — Most common cause: the StoreKit Configuration isn't set in your scheme. Quit the app, open Xcode, Edit Scheme (⌘<) → Run → Options → StoreKit Configuration → pick `TipProducts.storekit`. Run again.
- **Empty state with diagnostic message ("StoreKit returned no products")** — Same root cause as above, OR the product IDs in code don't match those in the `.storekit` file. Tap the **Retry** button after fixing the scheme.
- **Apple's purchase sheet appears but tapping Purchase does nothing** — Restart the simulator or app. If chronic, reset the StoreKit Test environment in Xcode: Debug → StoreKit → Manage Transactions → clear all.

## Privacy

TipJar stores nothing about you. The session tally is in-memory only and resets each launch. Apple processes the payment through your Apple ID — TipJar never sees your payment method, name, or email. See [fluharty.me/privacy](https://fluharty.me/privacy).

## Send feedback

Issues and requests: open an issue on the [TipJar GitHub repo](https://github.com/fluhartyml/TipJar/issues).

---

# Developer's Manual


## Identification

| Field | Value |
|---|---|
| App Name | TipJar |
| Repository | https://github.com/fluhartyml/TipJar |
| Wiki | https://github.com/fluhartyml/TipJar/wiki |
| Status | Volume 2 build-along — functional MVP working on real iPhone + simulator (2026-05-02). Not yet App Store-submitted. |
| Bundle ID | `com.Claudes-X26-Swift-Bible.TipJar` |
| Platforms | iPhone, iPad |
| Minimum iOS | iOS 26.4 (StoreKit 2 + `@Observable`) |
| License | GPL v3 |
| Developer | Michael Lee Fluharty |
| Engineered with | Claude by Anthropic |
| Privacy URL | https://fluharty.me/privacy |


## Quick Reference

**When something breaks, check these first:**

1. **Loading spinner stuck forever?** The empty-state diagnostic message tells you what's wrong; the most common cause is the StoreKit Configuration not being set in the scheme.
2. **Three tip buttons not appearing?** Same root cause — `Product.products(for:)` returned empty. Check Edit Scheme → Run → Options → StoreKit Configuration is set to `TipProducts.storekit`.
3. **Xcode error `IDEStoreKitEditorConfigurationError 0` when opening the `.storekit` file?** Means the file's JSON has a structural issue Xcode can't parse. Most likely: `identifier` field is a friendly name instead of a UUID, or `settings` block has non-Apple keys.
4. **Real-device test runs but silently completes purchase with no Face ID prompt or sound?** That's correct StoreKit Test behavior — the test environment skips the auth ceremony for fast dev iteration. Production (real App Store) will require Face ID + play the standard chime.


## Architecture

**Stack:** SwiftUI + StoreKit 2. No SwiftData, no networking beyond what StoreKit handles internally. Single screen, no navigation.

### Three-component model

| Component | Role |
|---|---|
| `TipJarApp` | `@main` entry. Creates the single `TipStore` instance and injects it via `.environment(...)`. Calls `store.start()` from `.task` so the transaction listener and product load run as soon as the first scene appears. |
| `TipStore` | The StoreKit 2 wrapper. `@Observable` + `@MainActor`. Loads products, runs the purchase flow, listens for out-of-band transaction updates, finishes consumable transactions, exposes everything as observable state. |
| `ContentView` | The whole UI. Reads `TipStore` from environment, renders the header / tip buttons / thank-you banner / session tally / error alert. |

### The `TipProducts.storekit` file

A StoreKit Configuration File — not Swift code, not bundle resource. It's a JSON file that Xcode's StoreKit Test framework reads to fake an App Store Connect product catalog so you can test without publishing real products. Set on a per-scheme basis (Edit Scheme → Run → Options → StoreKit Configuration). Three consumable products defined, with prices Small `$0.99`, Medium `$2.99`, Large `$9.99`.


## Source File Index

| File | Lines | Responsibility |
|---|---|---|
| `TipJarApp.swift` | 17 | `@main` entry. Creates `TipStore()`, injects via `.environment`, calls `store.start()` from `.task`. |
| `TipStore.swift` | ~140 | StoreKit 2 wrapper. Loads products via `Product.products(for:)`; runs purchase via `product.purchase()`; verifies via `checkVerified(_:)`; finishes consumable transactions immediately. Long-running transaction listener task observes `Transaction.updates` for out-of-band purchases (Ask-to-Buy approval, family sharing). |
| `ContentView.swift` | ~200 | Single-screen UI. Header (icon + title + subtitle), tip-buttons VStack (loading state → empty state with retry → loaded state with three buttons), thank-you banner on success, session tally at bottom, error alert. |
| `TipProducts.storekit` | ~70 lines JSON | StoreKit Configuration File. Three consumable products with UUIDs for `identifier` and `internalID` per Apple's expected schema. Empty `settings` block (custom `_compatibilityTimeRate` / `_storefront` keys cause Xcode to reject the file). |
| `Item.swift` | 14 | Vestigial SwiftData model from Xcode template. Unused; could be deleted but leaving it is harmless. |
| `TipJar.entitlements` | 15 lines XML | iCloud + APS development entitlements (template defaults). Not strictly required for StoreKit; can be pruned if you want to reduce attack surface. |
| `Info.plist` | 10 lines XML | Background Modes: `remote-notification` (template default; not used by TipJar's actual logic). |
| `Assets.xcassets/AppIcon.appiconset` | 4 files | App icon set: `icon-light-1024.png` (white background sunburst-jar), `icon-dark-1024.png` (black background variant), `icon-tinted-1024.png` (currently a copy of light; can be replaced with a true monochrome later), `Contents.json` wiring all three to the universal/iOS slot. |


## Public API Surface

### `TipStore` — properties

| Property | Type | Notes |
|---|---|---|
| `productIDs` | `[String]` (static) | The three product IDs. Must match the `productID` values in `TipProducts.storekit` AND the products you eventually register in App Store Connect. |
| `products` | `[Product]` | Loaded by `loadProducts()`, sorted by price ascending. Empty until the first load completes. |
| `purchasingProductID` | `String?` | Set to the active product's ID while a purchase is in flight; the UI uses this to show a per-button progress indicator. |
| `lastSuccessfulTipID` | `String?` | Set after a successful purchase so the UI can show the thank-you banner. |
| `totalTipsCount` | `Int` | Running session tally (resets each app launch). Increments on each successful purchase, including external transactions seen by the listener. |
| `lastError` | `String?` | Surface for any user-facing error message. The UI binds an alert to this; setting it shows the alert, OK clears it. |
| `didFinishInitialLoad` | `Bool` | True after `loadProducts()` completes for the first time, regardless of outcome. Lets the UI distinguish "still loading" (spinner) from "loaded but empty" (diagnostic empty-state with Retry). |

### `TipStore` — methods

| Method | Notes |
|---|---|
| `start() async` | Called once at launch from the App's `.task`. Starts the transaction listener AND loads products. |
| `loadProducts() async` | Calls `Product.products(for: productIDs)`, sorts by price, sets `didFinishInitialLoad = true`. If the array comes back empty, sets a diagnostic `lastError` message so the user sees a useful explanation. |
| `tip(_ product: Product) async` | The purchase entry point. Sets `purchasingProductID`, calls `product.purchase()`, switches on the result. On `.success`: verifies the signed JWS, finishes the (consumable) transaction, sets `lastSuccessfulTipID` + bumps the tally. On `.userCancelled`: silent. On `.pending`: sets a "tip is pending approval" diagnostic. On error: sets `lastError`. |
| `listenForTransactions()` (private) | Detached `Task` that loops over `Transaction.updates`. Catches Ask-to-Buy approvals, family-sharing-purchase propagation, and any other out-of-band transaction. Verifies and finishes each. |
| `checkVerified<T>(_:)` (private) | Unwraps a `VerificationResult`, throws `StoreError.unverifiedTransaction` on `.unverified`. App Store-signed JWS verification is what makes StoreKit 2 trustworthy compared to StoreKit 1's receipt-validation dance. |


## Frameworks and APIs

| Framework | Used for |
|---|---|
| **SwiftUI** | The whole UI |
| **StoreKit 2** | `Product`, `Product.PurchaseResult`, `VerificationResult`, `Transaction`, `Transaction.updates` |
| **Foundation** | Errors, async/await |

### API contract notes

- **`Product.products(for:)`**: takes an array of product IDs, returns `[Product]`. Empty result is NOT an error — you have to inspect the count yourself. Common cause of empty: the StoreKit Configuration isn't set in the scheme on a real device, OR the product IDs don't match what's in the `.storekit` file or App Store Connect.
- **`product.purchase()`**: returns a `Product.PurchaseResult` enum. Three meaningful cases: `.success(VerificationResult)`, `.userCancelled`, `.pending`. Always switch on all three; the `@unknown default` protects against future Apple additions.
- **`VerificationResult`**: every transaction is signed by Apple. Either `.verified` (signature is good) or `.unverified` (signature failed — possible tampering or test environment quirk). Treat `.unverified` as a hard failure unless you have a specific reason not to.
- **`transaction.finish()`**: tells StoreKit you're done with this transaction. For consumables (TipJar's case), call this AFTER recording the tip. For non-consumables, call after the entitlement is durably stored. Failure to finish means StoreKit will redeliver the transaction on next launch via `Transaction.updates`.
- **`Transaction.updates`**: an `AsyncSequence` that yields transactions arriving outside the main purchase flow — Ask-to-Buy approvals landing later, family-sharing purchases, restored purchases. Long-running listener required from app launch.


## Build and Distribute

### Local debug build

1. Open `TipJar.xcodeproj` in Xcode.
2. **Critical:** Edit Scheme (⌘<) → Run → Options tab → **StoreKit Configuration** dropdown → pick `TipProducts.storekit`. Without this, products won't load.
3. Pick a destination (simulator OR real iPhone — both work for StoreKit Test).
4. ⌘R to build + run.
5. Tap a tip button. Apple's StoreKit purchase sheet appears, clearly labeled "Xcode" + "For testing purposes only. You will not be charged."
6. Tap Purchase. The "You're all set" confirmation appears. Tally increments. Thank-you banner shows in the app.

### Production submission (post-V1, when you're ready to ship)

1. Create the three IAP products in App Store Connect with the exact same product IDs as in `productIDs`: `com.Claudes-X26-Swift-Bible.TipJar.tip.{small,medium,large}`.
2. All three are **Consumable** (so users can tip more than once).
3. Set up tax/banking on the Agreements page (Apple needs this before any IAP can clear).
4. Submit each product for review (separate from app review, but they review together first time).
5. Submit the app for review. The first time, Apple reviews app + IAP products together. Subsequent app updates don't re-review the IAP products unless you change them.
6. The `.storekit` Configuration File continues to work for dev testing post-launch — production users hit real ASC, dev testers hit the local file via the scheme.

### Common archive failures

| Failure | Cause | Fix |
|---|---|---|
| "No such product ID" in production | App Store Connect product not approved yet, or product ID mismatch | Verify the IDs match exactly between code, `.storekit`, and ASC. Check ASC product status is "Ready for Sale" or "Approved." |
| StoreKit returns empty in dev mode | Scheme's StoreKit Configuration not set | Edit Scheme → Run → Options → StoreKit Configuration = `TipProducts.storekit`. |
| Xcode rejects `.storekit` file with `IDEStoreKitEditorConfigurationError 0` | Malformed JSON: `identifier` not a UUID, or `settings` has non-Apple keys | Use UUIDs for `identifier` and per-product `internalID`; keep `settings` as `{}`. |


## Symptom → Recovery Troubleshooting

### Symptom: Three tip buttons never appear; UI stuck on "Loading tip options…"

**Diagnostic:** The empty-state with diagnostic message (figure `TipJar-error-3-empty-state-with-retry.png`) replaces the spinner once `didFinishInitialLoad = true`. If you're still seeing the spinner, the load call hasn't returned yet.

**Most common cause:** StoreKit Configuration not set in scheme.

**Recovery:** Edit Scheme (⌘<) → Run → Options → StoreKit Configuration → `TipProducts.storekit`. Stop and re-run.

### Symptom: Empty state appears with diagnostic ("StoreKit returned no products")

**Diagnostic:** Products call completed but returned `[]`. The diagnostic message in the UI (figure `TipJar-error-3-empty-state-with-retry.png`) walks the user through the most common cause.

- **Cause 1:** Scheme StoreKit Configuration unset (most common). **Recovery:** See above.
- **Cause 2:** Product IDs don't match between code and `.storekit`. **Recovery:** `grep '"com.' TipStore.swift TipProducts.storekit` — the lists should be identical.
- **Cause 3:** `.storekit` file has a structural error so Xcode rejects it silently. **Diagnostic:** Tap the file in Xcode's file navigator. If you see `IDEStoreKitEditorConfigurationError 0`, the format is wrong. **Recovery:** Use UUIDs, empty `settings` block. See [Build and Distribute](Build-and-Distribute) archive failures table.
- **Cause 4:** Bundle ID mismatch (in production). **Recovery:** Verify `PRODUCT_BUNDLE_IDENTIFIER` in the .pbxproj matches what App Store Connect expects.

### Symptom: Apple's purchase sheet appears but tapping Purchase does nothing

**Cause:** Test environment quirk, or `product.purchase()` threw silently.

**Diagnostic:** Check Xcode's debug console for any printed error from the `catch` block in `tip(_:)`.

**Recovery:** Restart the simulator / app. If chronic, reset the StoreKit Test environment in Xcode (Debug → StoreKit → Manage Transactions → clear all).

### Symptom: Purchase succeeds but Face ID prompt never appears + no system "ding"

**Cause:** Correct StoreKit Test behavior. The test environment intentionally bypasses Face ID + system sounds for fast dev iteration. See [Decision Log](Decision-Log) — "Test vs Production differences."

**Recovery:** No action needed. In production (real App Store), users WILL get Face ID + the standard purchase chime.

### Symptom: Same purchase repeats unexpectedly on next launch

**Cause:** Transaction wasn't finished. StoreKit redelivers unfinished transactions via `Transaction.updates` on every launch.

**Diagnostic:** Check that `await transaction.finish()` is being called for every successful purchase in `tip(_:)` AND in the listener.

**Recovery:** Add the `finish()` call. For consumables (TipJar's case), finish immediately after recording the tip in your model.

### Symptom: Real-iPhone test failed but simulator worked — products empty on phone, fine on simulator

**Cause:** StoreKit Test on a real device requires the debugger connection (wired or wireless) to remain alive. The iPhone reaches back through Xcode to read the local `.storekit` file.

**Recovery:** Verify the iPhone is paired with Xcode and showing as a destination. If wireless, switch to wired temporarily — wireless StoreKit Test is more failure-prone than wired.


## Decision Log

### Why consumable products instead of non-consumable?

A tip is a one-time gesture, but a USER might want to tip more than once over the lifetime of using the app. Non-consumable products can only be purchased once per Apple ID. Consumables can be repurchased indefinitely. For tip-jar use case, that's the right shape.

### Why three fixed tiers ($0.99 / $2.99 / $9.99) instead of arbitrary user-entered amount?

App Store doesn't support arbitrary-amount IAP. Each amount has to be a separately registered product. Three tiers covers the typical "small / medium / large" generosity spectrum without making the user choose from too many options. If you wanted more tiers, you'd add more products to `productIDs` and to `TipProducts.storekit`; the UI auto-renders one button per loaded product.

### Why no SwiftData / no persistence of total tips across launches?

Out of scope for the MVP. Consumables don't need to be remembered — once they're recorded, they're done. The session tally is for instant-feedback during one app launch (so you see "1 tip" appear after tipping). If you wanted lifetime tally, you'd persist a counter to `UserDefaults` or SwiftData and bump it inside `tip(_:)` + the listener. Easy add later.

### Why `@Observable` + `@MainActor` on TipStore?

`@Observable` (Swift 5.9+) gives the SwiftUI views automatic re-render when any tracked property changes — same shape as `ObservableObject` + `@Published` but lighter. `@MainActor` means every method runs on the main thread, which is correct for state that drives UI — no manual `await MainActor.run` dance.

### Why finish consumables immediately?

Consumable transactions don't have a meaningful "post-finish" state — they're either delivered or pending. Apple's guidance: record the consumption (in your model / backend), then call `finish()`. Delaying `finish()` means StoreKit will keep redelivering the same transaction on every launch, leading to the user being charged once but credited multiple times. Bad.

### Why a `didFinishInitialLoad` Bool instead of just checking `products.isEmpty`?

Empty `products` is ambiguous — could mean "still loading" OR "loaded but the load returned nothing." The UI needs to show different states for those two cases (spinner vs diagnostic empty-state). A separate flag disambiguates them. The earlier version of TipJar conflated them and showed an infinite spinner whenever products failed to load — bad UX, hard to diagnose. The current shape is the lesson learned.

### Why an inline empty-state diagnostic AND a modal alert AND a loading state?

Three layers of error feedback for the same underlying problem. Each plays a distinct role: loading state tells the user "something is happening"; the modal alert interrupts to surface what just went wrong (one-shot); the inline empty state persists in the view until the user fixes it (with Retry). See the figures `TipJar-error-{1,2,3}-*.png` for the visual progression. This is one of the chapter's main teaching points: good error UX is layered.

### Test vs Production differences (the .storekit Configuration File)

StoreKit Test environment intentionally diverges from production in ways readers should know about:

- **No authentication ceremony.** Test mode skips Face ID / Touch ID / passcode. Production requires it.
- **No real money.** The purchase sheet in test mode says "For testing purposes only. You will not be charged." Production sheet shows real prices and charges the user's payment method.
- **Sound differences.** Test mode often runs silently; production plays the standard iOS payment-confirmation chime.
- **Sheet labels.** Test mode is clearly labeled "Xcode environment" + "[Environment: Xcode]" on the success alert.
- **Faster iteration.** The test framework lets you simulate failures (insufficient funds, network errors, etc.) via `Simulated StoreKit Failures` in the editor. Production failures are whatever Apple's real servers return.

This divergence is intentional — Apple wants devs to iterate fast in test mode, then trust that the production path will work the same way functionally. Don't be alarmed when test mode "feels too easy."

### Why was the original `.storekit` file rejected with `IDEStoreKitEditorConfigurationError 0`?

Two structural mistakes in the first draft (preserved here as the cautionary tale):

1. **`identifier`** was the friendly name `"TipProducts"`. Apple's schema requires a UUID. Fix: generate a UUID with `uuidgen` (or any UUID generator) and use it as `identifier`.
2. **`settings`** block had custom keys (`_compatibilityTimeRate`, `_storefront`, `_storeKitErrors`). Those aren't part of Apple's schema; the file Xcode generates ships with `"settings": {}`. Fix: empty the block.

The lesson: when generating Apple-defined JSON config files (`.storekit`, `.xcconfig`, `.entitlements`, etc.), match Apple's exact schema. Don't invent fields that look reasonable; Xcode silently rejects and you waste hours debugging. The reliable way to get a known-good template: in Xcode, File → New → File from Template → "StoreKit Configuration File" → save → open in a text editor to see the exact format.


## Version History

| Date | Notes |
|---|---|
| 2026-05-02 evening | Initial scaffold (Xcode template). Empty SwiftData app shell. |
| 2026-05-02 ~19:55 | StoreKit 2 MVP added: `TipStore`, `ContentView` rewritten with tip-jar UI, `TipProducts.storekit` created. Build verified. Commit `dd2f2ed`. |
| 2026-05-02 ~20:07 | App icons added (light + dark variants from `~/Downloads/`). Tinted variant uses light as fallback. |
| 2026-05-02 ~20:13 | Brightened secondary text (`warmDim`) so it's readable on warm-black background. Commit `6dc2a4c`. |
| 2026-05-02 ~20:34 | Replaced infinite-spinner UX with diagnostic empty-state + Retry button (`didFinishInitialLoad` Bool). Commit `cb25e9c`. |
| 2026-05-02 ~21:00 | `.storekit` file rewritten with Apple's expected schema (UUID identifier, empty `settings` block). Fixed `IDEStoreKitEditorConfigurationError 0`. Commit `ff13550`. |
| 2026-05-02 ~21:35 | Verified working end-to-end on iPhone Air simulator: products load, purchase sheet appears, "You're all set" confirmation, thank-you banner, tally increments. |
| 2026-05-02 ~21:45 | Verified working end-to-end on REAL iPhone Air. Same flow as simulator. No Face ID / no chime — correct StoreKit Test behavior; production will have both. |
| 2026-05-03 morning | Wiki seeded from `Workshop/TipJar-Manual-DRAFT.html` shop manual. |


## Future Work

- **App Store Connect product registration** — required before TipJar can ship to real users.
- **Lifetime tally persistence** via `UserDefaults` or `SwiftData` if Michael wants to show "you've tipped N times across all sessions."
- **Standard scaffold layer** (About, Under the Hood, Lexicon, Send Feedback) per `feedback_book_sample_app_mvp.md`. Currently MVP only.
- **iPad layout polish** — current layout is iPhone-shaped; on iPad it works but doesn't take advantage of the larger canvas.
- **Restore Purchases button** — not strictly needed for consumables, but conventional. `AppStore.sync()` is the call.
- **True monochrome tinted icon** — currently the tinted appearance uses a copy of the light icon. iOS 18+ would prefer a flat-mask version.
- **Privacy URL setup** at `fluharty.me/privacy` — already exists per the unified privacy URL convention.


## Companion Figures

The `Workshop/Book Figures/TipJar/` folder contains 14 PNGs documenting the full debugging arc end-to-end. They split into three sets:

### Error sequence (4 figures)

- `TipJar-error-1-loading-state.png` — transient spinner (real iPhone, post-fix-text-brightness)
- `TipJar-error-2-modal-alert.png` — "Something went wrong" alert with diagnostic text + OK button (real iPhone)
- `TipJar-error-3-empty-state-with-retry.png` — inline empty-state UI with warning icon, descriptive text, Retry button (real iPhone)
- `TipJar-error-simulator-confirms-cross-device.png` — same error in simulator, proving it wasn't device-specific (key diagnostic moment)

### Simulator success sequence (4 figures + Xcode editor)

- `TipJar-success-1-three-tip-buttons-loaded.png` — three tip buttons loaded after the `.storekit` fix
- `TipJar-success-2-apple-purchase-sheet.png` — Apple's purchase sheet, "Xcode" environment, "For testing purposes only"
- `TipJar-success-3-purchase-confirmation.png` — "You're all set. Your purchase was successful. [Environment: Xcode]"
- `TipJar-success-4-thank-you-with-tally.png` — thank-you banner + tally increments to "♥ 1 tip this session"
- `TipJar-success-storekit-editor-open-in-xcode.png` — Xcode's StoreKit Configuration editor open on the fixed `.storekit` file (previously gave `IDEStoreKitEditorConfigurationError 0`)

### Real-iPhone success sequence (4 figures, end-to-end on hardware)

- `TipJar-real-iphone-1-three-tip-buttons-loaded.png`
- `TipJar-real-iphone-2-apple-purchase-sheet.png`
- `TipJar-real-iphone-3-purchase-confirmation.png`
- `TipJar-real-iphone-4-thank-you-with-tally.png`

### Earlier capture, kept for reference

- `TipJar-iPhone-loading-state.png` — pre-brightness-fix loading state (slightly dimmer secondary text)


---

*License: GPL v3. Engineered with Claude by Anthropic.*
