# Companion Figures

The `Workshop/Book Figures/TipJar/` folder contains 14 PNGs documenting the full debugging arc end-to-end. They split into three sets:

## Error sequence (4 figures)

- `TipJar-error-1-loading-state.png` — transient spinner (real iPhone, post-fix-text-brightness)
- `TipJar-error-2-modal-alert.png` — "Something went wrong" alert with diagnostic text + OK button (real iPhone)
- `TipJar-error-3-empty-state-with-retry.png` — inline empty-state UI with warning icon, descriptive text, Retry button (real iPhone)
- `TipJar-error-simulator-confirms-cross-device.png` — same error in simulator, proving it wasn't device-specific (key diagnostic moment)

## Simulator success sequence (4 figures + Xcode editor)

- `TipJar-success-1-three-tip-buttons-loaded.png` — three tip buttons loaded after the `.storekit` fix
- `TipJar-success-2-apple-purchase-sheet.png` — Apple's purchase sheet, "Xcode" environment, "For testing purposes only"
- `TipJar-success-3-purchase-confirmation.png` — "You're all set. Your purchase was successful. [Environment: Xcode]"
- `TipJar-success-4-thank-you-with-tally.png` — thank-you banner + tally increments to "♥ 1 tip this session"
- `TipJar-success-storekit-editor-open-in-xcode.png` — Xcode's StoreKit Configuration editor open on the fixed `.storekit` file (previously gave `IDEStoreKitEditorConfigurationError 0`)

## Real-iPhone success sequence (4 figures, end-to-end on hardware)

- `TipJar-real-iphone-1-three-tip-buttons-loaded.png`
- `TipJar-real-iphone-2-apple-purchase-sheet.png`
- `TipJar-real-iphone-3-purchase-confirmation.png`
- `TipJar-real-iphone-4-thank-you-with-tally.png`

## Earlier capture, kept for reference

- `TipJar-iPhone-loading-state.png` — pre-brightness-fix loading state (slightly dimmer secondary text)

---

*The full set illustrates a complete real-world debugging story: real failure mode → good error UX (3 layers) → cross-device confirmation that the issue isn't device-specific → precise fix to the `.storekit` file → verified working in simulator → verified working on real iPhone. That's the kind of story that earns a Build-Along chapter its keep.*

---

[← Home](Home)
