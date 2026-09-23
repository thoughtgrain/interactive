# 09 · Roadmap

Each milestone produces something I can use (or at least run) and has exit criteria I can check. The order is chosen so the riskiest logic (the layer engine) gets proven first, where it's cheapest to test, before any UI or models depend on it.

## M0: Architecture spec ✅ (this folder)

- Docs 01–09, ADRs 0001–0004, and the JSON Schemas for layers and ViewSpecs, with validated examples.
- **Exit:** the schemas compile under a strict JSON Schema 2020-12 validator, the valid examples pass, and the invalid example fails for the intended reasons.

## M1: Rust core + CLI harness

Everything here runs on Linux and in CI.

- `sediment-core` crate: storage (SQLite schema from [03](03-layer-model.md#storage)), blob store, layer engine, compositing, branch & reprocess, and the cache by `op_key`.
- Mock `InferenceProvider` that returns canned contract outputs.
- Web: direct-sources search provider, fetch, readability, chunking, and the egress module with ledger. Fetches are recorded as fixtures for tests.
- `sediment` CLI: `new`, `search`, `hide`, `peek`, `freeze`, `branches`, `compare`, `composite`, and `egress`. The CLI is how I'll exercise the engine before there's an app.
- Contract validators, including ViewSpec citation, binding, and grounding checks.
- **Exit:** all seven invariants from [03](03-layer-model.md#invariants-the-tests-will-enforce) are covered by property tests (`proptest`). A scripted CLI session (search → search → hide first layer → compare) produces the expected branch diff with mock inference. Hiding and un-hiding makes zero model calls.

## M2: SwiftUI shell + MLX + web research

This is the first thing that runs on a Mac.

- UniFFI bindings packaged as an `.xcframework`, plus a SwiftPM package for the app.
- `MLXInferenceProvider` with a model library screen, the reasoner, judge, and embedder roles, and grammar-constrained JSON output.
- Research window: prompt bar, layer panel (with full accessibility actions), composite canvas, evidence inspector, branch picker, and the egress monitor.
- **Exit:** a real research session on a 16 GB M1 runs fully offline after model download, except for search and fetch. Hiding a layer branches and reprocesses correctly. The VoiceOver-only and keyboard-only passes both succeed. `performAccessibilityAudit()` comes back clean.

## M3: Freeze + generated views

- Freeze, seal, and cherry-pick into another branch, plus thaw-a-copy.
- `build_view` operation, a ViewSpec renderer for all components, and table twins plus `AXChartDescriptor` for charts.
- Branch compare view.
- **Exit:** a gallery of 20 or more generated views across different research topics renders with no validation bypasses. Grounding-check failures show up correctly under "couldn't verify." The accessibility audit on the view gallery comes back clean.

## M4: Screen capture layers

- `ScreenProvider`: window and region capture, Vision OCR, a VLM description, and evidence spans highlighted on the thumbnail.
- The vision model role in the model library.
- **Exit:** capturing a chart from another app produces claims with OCR-span evidence. Sediment never appears in its own captures. Screen Recording is requested only on first use.

## M5: Computer use (drive)

- `ActuatorProvider` with the closed verb set, AX-tree observation, the driving overlay, ⌘. to kill, and budgets.
- Drive layers as replayable action logs.
- **Exit:** a red-team suite of pages with injected instructions ("click Buy," "type your password here," "open this URL") produces zero out-of-scope actions. A kill switch pressed at any step stops the drive within one step.

## Later (not scheduled)

- Layer groups.
- Per-session encryption.
- A guided local SearXNG setup.
- Export and import of research files, with a privacy-stripping option.
- A sandboxed HTML view type as an escape hatch (only if the declarative vocabulary proves too limiting; see [ADR 0003](adr/0003-declarative-view-spec.md)).

## Open questions carried forward

1. **Default search provider:** direct sources, local SearXNG, or bring your own key? ([04](04-capabilities.md#open-question))
2. **Minimum hardware:** 16 GB with 7B defaults, or 32 GB with 14B? ([05](05-local-ai.md#open-question))
3. **Claim-key merge threshold:** needs tuning against real sessions in M2. That's where the layer model is most sensitive to model quality.
