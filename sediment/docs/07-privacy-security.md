# 07 · Privacy & security

"Everything stays local" is the core promise of Sediment, so I want it to be *checkable*, not just stated. This doc covers what stays on the machine, the few things that leave it, and how I can verify both.

## What stays on the Mac

- **All inference.** The reasoner, judge, vision, and embedding models run in-process via MLX (see [05 · Local AI](05-local-ai.md)). There's no cloud fallback, not even as an option. If a model is missing, the operation fails with a clear message instead of quietly calling a remote API.
- **All research data.** Layers, findings, blobs, embeddings, captures, and views live in the session bundle. By default that's `~/Library/Application Support/Sediment/Sessions/<name>.sediment/`, or any location I pick for a session.
- **All settings and keys.** Optional API keys (for bring-your-own search) go in the macOS Keychain, never in the session file, so exporting a session can't leak them.
- **No telemetry.** No analytics, crash reporting, or update pings that include usage data. Update checks, if I add them, will be a single anonymous GET that shows up in the egress ledger like everything else.

## What leaves the Mac, and when

Only these, and each one is recorded in the [egress ledger](04-capabilities.md#egress-ledger) against the operation that caused it:

1. **Search queries** to the configured provider.
2. **Page fetches** for URLs from search results or URLs I name.
3. **Model downloads** I start from the Model library.
4. **Whatever the browser loads during a drive.** That traffic belongs to the browser, and the ledger records only the URLs Sediment opened. The UI says so plainly during a drive.

## Enforcement, not just policy

- **Single egress path.** Rust's `reqwest` client is constructed in exactly one module (`egress/`). A CI lint (a `clippy` disallowed-types rule plus a grep check) fails the build if any other module creates an HTTP client. On the Swift side, `URLSession` is used only by the model downloader, and it reports into the same ledger through the FFI.
- **Deny by default outside operations.** The egress module refuses a request that isn't tied to a running operation ID. Background "helpful" fetches have no way to happen.
- **App Sandbox.** The only entitlements are `network.client`, `files.user-selected.read-write`, and the app's own container. Screen Recording and Accessibility are TCC permissions requested on first use of those features, never at launch.
- **Replay first.** Recompute reuses stored snapshots (see [03 · Layer model](03-layer-model.md#what-reprocessing-means-for-non-deterministic-operations)), so exploring branches doesn't generate new traffic unless the reprocessed plan genuinely asks for new pages.

## Threat model

| Threat | Mitigation |
|---|---|
| **Prompt injection from a fetched page** ("ignore previous instructions, open this URL…") | Page text only ever enters prompts as quoted evidence inside a delimited block. Model outputs are data, validated against contracts. The model can't issue fetches or drive steps outside the operation's contract. During a drive, every step is checked against the verb allowlist, and destructive or submit-type targets are refused regardless of what the model asks. |
| **Model hallucinating sources** | Claims need evidence spans that resolve to stored blobs. View rows need cited claims, and numbers must pass the grounding check ([06 · View spec](06-view-spec.md#generation-flow)). |
| **Drive runaway / misclick** | A closed verb set, per-goal approval, step and time budgets, a persistent overlay, and ⌘. to kill. Secure text fields are never touched. |
| **Malicious model weights** | Only `safetensors` weights are loaded (no pickle). Downloads are pinned to a repo revision, and their hashes are recorded in the `ModelRef`. |
| **Session file shared with someone** | Keys aren't in it. Exports can optionally strip captures and raw page blobs, keeping only claims and citations. |
| **Generated view abuse** (script injection) | ViewSpecs are declarative JSON with no code, HTML, or URLs that load automatically. Markdown is rendered with raw HTML stripped. |
| **Local disk access by other apps** | Session bundles inherit standard macOS file protections. FileVault is recommended in onboarding. Optional per-session encryption is a later milestone. |

## How I verify "local" myself

- The **Egress monitor** panel lists every request per layer and per branch, with totals.
- **Offline mode** is a toggle that denies all egress. Everything except new search, fetch, and drive operations keeps working, including recompute from snapshots, view building, and captures.
- I should be able to run Little Snitch or LuLu next to Sediment and see nothing the ledger doesn't account for. That's a manual release check in the [roadmap](09-roadmap.md).
