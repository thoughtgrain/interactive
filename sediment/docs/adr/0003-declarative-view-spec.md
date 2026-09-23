# ADR 0003 · Declarative ViewSpec for generated UI

**Status:** Accepted, 2026-09-23

## Context

Frozen layers can get a custom UI generated on demand. The model has to express "what view fits this data" somehow.

## Options

1. **Generated HTML/JS in a sandboxed WKWebView.** Maximum flexibility. But the output is unpredictable, accessibility depends on whatever markup the model happens to write, visual consistency is poor, it opens a script-injection surface, and there's no way to verify that the numbers on screen come from the data.
2. **Generated SwiftUI code.** It can't be compiled at runtime without shipping a compiler. Not viable.
3. **Declarative JSON spec, drawn by a native renderer.** A closed component vocabulary that binds to data derived from the layer, with every row citing claims.

## Decision

Option 3, specified in [`schemas/view-spec.schema.json`](../../schemas/view-spec.schema.json) and [06 · View spec](../06-view-spec.md).

## Consequences

- Accessibility and visual design are guaranteed by the renderer, not hoped for from the model. The spec has no style fields at all.
- Every data point is traceable to a claim, and numbers must pass a grounding check. That's the property that makes generated views trustworthy enough for research.
- The vocabulary is finite. Some views I'll want won't be expressible at first, and I'll grow the vocabulary deliberately with versioned additions. A sandboxed HTML escape hatch stays on the "later" list and is only reconsidered if real sessions keep hitting the limit.
- Small local models are much better at filling in a constrained schema than at writing correct, accessible front-end code. So this choice also plays to what MLX-sized models can actually do.
