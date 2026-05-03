# Architecture

**Stack:** SwiftUI + StoreKit 2. No SwiftData, no networking beyond what StoreKit handles internally. Single screen, no navigation.

## Three-component model

| Component | Role |
|---|---|
| `TipJarApp` | `@main` entry. Creates the single `TipStore` instance and injects it via `.environment(...)`. Calls `store.start()` from `.task` so the transaction listener and product load run as soon as the first scene appears. |
| `TipStore` | The StoreKit 2 wrapper. `@Observable` + `@MainActor`. Loads products, runs the purchase flow, listens for out-of-band transaction updates, finishes consumable transactions, exposes everything as observable state. |
| `ContentView` | The whole UI. Reads `TipStore` from environment, renders the header / tip buttons / thank-you banner / session tally / error alert. |

## The `TipProducts.storekit` file

A StoreKit Configuration File — not Swift code, not bundle resource. It's a JSON file that Xcode's StoreKit Test framework reads to fake an App Store Connect product catalog so you can test without publishing real products. Set on a per-scheme basis (Edit Scheme → Run → Options → StoreKit Configuration). Three consumable products defined, with prices Small `$0.99`, Medium `$2.99`, Large `$9.99`.

---

[← Home](Home)
