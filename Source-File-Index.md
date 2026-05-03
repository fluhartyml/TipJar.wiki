# Source File Index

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

---

[← Home](Home)
