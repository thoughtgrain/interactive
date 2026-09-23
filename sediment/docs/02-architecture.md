# 02 · Architecture

## The short version

Sediment is two pieces glued together with [UniFFI](https://mozilla.github.io/uniffi-rs/):

- **`SedimentApp`**: a SwiftUI Mac app. It owns everything that's Mac-specific: windows, the layer panel, the canvas, the ViewSpec renderer, MLX inference, screen capture, OCR, and Accessibility-API automation.
- **`sediment-core`**: a Rust library. It owns everything that's *logic*: the layer graph, branching and recompute, storage, web fetching and extraction, chunking, the vector index, and validation of everything the model produces.

The rule I'm drawing: **Rust decides, Swift does.** The core decides which operations to run, in what order, with what inputs, and whether the results are acceptable. Swift performs the Mac-only work the core asks for and draws the result.

## Why split it this way

I'm writing most of this in an environment with no Swift toolchain, and more importantly, the layer engine is the part most likely to have subtle bugs (DAG traversal, stale-marking, branch forking, content hashing). I want that logic in a crate I can unit-test and property-test on any machine, in CI, with no Mac and no model. Swift gets the parts that genuinely need macOS frameworks. The full reasoning is in [ADR 0001](adr/0001-swiftui-rust-core.md).

## Module map

```
┌───────────────────────────── SedimentApp (Swift) ─────────────────────────────┐
│                                                                                │
│  UI                         Providers (implement core callback interfaces)     │
│  ├─ ResearchWindow          ├─ MLXInferenceProvider   (mlx-swift: LLM/VLM/emb) │
│  ├─ LayerPanel              ├─ ScreenProvider         (ScreenCaptureKit+Vision)│
│  ├─ CompositeCanvas         ├─ ActuatorProvider       (AXUIElement + CGEvent)  │
│  ├─ BranchCompare           └─ KeychainProvider       (optional API keys)      │
│  ├─ ViewSpecRenderer                                                           │
│  └─ EgressMonitor           Generated bindings: SedimentCore.swift (UniFFI)    │
│                                                                                │
└──────────────────────────────────────┬─────────────────────────────────────────┘
                                       │ UniFFI (sync calls + async callbacks)
┌──────────────────────────────────────┴───────── sediment-core (Rust) ──────────┐
│                                                                                │
│  engine/     layer graph, stack, compositing, branch + recompute scheduler     │
│  store/      SQLite (rusqlite) op-log + content-addressed blob store           │
│  ops/        operation definitions: Search, Fetch, Capture, Drive, Note,       │
│              Synthesize, Transform, BuildView                                  │
│  web/        search-provider trait, HTTP fetch (reqwest), readability, chunk   │
│  index/      embeddings table + ANN index (usearch) for semantic recall        │
│  contracts/  JSON schemas + validators for every model output                  │
│  egress/     policy engine + request ledger                                    │
│  ffi/        UniFFI surface: Session, Branch, Layer, callback interfaces       │
│                                                                                │
└────────────────────────────────────────────────────────────────────────────────┘
```

## The FFI boundary

The core exposes a small object API through UniFFI procedural macros:

```rust
// Illustrative, not final.
#[uniffi::export]
impl Session {
    fn open(path: String, providers: Providers) -> Result<Arc<Session>, CoreError>;
    fn branches(&self) -> Vec<BranchInfo>;
    fn run(&self, branch: BranchId, op: OperationRequest) -> Result<LayerId, CoreError>;
    fn set_visible(&self, layer: LayerId, visible: bool) -> Result<BranchOutcome, CoreError>;
    fn freeze(&self, layer: LayerId) -> Result<FrozenLayer, CoreError>;
    fn build_view(&self, layer: LayerId, intent: String) -> Result<ViewSpecJson, CoreError>;
    fn composite(&self, branch: BranchId) -> Result<Composite, CoreError>;
    fn subscribe(&self, listener: Box<dyn SessionListener>);
}

#[uniffi::export(with_foreign)]
pub trait InferenceProvider: Send + Sync {
    fn generate(&self, req: GenerateRequest) -> Result<GenerateResponse, ProviderError>;
    fn embed(&self, texts: Vec<String>) -> Result<Vec<Vec<f32>>, ProviderError>;
    fn describe_image(&self, req: VisionRequest) -> Result<String, ProviderError>;
}

#[uniffi::export(with_foreign)]
pub trait ScreenProvider: Send + Sync { /* capture window/region, OCR */ }

#[uniffi::export(with_foreign)]
pub trait ActuatorProvider: Send + Sync { /* scoped research actions */ }
```

Why callback interfaces instead of Rust calling MLX directly: MLX's mature bindings are in Swift (`mlx-swift`, `MLXLLM`, `MLXVLM`). Calling them from Rust would mean a second FFI hop or a C shim. Instead, the core describes *what* it needs ("generate with this prompt and this JSON schema") and Swift fulfills it. In tests, the providers are Rust mocks that return canned output, so the whole engine runs headless.

## Data flow: one research step

Here's what happens when I type "What did the 1906 San Francisco earthquake do to the city's insurance industry?" and hit Return:

1. **Swift** sends `OperationRequest::Search { query }` to `Session::run` on the active branch.
2. **Core** records a pending layer in the op-log, with its inputs set to the currently visible layers it will condition on.
3. **Core** asks the planner model (via `InferenceProvider.generate`) for sub-queries, validates the output against `contracts/plan.schema.json`, and writes the plan into the layer.
4. **Core** checks each outbound request against the egress policy, fetches pages, extracts readable text, chunks it, and stores blobs by content hash.
5. **Core** asks for embeddings, updates the index, then asks the model to extract claims in the `claims` contract. Every claim must cite a chunk hash.
6. **Core** validates, marks the layer complete, and emits `LayerCompleted` to the `SessionListener`.
7. **Swift** refreshes the layer panel and asks for the new `composite`, which the canvas draws.

Every step is idempotent given its inputs, and that's what makes branch recompute possible. See [03 · Layer model](03-layer-model.md).

## Concurrency

- The core runs a Tokio runtime internally. UniFFI async support lets Swift `await` core calls without blocking the main actor.
- Provider callbacks are invoked from core worker threads. The Swift implementations hop to their own actors (`MLXActor`, `ScreenActor`), because MLX work is GPU-bound and serial per model.
- The recompute scheduler caps concurrent model calls at 1 per model role by default. Local inference is the bottleneck, and parallel requests just thrash unified memory.

## What's testable where

| Component | Linux / CI | Needs a Mac |
|---|---|---|
| Layer engine, branching, compositing | ✅ unit + property tests | |
| Storage, blob store, migrations | ✅ | |
| Web fetch, readability, chunking | ✅ (recorded fixtures) | |
| Contract validation, egress policy | ✅ | |
| UniFFI bindings generation | ✅ (generates Swift source) | compiling it |
| MLX inference | | ✅ Apple Silicon |
| ScreenCaptureKit, Vision OCR, AX automation | | ✅ |
| SwiftUI + ViewSpec renderer | | ✅ (snapshot + XCUITest) |

## Packaging

- The Rust core builds as a static library for `aarch64-apple-darwin`, packaged as an `.xcframework` by a build script, and consumed by an Xcode project through Swift Package Manager.
- The app is sandboxed, with the minimum entitlements: network client, user-selected files, and Screen Recording and Accessibility permissions requested only when I first use those capabilities. See [07 · Privacy & security](07-privacy-security.md).
- Distribution is outside the Mac App Store at first. Accessibility-API automation and embedded model downloads fit Developer ID + notarization more comfortably than App Review.
