# 06 · View spec

When I freeze a layer, I can ask Sediment to build a UI for it: "show me this as a timeline," "compare these vendors," or just "make a view for this." The model doesn't write code. It writes a **ViewSpec**, a small declarative JSON document, and a native SwiftUI renderer draws it. See [ADR 0003](adr/0003-declarative-view-spec.md) for why I didn't go with generated HTML.

## Why only frozen layers

A view is a promise that "this is what the data says." If the underlying layer could be recomputed out from under the view, the promise breaks. Freezing seals the layer's `content_hash`, the ViewSpec records that hash, and the renderer refuses to draw a spec whose hash doesn't match. That makes the view exactly as stable as the data it describes.

## Anatomy

```json
{
  "spec": "sediment.view/0.1",
  "layer": "01J8Z3…",
  "content_hash": "b3:9f2c…",
  "title": "1906 earthquake: insurance fallout",
  "summary": "Timeline of insurer failures and payouts after the 1906 fire, with total losses by company.",
  "datasets": [ … ],
  "root": { "type": "stack", "children": [ … ] }
}
```

- **`datasets`** are tables the model derives from the frozen layer's claims. Each row **must cite at least one claim ID** from that layer. This is how structured data (dates, amounts, locations) gets out of prose claims, and it keeps every data point traceable.
- **`root`** is a tree of layout and content components that bind to dataset columns by key.
- **`title`** and **`summary`** are required. They become the view's heading and its VoiceOver description.

The full grammar is in [`schemas/view-spec.schema.json`](../schemas/view-spec.schema.json).

## Component vocabulary

**Layout:** `stack` (vertical flow), `split` (two panes, collapses to a stack at narrow widths), `tabs`.

**Content:**

| Component | Good for | Binds |
|---|---|---|
| `table` | anything, and the universal fallback | columns, optional sort |
| `timeline` | sequences of events | date column, label column, optional group |
| `chart` | quantities (`bar`, `line`, `scatter`) | x, y, optional series |
| `map` | place-based findings | lat/lon columns or a place-name column |
| `cards` | a handful of entities with attributes | title column, field columns |
| `comparison` | options × criteria decisions | item column, criteria columns |
| `quote_list` | what sources actually said | claim IDs (renders quote + source) |
| `entity_graph` | who/what connects to whom | relation findings in the layer |
| `markdown` | a short written framing | inline text (no raw HTML) |
| `callout` | contested claims, caveats | claim IDs, with tone `info` or `contested` |

There's deliberately no `color`, `font`, `size`, or `style` field. The renderer owns every visual token, so a model can't produce a low-contrast palette or a 9-point caption. The model decides *what* to show and *how it's structured*, and the design system decides how it looks.

## Generation flow

```
freeze(L) ─▶ "Build view" + my intent (optional)
               │
               ▼
   Reasoner, contract = view_spec
   input: L's claims (id, text, key, status), entity + relation findings,
          component catalog, my intent
               │
               ▼
   core validation
   ├─ schema check (view-spec.schema.json)
   ├─ hash check: content_hash == L.content_hash
   ├─ citation check: every row.claims[] ∈ L's claim ids
   ├─ binding check: every component column key exists in its dataset
   ├─ type check: date/number/lat/lon values parse
   └─ grounding check: each number in a number column appears in a cited claim's text
               │
        pass ──┴── fail (after one retry)
         │              │
         ▼              ▼
   attach to L    fall back to a plain `table` of L's claims
                  + a note saying why the richer view failed
```

The **grounding check** matters most for trust. If the model says Company X paid out $5.2M, some claim cited on that row must contain "5.2" (after normalizing units and separators). Rows that fail are dropped from the view and listed under a "couldn't verify" disclosure. The rest of the view still renders.

A frozen layer can carry several views. I can regenerate a view with a different intent, keep all the versions, and choose which one is the default.

## Renderer rules (SwiftUI)

- **Every chart has a table twin.** A **Data** toggle swaps the chart for an accessible `Table` of the same rows. VoiceOver users also get Audio Graphs through `AXChartDescriptor` on every `chart`.
- **Every data point is one click (or one VO action) from its evidence.** Selecting a row, bar, event, or pin opens the cited claims and their source chunks in the inspector.
- **Contested claims are visible in the view.** If a row cites a claim whose composite status is `contested`, the row gets a contested marker. The view never hides disagreement that the layer model surfaced.
- **Motion is optional.** Transitions respect Reduce Motion, and nothing animates just to decorate.
- **Maps** use MapKit with on-device geocoding (`CLGeocoder`). Place names that fail to resolve are listed instead of being dropped silently.

## Versioning

`spec` is a string like `sediment.view/0.1`. The renderer supports the current minor version and the one before it. Additive changes (new components) bump the minor version, and anything that changes the meaning of existing fields bumps the major version. Old views keep their original version string, so they still render as they were made.
