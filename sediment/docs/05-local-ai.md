# 05 · Local AI

## Runtime: MLX, embedded

All inference runs in-process through [MLX](https://github.com/ml-explore/mlx) using `mlx-swift` and the `MLXLLM` / `MLXVLM` / `MLXEmbedders` libraries from `mlx-swift-examples`. There's no server to install and no localhost port to secure, and the models get direct use of Apple Silicon's unified memory. The trade-off is that Sediment requires Apple Silicon. See [ADR 0002](adr/0002-mlx-embedded.md).

The Rust core never talks to MLX directly. It calls the `InferenceProvider` callback interface, and `MLXInferenceProvider` in Swift fulfills it. That's what keeps the engine testable on Linux with mock providers.

## Model roles

Sediment uses different models for different jobs, not one model for everything. Each role is set separately in Settings, and each has a recommended default (sizes are 4-bit quantized, approximate):

| Role | Job | Default class | Approx. memory |
|---|---|---|---|
| **Reasoner** | planning, claim extraction, synthesis, ViewSpec generation | 7–14B instruct model with reliable JSON output | 5–9 GB |
| **Judge** | tiny yes/no calls: same claim? in scope? | 1–3B instruct model | 1–2 GB |
| **Vision** | screen descriptions, charts in screenshots | 3–7B VLM | 3–6 GB |
| **Embedder** | chunk + claim embeddings | small sentence embedder (~100–500M) | < 1 GB |

The split matters. Claim-key matching (see [03 · Layer model](03-layer-model.md#where-claim-keys-come-from)) can mean dozens of calls per layer, and sending those to a 14B model would make every search feel sluggish. Any role can point at the same model if I'm memory constrained.

Only one large model stays resident at a time by default. The provider loads and unloads based on the recompute scheduler's queue, and it keeps the judge and the embedder warm because they're small and called constantly.

### Getting models

Models are downloaded once, explicitly, from a **Model library** screen (Hugging Face `mlx-community` repos), and every download is logged in the egress ledger like any other request. After that, inference makes zero network calls. You can also point Sediment at a local folder of MLX weights and skip downloading entirely.

The `ModelRef` stored with every operation is `repo@revision#quantization`, so a layer always records exactly which weights produced it.

## Contracts: structured output only

The model never writes free text straight into a layer. Every call names a **contract**: a JSON Schema in `sediment-core/contracts/`. The provider constrains decoding to that schema where MLX supports it (grammar-constrained sampling), and the core validates the result again regardless. If validation fails, the core retries once with the validation error included in the prompt, then marks the layer `failed` with the raw output attached for debugging.

| Contract | Used by | Shape (abbreviated) |
|---|---|---|
| `plan` | search | `{ subqueries: [string], rationale }` |
| `claims` | search, fetch, capture, drive | `{ claims: [{ text, evidence: [{blob, start, end}], confidence, stance? }] }` |
| `same_claim` | claim keying | `{ same: bool, contests: bool }` |
| `synthesis` | synthesize | `{ summary, claims: [...], relations: [...] }` |
| `drive_step` | drive | `{ verb, target: AXRef, text?, reason }` |
| `view_spec` | build_view | see [`schemas/view-spec.schema.json`](../schemas/view-spec.schema.json) |

Validation also checks things a schema can't express: every evidence span must resolve to a real chunk, a `drive_step` verb must be allowed for its target's AX role, and a ViewSpec's field bindings must exist in the layer it's bound to.

## Prompting principles

- **Ground everything in the stack.** Prompts include the relevant parts of the visible composite (claims with their keys and statuses), retrieved by embedding similarity, never the entire session.
- **Evidence first, then claim.** The extraction prompt asks for the supporting span *before* the claim text. In practice that makes small local models noticeably less likely to invent things.
- **Determinism for recompute.** Operations store a seed. Temperature is 0 for extraction, keying, and drive steps, and low (0.3) for synthesis and view generation, with the seed pinned.
- **Short context, many calls.** Local models degrade fast on long contexts, so the pipeline favors many focused calls over one big one.

## Open question

**Minimum hardware target.** A 16 GB M1 can run the reasoner at 7B plus the small roles comfortably. A 14B reasoner really wants 32 GB. I'll set the defaults from whatever minimum machine Sediment officially supports. My lean is a 16 GB minimum with 7B defaults, and an "I have headroom" preset for 32 GB or more.
