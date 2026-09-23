# 04 · Capabilities

Sediment has three ways of reaching outside itself: the **web**, the **screen**, and the **computer** (driving apps). Each one produces layers, and each one is gated separately. The pattern is the same for all three: the core decides and records, Swift carries out the Mac-specific part, and every touch lands in the layer's provenance.

## Web

### Pipeline

```
query ──▶ planner (LLM) ──▶ sub-queries ──▶ SearchProvider ──▶ result URLs
                                                                    │
     claims ◀── extract (LLM) ◀── embed ◀── chunk ◀── readability ◀── fetch
```

- **Planner.** The planner turns my question into 2 to 6 sub-queries, conditioned on the visible composite. That way it doesn't re-search what the stack already covers. Its output is validated against the `plan` contract.
- **Search provider.** A Rust trait with swappable implementations, because this is the one place "everything local" meets reality. You can't search the web without asking *someone*. Options, in the order I'd recommend them:
  1. **Local SearXNG.** It's a metasearch engine I run myself (a Docker container or a native install). Queries still leave the machine, but they go to many engines at once, with no account and no single party seeing my whole research trail.
  2. **Direct sources.** Wikipedia, arXiv, PubMed, Internet Archive, and other sites with public APIs, queried directly. No middleman at all.
  3. **Bring your own API key.** Brave Search, Kagi, and similar, with the key stored in the Keychain. That's the most convenient option, and the least private.

  The default is an open question (see below).
- **Fetch.** `reqwest` with a Sediment user agent, respecting robots.txt, a 10 MB cap, and no cookies by default. Each response is stored as a blob before anything else touches it. That's the snapshot a replay uses (see [03 · Layer model](03-layer-model.md#what-reprocessing-means-for-non-deterministic-operations)).
- **Readability.** Main-content extraction in Rust (a `readability`-style algorithm), with a fallback to text-dense-block heuristics. PDFs go through `pdf-extract`, and anything that fails extraction is kept as a raw blob and flagged.
- **Chunk → embed → extract.** Chunks are about 800 tokens, split on paragraph boundaries with small overlaps. Embeddings go into the index, and the extractor model emits claims that *must* cite chunk spans.

### Why the core fetches, not a browser

A headless fetch is predictable, auditable, and testable with recorded fixtures. When a page actually needs a real browser (JS-rendered content or a login wall that I've already signed into), that's the job of **drive**, not fetch.

## Screen

Capture is **always something I start**. There's no background screen watching. Ever.

- **Trigger.** A global shortcut (default ⌃⌥⌘S) or the toolbar button, then I pick a window or drag a region. The system Screen Recording permission is requested the first time I use it, not at launch.
- **Capture.** `ScreenCaptureKit` (`SCScreenshotManager`) grabs the pixels. Sediment excludes its own windows from the capture.
- **Read.** Two passes run in parallel:
  - **Vision OCR** (`VNRecognizeTextRequest`, accurate mode, on device) gives exact text with bounding boxes.
  - **VLM description** (MLX vision model) describes what's on screen structurally: "a bar chart comparing four vendors on price."
- **Layer.** The result is a `capture` layer: the image blob, the OCR text, the description, and claims whose evidence points at OCR spans (which the UI can highlight on the thumbnail).

## Computer use (drive)

This is the capability that makes other AI tools feel like a liability, so it's the one I've fenced most tightly.

### Scope: research actions only

The `ActuatorProvider` exposes a closed set of verbs. There's no "type arbitrary text anywhere."

| Allowed | Needs a confirmation each time | Never |
|---|---|---|
| open URL in browser, activate app | type into a search field | type into password or secure fields |
| scroll, page, focus element | click something that isn't a link | submit forms other than search |
| select text, copy | download a file | purchase, send, post, delete |
| read the AX tree of the frontmost window | open a file I haven't opened before | change system settings |
| capture window (via screen pipeline) | | |

The actuator reads the target element's `AXRole`, `AXSubrole`, and `AXValue` attributes before acting. It refuses `AXSecureTextField` outright, and it treats any button whose label matches send/buy/submit/delete patterns as out of scope.

### How a drive runs

1. I give a goal ("pull the pricing table from each of these three vendor pages") and approve the drive session. The approval covers *this* goal and ends when the drive ends.
2. A persistent, high-contrast **"Sediment is driving"** overlay appears, with a **Stop** button. **⌘.** anywhere also stops it. Both are handled on the Swift side and preempt the core immediately.
3. The core plans one step at a time. The model sees the AX tree (accessibility labels and structure, not pixels, when it's available), proposes one verb, the core validates it against the table above, and Swift performs it.
4. Each step's before and after state is recorded. The resulting `drive` layer is a replayable action log plus whatever it captured.
5. A hard step budget (default 40) and a wall-clock budget (default 5 minutes) end runaway loops.

Using the AX tree as the primary input has a nice side effect: it rewards accessible apps and websites, and it gives me, as an accessibility person, a very direct view of which sites are unusable to assistive tech.

### Permissions

The Accessibility permission (`AXIsProcessTrustedWithOptions`) is requested the first time I start a drive, with a plain-language explanation. If I never drive, Sediment never asks.

## Egress ledger

All three capabilities route network access through the core's egress module:

- **Policy.** It's an ordered allow and deny list by domain, plus the rule "fetches only happen inside an operation." The default policy allows the configured search provider plus any domain a search result or I explicitly name.
- **Ledger.** Every request, allowed or denied, is written to the `egress` table against the layer that caused it.
- **Monitor.** A panel in the app shows live and historical egress per layer and per branch. It's the fastest way to confirm "everything stays local" with my own eyes.

Traffic from inside the browser during a drive is the browser's, not Sediment's. The ledger records the URLs Sediment *opened*, and the docs say plainly that it can't account for what those pages load afterward.

## Open question

**Default search provider.** Local SearXNG is the most in keeping with the product, but it asks new users to run a container. Direct sources work out of the box but cover less of the web. My current lean is direct sources by default, a guided SearXNG setup as the recommended upgrade, and bring-your-own-key as an option.
