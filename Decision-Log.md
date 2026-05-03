# Decision Log

## Why consumable products instead of non-consumable?

A tip is a one-time gesture, but a USER might want to tip more than once over the lifetime of using the app. Non-consumable products can only be purchased once per Apple ID. Consumables can be repurchased indefinitely. For tip-jar use case, that's the right shape.

## Why three fixed tiers ($0.99 / $2.99 / $9.99) instead of arbitrary user-entered amount?

App Store doesn't support arbitrary-amount IAP. Each amount has to be a separately registered product. Three tiers covers the typical "small / medium / large" generosity spectrum without making the user choose from too many options. If you wanted more tiers, you'd add more products to `productIDs` and to `TipProducts.storekit`; the UI auto-renders one button per loaded product.

## Why no SwiftData / no persistence of total tips across launches?

Out of scope for the MVP. Consumables don't need to be remembered — once they're recorded, they're done. The session tally is for instant-feedback during one app launch (so you see "1 tip" appear after tipping). If you wanted lifetime tally, you'd persist a counter to `UserDefaults` or SwiftData and bump it inside `tip(_:)` + the listener. Easy add later.

## Why `@Observable` + `@MainActor` on TipStore?

`@Observable` (Swift 5.9+) gives the SwiftUI views automatic re-render when any tracked property changes — same shape as `ObservableObject` + `@Published` but lighter. `@MainActor` means every method runs on the main thread, which is correct for state that drives UI — no manual `await MainActor.run` dance.

## Why finish consumables immediately?

Consumable transactions don't have a meaningful "post-finish" state — they're either delivered or pending. Apple's guidance: record the consumption (in your model / backend), then call `finish()`. Delaying `finish()` means StoreKit will keep redelivering the same transaction on every launch, leading to the user being charged once but credited multiple times. Bad.

## Why a `didFinishInitialLoad` Bool instead of just checking `products.isEmpty`?

Empty `products` is ambiguous — could mean "still loading" OR "loaded but the load returned nothing." The UI needs to show different states for those two cases (spinner vs diagnostic empty-state). A separate flag disambiguates them. The earlier version of TipJar conflated them and showed an infinite spinner whenever products failed to load — bad UX, hard to diagnose. The current shape is the lesson learned.

## Why an inline empty-state diagnostic AND a modal alert AND a loading state?

Three layers of error feedback for the same underlying problem. Each plays a distinct role: loading state tells the user "something is happening"; the modal alert interrupts to surface what just went wrong (one-shot); the inline empty state persists in the view until the user fixes it (with Retry). See the figures `TipJar-error-{1,2,3}-*.png` for the visual progression. This is one of the chapter's main teaching points: good error UX is layered.

## Test vs Production differences (the .storekit Configuration File)

StoreKit Test environment intentionally diverges from production in ways readers should know about:

- **No authentication ceremony.** Test mode skips Face ID / Touch ID / passcode. Production requires it.
- **No real money.** The purchase sheet in test mode says "For testing purposes only. You will not be charged." Production sheet shows real prices and charges the user's payment method.
- **Sound differences.** Test mode often runs silently; production plays the standard iOS payment-confirmation chime.
- **Sheet labels.** Test mode is clearly labeled "Xcode environment" + "[Environment: Xcode]" on the success alert.
- **Faster iteration.** The test framework lets you simulate failures (insufficient funds, network errors, etc.) via `Simulated StoreKit Failures` in the editor. Production failures are whatever Apple's real servers return.

This divergence is intentional — Apple wants devs to iterate fast in test mode, then trust that the production path will work the same way functionally. Don't be alarmed when test mode "feels too easy."

## Why was the original `.storekit` file rejected with `IDEStoreKitEditorConfigurationError 0`?

Two structural mistakes in the first draft (preserved here as the cautionary tale):

1. **`identifier`** was the friendly name `"TipProducts"`. Apple's schema requires a UUID. Fix: generate a UUID with `uuidgen` (or any UUID generator) and use it as `identifier`.
2. **`settings`** block had custom keys (`_compatibilityTimeRate`, `_storefront`, `_storeKitErrors`). Those aren't part of Apple's schema; the file Xcode generates ships with `"settings": {}`. Fix: empty the block.

The lesson: when generating Apple-defined JSON config files (`.storekit`, `.xcconfig`, `.entitlements`, etc.), match Apple's exact schema. Don't invent fields that look reasonable; Xcode silently rejects and you waste hours debugging. The reliable way to get a known-good template: in Xcode, File → New → File from Template → "StoreKit Configuration File" → save → open in a text editor to see the exact format.

---

[← Home](Home)
