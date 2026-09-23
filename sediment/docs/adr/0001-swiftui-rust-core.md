# ADR 0001 · SwiftUI shell + Rust core via UniFFI

**Status:** Accepted, 2026-09-23

## Context

Sediment needs a native Mac UI and deep macOS integration (MLX, ScreenCaptureKit, Vision, the Accessibility API). It also needs a layer engine with tricky correctness properties: DAG traversal, branch forking, cache keys, and content hashing. Much of the early development happens in environments with no Swift toolchain.

## Options

1. **Pure SwiftUI.** One language and the simplest build. But the engine could only be tested on a Mac, and all engine logic would be tangled up with platform frameworks.
2. **Tauri (Rust + web UI).** Very testable, and generated views would be natural as HTML. But the UI would feel less native, the accessibility of a custom web UI inside a webview would be weaker than native AppKit/SwiftUI semantics, and the macOS integrations would still need Swift or Objective-C glue.
3. **SwiftUI + Rust core via UniFFI.** Native UI, a portable and testable core, and a clean FFI surface with generated Swift bindings.

## Decision

Option 3. **Rust decides, Swift does.** The core owns state, logic, storage, validation, and networking. Swift owns UI and every Mac-only capability, and exposes those capabilities to the core through UniFFI callback interfaces (`InferenceProvider`, `ScreenProvider`, `ActuatorProvider`).

## Consequences

- The engine is fully testable on Linux with mock providers. That's where most bugs will be, so that's where the tests should be cheap.
- A two-language build: the Rust core builds into an `.xcframework`, which SwiftPM consumes. It needs a build script and some CI care.
- The FFI types need discipline: plain records and enums at the boundary, with no leaking of internal Rust types.
- The UniFFI callback overhead is negligible next to model inference time.
