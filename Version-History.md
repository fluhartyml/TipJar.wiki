# Version History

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

---

[← Home](Home)
