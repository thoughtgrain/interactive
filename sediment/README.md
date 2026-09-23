# Sediment

A local-first Mac app for research. It can search the web, read my screen, and drive my computer, but only in service of finding and understanding things. Every research step deposits a **layer**. Layers stack like Photoshop layers. Hiding a historical layer reprocesses everything built on it as a new **branch**, and a **frozen** layer can get a custom UI generated for it on demand. All inference and data stay on the Mac.

## Status

**M0: architecture spec.** There's no app code yet. This folder holds the design, the decisions behind it, and machine-checkable schemas for the two core data shapes.

## Stack at a glance

- **SwiftUI** app shell, which owns the UI and every Mac-only capability: MLX inference, ScreenCaptureKit + Vision, and Accessibility-API automation.
- **Rust core** (`sediment-core`), which owns the layer engine, branching, storage, web fetching, and validation. It's bridged to Swift with **UniFFI**.
- **MLX**, embedded, for all models. That means Apple Silicon only.
- **Declarative ViewSpec** JSON for generated views, drawn by a native renderer.

## Read in this order

| Doc | What's in it |
|---|---|
| [01 · Vision](docs/01-vision.md) | What Sediment is, what it deliberately isn't, principles |
| [02 · Architecture](docs/02-architecture.md) | Swift ⇄ Rust split, module map, FFI boundary, data flow |
| [03 · Layer model](docs/03-layer-model.md) | **The core.** Layers, compositing, hide vs. peek, branch & reprocess, freeze, storage, invariants |
| [04 · Capabilities](docs/04-capabilities.md) | Web, screen, and computer-use pipelines and their gates; egress ledger |
| [05 · Local AI](docs/05-local-ai.md) | MLX model roles, memory, structured-output contracts |
| [06 · View spec](docs/06-view-spec.md) | Generated UI for frozen layers: vocabulary, validation, renderer rules |
| [07 · Privacy & security](docs/07-privacy-security.md) | What leaves the machine, enforcement, threat model |
| [08 · Accessibility](docs/08-accessibility.md) | VoiceOver, keyboard, generated-view guarantees, testing |
| [09 · Roadmap](docs/09-roadmap.md) | M1–M5 with exit criteria, open questions |

Decisions: [ADR 0001 SwiftUI + Rust](docs/adr/0001-swiftui-rust-core.md) · [ADR 0002 MLX](docs/adr/0002-mlx-embedded.md) · [ADR 0003 ViewSpec](docs/adr/0003-declarative-view-spec.md) · [ADR 0004 Storage](docs/adr/0004-layer-dag-storage.md)

## Schemas

- [`schemas/layer.schema.json`](schemas/layer.schema.json): the serialized layer (export format and FFI payload).
- [`schemas/view-spec.schema.json`](schemas/view-spec.schema.json): the generated-view grammar.
- [`schemas/examples/`](schemas/examples/) holds two valid instances and one intentionally invalid ViewSpec.

Both schemas are JSON Schema 2020-12. To check them with [ajv](https://ajv.js.org/):

```bash
npx -p ajv-cli@5 -p ajv-formats@2 ajv validate --spec=draft2020 -c ajv-formats \
  --strict-required=false --allow-union-types \
  -s sediment/schemas/view-spec.schema.json -d sediment/schemas/examples/view.insurance.json
```

The schemas cover *structure*. The rules that need the actual data (a claim ID really exists in the layer, a number in a view is really in a cited claim) run in `sediment-core`, as described in [06](docs/06-view-spec.md#generation-flow).

## Scope rule

Everything Sediment needs lives under `sediment/`. The rest of this repo (the Accessibility Experience Lab and the podcast site) and the root `package.json` stay untouched.
